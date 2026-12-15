---
title: 'Rites of passage'
date: '2026-12-12'
---

Given the last two entries one might think I would write more about graphics programming. However I can't have people thinking I am anything other than a generalist. Seemingly out of nowhere I got the itch to build my own IRC server. Apparently according to some random person on reddit in a thread about installing IRC servers I am participating in a rite of passage. I guess I just hit this rite way later than the average developer. As with basically all my projects this took a couple of turns and was to refine some learning. In this case the goal was continued focus on using C with minimal imports while optimizing for as few allocations as possible.

## Remembering IRC

The last time I used IRC before the project would have been sometime around 2005. I figured the first thing to do would be to try using IRC again. However I assumed this would be a bit of a pain and I would find no one doing it. I just assumed services like discord and slack replaced IRC. Shockingly [mIRC](https://www.mirc.com/about.html) which was the client I was used in the past is still going strong. However, I don't use windows anymore and didn't want to use wine so I decided to look around for new clients. Eventually I stumbled on [WeeChat](https://weechat.org/) which I found quite enjoyable.

Armed with a client I decided to run an existing server locally just to see what it took to get one started. Not so suprizingly there are a lot of different options and many that can easily be installed with a package manager like homebrew. For my quick and dirty test I used [inspircd](https://www.inspircd.org/). Getting this running was quick and easy and before I knew it I was sending messages between two of my computers.

The last thing I wanted to do before getting into this was just see how active the IRC community was. From what I can tell [Libera](https://libera.chat/) is pushing IRC and has a large community. I figured to get a sense of the type of max scale you might need to handle you should compare against that community. Checking in on their servers I could see on average their max global user count was around 30k, their max active users was around 2k, the total number of channels was around 7k with the most active channels having around 2k users, and a majority of the channels had less than 25 users in them.

## IRC Specification

So if we want to build an IRC server we should probably read the literature first or at least glance at it. As best as I can tell the origin of IRC started in 1988 in Finland when [Jarkko Oikarien](https://www.kumpu.org/). If you are interested in it's history [this blog](http://daniel.haxx.se/irchistory.html) seems to be the most comprehensive source out there. Focusing less on the history and more on the specification the first specification was [RFC 1459](https://www.rfc-editor.org/info/rfc1459/), which has since been superceeded with [RFC 2810](https://www.rfc-editor.org/info/rfc2810/), [RFC 2811](https://www.rfc-editor.org/info/rfc2811/), [RFC 2812](https://www.rfc-editor.org/info/rfc2812/), [RFC 2813](https://www.rfc-editor.org/info/rfc2813/), and [RFC 7194](https://www.rfc-editor.org/info/rfc7194/). Efforts have been made to consolidate this information into [W3C](https://www.w3.org/) style specification in the [Modern IRC Client Protocol](https://modern.ircdocs.horse/) championed by the [IRCv3](https://ircv3.net/) working group. One of the current members of the charter [Val Lorentz](https://valentin-lorentz.fr/) even seems to be pushing forward a [WPT](https://web-platform-tests.org/) equivalent for IRC [irctest](https://dashboard.irctest.limnoria.net/index.xhtml).

Let's take this from the top. RFC 1459 laid a comprehensive ground work for IRC guided by an IRC Server being in production for four years. In this we find out that IRC uses a text format to form a client server relationship over TCP. This text format has commands from clients and optional responses using numeric identifiers from servers. The protocol is intended to be async so clients should not be waiting on a response for every command they send. The commands/responses in the protocol are `\r\n` terminated. In this we find the key concepts are users, channels and servers. Users have nicknames and must provide additional information to connect includinng in some cases a password. Users can also have flags to control state. These flags include things like invisible and away. Additionally a user could be an operator which has special permission to manage the server. On the channel side, a channel is a group of users that can talk to each other. A channel has different modes such as password protected (+k), a moderator, and an ability to set a topic. Finally we have the server the shape of this protocol calls for a spanning tree of servers that handle the scale of the users. This RFC is an interesting read as it is self aware of its limitations calling out scaling and quirks of the protocol. Additionally it is a relic of the time, there is a sense of humor I do not see that often in modern RFCs. Including references to "Ronnie Reagen" and "Angel" inviting a user to a "#Dust" channel.


Seven or so years later this one RFC was split into four. At this point we have an architecture, channel management, client protocol, and server protocol RFC. TODO figure out what if anything changed here...

## Building the IRC Server

Talk about mac build, platform abstraction, linux build, constraints.

## Monitoring the server

Talk about dtrace

## Load testing

Talk about load testing