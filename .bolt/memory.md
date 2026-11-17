# Project memory

## Product intent & audience

- Project named **Radio ZIGOMAR FM**, intended for the GitHub repo `github.com/zigomar007/cafe`
- Likely a web presence for a radio station and/or café concept (repo name "cafe" + "Radio ZIGOMAR FM")
- Primary language: French — user communicates in French; UI/content likely French-first

## Brand personality & voice

- Project name suggests a warm, local radio/café identity ("ZIGOMAR")
- Tone likely informal and community-oriented (radio + café)

## Visual design & UX direction

- Not yet inferred from concrete design output; awaiting first implemented screens

## Decisions, constraints & rationale

- Stack: **Vite + React** (JSX, Tailwind CSS, React hooks, Lucide React icons)
- Path alias `@/` → `src/` for project imports
- User cannot push to GitHub directly from Bolt; must use Bolt's GitHub integration UI
- Target repo was empty; Bolt cannot import an empty repo — must link/push via Bolt GitHub icon instead
- Deployment considered via Netlify or Vercel once code is on GitHub

## Open questions & assumptions

- **Assumption**: Project is a French-language site for a radio station possibly tied to a café
- **Unknown**: Exact features (live stream player? schedule? menu? contact? blog?)
- **Unknown**: Whether "cafe" repo name is final or will be renamed
- **Unknown**: Brand colors, logo assets, typography preferences
- **Unresolved**: Whether user successfully linked Bolt project to GitHub repo