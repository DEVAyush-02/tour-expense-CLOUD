Tour Expense Manager — Original UI + Cloud Sync

This version preserves the original Tour Expense Manager interface and localStorage schema (tourExpenseManager_v1).
It connects to the configured Supabase project using the publishable key and the existing tour_app_state table with RLS.

Deploy:
1. Upload index.html to the EXISTING tour-expense- GitHub repository, replacing its index.html.
2. Before replacing, keep the current live index.html as a separate copy in GitHub history or download it locally.
3. Ensure Supabase Auth URL Configuration allows:
   https://devayush-02.github.io/tour-expense-/
   https://devayush-02.github.io/tour-expense-/**
4. Google OAuth callback remains:
   https://gghhvcyssmsoldfvpred.supabase.co/auth/v1/callback

Data behavior:
- Existing browser-local records are retained.
- After Google sign-in, local and cloud entries are merged by stable IDs and saved to the signed-in user's cloud row.
- This version uses localStorage plus online cloud saves. It does not implement a durable offline sync queue.
- Keep an exported JSON backup before replacing the live file, even though app data is designed to remain in the same browser origin.
- Test with a backup/duplicate browser profile first if possible.

Security:
- Only publishable key is embedded. Never add service_role/secret keys or Google Client Secret to this HTML.
- Row Level Security must remain enabled on public.tour_app_state with user_id = auth.uid() policies.
