# Overview

Refer to this troubleshooting guide if you suspect that the LCC Wallet isn't working as expected.

# Contents

* ["Connecting to Peers" Status Message](#connecting-to-peers-status-message)
* [Slow \"Synchronising with network\"](#slow-synchronising-with-network)
	* [Antivirus Conflicts](#antivirus-conflicts)
	* [Bootstrap\.dat](#bootstrapdat)
	* [Manually Add Nodes](#manually-add-nodes)

# "Connecting to Peers" Status Message

If the LCC Wallet seems to be "stuck", showing a "Connecting to peers" message in the bottom status bar, it indicates that there is a network problem. After confirming that the rest of your network works as expected (for example, open a browser and search for something in Google to test this), investigate the following possible causes:

* Firewalls: the LCC Wallet needs to be able to connect to remote nodes to download the blockchain, and other nodes need to connect to it to do the same. Ensure a local software firewall (usually supplied by the Operating System) or a hardware firewall (on the router that connects your local network to the Internet) are not blocking this process. You can configure them to allow port `tcp/8333` and, if your hardware firewall supports it, enable [Universal Plug & Play](https://en.wikipedia.org/wiki/Universal_Plug_and_Play) for the LCC Wallet, using the command line argument, `LitecoinCash-Qt --enable-upnp-default`.
* Microsoft Windows Concurrent Connections Limit: Windows has a maximum remote connections limit of 20. If you're running other software, like a P2P file-sharing client, the combination of the two may prevent the LCC Wallet from working correctly, or optimally.  Consider closing any other software that uses the network like this until the LCC Wallet is fully synchronised.

# Slow "Synchronising with network"

## Antivirus Conflicts

Antivirus software can slow the synchronisation process, so it is sometimes beneficial to add an exception to it for the LCC Wallet binary and/or its data files.

## Bootstrap.dat
_Not generally recommended._

The LCC 8.5GB bootstrap file contains the LTC blockchain up to the LCC fork. It was mostly useful immediately after the fork, to speed up LCC Wallet synchronisation when there were only a few nodes on the network to synchronise with. As the network has become established, and more wallets come online, this has become less of a concern. Now, the LCC Wallet performs an equally good job as any other P2P software. 

Thus, in the majority of cases it is _not_ required to download the bootstrap. However, it may be useful as part of a troubleshooting process to resolve synchronisation problems.

The bootstrap file can be downloaded from the following source.

| Source  | Download | SHA256 Checksum|
|---------|----------|----------------|
| Torrent | [bootstrap.dat.zip](https://litecoinca.sh/downloads/bootstrap.torrent) | 6d82f09061f45a2dad8f81e16db83ef714244eab318cb0b54db7a7e6e5d80ea8 |

It's important to verify the checksum before installing it, to confirm that the file has not been corrupted during download. 

Unzip the file, and place it in the Litecoin Cash `blocks` directory:

| Platform | Path   |
|----------|--------|
| Windows  | `%appdata\LitecoinCash\blocks\` (`%appdata%` is typically an alias for `C:\Users\YOUR-USER-NAME\AppData\Roaming\`) |
| OS X     | `~/Library/Application Support/LitecoinCash/blocks/` |
| Linux    | `~/.litecoincash/blocks/` |


# Manually Add Nodes
_Not generally recommended._

The `litecoincash.conf` file's `addnode` directive provides a list of LCC full node services and their locations. It was useful just after the fork but, when the network was less established.  It is rarely required now, as the LCC Wallet locates these services automatically.

The following list is just an example of the addnode syntax.  For an up-to-date list of nodes, click on the `node list` button next to your LCC Wallet version on [this page](https://chainz.cryptoid.info/lcc/#!network).
 
```
addnode=100.34.159.96
addnode=100.4.219.171
addnode=101.98.26.197
addnode=103.100.220.38
addnode=104.162.204.80
addnode=107.167.5.91
addnode=108.44.252.149
addnode=[2001:0:5ef5:79fb:343a:3359:9c0e:cf4f]:62458
addnode=[2001:0:9d38:6abd:30a3:d24:7257:1b62]:62458
addnode=[2001:0:5ef5:79fb:4c0:1c6b:bfaa:7d71]:62458
addnode=[2001:0:5ef5:79fb:2431:906:e7d2:2abb]:62458
```

