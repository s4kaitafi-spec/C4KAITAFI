C4KAITAFI MEMBERSHIP PORTAL - STARTER

Files:
- index.html: mobile-friendly public registration page.

Deployment:
1. Create a GitHub repository named c4kaitafi.
2. Upload index.html to the repository root.
3. Connect the repository to Cloudflare Pages (Direct Upload/Git integration).
4. Set the build command to blank and output directory to / (root), or use the repository root as the output directory.

Database:
The registration form sends data to the existing Supabase project's public.c4kaitafi_members table using its public publishable key. No service-role key is included.

Important:
Admin login is a placeholder, not active. Do not publish this as a completed admin portal. Secure admin authentication and row-level-security policies must be configured before enabling member viewing/editing.
