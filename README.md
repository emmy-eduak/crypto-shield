# CryptoShield Privacy Mixer Protocol

[![Stacks](https://img.shields.io/badge/Stacks-Blockchain-5546FF?style=flat-square&logo=stacks)](https://www.stacks.co/)
[![Clarity](https://img.shields.io/badge/Language-Clarity-FF6B35?style=flat-square)](https://clarity-lang.org/)
[![License](https://img.shields.io/badge/License-ISC-blue.svg?style=flat-square)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Vitest-6E9F18?style=flat-square)](https://vitest.dev/)

## 🛡️ Overview

CryptoShield is an advanced cryptocurrency mixing protocol built on the Stacks blockchain, implementing institutional-grade privacy features and multi-layer security architecture. The protocol enables anonymous cryptocurrency transactions through sophisticated mixing pools while maintaining regulatory compliance and providing quantum-resistant cryptographic foundations.

## 🎯 Key Features

- **🔐 Zero-Knowledge Proof Integration**: Enhanced anonymity through advanced cryptographic techniques
- **⚡ Dynamic Fee Structure**: Pool complexity-based fee calculation (2% base mixing fee)
- **🚨 Multi-tier Security**: Emergency circuit breakers and comprehensive access controls
- **📊 Institutional-Grade Compliance**: Built-in audit trails and regulatory compliance features
- **🛡️ Quantum-Resistant Cryptography**: Future-proof security architecture
- **💰 Privacy Pools**: Sophisticated mixing pools with up to 10 participants per pool
- **📈 Daily Limits**: Configurable transaction limits for enhanced security

## 🏗️ Architecture

### Core Components

#### 1. **Privacy Mixer Pools**

- Support for up to 10 participants per pool
- Minimum pool amount: 100,000 microSTX
- Dynamic fee distribution based on pool complexity
- Automated asset distribution with cryptographic mixing

#### 2. **Security Layer**

- Contract owner authorization system
- Emergency pause functionality
- Daily transaction limits (10 billion microSTX default)
- Maximum transaction amount caps (1 trillion microSTX)

#### 3. **State Management**

- User balance tracking
- Daily transaction monitoring
- Pool participant status management
- Protocol fee accumulation

## 🚀 Quick Start

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Stacks CLI](https://docs.stacks.co/stacks-cli/overview)

### Installation

```bash
# Clone the repository
git clone https://github.com/emmy-eduak/crypto-shield.git
cd crypto-shield

# Install dependencies
npm install

# Run tests
npm test

# Check contracts
clarinet check
```

### Development

```bash
# Run tests in watch mode
npm run test:watch

# Generate test coverage report
npm run test:report

# Start local devnet
clarinet integrate
```

## 📋 Smart Contract Interface

### Public Functions

#### Core Operations

```clarity
;; Initialize the protocol (Owner only)
(define-public (initialize))

;; Deposit STX into the protocol
(define-public (deposit (amount uint)))

;; Withdraw STX from the protocol
(define-public (withdraw (amount uint)))
```

#### Privacy Pool Operations

```clarity
;; Create a new mixing pool
(define-public (create-mixer-pool (pool-id uint) (initial-amount uint)))

;; Join an existing mixing pool
(define-public (join-mixer-pool (pool-id uint) (amount uint)))

;; Distribute pool funds (anonymous mixing)
(define-public (distribute-pool-funds (pool-id uint)))
```

#### Administrative Functions

```clarity
;; Emergency pause/unpause (Owner only)
(define-public (toggle-contract-pause))

;; Withdraw accumulated protocol fees (Owner only)
(define-public (withdraw-protocol-fees))
```

### Read-Only Functions

```clarity
;; Get user balance
(define-read-only (get-user-balance (user principal)))

;; Check remaining daily limit
(define-read-only (get-daily-limit-remaining (user principal)))

;; Get contract status
(define-read-only (get-contract-status))

;; Get pool details
(define-read-only (get-pool-details (pool-id uint)))
```

## 🔧 Configuration

### Protocol Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `MAX-DAILY-LIMIT` | 10,000,000,000 μSTX | Maximum daily transaction limit per user |
| `MAX-POOL-PARTICIPANTS` | 10 | Maximum participants per mixing pool |
| `MAX-TRANSACTION-AMOUNT` | 1,000,000,000,000 μSTX | Maximum single transaction amount |
| `MIN-POOL-AMOUNT` | 100,000 μSTX | Minimum amount to create/join a pool |
| `MIXING-FEE-PERCENTAGE` | 2% | Protocol fee for privacy enhancement |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 1000 | `ERR-NOT-AUTHORIZED` | Unauthorized access attempt |
| 1001 | `ERR-INVALID-AMOUNT` | Invalid transaction amount |
| 1002 | `ERR-INSUFFICIENT-BALANCE` | Insufficient user balance |
| 1003 | `ERR-CONTRACT-NOT-INITIALIZED` | Contract not initialized |
| 1004 | `ERR-ALREADY-INITIALIZED` | Contract already initialized |
| 1005 | `ERR-POOL-FULL` | Mixing pool at capacity |
| 1006 | `ERR-DAILY-LIMIT-EXCEEDED` | Daily transaction limit exceeded |
| 1007 | `ERR-INVALID-POOL` | Invalid pool ID or status |
| 1008 | `ERR-DUPLICATE-PARTICIPANT` | User already in pool |
| 1009 | `ERR-INSUFFICIENT-POOL-FUNDS` | Pool lacks sufficient funds |
| 1010 | `ERR-POOL-NOT-READY` | Pool not ready for distribution |

## 🧪 Testing

The project includes comprehensive test suites using Vitest and Clarinet SDK:

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Structure

```text
tests/
├── crypto-shield.test.ts    # Main contract tests
└── ...                     # Additional test files
```

## 📁 Project Structure

```text
crypto-shield/
├── contracts/
│   └── crypto-shield.clar   # Main privacy mixer contract
├── tests/
│   └── crypto-shield.test.ts # Test suite
├── settings/
│   ├── Devnet.toml         # Development network settings
│   ├── Testnet.toml        # Testnet configuration
│   └── Mainnet.toml        # Mainnet configuration
├── Clarinet.toml           # Clarinet project configuration
├── package.json            # Node.js dependencies
├── tsconfig.json           # TypeScript configuration
├── vitest.config.js        # Vitest test configuration
└── README.md               # This file
```

## 🔒 Security Considerations

### Access Control

- **Contract Owner**: Can initialize, pause/unpause, and withdraw fees
- **Users**: Can deposit, withdraw, create pools, and participate in mixing
- **Emergency Controls**: Circuit breaker functionality for critical situations

### Privacy Features

- **Anonymous Distribution**: Cryptographic mixing obscures transaction origins
- **Pool-based Mixing**: Multiple participants enhance privacy through group anonymity
- **Time-locked Commitments**: Prevents correlation attacks

### Compliance

- **Audit Trails**: Built-in logging for regulatory compliance
- **Daily Limits**: Configurable transaction limits
- **Fee Transparency**: Clear fee structure and collection

## 🚀 Deployment

### Testnet Deployment

```bash
# Deploy to testnet
clarinet deployments generate --testnet

# Apply deployment
clarinet deployments apply --testnet
```

### Mainnet Deployment

```bash
# Generate mainnet deployment plan
clarinet deployments generate --mainnet

# Review and apply (requires careful consideration)
clarinet deployments apply --mainnet
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Workflow

1. **Code**: Write your feature or fix
2. **Test**: Ensure all tests pass (`npm test`)
3. **Check**: Verify contract syntax (`clarinet check`)
4. **Document**: Update documentation as needed
5. **Submit**: Create a pull request

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

**IMPORTANT**: This software is experimental and provided "as is" without warranties. Cryptocurrency mixing may be subject to legal restrictions in your jurisdiction. Users are responsible for compliance with applicable laws and regulations. Always conduct thorough security audits before deploying to mainnet.

## 🔗 Links

- [Stacks Documentation](https://docs.stacks.co/)
- [Clarity Language Reference](https://clarity-lang.org/)
- [Clarinet Documentation](https://docs.hiro.so/clarinet/)
- [Stacks Community](https://stacks.org/community)
