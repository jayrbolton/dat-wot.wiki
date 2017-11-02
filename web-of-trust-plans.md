User identity and secure communication channels with node js and integration with dat.

Each layer can be a separate module. The first few only depend on libsodium and could be called something like "node-wot"

Module 1: identity generation and management
- generate signing and encryption keys for a user, with privkeys encrypted
- encrypt and store privkeys
- create a JSON identity cert, hashed and signed
- status: [mostly done](https://github.com/jayrbolton/wot-identity)

Module 2: key management / keyring
- store other certs and list all their metadata (eg whether they are valid)
- mark stored certs as verified (aka authorized)
- mark stored certs as marginally or fully trusted (trusted to verify other certs)
- view verifications (and verification chains) on certs
- status: in progress

Module 3: user-user messaging
- Sign and encrypt messages for another user
- Verify signature and decrypt messages sent from another user
- status: in progress

Networking layer(s)
lowest level:
- some usage of straight utp, or hypercore / hyperdb (?)
- or have pull-only communication using dat-node
- 1:1 message sending between users over network
  - one address per user
higher levels:
- users span devices and sync keys and logs across devices
- gossip networking
- application layer