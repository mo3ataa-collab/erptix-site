# ERPtix

AI-powered SAP support app (Flutter + Supabase).

- **Phase 1:** architecture, full database schema, and a working app with onboarding, authentication, navigation, dashboard, and settings in English and Arabic.
- **Phase 2:** AI troubleshooter and chat through the `ai-chat` Edge Function, module selection grouped by category, conversation history, and answer feedback. Setup is in section 9.
- **Phase 3:** T-code library, knowledge base with keyword and meaning-based search, bookmarks, sharing, and "Confirm with a consultant" on WhatsApp. Setup is in section 10.

> Not affiliated with or endorsed by SAP SE.

## 1. Install tools

- Flutter SDK 3.24 or newer: https://docs.flutter.dev/get-started/install
- Android Studio (Android SDK + emulator)
- Xcode on a Mac (only needed for iOS)
- Git
- Supabase CLI (optional, recommended): https://supabase.com/docs/guides/cli

Check everything with `flutter doctor`.

## 2. Create the Flutter platform folders

This package contains the app code only. Generate the Android and iOS folders inside it (existing files are not overwritten):

```bash
cd sap_support_copilot
flutter create . --org com.yourcompany --project-name sap_support_copilot --platforms=android,ios
flutter pub get
```

Replace `com.yourcompany` with your own reverse domain. It becomes your app ID in the stores and is hard to change later.

## 3. Set up Supabase

1. Create a project at https://supabase.com.
2. Open **SQL Editor**, paste and run, in this order:
   - `supabase/migrations/20261128000001_initial_schema.sql`
   - `supabase/migrations/20261128000002_all_sap_modules.sql`
   - `supabase/seed.sql`
4. In **Authentication > Providers > Email**, decide on "Confirm email":
   - Off during development: users are signed in right after registering.
   - On for production: users confirm by email first (the app handles both).
5. In **Project Settings > API**, copy the Project URL and the **anon** key.

With the Supabase CLI instead: `supabase link --project-ref YOUR_REF` then `supabase db push`, and run the seed in the SQL Editor.

## 4. Configure the app

```bash
cp .env.example .env
```

Fill in `SUPABASE_URL` and `SUPABASE_ANON_KEY`. Never put the service-role key or the OpenAI key in `.env`; they belong in Edge Function secrets (Phase 2).

## 5. Run

```bash
flutter run --dart-define-from-file=.env
```

Run the tests:

```bash
flutter test
```

## 6. SAP modules

40 modules are included, each with an AI support level:

- **Strong** (13): MM, SD, PP, QM, PM, WM, LE, FI, CO, ABAP, Basis, Security, IDocs
- **Moderate** (21): EWM, TM, PS, CS, GTS, FSCM, TRM, RE-FX, HCM, SuccessFactors, Fiori, HANA, PI/PO, CPI, BTP, BW, SAC, GRC, MDG, EHS, Ariba
- **Limited** (6): VMS (active), IS-Retail, IS-U, IS-Oil, IBP, APO (hidden)

Limited modules are hidden until you add verified knowledge base content. Turn one on with:

```sql
update public.sap_modules set is_active = true where code = 'ISU';
```

## 7. Make yourself admin

After registering in the app, run in the SQL Editor:

```sql
insert into public.admin_roles (user_id, role)
select id, 'admin' from auth.users where email = 'you@example.com';
```

## 8. Review the T-codes

Seeded T-codes are `draft` and hidden from users until you check them:

```sql
update public.sap_transaction_codes set status = 'verified' where tcode in ('ME21N', 'MIGO');
```

## 9. Phase 2: switch on the AI

### a. Run the Phase 2 migration
In **SQL Editor**, run `supabase/migrations/20261128000003_phase2_ai_chat.sql`. It adds usage limits, rate limiting, AI settings, and safer knowledge search. It is safe to run twice.

### b. Add your OpenAI key as a secret
**Edge Functions > Secrets > Add new secret**:
- Name: `OPENAI_API_KEY`
- Value: your key from platform.openai.com

The key stays on the server. Never put it in `.env` or the app.

### c. Deploy the `ai-chat` function
Without the CLI (dashboard):
1. **Edge Functions > Deploy a new function > Via Editor**.
2. Name it exactly `ai-chat`.
3. Replace the sample code with the full contents of `supabase/functions/ai-chat/index.ts`, then **Deploy**.
4. Keep **Verify JWT** turned on (only signed-in users can call it).

With the CLI: `supabase functions deploy ai-chat`.

### d. Test
1. Run the app and open **Troubleshoot an error** on the dashboard.
2. Pick **MM**, paste `Deficit of SL Unrestricted-use 10 PC`, set T-code `MIGO`, tap **Analyze**.
3. The answer should show the **AI-generated** label. Try thumbs down with a comment.
4. Check the database: `troubleshooting_messages` has both messages, `usage_logs` has one row with tokens and `cost_usd`, `feedback` has your rating.
5. Ask 5 questions on the free plan: the 6th is refused with an upgrade prompt.

If something fails, open **Edge Functions > ai-chat > Logs**. Common causes: the secret is missing (`OPENAI_API_KEY secret is not set`), no OpenAI credit, or the migration was not run.

### e. Tune the AI without an app update
Edit rows in `app_settings` (Table Editor):

| Key | Default | What it does |
|---|---|---|
| `ai_chat_model` | `gpt-4o-mini` | Chat model |
| `ai_max_output_tokens` | 1400 | Longest answer |
| `ai_history_messages` | 10 | Earlier messages sent as context |
| `ai_requests_per_minute` | 6 | Burst limit per user |
| `ai_kb_match_threshold` | 0.78 | How close a verified article must be |
| `ai_price_*_per_1m` | OpenAI prices | Used to calculate cost per user; check OpenAI's pricing page |

Daily question limits per plan are in `usage_limits`. Days reset at midnight UTC.

See what each user costs you:

```sql
select user_id, count(*) as questions, sum(cost_usd) as cost_usd
from public.usage_logs
where created_at > now() - interval '30 days'
group by user_id order by cost_usd desc;
```

## 10. Phase 3: T-codes, knowledge base, consultant button

### a. Run the SQL (SQL Editor, in this order)
1. `supabase/migrations/20261128000004_phase3_library_kb.sql`
2. `supabase/seed_phase3.sql` (about 90 starter T-codes and 6 starter articles, all draft)

### b. Set your WhatsApp number
The "Confirm with a consultant" button stays hidden until you set a number. In SQL Editor (international format, digits only, no + or spaces):

```sql
update public.app_settings set value = '"201001234567"' where key = 'consultant_whatsapp';
```

Note: users will see this number when WhatsApp opens.

### c. Deploy two more functions (needed only for meaning-based search)
Same way as `ai-chat` (Edge Functions > Deploy a new function > Via Editor):
- `kb-search` from `supabase/functions/kb-search/index.ts`
- `embed-articles` from `supabase/functions/embed-articles/index.ts`

Both need the `OPENAI_API_KEY` secret. Without it the app still works: knowledge search falls back to keyword search.

### d. Review content (as admin, in the app)
- Drafts are visible to users with a **Not yet reviewed** label.
- Open a T-code or article, tap the **⋮** menu, and choose **Mark as verified**.
- Only **verified** articles are used by the AI and earn the **Verified by SAP expert** badge on answers. Verifying an article also creates its search index (needs OpenAI credit; otherwise use **Create search index** later).
- The release strategy article is marked Pro (`is_premium`), to show how premium content looks to free users.

### e. Plan rules (set in `usage_limits`)
- Free: premium articles show title and summary only; saving (bookmarks) is Pro.
- Pro and Corporate: full articles and saved solutions.
- Admins always have full access.

## 11. AI provider (Gemini for testing, OpenAI later)

The provider is one row in `app_settings`, so switching needs no code change or app update.

- **Now:** `ai_provider = "gemini"` with the free Gemini tier. Secret: `GEMINI_API_KEY` (create it at https://aistudio.google.com/apikey).
- **Before real customers:** Google may use free-tier data to improve its products. Switch to a paid Gemini plan, or to OpenAI:
  ```sql
  update public.app_settings set value = '"openai"' where key = 'ai_provider';
  ```
  and add the `OPENAI_API_KEY` secret.
- **After switching provider**, rebuild the search index for every verified article: open each one as admin and choose **⋮ → Rebuild search index**, or ask Claude to call `embed-articles` with `{"all": true}` for all of them at once.
- **If Gemini answers fail**, check **Edge Functions → ai-chat → Logs**. The model name may have changed; update `ai_gemini_chat_model` (current names: https://ai.google.dev/gemini-api/docs/models).

## 12. Phases 4 and 5 (admin, review, screenshots, tickets, experts)

Already applied to the database: migrations 006 and 007. If you set up a new Supabase project, run every file in `supabase/migrations` in order, then the two seed files.

- **Admin panel:** Settings → Administration → Admin panel (Review, Requests, Content, Analytics).
- **Review queue:** fills when users rate AI answers (masked, only with their consent).
- **Pro features** (screenshot analyzer, ticket generator, saved solutions, full knowledge base) are controlled by `usage_limits`. Admins can always use them, which is handy for testing.
- **Screenshots** are never stored: they are resized and stripped of metadata on the device and sent once to the AI.
- **Ticket PDFs** download their fonts the first time (internet needed).
- **New Hire an Expert requests** show on the admin's notification bell. Email or push notifications are not set up yet.

## 13. Phase 6: subscriptions (RevenueCat)

Purchases go through Google Play / the App Store, managed by RevenueCat. The server (Edge Function `revenuecat`) decides who has Pro; the app never does.

**Set up when the app is uploaded to a store testing track (Phase 8):**
1. **Store products** - Google Play Console: Monetize → Subscriptions → create `erptix_pro` with base plans *monthly* ($9.99) and *yearly* ($79.99). App Store Connect: a subscription group with `erptix_pro_monthly` and `erptix_pro_yearly`.
2. **RevenueCat** (revenuecat.com, free until you earn revenue) - create a project, add the Android and iOS apps, import the products, create entitlement **`pro`** with all products attached, and an offering (*current*) with the *Monthly* and *Annual* packages.
3. **App keys** - copy the public SDK keys into `.env`: `REVENUECAT_GOOGLE_KEY=goog_...` and `REVENUECAT_APPLE_KEY=appl_...`.
4. **Server secrets** (Supabase → Edge Functions → Secrets):
   - `REVENUECAT_SECRET_API_KEY` = RevenueCat secret key (`sk_...`)
   - `REVENUECAT_WEBHOOK_SECRET` = any long random text
5. **Webhook** - RevenueCat → Integrations → Webhooks: URL `https://<project-ref>.supabase.co/functions/v1/revenuecat`, Authorization header = `Bearer <REVENUECAT_WEBHOOK_SECRET>`. Send a test event.

**Until then:** the pricing screen shows the plans and says subscriptions are available in the mobile apps. To test Pro features, give a user Pro in Admin panel → Users.

**Rules:** a cancelled subscription keeps Pro until the end of the paid period; a billing problem keeps Pro during the store's grace period; an expired one falls back to Free. Corporate customers are set by the admin (invoice billing, outside the stores).

**Account deletion** (Profile → Delete account) removes the user and all their data. It does not cancel a store subscription; the app tells the user to cancel it in the store first.

## 14. Phase 7: companies (Corporate plan)

**Database:** run `supabase/migrations/20261128000009_phase7_organizations.sql` in the SQL Editor (safe to run twice).

**How it works**
1. You create a company: Admin panel → Companies → New company (name, owner email, seats, paid-until date). Billing is by invoice, outside the app stores.
2. If the owner is already registered, they become owner right away; otherwise they get an invitation that appears after they register with that email.
3. The owner (and company admins) open Settings → Company to invite colleagues by work email, change roles, remove members, and turn off expert review for the whole company.
4. Invited people sign in with that email and accept the invitation (dashboard banner or Settings → Company).
5. Everyone in an active company has the Corporate plan (limits in `usage_limits`, row `corporate`).
6. Company admins write private company articles (Company → Company knowledge base). Verified ones are visible only to colleagues and are used first by the AI for that company.

**Rules:** one company per user; seats = members + pending invitations; the owner cannot be removed or demoted from the app; only you change seat limits and paid periods.

**Not included yet:** invitation emails (people learn about the invite from their admin and see it in the app), single sign-on with Microsoft/Google work accounts.

## Known limitations in Phase 1

- Fonts load from Google Fonts on first launch (needs internet). Bundle them before release.
- The password reset email opens a web page; returning into the app needs deep links (planned).
- Account deletion button opens a placeholder; the full flow is built in Phase 6 (required before App Store submission).
- Screens for T-codes, knowledge base, tickets, and Hire an Expert are placeholders so navigation can be tested.

## Known limitations in Phase 2

- Answers arrive in one piece, not word by word (streaming can be added later).
- Every answer is labeled "AI-generated" until verified articles with embeddings exist (Phase 3 and 4).
- Negative feedback is stored now; it reaches the admin review queue in Phase 4, after data masking is built.
- The "Allow my chats to improve the app" switch stays disabled until Phase 4.

## Known limitations in Phase 3

- Articles are created and edited in the Supabase Table Editor for now; the in-app editor comes with the admin panel in Phase 4.
- Shared articles are sent as text (title and summary); links that open the article in the app need deep links (planned before release).

## Next step

Phase 4: admin panel, review queue, data masking, verified answers. Progress is tracked in `CHECKLIST.md`.
