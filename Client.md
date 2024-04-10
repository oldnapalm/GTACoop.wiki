# Requirements

- Grand Theft Auto V
- .NET Framework 4.8
- [ScriptHookV](http://www.dev-c.com/gtav/scripthookv/)
- [ScriptHookVDotNet](https://github.com/scripthookvdotnet/scripthookvdotnet/releases/tag/v3.6.0)

# Finding your game folder

To start with the installation you must find your game folder, this is where you will be installing the files.

## Rockstar Games Launcher

- Open the Rockstar Games Launcher and go to the settings tab.
- Find 'Grand Theft Auto V' in the sidebar.
- Click on 'Open' under 'View installation folder'.

## Steam

- Open Steam and go to your library.
- Right-click on 'Grand Theft Auto V' and under 'Manage' select 'Browse local files'.

# Installation

- Make sure you downloaded and installed ScriptHookV and ScriptHookVDotNet from the requirements.
- Download the [latest](https://github.com/oldnapalm/GTACoOp/releases/latest) version of the mod.
- Create a folder `scripts` in your game folder.
- Extract all the files in the scripts folder.

# Troubleshooting

There are two error logs you can referrer to for troubleshooting errors. The _ScriptHookVDotNet.log_ located in the game folder will contain errors related to loading or crashing of the mod. For other errors you can use the mod _error.log_ located in `%localappdata%\cgmp\gtacoop`.

# Usage

If you are new to GTA Coop this should give you some information on getting started.

## Menu

The menu is the main interface for the GTA Coop mod, here you can connect to servers or change your settings. To open the menu press `F9` ingame, this will open the menu in the upper left corner.

## Server browser

The server browser is a list of public servers on the master server. You can open the server browser by selecting it in the menu.

There is also a LAN server browser under the LAN option in the menu, this will display all servers in your network.

## Connect

To connect to a server manually you can enter the IP address, port and password in the menu, after you can click Connect to connect to the server.

## Network info

The Show Network Info option under settings adds the the current download, upload and ping to your screen.

## Keys

- `T` - Chat
- `Z` - Players list
- `G` - Enter vehicle as passenger

# FAQ

## Nothing happens when I press F9 ingame

Make sure you followed the installation instructions carefully and you did not forgot to install any requirement.

## I receive "Error: Menu not opened yet" when I press F9

This is a message from the Menyoo mod, it conflicts with the `F9` keybind. Either change the Menyoo keybind or the GTA Coop keybind in `clientSettings.xml`.

## Why does it say 100 servers listed while I only see 10 servers?

The number of servers listed is the actual number of online servers listed, the server you see in the browser are only the servers you can actually reach. If you see no server at all that might indicate a network issue.

## Can I use LSPDFR with GTA Coop?

The two mods can be installed and used simultaneously, however GTA Coop does not sync callouts or similar. You will be able to see your friend and peds they interact with, but you will not be able to interact with their peds.

## When I open the server browser nothing happens or the mod crashes

> NOTE: This question is from 2018, and has been fixed ever since. If you still encounter this you might be running an older version and should update your client. Newer version already default to the right master server and do no longer crash when the master server is offline.

You are using the wrong master server, to fix this go into client settings and change the master server to `https://master.gtacoop.com`.
