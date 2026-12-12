# Install DentAli for evaluation

This guide is for a development or evaluation environment, not a live clinic deployment. Use synthetic records and a separate Supabase instance or test project.

1. Install Node.js 22 (the version used in [CI](./.github/workflows/quality.yml)).
2. In the repository root, install the locked dependencies:

   ```bash
   npm ci
   ```

3. Copy [.env.example](./.env.example) to `.env.local`. Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` for your test instance. Set `NEXT_PUBLIC_SITE_URL` to `http://localhost:3000` for local evaluation. Do not copy production credentials into this file or commit it.
4. Set up the test database using the repository's [Supabase migrations](./supabase/migrations). Before applying migrations with the Supabase CLI, confirm that its target is your test instance, not a live clinic. Leave live payments, messaging, and scheduled jobs unconfigured for evaluation.
5. Run `npm run dev`, then open [localhost:3000](http://localhost:3000). Opening the app verifies that the development server starts; authenticated workflows also need a configured test database and test staff account.

Use `npm run quality:ci` for the same code checks as CI. If you report a problem, use synthetic data and omit credentials and identifiable screenshots.

For the product documentation, start at the [documentation index](./docs/00_README_START_HERE.md).

## Existing documentation bundle notes

Bu ZIP repo kök dizinine açılacak şekilde hazırlandı.

Açınca beklenen yapı doğrudan şöyle olur:

```txt
project-root/
  docs/
    00-master/
    01-foundation/
    02-patient-clinical/
    03-operations/
    04-billing-claims/
    05-control-intelligence/
    screens/
    README.md
    ALL_24_MODULES_MERGED.md
    module_manifest.json
```

AI agent artık şu pathleri bulabilmeli:

```txt
docs/00-master/00_PRODUCT_MASTER_PLAN.md
docs/00-master/01_MODULE_MAP.md
docs/00-master/02_MULTI_BRANCH_ARCHITECTURE.md
docs/00-master/03_SUPABASE_BACKEND_RULES.md
docs/00-master/04_UI_UX_MASTER_RULES.md
docs/00-master/05_AI_AGENT_RULES.md
docs/01-foundation/01_ORGANIZATION_MULTI_BRANCH.md
docs/01-foundation/02_AUTH_ROLES_PERMISSIONS.md
docs/01-foundation/03_STAFF_TEAM.md
docs/01-foundation/04_SETTINGS_CONFIGURATION.md
```

## Kullanım

1. ZIP'i proje/repo köküne çıkar.
2. AI agent'a `START_PHASE_1_PROMPT.md` içindeki promptu ver.
3. Agent önce dosyaları doğrulamalı, sonra Phase 1 planı çıkarmalı.
4. Plan onaylanmadan kod yazdırma.
