# Overview

The **Litecoin Cash (LCC) Wallet** (referred to as simply **_LCC Wallet_** in this guide), is a full-node wallet that forms the foundation of the Litecoin Cash network. This guide explains how to install it and get it running.

# Contents

* [Download](#download)
* [Installation](#installation)
* [Configuration](#configuration)
	* [Configuration File \(litecoincash\.conf\)](#configuration-file-litecoincashconf)
	* [Configuration Options](#configuration-options)
* [Command Line](#command-line)
* [Usage](#usage)
	* [Console](#console)
	* [Status Bar](#status-bar)
* [Troubleshooting](#troubleshooting)



Not only does it allow you to send and receive the LCC cryptocurrency, and to check your current LCC balance, it performs a vital function to maintain the network, by downloading and distributing the LCC blockchain. It does this just like a peer-to-peer (P2P) file-sharing client; downloading the parts of the chain (ie blocks) that it needs, and sharing the parts that it already has, until its version is complete. It then continues to provide missing parts for other LCC Wallets run by other people on the network.

The LCC Wallet source code is available for anyone to review, and to allow developers to contribute. It's developed and staged to our Bitbucket [l8team/litecoincash](https://bitbucket.org/l8team/litecoincash) repository, and synced with our Github [litecoincash-project/litecoincash](https://github.com/litecoincash-project/litecoincash) repository every time we release a new version.

# Download

The LCC Wallet installer is available for download from the official Github `litecoincash-project` repository under the [Releases](https://github.com/litecoincash-project/litecoincash/releases) tab.

# Installation

Run the LCC Wallet installer.

By default, the LCC Wallet binary will be installed to one of the following locations.

| Platform | Path |
|----------|------|
| Windows  | `%programfiles%\LitecoinCash\LitecoinCash-Qt` (`%programfiles%` is typically an alias for `C:\Program Files\`) |
| OS X     | `/Applications/LitecoinCash-Qt.app/Contents/MacOS/LitecoinCash-Qt`                                             |
| Linux    | ?? |

Start the application, and let it fully synchronise. Be aware that this can sometimes take a _very_ long time (in some cases, days, depending on the computer and Internet connection), but it will display its progress and estimated time to complete. If you need to shut down or restart your machine while the it's synchronising, quit the LCC Wallet first and let it close cleanly. 

Data files will be created in the following directories.

| Platform | Path |
|----------|--------|
| Windows  | `%appdata\LitecoinCash\` (`%appdata%` is typically an alias for `C:\Users\YOUR-USER-NAME\AppData\Roaming\`) |
| OS X     | `~/Library/Application Support/LitecoinCash/` |
| Linux    | `~/.litecoincash/` |

# Configuration

## Configuration File (litecoincash.conf)

An optional configuration file named `litecoincash.conf` can be manually created in one of the following directories (it's not created by default).

| Platform | Path |
|----------|--------|
| Windows  | `%appdata\LitecoinCash\litecoincash.conf` (`%appdata%` is typically an alias for `C:\Users\YOUR-USER-NAME\AppData\Roaming\`) |
| OS X     | `~/Library/Application Support/LitecoinCash/litecoincash.conf` |
| Linux    | `~/.litecoincash/litecoincash.conf` |

## Configuration Options

The template below shows some of the commonly-used `litecoincash.conf` configuration options.  For changes to take effect, save the file, quit the LCC Wallet and start it again.

Warning: Always let the LCC wallet close by itself, to ensure that it does so cleany, and none of its working files are damaged. This should only take a few moments.

~~~
# Use a SOCKS4 proxy
proxy=ip_address:port

# Add peers to download the LCC blockchain. This should not be necessary, as peers are discovered automatically. 
addnode=ip_address:port

# Force a rescan
# Useful when the wallet balance doesn't update after importing a private key
# Change value to `1` to enable
rescan=0
~~~

# Command Line

The LCC Wallet binary can be started with optional arguments from the command line.

Display a list of all the available command line arguments

`LitecoinCash-Qt -?`

Start with [Universal Plug & Play](https://en.wikipedia.org/wiki/Universal_Plug_and_Play) enabled. If your local hardware firewall supports it, this can enable it to allow remote wallets to pass through to connect to the LCC Wallet network service. 

`LitecoinCash-Qt --enable-upnp-default`

Force a rescan to search for transactions in the LCC blockchain. This is useful after importing a private key, if the expected balance isn't displayed.

`LitecoinCash-Qt -rescan`

A full list of arguments is also available from the LCC Wallet's menu, `Help > Command line options`.

# Usage

## Console

The LCC Wallet console can be accessed via the menu `Help > Debug window > Console`.

## Status Bar

Along the bottom of the LCC Wallet is a status bar. To the left, messages appear showing when there's important network activity. The icons on the right allow some settings to be changed by mouse click, and provide the useful information the mouse pointer is hovered over them.

# Troubleshooting

See our [Troubleshooting](Troubleshooting) guide if the LCC Wallet is not working as expected. 


