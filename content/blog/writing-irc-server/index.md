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

Let's take this from the top. RFC 1459 laid a comprehensive ground work for IRC guided by an IRC Server being in production for four years. In this we find out that IRC uses a text format to form a client server relationship over TCP. This text format has commands from clients and optional responses using numeric identifiers from servers. The protocol is intended to be async so clients should not be waiting on a response for every command they send. The commands/responses in the protocol are `\r\n` terminated. In this we find the key concepts are users, channels and servers. Users have nicknames and must provide additional information to connect includinng in some cases a password. Users can also have flags to control state. These flags include things like invisible and away. Additionally a user could be an operator which has special permission to manage the server. On the channel side, a channel is a group of users that can talk to each other. A channel has different modes such as password protected (+k), a moderator, and an ability to set a topic. Finally we have the server the shape of this protocol calls for a spanning tree of servers that handle the scale of the users. This RFC is an interesting read as it is self aware of its limitations calling out scaling and quirks of the protocol. It also fixates on the need for non-blocking IO and it is pretty easy to see the lineage between this type of work and NodeJS. Additionally it is a relic of the time, there is a sense of humor I do not see that often in modern RFCs. Including references to "Ronnie Reagen" and "Angel" inviting a user to a "#Dust" channel. As a last little nugget on this RFC it referenced a server version 2.8 and I was able to track down the source code that would have been relevant at the time of this RFC being written [here](https://nic.funet.fi/pub/unix/irc/server/Old/).

Seven or so years later this one RFC was split into four. This effort seems to have been lead by [Christophe Kalt](https://datatracker.ietf.org/person/Christophe%20Kalt) after years of managing IRC servers. At this point we have an architecture, channel management, client protocol, and server protocol RFC. Amoung these the archiecture is mostly an informative summary of what already happened in RFC 1459. In the channel management RFC efforts had been made to extend channel modes, reduce channel collisions with a new "safe channel" `!` type, and provide anonymity with anonymous channels. The client protocol RFC was largely a rehash of all the commands in RFC 1459, dated jokes and all. In this RFC a few new commands are introduced. These are primarily focused on services which are a new concept. Finally in the server protocol RFC most things remain unchanged with the notiable differences being around services and the ability to have compressed messages between servers. Largely this edition brings the new feature of "safe channels" in an effort to solve one of the prior issues. However largely given the desire for backwards compatability the core issues remain unsolved.

The most recent update to the specification comes from [Richard Hartmann](https://github.com/RichiH) with RFC 7194 close to 25 years after the original RFC. This RFC is very short and specifies that TLS/SSL for IRC should happen on port 6697. The most amusing bit of this edition is the acknowledgement that IRC server implementations "vary wildly".

Now that we have the history lets take a look at some examples.

### User and Nickname established
Message sent to client
```
USER alice 0 * :Alice Mary\r\n
NICK Angel\r\n
```

Response from server
```
:irc.example.com 001 Angel :Welcome to my cool network Angel!~Alice@localhost\r\n
```

### User joins a channel and sets a topic but doesn't have permission to set topic
Client requests
```
JOIN #tcp-rocks\r\n
TOPIC #tcp-rocks :UDP is better!\r\n
```

Server rejection
```
:irc.example.com 482 Angel #tcp-rocks : You have insufficient channel rights
```

TODO animation


## Building the IRC Server

Now that we know the basics let's get down to building. To get started I created a basic abstraction so that I could have many different "platforms" with the same core IRC logic. This allowed me to implement IRC using Kqueue as a driver in Mac, while supporting different modes Linux (more specifically Ubuntu) and what I called a REPL. The repl version was basically just a command prompt to test different use cases. To pull this off an IRC header was created and different implementations would provide a platform header. Here is an example from the REPL case

**irc.h**
```c
#ifndef IRC_H
#define IRC_H

// TRUNCATED 
int process_user_data(user_t* user, tcp_buf_t tcp_buffer);
int get_client_index(int fd);
void disconnect_user(int fd);
#endif
```

**platform.h**
```c
#ifndef PLATFORM_H
#define PLATFORM_H

#include "irc.h"

void send_response_to_user(user_t* user, char* res_buffer, int message_length);

#endif
```

**repl_irc.c**
```c
// Includes truncated
#include "irc.h"
#include "platform.h"

int fd = 1;

void send_response_to_user(user_t* user, char* res_buffer, int message_length) {
    printf("Sending to %s: %s", user->nick, res_buffer);
}

void add_user() {
    printf("Adding user %d\n", fd);
    users[next_user_slot].fd = fd++;
    users[next_user_slot++].host_name = strdup("127.0.0.1");

    if (YAIRCS_USER_CONNECTED_ENABLED()) {
        YAIRCS_USER_CONNECTED(next_user_slot);
    }
}

void dc_user() {
    int fd;
    printf("User fd:\n");
    if (scanf("%d", &fd) != 1) {
        printf("Invalid fd");
        return;
    }

    disconnect_user(get_client_index(fd));
}

int main() {
    char buffer[512];

    while (1) {
        printf("Provide command:");
        if (fgets(buffer, sizeof(buffer), stdin) == NULL) {
            continue;
        }

        char *save_ptr = NULL;
        char* cmd = strtok_r(buffer, " ", &save_ptr);

        if (strcasecmp(cmd, "exit\n") == 0) {
            break;
        }

        if (strcasecmp(cmd, "connect\n") == 0) {
            add_user();
        } else if (strcasecmp(cmd, "disconnect\n") == 0) {
            dc_user();
        } else if (strcasecmp(cmd, "send") == 0) {
            int fd = atoi(strtok_r(NULL, " ", &save_ptr));
            char* command = strtok_r(NULL, "", &save_ptr);

            tcp_buf_t req = {0};
            req.body = command;
            req.len = sizeof(command);

            int client_index = get_client_index(fd);
            if (process_user_data(&users[client_index], req) != 0) {
                printf("Closing session for %d\n", users[client_index].fd);
            }
        }
    }

    return 0;
}
```

Doing this allowed me to test a bit faster and allowed me to do basic validation tests without connecting two clients doing a test and restarting. Admittedly this might have been easier with a test framework and using c++ but where is the fun in that.

A fair amount of work I had around this was using fixed size user and channel buffers to set constraints and then enforce those. If I wanted a system better built for "internet scale" I would have probably used a link list structure over the `user_t` and `channel_t` types I had. What was neat was building the system this way ment that I had a pretty good understanding of memory pressure required and my server never ended up using more than 256MB of RAM at any point during my tests, but we will get into that more later.

After getting the basics working I had fun talking to myself across two computers but eventually that got old and continually complying to a lengthy specification seemed less enticing for a service I had no intention to productionize.

## Monitoring the server

Now just because I didn't want to productionize the server didn't mean I didn't want to test it like a production server. One of my secondary goals for this project was to finally use [DTrace](https://dtrace.org/). I had been curious for a while but never put it into practice.

Starting with the basics I immediately saw the promise of the solution. It immediately made me wish I had access to it when I was working in windows on TCOM applications. Alas pre-windows 10 era this was not an option and I missed out on an amazing tool. A huge kudos to the fine folk a sun that made this system. Now praise aside I cannot say I loved the treatment I got in Mac when using it. Just attempting the basics you run into issues because Mac doesn't trust you enough by default to monitor syscalls. Getting around that was fine but the real slap to the face was when I attempted to use it in Ubuntu. I was not prepared for the fragmented ecosystem of tracing tools like bpftrace and SystemTap. Sorry I just don't want to learn your system that is close to but not quite dtrace. This experience made me wonder if one of my former colleagues was right all along, maybe BSD is the superior operating system after all.

Ranting about operating systems aside getting into dtrace was easy and in the end I was able to create a few probes and scripts to help me understand my system. These included a few probes to track user and channel counts as well as a script to give me details on how long different message processing events took.

**probes.d**
```d
provider yaircs {
    probe process_user_data_entry(int client_fd, const char* msg);
    probe process_user_data_exit();
    probe channel_created(int total_channels);
    probe channel_removed(int total_channles);
    probe user_connected(int total_channels);
    probe user_disconnected(int total_channles);
};
```

**track.d**
```d
#pragma D option quiet
dtrace:::BEGIN {
    max_channels = 0;
    max_users = 0;
}

pid$target:yaircs:process_*:entry {
    self->ts[probefunc] = timestamp;
}

pid$target:yaircs:process_*:return
/self->ts[probefunc]/ {
    this->elapsed = timestamp - self->ts[probefunc];

    @calls[probefunc] = count();
    @avg_ns[probefunc] = avg(this->elapsed);
    @max_ns[probefunc] = max(this->elapsed);

    self->ts[probefunc] = 0;
}

yaircs*:::channel_created  {
    max_channels = arg0 > max_channels ? arg0 : max_channels;
}

yaircs*:::user_connected  {
    max_users = arg0 > max_users ? arg0 : max_users;
}

yaircs*:::process_user_data_entry  {
    printf("%s(%d, \"%s\")\n", probefunc, arg0, copyinstr(arg1));
}

dtrace:::END {
    printf("---------RUN OVER---------\n");
    printa("%-32s %@12d %@12d %@12d\n",
        @calls, @avg_ns, @max_ns);
    printf("Max users: %d, Max channels: %d\n", max_users, max_channels);
}
```

With this instrumentation available it was time to take on the next big challenge.

## Preparing a load test

Now that we have a functional server, some monitoring code and some benchmarks we can go on to load test what we have written. Now there are a lot of ways to conduct a load test like this but I have found that the fastest on ramp is [locust](https://locust.io/). With locust we can write our test cases in python an run them at scale. The one minor problem is that by default locust has abstractions for HTTP and not TCP. However this is easy to get around by adding a TCP user type from which your tests can derrive from.

Initially to get started I just wanted to make sure I had test code that would work and a server that wouldn't crash so I started at a small scale with silly tests and worked up from there. My first test just had a user set its user name and nickname then continued to change its nickname over time.

```python
# Imports omitted
class NickTest(User):
    wait_time = between(0.5, 2)

    def on_start(self):
        host_str = self.host or "127.0.0.1:6667"
        host, port = host_str.rsplit(":", 1)
        self.client = TcpClient(host, int(port), self.environment.events)
        # logic to set user and nickname

    @task
    def set_nick(self):
        selected_nick = generate_nick()
        self.send(f"Nick {selected_nick}\r\n".encode())
```

After ramping that up to 100 concurrent users with basically no latency I moved on to the next test, creating channels. In this case users would repeatedly create channels and set topics on those channels and leave the channels.

```python
@task
    def create_channel(self):
        selected_channel = generate_channel()
        selected_topic = generate_message(10)

        print(f"Creating channel {selected_channel} with topic {selected_topic}")
        self.send_and_wait(f"JOIN {selected_channel}\r\nTOPIC {selected_channel} :{selected_topic}\r\n".encode())

        print(f"Leaving channel")
        self.send(f"PART {selected_channel} :{generate_message(1)}\r\n".encode())
```

This was the first test where I started to see issues. Due to my desire to have fixed limits on channels this exposed some indexing issues with my channels code. In this code I would shuffle the channels to avoid allocations and frees of a channel pointer. However admittedly I still needed to free channel related strings. This lead to some segfault issues that I ended up having to clear up. After many iterations I ended up with something like this.

```c
void free_channel(channel_t* channel) {
    // Free strings on channel
    
    channel_t* last_channel = &channels[--next_channel_index];
    *channel = *last_channel;
    *last_channel = (channel_t){0};
}
```

After I got that test working without issue at around 100 or so users it was time to test sending messages between users. To pull of that test I wrote some locust code that was far from idiomatic. This code managed many users under one "user class". In this case a single test would spawn many TCP sockets, then set the user and nick names on all of those clients and finally connect them all to a single channel. From there the test was just a bunch of PRIVMSG commands.

```python
# Modified for readability.
class ChannelActivityTest(User):
    def on_start(self):
        self.clients = []

        for _ in range(randint(2, 10)):
            client = TcpClient(host, int(port), self.environment.events)

    @task
    def send_message(self):
        message = generate_message(randint(1, 5))

        self.send(
            self.clients[randint(0, len(self.clients) - 1)],
            f"PRIVMSG {self.channel_name} :{message}".encode()
        )
```

This exposed my next issue. For commands like LIST and NAMES you can have a large number of bytes required and may need to send multiple TCP packets to get all of the data to the client. I was doing some naive and poorly concieved string management here and that lead to multiple segfaults. This diff probably shows it best.

```diff
-        message_length += snprintf(
+        int bytes_used = snprintf(
            res_buffer + message_length, sizeof(res_buffer) - message_length,
-            ":%s %03d %s %s %d: %s\r\n",
+            ":%s %03d %s %s %d : %s\r\n",
            server_name, RPL_LIST, user->nick,
-            channel.name, participant_count, channel.topic
+            channel.name, channel.participant_size, channel.topic
        );

+        // We overflowed the buffer with channel data
+        if (bytes_used >= sizeof(res_buffer) - message_length) {
+            send_response_to_user(user, res_buffer, message_length);
+            message_length = 0;
+            bytes_used = snprintf(
+                res_buffer, sizeof(res_buffer),
+                ":%s %03d %s %s %d : %s\r\n",
+                server_name, RPL_LIST, user->nick,
+                channel.name, channel.participant_size, channel.topic
+            );
+
+            // Just not our day
+            if (bytes_used == -1) {
+                fprintf(stderr, "Failed to write bytes on channel listing");
+                return;
+            }
+        }
+
+        message_length += bytes_used;
```

Once I finally got that working it was time for the real test. In this case I would go back to a user centric test and each user would choose a random action from the following: JOIN, TOPIC, LIST, PING, PART, and PRIVMSG. To make this match what I was seeing in Libera I made a handful of "hot" channels where users would be more likely to connect to a few channels when they joined. This caused tests to evantually converge such that all users on a long enough time frame would likely be on one of these channels at the same time. 

Doing this exopsed a couple more string memory management problems. However there was one wall that was bothering me. I know an idealized test does not involve running the test and server on the same machine but this was how I was originally testing the problem. This was causing a strange issue I found that once I hit around 600 TCP connections I would hit a mystery wall where sockets would start getting dropped and the server activity around sending TCP messages would get very congested. This congestion would case a send command on a TCP socket to take an upwards of 12 seconds. Now this wasn't setting well with me, even with 1000 concurrent users I shouldn't even be close to socket or file decsriptor exhaustion.

```bash
ulimit -Sn # ~1050000
ulimit -Hn # unlimited
```

After banging my head against a wall for a while on this one I was finally reminded of this important tidbit from the RFC 2812

> If the message contains a valid command, as
   described in later sections, the client should expect a reply as
   specified but it is not advised to wait forever for the reply; client
   to server and server to server communication is essentially
   asynchronous by nature.

Unfortuantely my test code was violating this assumption on the same machine as my server code and it was backing up message throughput. After a little refactoring and some changes like this one we where up and running with 1000+ users.

```diff
-        self.send_and_wait(f"JOIN {channel_name}\r\n".encode())
+        self.send(f"JOIN {channel_name}\r\n".encode())
```

## Results of testing

TODO testing

## Wrap it up already

DO it