# Claim Batching

Instead of timestamping individual claims every one second, we want to group claims and time stamp a group of claims only once every `n` minute.

## Requirements

- batch *n* claims per transaction
- each claim should still have its own ipfshHash
- prevent claims from being lost in the batched timestamping process

### Batching with IPFS Directories

IPFS allows multiple files to be added to be wrapped by directory, the directory will have a hash of its own.

Directories are immutable, so each time we push a new file to the directory we create a new directory that contains the previous claims + the new claim and a new directory hash.

#### Creating a Transaction

Directories are immutable, so we get back a new directory hash each time we push a file to it. We will want to store the current directory hash in the database. We don't want to store the hash in memory because if the node crashes or gets shut down the hash will be lost along with any claims that have yet to be time stamped.

Because the process of adding a claim to a directory returns a new hash, we need to make sure we are never adding more than a single claim to the directory at once.

After *n* minutes, we will timestamp the latest directory hash onto the blockchain.

After we have successfully time stamped the directory hash we should set it to null in the database. Setting it into null in the database lets us know we need to create a new directory the next time a claim is requested.

##### Idea 1 - sync add a group of hashes to dir

Collection: 'claimHashesAwaitingTimestamping'

Add a group of claim hashes to the directory at all in one sequence, then timestamp the directory.

This allows the claim to be saved already in IPFS, we are just linking the hashes of the claim to a directory.

- Store claim hashes in the database that are waiting to be time stamped.
- Timestamp on a *n* minute interval
- When time stamping, grab all awaiting hashes, add them to the directory using async pipe because the API only allows 1 item to be added to the directory at a time.

After successfully timestamping, we remove the time-stamped hashes from `claimHashesAwaitingTimestamping` collection are not time stamped from the database.


##### Idea 2 - queue hashes that need to be added to a dir
As claims come in, we put them in IPFS, get back a hash, put the hash in queue to be added to a directory that will be time stamped.

- claim is requested
- add the claim to IPFS
- store the IPFS in the database in a collection that is waiting to be time-stamped added to the directory
- 

- directory service
  - find a claimHash waiting to be added to the directory
  - get the current directory hash
  - add the claimHash to the directory
  - update the current directory hash
  - repeat

- grab our latest directory hash from the database
 - if the directory hash is null, we use add with wrap-with-directory=true
 - if the directory hash is a string, we push the claim into the directory
 

Questions
- Can we add more than one claim at a time with add-link? this might enable a simpler solution by grabbing a group of claims hashes and adding them all at once.




#### Syncing Nodes

In order to sync nodes, we will need to adjust the process just slightly for directories.

In the current code, the node scans each block for poet transactions, each transaction would have a hash that relates to an individual claim.

The only difference now is that the hash may be a directory instead of an individual claim.

We can handle this by using the API endpoint `file/ls`, it will return an object that tells us if its a directory or file.




I need to check and see if `file/ls` downloads the full claims into the local IPFS instance.

If it does, then we can use the same retry system and then map the individual claim hashes to their claimId/ipfsHash pairs and publish as we currently do.

If it does not, then we will need to figure out how we handle retry attempts of directory and claim hashes and how to get the full claims into the local IPFS instance.

##### Handling a file

##### Handling a directory

#### Testing

How can we test that this works?


## Useful IPFS API notes

### Create empty directory

```bash
curl "http://localhost:5001/api/v0/object/new?arg=unixfs-dir"
```
```json
{"Hash":"QmUNLLsPACCz1vLxQVkXqqLX5R1X345qqfHbsf67hvA3Nn"}
```

### Add claim

```bash
curl -F file=@one.txt "http://localhost:5001/api/v0/add"
```
```json
{"Name":"one.txt","Hash":"QmUB9Nr7RpqNYQpyh4W9r3RQNttiPQ6BQ9iQLkw9LztJFz","Size":"12"}

```

### Use hashes to add claim to a directory

`/api/v0/object/pach/add-link?arg=[DIRECTORY_HASH]&arg=[CLAIM_NAME]&arg=[CLAIM_HASH]`

```bash
curl "http://localhost:5001/api/v0/object/patch/add-link?arg=QmUNLLsPACCz1vLxQVkXqqLX5R1X345qqfHbsf67hvA3Nn&arg=claimName&arg=QmapoNeQhJxjMDWstx27etyxMNLU4MtkDk8BMfyHRao8P8"

```
results in a new hash

```json
{"Hash":"QmRGwgCcxnFNzfMQRwn64L5RwyLLQ4Y3d88R2QZYq9YQ3n"}
```

### Inspect file/directory info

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


