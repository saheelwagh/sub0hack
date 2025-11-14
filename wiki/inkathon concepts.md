Monorepo Architecture
Projects set up with inkathon use a monorepo structure splitting your frontend and smart contracts into separate workspaces.

Workspaces
/ – Root Directory
Configuration Files: Configs for VSCode, TypeScript, Biome, Prettier
Scripts: Global commands that orchestrate across workspaces
Hosting: Deployment configs for self-hosting and Vercel
AI Rules: Tailored development rules for Cursor and Claude


/contracts – ink! Smart Contracts
Source Code: Rust contract implementations
Build Artifacts: Compiled contracts and metadata
Deployments: Multichain deployment addresses
Tooling: Advanced build & deployment scripts using Pop CLI, cargo contract, and ink-node
Type Generation: Generated Papi type descriptors for contracts & chains

/frontend – Next.js Frontend
Styling: Tailwind CSS v4 & shadcn/ui components
React Components: Reusable Web3 components for wallet connection, chain selection, and contract interaction, and more
Web3 Integration: Type-safe multichain wallet connection and contract interaction with Papi and ReactiveDOT

# Development
bun run dev          # Start frontend development server
bun run node         # Start local ink-node
bun run dev-and-node # Run both frontend and node concurrently
bun run codegen      # Generate TypeScript types from contracts
bun run build        # Build frontend (includes codegen)
bun run start        # Start production frontend server

# Code Quality
bun run lint         # Run linting checks across all workspaces
bun run lint:fix     # Auto-fix linting issues
bun run typecheck    # TypeScript checking across all workspaces

# Maintenance
bun run clean        # Remove build artifacts from all workspaces
bun run clean-install # Remove node_modules and reinstall dependencies
bun run update       # Update dependencies interactively


Frontend
Deep dive into the Next.js frontend structure and libraries

Web3 base components

connect button
// Wallet connection with dropdown for multiple wallets
import { ConnectButton } from '@/components/web3/connect-button'

<ConnectButton />

Shows "Connect Wallet" button that opens a dropdown with available wallets. Automatically switches to "Disconnect Wallet" when connected.

Account Select
// Account selection dropdown with disconnect option
import { AccountSelect } from '@/components/web3/account-select'

function MyComponent() {
const [account, setAccount] = useState<WalletAccount>()

return <AccountSelect account={account} setAccount={setAccount} />
}

Account Balance
// Display account balance with faucet link
import { AccountBalance } from '@/components/web3/account-balance'

<AccountBalance />

chain select
// Network switching component
import { ChainSelect } from '@/components/web3/chain-select'

function MyComponent() {
const [chainId, setChainId] = useState<ChainId>('dev')

return <ChainSelect chainId={chainId} setChainId={setChainId} />
}

Dropdown for switching between configured blockchain networks.

Map account
// Account mapping for contract interactions
import { MapAccountButton } from '@/components/web3/map-account-button'
<MapAccountButton />
Button to map Substrate accounts to EVM addresses. Required before interacting with contracts. Only shows when account is not mapped.

build and deploy contracts
Open a separate terminal and run the local node in the background:

cd contracts
bun run node

cd contracts

# Build contracts
bun run build

# (Re-)generate Papi types
bun run codegen

bun run test

CHAIN=dev bun run deploy


commands cheat sheet https://docs.inkathon.xyz/resources/commands

