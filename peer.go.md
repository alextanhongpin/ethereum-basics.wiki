# peers.go

Peers are active nodes that are connected to you. 

A manager will handle the connection and communication between peers. To ensure connected peers are valid, the following must be true:

- the protocol version
- the genesis chain
- the network id

This is done through handshake.

Each peer exposes a set of API that can be sent through the transport.

Peers read events from other peers and write events to other peers.

Peers can be added by the protocol manager, and malicious peers can be removed too.

Each peer exposes method that are useful for querying the peer:
- broadcast()
- close()
- Info() returns the peer information
- Head() retrieves the copy of the peer metadata
- SetHead() set the head hash
- MarkBlock() marks a block as known for the peer
- MarkTransactions() marks a a transaction as known for the peer
- SendTransactions() p2p.Send transactions to peers
- AsyncSendTransactions() sends the transaction to a queue channel, which will execute the actual delivery
- SendNewBlockHashes() send new block announcemnets
- AsyncSendNewBlockHash() sends the block hashes to a queue channel, which wil lexecute the actual delivery to the peer
- AsyncSendNewBlock() sends the block to the queue which will execute the actual delivery
- SendNewBlock() sends the blocks to the p2p peer

Peer set is a list of peers, and it has the following methods:

- len returns the len of peers
- handshake initialize and validate the peers connection
- peersWithoutBlocks returns the peers without blocks
- peersWithoutTx returns the peers without transactions
- bestPeer returns the peer with the highest difficulty
- Close() disconnects all peers
- Peer() returns a peer by id
- regsiter() adds a peer to the peer set
- unregister() removes a peer from the peer set

Some examples of read:
- peer info, which contains the version, total difficulty and the head


Some examples of write:
- sending transactions
- sending new block hashes (a.k.a. announcements)
- sending new blocks
- sending block headers
- sending block bodies
- sending node data
- sending receipts rlp
- sending body rlp
- requesting one header
- requesting headers by hash
- requesting headers by numbers
- requesting bodies
- requesting node data
- requesting receipts




Additionally, peers can mark transactions/headers they have received to prevent DOS and reduce noise.

