#tx_journal.go

Q: What is a journal?
A: A diary to record transactions  chronologically. 

Q: Why does ethereum has a journal
A: Ethereum keeps a journal of transactions to survive node restarts.

Q: Where is it stored?
A: The journal will be stored in the filesystem in the path defined by the user.

Q: When is it called?
A: When the crashed node restarts, the journal will be loaded and the contents (transactions) will be added into the transaction pool.

Q: When are transactions added to the journal?
A: TBD

Q: How to journal deal with stale (not latest) data?
A: Through rotation, which will take current transactions from the transaction pool and replacing the current journal with it.

