# HostelFix-Bani

A separate Bani Hostel deployment based on the HostelFix application.

## Bani configuration included
- Public site choices: Old Bani, New Bani
- Block choices: New Bani Block, Block A, Block B, Block C, Block D
- Bani crest applied to the shared header, report page, sign-in page, and favicon
- Supplied Bani hostel photograph used on the homepage
- Blue-and-white branding and button styling
- Separate SQLite fallback database: `hostelfix-bani.db`
- Separate session cookie: `bani.HostelFix.Session`
- Separate project/assembly name: `HostelFix-Bani`

## Local run
From this directory:

```bash
dotnet restore
dotnet run --project HostelFix-Bani.csproj
```

Production can use the existing PostgreSQL configuration environment variables supported by `Program.cs`. Configure Bani's own database and secrets in its deployment; do not reuse Evandy's production database credentials.
