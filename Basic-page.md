## Introduction

Hi, this project is extended version original [Teamspeak3-server-managment](https://github.com/Taronyuu/Teamspeak3-server-manager) by [@Taronyuu](https://github.com/Taronyuu/). <br>
I added MusicBot integration, exact [TS3AudioBot](https://github.com/Splamy/TS3AudioBot) by [@Slamy](https://github.com/Splamy).

## Requirements

Your own VPS, homemade dedicated server (for example over DDNS).<br>
This tutorial will be based on Debian 9 Stretch.<br>
Some knowledge about Laravel, Python, work with terminal.

## Set-up

It's not quite too easy... but possible.

1. Install and run basic TS3 server ([PL](https://shinsec.pl/instalacja-teamspeak-3-na-serwerze/) | [EN](https://www.vultr.com/docs/how-to-install-teamspeak-3-server-on-debian-9-stretch)).
2. Download and configure Music Bot ([Docs](https://github.com/Splamy/TS3AudioBot#suggested-first-time-setup)).
3. After you install all stuff, you have to add simple script in Python ([Details](#Scripts)).
4. It is time to clone this repo and install ([installation](https://github.com/Taronyuu/Teamspeak3-server-manager#installation) the same).
5. Use and have fun!

## How it works?

Laravel app communicate with python sockets server and running detached Tmux session with Slamy Bot instance.
Code isn't beautiful, and it far from "good practices" but works.




