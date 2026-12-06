# quantsiv-landing

The public marketing site for Quantsiv: static HTML, CSS and JavaScript, served by GitHub Pages.

**Everything in this repository is public**: every file, every branch and every commit message.
A push to the default branch goes live on quantsiv.com within minutes (see Publishing).
Write as if a customer, a competitor and a regulator are all reading it.

## What this repository is

- One page, `index.html`, and a privacy notice, `privacy.html`, with `style.css`, `script.js`,
  `noscript.css` and `assets/`. The five chapter addresses of 23 Oct 2026 (`problem.html`,
  `deadlines.html`, `how-it-works.html`, `features.html`, `roadmap.html`, in each language) are
  kept as redirects to the chapter on the home page, so links already shared or indexed still
  land; they are not in the sitemap. No build step, no framework, no package manager. `.nojekyll` must
  stay. `404.html` uses root-absolute paths because Pages serves it at any address. `thanks.html`
  is where the waitlist's confirmation link lands; like `404.html` it is `noindex` and left out of
  the sitemap. `robots.txt` and `sitemap.xml` list every other page; add a page to the sitemap, with its language alternates, when you
  add one, and change a page's `lastmod` when its content changes. Internal links point at the
  address in the canonical tag (`./`, `nl/`, `../it/`), never at `index.html`, so search engines
  see one address per page. The home pages carry WebSite microdata (the site name in search
  results) and the footer Organization microdata; keep them as microdata, because the
  Content-Security-Policy allows no inline scripts. `ROADMAP.md` is the website's own roadmap
  (done and left), public like everything here. `README.md` is what the repository page on
  GitHub shows: the meta description and a link to the site.
- Search engines (23 Oct 2026): Google reads the sitemap through Search Console, where the
  founder verified the domain. Bing and the other IndexNow engines hear of changes from
  `.github/workflows/indexnow.yml`, which sends the sitemap's pages to IndexNow when a push to
  the default branch changes a page or the sitemap; the key file at the root
  (`215276cdcc8e0adb2abad608094eece5.txt`) proves the site is ours. The key is public by design,
  not a secret; keep the file, and change the workflow with it if the key ever changes.
- Dutch and Italian versions of the pages and the notice are in `nl/` and `it/`. See
  "Languages" below.
- The site's address is https://quantsiv.com (`CNAME`). Use it in every link and never the
  github.io address. Pages publishes only the files `.github/workflows/pages.yml` lists, so this
  one stays off the site, but it is public on GitHub.
- Pre-launch. The waitlist form posts to Brevo and the page collects nothing else. Use the present tense for what the product
  does today and never for what is planned. Say "Join the waitlist", never "Get started", "Sign up",
  "Download" or "Free trial".

## Languages

- English is the default at `/`; Dutch is at `/nl/` and Italian at `/it/`. The translated pages
  mirror their English pages line for line, so `diff problem.html nl/problem.html` shows only
  wording and paths. Make every change in all three languages in the same commit.
- Every page lists all languages in its `hreflang` links and in the language switcher, which is
  plain links with no script. The form's messages come from its `data-msg-*` attributes.
- A translation says what the English says and never more. The wording table below applies in
  every language: also search the translations for "volledig", "compleet", "alles", "continu",
  "garandeert", "blokkeert", "dwingt", "uniek", "enige", "autonoom", and for "completo", "tutto",
  "continuamente", "garantisce", "blocca", "impone", "unico", "autonomo".
- Keep terms of art in English: Harvest Now, Decrypt Later, Trust Now, Forge Later, Cryptographic
  Bill of Materials, CBOM, Code Scanning, pull request, high-value assets. Quotations stay in English, marked
  `lang="en"`, with a translation in brackets that keeps their strength: "should" is "zouden
  moeten" in Dutch and "dovrebbero" in Italian.
- Address the reader as "je" in Dutch and "tu" in Italian. The waitlist button says "Zet je op de
  wachtlijst" and "Entra in lista d'attesa". Write dates as "13 aug 2024" and "13 ago 2024".
- `nl/privacy.html` and `it/privacy.html` translate the privacy notice and follow the same rules
  as `privacy.html`: change all three together, only with the founder's approval, and keep the
  same "Last updated" date. GDPR terms follow the regulation's official Dutch and Italian text
  (AVG, "verwerkingsverantwoordelijke", "titolare del trattamento").

## Never put in this repository

- Product source code, configuration, infrastructure details, credentials or secrets.
- Internal design detail, or anything written for rivals to read. Every file here is public on
  GitHub, whether or not the site publishes it.
- Strategy, pricing, packaging, customer or partner names, logos or numbers, fundraising,
  internal plans, audit or security findings.
- Names of, or comparisons with, other companies or products. Neutral references to standards,
  laws and public tools the page cites by name and date are fine, and so is naming a service that
  handles visitors' data in the privacy notice.
- Legal text, a privacy policy, terms or company details. The founder supplies them; never invent
  them. The one exception is `privacy.html`, published on the founder's instruction on 10 Oct
  2026 and updated with his approval on 11 Oct 2026, with its translations in `nl/` and `it/`,
  approved on 13 Oct 2026. Change them only with the founder's approval.
- Numbers that were not measured and sourced: scan times, counts, accuracy, savings, waitlist size.
  The one exception, on the founder's instruction of 2 Nov 2026: the migration timeline's
  estimates, each labelled "estimate" with its basis (the US federal plan's phases, OMB
  M-26-15) and its assumptions on the page. Keep the label and the basis with every such figure,
  and put no estimate anywhere else without his word.

If in doubt, leave it out and ask the founder.

## Where claims come from

A private product repository holds the master list of approved claims. The founder carries approved
wording into this repository. If this file and that list disagree, the list wins: stop and ask.

A session that can see both repositories should compare this file with the product repository's
CLAUDE.md and claims sheet, report the differences, and edit only this repository.

## Working rules

- Work on a branch. Never push to the default branch without the founder's approval, because
  Pages publishes it.
- UTF-8, no BOM, LF line endings.
- Commit messages are public: plain and short, no internal detail.
- Publishing: `.github/workflows/pages.yml` builds the site from a list of files, so `CLAUDE.md`,
  `ROADMAP.md` and `README.md` stay in the repository and off quantsiv.com. Since 8 Nov 2026 the
  Pages source is "GitHub Actions" and the repository variable `PAGES_FROM_ACTIONS` is `true`, so
  each push to the default branch deploys the site, and a manual run of the workflow deploys it
  too. The custom domain is a Pages setting; the `CNAME` file is kept but no longer decides it. A
  new top-level file must be added to the workflow's list or its exclusions, or the build fails.
- Keep the page accessible: `lang` on the root element, alt text on images, heading order, visible
  keyboard focus, and the scrolling banner must respect `prefers-reduced-motion`.
- The standards banner holds two identical halves so the loop is seamless. Edit both together.

## Wording rules

Search the page for every phrase in the first column before each commit.

| Do not write | Why | Write instead |
| --- | --- | --- |
| "agentless", "autonomous", "autonomously", "auto-fix", "self-healing", "hands-free" | Agents propose, deterministic checks decide, a person approves | "Agents propose; deterministic checks verify; a person approves. Nothing merges or deploys on its own." |
| "first", "only", "unique", "leading", "world's first" | The claim cannot be proven | Say what Quantsiv does |
| "complete inventory", "every key", "everything", "exactly what is exposed", "continuously" | Pattern matching misses aliased and dynamic calls, vendored code and dependencies, and scans run on each build | "finds", "shows what is exposed", "on every build" |
| "AST-level", "type-resolved", "deep analysis" | The rules are line patterns | "pattern-based detection" |
| "enforces", "blocks", "tamper-proof", "audit-grade", "guarantees" | The change check flags and gates; it does not guarantee | "flags", "gates" |
| "one-click compliance report", "audit-ready report" | Not built | "CycloneDX CBOM, SARIF and a ranked report" |
| "your code never leaves" | Too absolute | "Scanning runs in your CI by default. Only the CBOM and finding metadata reach Quantsiv, and only if you upload. Quantsiv also scans public repositories on its own servers; private ones are not scanned there." |
| "regulators require the CBOM", "mandates a central CBOM" | See the citations below: guidance and "should", not a rule for private companies | The exact wording in the citations |
| "SOC 2", "ISO 27001", "penetration tested", "certified", "FIPS validated" | Not held. On the long-term roadmap they are goals, never status | Leave out, or label as a future goal |
| "GitHub Action", "Marketplace", "plugin" | Not published | "CI templates for GitHub Actions, GitLab, Jenkins and Azure DevOps" |
| Dependency scanning; container, cloud or runtime inventory | Not built | Leave out, or label as later |
| "EU-hosted" or any hosting region | Not true until it is live | Leave out until the founder confirms |
| Any customer, logo, testimonial or quote | None to show | Leave out |
| "cryptographic posture management" | Not our category | "cryptographic change control and CBOM evidence" |
| "AI-powered", "intelligent analysis", "entire software stack", "agentic AI" outside the agent card | Finding, ranking and the change check are pattern rules and fixed checks. The one AI capability is an optional agent that drafts fixes in your build, and the scanner reads code, keys and repository files, not a whole stack | Say what it finds. The agent card ("Siv, the Quantsiv agent" since 1 Nov 2026) says what the agent does, in the words of "What the page may say" |
| "quantum-safe wallet", "protects your funds", "secures your crypto" | A post-quantum account depends on each chain; Quantsiv finds and ranks the code | "finds wallet and custody cryptography" |
| Names of chains, wallets, exchanges or wallet libraries | Names of other products | "wallet and custody code", "secp256k1 and Ed25519 signing keys" |
| Which keys are exposed on-chain, coins at risk, any on-chain statistic | The scanner reads code, not chains, and no figure is measured and sourced | Leave out |

Quantum risk, said correctly: harvest-now-decrypt-later threatens encryption and key
establishment. For signatures the risk is future forgery, not retroactive decryption. Never write
"everything protected by RSA or ECC becomes readable" without that distinction. For a crypto-asset
wallet whose public key is already on-chain, that forgery means its funds can be moved: still
forgery, never decryption.

## Authorities and dates

Cite the authority and the date every time, in both US and EU terms. Quote exactly; do not round
or merge. If a date or a quotation will be published, the founder confirms it against the primary
document first.

| Authority | What it says |
| --- | --- |
| NIST FIPS 203, 204, 205 | Published 13 Aug 2024: ML-KEM, ML-DSA and SLH-DSA |
| NIST IR 8547, final, October 2026 (NIST news release 27 Oct 2026) | All quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035: RSA and ECDSA signatures at 112 bits of security and up, EdDSA at 128 bits and up, and all quantum-vulnerable key establishment (Tables 2 and 4). A hybrid key establishment with one approved input can be FIPS 140-validated. ML-KEM-768 is the recommended default. TLS is "an early priority". Its initial public draft (Nov 2024) deprecated only 112-bit parameters such as RSA-2048 after 2030; quote the draft only as history. Section 3, on the page's migration timeline since 2 Nov 2026 as "past cryptographic migrations have taken over a decade", checked against the final PDF on 2 Nov 2026: "Past cryptographic migrations have taken over a decade, and this more complex migration will likely take at least that long." |
| Executive Order 14412, 22 Jun 2026 | Post-quantum key establishment on high-value assets and high-impact systems by 31 Dec 2030, and signatures by 31 Dec 2031. Within 180 days, about 19 Dec 2026, the FAR Council proposes a rule requiring covered contractors to comply by 31 Dec 2030 with NIST's FIPS, including those incorporating post-quantum algorithms (Sec. 6(c); 91 FR 38483, 25 Jun 2026). CISA, in coordination with NIST, publishes guidance on CBOM minimum elements within 270 days, about Mar 2027 |
| OMB M-26-15, 24 Jun 2026 | Five phases, Section 3.D (checked against the PDF on 3 Nov 2026): Strategy, Planning, and Discovery 2026-2027; Pilots and Early Migration 2027-2028; Prioritized Migration 2028-2030 (key establishment); Signature Migration 2031; Full Migration 2035. Agency plans due "no later than 120 days from the date of this memorandum", 22 Oct 2026 by arithmetic. The inventory (Appendix A, Section 6) is "the foundation of the migration plan", to be "created and maintained through automated tools wherever possible", and its data "should populate a central Cryptographic Bill of Materials"; the memo sets no interval for it, does not mention M-23-02 and rescinds nothing. No sentence gives the migration's length: "nine years" on the page is 2035 minus 2026. TLS 1.3 by 2 Jan 2030 (Appendix A, Section 4) |
| OMB M-23-02, 18 Nov 2022 | Section II.A (checked against the PDF on 3 Nov 2026): "By May 4, 2023, and annually thereafter until 2035, or as directed by superseding guidance, agencies are directed to submit a prioritized inventory of information systems and assets, excluding national security systems, that contain CRQC-vulnerable cryptographic systems" to ONCD and CISA. It calls itself transitional guidance until NIST's standards were final, and no later memo names it as superseded. Quoted in the timeline's lead from 3 Nov 2026 (the founder's "Confirm OMB") until his cut of the lead that afternoon; since then only linked in the deadlines' sources |
| EU NIS Cooperation Group roadmap, 23 Jun 2025, a recommendation | National strategies by end-2026, high-risk use cases by end-2030, as many systems as feasible by 2035 |
| NSA CNSA 2.0 | Exclusive-use dates between 2030 and 2033, depending on the category. Verify against the current NSA advisory before quoting a single year |
| NSA press release, "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems", 2 Dec 2026 | Advice to "National Security Systems (NSS) owners, operators, and vendors" (checked against the release on 3 Dec 2026): "to immediately accelerate the transition to post-quantum cryptography (PQC)"; its next steps begin "Step 1: Inventory your cryptographic dependencies." It sets no date and changes no CNSA 2.0 date. Quote it with its audience; never "NSA requires" or "the government orders". Added to the page on 3 Dec 2026 as one deadlines entry, on the founder's pick "NSA's call only": the AI disclosures the release mentions stay off the page |
| "Post-quantum questions to ask your vendors: Evaluating third-party readiness for post-quantum cryptography", the Australian Signals Directorate's Australian Cyber Security Centre in partnership with CISA and NSA, November 2026 | Guidance for buyers, not a rule (checked against the PDF the founder supplied, 12 Nov 2026): questions an organisation can put to its vendors in procurement, contract renewals or ongoing vendor assurance, in five phases (Locate, Assess, Triage, Implement, Communicate). The first asks for a current inventory of cryptographic dependencies, "such as cryptographic bills of materials (CBOM) or equivalent artefacts". © Commonwealth of Australia 2026, CC BY 4.0. The page names it by author and month and quotes nothing from it; a quotation or a link needs the founder's word and a checked address |

## What the page may say

Every line below is backed by working product code. Use these statements, or shorter versions of
them. Do not add to them without the founder.

- Finds quantum-vulnerable public-key cryptography in source with pattern rules for Python,
  JavaScript and TypeScript, Go, Java and Kotlin, C#, Rust, Ruby, PHP, C and C++, Objective-C,
  Swift and Dart, plus openssl, ssh-keygen and keytool commands in CI and shell scripts.
- Reads keys and certificates in PEM and SSH formats for algorithm and key size. It keeps the
  header line only, never key material.
- Probes the TLS endpoints you name with one handshake. The hosted service probes only domains
  you prove you own with a DNS record. It is a probe, not a full TLS assessment.
- Reads key and TLS settings in Terraform, Kubernetes and CloudFormation files, web-server and
  proxy configuration, and OpenSSL and OpenSSH configuration, and flags a change that adds a
  vulnerable setting. It reads files in the repository, not a cloud account: never write "scans
  your cloud" or "all your configuration". Added with the founder's approval on 17 Oct 2026.
- Writes a CycloneDX 1.6 CBOM that passes the schema's strict validation, plus SARIF and a
  ranked report. Accepts any schema-valid CycloneDX 1.6 CBOM from any producer, and exports the
  latest default-branch CBOM of every repository as one document.
- Ranks encryption and key exchange by how long the data must stay confidential, which you
  declare. Ranks signatures on their own track by how long they must stay trusted, which you
  can declare, against the signature deadline; without it, by the kind of key. Approved by the
  founder on 18 Oct 2026 with the line "Two quantum threats, two clocks. Quantsiv ranks your
  cryptography against both, on every build."
- Compares each build with the latest default-branch build and flags cryptography the change
  adds. Policy can be set per data class. Exceptions record a named approver and an expiry.
  Results go to Code Scanning as SARIF and, with the GitHub Actions template, to the pull request
  as a comment.
- Runs in your CI by default, offline, as a container with templates for GitHub Actions, GitLab,
  Jenkins and Azure DevOps. Only the CBOM and finding metadata reach Quantsiv, and only if you
  upload. Quantsiv also scans public repositories on its own servers, for demos; private ones are
  not scanned there (the founder's word, 22 Oct 2026).
- A read-only MCP server lets an AI coding assistant ask your policy and declared lifetimes
  before it writes cryptography. The same check runs at the gate. It has no write tools and no
  model of ours in it.
- Each finding says where the use is clear which standard to move to: ML-KEM (FIPS 203), ML-DSA
  (FIPS 204) or SLH-DSA (FIPS 205), with hybrid key exchange during the transition.
- An AI agent reads each finding in context and drafts a fix. Quantsiv's checks (the change is
  scanned again, the finding is gone, nothing quantum-vulnerable is added, the policy passes) and
  your tests, if you set them, must pass the draft; a rejected draft is revised, and only fixes
  that pass are shown. It is an optional step in your build, off unless you turn it on, on a model
  you choose. It never commits or pushes. Nothing merges without a person's approval. Quote no
  pass rate (none is measured) and never present a vendor as Quantsiv's model. The card's example
  list of models a customer can pick (ChatGPT, Claude, DeepSeek, Grok, or one they host) is the
  founder's (19-20 Oct 2026); the agent calls any chat-completions endpoint the customer sets, and
  no real model's results are measured yet. Learning from approved changes is not
  built and no model is trained; since 15 Nov 2026 the roadmap says instead that Siv uses your
  team's earlier decisions when it drafts a change (see the roadmap's "Built" lists below).
  Added on 19 Oct 2026, when the agent's code merged, under the founder's rule of 18 Oct 2026.
- Migration testing, the harness (the founder's copy, 1 Nov 2026; the product merged `quantsiv
  validate` on 28 Oct 2026 and the rehearsal mode on 29 Oct 2026): the harness tries the whole
  migration in a working copy of your code, with Siv's drafts applied, without touching your
  checkout; it tests old and new clients against the changed service, the tokens and signatures
  of the previous build still valid, and the platform's prerequisites; the result travels in the
  CBOM and appears in the pull request comment. Write "tests" or "tries in a working copy", never
  "proves", "validates", "simulates", "migrates" or "guarantees", and never a pass rate or a run
  time. It has run on Java services only; the page does not name a stack, on the founder's choice
  of 1 Nov 2026, so never add one it has not run on. Nothing from a harness run reaches Quantsiv
  except the CBOM's validation entry, and only if you upload. No harness run is in the demo yet:
  showing one means running the sample repository through the product and pasting its output.
- The migration timeline (2 Nov 2026; his pick "Timeline, no numbers of ours" on a decision card,
  then his instruction the same evening to give the by-hand length in years and an estimated
  shortening, labelled): the lead quotes NIST IR 8547 (Section 1, "10 to 20 years" from standardization to
  integration; Section 3, this migration "at least that long") and the US federal plan's nine
  years in five phases (OMB M-26-15, 24 Jun 2026). The "By hand" track is the plan's five phases with their years, verbatim from the memo's
  Section 3.D (Strategy, planning and discovery 2026 to 2027, Pilots and early migration 2027 to
  2028, Prioritised migration 2028 to 2030, Signature migration 2031, Full migration 2035; Italian
  "Migrazione finale" and Dutch "Eindmigratie" for the last, because "completa" and "volledig" are
  in the wording table), as milestones on a 2026 to 2035 axis since 3 Nov 2026 (design F, his pick
  for the deck's slide 5, "pass it to landing"). Under the axis's start the "With Quantsiv" zoom
  panel shows "the first weeks*, zoomed in: audit to migration copy" (his label) in four steps:
  Audit (the first build: a CBOM of what is there, each finding ranked on its own clock), Siv
  drafts (each finding read in context, a fix drafted where the target is clear: most findings get
  guidance, not a diff, by design), The harness tests (the migration in a
  working copy of your code), Migration copy (the change tested, a pilot ready); no measured time
  and no client matrix, which stay on the deck. The estimate is one small block: "Estimate* ·
  inventory to pilot", "two years by the plan, weeks in your CI", "over 90% shorter" (the same
  figure and basis as the deck's slide, settled on 2 Nov 2026; an earlier draft said 40 to 60
  percent of the whole migration, and until 3 Nov the page carried the estimate as a paragraph).
  Every figure of ours carries the "estimate" label and the footnote with the sources and the
  basis. No measured time of ours is on the page and no customer migration has been measured.
  On 3 Nov 2026 (his "Confirm OMB") the lead's third sentence gave the inventory's recurrence
  from both memos; that afternoon, on his review of the live page ("way more shorter"), the lead
  became one sentence: "The US federal plan and the EU roadmap run to 2035 (OMB M-26-15, 24 Jun
  2026; EU NIS Cooperation Group roadmap, 23 Jun 2025), and NIST writes that such a migration can
  take 10 to 20 years (NIST IR 8547, October 2026)." (the EU clause on his "maybe on the European
  side"; the M-23-02 sentence left with the cut). Write no "faster",
  "guarantees" or "proves" around the estimate, and change the numbers only together with the deck.
- Finds secp256k1 and Ed25519 signing keys, Schnorr signatures, and ECDH and ECIES key transport
  in common wallet libraries, and names the curve in the CBOM. On-chain signing keys get wallet
  guidance: moving to ML-DSA needs the chain's support, so until then avoid address reuse and keep
  signing behind one interface. It reads code, not the chain, so it cannot tell which keys are
  already exposed on-chain.
- The buyers' questions sheet (12 Nov 2026, when the product merged it): buyers can now send
  their software vendors a list of post-quantum questions (the guide in the authorities table,
  November 2026). Quantsiv puts what your build shows under each question, in a sheet you
  complete with your own answers. The sheet holds counts from the build's CBOM; some questions
  are the vendor's alone, and the sheet says so under each. Write "what your build shows under
  each question" or "a starting point for your answers", never "answers the questionnaire",
  "compliant", "certified", "audit-ready", "proof" or "passes", and never "required" or
  "must" for the guide, which is guidance. The sheet is not signed, Quantsiv assesses no
  answer, and the guide's authors do not endorse Quantsiv: never suggest they do. Print no count
  of questions a build bears on, because it changes with each build.
- The roadmap's "Built" lists (15 Nov 2026, the founder's "Yes push" on the draft): under Phase 1,
  post-quantum and hybrid cryptography recognised in code, certificates and configuration (a
  post-quantum name counts only where code uses it; hybrid certificates and hybrid TLS groups are
  named), and the CBOM signed with your own keys (ML-DSA-65 and Ed25519; the customer's keys, in
  their CI); under Phase 2, migration testing in a working copy of your code, on Java services;
  Siv using your team's earlier decisions when it drafts a change (recorded by a person in the
  customer's repository); and each migration you declare, followed in Quantsiv from found to
  released. Write "signed with your own keys", never "tamper-proof", "certified" or "attested by
  Quantsiv"; "uses your team's earlier decisions", never "learns", "trains" or
  "self-improving"; and never that the sheet or the release record is signed by Quantsiv.
- Flags test code instead of hiding it.
- States its limits on the page: pattern matching misses aliased and dynamic calls, vendored code
  and dependencies. No separate limits document is public, so never write "we publish" or link to
  one.

Language coverage: say "common cryptographic APIs in" and keep the line above. Depth varies, so
never print rule counts and never headline Java or .NET.

## Draft copy

Drafts for the founder to edit. Each sentence maps to the list above. They are older than the
live capability grid, which is the founder's 18 Oct 2026 rewrite (see "Page status").

**Hero.** "Quantsiv finds quantum-vulnerable cryptography in your code, ranks it by how long your
data must stay secret, and flags the changes that add more. Scanning runs in your CI by default
and produces a CycloneDX 1.6 Cryptographic Bill of Materials."

**Language line.** "Detects common cryptographic APIs in Python, JavaScript and TypeScript, Go,
Java and Kotlin, C#, Rust, Ruby, PHP, C and C++, Objective-C, Swift and Dart, openssl, ssh-keygen
and keytool commands in CI and shell scripts, and keys and certificates in PEM and SSH formats.
Pattern-based, so depth varies by language and some calls are missed."

**Capability cards.**
1. *Cryptographic Bill of Materials.* "CycloneDX 1.6 that passes the schema's strict validation.
   Import a CBOM from any producer and export the whole estate as one."
2. *Lifetime-aware ranking.* "Declare how long each kind of data must stay confidential.
   Encryption and key exchange are ranked by that lifetime. Signatures are tracked separately
   against the signature deadline, because their risk is forgery, not retroactive decryption."
3. *Change check.* "Compare each build with the latest default-branch build and flag the
   cryptography a change adds. Set policy per data class and record exceptions with a named
   approver and an expiry. Results go to Code Scanning as SARIF and, with the GitHub Actions
   template, to the pull request as a comment."
4. *Runs in your CI.* "A container with templates for GitHub Actions, GitLab, Jenkins and Azure
   DevOps. Scanning works offline. Only the CBOM and finding metadata reach Quantsiv, and only if
   you upload."
5. *Keys, certificates and TLS.* "Reads key and certificate files for algorithm and size. Probes
   the TLS endpoints you name; the hosted service probes only domains you prove you own with a
   DNS record."
6. *For coding assistants.* "A read-only MCP server lets an AI coding assistant ask your policy
   and declared lifetimes before it writes cryptography. The same check runs at the gate. It has
   no write tools and no model of ours in it."
7. *Migration guidance.* "Where the use is clear, each finding names the standard to move to:
   ML-KEM (FIPS 203), ML-DSA (FIPS 204) or SLH-DSA (FIPS 205), with hybrid key exchange during
   the transition."
8. *Honest limits.* "Pattern matching misses aliased and dynamic calls, vendored code and
   dependencies. We state the limits up front."
9. *Wallet and custody code.* "Finds secp256k1 and Ed25519 signing keys, Schnorr signatures, and
   ECDH and ECIES key transport in common wallet libraries. Once a wallet's public key is on-chain
   its risk is forgery, not decryption, and its guidance says what to do until the chain accepts
   post-quantum signatures. Reads code, not the chain."

Leave out "Audit-Ready Reporting" until it exists, or label it planned.

## Page status

The page edits listed in earlier versions of this file are applied (10 Oct 2026). These choices
stand until the founder changes them:

- The waitlist is open from the merge of the Brevo form (19 Oct 2026). The form is plain HTML that posts to
  Brevo's form address with a required consent checkbox, Brevo's hidden spam-trap field and the language
  code. Without scripts the browser posts it and leaves the page. With scripts, `script.js` checks the
  address and, since 20 Oct 2026 (the founder's ask: a confirmation in place instead of a jump to the
  top of the page), sends the same post into a hidden frame with the `sandbox` attribute, created only
  at sign-up, so the page stays put and the `data-msg-sent` confirmation replaces the form. The script
  never reads Brevo's reply, and the sandbox runs none of its scripts. No Brevo script or stylesheet is
  loaded. Brevo's double opt-in sends the confirmation email. Since 23 Oct 2026 (a reader expected a
  thank-you instead of the home page) its confirmation link is meant to land on
  https://quantsiv.com/thanks.html, which thanks the visitor and says what they will receive, with
  `nl/` and `it/` versions through the language switch. The redirect is a setting in Brevo's form,
  changed by the founder; until it is, the link lands on https://quantsiv.com/.
- The privacy notice (`privacy.html`, 11 Oct 2026) is linked from the form and the footer. Its
  contact is privacy@quantsiv.com. It names the controller, Ludovico Corsini, and covers visits
  (GitHub Pages) and email to privacy@ (Zoho Corporation B.V., EU data centres, support access
  from India under standard contractual clauses; general messages kept 12 months after the last
  reply, rights requests 2 years after closing). Waitlist retention: until the person
  unsubscribes or asks for deletion, and the whole list is deleted within 6 months if Quantsiv
  does not go ahead. Consent with double opt-in. It carries the same Content-Security-Policy
  meta tag as `index.html` and a canonical link.
- The notice names Brevo, where it says it stores the data (France, Germany, Belgium) and that its
  anonymous open and click tracking is on (Brevo's setting; if it is switched off the notice is wrong).
  Updated 19 Oct 2026 with the founder's approval. Unconfirmed sign-ups stay in Brevo's logs until the
  founder deletes them, and the notice promises that after the 30-day link expiry.
- "When we contact you" (25 Oct 2026, all three notices, drafted for the founder's review) covers
  outreach we start by email or LinkedIn: what is used, its sources, legitimate interest (Art.
  6(1)(f)), Zoho, 6 months' retention, a do-not-contact list, and objection by replying "no". The
  notice also gives the postal address, a private mailbox in Austin (since 18 Nov 2026; Houston
  before). When the mailbox changes, change the address in the notices, in the
  same commit as every outreach footer. Merged on his word on 28 Oct 2026, with a line on where the
  contact list is kept (a Google spreadsheet, Google Ireland, US processing under the EU-US Data
  Privacy Framework).
- The footer carries no personal handle. Its contacts are hello@quantsiv.com and the privacy
  notice. Since 19 Oct 2026 (the founder's ask), the last section of the page is "Get in Touch"
  (`#contact`), and the hero's second button points to it. On his later ask the same day it
  opens with the waitlist line, then the form (the field and the button in one box, the consent
  line under it), then hello@quantsiv.com; the line inviting visitors to see what Quantsiv finds in
  their own code is gone. Since 20 Oct 2026 the waitlist line is one sentence: "Get updates on
  post-quantum migration deadlines, standards, and Quantsiv releases."
  Since 28 Oct 2026 (the founder's ask) a line right above hello@quantsiv.com invites design
  partners: "Interested in becoming a design partner? Contact us:" ("Wil je design partner
  worden? Neem contact met ons op:", "Ti interessa diventare design partner? Contattaci:").
  It is an invitation, not a capability: what a partner receives stays off this site.
  Since 6 Dec 2026 the line reads "Do you hold data that must stay secret for years? Become a
  design partner:" (see the target-customer entry below).
  The privacy notice already covers email to any quantsiv.com address ("When you write to us").
- "How Quantsiv Works" ends with "What a finding looks like", an interactive preview (19 Oct
  2026, the founder's brief): a scan overview, three findings, and three tabs each (the finding,
  the AI migration analysis, the validation). The scan, the ranking, the "Move to" lines, the
  checks and the gate are the scanner's own output for a sample repository written for the page,
  and the caption says so. The agent's analysis and draft are simulated, written by hand, and
  carry "Simulated output" and the "Illustrative preview" badge: keep both labels, never present
  the agent text as a measured result, and keep ML-KEM as key establishment with AES-GCM still
  encrypting the data, never as a drop-in for RSA encryption. If the scanner's wording changes,
  run it again on the same sample and update all three languages; never edit tool output by hand.
  In `nl/` and `it/` tool output stays in English (`lang="en"`) with a translation in brackets.
  Without JavaScript every panel shows in order (`noscript.css`); the tabs follow the WAI-ARIA
  tabs pattern in `script.js`.
- The text font is Geist (the founder's pick, 22 Oct 2026), self-hosted in `assets/fonts/` under the SIL
  Open Font License with its licence file; labels, dates and tags stay IBM Plex Mono. Headings are light:
  300 for the hero and section headings, 400 for the others. Load no font from another host: the
  Content-Security-Policy allows only this site's files.
- The brand tagline is "See tomorrow. Secure today." (the founder's, 18 Oct 2026). It is the
  small line above the headline, the share title (`og:title`) and the first line of the footer, in
  English on every language version (`lang="en"` in `nl/` and `it/`). It is a brand line, not a
  capability: never stretch it into a claim such as "Quantsiv secures your systems". The privacy
  notices keep their own titles and footers.
- The search title and description (the founder's pick, 19 Oct 2026) name what Quantsiv finds,
  because the tagline names no product category: `<title>` "Quantsiv - Find quantum-vulnerable
  cryptography in your code" and a description of about 155 characters, translated in `nl/` and
  `it/`. Since the narrative rework of 3 Nov 2026 (his "yes to the options") the title is
  "Quantsiv - From quantum vulnerabilities to a tested migration" and the description names the
  journey: finds, ranks what to fix first, drafts the changes and tests the migration in a working
  copy (Dutch and Italian likewise). Keep each description short enough not to be cut
  mid-sentence, and mapped to "What the page may say". The Open Graph tags keep the tagline and
  the longer description.
- The page is written for non-technical readers first (17 Oct 2026): each heading and first
  sentence says what happens in plain words, and the technical terms follow, explained once.
  Keep that order when adding copy, and keep each plain sentence mapped to "What the page may
  say". The category line, "cryptographic change control and CBOM evidence", left the page on
  18 Oct 2026, when the tagline took its place.
- The founder's copy of 18 Oct 2026: no paragraph under the headline; the intro is three short
  lines, then "This is where we come in"; the threat section is "Two Quantum Threats" (Harvest
  Now, Decrypt Later, and Signature Forgery with "Trust Now, Forge Later"); the capability grid
  is his short cards, with the detection limits as one note under the grid instead of a card.
  On 19 Oct 2026 the grid's headline became "Find and rank the cryptography you need to
  replace. Built for the quantum era." (it was "Powerful cryptographic security. Built for the
  quantum era.", which read as a "Quantsiv secures" claim), and the limits note says depth
  varies by language. On 24 Oct 2026 the features section lost its heading: the Features
  card's summary says "Built for the quantum era." and the chapter opens on the grid.
  He wants Quantsiv presented as AI-powered once it is. Since 19 Oct 2026 the agent card is
  the AI capability on the page; calling the whole product "AI-powered" waits for his word,
  because the agent is optional and everything else is pattern rules and fixed checks.
- The agentic AI card (the founder, 18 Oct 2026) ends the grid. It carried a "Coming soon"
  label and future-tense copy until the agent's code merged in the product on 19 Oct 2026; since
  then it says in the present tense what the agent does (see "What the page may say"): reads
  each finding in context, drafts a fix, revises a draft the checks reject, shows only fixes that
  pass, runs as an optional step in your build on a model you choose; nothing merges without a
  person's approval. Keep that last clause, and never stretch "revises" into "self-healing",
  "autonomous" or "auto-fix". Learning from approved changes was the first Phase 1 roadmap line
  until 15 Nov 2026, when it gave way to the "Built" line on Siv using your team's earlier
  decisions. Name no other vendor than the founder's example list above.
- The narrative line "Two quantum threats, two clocks. Quantsiv ranks your cryptography against
  both, on every build." (the founder, 18 Oct 2026) is a narrative line, not the tagline. On 19
  Oct 2026 the founder removed the threat section's intro paragraph that carried it, so the
  section goes from its heading straight to the two cards. Keep threat examples generic: no
  company names and no counts that were not measured and sourced.
- The founder's text of 19 Oct 2026, on the page as he wrote it: the Signature Forgery card
  ("Digital signatures prove that software, certificates, documents and transactions are
  genuine. ...") and the fourth step of "How Quantsiv Works" ("Quantsiv generates a CycloneDX
  1.6 CBOM, a SARIF file for code-scanning tools, and a ranked report. ..."), in translation on
  `nl/` and `it/`. Change them only with his word. On his word of 21 Oct 2026 (the review's
  fixes) the fourth step says "with the latest main-branch build", which is what the change
  check does, instead of "with the previous one"; the Italian says "segnalando le regressioni",
  because the check flags. On 24 Oct 2026 he removed that comparison sentence from the fourth
  step in all three languages, so the change check is named only on the "Checks on every
  build" card.
- The threat section (21 Oct 2026, the review's fixes on the founder's word): its heading is
  "Two quantum threats, and new code that adds to them", because the section has three cards,
  and the third card, "Error-prone AI agents", ends with the one sourced sentence on the page
  outside the deadlines: in a controlled study, developers using an AI assistant wrote less
  secure code (Perry, Srivastava, Kumar and Boneh, "Do Users Write More Insecure Code with AI
  Assistants?", ACM CCS 2023). Keep the citation with the card.
  On 24 Oct 2026 the founder shortened the heading back to "Two quantum threats" and rewrote
  the third card: the patterns "often rely on vulnerable algorithms" (his draft had no "often";
  the word keeps the sentence true), then his bold sentence "AI assistant code can work
  correctly and pass its tests while still being exposed.", then the sourced sentence. His
  draft put the bold sentence in quotation marks with the citation; it is not a quotation from
  the paper, so it is bold without quotation marks and the citation stays on the study's
  finding. Never attribute a sentence to a source that does not contain it.
  On 15 Nov 2026 (the founder's approval of the draft) the card opens with a second sourced
  sentence: by the end of 2024, AI wrote an estimated 29% of the Python functions US developers
  committed to public GitHub projects (Daniotti, Wachs, Feng and Neffke, "Who is using AI to
  code? Global diffusion and impact of generative AI", Science 391(6787), 2026). The figure is
  a classifier's estimate on public GitHub commits: never "AI-assisted", "most new code",
  "every commit" or a separate figure for one European country. The patterns sentence ends
  "so vulnerable cryptography is not only a legacy problem: new code can add more."
  Later on 15 Nov 2026 the founder removed the Perry sentence in all three languages, so the
  card ends on his bold sentence and its one source is the Science study.
  His Italian of 15 Nov 2026 (Italian only, his own wording, not mirrored): the AI card reads "gli
  agenti" and ends its patterns sentence "quindi il nuovo codice può aumentare la superficie di
  attacco" (his "aggiungere aumentare" and "attaco" corrected, and "il" added before "nuovo
  codice"); chapter 03's menu and card title are "La Soluzione" (his "just the header": the
  summary and the content are unchanged, and English and Dutch keep "Weeks, not years"); card
  01's summary says "degli assistenti AI"; roadmap Phase 2 opens "Una migrazione alla volta end
  to end: dal codice alle chiavi, ai certificati e ai client intorno." (his ". dal" as ": dal").
- The keys card says "probes the TLS connections of the servers you name with one handshake"
  (21 Oct 2026), never "checks", because one handshake is a probe (see "What the page may say").
- The agent card says the agent "connects to the model you choose through its chat-completions
  endpoint, for example ChatGPT, Claude, DeepSeek or Grok, or one you host yourself" (21 Oct
  2026): the names are examples of endpoints, not tested models. Write no "works with" or
  "tested with" a named model until a run against it exists. Since 24 Oct 2026 (the founder's
  copy) the card opens with the agent's name, "Siv.", and says the agent analyzes each finding
  in its context and proposes a fix; the model line and "No change is merged without the
  user's approval" stay. The product's claims sheet does not name the agent yet; the founder
  carries the name there. The Italian draft's "di proprietà" is left out, because a translation
  says no more than the English.
- The Dutch page was rebuilt from the English on 21 Oct 2026, because it had kept the copy
  from before landing #29; its demo block keeps the earlier translation. From then on the three
  pages mirror again, and every change goes into all three in the same commit.
- Detection limits (the founder's pick, 19 Oct 2026; shortened on his ask, 20 Oct 2026; the
  limits sentence restored on his word in the review thread, 21 Oct 2026): the language card
  does not list Rust, and the limits are one footnote under the features (`#coverage-note`):
  coverage varies by language, and pattern matching misses aliased and dynamic calls and
  third-party code (the founder's word, 24 Oct 2026; "vendored code and dependencies" before),
  and does not read cloud key-management services. The separate limits
  section is gone. The demo is labelled "Output" with a footnote
  (`#demo-footnote`) saying the results are Quantsiv's own on a demo repository. Keep these until
  measured detection improves and the founder says so.
- The site reads in order (the founder's ask, 19 Oct 2026): the menu and each chapter carry a
  number (01 to 05), and a thin bar under the header shows how far the page has been read where
  the browser supports it.
- Chapters are a stack of cards (24 Oct 2026). A non-technical reader found the one page too
  long; the founder first tried one page per chapter (landing #38), then the single page back
  with each chapter opening in place as a dropdown (#39), with a scroll-driven reading he had
  removed the next day because it jumped and flickered (keep it out: nothing opens or shuts as
  the page scrolls). Then he pointed at incredibles.dev for the fluidity and card transitions
  he wants, picked "stacked cards" from four previewed concepts and asked for it to be refined
  and taken live (24 Oct 2026). The home page keeps the hero, the standards banner, the intro,
  then one card per chapter (number, menu name, a short summary (one line since 24 Oct 2026), and a
  "Learn more" button under it (27 Oct 2026, his ask: the large filled arrow he picked on 24 Oct did
  not read as clickable, and a labelled call to action does; the button is a styled span inside the
  summary, so the summary stays the one control)), then "Get in
  Touch" with the form. Each card is a `<details>` whose `<summary>` is the card and whose body
  is the chapter exactly as it was on the one page, without its kicker. The cards stick under
  the header, each a little lower than the one before, and shrink and dim as the next card
  covers them (`--cover`, set by `script.js` as the page scrolls; transform and opacity only, so
  the page's height never changes while scrolling). A click on a card, or on a link to it (the
  menu, the hero's first button, `#threat`, `#compliance`, `#how-it-works`, `#capabilities`,
  `#roadmap`), grows the card into a full-screen chapter, the sheet at the end of each home
  page: the card's number, title and summary travel to their places, the title shrinks into the
  sheet's bar, and the content arrives in turn. The sheet is a modal dialog (the page behind is
  `inert` and cannot scroll; `scrollbar-gutter: stable` keeps its width). The card at the end of
  a chapter grows into the next chapter the same way; the five steps in the bar are buttons,
  the arrow keys and a sideways swipe move between chapters; Esc, the cross or the chapter's own
  card shrinks it back, after the page behind has settled on that card's slot. The last end card
  lands on "Get in Touch". The address names the open chapter (`replaceState`, no history
  entries), and an address with a chapter's id opens it at once when the page loads, which is
  where the old chapter pages redirect. The sheet's labels come from its `data-label-*`
  attributes and its `aria-label`s, translated on `nl/` and `it/`. With reduced motion the cards
  do not stick and the chapter opens without motion; without scripts the cards stay put and open
  in place as plain panels (`noscript.css`). Tested in Chromium only; the founder looks at Safari
  and iPhone. Tunables are the `T` durations in `script.js`. The summaries follow "What the page
  may say" and the chapters: change a summary when its chapter changes.
  The deadlines are a timeline of dropdowns (`<details>`), one per date; `script.js` marks past
  and future dates and places a "Today" marker. The features are cards that open one by one, two
  with chips of the languages and CI systems they cover (`assets/logos/`, Simple Icons, CC0;
  the marks belong to their owners; a name without a usable icon is a text chip). On 20 Oct 2026
  the founder chose layout B (cards that open) and removed the Swift, openssl, ssh-keygen and
  keytool chips; the card's sentence still names them. Since then the features section has no
  sentence under its heading. In Italian the hero's first button read "Missione" until the
  narrative rework of 3 Nov 2026, when the first button became "Start the journey" ("Begin de
  reis", "Inizia il percorso"), pointing at chapter 02.
- The chapter summaries (24 Oct 2026, the founder's lines in all three languages; the Italian and Dutch are translations): the problem: "Harvest now, decrypt later, digital forge later and AI assistant prompt mistakes, which Siv helps fix." (25 Oct 2026, his choice of option B, with the name Siv: "AI assistant" means outside coding assistants, and Siv only drafts fixes a person approves, so Siv is never the source of the mistakes.) Deadlines: "US and EU executive orders and recommendations." (his wording, 24 Oct 2026, plural in all three languages, as he chose after a question about it). Our authority table has one US executive order (EO 14412) and one EU recommendation (NIS Cooperation Group, not law): the line names "EU executive orders" although the EU item is not one. Before any new deadline line, check it against the table; never write "laws" or "required" for the EU item. How it works: "An easy four-step process." Roadmap: "Four phases, one tailored journey." (29 Oct 2026, from his line "All in one tailored journey"; it was "Four phases planned for the years ahead."). Features keeps "Built for the quantum era." His "creep" and "assistance" were applied as "decrypt" and "assistant", to match the card titles. Since the narrative rework of 3 Nov 2026 (his "The card summaries stays the same") the summaries are unchanged under the new chapter titles, the Deadlines card is gone (its chapter sits inside chapter 01) and the new chapter 03 reads "The plan's first two years, in weeks in your CI: our estimate." (without ": our estimate" since 4 Nov 2026, his word); see that entry. On his review of the live page that afternoon the first card's line lost "which Siv helps fix".
- Glass cards (4 Nov 2026, the founder's ask for "a glass background effect to the card and perhaps
  a cool background"; four designs were rendered, he first picked A's tinted cards on B's grid, then
  settled on "the original colour ones but with glass effect" over "a black gradient with purple up
  top", because the grid spoiled the hero animation): the chapter cards and the contact box are
  frosted glass (`backdrop-filter`, the chapter's own colour at about 80 percent, a 1px edge and a
  top highlight) over a page background fixed behind everything (`body::before`): black with a
  purple glow at the top. The card's translucent colour is `--ch-glass` next to the solid `--ch-bg`
  the number pill and the button keep; `script.js` copies it to the sheet's end card, which wears
  the same glass. Where the browser cannot blur, or the reader prefers reduced transparency, the
  cards are solid; without scripts an open chapter's panel is solid too (`noscript.css`). The
  background is still, so it needs no pause control; a drifting one would need the play/pause
  button below. Renders of the four designs and of the result are in the product folder
  (`product/website/previews-2026-11-04/`, not in this repository).
  The hero drawing (`assets/hero-flow.svg` and its still frame) has had no ground of its own
  since the same day, on his screenshot of the drawing's black box over the glow: the glow is
  fixed to the window and the drawing scrolls up into it. Its generator, kept outside this
  repository, writes the two files with its `--transparent` option (an alpha mask feathers
  the edges where the vignette was) and the page shows through; the brand copies and the
  deck cover keep the black ground. Regenerate both files with that option, never by hand.
  The header is the same glass since the same day (his "make the header transparent", 16:36
  UTC: solid black looked off over the glow): `--header-glass` with a blur, the sheet's bar
  too, solid `--header-bg` where the browser cannot blur or the reader prefers less
  transparency; the phone's open menu panel stays solid, because it hangs under the header and
  cannot blur what is behind it, so a tint would let the hero's text show through.
- One play/pause button at the hero pauses both the hero animation and the standards banner
  (WCAG success criterion 2.2.2, Pause, Stop, Hide). It shows only when motion is allowed, and
  its labels come from `data-label-pause` and `data-label-play`. The banner also pauses on
  hover and keyboard focus.
- `index.html` carries a Content-Security-Policy meta tag that allows only this site's own files,
  with no inline scripts or styles. `form-action` allows this site and Brevo's form address
  (c58bed8a.sibforms.com), and `frame-src` allows only that address, for the hidden frame the
  sign-up posts into; change both if the form moves to another service.
- The source-code sentence (step 1, 22 Oct 2026, the founder's word) says that scans run in
  your CI by default and that public repositories can also be scanned on Quantsiv's servers,
  private ones not, because the hosted service clones public repositories. Since 24 Oct 2026
  (his copy) the "Offline scanning" card is gone and step 1 carries the sentence alone, with the
  private-repository caveat as a footnote under the steps (`#hosted-note`: "Private repositories
  are not scanned externally."). Keep that caveat wherever "only if you upload" appears; the
  decks and the product's claims sheet say the same.

- The reshape of 28 Oct 2026 (the memo "Quantsiv: where the moat could be", on the founder's ask,
  pending his merge): the deadlines timeline gains an "October 2026" entry for the final NIST IR 8547
  and the 2030-2035 entry quotes it; the sources link the final PDF and the draft; the intro gains
  one positioning line (his copy of 28 Oct 2026: "Quantsiv is built for regulated-sector software
  dealing with cryptographic migrations. One migration at a time, in your own CI."; the Italian is his,
  the Dutch mirrors them) and the October 2026 entry ends with one sentence that reads IR 8547 as the
  transition roadmap (four years to the first date, hybrid key exchange and TLS first, signatures on
  their own clock); roadmap Phase 1 opens with "Validated migration of Java services as the first
  stack" and Phase 2 says "Validating one migration at a time, iteratively" (his copy, 28 Oct 2026). Those two lines name the direction only; internal design stays out of this repository. All in the
  future tense where the code is not merged: the validation harness is a plan, never a capability,
  until the product repository merges it. The demo's "Authority" lines still say
  "NIST IR 8547 (ipd)" because they are scanner output; they change when the scanner's explainer
  does and the sample is run again.
- The founder's copy of 24 Oct 2026 (English and Italian, mirrored in Dutch): the hero reads
  "Quantsiv finds the cryptographic vulnerabilities quantum computers could break"; the intro's
  second line says "to show you exposed vulnerabilities, their duration, and the steps to
  remediate them" (his "exact steps" lost "exact", which is in the wording table); the Italian
  intro is his own three lines and does not mirror the English; the summaries of cards 01 and 03
  are his, with "calculating exactly", "the exact post-quantum standard", "intelligent agents"
  and "instant hotfixes" replaced by the backed wording (lifetimes are declared, the standard is
  named, the agent is optional and a person approves); the Italian step titles are in the
  indicative ("Individua"); the CBOM, infrastructure and wallet cards are shorter; the Italian
  migration card is titled "Aggiornamento per la migrazione costante"; the language card is
  unchanged. The closed feature cards share one height (`.capability-item summary` is two title
  lines high) because he asked for cards of the same size. On 25 Oct 2026 he asked that the cards
  in a row keep one height when open too, so `.capabilities-grid` stretches its rows; the AI agent
  card alone kept the full width of its row until 1 Nov 2026, when the "Migration testing" card joined it there. On 27 Oct 2026 the intro's line "A quantum computer
  could break the public-keys widely used today." replaced "...the public-key cryptography in wide
  use today." in English and Dutch, with "widely use" corrected to "widely used" (flagged to him).
  The Italian intro is his own three lines and has no matching sentence, so it was left as it was.

- The roadmap chapter of 29 Oct 2026 (the founder's three lines: "Build a working migrated copy of
  your code", "Abstract your crypto migration end to end", "All in one tailored journey", with his
  word that under "How it works" they would oversell the product and that the roadmap is the place,
  "a good compromise"): the card summary is "Four phases, one tailored journey.", the section
  subheading "All in one tailored journey, planned for the years ahead.", Phase 1's first line
  "Build a working copy of your code with the migration applied and tested, Java services first"
  ("working migrated copy" softened: the copy is tested, never promised to work), and Phase 2 opens
  "Abstract your cryptographic migration end to end, one migration at a time: from the code to the
  keys, certificates and clients around it." ("crypto" written out; "one migration at a time" kept
  from 28 Oct). Dutch and Italian mirror them; "abstraheren" and "astrarre" are literal. These are
  roadmap lines: never move them into "How it works" or the capability grid until the product
  repository's claims sheet carries them. The product repository merged a rehearsal mode on 29 Oct
  2026 (a declared migration tried in a working copy, in the customer's CI); outside the roadmap the
  page still says nothing about it.

- The new narrative of 1 Nov 2026 (the founder's lines and his edits of a copy preview, thread
  "Reshape Quantsiv around the moat", merged on his "go ahead with those changes live"): the hero reads
  "From quantum vulnerabilities to migration, Quantsiv is your guide", the brand in its muted span
  mid-sentence (Italian "Dalle vulnerabilità quantistiche alla migrazione, Quantsiv è la tua guida",
  Dutch "Van quantumkwetsbaarheden tot migratie: Quantsiv is je gids"; his message of 1 Nov said
  "migration testing", and later that day he chose "migration" on a decision card); the intro paragraph
  says we show the exposed cryptography and how long it stays exposed for, "Our Quantsiv agent, Siv,
  drafts the changes, and the harness tests the migration in a working copy of your code before anyone
  touches the real one" (his Italian has the harness "mette alla prova la migrazione del cambiamento
  effettivo"; his "simula" was replaced, because the copy is tested, not simulated); "How Quantsiv
  Works" has five steps (card "An easy five-step process.", Italian "Cinque passi facili."): step 4 ends
  with "Siv, the Quantsiv agent, uses this information to suggest quantum-safe alternatives and help
  plan the changes" and the fifth, "5. Migrate", where Siv drafts the change and the harness tests the
  migration in a working copy, takes the last row of the step grid on its own; step 5 names the
  previous build's tokens and signatures and the platform's prerequisites, not the old and new clients
  (his "Drop them", 2 Nov 2026, so the client matrix stays off the page); the agent card is titled "Siv, the
  Quantsiv agent" with its body unchanged (his choice: the title only, for now); the "Migration testing"
  card ("Our harness tries the whole migration in a working copy of your code, with Siv's drafts
  applied, without touching your checkout. The result travels in the CBOM and appears in the pull
  request comment.") shares the last row with it; roadmap Phase 1 opens with "Migration testing for
  more stacks after Java services". He dropped from the preview: a new search title and description,
  a release-record card, a rewritten agent body, "Java services first" on the page, and the harness's
  design on the card (what it tests is named in step 5 only). Internal design stays out of this repository. His note "a screenshot of the migration copy in the output" is a
  follow-up: the demo is tool output, so it needs a real run of the sample repository.
- The migration timeline (2 Nov 2026, from his ask to show "a years long process estimation with
  and without Quantsiv", his pick "Timeline, no numbers of ours" on a decision card, and his
  instruction that evening to give the by-hand length in years and an estimated shortening): a
  section under the intro, before the chapter cards (`#timeline`, `.tl-*` in `style.css`), and
  since the narrative rework of 3 Nov 2026 chapter 03, "Weeks, not years" (the `<details>` carries
  `id="timeline"`): the
  heading "The same migration, by hand and in your CI", a lead with the sourced durations, since 3 Nov
  2026 (design F) a "By hand" card with the plan's five phases as milestones on a 2026 to 2035 axis
  (`.tl-ms`, each at its year's share of the axis, labels staggered on three levels by `--stem`;
  the year ticks `.tl-axis` are decorative; under 760 px the milestones become a vertical list and
  the axis is hidden), a glowing window at 2026 joined by a connector to the "With Quantsiv" zoom
  panel (`.tl-zoom`, four steps `.tl-steps`, two to a row under 900 px and one under 480 px), the
  estimate block (`.tl-estimate`, beside the panel, under it below 900 px) and the one-paragraph
  footnote with the label, the sources and the assumptions. On 2 Nov the block was two rows of
  five (an `<ol>` numbered by CSS counter and a list) with the estimate as a paragraph. Earlier the same day the row had
  no years, a dashed box on what stays with people and a footnote that no time saved is quoted;
  he had them replaced. Its copy is
  in "What the page may say"; the deck's benefit slide carries the same numbers, so change them
  together.
  On 3 Nov 2026, on his "Confirm OMB", every OMB citation was checked against the two memos: the
  lead gained the inventory's recurrence (M-23-02 yearly, M-26-15 automated wherever possible), the
  sources list links M-23-02, and the M-26-15 deadlines entry now reads "The foundation of each
  agency's plan is an inventory of its cryptographic assets, maintained through automated tools
  wherever possible" (it said "must build an automated inventory", stronger than the memo's "should")
  and "Agency plans were due 120 days later, by 22 October 2026".
- The narrative rework of 3 Nov 2026 (his decision, 04:58 UTC, that the site still read as "a
  simple PQC tool that produces a CBOM and finds crypto vulnerabilities", and must tell the
  end-to-end journey: the problem, "we guide you from audit to migration copy, hand in hand
  through each vulnerability", "weeks instead of years"; his answers of 05:29 on the English
  preview: "The card summaries stays the same, no change 5 of chapter 2, and yes to the
  options"): the menu reads 01 Why now (`#threat`), 02 Your guide (`#how-it-works`), 03 Weeks,
  not years (`#timeline`), 04 Under the hood (`#capabilities`), 05 Roadmap; the hero's first
  button is "Start the journey" and opens chapter 02; the intro's third line is "Finding them is
  the start. The migration is the work." and its second paragraph "This is where we come in.
  Quantsiv walks you from the audit to a tested migration copy, hand in hand through each
  vulnerability, in your own CI. Every build shows the exposed cryptography and how long it stays
  exposed. Siv, the Quantsiv agent, drafts the changes. The harness tests the migration in a
  working copy of your code before anyone touches the real one." (the Italian keeps his first two
  lines and takes the third and the paragraph in translation); chapter 01 holds the two threats
  and then the deadlines under "The dates are already set" (`<h2 id="compliance">`, so the old
  links and `deadlines.html` still open the chapter), in the same `.section` so the stagger runs;
  chapter 02's heading is "From the audit to the migration copy, hand in hand", its subheading
  "Five steps in your CI. Quantsiv finds each vulnerability, ranks it, drafts the change and tests
  it in a working copy of your code, before anyone touches the real one.", steps 1 to 3 are Audit
  (his hosted sentence, then "The first build gives you the inventory: the quantum-vulnerable
  cryptography in your code, keys, certificates and configuration."), Rank (the two clocks) and
  Plan (the standard to move to, where the use is clear), and steps 4 "Document" and 5 "Migrate"
  are his 1 Nov text unchanged (his "no change 5 of chapter 2"; the preview had split Siv's
  drafting into step 4, which would have said it twice next to his step 5, so step 4 went back
  too); the demo's heading is "One finding, from the audit to the tested change"; chapter 03 is
  the timeline; chapter 04 is "Under the hood" with its cards as they were. The card summaries
  stay. Kept off the page, as before: measured times and internal design; "a fix drafted where the target is clear", never a
  fix for each finding. The preview branch's "The problem" title and summary changes, the
  "Siv drafts" step and the CBOM card's SARIF sentence were dropped on his answers.
  His review of the live page (3 Nov 2026, 16:08 UTC, "we have a wording repeating over and over
  again"): card 01's summary without "which Siv helps fix"; chapter 02 is "How it works" again
  (menu and card) and opens straight on the five steps, with no heading and no subheading, as
  chapter 04 does; step 1 is his hosted sentence alone (the inventory sentence is gone; on his line of 16:51 UTC it reads "Quantsiv runs in your CI by default, so your code stays in your environment. It receives the CBOM and the finding details only if you choose to upload them, and scans public repositories on its own servers.", his words with a full stop and an "and"; the Italian is his own and he reviewed it); the
  timeline's lead is the one sentence above. The hero button "Start the journey", the intro and
  the other chapters stay. He reviews the Italian himself.
  His Italian copy of that evening (21:13 UTC, Italian only): the hero reads "Da vulnerabilità
  quantistiche a migrazione. Quantsiv è la tua guida.", the intro's first paragraph "La
  crittografia di oggi non guiderà il futuro quantistico. Con le scadenze governative ormai
  fissate, i processi di migrazione devono iniziare oggi. Trovare le vulnerabilità è solo
  l'inizio. Il vero lavoro è migrare." and the second "È qui che entra in gioco Quantsiv. Ti
  accompagna dall'audit ad una copia di migrazione del tuo codice. Ogni build mostra per quanto
  tempo la crittografia resta esposta. Siv, l'agente di Quantsiv, propone le modifiche. ..."
  (his "è stata esposta?" applied as "resta esposta", because the page shows how long the
  cryptography stays exposed, not a past exposure, and "SIV" as "Siv"); the Italian menu and
  cards read 01 "Il problema" and 04 "Funzionalità" while English and Dutch keep "Why now"
  and "Under the hood", and the Italian card 03 says "Anni di migrazione pianificata in sole
  poche settimane: la nostra stima." (his line, with the estimate label kept).
  On 4 Nov 2026 (his "remove : our estimate. la nostra stima") the three card 03 summaries lost
  the label: "The plan's first two years, in weeks in your CI.", "De eerste twee jaar van het
  plan, in weken in je CI.", "Anni di migrazione pianificata in sole poche settimane." The
  estimate label, the basis and the footnote stay inside the chapter, where the figures are.
- The buyers' questions card (12 Nov 2026, on the founder's word of that night: "Built and
  merge whatever you can [...], no need my permission, but make sure to keep the landing [...]
  aligned"; he reviews it after the merge): a thirteenth card ends the features grid, after
  "Migration testing", and takes the
  last row on its own. English: "Buyers' post-quantum questions", "Buyers can now send their
  software vendors a list of post-quantum questions (Australian Cyber Security Centre, with CISA
  and NSA, November 2026). Quantsiv puts what your build shows under each question, in a sheet
  you complete with your own answers." Dutch "Post-quantumvragen van je klanten" and Italian
  "Le domande post-quantum dei tuoi clienti" are translations he has not reviewed yet; the
  agency's name stays in English (`lang="en"`). The card is the only place the sheet is named:
  no deadlines entry, no roadmap line and no change to a chapter summary, the search title or
  the description. Its wording rules are in "What the page may say".
- The NSA entry (3 Dec 2026, the founder's pick "NSA's call only" on a decision card, after the AI companies' disclosures on cryptography and the US and UK answers of 1-2 Dec): one deadlines entry, "2 December 2026", "NSA advises moving now", between the October 2026 entry and the FAR rule, quoting the release's audience, "immediately accelerate the transition to post-quantum cryptography" and "Inventory your cryptographic dependencies.", and saying it sets no new date; the release joins the sources. Nothing on the page names the AI findings: never "AI broke RSA" or "AI broke post-quantum cryptography". Dutch and Italian are translations he has not reviewed yet.
- The target-customer lines (6 Dec 2026, the founder's yes in the thread on the narrative after the crypto news, once the design-partner work settled who Quantsiv targets first: teams that hold data that must stay secret for years, and the software firms that build for them, not cryptography specialists): the intro's last line, his 28 Oct positioning line "Quantsiv is built for regulated-sector software dealing with cryptographic migrations. One migration at a time, in your own CI.", is now his one sentence "Quantsiv is built for teams that hold confidential data, in banking, payments, health and insurance, and for the software firms that build for them." (he cut the draft's second sentence), and the design-partner invitation asks "Do you hold data that must stay secret for years? Become a design partner:". The Italian replaces his own Italian line of 28 Oct; the Dutch and Italian are translations he has not reviewed yet. No company or customer is named.
- The roadmap of 15 Nov 2026 (the founder's ask that day: the site's roadmap lagged the deck,
  because some later-phase work is already built, "without expose too much our actual plan"; his
  "Yes push" on the draft): the four phases, their dates, the subheading and Phases 3 and 4 are
  unchanged. Phase 1 and Phase 2 gain a "Built" list ("Già realizzato", "Al gebouwd";
  `.phase-label.is-built`, the brand purple) above any "In development" list. Phase 1's "In
  development" now reads: migration testing for more stacks after Java services, migration
  progress counted across code, keys, certificates and configuration, cryptography in third-party
  dependencies, COBOL code on mainframes, and CycloneDX 1.7 with CISA's guidance on CBOM minimum
  elements once published (EO 14412, 22 Jun 2026). Its line "Training the AI agent to learn from
  the changes the team approves" is gone, because no model is trained. Kept off on purpose:
  pilot and partner numbers, supplier exchange, how drafts become pull requests, staged
  rollouts, an air-gapped option, runtime and cloud import, the client census, the migration
  exam and the daily domain probe. Phases 3 and 4 keep a title and one line each.

## Before every commit

1. Search the page for each phrase in the wording table.
2. Every regulatory sentence has an authority and a date and matches the table.
3. Every capability sentence maps to "What the page may say".
4. No number appears that was not measured and sourced.
5. Open the page on a narrow screen and with the keyboard; check the banner with reduced motion.
6. No secret, internal name or path is in any file or commit message.
7. Work is on a branch, and the founder approves the merge.
