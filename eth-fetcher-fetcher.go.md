# fetcher.go breakdown


Package fetcher contains the block announcement based sychronisation.

The announce object contains the hash and number of the block being announced. It also includes the header of the block for partial completion (headers can be fetched first, but body can be empty, since it's possible to have no transactions).

It will also include the fetch header and fetch body method of the peer to get the necessary data. Header can only be fetched individually, but body can be fetched in batches.

## State machine

    Q: How does fetcher keep track of the states of announcements from remote peers?



## Adding to queue

    Q: What is inject? 

Inject represents a schedules import operation. It contains the origin of the peer and the complete block to be added to the blockchain.

It's related to the enqueue method. Calling the enqueue will first check the count of the peer announcements first to avoid getting DOS. The blocks must be in the valid block range. The difference between the received block and the current (local) chain height (received block number less chain height) must be between -7 and 32 (max uncle distance and max queue distance). If the difference is zero, it means the chain height is exactly the same as block number.

If the distance is out of range, the block is discarded. Else, it will be added to the queue map cache to prevent deduplicating of import. The announcement count of the peers will be added, and the block will be added to the queue, whereby the most recent block numbers will have the least priority (-block number).

## Filter tasks

There are two filter tasks, header filter and body filters. They are responsible for fetching the headers and body that is required by the fetcher only.

When headers arrived from the peers, they need to be filtered first. Headers that are not completed here are returned and sent to the downloader. 
