Vaultora
Vaultora is a premium black-and-silver credits, rewards, and arcade gaming web app built with Next.js and a Supabase-ready backend structure.

The project is designed around a login-first experience with shared member/admin auth, admin-managed credits, VIP progression, gift card rewards, and original game category pages.

Overview
Vaultora is being built as a real deployable product, not just a static mockup.

Current product direction:

Shared login flow for both users and admin
Login-first landing page
Admin-only routing to /admin
User dashboard at /dashboard
Gift card rewards store
VIP ladder with 7 tiers
Original game catalog for Plinko, Crash, Chicken, Mines, Blackjack, Roulette, and Wheel
Forgot password and email verification flow scaffolding
SEO-ready metadata, sitemap, robots, and manifest
Stack
Next.js App Router
React
TypeScript
Tailwind CSS
Supabase-ready auth/data structure
Resend-ready email flow
Vercel-ready deployment structure
Current Features
Public and auth
Login-first landing page
Signup page
Forgot password page
Reset password page
Verify email page
Member area
User dashboard
Rewards preview
VIP ladder preview
Featured games section
Dedicated rewards page
Dedicated games catalog
Individual game detail pages
Admin area
Admin dashboard
User visibility table
Credit controls
Password reset trigger
Audit feed
Admin controls overview cards
Project Structure
app/
  (auth)/
  admin/
  api/
  dashboard/
  games/
  rewards/
components/
  admin/
  auth/
  dashboard/
  rewards/
  ui/
lib/
  supabase/
types/
preview/
Local Setup
Install dependencies
npm install
Copy the environment file
cp .env.example .env.local
Start the development server
npm run dev
Environment Variables
See .env.example.

Required production values:

NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
RESEND_API_KEY
NEXT_PUBLIC_APP_URL
SESSION_SECRET
Deployment
Vercel
Push this project to GitHub
Import the repository into Vercel
Add the environment variables from .env.example
Set NEXT_PUBLIC_APP_URL to the final production URL
Redeploy after saving the environment variables
Search indexing
Vaultora already includes:

app/robots.ts
app/sitemap.ts
app/manifest.ts
metadata in app/layout.tsx
After launch:

Connect the final domain in Vercel
Confirm /robots.txt and /sitemap.xml load correctly
Submit the site to Google Search Console
Notes
The project currently includes demo/mock fallback data so the interface can work before full Supabase wiring is complete.
Admin passwords are not exposed in the real app structure.
The local preview/ folder exists only to show the UI concept quickly when a live Next preview is not available.
Roadmap
Finish Supabase schema and production auth wiring
Add real reward redemption records and fulfillment flow
Build interactive game modules
Add payment and credit purchase flows
Finish admin management surfaces for rewards, VIP, promos, and referrals
Connect custom domain and finalize launch SEO
