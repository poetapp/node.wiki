This is a work in progress.

Instead of timestamping individual claims every one second, we want to group claims and time stamp a group of claims only once every `n` minute(s).

## Requirements

- batch *n* claims per transaction
- each claim should still have its own IPFS hash
- prevent claims from being lost in the batched timestamping process
- automated testing?

## Batching with IPFS Directories

IPFS allows multiple files to be added to be wrapped by directory, the directory will have a hash of its own.

Directories are immutable, so each time we push a new file to the directory we create a new directory that contains the previous claims + the new claim and a new directory hash.

### Creating a Transaction

#### Original Idea

Save all incoming claims into the database, and then in one command add them all to IPFS with the wrap-in-directory option to give us back a directory hash so we can time stamp it.

The issue with this idea is that requires saving the claims to the database, and could be very expensive to push all the claims to IPFS at once.

#### Next Idea

As claims come in, we push them to IPFS get a hash back, then add the claim hash to the directory so that we are not trying to push all the claims to IPFS at once.

Directories are immutable, so we get back a new directory hash each time we push a file to it. We will want to store the current directory hash in the database. We don't want to store the hash in memory because if the node crashes or gets shut down the hash will be lost along with any claims that have yet to be time stamped.

Because the process of adding a claim to a directory returns a new hash, we need to make sure we are never adding more than a single claim to the directory at once.

After *n* minutes, we will timestamp the latest directory hash onto the blockchain.

After we have successfully time stamped the directory hash we should set it to null in the database. Setting it into null in the database lets us know we need to create a new directory the next time a claim is requested.

**This idea has some issues**  
- race condition, as claims come into the node, if 2 or claims are being added to the directory at the same time, the last claim to finish wins and the other claims would be lost.
- it would require more complexity, such as adding a queuing system for claim hashes to be added to a directory. But even then, I have yet to figure out how to prevent lost claims during the timestamping process. There will be milliseconds or seconds during which a directory is in the progress of being time stamped on the blockchain, if a claim is added to the directory at this point it will be lost.


#### Better Idea

Instead of storing a current directory hash in the database, we store the awaiting claim hashes in the database. Then when the time stamp interval happens we grab all the waiting claim hashes and push them all to a directory and time stamp the directory hash.

**Flow**

- when a claim comes into the node, we push it immediately to IPFS and get a hash back.
- we store the claim IPFS hash in the database in a collection of 'claims awaiting timestamping'
- when its time to "timestamp", we grab all the available claim hashes, add them to a directory synchronously using promises or something similar.
- when then "time stamp" the resulting directory hash on the blockchain
- then on the success of the blockchain transaction, we remove or mark as completed only the claims we just time stamped in 'claims awaiting timestamping' collection.

**The benefits of this idea is**   
- claims can continuously flow in, and be added to the 'claims awaiting timestamping' collection
- claims are immediately stored into IPFS
- at the time of time stamping, we are only linking claim hashes to the directory, not doing all the work of loading each full claim into IPFS
- if an error, accidental or purposeful shutdown of the node happens claims hashes remain in the database until a successful blockchain transaction occurs.
- we don't have timing issues where 2 claims may be added to the directory at one time.


### Syncing Nodes

#### Original Idea

In order to sync nodes, we will need to adjust the process just slightly for directories.

In the current code, the node scans each block for poet transactions, each transaction has a hash that relates to an individual claim.

The only difference now is that the hash may be a directory instead of an individual claim.

We can handle this by using the IPFS API endpoint `file/ls`, it will return an object that tells us if its a directory or file.

**Handling a file** ( individual claim )   

If the hash is for an individual claim, we use the current flow just like now.

**Handling a directory**   

If the hash is a directory, I think we can simply grab all the claim hashes from it and add them to the DB entry collection via the `Storage/ClaimControllers/download` method to be downloaded individually. 

We then mark the directory's entry as complete so we don't keep retrying.

Are there any issues with this idea? Would there be any benefit to placing directory hashes entries into their own DB collection? 

#### Next Idea?

## Testing

How can we use automated testing to verify that this works and continues to work?


# Useful IPFS API notes

## Create an empty directory

```bash
curl "http://localhost:5001/api/v0/object/new?arg=unixfs-dir"
```
```json
{"Hash":"QmUNLLsPACCz1vLxQVkXqqLX5R1X345qqfHbsf67hvA3Nn"}
```

## Add claim

```bash
curl -F file=@one.txt "http://localhost:5001/api/v0/add"
```
```json
{"Name":"one.txt","Hash":"QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz","Size":"12"}

```

## Use hashes to add a claim to a directory

`/api/v0/object/pach/add-link?arg=[DIRECTORY_HASH]&arg=[CLAIM_NAME]&arg=[CLAIM_HASH]`

```bash
curl "http://localhost:5001/api/v0/object/patch/add-link?arg=QmUNLLsPACCz1vLxQVkXqqLX5R1X345qqfHbsf67hvA3Nn&arg=claimName&arg=QmapoNeQhJxjMDWstx27etyxMNLU4MtkDk8BMfyHRao8P8"

```
results in a new hash

```json
{"Hash":"QmRGwgCcxnFNzfMQRwn64L5RwyLLQ4Y3d88R2QZYq9YQ3n"}
```

## Inspect file/directory info

**File Example**

```bash
curl "http://localhost:5001/api/v0/file/ls?arg=QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz"
```
```json
{
  "Arguments": {
    "QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz": "QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz"
  },
  "Objects": {
    "QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz": {
      "Hash": "QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz",
      "Size": 4,
      "Type": "File",
      "Links": null
    }
  }
}
```

**Directory Example**

```bash
curl "http://localhost:5001/api/v0/file/ls?arg=QmXW9CKrjK22UpQTrPrE9zKdRf9EigvoQZgCXGYi5zQbwu"
```
results in

```json
{
 "Arguments": {
   "QmXW9CKrjK22UpQTrPrE9zKdRf9EigvoQZgCXGYi5zQbwu": "QmXW9CKrjK22UpQTrPrE9zKdRf9EigvoQZgCXGYi5zQbwu"
 },
 "Objects": {
   "QmXW9CKrjK22UpQTrPrE9zKdRf9EigvoQZgCXGYi5zQbwu": {
     "Hash": "QmXW9CKrjK22UpQTrPrE9zKdRf9EigvoQZgCXGYi5zQbwu",
     "Size": 0,
     "Type": "Directory",
     "Links": [
       {
         "Name": "one.txt",
         "Hash": "QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz",
         "Size": 4,
         "Type": "File"
       },
       {
         "Name": "two.txt",
         "Hash": "QmapoNeQhJxjMDWstx27etyxMNLU4MtkDk8BMfyHRao8P8",
         "Size": 4,
         "Type": "File"
       }
     ]
   }
 }
}
```


