# ConnectHub Real Estate - Admin CRUD

Steps:

1. Create a Supabase project.
2. Create table `properties`:

   - id: uuid (primary key, default uuid_generate_v4())
   - title: text
   - description: text
   - price: text
   - location: text
   - category: text
   - beds: integer
   - area: text
   - image: text
   - created_at: timestamp with time zone (default now())

3. Create public storage bucket `properties`.

4. Copy `.env.example` to `.env.local` and fill your Supabase URL and anon key.

5. Install and run:

   ```bash
   npm install
   npm run dev
   ```

Home page is public, login uses Supabase email/password.
Dashboard shows stats from `properties` table.
Admin CRUD under `/admin/properties` (protected by login).
