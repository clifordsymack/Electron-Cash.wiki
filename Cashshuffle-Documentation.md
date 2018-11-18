# Cashshuffle plugin

## Overview

Cashshuffle plugin contains the number of parts:
1. `coin_shuffle.py` - this section implement coinshuffle protocol
2. `messages.py` - this section implement class for making messages for interaction with cashshuffle server and other players
3. `coin.py` - the routines for working with blockchain 
4. `crypto.py` - the routines for cryptographics issues
5. `commutator_thread` - the routines for making communication between server and client
6. `client.py` -  this part rely for integration of cashshuffle with Electron-cash wallet
7. `qt.py` - implements plugin GUI and general plugin (as a part of Electron-cash) logic
8. `servers.json` -  list of servers for shuffling
9. `messages_pb2` - automatically generated file from protobuf specification. It is used only indirectly via `messages.py`



