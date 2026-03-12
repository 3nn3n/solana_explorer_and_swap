# SolScan

A lightweight React Native app to explore Solana wallets and swap tokens on the Solana blockchain.

## Features

- **Wallet Explorer**: Look up any Solana wallet address to view:
  - SOL balance
  - Token holdings
  - Recent transaction history (last 10 transactions)
  - Direct links to transactions on Solscan.io

- **Token Swap Interface**: Swap tokens with:
  - Token selector dropdowns
  - Real-time amount conversion
  - Balance display
  - Intuitive swap button

## Tech Stack

- **Framework**: React Native (Expo)
- **Language**: TypeScript
- **Icons**: Expo Vector Icons (Ionicons)
- **Safe Area**: react-native-safe-area-context
- **State Management**: React Hooks
- **Blockchain**: Solana Mainnet RPC API (read-only)

## Installation

### Prerequisites
- Node.js 16+
- npm or yarn
- Expo CLI (optional, but recommended)

### Setup

```bash
# Clone the repository (if applicable)
cd SolScan

# Install dependencies
npm install
# or
yarn install
```

## Running the App

### Development Mode
```bash
npx expo start
```

Then:
- Press `i` to open in iOS Simulator
- Press `a` to open in Android Emulator
- Scan QR code with Expo Go app on physical device

### Build for Production
```bash
npx expo build:ios
npx expo build:android
```

## Project Structure

```
SolScan/
├── App.tsx                 # Main app entry & tab navigation
├── app.json               # Expo configuration
├── package.json           # Dependencies
├── tsconfig.json          # TypeScript config
├── assets/                # App assets (icons, images)
└── src/
    └── screens/
        ├── walletScreen.tsx    # Wallet explorer & lookup
        └── swapScreen.tsx      # Token swap interface
```

## How It Works

### Wallet Screen
1. Enter a Solana wallet address
2. Click "Search" to fetch wallet data via Solana RPC
3. View SOL balance, tokens, and recent transactions
4. Click on transactions to view details on Solscan.io

### Swap Screen
1. Select tokens to swap (FROM and TO)
2. Enter amount to swap
3. View converted amount and balance info
4. Click swap arrow to reverse the pair
5. Confirm swap (placeholder UI)

## API Integration

- **Solana RPC Endpoint**: https://api.mainnet-beta.solana.com
- **Read-only operations**: No wallet signing (display only)
- **Methods used**:
  - `getBalance` - SOL balance
  - `getTokenAccountsByOwner` - Token holdings
  - `getSignaturesForAddress` - Transaction history

## Development Notes

- The app uses raw `fetch()` for Solana RPC calls (no SDK required for read-only)
- All styling is via React Native `StyleSheet.create()`
- Color scheme: Dark theme (#0D0D12 background, #14F195 accent green)
- Tab navigation at the bottom switches between Wallet and Swap screens

## Demo Wallet Address

Try this address for testing: `86xCnPeV69n6t3DnyGvkKobf9FdN2H9oiVDdaMpo2MMY`

## Future Enhancements

- Token metadata (symbol, decimals, logo) lookup
- Price conversion to USD
- Actual swap execution with wallet connection
- Transaction history pagination
- Favorited wallets
- Dark/light theme toggle

## License

MIT
