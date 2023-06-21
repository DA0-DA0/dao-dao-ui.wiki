## Introduction

DAO DAO is a blockchain application. What this means is that the DAO's existence
and core logic (voting, managing money, etc.) are guaranteed by a blockchain.
The data lives on the blockchain, and the data is updated by logic in smart
contracts running on the blockchain. This replaces the traditional "backend" API
server used by [web2](https://ethereum.org/en/developers/docs/web2-vs-web3)
applications.

In order to offer all features supported by the [DAO DAO
webapp](https://daodao.zone), DAO DAO manages many services that do not live on
the blockchain (also known as off-chain). DAO DAO's infrastructure is detailed
below.

## Blockchain

The smart contracts that run on a blockchain can be found in the
[dao-contracts](https://github.com/DA0-DA0/dao-contracts) repository. The code
IDs of the deployed contracts can be found in each release on the [releases
page](https://github.com/DA0-DA0/dao-contracts/releases) of that repo.

## Next.js

The frontend is written using Next.js in TypeScript and hosted on
[Vercel](https://vercel.com/). The code can be found in the repo you're
currently viewing, or [here](https://github.com/DA0-DA0/dao-dao-ui) if for some
reason you're not.

The DAO DAO frontend is mostly served statically, but there are a few serverless
API functions that handle:

- retrieving data from the indexer (with a private token)
- uploading images and NFT metadata to [NFT.Storage](https://nft.storage/) (with
  a private token)
- resetting the page cache for a DAO when a proposal is executed

## Indexer

DAO DAO uses a custom-built [CosmWasm](https://cosmwasm.com/) indexer that
indexes the state of smart contracts on the blockchain. It can be found
[here](https://github.com/NoahSaso/wasmd-indexer). The indexer is deployed on a
[https://www.digitalocean.com/](DigitalOcean) droplet.

### Search

DAO search uses a [Meilisearch](https://www.meilisearch.com/) instance hosted on
a [https://www.digitalocean.com/](DigitalOcean) droplet. The Meilisearch indexes
are populated by the indexer.

Example code that uses the
[meilisearch](https://www.npmjs.com/package/meilisearch) npm package can be
found
[here](https://github.com/DA0-DA0/dao-dao-ui/blob/d734263aed2494087b41fe0743faebbbd3cadb0b/packages/state/indexer/search.ts).

If the example code above is insufficient, the [Meilisearch search
docs](https://docs.meilisearch.com/reference/api/search.html) are the best place
to look for usage instructions.

`value.contractAddress` and `value.proposalCount` can be filtered, and
`blockHeight` and `value.proposalCount` can be sorted.

#### Connection Info

Host: `https://search.daodao.zone`

API Key: `420b1cae24ffc324a766566813feca6940727ae1a41aa6a1c8d408bae7a1cdfd`

Indexes:

| Name           | Description          |
| -------------- | -------------------- |
| `daos`         | DAOs on Juno Mainnet |
| `testnet_daos` | DAOs on Juno Testnet |

## Profiles

DAO DAO profiles, which simply map a name and NFT-owned image to a secp256k1
public key used by the [Cosmos
SDK](https://docs.cosmos.network/v0.46/basics/accounts.html#keys-accounts-addresses-and-signatures),
are managed by a [Cloudflare Worker](https://developers.cloudflare.com/workers)
running [pfpk](https://github.com/DA0-DA0/pfpk). The repo's README contains API
docs which explain how to retrieve a profile, update a profile, and search for
profiles with a name prefix.

## Payroll

DAO DAO supports various payroll structures, but only one requires an off-chain
service: retroactive compensation. A [Cloudflare
Worker](https://developers.cloudflare.com/workers) runs
[retroactive-compensation-cf-worker](https://github.com/DA0-DA0/retroactive-compensation-cf-worker),
which manages the survey cycle wherein submissions are accepted and then rated
by DAO members before a proposal is proposed on-chain to the DAO. The frontend
code that uses this API can be found
[here](https://github.com/DA0-DA0/dao-dao-ui/tree/development/packages/stateful/payroll/adapters/Retroactive).


## KVPK

Some features simply need access to a key-value store attached to a given
wallet. An authenticated location to store tiny pieces of state to provide a
seamless cross-browser experience for a given identity. DAO DAO uses a
[Cloudflare Worker](https://developers.cloudflare.com/workers) running
[kvpk](https://github.com/DA0-DA0/kvpk), which simply wraps the a [Cloudflare KV
Store](https://developers.cloudflare.com/workers/runtime-apis/kv) to provide
authenticated access. This works with a secp256k1 public key used by the [Cosmos
SDK](https://docs.cosmos.network/v0.46/basics/accounts.html#keys-accounts-addresses-and-signatures).

Examples of data stored in this KV:
- DAOs being followed by a wallet
- Transaction presets on the Me page

## Inbox

To maintain an event inbox for a wallet, DAO DAO uses a [Cloudflare
Worker](https://developers.cloudflare.com/workers) running
[inbox-cf-worker](https://github.com/DA0-DA0/inbox-cf-worker). The indexer sends
events to this worker that are relevant to show in the inbox. The user can then
clear events from the inbox once they have read them.

## Emailer

We use [AWS SES](https://aws.amazon.com/ses/) for sending emails, which imposes a rate limit of emails per second. To ensure we remain below this limit while still allowing the indexer and inbox to queue emails as soon as events occur, we created a [Cloudflare Worker](https://developers.cloudflare.com/workers) running [emailer-cf-worker](https://github.com/DA0-DA0/emailer-cf-worker) that functions as a queue. It dequeues emails in batches and sends them, respecting the rate limit (which initially was set to 14 emails/second).

## Notifier

We use a [Cloudflare
Worker](https://developers.cloudflare.com/workers) running
[notifier-cf-worker](https://github.com/DA0-DA0/notifier-cf-worker) that operates as the middleman between the indexer and the inbox. Sometimes, a single indexer event needs to send notifications to many wallets. The notifier's primary job is to locate everyone that should be notified, and then add the same notification to all of their inboxes. It typically does this by performing an additional query, either to the indexer or the KVPK service explained above.

For example, when a proposal is created, the indexer only triggers one event, but we need to notify everyone following that DAO. So, the indexer tells this notifier, and the notifier asks KVPK which wallets follow the DAO. Then, the notifier adds the proposal created notification to each inbox for every wallet. The inbox may also forward that notification to the emailer service explained above if on a per-wallet basis if they have email setup.

## Checkmarks

Checkmark identity verification is managed by a [Cloudflare Worker]
(https://developers.cloudflare.com/workers) running
[pending-checkmarks-cf-worker](https://github.com/NoahSaso/checkmark/tree/main/pending-checkmarks-cf-worker).
This handles authenticating private keys and managing the verification process
with the identity verification provider. It verifies payments and controls the
wallet that can assign checkmarks.

## WebSockets

A [Cloudflare Worker](https://developers.cloudflare.com/workers) running [websockets-cf-worker](https://github.com/DA0-DA0/websockets-cf-worker) is responsible for receiving webhooks from the indexer and forwarding them to the UI to notify when events occur. This is used to refresh data on proposal state changes and votes.
