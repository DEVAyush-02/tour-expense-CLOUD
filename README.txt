Tour Expense Manager — Fresh Cloud Version

1. Upload index.html to a NEW GitHub repository or a separate folder/site. Do not overwrite the current stable app yet.
2. Supabase project URL and publishable key are configured in index.html.
3. Supabase table public.tour_app_state and RLS policies must exist.
4. Supabase Authentication > URL Configuration:
   Site URL: https://YOUR-USERNAME.github.io/YOUR-REPO/
   Redirect URL allow-list: https://YOUR-USERNAME.github.io/YOUR-REPO/**
5. Google provider must be enabled in Supabase with your Google OAuth Client ID and Client Secret.
6. Google OAuth client must include the GitHub Pages origin and Supabase callback URL.
7. Test login, add one dummy expense, refresh, and sign in on another device before using for real records.

Important:
- This is a fresh app and does not import old browser/localStorage records.
- The publishable key is intended for browser use; security depends on the RLS policies.
- Never put a Supabase secret/service_role key or Google Client Secret in this file.
- Current sync writes a single JSON state per signed-in user. This first version requires internet for cloud saves; offline queueing is not implemented yet.
