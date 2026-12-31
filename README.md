# Hi, I'm Sausij

Software engineer in crypto, serial trencher and RuneScape veteran. Mostly institutional staking, data pipelines, and self-custody wallets and infra.

## Stuff I've worked on

**Staking**
- Delivered non-custodial Ethereum staking for enterprise customers through a new staking API
- Built a non-custodial Solana staking API, plus a pipeline that measures what stakers earn from MEV and protocol rewards
- Forked the Teku consensus client to pull per-validator rewards and penalties straight from the node, for more granular data in as close to real time as possible

**Protocol integrations and indexing**
- Forward deployed engineering with DeFi teams on Solana, EVM and Cosmos, shipping integrations on tight deadlines
- Built custom indexing for various protocols and chains, designing around each one's account model, contract events and RPC limits so it would scale
- Came up with and built a service that runs customers' own code against on-chain events, so they can build notifications from whatever data they need

**Wallets**
- [Frame](https://github.com/floating/frame) (desktop Ethereum wallet): helped build the backend that indexes and serves users' balances and positions, made token permits readable before signing, and shipped features and fixes across the app
- Blockchain.com: built the backends that let users hold and send Solana, Stacks and Stellar assets from their own self-custody wallets, and helped build NFT trading into the web wallet
- Also at Blockchain.com: cut a transaction out of every ETH and ERC-20 deposit by removing the need for a separate sweep, across both the client and backend

Usually writing TypeScript, Rust or Python, with some Solidity and Move.

These days, also a professional wrangler of AI agents.

hireme@henlo.to
