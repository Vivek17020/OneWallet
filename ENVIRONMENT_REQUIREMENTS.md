# Environment Requirements for OneWallet

## Node.js Requirements
- **Node.js version**: 18.0.0 or higher (current project requires Node.js 18+)
- **NPM version**: 8.0.0 or higher

## Development Environment Setup
1. Install Node.js 18+ from [nodejs.org](https://nodejs.org/)
2. Clone the repository
3. Copy `.env.example` to `.env` and fill in the required Supabase credentials
4. Run `npm install` to install dependencies
5. Run `npm run dev` to start the development server

## Deployment Requirements
- Ensure Node.js 18+ is available in the deployment environment
- Set all required environment variables as specified in `.env.example`
- Use `npm run build` to create a production build

## Known Issues
- The application will not run on Node.js versions below 18.0.0
- Some dependencies require specific Node.js versions to function properly