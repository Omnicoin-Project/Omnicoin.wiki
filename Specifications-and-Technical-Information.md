Specifications:
===============

**Name:** OmniCoin (OMC)


**Total Coins:** 13,371,337

**Block Time:** 180 Seconds

**Difficulty Retarget:** Kimoto's Gravity Well before block 150,000. Dark Gravity Wave after block 150,000. Retargets every block.

**Coins Per Block:** 66.85

Reward Half: 100010 blocks, or roughly 208 days


###Ports: 

**RPC** - default: 4873 or testnet: 14873

**P2P** - default: 4872 or testnet: 14872


###Technical Info:

**Address Version:** 115 (0x73)

**Magic Bytes:** \0xd4\0xcb\0xa1\0xef

**Algorithm:** Scrypt

###Custom Addresses
_If you want to generate a custom OMC address using vanitygen, use this command:_

`vanitygen -X 115 oPattern`

_(Replace Pattern with whatever you want at the start of your address.)_

###URI Scheme
Omnicoin URIs are formed with an Omnicoin address and some optional parameters, such as amount and label.
Example: <br />
`omnicoin:oMeshU9A7psVWNajjzdogeaRmY2xaGMuRA?amount=100&message=donation&label=MeshCollider`

The team are working on having Omnicoin-qt, OmniLite and Electrum clients supporting the URI scheme.

###Setting up nodes
- [Windows VPS](http://www.hackforums.net/showthread.php?tid=4221189)
- [Unix VPS](http://www.hackforums.net/showthread.php?tid=4212850)