`dat-pki` combines all the peer-to-peer networking features from [dat]() with an extra layer of cryptography for identity management and user-to-user interaction. It is a Node module and can have add-on modules, a CLI, and different UIs in the future.

This is a high-level description of how everything works (or will work) under this system.

## About dat

[Dat](https://datproject.org) is a Nodejs-based peer-to-peer file sharing protocol similar to Bittorrent or IPFS, but with improved features for data that changes over time with versioning. In this doc, a **"dat"** refers to a shared directory. A dat can contain any files, and in this library often one dat will contain metadata about other dats. Each dat has an **key or link** that is unique, private, and gives download access to anyone who has the address.

## User setup

A new user is created by entering a user-name (which can be any string) and a passphrase. Using the passhprase, a public and private key pair is generated. Also, a new dat is created that holds all the user's public metadata, which is called their **public dat**.

This public dat holds the user's **public key** for other users to download. Each user also gets assigned a unique ID that is separate from their public dat address. User accounts can span multiple devices, so they can keep the same user ID on every device.

## Sharing your link

You can share the link to your public dat by sending it to your friends, posting it on your website, etc. Other users can "follow" you by saving your link into their own account, which allows them to view and download all your public information, including links to other dats that you share.

## Creating a dat and encrypting its contents

A user can create a new dat to store their documents, photos, spreadsheets, etc. If the device the user is on is untrusted (such as a third-party server), they can use their user's private key to encrypt all the files.

## Sharing a dat publicly

After a user has created a dat, they can choose to make it public. The address of the dat is placed in the user's **public dat**, so that anyone else can freely see the dat address and download the files if they follow the user.

## Following someone's public activity

In order for user A to follow the public activity of user B, user A can simply enter user B's **public dat address**. This public data can include a web page for their user profile and links to other dats they have shared. To download these files, user A will download user B's public dat into a `follows` directory. Whenever user B creates any new dats and publicizes them, then user A will see the updates. Any other public activity that user B wishes to share with their followers will automatically become visible, because each of their followers can continuously download updates from user B's public dat.

## Adding a private contact relationship

Two users can share private data back and forth in a one-to-one communication channel by first establishing a shared private dat using their public/private keys.

When user A initiates a handshake with user B, user A creates a new dat. This new dat is called a **relationship dat** and will hold all the communication data that user A wants to send to user B. The address of this dat is kept totally private.

User A encrypts the address of the **relationship dat** using user B's public key, which user A can download from user B's **public dat**. User A then places the encrypted address of the relationship dat into their own public dat inside a `handshakes` folder. The filename of this encrypted address is set to be user B's ID.

When user B checks the status of the handshake with user A, user B reads user A's public dat and sees a handshake file that has user B's ID as the filename. User B then decrypts the handshake file using their own private key, and is able to read the address of the **relationship dat** that user A has created. User B saves that address privately and regularly downloads any changes. 

Each 1:1 private communication channel has two different relationship dats: one for uploading data to the other user, and one for downloading data from the other user. Both relationship dats need to get created using the above handshake process.

Now that this "relationship dat" has been estaThis allows user A to send private data to user B (including addresses pointing to other dats).

### Sending private and public messages and metadata among users

Once users have followed each other and/or established relationships, then it is easy to post arbitrary data in their respective public metadats or in their relationship dats for the other user. This would be one way to do user-to-user communication using each other's public keys.

### Verifying the contact's identity

In order to verify that a user's account is actually the correct person, and not some impostor, we use the PGP-style **web of trust** system. Each user can **sign** the public keys of each of their contacts for whom they are confident is the real person and the correct account for that person. When you add a new contact, you can view the signatures of other contacts you have in common who have vouched for this account.

## Sharing files with a contact

To privately share a dat with a specific contact, user A first temporarily decrypts all the files in the dat. Then, user A generates a random, symmetric **data key** for re-encrypting the files. That data key gets then gets encrypted using user A's pubkey and saved locally. The same data key also gets encrypted using user B's pubkey and sent to user B using the **relationship dat**. User B can then read the relationship dat to receive both the dat address and the **data key** in order to download the files and decrypt them.

## Creating a group

In order to share files with a group, a name is assigned to the group, which can be any string. A new dat gets created to store information about the group, such as a list of dat addresses that the group has access to. The original creator of the group administrates which contacts belong in the group and has sole control over this group dat.

A random symmetric private key is generated for the group, which gets encrypted using each of the group members' public keys. Everything within the group dat gets encrypted using this key. The group keys, encrypted with each group member's pubkey, then get sent out to each of the members, along with the encrypted address of the group dat. That way, each of the members of the group can download the data from the group dat and view the dat addresses for the group.

### Adding and removing contacts in a group

To add someone into a group, the contact is sent the group dat address and the group's private key, both encrypted using the contact's public key. 

To remove someone from a group, a new private key for the group gets generated, and all the data inside the group dat gets re-encrypted using the new private key. All the members of the group get re-sent the new group private key. (this is sort of like changing all the locks on your house and giving out new keys to people).

### Sharing files with a group

To share a new dat with a group, the group admin simply places the dat address in the group dat. That dat address gets encrypted using the group's private key. Each member of the group downloads the updates from the group dat, decrypts the contents of the group dat using their own copy of the group's private key, and sees that a new dat address has been added, which they can then download.

## Device networks and replication

Both user accounts and groups can span multiple devices. When a user account has multiple devices, all the encrypted metadata for the user account is replicated across the devices. The user can control which of their dats they want to download on each device. When a group has multiple devices, then the group dat is replicated across the devices, and the admin of the group can control which device downloads and syncs which dats in the group.

You can have multiple users on a single device.

## Open Questions
- Conflict resolution for real-time editing on group dats, where multiple people have write access
- Cryptographically-controlled read-write control for group files over dat