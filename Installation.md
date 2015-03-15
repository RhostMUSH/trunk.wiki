# Requirements
RhostMUSH is a Linux or Unix based server software that runs as a daemon on the host.  In order to build this software, you will need the bare minimum of the ability to run 'make' commands.  Package requirements are as follows:
* make (compiling the code)
* openssh (for SSL connection support)
* git (to clone the source and maintain patches)

You will need a stable host and access to open a single port number of your choice on the firewall.  Most games choose a number between 1000 and 9999, by convention.  

# Installing
To begin, you will run the following command in a directory that will house your game:

   > **git clone https://github.com/RhostMUSH/trunk Rhost**

This downloads the latest stable version of the code, bringing with it all patches and scripts, documentation and support tools that you will need.

# Building
Once the clone has completed, you should have a directory named Rhost.  You may 'mv' this to rename it something more suitable, if you wish.  Moving inside that directory, you will find a README.LAYOUT that explains the directories that you see.  From this directory, you will mostly be concerned with the Server directory that houses the majority of the files you will interact with.

  > **cd Server**

In this directory you will want to look at README.first file.  This is a step-by-step instruction set on how to run your game.  It is useful as a local copy of these instructions.

  > **make confsource**

This is a menu-driven configuration command that allows you to customize the build of your game.  Options you may want to select (other than the defaults):
  * 5  (%c is selected by default, but choose %x as well for MUX/TM3 compat)
  * 9  (if you want $commands to require the COMMAND flag)
  * 16 (if you want a wider WHO listing like older versions of MUX)
  * 22 (if you're converting a TinyMUSH3 or TinyMUX/MUX2 flatfile)
  * 24 (if you have issues with -lssl not being found)
  * B3 (for 64 character attribute names)
  * B6 (select 8K for Penn/MUX2/TM3 default, up to 32K.  64K is network intensive)
  * B5 (will be autoselected if you choose 8K or more.  Pick this anyway)
  * B4 (if you have sqlite libraries and wish to use this)

Once you are done making your selections, hit 'r' to begin the compile process to build the codebase.

You will be asked if you wish to edit the configuration text file (game/netrhost.conf), and if yes, it will open an editor for you.  You can read through this file to get an idea of the most commonly changed configuration items, but for advanced users, the conf.h file in the src directory will provide more insight on options.

Be sure to, at minimum, edit the port and debug_id parameters.  This is the TCP port that you decided on, and have configured your server's firewall to allow traffic through.

When finished, you can choose to allow the script to start your game for you, or not.  If you elect to do more configuration before starting, then you will be able to start the game with:

> **./Startmush**

Connect to the game as follows:

> **co Wizard Nyctasia**


# tl;dr
For the more experienced, a more concise listing:
> **git clone https://github.com/RhostMUSH/trunk Rhost**

> **[mv Rhost <name>]**

> **cd Rhost/Server**

> **make confsource**

> **./Startmush**

> **co Wizard Nyctasia** 