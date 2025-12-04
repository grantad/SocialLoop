# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
npm run dev        # Start development server with Turbopack
npm run build      # Build for production
npm start          # Start production server
npm run lint       # Run ESLint
```

### Database Operations
```bash
npx drizzle-kit generate    # Generate migrations from schema changes
npx drizzle-kit push        # Push schema changes to database
npx drizzle-kit studio      # Open Drizzle Studio for database GUI
```

## Architecture Overview

### Authentication System
- **Better Auth v1.2.8** with Drizzle adapter handles all authentication
- Auth configuration in `lib/auth.ts` with Google OAuth provider
- Session-based authentication with database persistence
- Middleware in `middleware.ts` protects `/dashboard/*` routes and redirects authenticated users away from `/sign-in` and `/sign-up`
- All auth routes handled via `/api/auth/[...all]/route.ts`

### Subscription Management (Polar.sh)
- **Critical**: Better Auth Polar plugin manages the entire subscription lifecycle via webhooks
- Subscription data synced to local database table (`db/schema.ts:subscription`)
- Webhook handler in `lib/auth.ts` (lines 87-186) processes subscription events and performs upserts
- Subscription utilities in `lib/subscription.ts`:
  - `getSubscriptionDetails()` - Retrieves user's subscription with status
  - `isUserSubscribed()` - Simple boolean check for active subscription
  - `hasAccessToProduct(productId)` - Check access to specific tier
  - `getUserSubscriptionStatus()` - Returns 'active', 'canceled', 'expired', or 'none'
- Polar checkout, portal, usage, and webhooks configured in Better Auth plugins
- Webhook endpoint `/api/payments/webhooks` excluded from auth middleware

### Database Schema (Drizzle ORM)
Located in `db/schema.ts`:
- **Better Auth tables**: `user`, `session`, `account`, `verification`
- **Subscription table**: Stores full Polar webhook data including:
  - Status tracking (active, canceled, expired)
  - Period dates, amounts, and cancellation details
  - `userId` foreign key links to `user.id`
  - Metadata and custom fields stored as JSON strings

### File Upload (Cloudflare R2)
- S3-compatible API client configured in `lib/upload-image.ts`
- Uses AWS SDK S3 client with R2-specific endpoint
- Upload endpoint: `/api/upload-image/route.ts`
- Public URL pattern: `https://pub-6f0cf05705c7412b93a782350f3b3aa5.r2.dev/{key}`
- Image domains configured in `next.config.ts` for Next.js `<Image>` component

### AI Chat Integration
- OpenAI API route at `/app/api/chat/route.ts`
- Uses `gpt-4o` model with streaming via Vercel AI SDK
- Web search preview tool enabled for enhanced responses
- Chat UI component at `app/dashboard/_components/chatbot.tsx`

### Environment Variables Required
```
DATABASE_URL                          # Neon PostgreSQL connection
BETTER_AUTH_SECRET                    # Auth encryption key
GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET
POLAR_ACCESS_TOKEN                    # Polar API access
POLAR_WEBHOOK_SECRET                  # Webhook signature verification
NEXT_PUBLIC_STARTER_TIER              # Product ID for starter tier
NEXT_PUBLIC_STARTER_SLUG              # Product slug for starter tier
POLAR_SUCCESS_URL                     # Post-checkout redirect
OPENAI_API_KEY
CLOUDFLARE_ACCOUNT_ID
R2_UPLOAD_IMAGE_ACCESS_KEY_ID
R2_UPLOAD_IMAGE_SECRET_ACCESS_KEY
R2_UPLOAD_IMAGE_BUCKET_NAME
NEXT_PUBLIC_APP_URL                   # Base URL for redirects
```

## Key Technical Details

### Path Alias
- `@/*` maps to root directory (configured in `tsconfig.json`)
- Example: `import { auth } from "@/lib/auth"`

### TypeScript Configuration
- Strict mode enabled
- Build errors ignored (`ignoreBuildErrors: true` in `next.config.ts`)
- React strict mode disabled

### Subscription Status Flow
1. User purchases subscription via Polar checkout
2. Polar sends webhook to Better Auth webhook handler
3. Handler extracts `customer.externalId` as `userId` and upserts subscription table
4. Application queries subscription status using utilities in `lib/subscription.ts`
5. UI components check subscription status for payment gating

### Dashboard Layout
- Protected by middleware (`middleware.ts`)
- Layout component at `app/dashboard/layout.tsx` includes:
  - Sidebar navigation (`_components/sidebar.tsx`)
  - Top navbar (`_components/navbar.tsx`)
  - User profile dropdown with session management
