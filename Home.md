# Base Installation
There is an ansible playbook now available that you may use to install RhostMUSH.  It will do everything for you.
You must have ansible installed on the server to run the playbook.

To use, just type:
                 ansible-playbook rhostinstall.yml

You only need the yml file to automatically pull down and install, configure, and launch RhostMUSH.

# RhostMUSH Server

Welcome to the new home for the RhostMUSH Server project.  Here, you will find not only the source code for arguably the best MUSH server around, but also repositories for submitted softcode and guides on getting started with your own game project.

RhostMUSH is very much similar to the likes of PennMUSH and TinyMUX, two other very well-supported and popular codebases.  There are differences, of course, most of which are transparent to your players, but very evident and useful to you, as the game administrator.

Rhost is designed from the ground up to have security in mind.  It is heavily protected against game-crippling denial of service attacks that will down other codebases, as well as giving you, the game creator, tools and commands at your disposal to not only identify such malicious attempts, but block them entirely from affecting your game.  From the fundamental levels of 'Bits' (of which Rhost has several, with a different philosophy), through the supplemental ability to grant @powers to those who need it as well as blocking specific powers from their use, to the extensive methods of security attribute access, commands and underlying hard commands for your own needs and design.

Explore further, and if you have questions or issues, you can join the development site at: 

> telnet **[rhostdev.mushpark.com 4201](telnet://rhostdev.mushpark.com:4201)**

You may also, if you wish, access to help online via the web.  We try to keep this updated but it may be a few releases behind.

### Normal help (non-wizard)
> [help](http://rhostmush.com/autohelp/help.html)

### And wizard help
> [wizhelp](http://rhostmush.com/autohelp/wizhelp.html)

We also have a sandbox, where everyone who connects is set full Wizard (Immortal) on connect.  This is a great way to learn Rhost without having one of your own to toy with.  This instance will be periodically reinstalled, so do not expect to have anything be persistent, including your login.

### RhostMUSH Sandbox Testing
> telnet **[rhostmush.com 1066](telnet://rhostmush.com:1066)**

# MUSH/MUD Clients
The following clients are suggested for Mushing purposes

You can find information on available clients and what each offers.
> [client comparisons](https://en.wikipedia.org/wiki/Comparison_of_MUD_clients)

These are our base suggestions.  Read with a grain of salt.

## Clients for Unix
### Tinyfugue
> [tinyfugue](https://github.com/ingwarsw/tinyfugue) -- Test based (CLI) client.  Great for consoles/Xterms

## Clients for MS Windows
### MUSHClient
> [mushclient](http://www.gammon.com.au/mushclient/) -- Graphical (GUI) client.  No longer supported.
### ZMud
> [zmud](http://www.zuggsoft.com/page.php?file=zmud/zmudinfo.htm) -- Graphical (GUI) client.
### CMud
> [cmud](http://www.zuggsoft.com/index.php) -- Graphical (GUI) client.

## Clients for MAC
### Atlantis
> [atlantis](http://www.riverdark.net/atlantis/) -- Graphical (GUI) client.

## Clients for Android
### Blowtorch
> [blowtorch](https://play.google.com/store/apps/details?id=com.happygoatstudios.bt&hl=en_US)  -- Graphical (GUI) client.

## Clients for iPhone
### Mudrammer
> [mudrammer](https://apps.apple.com/us/app/mudrammer-a-modern-mud-client/id597157072) -- Graphical (GUI) client.

## Multi-OS
### Mudlet
> [mudlet](https://www.mudlet.org/) -- Graphical (GUI) client.  More MUD oriented.
### Potato
## Potato
> [potato](https://github.com/potatomushclient/potato) -- Graphical (GUI) client.  More MUSH oriented.