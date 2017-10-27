User identity and secure communication channels with node js and integration with dat.

Each layer can be a separate node module

Layer 1: crypto pub key generation
- generate pub/priv key for a user
- encrypt and store privkey
- create identity cert, hash and sign
- dependencies: libsodium, file/stream/buffer stuff

Layer 2: key management / keyring
- store someone else's cert, list stored certs, view cert metadata
- mark stored certs as verified (aka authorized)
- mark stored certs as marginally or fully trusted (trusted to verify other certs)
- view verifications (and verification chains) on certs
- dependencies: same as layer 1

Layer 3: communication and encrypted transport
- runs utp server --- generate something addressable (?) --- receives requests from other users
- requests are encrypted to receiver's pubkey and signed by sender
- requests are all small
- validates request, hash, and signature (the receiver must have the cert of the sender --- if the receiver does not, then makes a request to fetch the pubkey from the sender before validating the request signature)
- can receive requests to view pubkey --- will send it back to anyone without verification
- device network with single user identity  syncing and shared log
  - bring offline devices up to date
  - one most-available device handles request, then syncs it with other devices
  - load balancing (?)
  - privkey backup
  - keep log timestamp-sorted and synced across devices
- dependencies: utp networking stuff + above two layers

Layer 4: dat sharing collaboration 
- privately share dat address to individuals or closed groups
- share and verify user-authored metadata on dats