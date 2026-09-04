# Plan Finder — web build

Generated output. **Do not edit anything here.**

Built from the private `carrster43/PlanFinder` repository by
`scripts/deploy-web.sh`, and overwritten wholesale on every deploy.

Served at https://carrster43.github.io/planfinder-web/

The Supabase anon key in this bundle is public by design: it identifies the
project, and row level security is what protects the data. It cannot read
another agency's clients — the policies call `my_agency_ids()`, which is
revoked from `anon`.
