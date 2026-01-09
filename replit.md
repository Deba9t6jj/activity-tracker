# Activity Tracker App

## Overview

Activity Tracker is a Next.js application that allows users to monitor their Farcaster social activity and Base blockchain wallet transactions without connecting any accounts directly. Users simply enter their Farcaster username and/or wallet address, and the app fetches and displays their activity data through various third-party APIs.

The application features an onboarding flow, a main dashboard with tabbed navigation, a guide screen with goal tracking, statistics with charts, and user settings management.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: Next.js 14+ with App Router and React Server Components (RSC) enabled
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming (light/dark mode support via oklch color space)
- **Animations**: Framer Motion for page transitions and micro-interactions
- **Charts**: Recharts library for data visualization (line charts, area charts)
- **State Management**: React useState for local component state, SWR for data fetching with caching
- **Typography**: Geist and Geist Mono fonts from Google Fonts

### Application Flow
- Single-page application with screen-based navigation managed by React state
- Screens: Onboarding → Dashboard → Guide/Stats/Settings
- No authentication required - users provide public identifiers (username/wallet address)

### Data Fetching Pattern
- Custom React hooks (`use-activity-data.ts`) wrapping SWR for API calls
- API routes in `/app/api/` proxy requests to external services
- Client-side data fetching with automatic caching and deduplication
- Skeleton loading states during data fetch

### API Layer (Backend)
Three API routes handle external service integration:
1. `/api/farcaster` - Proxies to Neynar API for Farcaster social data
2. `/api/wallet` - Fetches Base blockchain data via Coinbase Developer Platform (CDP) RPC
3. `/api/nfts` - Retrieves NFT data from OpenSea API

### Component Structure
- Screen components (`*-screen.tsx`) handle full-page layouts
- Reusable UI components in `/components/ui/` following shadcn/ui patterns
- All components use TypeScript with explicit prop interfaces

## External Dependencies

### Third-Party APIs (Require API Keys)
| Service | Purpose | Environment Variable |
|---------|---------|---------------------|
| Neynar | Farcaster user data and casts | `NEYNAR_API_KEY` |
| Coinbase Developer Platform | Base blockchain RPC, wallet balances, transactions | `CDP_API_KEY_ID`, `CDP_API_KEY_SECRET` |
| OpenSea | NFT ownership data on Base chain | `OPENSEA_API_KEY` |
| CoinGecko | ETH price data (no key required) | N/A |

### Key NPM Dependencies
- **SWR**: Data fetching with caching
- **Recharts**: Chart components
- **Framer Motion**: Animations
- **Radix UI**: Accessible UI primitives
- **date-fns**: Date formatting utilities
- **usehooks-ts**: React utility hooks

### Deployment
- Hosted on Vercel with automatic deployments
- Vercel Analytics integrated for usage tracking
- Originally built and synced via v0.app