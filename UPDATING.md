# Keeping this site current

This is Alan Fuller's public AI-research portfolio (https://alanfuller15.github.io), linked from job applications. Hiring reviewers read it.

## Source of truth
- Research results and methods come from the private repo `alanfuller15/mathengineai` (its `index.html` research notes).
- `.sync/source_commit` holds the mathengineai commit last carried into this site.

## Rules for any update
1. State every result at exactly the strength proved. Never upgrade "computer-assisted" or "local" results, never drop "not peer reviewed" unless a peer-reviewed publication actually exists.
2. Only add a result once it has the check record the notes give (independent replay, statement audit, etc.). Open problems stay labelled open.
3. Numbers must match the source notes exactly. No estimates.
4. Keep the existing design (index.html, single file, white/ink/teal, Libre Caslon Text + Inter). Edit the data arrays in the script (F = headline figures, RS = results, CK = checks, M = methods) rather than restructuring.
5. Link only to public things. mathengineai and Twistronics repos are private.
6. Keep the AI-use disclosure in the footer.
7. After editing, commit as "Alan Fuller <alanfuller15@gmail.com>", update `.sync/source_commit`, push to main. Pages deploys in about a minute.
