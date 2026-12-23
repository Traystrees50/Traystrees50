# GitHub consolidation plan — main account Traystrees50
Prepared 2026-12-23. NO transfers/deletes done. Owner confirms each transfer in GitHub UI (Settings → General → Danger Zone → Transfer ownership). GitHub cannot merge accounts.

## Traystrees50 (main, 11 repos — stay)
Codes-DOM (private), SSACodeChecker (private), Claimer (private), CLAIMRR.GG (public), LEAKED.GG (private), CODECRACK (private), Traystrees50 (profile README, public), desktop-tutorial (private), stake-monitor (public), leakgg-enterprise (private, default branch feature/event-code-detection), stakeengine-slot (public)

## goldengoatgardenssa (4 repos — transfer to Traystrees50)
1. smokerz-sektion-the-underground (public, main) — GAME, Pages live
2. Ballsislife (private, main)
3. leakedgg-code-tracker (public, master)
4. stakeengine-slot (public, master, 2 open issues) — ⚠️ NAME COLLISION: Traystrees50/stakeengine-slot already exists. Rename one first (e.g. goldengoat version → stakeengine-slot-goldengoat or le-goaty-slot) before transfer, or transfer will fail.

## Game Pages impact
- Current: https://goldengoatgardenssa.github.io/smokerz-sektion-the-underground/
- After: https://traystrees50.github.io/smokerz-sektion-the-underground/
- GitHub redirects old repo URLs; Pages site URL changes — old github.io link may break/redirect is NOT guaranteed for Pages. Update every shared link: IG bio link, FB posts, Discord, aunt message, manager pack.
- After transfer: Settings → Pages re-check source (GitHub Actions workflow pages.yml), re-run deploy, verify 200 + sign-in UI, check repo variable API_BASE still set if backend added.
- Player device saves are localStorage per-origin: saves on old domain will NOT carry to new domain. Announce before switching.

## Per-repo checklist
- [ ] Confirm no name collision on Traystrees50
- [ ] Note Actions secrets/variables (secrets do NOT transfer reliably — re-add; never paste in chat)
- [ ] Note webhooks, deploy keys, Pages settings, branch protection
- [ ] Transfer in UI as goldengoatgardenssa → new owner Traystrees50, confirm
- [ ] Re-select repo for Muse GitHub App under Traystrees50
- [ ] Re-enable Actions if paused, re-check Pages, verify live URL
- [ ] Update local git remotes + all shared links
- [ ] Keep goldengoatgardenssa account as backup, do not delete

## Risks
- stakeengine-slot collision (above)
- Pages URL change + localStorage save loss on old origin
- Secrets/webhooks/Actions may need re-adding; workflows may pause on transfer
- Redirects break if a new repo is created with old name under goldengoatgardenssa
- Transfer is owner-only, one repo at a time, irreversible-ish (can transfer back)
