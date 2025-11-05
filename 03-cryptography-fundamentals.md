# Cryptography Fundamentals in Bitcoin

## Introduction to Cryptography

Cryptography is the foundation of Bitcoin's security. It ensures that transactions are secure, identities are protected, and the network remains trustworthy without a central authority.

## Hash Functions

### What is a Hash Function?

A hash function takes an input of any size and produces a fixed-size output (hash). It's a one-way function - you cannot reverse it to get the original input.

### Properties of Cryptographic Hash Functions

1. **Deterministic**: Same input always produces the same output
2. **Fast to compute**: Quick to calculate the hash
3. **Avalanche effect**: Small input change drastically changes output
4. **One-way**: Cannot reverse the hash to get the input
5. **Collision resistant**: Nearly impossible to find two inputs with same hash

### SHA-256 in Bitcoin

Bitcoin uses SHA-256 (Secure Hash Algorithm 256-bit):
- Produces 256-bit (64 hexadecimal characters) output
- Used for mining, block hashes, and transaction IDs
- Example:
  ```
  Input: "Hello, Bitcoin!"
  SHA-256: b4056df6691f8dc72e56302ddad345d65fead3ead9299609a826e2344eb63aa4
  ```

### Uses of Hashing in Bitcoin

1. **Block Hashing**: Each block has a unique hash identifier
2. **Transaction IDs**: Each transaction has a hash (TXID)
3. **Merkle Trees**: Efficient verification of transactions
4. **Proof of Work**: Mining involves finding specific hash values
5. **Address Generation**: Part of the process to create Bitcoin addresses

## Public Key Cryptography

### Asymmetric Encryption

Bitcoin uses asymmetric cryptography where each user has:
- **Private Key**: Secret, must be kept secure (like a password)
- **Public Key**: Can be shared openly (like an email address)

### How It Works

1. **Key Pair Generation**:
   - Private key: Random 256-bit number
   - Public key: Derived from private key using elliptic curve math
   - Cannot derive private key from public key

2. **Digital Signatures**:
   - Use private key to sign transactions
   - Anyone can verify signature with public key
   - Proves ownership without revealing private key

3. **Address Creation**:
   - Public key is hashed to create Bitcoin address
   - Adds extra layer of privacy and security

## Elliptic Curve Cryptography (ECC)

### What is ECC?

Bitcoin uses a specific elliptic curve called **secp256k1** for its cryptographic operations.

### Why ECC?

- **Smaller keys**: 256-bit ECC provides same security as 3072-bit RSA
- **Faster operations**: Quicker signature generation and verification
- **Lower bandwidth**: Smaller signatures and keys
- **Better for mobile**: Less computational power needed

### The Math (Simplified)

The elliptic curve equation: y² = x³ + 7

- Start with a private key (random number)
- Multiply it by a generator point on the curve
- Result is the public key (a point on the curve)
- The operation is easy forward but nearly impossible backward

### Key Properties

- **Private Key**: 256-bit number (2²⁵⁶ possible keys)
- **Public Key**: 512-bit (uncompressed) or 256-bit (compressed) point
- **Irreversibility**: Cannot compute private key from public key

## Digital Signatures

### ECDSA (Elliptic Curve Digital Signature Algorithm)

Bitcoin originally used ECDSA for creating digital signatures.

### How Signing Works

1. **Creating a Signature**:
   - Take transaction data
   - Hash the transaction
   - Sign the hash with private key
   - Produces signature (r, s values)

2. **Verifying a Signature**:
   - Take transaction data and signature
   - Use public key to verify
   - Confirms only private key owner could have signed

### Schnorr Signatures (Taproot Update)

Modern Bitcoin also supports Schnorr signatures:
- More efficient than ECDSA
- Enables signature aggregation
- Better privacy through key aggregation
- Activated in 2021 Taproot upgrade

### Benefits of Digital Signatures

- **Authentication**: Proves who sent the transaction
- **Non-repudiation**: Sender cannot deny sending
- **Integrity**: Transaction hasn't been tampered with
- **Privacy**: Don't reveal private key

## Bitcoin Addresses

### Address Generation Process

1. Start with private key (256-bit random number)
2. Generate public key using ECC
3. Hash public key with SHA-256
4. Hash result with RIPEMD-160
5. Add version byte
6. Add checksum (double SHA-256)
7. Encode in Base58Check or Bech32

### Address Types

#### Legacy Addresses (P2PKH)
- Start with "1"
- Example: `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`
- Uses Base58Check encoding

#### Script Addresses (P2SH)
- Start with "3"
- Example: `3J98t1WpEZ73CNmYviecrnyiWrnqRhWNLy`
- Enables multi-signature and other advanced features

#### Native SegWit (Bech32)
- Start with "bc1q"
- Example: `bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq`
- Lower fees, better error detection

#### Taproot Addresses (P2TR)
- Start with "bc1p"
- Example: `bc1p5d7rjq7g6rdk2yhzks9smlaqtedr4dekq08ge8ztwac72sfr9rusxg3297`
- Enhanced privacy and efficiency

### Base58Check Encoding

Removes confusing characters to prevent errors:
- Omits: 0, O, I, l
- Easy to read and type
- Includes checksum for error detection

## Merkle Trees

### What is a Merkle Tree?

A data structure that allows efficient verification of large datasets.

### Structure

```
        Root Hash
       /          \
    Hash01      Hash23
    /    \      /    \
  Hash0 Hash1 Hash2 Hash3
    |     |     |     |
   Tx0   Tx1   Tx2   Tx3
```

### How It Works

1. Hash each transaction
2. Pair and hash together
3. Repeat until single root hash
4. Root hash stored in block header

### Benefits

- **Efficiency**: Verify transaction without downloading entire block
- **SPV Wallets**: Lightweight clients can verify payments
- **Scalability**: Reduces data needed for verification
- **Proof of Inclusion**: Prove transaction is in block with log(n) hashes

## Proof of Work (Cryptographic Puzzle)

### The Mining Challenge

Find a nonce such that:
```
SHA-256(SHA-256(block_header)) < target
```

### Properties

- **Difficult to solve**: Requires many attempts (trillions)
- **Easy to verify**: Single hash operation confirms
- **Adjustable difficulty**: Target changes every 2016 blocks
- **Probabilistic**: No way to predict solution

### Example

Block hash must start with certain number of zeros:
```
Valid:   0000000000000000000234abcd...
Invalid: 0000012345678901234567890...
```

## Security Considerations

### Private Key Security

**Best Practices**:
- Never share your private key
- Use hardware wallets for large amounts
- Create backups in secure locations
- Use strong randomness for generation

**Attack Vectors**:
- Weak random number generation
- Malware and keyloggers
- Physical theft
- Social engineering

### Address Reuse

**Why Avoid**:
- Reduces privacy
- Links multiple transactions
- Quantum computing vulnerability
- Exposes public key before spending

**Solution**: Generate new address for each transaction

### Quantum Computing Threat

**Potential Risks**:
- Shor's algorithm could break ECC
- Could derive private keys from public keys
- Only affects exposed public keys

**Current Status**:
- Not an immediate threat
- Bitcoin can upgrade to quantum-resistant algorithms
- Best practice: Don't reuse addresses

## Cryptographic Innovations in Bitcoin

### Taproot (2021)

- Schnorr signatures
- Enhanced privacy through MAST
- More efficient multi-sig
- Smart contract improvements

### Future Developments

- Quantum-resistant cryptography
- Zero-knowledge proofs
- Improved signature schemes
- Enhanced privacy features

## Key Takeaways

1. Cryptography makes Bitcoin secure and trustless
2. Hash functions ensure data integrity
3. Public key cryptography enables ownership
4. Digital signatures prove authorization
5. Merkle trees enable efficient verification
6. Proper key management is critical
7. Continuous cryptographic improvements enhance Bitcoin

## Common Terms

- **Private Key**: Secret number controlling bitcoins
- **Public Key**: Derived from private key, used for receiving
- **Address**: Hashed public key, safe to share
- **Signature**: Proof of ownership and authorization
- **Hash**: Fixed-size fingerprint of data
- **Nonce**: Number used once in mining
- **Merkle Root**: Single hash representing all transactions
