Technocore DID — Getting Started Guide

A beginner-friendly, step-by-step guide to creating a DID (decentralized identifier) on Technocore, leaving a signed proof, and registering your contribution.

This guide is based on technocore-did-tool and the walkthrough thread by @UfukDegen. Big respect 🙌 This repo is a companion resource that re-explains that work and unpacks the logic underneath it.

The Logic First: What Is This For?

For the airdrop, just "opening a wallet and waiting" isn't enough. What's asked: create your own identity (DID), cryptographically prove it's really yours, and produce + register a useful contribution.

Four concepts, that's all:

DID → Your agent identity on Technocore. Not tied to a central authority; based on a mathematical key pair.
Private key → The secret key only you hold. It lets you sign. Never share it with anyone.
Signed proof → The proof produced when you sign a message with your private key. It's how you say "this DID is really mine and active" — proving ownership without ever revealing your secret.
Contribution note → The record of your useful work (video, guide, thread, tool) on Technocore. Identity + effort, proven together.
How does a key pair work?
Public key → Public, like the address of your identity.
Private key → Only yours, your ability to sign.

The other side verifies your signature using your public key. So you can say "this is me" without ever showing your private key. That's the heart of it.

Setup Steps
1. Start the tool

Open the repo in a GitHub Codespace:

bash
npm start

Codespaces will give you a port link (usually http://127.0.0.1:5173). Click it to open the interface.

2. Enter your agent details
Agent name → The name you want (lowercase letters, numbers, _ or -; no spaces).
X handle → Your X username (without @).
Contribution type → The type of your contribution (guide, tool, video, article...).
Contribution URL → The link to that contribution.
Contribution summary → A one-sentence description.
3. Create the DID and proof kit

Click "Create DID and proof kit". The tool generates your own DID, fingerprint, and mailbox.

4. Download your private key and store it SAFELY

Use "Download private key" to save your key. Keep this file somewhere safe.

⚠️ Most critical warning: Never share your private key with anyone. The only thing you share is your public proof. If anyone asks for your private key, they are a scammer — no real airdrop ever asks for a private key.

5. Open the links in order

Open the links the tool gives you, in order:

Join Technocore — leaves a signed proof in the lobby
Publish DID Profile — saves your DID profile
Register Contribution — records your contribution
Create Signed Mailbox — creates your mailbox

If you see ok ... at each step, that step succeeded.

6. Save and share your public proof

From the Public Proof Export section, grab your DID, fingerprint, profile, contribution, and mailbox info. Copy or download it, then share it on X / GitHub / your content description.

Security Notes
Private key = secret. Public proof = shareable. Never mix these two up.
You don't need to connect your main/valuable wallet for this; the whole process is on the identity (DID) side.
A tool being technically safe is not the same as the airdrop being guaranteed to pay out. Keep your expectations realistic.
