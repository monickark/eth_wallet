# 🌐 Multi-Chain Wallet

A unified web-based wallet supporting multiple blockchain networks. Send and receive cryptocurrency across Ethereum and TRON networks with an intuitive interface.

## ✨ Features

- ✅ **Ethereum Support** - Send ETH directly from MetaMask wallet
- ✅ **TRON Support** - Send TRX using TronLink wallet
- ✅ **Web3 Integration** - Direct wallet connection without servers
- ✅ **User-Friendly UI** - Bootstrap-based responsive design
- ✅ **Transaction Tracking** - View transaction IDs in real-time
- ✅ **Error Handling** - Clear error messages for failed transactions

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, jQuery, Bootstrap 4
- **Web3:** Web3.js, MetaMask, TronLink
- **Blockchains:** Ethereum, TRON

## 📦 Project Structure

```
multi-chain-wallet/
├── ethereum/
│   ├── index.html        # Ethereum wallet interface
│   └── index.css         # Ethereum wallet styles
├── tron/
│   ├── index.html        # TRON wallet interface
│   └── index.css         # TRON wallet styles
└── README.md             # This file
```

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Edge)
- MetaMask extension (for Ethereum)
- TronLink extension (for TRON)

### Usage

#### Ethereum
1. Open `ethereum/index.html` in your browser
2. Click "Connect to Ethereum wallet"
3. Approve the connection in MetaMask
4. Enter recipient address and ETH amount
5. Click "Pay" and confirm in MetaMask

#### TRON
1. Open `tron/index.html` in your browser
2. Click "Connect to wallet"
3. Approve the connection in TronLink
4. Enter recipient address and TRX amount
5. Click "Transfer" and confirm in TronLink

## 🔐 Security

- No server storage - transactions happen directly on-chain
- Your private keys stay in your wallet extension
- No sensitive data is transmitted or stored

## 📝 How It Works

### Ethereum Flow
```
User Input → Web3.js → MetaMask → Ethereum Network
```

### TRON Flow
```
User Input → TronWeb → TronLink → TRON Network
```

## 🎯 Key Features Explained

### Wallet Connection
- **Ethereum:** Uses MetaMask provider via `window.ethereum`
- **TRON:** Uses TronLink provider via `window.tronWeb`

### Transaction Handling
- **Ethereum:** Converts ETH to Wei (1e18), sends via `eth_sendTransaction`
- **TRON:** Converts TRX to Sun (1e6), sends via TronWeb transaction builder

### Error Handling
- Connection errors: Displays alert messages
- Transaction failures: Shows error details
- User cancellations: Handled gracefully

## 🔄 Future Enhancements

- [ ] Multi-chain transaction history
- [ ] Token transfer support (ERC-20, TRC-20)
- [ ] Gas fee estimation
- [ ] Dark/Light theme toggle
- [ ] QR code address scanner
- [ ] Polygon, Binance Smart Chain support
- [ ] Mobile app version

## 📚 Resources

- [MetaMask Documentation](https://docs.metamask.io/)
- [TronLink Documentation](https://tronlink.org/)
- [Web3.js Docs](https://web3js.readthedocs.io/)
- [TronWeb Docs](https://tronweb.network/)

## ⚠️ Disclaimer

This wallet is for educational purposes. Always verify wallet addresses before sending cryptocurrency. The developers are not responsible for lost funds due to user error.

## 📄 License

MIT License - feel free to use this in your projects!

## 👤 Author

**Monick Ark** - Full-stack Web3 Developer
- GitHub: [@monickark](https://github.com/monickark)
- Portfolio: [monickark](https://github.com/monickark)

---

**Made with ❤️ for the Web3 community**
