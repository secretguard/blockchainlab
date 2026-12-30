<div align="center">

# Blockchain Learning Lab

**Change one block and watch the whole chain break.**

A free, interactive demo of how hashes hold a blockchain together. It runs in your browser with no sign-up.

### [▶ Open the lab](https://blockchain.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab)

[![Blockchain Learning Lab preview card](og.png)](https://blockchain.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab)

</div>

## Try this

1. Open the lab. It starts with a small chain of valid blocks.
2. Edit the data in **Block 1**, for example by changing the amount Alice pays Bob.
3. Watch its hash change, and see what happens to the blocks after it.
4. Add a block with the **+** button and try again.

Before you scroll on, answer this: why does changing an old block affect every block after it, and what would an attacker have to do to hide the change?

## What it teaches

- How a SHA-256 hash changes completely when its input changes slightly
- How each block stores the hash of the one before it
- Why that makes tampering easy to spot

This is a teaching model. It leaves out mining, consensus and the network.

## Run it locally

It is one HTML file. Clone the repository and open `index.html`. You need an internet connection, because the hashing library and icons load from a CDN.

## Author

Built by [Sarath G](https://sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab), application security consultant and trainer. See [all the free security labs](https://labs.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab), or start with the [cybersecurity roadmap for beginners](https://sarathg.me/start.html?utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab). For advice on your own path, [book a free 15-minute call](https://meet.sarathg.me/?type=scoping&focus=1&utm_source=github&utm_medium=referral&utm_campaign=readme-blockchainlab).
