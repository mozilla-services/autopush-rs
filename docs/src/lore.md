# The History, Lore, and design of Autopush

## Introduction

Autopush is over a decade old, and in some cases, shows it's age. This document attempts to collect the history of the project and is written by the person that oversaw Autopush for the first 15 years of it's existence. This document is opinionated and informal. 

To understand how Autopush came to be, you'll need to understand a few things. First off, review the [glossary](glosary.md) for any unfamiliar terms.

### Project Sagrada

Back when the millennium was still new, Mozilla decided that it needed a "Services" team. This team would be focused on providing various backend features and services for Firefox. These included things like inter-browser data [sync](https://github.com/mozilla-services/syncstorage-rs) (for bookmarks, passwords, history, etc.), server push messages, and remote settings control (for certificate management, and enabling or disabling some experimental features). All of these were wrapped up under the banner of "Project Sagrada", named after [the somewhat (in)famous Spanish Cathedral](https://en.wikipedia.org/wiki/Sagrada_Fam%C3%ADlia), which while beautiful, was continually under construction. I believe that everyone involved with Project Sagrada has since left Mozilla, but it's worth noting that those initial projects shared much of the same core principles and ideas, and that shared core formed most of the general approach the team took for all of them.

Push messages were a new idea at the time. HTTP had the idea of [Server Push messages](https://en.wikipedia.org/wiki/Push_technology), where a client would wait in a half-open state for some period of time until the server sent out a message. Early versions of this were functional, but the system was surprisingly fragile. For instance, it did not presume that users might have different IP addresses over the waiting period for the server to reply. In the era of mobile devices (both phones and laptops on trains), this is far more common than the original designers realized. By the time Mozilla was considering entering the fray, the two major mobile providers (Apple and Google) had created their own, proprietary "push messaging" systems (Apple Push Notification system ([APNs](https://en.wikipedia.org/wiki/Apple_Push_Notification_service)) and Google Cloud Messaging ([GCM](https://en.wikipedia.org/wiki/Google_Cloud_Messaging)), respectively). These systems were finicky, required complex registration and had wildly different implementations. 

Another bit of context was that Mozilla was creating [it's own mobile device operating system](https://en.wikipedia.org/wiki/Firefox_OS), and realized that it, too, needed some form of Push Messaging. OS development increased the Services Development Team to about 10 developers, which gave the team much of it's ability to establish Push as a viable product. Granted, that same team had members who were also responsible for Sync and Remote Settings, so they weren't laser focused on Push, but it was a heady time.

##  Initial Designs

The first version of Autopush introduced the idea of a User Agent ID (UAID) and a Channel ID (CHID). The idea being that each potential message recipient would get a UAID, and would fetch a new CHID for any app or topic needed. A single app could have multiple CHIDs, with each triggering a different internal process thread. Messages had no set size limit nor require encryption. Granted, this version was more a proof of concept, so it was written in Python, used MySQL storage, and was completed in a couple of months by some interns. That said, many of the design ideas they created were solid and the team continued them. Instances of Firefox still get assigned a UAID, however things were somewhat simplified to limit webapps to a single CHID. Each webapp gets one, rather than a near endless limit. 

## Security from first principles

One of the other things the team decided very early on was that message content would be end-to-end encrypted. There are many of reasons for this, starting with user privacy, but also cost considerations. 

If you handle user data, something that you have to consider is what to do when the subpoenas arrive. Subpoenas are court orders to provide information. Generally these orders must be considered and followed. Subpoenas require lawyers, who are not cheap. Those lawyers must look at the request, balance it against user privacy for folk that are not impacted by the subpoena, and still provide the courts with requested information. Failing to do so can result in heavy fines or potentially prison time, so considering them early is required. 

One valid answer a legal team may give to a subpoena is "We have no idea, because the data can't be read". Mozilla (and many of other organizations) tend to prefer this answer, and the courts have to accept it. It means that lawyers do not have to spend their valuable time overseeing the data provisioning and requests, user information is safeguarded, and to be honest, the Really Bad Guys would encrypt or obscure their data anyway.

This does mean that Mozilla is fairly blind about many things. Mozilla doesn't know how folk use their Push service. There is an optional [VAPID](https://www.rfc-editor.org/info/rfc8292/) header that push message providers can add to their incoming request, but that header has very limited information, and the portion that identifies the sender is not validated. You could specify `sub="sender@example.com"` and Autopush would happily process the message. For what it's worth, that information isn't even recorded anywhere other than the VERY transient server logs. Those logs are retained for no more than 90 days, and frankly, looking for the data in them is both annoying and somewhat costly, so it's rarely done.

Still, skewing things toward privacy is a clear win for many, many reasons.

## Divide and conquer

Mozilla Firefox runs on many devices. Even with a small-ish percentage of the overall market share, Firefox has around half a billion active instances (or at least ones with Telemetry turned on). The team didn't know how popular "push" would be as a feature, but the team knew how many instances of Firefox there were and needed to plan accordingly. One does not run ~500,000,000 active connections off a single machine running Python (ask the team how they know). Mozilla is also a non-profit, so the team could not justify the high expense of running 10,000 boxes with 5,000 connections each, and instead try and be smart about things. 

I'll note that initial development of Push was done in Python, which had it's own sets of problems at scale, so the team opted for a dynamic system based on demand. The team divided the application into two parts; a connection server which would handle the mostly idle websocket connections, and the endpoint servers which would handle the high volume of short lived incoming REST requests. Since these would be separate server banks, there were a few problems the team needed to solve:

1) How would the team route a message from endpoint to connection?
2) How would the team deal with a server suddenly imploding?
3) How would the team send messages out to existing services like APNs and GCM?

The approach the team took was to make the endpoint and connection servers as dumb as possible. The team stole some of this idea from the Sync service (which the team also had to deal with). That has very dumb servers and pushes a fair bit of the actual logic into the storage engine. One thing the team learned from sync was that machines are not reliable[1], therefore neither is anything held by those machines. 

The code for Autopush reflected this, sort of. The code base actually had three different components; a Common section (that contained things like the database abstraction layers, the internal message routing functions and some utility elements), the Endpoint section (which handled all the logic for managing an HTTP based, incoming push message server), and the Connection section (which handled the semi-proprietary, websocket based interface to the clients). 

Dumb servers need a reliable place to store state, so the decision was made to store state and messages in the storage system. That addressed the first two points, and part of the third (See "The Storage problems" for more details about why the storage was considered more reliable than the servers). 

Firefox user agents which had at least one active push subscription would maintain a connection to the Connection servers and wait for incoming traffic. For the most part, this connection would be very low volume, as many machines don't get push notifications very often, but a product decision was made early on that a push message should be delivered to an active Firefox instance in less than 300ms[2]. Endpoint machines would mostly just received the incoming message, check for routing (if a message needs to be delivered to a bridge to [APNs](apns.md) or GCM/[FCM](fcm.md), or could be delivered directly to a connection server) or store the message for later delivery.

The team also decided to try and reduce the operational load for Push. Sync required a fair bit of garden keeping by the Operations team, so Push wanted to make as much of that as automatic as possible.

### Autopush's Configuration

Modern Autopush is kind of the product of the long running environment which it ran. To be clear, Autopush has been a service for over a decade. Things change. If you're interested in the structure of Autopush take a look in the [Architecture](architecture.md) document. While it first started out as a system running it's own load balance and TLS termination for websockets, since that wasn't really an offering by the platforms. Fortunately, those platforms did eventually offer TLS termination for websockets, so the function was moved there, but the server code was kept in place.  

This became useful much later in it's history when Mozilla decided to offer "enterprise" capacity, which meant pulling things like Autopush out of running solely on GCP and making it able to run "stand-alone"[4]. 

## The Storage problems

Push has a requirement for a storage system that can reliably offer high rates for read/write operations cheaply. The SQL options the team looked at were more expensive than the NoSQL data stores. About that time, Mozilla had signed a contract with Amazon Web Services (AWS) to host the backend services. DynamoDB was chosen as the initial data store for a number of reasons, but mostly "it's available" and "it's reasonably cheap". In order to keep costs down, the team also decided to use DynamoDB as the single storage system, meaning that both routing information and message storage would go into that one database. It wasn't a perfect solution, and since DynamoDB was fairly new, there was one "cleanup" script that needed to be run regularly, but improvements to DynamoDB allowed us to eventually drop that script, much to the approval of both Ops and Dev.

It still does run the general risk of "putting all your eggs in one basket", which is a concern, but that's mitigated by a few potential factors. 
The first is that much of the "routing" data is ephemeral. "Much" because mobile clients were only registering this information once, when they first became available. Mobile clients did not "check in" again, and the server or client had no idea if those connections were still valid later. This was fixed, but did show a problem with the initial design. Mobile clients need to "check in" with the server regularly to ensure that the connection is still valid. This allows the server to "age out" inactive connections, as well as allow the client to "clean up" channels and other bits of information that may have fallen out of sync between the server and the client.

Desktop connections are far more ephemeral yet reliable since they must connect to the connection servers in order to process any messages. Discrepancies can be caught and corrected quickly. Sadly, Desktop turns out to be the very smallest minority of messages that the team handles.

The other problem is that messages have to have some reasonable retention period. Devices are not always active or online. Likewise, you probably do not care about knowing that the time is up for the meter you parked at 3 months ago. While the server does enforce a `TTL` on accepted messages, push message providers tend not to be very diligent about ensuring that messages have an appropriate Time To Live. Instead, they use the default max TTL of either 28 or 30 days[3].

Somewhat complicating things, DynamoDB does not tell you when it drops a record. This makes doing things like tracking message delivery reliability VERY difficult, since many messages will go into storage and disappear forever. 

Complicating things even more, several years ago Mozilla ended it's contract with AWS and found a better price with Google Cloud Platform (GCP). GCP does not offer DynamoDB, but instead has their own NoSQL database called BigTable. The two share very little similarity. This is where a good deal of effort was made to abstract the data storage system allowing for new storage engines to be used. A benefit of this is that the team could now use Postgres as a potential storage system, but the cost was still prohibitive for the system, however folk running push as a stand-alone service, or unable to use GCP for various reasons, could find it a more valuable option.

It's my recommendation that while premature optimization is the root of all evil, modular programming is the kindness you extend to yourself in the future.

## The Language problem

As noted earlier, Autopush originally was written in Python (2.7 to be specific). While this did make for a very quick implementation, Python was _not_ really able to handle the sorts of loads that the team were throwing at it. Eventually the decision was made to switch to a different language, and after some deliberation and Proof of Concept work, the team initially chose Go. At the time Go was still reasonably new, and the team hit several functional problems, including surprisingly high memory usage for the Websocket TLS termination, as well as some concerns around the way that channels were implemented which caused some duplication of messages. 

Other languages were considered. One of [the languages in the lead](rust.md) was the early versions of Rust. Rust had shown itself very capable of handing much of what the team needed, and the team had access to most of the folk working on the the language. Even with a few rougher bits, the Push team was able to make a working implementation of Autopush quickly[5], and reduce the machine cost by 66%. 

There were still bouts of pain as language features changed and grew. Leadership grew increasingly frustrated that Push developers had to often significantly refactor the code to handle the new features and changes, such as async programming, language feature deprecations, and other turbulence from being near the cutting edge. Sadly, Push may have been one of the reasons that leadership soured on the idea of running rust services, which is a shame, since rust is a fantastic language for backend services.

## Abuse

There are lots of ways that one could abuse Push, and folk are endlessly creative about how they do that. This is not to say that these are always malicious. People are amazing at using things the way that they want to, rather than the way that you design them. Complicating things are some of the things the team do to reduce Mozilla's knowledge of how things work. I already noted that Mozilla doesn't require VAPID headers for the sender, and does quite a bit internally to make it difficult to trace a message from sender to recipient. It's certainly possible to do it, but requires doing many lookups that are not tied to indexes and other complications.

That said, there are tools that are available to see how much traffic give UAIDs may have. Generally, we'll see a given UAID have one or two messages a week. Sometimes, active UAIDs might see a few notifications a day. There are some UAIDs, however, that get hundreds of messages day, and one UAID that was getting dozens of notifications per minute. Clearly, that's abusive. 

The other problem is that Autopush can't really check to see if a given connection is a version of Firefox or not. Mozilla, generally, doesn't restrict services to only versions of Firefox partly because it's really, really hard to do that. Things can lie. An app can send a valid firefox UserAgent string, or look at the code to determine how to generate a bearer token, or any of a number of other things. In addition, the team didn't want to impose any restrictions on Push so the team couldn't require that users have a Firefox Login or other limiting factor. Since the team couldn't impose any verifiable restriction, the team dropped any restriction. 

While I mentioned it previously, I'll also note that VAPID does not enforce _who_ is sending, just that the party sending the notification is the same one that the user granted permission to, and that's optional. A VAPID `sub`, or submitter contact, can have any, valid contact URL. This could be a `mailto:fake@example.com` or a URL like `https://example.com/fake`. You could even use those exact values. Autopush does not care. The only real "requirement" is that the message be "encrypted", and even that is not really checked. It's very difficult to check entropy. The best the team can do is look for required header values, check that they look valid-ish, and presume that things are above board. You could use fake values and send plain-text message bodies if you really wanted. The Autopush server doesn't care. The Push Client on the browser _does_ care and will discard anything that is not correctly encrypted, but, again, a fake client would also not care quite as much. Push also presumes a level of good faith on the part of the folk using it. This trust can easily be abused. 

For what it's worth, we've seen a few folk do fishy things with Push and then give up, probably because the cost of doing so is not really worth the pay off. It's a terrible Command & Control system because it's exceptionally easy to block. 

## Summary

Autopush is a tool made of it's time and of it's requirements. I generally didn't like talking about it outside of Mozilla mostly because I recognized that it's mostly a specialty project. Chances are _EXCEPTIONALLY_ good that you will _not_ need to build or manage anything like Autopush. There are some lessons that can apply to any project, though, and I'd probably suggest:

1) **Understand the problem you're trying to solve.**
Resist the urge to dive in and start coding. Spend the time understanding the problem space. Build prototypes. Understand where the bottlenecks can be. I'd even go so far to say that for a major system like this, write up proper requirements, as in "I will have component X, it's inputs will be 1, 2, 3, and it's outputs will be 4, 5, 6". Build it on paper before you build it in code. Don't wave your hands at anything, have answers. As a bonus, this will also allow you to divvy up code into teams, so that one group can work on one element and know how it fits together with another team.

2) **Have both unit and integration tests**
This is particularly key for anything that needs to talk to something else. Ideally, write the integration tests in a language other than what you're writing the code in. This can expose things like string errors, byte ordering problems, binary structure problems, etc. (For instance, python tends to be FAR more forgiving about `base64` than, well, lots of other languages. You may or may not need to accommodate for that.)

3) **Build for your future, dumber self**
Resist the urge to be "clever", write things simply, and add comments. Presume that whoever reads this code just woke up at 3AM because the server is on fire and the boss is screaming that they need updates RIGHT NOW. That future person may be you and they will have unkind words for your clever, "self-documenting" code. 

4) **Privacy is cost effective, but comes at a price**
Privacy scales amazingly. You don't have to pay for storage, subpoena processing, legal reviews, and a host of other complications. In addition, it preserves user privacy. The down side is that you're essentially "flying blind". You have no idea how your service is being used. You can measure things like general activity and throughput, but business folk want to see things like "Cost per User" and "Return on Investment" and those are really hard to justify with a shrug. In Autopush's case, the team made the argument that the value of the service was feature comparability with other major browsers, essentially "Well, all the cool kids have it!" Later, the team were able to use it as a channel platform for some additional functions like fast TLS certificate updates, "Send Tab" to device functions, and other things. Having the ability for the server to send a trusted message to the browser is surprisingly useful. Still, it's worth knowing the price of privacy, which absolutely should be part of #1. 

5) **Be nice to your SRE**
This, hopefully, goes without saying. Just as you have skills and talents as a software developer, all the other folk who are working in your organization have their own skills and talents. Some may feel they have opinions about things they have no knowledge about, and you're fine to listen but not implement those suggestions, but you should be willing to seek out information and recommendations for things you may not know intimately. Your Operations / Systems Reliability Engineers are wizards at keeping massive fleets of boxes running efficiently in a cost effective way. Trust me, they have very valid suggestions on what sort of options you should use when building things. Likewise, they're not there to mop up your mistakes. SREs will happily kill your mistakes, but not mop them up. Your goal as a dev should be to make sure that every SRE who is assigned to support anything you've built can sleep through the night. I will add that this will also make your life easier too. 

6) **Plan for abuse**
The internet is not kind. The internet will do terrible things given the slightest opportunity. The internet will never read the instructions, follow the API or make sure integers are unquoted. The internet are toddlers that will absolutely press the red, shiny, candy-like, reality destruction button. This is not because they're malicious. They have their own jobs and distractions and they just want to get to the next task in that very long list. Be kind. Likewise, think about how what you built could be abused by some of the worst people that you know. You cannot stop them, but you can make it harder for them to be malicious so that they use something else. While I noted that there were a few instances of abuse with Push, those were fairly limited and the "blast circle" for each was tiny. 

Hopefully, this document helps you understand some of the lore that lead to the decisions around why AutoPush was written and works the way it does. It's undoubtedly incomplete, probably wrong about a few historical statements, and is undoubtedly opinionated. For what it's worth, it was written after the author had been away from Mozilla for several months. 

 -- _jr conlin_
   _former developer of Autopush_

---

[1] Because Mozilla has limited money, they are ALWAYS looking for ways to save money. After the first dot com crash, and before AWS came about, there were a LOT of servers and disks that were being auctioned off as part of bankruptcy sales. Mozilla scored a bunch of those for pennies on the dollar and rolled them into the Sync servers. Unfortunately, they soon realized _why_ those machines were so cheap as having them to high read/write operations would cause them to fail, spectacularly and violently in at least two cases. Machines might last for a month, or they might last for a few hours. For what it's worth, I have dozens of salvaged drive magnets from old, hideously expensive 2TB drives that failed. That sort of scar tissue lingers, so team members pretty much built for failure with everything they did.

[2] I am more of a fan of perceived speed than actual speed. Originally, I argued that the Push servers should be polled every 5 minutes or whenever they get focus, with a floor of checking no more than every 60 seconds. Product wanted near instantaneous delivery so that folk can do things like send a tab to themselves and have it appear "immediately". I noted that this would not be cheap, but product insisted, so that's what Mozilla built. 

[3] The specification says that messages should be retained for approximately 1 month. Mozilla chose 30 days as the max TTL, and Google picked 4 weeks (28 days). Both systems will adjust the max TTL to fit what their max is, so you could set the TTL to 100 years and it would still get reset to whatever the system will tolerate.

[4] I often heard "Why are you spending time building a database layer for a database the team will never use?" from my management and leadership. My answer was "you need to build something three times before you know what elements need to be in the abstraction. This version is the second that lets me know what parts go into the third that we'll use." I still took a fair bit of heat for doing that, but I have to admit, being able to tell my next manager "Oh, I can have that new data layer ready for you in a week" was kind of nice. (I spent most of that week just cleaning up code and adding comments.)

[5] "quickly" is doing a bit of heavy lifting here. The work still took months for a pair of developers to complete while other team members focused on keeping the existing version operational. Management was eager for the work to end, but the team strove to make sure that the function of the new code was complete and verified. The team is thankful that management was able to compromise and recognize the value that the changes were going to bring over the following years. 
