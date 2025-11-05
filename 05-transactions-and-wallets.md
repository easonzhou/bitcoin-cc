# Bitcoin Transactions and Wallets

## Understanding Bitcoin Transactions

A Bitcoin transaction is a transfer of value between Bitcoin addresses that gets recorded on the blockchain.

## Transaction Structure

### Basic Components

1. **Inputs**: Where the bitcoins come from
   - References previous transaction outputs
   - Provides proof of ownership (signature)
   - Can have multiple inputs

2. **Outputs**: Where the bitcoins go
   - Specifies recipient address(es)
   - Defines amount to send
   - Can have multiple outputs

3. **Amount**: How much to transfer
   - Measured in satoshis
   - Must not exceed input total

4. **Transaction Fee**: Paid to miners
   - Fee = Total Inputs - Total Outputs
   - Not explicitly stated in transaction

### Transaction Fields

```
Transaction ID (TXID): Unique identifier
Version: Transaction format version
Input Count: Number of inputs
Inputs: Array of previous outputs being spent
Output Count: Number of outputs
Outputs: Array of new outputs created
Locktime: Earliest time transaction can be mined
```

### Example Transaction

```
Alice has 1.0 BTC (from previous transaction)
Wants to send 0.6 BTC to Bob
Includes 0.0001 BTC fee

Input:
  - Previous TX: abc123...
  - Amount: 1.0 BTC
  - Alice's signature

Outputs:
  - Bob's address: 0.6 BTC
  - Alice's change address: 0.3999 BTC

Fee: 1.0 - (0.6 + 0.3999) = 0.0001 BTC
```

## UTXO Model (Unspent Transaction Outputs)

### What is UTXO?

Bitcoin doesn't track "account balances" like a bank. Instead, it tracks unspent transaction outputs.

### How It Works

Think of UTXOs like physical bills:
- You can't spend part of a $20 bill
- You give the whole bill and get change
- Your "balance" is the sum of all bills you have

**Example**:
```
Alice has:
- UTXO 1: 0.5 BTC
- UTXO 2: 0.3 BTC
- UTXO 3: 0.2 BTC
Total balance: 1.0 BTC

To send 0.7 BTC:
- Use UTXO 1 (0.5 BTC) + UTXO 2 (0.3 BTC)
- Create output: 0.7 BTC to recipient
- Create change output: 0.0999 BTC to self
- Fee: 0.0001 BTC
```

### Benefits of UTXO

1. **Parallelization**: Transactions can be verified independently
2. **Privacy**: Can use different addresses
3. **Statelessness**: No need to track account balances
4. **Security**: Each output can only be spent once
5. **Scalability**: Efficient validation

## Transaction Types

### Pay-to-Public-Key-Hash (P2PKH)

- Original Bitcoin transaction type
- Address starts with "1"
- Most common historically

**Script**:
```
Output: OP_DUP OP_HASH160 <PubKeyHash> OP_EQUALVERIFY OP_CHECKSIG
Input: <Signature> <PubKey>
```

### Pay-to-Script-Hash (P2SH)

- Address starts with "3"
- Enables multi-signature and complex conditions
- Used for SegWit wrapped addresses

**Use cases**:
- Multi-signature wallets
- Time-locked transactions
- Complex smart contracts

### Pay-to-Witness-Public-Key-Hash (P2WPKH)

- Native SegWit
- Address starts with "bc1q"
- Lower fees
- Better scalability

### Pay-to-Taproot (P2TR)

- Address starts with "bc1p"
- Enhanced privacy
- Schnorr signatures
- Most efficient for complex scripts

### Multi-Signature Transactions

Require multiple signatures to spend:

**2-of-3 Multi-sig**:
- 3 parties have keys
- Any 2 must sign to spend
- Common for escrow services

**3-of-5 Multi-sig**:
- 5 parties have keys
- Any 3 must sign
- Corporate treasury management

## Transaction Lifecycle

### 1. Creation

User creates transaction in wallet:
- Selects UTXOs to spend
- Specifies recipient and amount
- Sets fee rate
- Signs with private key

### 2. Broadcasting

Transaction sent to Bitcoin network:
- Wallet broadcasts to connected nodes
- Nodes validate and relay
- Spreads across network in seconds

### 3. Mempool

Unconfirmed transactions wait in mempool:
- Each node maintains own mempool
- Miners select from mempool
- Sorted by fee rate

### 4. Mining

Miner includes transaction in block:
- Validates all rules
- Includes in Merkle tree
- Mines block

### 5. Confirmation

Block is added to blockchain:
- **1 confirmation**: Included in latest block
- **2 confirmations**: One block built on top
- **6 confirmations**: Generally considered final

### Confirmation Time

```
0 confirmations: Unconfirmed (risky, reversible)
1 confirmation: ~10 minutes (small amounts ok)
3 confirmations: ~30 minutes (medium security)
6 confirmations: ~60 minutes (high security, exchanges)
100 confirmations: Coinbase maturity
```

## Transaction Fees

### Why Fees Exist

1. **Spam prevention**: Makes attacks expensive
2. **Miner incentive**: Compensation for work
3. **Resource allocation**: Prioritizes important transactions

### Fee Calculation

**Fee Rate**: satoshis per virtual byte (sat/vB)

```
Transaction size: 250 vB
Desired fee rate: 50 sat/vB
Total fee: 250 × 50 = 12,500 sats = 0.000125 BTC
```

### Fee Market Dynamics

**Low demand** (weekends, bear markets):
- 1-5 sat/vB often sufficient
- Confirmations within 1-2 blocks

**High demand** (bull markets, congestion):
- 50-200+ sat/vB may be needed
- Competition for block space

### Fee Optimization

1. **Timing**: Send during low-activity periods
2. **SegWit**: Use native SegWit addresses (smaller size)
3. **Batching**: Combine multiple payments
4. **UTXO management**: Avoid many small inputs
5. **RBF**: Replace-by-Fee to increase fee later

### Fee Estimation Tools

- Bitcoin Core: Built-in estimator
- mempool.space: Real-time fee visualization
- Wallets: Automatic suggestions (low/medium/high)

## Replace-by-Fee (RBF)

### What is RBF?

Ability to replace an unconfirmed transaction with a higher fee version.

### How to Use

1. Create transaction with RBF flag enabled
2. If stuck in mempool, create replacement
3. Increase fee
4. Broadcast new transaction
5. Miners prefer higher-fee version

### Use Cases

- Transaction stuck due to low fee
- Need faster confirmation
- Fee market suddenly increased

### Limitations

- Only works on unconfirmed transactions
- Must increase fee significantly
- Not all wallets support it

## Child-Pays-For-Parent (CPFP)

### How It Works

Create a new transaction spending unconfirmed output with high fee.

**Example**:
```
Transaction A: 1 sat/vB (stuck)
Transaction B: Spends output from A, 100 sat/vB
Miner includes both to get high fee from B
```

### When to Use

- Can't use RBF (not enabled)
- You're the recipient
- Want to accelerate incoming payment

## Bitcoin Wallets

### What is a Wallet?

A wallet manages your private keys and interacts with the Bitcoin network. It doesn't actually "store" bitcoins - they exist on the blockchain.

### Wallet Functions

1. **Key management**: Generate and store private keys
2. **Address generation**: Create receiving addresses
3. **Transaction creation**: Build and sign transactions
4. **Balance calculation**: Sum UTXOs
5. **Blockchain interaction**: Broadcast and monitor

## Types of Wallets

### By Connection

#### Hot Wallets (Online)
**Connected to internet**

Pros:
- Convenient for daily use
- Quick access
- Easy to use

Cons:
- Vulnerable to hacking
- Malware risks
- Not for large amounts

Examples:
- Mobile wallets (BlueWallet, Muun)
- Desktop wallets (Electrum, Sparrow)
- Web wallets (not recommended)

#### Cold Wallets (Offline)
**Not connected to internet**

Pros:
- Maximum security
- Protection from online attacks
- Best for long-term storage

Cons:
- Less convenient
- Slower to use
- Requires more setup

Examples:
- Hardware wallets (Ledger, Trezor, Coldcard)
- Paper wallets
- Steel wallets

### By Custody

#### Non-Custodial (You control keys)
- You own the private keys
- Full control over funds
- Your responsibility to backup

**Principle**: "Not your keys, not your coins"

#### Custodial (Third party controls keys)
- Exchange wallets (Coinbase, Binance)
- Convenient but risky
- Trust required
- Risk of loss or seizure

### By Key Storage

#### Software Wallets
- Keys stored on device
- Encrypted with password
- Vulnerable if device compromised

#### Hardware Wallets
- Keys stored on secure chip
- Never exposed to computer
- Sign transactions offline

#### Paper Wallets
- Private key printed on paper
- Completely offline
- Risk of physical damage/loss

#### Brain Wallets (Not Recommended)
- Key derived from passphrase
- Vulnerable to brute force
- Many stolen over the years

## Wallet Security

### Best Practices

1. **Backup Your Seed Phrase**
   - Write down 12-24 word recovery phrase
   - Store in multiple secure locations
   - Never digital (no photos, cloud storage)
   - Test recovery before depositing large amounts

2. **Use Strong Passwords**
   - Unique to wallet
   - Long and complex
   - Password manager recommended

3. **Enable 2FA Where Possible**
   - Not for wallet itself (keys are security)
   - For exchange accounts
   - For email associated with wallet

4. **Verify Addresses**
   - Always check recipient address
   - Beware of clipboard malware
   - Use QR codes when possible

5. **Keep Software Updated**
   - Wallet updates fix vulnerabilities
   - Download only from official sources
   - Verify signatures when possible

6. **Use Multiple Wallets**
   - Hot wallet: Small amounts for daily use
   - Cold wallet: Large amounts for savings
   - Segregate by risk

### Common Threats

**Malware**:
- Keyloggers capture passwords
- Clipboard hijackers change addresses
- Remote access trojans steal keys

**Phishing**:
- Fake wallet websites
- Email scams
- Fake support agents

**Physical Theft**:
- Stolen devices
- Stolen paper wallets
- $5 wrench attack (physical coercion)

**Social Engineering**:
- Impersonation scams
- Tech support scams
- SIM swapping

### Recovery Phrases (Seed Phrases)

#### BIP39 Standard

Most wallets use BIP39 for generating seed phrases:
- 12 or 24 words
- Derived from 128 or 256 bits of entropy
- Can regenerate all keys and addresses

**Example**:
```
witch collapse practice feed shame open despair
creek road again ice least
```

#### Important Notes

- **Write down**: Never type into computer
- **Check order**: Words must be in exact order
- **Verify backup**: Test recovery before using
- **Secure storage**: Fireproof, waterproof if possible
- **Multiple copies**: Different physical locations
- **Never share**: Anyone with phrase controls funds

### Multi-Signature Wallets

Require multiple signatures to spend:

**2-of-3 Setup**:
```
Key 1: On your phone
Key 2: On hardware wallet
Key 3: Backup in safe deposit box

Any 2 needed to spend
```

**Benefits**:
- No single point of failure
- Theft requires multiple compromises
- Shared control (business, inheritance)

**Popular Solutions**:
- Electrum multi-sig
- Casa
- Unchained Capital
- Specter Desktop

## HD Wallets (Hierarchical Deterministic)

### BIP32/BIP44 Standard

Modern wallets use HD structure:

```
Seed Phrase
    ↓
Master Private Key
    ↓
Account Level Keys
    ↓
Individual Address Keys
```

### Benefits

1. **Single backup**: One seed for all keys
2. **Privacy**: New address for each transaction
3. **Organization**: Multiple accounts from one seed
4. **Watch-only**: Share public keys without risk

### Derivation Path

Standard path: `m/44'/0'/0'/0/0`

```
m: Master key
44': BIP44 standard
0': Bitcoin (coin type)
0': Account 0
0: External chain (receiving)
0: Address index 0
```

## Privacy Considerations

### Address Reuse

**Problems**:
- Links all transactions together
- Reduces anonymity
- Exposes transaction history
- Shows current balance

**Solution**: Generate new address for each transaction

### Change Addresses

When spending, remainder goes to new change address:
- Prevents linking
- Maintains privacy
- Automatic in HD wallets

### Coin Control

Advanced feature to select specific UTXOs:
- Avoid linking addresses
- Optimize fees
- Manage privacy

### CoinJoin

Mix coins with other users:
- Breaks transaction graph
- Improves privacy
- Services: Wasabi, Samourai, JoinMarket

## Popular Wallet Software

### Mobile Wallets

**BlueWallet**: User-friendly, Lightning support
**Muun**: Simple, Lightning integrated
**Green**: By Blockstream, multi-sig
**Samourai**: Privacy-focused

### Desktop Wallets

**Electrum**: Advanced features, long history
**Sparrow**: Modern, feature-rich
**Bitcoin Core**: Full node, maximum security
**Wasabi**: Privacy via CoinJoin

### Hardware Wallets

**Ledger Nano S/X**: Popular, many coins
**Trezor Model T**: Open source
**Coldcard**: Bitcoin-only, air-gapped
**BitBox**: Swiss security, user-friendly

## Wallet Selection Criteria

Consider:
1. **Security level needed**: Hot vs. cold
2. **Amount stored**: More = more security
3. **Frequency of use**: Convenience vs. security
4. **Technical expertise**: Simple vs. advanced
5. **Privacy requirements**: Standard vs. enhanced
6. **Budget**: Free vs. hardware cost
7. **Platform**: Mobile, desktop, hardware

## Key Takeaways

1. Transactions transfer UTXOs, not account balances
2. Fees incentivize miners and prevent spam
3. Confirmations provide increasing security
4. Hot wallets for spending, cold wallets for savings
5. Always backup your seed phrase securely
6. Use new addresses to maintain privacy
7. Not your keys, not your coins
8. Verify addresses before sending

## Transaction and Wallet Glossary

- **UTXO**: Unspent transaction output
- **Input**: Reference to previous output being spent
- **Output**: New UTXO created by transaction
- **Change**: Remainder returned to sender
- **Mempool**: Pool of unconfirmed transactions
- **Seed Phrase**: Backup words to recover wallet
- **HD Wallet**: Generates keys from single seed
- **Hot Wallet**: Connected to internet
- **Cold Storage**: Offline key storage
- **Multi-sig**: Requires multiple signatures
- **RBF**: Replace-by-fee mechanism
- **CPFP**: Child-pays-for-parent fee bumping
