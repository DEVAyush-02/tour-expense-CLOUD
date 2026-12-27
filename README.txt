Tour Expense Manager — Cloud-enabled build

This build preserves the existing Tour Expense Manager layout and expense features.
Cloud additions:
- Google sign-in / sign-out
- Automatic cloud sync after changes
- Sync now control
- Offline changes remain saved in this browser and sync when the device reconnects
- Cloud sync is tied to the signed-in Google account

Supabase configuration expected:
Project URL: https://gghhvcyssmsoldfvpred.supabase.co
Table: public.tour_app_state
Columns: user_id (uuid primary key), state (jsonb), updated_at (timestamptz)
Row Level Security: authenticated users can select/insert/update only their own user_id row.

Deployment:
Replace index.html in the tour-expense-CLOUD GitHub repository with this index.html and commit the change.
Keep the GitHub Pages URL unchanged:
https://devayush-02.github.io/tour-expense-CLOUD/

Note: The app was syntax-checked, but a full live browser/device test still needs to be done after deployment.
