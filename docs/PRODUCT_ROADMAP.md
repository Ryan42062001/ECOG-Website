# Product roadmap

## Historical progression

- Phase 1 foundation — completed
- Phase 2 design system — completed
- Phase 3 homepage — completed
- Phase 4 New Here — completed
- Phase 5 About & Leadership — completed
- Phase 6 Ministries — completed
- Phase 7 Messages — completed
- Phase 8 Events — completed
- Phase 9 Giving & Contact — completed
- Phase 10 content migration/reconciliation — completed
- Phase 11 accessibility / SEO / performance / quality — completed
- Phase 12 launch-validation scaffolding — merged/completed as pre-launch infrastructure
- ECOG-P01 source-readiness work — completed/closed; production launch not authorized

Production hosting/domain cutover is complete. Production indexing remains separately controlled and NOT AUTHORIZED. PR #15 is closed unmerged as historical evidence.

## ECOG-P01 — Production Cutover & Launch Verification

- State: CLOSED
- Risk: HIGH
- Status: CLOSED / PRODUCTION LAUNCH NOT AUTHORIZED

Closure outcome:

1. PR #15 was reconciled against current canonical main without copying stale product blobs.
2. Sunday worship was confirmed by the Product Owner as 10:00 AM.
3. `everettchurchofgod.com` was approved as the primary production host, with `www` intended to redirect/alias to the apex.
4. Launch without a giving link was approved unless an external destination is independently verified.
5. The source-readiness candidate passed FAST, exact-head FULL PHASE CI, and fresh independent HIGH-risk audit.
6. PR #18 was explicitly authorized by Ryan and merged to canonical main at `9b369af46cee0f4d3fcaf2772b007782287a8e89`.
7. Post-merge FAST run `36955932363` passed.
8. The independent audit's stale lifecycle-header finding is corrected by Closure Sync.
9. No production launch, DNS/Cloudflare mutation, Pages enablement/settings/custom-domain mutation, CNAME activation, or production indexing was authorized by the phase merge.

Remaining production-launch prerequisites:

1. Establish Ryan-controlled registrar access and domain ownership/renewal control.
2. Establish Ryan-controlled Cloudflare/DNS access or a safe zone handoff.
3. Preserve the complete DNS/routing/TLS configuration, including MX/SPF/DKIM/DMARC and every non-web record.
4. Establish and verify a Ryan-controlled hosting target.
5. If GitHub Pages is selected, verify enablement, source/build health, project URL, noindex behavior, custom-domain readiness, and HTTPS/certificate state.
6. Preserve and test mail and other non-web services through any nameserver or DNS change.
7. Reverify launch-time public facts, compatibility routes, indexing safeguards, sitemap/canonical behavior, and the external giving boundary.
8. Obtain a separate explicit Product Owner authorization for the exact production-launch actions.

Kingdom Church Websites controlled the observed Cloudflare zone during ECOG-P01, while Ryan-controlled zone access remained unestablished. That operational handoff remains a production-launch blocker, not a claim of completed launch readiness.


## ECOG-P02 — Production Hosting & Domain Cutover

- State: CLOSED
- Risk: HIGH
- Status: CLOSED / PRODUCTION HOSTING & DOMAIN CUTOVER VERIFIED

Objective:

Move the already-verified ECOG site from staging hosting to a controlled production-domain cutover without losing DNS authority, breaking unrelated domain services, prematurely enabling indexing, or depending on the cancelled Kingdom hosting environment.

### ECOG-P02 closure outcome

- Production domain cutover: VERIFIED COMPLETE.
- Canonical production host: `https://everettchurchofgod.com`.
- `www` production entry point: owner smoke-tested successfully.
- Authoritative DNS: Ryan-controlled Cloudflare on `jaime.ns.cloudflare.com` / `meiling.ns.cloudflare.com`.
- GitHub Pages DNS check: SUCCESS.
- HTTPS certificate: ISSUED; Enforce HTTPS enabled.
- Production indexing: NOT AUTHORIZED and remains blocked.
- Registrar transfer/EPP: NOT AUTHORIZED; deferred to a later separately controlled action.
- DNSSEC/DS changes: NOT AUTHORIZED.
- Canonical cutover merge SHA: `7637332c3c250e15a723c0c14118c726279bfdd9`.
- Post-merge FAST: `37130439079` SUCCESS.
- Pages deployment: `37130438697` SUCCESS.

Activation / pre-cutover state (historical):

1. ECOG-P01 is CLOSED and source readiness is complete.
2. GitHub Pages is enabled from canonical `main` / `/(root)`.
3. GitHub Pages deployment run `36957798523` succeeded on `fdcb14aede80215f45b898dd725e1ae633afae49`.
4. Owner preview verified desktop, mobile/responsive navigation, and the custom 404 on the GitHub Pages staging URL.
5. A Ryan-controlled Cloudflare zone exists but is still pending nameserver delegation.
6. The new Cloudflare zone is prepared with GitHub Pages website DNS records.
7. eNom is the current registrar identified by the Kingdom handoff and an EPP/auth code is available.
8. Kingdom hosting/Cloudflare service is expected to terminate October 2, 2026.
9. The domain is not used for email.

Phase requirements:

1. Independently verify the staging host and current repository launch-state safeguards.
2. Record the exact Cloudflare/registrar handoff state and cutover dependencies.
3. Define the exact GitHub Pages custom-domain and repository `CNAME` strategy without activating it before authorization.
4. Define the exact nameserver transition from Kingdom's Cloudflare nameservers to Ryan's assigned Cloudflare nameservers.
5. Verify DNSSEC/DS-record prerequisites before any nameserver mutation.
6. Preserve production indexing blocks during the hosting/domain cutover.
7. Define verification for apex, `www`, HTTPS/certificate provisioning, routing, legacy routes, and custom 404 after delegation.
8. Define rollback/continuity behavior for failure before and after Kingdom hosting termination.
9. Keep registrar transfer separate from DNS activation; use the EPP code only after the Ryan-controlled Cloudflare zone is active and the transfer prerequisites are verified.
10. Obtain explicit Product Owner authorization for the exact production cutover mutations before performing them.
11. After successful domain/hosting cutover, treat production indexing activation as a separately controlled release decision.

Owner-preview punch-list evidence (historical):

1. A public lookup reported no parent DS record; this clears the preview-time active-DS blocker only.
2. DS and current authoritative NS must be queried again immediately before delegation; missing, inconsistent, or inconclusive evidence is a STOP.
3. Ryan currently lacks eNom control-panel access, so an identified authorized registrar operator remains required.
4. Any GitHub-created operational `main:/CNAME` commit must be captured by exact SHA, validated by FAST, and reconciled as post-cutover/closure evidence without silently retargeting the pre-cutover audit SHA.

Post-audit cutover remediation (historical):

1. Previous immutable audit target `c4dc1357c0d363d0a5f43a305a4ad99d808e20b4` passed the independent HIGH-risk audit.
2. Product Owner production-cutover authorization is recorded in PR #20 comment `5969764264`.
3. The attempted GitHub Pages Custom Domain save for `everettchurchofgod.com` safely failed because Protect Main blocked GitHub's direct `CNAME` commit.
4. Manager remediation authorization is recorded in PR #20 comment `5969870029`; Protect Main remains unchanged.
5. The replacement strategy carries the exact root `CNAME` through PR #20's protected path.
6. The replacement SHA requires new FAST, exact-head FULL, immutable freeze, and targeted fresh HIGH-risk re-audit; the previous audited SHA is not silently retargeted.
7. Production launch, DNS changes, Pages custom domain, and Cloudflare cutover are authorized but not represented as completed.
8. DNSSEC changes, registrar transfer, and production indexing remain NOT AUTHORIZED.
9. Failed remediation head `c231fb0c0449ce0d10fe3bd6f9a520bc20b9f46c` produced FAST run `37128476415`: FAILURE in `scripts/validate-launch-state.js`; its 26 release-shape adversarial tests had already passed.
10. Manager scope expansion in PR #20 comment `5969998505` authorizes the seventh cumulative path so hosting and indexing validation can be separated.
11. Custom-domain hosting does not authorize search indexing. The current authorized CNAME must coexist with active-page `noindex,nofollow` and the blocking `robots.txt` until a later separate indexing release.
12. Expanded-scope head `e3e74e402b9c3892a7bcacebe1fe686363b0e237` produced FAST run `37129324800`: FAILURE with 33/34 tests passing; the sole failure was an unanchored `Allow:` directive regex matching inside `Disallow:`. The bounded replacement anchors directives to complete lines.


## ECOG-P03 — Homepage Facebook Spotlight

- State: CLOSED
- Risk: LOW
- Status: CLOSED / FACEBOOK HOMEPAGE RELEASE VERIFIED
- Manager activation: [Issue #23](https://github.com/Ryan42062001/ECOG-Website/issues/23)
- Original canonical baseline: `8b78795081f66c72a31432e6e62cc7670decfa47`
- Original feature branch: `phase/ecog-p03-homepage-facebook-spotlight`
- Release PR: [#24](https://github.com/Ryan42062001/ECOG-Website/pull/24) — MERGED / CLOSED
- Frozen approved release candidate: `ca84a8930249e127551280bd0b56d6377debed7d`
- Canonical merge SHA: `8a58798c9784aebef26a39f0880c0ee8aaf5f2cd`
- Closure Sync: separate `phase/ecog-p03-closure-sync` documentation-only branch and DRAFT PR; separately authorized merge required
- Indexing: NOT AUTHORIZED

### Released scope and owner acceptance

Preserved the existing cyan **Plan Your Visit** and outlined **Watch a Message** hero actions, added the matching outlined **Visit Our Facebook** pill button linking to https://www.facebook.com/EverettCOG/, and retained the separate **Stay Connected With Our Church Family** section immediately after service times. The Facebook links are accessible external links with new-tab context; there is no embedded feed, SDK, tracker, new font, authentication, or new library.

Ryan requested the hero correction after an initial mobile preview, then expressly accepted the corrected three-button presentation. After the merged release, Ryan opened the production homepage and confirmed all three hero buttons, including the outlined Facebook action, appear as expected. That confirmation is **owner-observed homepage production smoke evidence**, not independently established coverage for every route. Manager acceptance and Closure Sync authorization: [PR #24 comment 6428217574](https://github.com/Ryan42062001/ECOG-Website/pull/24#issuecomment-6428217574).

### Exact release and historical validation evidence

| Stage | SHA / evidence | Verified result |
| --- | --- | --- |
| Initial candidate FAST | [40401573279](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40401573279) | FAILURE (historical) |
| Initial implementation FAST | [40401849954](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40401849954) | FAILURE (historical, 30/35 adversarial tests) |
| First-preview head | `346c239118b820f1e67cad6b992dd5e91bb24096`; [FAST 40402008658](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40402008658) | SUCCESS (historical, before hero correction) |
| Manager punch list | [PR #24 comment 6427620205](https://github.com/Ryan42062001/ECOG-Website/pull/24#issuecomment-6427620205) | Outlined hero Facebook button authorized |
| Corrected owner-preview head | `4b37841328d1f501dc5b96ae3b0d7026c049c1e3`; [FAST 40404116363](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40404116363) | SUCCESS, 35/35 adversarial tests |
| Owner preview acceptance and Phase Sync authorization | [PR #24 comment 6427794726](https://github.com/Ryan42062001/ECOG-Website/pull/24#issuecomment-6427794726) | Preview design accepted, not itself merge/deploy authority |
| Frozen Phase Sync candidate | `ca84a8930249e127551280bd0b56d6377debed7d`; [FAST 40405308945](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40405308945) | SUCCESS, 35/35 adversarial tests |
| Protected release merge | PR #24; `8a58798c9784aebef26a39f0880c0ee8aaf5f2cd` | MERGED / CLOSED |
| Post-merge canonical FAST | [40406287504](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40406287504) | SUCCESS on exact canonical SHA |
| GitHub Pages deployment | [40406286224](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40406286224) | SUCCESS; build and deploy on exact canonical SHA |
| Post-production owner homepage smoke | [Manager comment 6428217574](https://github.com/Ryan42062001/ECOG-Website/pull/24#issuecomment-6428217574) | Three hero actions observed and accepted |

### Closure boundaries

The released PR #24 touched only the five originally approved paths: `index.html`, `assets/css/main.css`, `.ai/CURRENT_PHASE.md`, `docs/PRODUCT_ROADMAP.md`, and `docs/ecog-p03-homepage-facebook-spotlight.md`.

Closure Sync itself is limited to the **three documentation paths**. P02 remains CLOSED with all original authorization fields and closure evidence unchanged. Canonical production hosting is not permission to index: active-page `noindex,nofollow` and `robots.txt` sitewide `Disallow: /` remain in force; production indexing, DNSSEC changes and registrar transfer remain NOT AUTHORIZED. No HTML, CSS, JS, contact, CNAME, sitemap, metadata, DNS/Cloudflare, Pages configuration, or infrastructure changes are part of Closure Sync.

Completion of documentation-only Closure Sync requires a NEW exact-head FAST on its own HEAD and Manager review. The Closure Sync draft PR must not be merged or deployed by the Builder. ECOG-P04 source work is separate and does not begin in this assignment.

## ECOG-P04 — Facebook Hero Branding & Homepage Phone Visibility

- State: CLOSED
- Risk: LOW
- Status: CLOSED / FACEBOOK HERO BRANDING & HOMEPAGE PHONE RELEASE VERIFIED
- Contract: [Issue #25](https://github.com/Ryan42062001/ECOG-Website/issues/25)
- Manager closure authority: [PR #27 comment 6430627525](https://github.com/Ryan42062001/ECOG-Website/pull/27#issuecomment-6430627525)
- Original canonical baseline: `7037d42005ca50462c65b52c132b6ab277157ce8`
- Owner-approved product-source SHA: `6e9a4a5c7ab3c48fd473b18539191a5a64f399b3`
- Frozen release HEAD: `c995fc16a0b9923037261e41639bec9f806a4567`
- Release PR: [#27 — MERGED / CLOSED](https://github.com/Ryan42062001/ECOG-Website/pull/27)
- Canonical merge SHA: `a9207c879220c0a8b121eabae0155c9cfcf1aa58`
- Closure branch: `phase/ecog-p04-closure-sync` — documentation-only DRAFT PR; separate protected merge permission required
- Production Indexing: NOT AUTHORIZED

### Released scope

The existing third hero action **Visit Our Facebook** alone became the Facebook-blue `#0866FF` filled pill with white decorative inline f logo and white text, darker hover and visible focus. The existing first cyan **Plan Your Visit**, second outlined **Watch a Message**, mobile full-width stacking, official Facebook destination/new-tab disclosure and standalone Facebook spotlight stay unchanged. A fourth service-strip item now shows **Call Us — 814-652-9287** linked to `tel:+18146529287`, preserving Sunday Worship 10:00 AM, Wednesday Bible Study 7:00 PM and Everett PA, with home-scoped 4/2/1 responsive layout and no Contact page changes.

### Source approval, release and verification history

| Stage | Exact evidence | Result |
| --- | --- | --- |
| Approved owner preview product | `6e9a4a5c7ab3c48fd473b18539191a5a64f399b3`, [FAST #40418871876](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40418871876) | SUCCESS, 35/35 adversarial tests; Vercel preview READY |
| Design acceptance | [Owner comment #6430262021](https://github.com/Ryan42062001/ECOG-Website/pull/27#issuecomment-6430262021) | Both designs approved; not yet production authorization |
| Documentation-only Phase Sync | `c995fc16a0b9923037261e41639bec9f806a4567`, [FAST #40424969206](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40424969206) | SUCCESS, 35/35 adversarial tests |
| Manager exact-head FULL | [#40425362804](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40425362804) | SUCCESS, including deterministic repeat |
| Manager immutable LOW-risk freeze | [Comment #6430489746](https://github.com/Ryan42062001/ECOG-Website/pull/27#issuecomment-6430489746) | Frozen at `c995fc16a0b9923037261e41639bec9f806a4567`; independent audit not required at LOW risk |
| Separate explicit owner merge and Pages publication authorization | [Comment #6430512182](https://github.com/Ryan42062001/ECOG-Website/pull/27#issuecomment-6430512182) | Approved the precise P04 release; no indexing/infrastructure authorization |
| Protected release merge | [PR #27](https://github.com/Ryan42062001/ECOG-Website/pull/27), canonical SHA `a9207c879220c0a8b121eabae0155c9cfcf1aa58` | MERGED / CLOSED |
| Post-merge canonical FAST | [#40425685834](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40425685834) | SUCCESS on exact merge SHA |
| GitHub Pages build and deployment | [#40425685263](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40425685263) | SUCCESS on exact merge SHA, including build and deploy |
| Production-homepage owner smoke | [Manager comment #6430627525](https://github.com/Ryan42062001/ECOG-Website/pull/27#issuecomment-6430627525) | Ryan observed and liked both changes on live homepage; not comprehensive dialer/keyboard/device/route testing |

### Closure controls

P04 is **CLOSED / FACEBOOK HERO BRANDING & HOMEPAGE PHONE RELEASE VERIFIED** as a product-release lifecycle outcome. The separate Closure Sync is an administrative three-file draft PR, not an additional product release. This closure sync leaves product `index.html` blob `58014608ba0490ed3706512f68ce51841fdcad7b`, `assets/css/main.css` blob `935c03f82d1d51d891383f46e9cfd34783ceb130`, Contact page, CSS/JS, all other site assets and legacy routes unchanged.

All pre-P04 roadmap text above remains exact, including P02 and P03 historical CLOSED evidence. P02's structured authority and P03's source closure remain protected. Active-page `noindex,nofollow` and `robots.txt` `Disallow: /` remain; Production Indexing, DNSSEC, registrar/EPP and infrastructure changes are NOT AUTHORIZED. No CNAME, sitemap, canonical/OG metadata, Pages settings, DNS, Cloudflare, TLS or production behavior is changed.

Closure Sync requires a **NEW exact-head FAST**, Manager independent review and separate explicit protected-PR merge authorization. The Builder must STOP without FULL, freeze, audit, PR ready, merge, deployment or new-phase source work.


## ECOG-P06 — Google Search Indexing Readiness & Controlled Launch

- State (ECOG-P06): CLOSURE_READY
- Risk (ECOG-P06): HIGH
- Status (ECOG-P06): CLOSURE_READY / GOOGLE HOMEPAGE INDEXED / FINAL VALIDATION PENDING
- Closure Sync Manager authority: [Issue #30 #6513629723](https://github.com/Ryan42062001/ECOG-Website/issues/30#issuecomment-6513629723)
- Current protected production `main`: `0fb47ee16596296c618e107016a3c8990cbfaa07` unchanged; P06 feature PR #31 CLOSED/MERGED; P07 Issue #32 CLOSED; P06 Issue #30 OPEN.
- Fresh independent HIGH-risk re-audit **PASS** at `d6d4ed138e68a28f817e887e2521e3baf3ee0737`; separately owner-authorized exact-SHA release [#6458597968](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6458597968); production merge `b8f5d1a13413d2145066e8dc7920048b83fe0233`, Pages deployed.
- Live P06 owner checks: **12/12 HTML pages HTTP 200 + `index,follow` + correct HTTPS apex self-canonical**; engineering docs/scripts now **404**, Events/Sermons JSON accessible.
- October 29, 2026 owner GSC: **HOME PAGE IS INDEXED** at `https://everettchurchofgod.com/`; Googlebot smartphone last crawl Oct 29 **10:11:36 AM**, crawl allowed YES, fetch SUCCESSFUL, indexing allowed YES.
- Current Google-selected canonical: **Inspected URL** (`https://everettchurchofgod.com/`) matching user-declared canonical, replacing stale Oct 21 external-canonical indexed-data for the homepage. Unrelated external site remains a historical referring page only.
- Direct Google Sitemaps report: submitted `https://everettchurchofgod.com/sitemap.xml`, **Success**, submitted/last read Oct 27, 2026; **12 discovered URLs, 0 videos — NOT 12 indexed**. Sitewide indexed count and non-homepage URL states remain **UNKNOWN**.
- URL Inspection's Discovery → Sitemaps note **Temporary processing error** while direct Sitemap status remains Success; monitoring note only, not a failed submission or request to resubmit.
- Closure state **CLOSURE_READY / FINAL VALIDATION PENDING**; new three-file DRAFT docs PR, NEW FAST, Manager review, separate exact-docs-SHA owner merge approval, postclosure checks, then Issue #30 closure.

### Current P06 release and Search Console monitoring (controlling)

P06 indexing/publication and correct homepage canonical objectives are verified. The other eleven sitemap URLs are discovered but not necessarily indexed; periodically monitor Page indexing, duplicate legacy routes/canonical selection and the URL Inspection sitemap diagnostic. No new Google sitemap/request/indexing operations or site modifications are authorized. The pre-release source/CI and earlier failed audit milestones **below** remain historical snapshots, not today's live site.

### Historical P06 pre-release readiness and audit milestones

- Manager contract: [Issue #30](https://github.com/Ryan42062001/ECOG-Website/issues/30)
- Stage 2A authority: [#6431997735](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6431997735)
- Stage 2B authority: [#6432299293](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6432299293)
- Manager Phase Sync authority and owner-preview acceptance: [#6432931901](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6432931901)
- Original canonical base: `27051868f0ebb2432efe19e5f5b1634b4876c27d`
- Accepted indexing-candidate product SHA: `6fb12ab5da5874dad0e0b1809ecf21c7fe84a722`
- Accepted exact product FAST: [#40439661687](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40439661687) — SUCCESS, 68/68 plus complete validation union
- Pull request: [#31](https://github.com/Ryan42062001/ECOG-Website/pull/31) — DRAFT / OPEN / UNMERGED
- Branch source mode: `INDEXABLE_CANDIDATE` / Production indexing release authority **NOT GRANTED**
- P05 status: [Issue #29](https://github.com/Ryan42062001/ECOG-Website/issues/29) OPEN — operational registrar transfer complete, **final ownership/email/MFA/billing assurance pending** ([evidence](https://github.com/Ryan42062001/ECOG-Website/issues/29#issuecomment-6432876462)).
- Indexing production release: NOT AUTHORIZED.

### Accepted owner preview and candidate boundaries

Ryan accepted the unchanged visual design and intended **12 public indexing pages** at exact SHA `6fb12ab5da5874dad0e0b1809ecf21c7fe84a722`. In that unmerged source candidate, precisely twelve intended HTML pages have one `index,follow` robots meta; draft-branch `robots.txt` is exactly `User-agent: *`, `Allow: /` and `Sitemap: https://everettchurchofgod.com/sitemap.xml`. Original titles/descriptions/apex self-canonicals/OG URLs, church facts, page content/links, 12-entry `sitemap.xml`, CSS/JS/assets, CNAME, 11 active legacy meta-refresh routes and retired/404 pages are unchanged. **Protected live `main` still has 12 `noindex,nofollow` pages and robots `Disallow: /`**; no Google submission/indexing request has been made.

The exact source FAST [#40439661687](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40439661687) passed all 68 tests (original 35 cases + 33 Stage 2A fixtures), full launch/content/site/performance validations. Owner's 2026-10-26 23:03 ET read-only HEAD evidence ([comment #6432713858](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6432713858)) proves **302 to Vercel SSO with `X-Robots-Tag: noindex`** on immutable source preview root, /about.html and branch alias. It does not prove authenticated HTTP 200 header coverage. GitHub Pages project staging root/about previously redirected 301 to canonical production; ten additional legacy HTTP statuses remain unverified.

### Timeline and fail-closed safeguards

- Stage 1: [FAST #40436219160](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40436219160) SUCCESS, 35/35; 12-page SEO/sitemap/GSC historical inspection recorded.
- Stage 2A: [FAST #40437724407](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40437724407) SUCCESS, 68/68; earlier [#40437658742](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40437658742) FAILED 67/68 (preview-check test assertion wording; later corrected). Unique P06 candidate source mode validated separately from historical P02 restriction.
- Stage 2B first candidate: [FAST #40439468163](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40439468163) FAILED 37/68 due to old BLOCKED fixture assumptions; original 35 test bodies preserved, fixtures isolated in temporary blocked snapshot.
- Owner-accepted exact Stage 2B product: `6fb12ab5da5874dad0e0b1809ecf21c7fe84a722`, [FAST #40439661687](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40439661687) SUCCESS 68/68. Owner acceptance and docs-only Phase Sync authorized in [#6432931901](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6432931901).
- Phase Sync: ONLY `.ai/CURRENT_PHASE.md`, `docs/PRODUCT_ROADMAP.md`, `docs/ecog-p06-search-indexing-readiness.md` changed. The cumulative PR remains **18 authorized paths** (3 docs + 2 scripts + 12 HTML + robots); both scripts and the approved 12+robots product blobs are unchanged. The Phase Sync commit requires its own **NEW exact-head FAST**, which is recorded in PR #31 after observation rather than falsely copied from the earlier source run.

Earlier P02/P03/P04 CLOSED history above is preserved byte-for-byte. Historical P02 `Production Indexing: NOT AUTHORIZED` remains intact. P05 Cloudflare registration/transfer operationally confirmed Active, transfer within last 60 days, expiry 2027-11-28, auto-renew on, but legal/church registration authorization, church-controlled email verification, MFA/admin/backup access and billing assurance are still outstanding. Do not declare P05 CLOSED or indexing authorized.

**STOP at FREEZE_READY / OWNER PREVIEW ACCEPTED / MANAGER FULL PENDING.** Manager next reviews Phase Sync SHA/FAST and separately controls FULL, HIGH-risk immutable freeze, fresh independent HIGH-risk audit, P05 final release prerequisites and Ryan's subsequent exact-frozen-SHA protected-merge/indexing consent. No Builder FULL, freeze, audit, PR-ready, merge, deploy, sitemap submit, GSC indexing request, registrar/DNS/Cloudflare/Vercel/Pages change or production release.

### Independent audit punch-list — Jekyll publish boundary remediation

Manager remediation authority: [PR #31 comment #6433412720](https://github.com/Ryan42062001/ECOG-Website/pull/31#issuecomment-6433412720). Owner's read-only live HTTP checks on protected `main` showed direct requests to `docs/PRODUCT_ROADMAP.md` and `scripts/validate-launch-state.js` return **200**, making the former frozen candidate inadequate for a controlled Google indexing release. Neither file was asserted to expose credentials. The previously immutable SHA `aa9ea1599b947f006d4947a9ed4fefd210fea3bc` is **STALE / NO LONGER VALID FOR AUDIT OR RELEASE**.

A focused `_config.yml` excludes only engineering-only paths `docs/`, `scripts/`, `.ai/`, `.github/`, `.history/`, `README.md`, and `AGENTS.md`. The `data/` directory is deliberately NOT excluded: both browser-required `data/events.json` and `data/sermons.json` are retained and verified byte-identical to source, along with all twelve public HTML pages, twelve legacy compatibility files, retired/404 pages, CSS/JS, sitemap, CNAME and robots. FIVE new negative/positive tests use the actual output of a scratch build with `ghcr.io/actions/jekyll-build-pages:v1.0.13`, the same GitHub Pages production Jekyll builder. The artifact scanner verifies engineering documents/scripts are absent and necessary public files present. All prior 68 cases are preserved.

The code-only remediation SHA `b7ad1d3900b8c52b531c0e03688bc0207816d2d1` passed [FAST #40448024210](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40448024210) **SUCCESS, 73/73**, complete validation union, FULL skipped. NEW exact-head FAST is required for the P06 documentation lifecycle checkpoint and will be recorded in PR #31 after observation. Exactly **19 authorized cumulative PR paths**: original 18 plus only `_config.yml`. Twelve accepted public HTML/robots blobs, scripts other than the bounded existing test file, CSS/JS, JSON content, legacy routes, sitemap, CNAME and workflows stay byte-identical.

P06 source mode remains `INDEXABLE_CANDIDATE` on **DRAFT / UNMERGED** PR only. Production indexing release authority remains **NOT GRANTED**; protected `main` retains original noindex and robots Disallow. Passing Jekyll output tests proves a representative build, **not that existing live 200 engineering URLs have disappeared**; only a later separately authorized deployment permits production HTTP recheck. Existing preview SSO/noindex evidence applies to the earlier exact SHA; new preview protection must be rechecked. P05 registration transfer is operationally complete but final administrative assurances remain outstanding.

**STOP for Manager**: new exact-head FULL and deterministic repeat, NEW immutable HIGH-risk freeze, FRESH independent re-audit, final P05 administrative control checks, and Ryan's separate exact-frozen-SHA protected merge/indexing authorization. No Builder FULL, freeze, audit, merge, publishing, sitemap submission, Search Console indexing request or infrastructure changes.


## ECOG-P07 — Post-Launch Navigation, Belief Cards & Apple/Google Maps

- State (ECOG-P07): CLOSURE_READY
- Risk (ECOG-P07): MEDIUM
- Status (ECOG-P07): CLOSURE_READY / FINAL VALIDATION PENDING
- Manager original contract: [Issue #32](https://github.com/Ryan42062001/ECOG-Website/issues/32)
- Closure Sync authority: [Issue #32 #6513328213](https://github.com/Ryan42062001/ECOG-Website/issues/32#issuecomment-6513328213)
- Original owner-accepted product SHA: `9ba114575baf0a7b25b1b8084edd66e603f7307d`
- FROZEN / independently audited source SHA: `91c8a00eb0757dad94199eec2713de0d72acaf57`
- Fresh independent [MEDIUM audit PASS #6512772175](https://github.com/Ryan42062001/ECOG-Website/pull/33#issuecomment-6512772175) with no medium/blocker source defects
- [Product Owner explicit EXACT-source production release permission #6512965830](https://github.com/Ryan42062001/ECOG-Website/pull/33#issuecomment-6512965830)
- Product PR [#33](https://github.com/Ryan42062001/ECOG-Website/pull/33): CLOSED / MERGED
- Protected production merge SHA: `9c42eec7af733f6b8a71d612d3a17e0db1cedd81`
- Exact merge-sha [postmerge FAST #40988687568](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40988687568): SUCCESS **79/79** plus complete validation union and real Jekyll publishing-boundary test
- Exact merge-sha [Pages deployment #40988687355](https://github.com/Ryan42062001/ECOG-Website/actions/runs/40988687355): SUCCESS (build and deploy)
- [Owner live production HTTPS smoke #6513293212](https://github.com/Ryan42062001/ECOG-Website/issues/32#issuecomment-6513293212): **10/10 expected HTTP statuses PASS**
- Owner live visual/device acceptance: **“Yes i verified that”**, captured in [Manager Closure Sync authorization #6513328213](https://github.com/Ryan42062001/ECOG-Website/issues/32#issuecomment-6513328213)
- Closure docs: NEW branch `phase/ecog-p07-closure-sync` from `9c42eec7af733f6b8a71d612d3a17e0db1cedd81`, ONE new DRAFT PR (not merged, no production source edits)
- P07 Issue #32: **OPEN / formal closure pending separate docs merge + postclosure verification**. P06 Issue #30 separately OPEN for Google Search indexing monitoring.

### Verified released functionality

The owner-accepted and audited P07 package is **deployed in production**: Contact after Give in shared desktop/mobile navigation; all seven readable dark, horizontally centered H3 belief headings in white About cards with unchanged doctrine text and left-aligned paragraphs; and clearly labeled Apple Maps FIRST, original Google Maps SECOND on Home, New Here and Contact. The owner's earlier exact-source preview had 3/3 tested unauthenticated **302 Vercel SSO + `X-Robots-Tag: noindex`** requests ([source evidence](https://github.com/Ryan42062001/ECOG-Website/pull/33#issuecomment-6512456973)). The fresh MEDIUM-risk independent audit concluded PASS before owner-authorized release. Owner separately confirmed the LIVE visible features and map handoffs as observed, not as an exhaustive browser/platform certification.

The production [HTTP smoke evidence](https://github.com/Ryan42062001/ECOG-Website/issues/32#issuecomment-6513293212) measured **200** at `/`, `about.html`, `new-here.html`, `contact.html`, `robots.txt`, `sitemap.xml`, `data/events.json`, `data/sermons.json`, and **404** at `docs/PRODUCT_ROADMAP.md`, `scripts/validate-launch-state.js`. These are URL-status measurements, not claims of Google indexing, verified response bodies or exhaustive accessibility tests. The P06 original robots/sitemap, Jekyll exclusions, canonical/meta and public JSON assets remain unchanged; P06 #30 is still separate and OPEN.

### Bounded Closure Sync — NOT FORMALLY CLOSED YET

This Closure Sync creates exactly one new docs-only DRAFT PR from `9c42eec7af733f6b8a71d612d3a17e0db1cedd81`, modifying **only** `.ai/CURRENT_PHASE.md` top P07 section, the appended P07 section of this roadmap and `docs/ecog-p07-post-launch-usability.md`. All **pre-P07 roadmap bytes** and P06/P02–P04 history are immutable. Every product code, image/asset, 79 tests, P06 indexed-candidate policy, robots, sitemap, CNAME, `_config.yml`, Events/Sermons JSON, 404/retired/legacy and CI workflow path remains identical to production `9c42eec7af733f6b8a71d612d3a17e0db1cedd81`. The NEW closure-docs HEAD must pass **NEW exact-head FAST and full validation union**, with run details posted on its draft PR after observation.

**STOP: CLOSURE_READY / FINAL VALIDATION PENDING**. Manager reviews new SHA/diff/FAST, obtains separate Ryan **exact closure-docs SHA merge permission**, and only then may perform guarded protected merge, post-closure FAST/Pages verification and P07 Issue #32 CLOSED state transition. No Builder merge, ready-for-review, deployment, Google Search Console or production infrastructure/provider setting action.


## ECOG-P08 — Homepage Phone Position & Verified Giving QR

## Direct giving revision · PR #38

The owner confirmed that https://everettcog.churchcenter.com/giving opens the church giving page. Both visitor actions and the replacement static QR use that exact URL. The SVG retains its 196px dimensions and four-module white border. SHA-256: `e0843eaa2999f66b06ded5eefefac1a90052f40da91753d43844349e31f92520`. The receiving account still requires church-admin confirmation. Current CI and preview evidence belongs to the revision commit on PR #38. Fresh independent review and final production approval are pending. [Manager authorization](https://github.com/Ryan42062001/ECOG-Website/pull/38#issuecomment-7603833177).

### Historical record before the direct giving revision


- State (ECOG-P08): PREVIEW_READY — nonproduction owner review
- Risk: HIGH for real-money donor destination; LOW for homepage cell order/layout
- Binding Manager source authority: Issue #37, comment https://github.com/Ryan42062001/ECOG-Website/issues/37#issuecomment-6783047049
- Protected production baseline: f04e7ef6f49f5113fe99eafa4535c8a1c38b202c, unchanged
- Branch: phase/ecog-p08-homepage-giving-qr; one DRAFT PR, unmerged
- QR and visible provider link: https://everettcog.churchcenter.com/home (Church Center HOME portal, not a confirmed direct donation form)
- Recipient and actual donation availability: UNVERIFIED; pastor/authorized admin and Owner must independently confirm before any production release

The four homepage service cells are Sunday Worship (10:00 AM), Wednesday Bible Study (7:00 PM), Call Us (unchanged 814-652-9287 / tel:+18146529287), and Give Online / Church Center QR, in that order. The former Join Us city-only cell leaves the strip; church address and directions elsewhere stay unchanged. The QR is one local high-contrast SVG with an embedded four-module quiet zone, generated from the exact pastor-supplied poster destination, independently decoded to the same full URL with OpenCV. SHA-256 of the QR image is 3982d43a3de6f874a566ff7a31fab1527cc5925125c6409fb37b0109e00db094. There is also a real keyboard-accessible direct external portal link. The original homepage 4 / tablet 2 / mobile stacked grid remains.

The Give page describes the pastor-provided Church Center HOME portal, not an independently bank-verified giving form. Users may select Give within Church Center if available; telephone/contact alternate channels and the static ECOG site's no-payment-data-collection statement remain. No third-party QR images, redirect tracking, provider SDK, runtime dependency or on-site payment form was added.

MAX eight changed paths under Issue #37: index.html; give.html; assets/css/main.css; assets/images/giving-church-center-qr.svg; scripts/validate-release-candidate.test.js (79 original tests byte-for-byte preserved, six P08 cases appended); .ai/CURRENT_PHASE.md top P08 section only; this appended P08 roadmap section only; and new docs/ecog-p08-homepage-giving-qr.md. All P07/P06/P02–P04 history, P06 Google indexing/robots/sitemap, Jekyll exclusions, CNAME, P07 maps/navigation, church doctrine, Events/Sermons JSON, 404/legacy/retired and workflows remain unchanged.

Verification: NEW exact-head FAST must pass 85/85 expected tests, validation union and Jekyll-generated site inclusion of the QR. Review exact-SHA SSO/noindex Preview as a separate HTTP observation and test actual desktop/tablet/mobile scan/handoff with the Owner. Then have ONE FRESH focused independent donor-link/security/QR auditor in a separate chat (not the Builder), fix BLOCKER/CRITICAL/HIGH and targeted re-audit, track non-high findings per merged Progress-First Policy. Only separate explicit Ryan exact-SHA production merge authority after pastor receiving-account and Give-flow verification. STOP at PREVIEW_READY, no FULL/merge/deploy/provider/Google settings.
