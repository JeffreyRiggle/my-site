---
title: 'Rites of passage'
date: '2026-12-12'
---

Given the last two entries one might think I would write more about graphics programming. However I can't have people thinking I am anything other than a generalist. Seemingly out of nowhere I got the itch to build my own IRC server. Apparently according to some random person on reddit in a thread about installing IRC servers I am participating in a rite of passage. I guess I just hit this rite way later than the average developer. As with basically all my projects this took a couple of turns and was to refine some learning. In this case the goal was continued focus on using C with minimal imports while optimizing for as few allocations as possible.

## Remembering IRC

The last time I used IRC before the project would have been sometime around 2005. I figured the first thing to do would be to try using IRC again. However I assumed this would be a bit of a pain and I would find no one doing it. I just assumed services like discord and slack replaced IRC. Shockingly [mIRC](https://www.mirc.com/about.html) which was the client I was used in the past is still going strong. However, I don't use windows anymore and didn't want to use wine so I decided to look around for new clients. Eventually I stumbled on [WeeChat](https://weechat.org/) which I found quite enjoyable.

Go on to talk about running an IRC server (inspircd), then connecting to libera.

## IRC Specification

Talk about RFC's and IRCv3

## Building the IRC Server

Talk about mac build, platform abstraction, linux build, constraints.

## Monitoring the server

Talk about dtrace

## Load testing

Talk about load testing