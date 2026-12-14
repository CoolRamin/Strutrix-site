# Maintaining the StruTrix Studio website

Notes for whoever maintains the site. They were in the README until 2026-11-08 and moved here because AI search tools read the
README as the program's description: maintenance notes there read to them as facts about the program (one reported, from a note
in the old README, that the program was not in the Microsoft Store).

## With every Store release

Update together:

- a new card on top of `src/whats-new/index.html`, and the same notes on top of [CHANGELOG.md](CHANGELOG.md);
- the README's "Latest version", "What StruTrix Studio does", "New in version" and "Common questions";
- `src/llms.txt`, and the JSON-LD `softwareVersion` on the home page;
- the repository's GitHub description and topics where the headline features change;
- `/verification/`, where a release changes a design check or the analysis: its numbers are MEASURED on the released code, never
  typed, and the version it names changes with them.

A feature missing from the README reads to AI search tools as a feature the program lacks.

## Scope of this repository

This repository contains **only the static website** (`src/`): HTML, CSS, a small script and SVG artwork, plus the
GitHub configuration that makes its Issues usable as a public support channel.

**It does not contain, and will never contain, any StruTrix Studio application source code.** The desktop program, its
engine and its cloud service are developed in a separate, private repository. Nothing here requires or exposes that
source: no engine code, no model files, no cloud configuration, no build output of the program.

## Site map

| Path | File | What it is |
|---|---|---|
| `/` | `src/index.html` | Home: what the program does, the newest release's features (multi-storey buildings `#building`, connection design `#connection-design`, floor design `#composite-deck`, the other new things of 1.221), staged construction analysis `#staged`, seismic design `#seismic`, the frames it generates, the free analysis and design, Pro, the structure link (`#link`), what is coming soon (`#soon`: the pushover alone), your AI assistant, plans, download, support |
| `/whats-new/` | `src/whats-new/index.html` | Every Store release, newest first: a new `article.release` card goes on top with each release (the newest marked `release--latest`), its lines from the release's Store "What's new" and the manual's version history |
| `/features/` | `src/features/index.html` | The engineering in detail: the model, multi-storey buildings (`#building`), loads, combinations, analysis with the stability methods and shear deformation, staged construction, results, steel design, connection design (`#connections`), floor design (`#floors`), seismic design, tapered tubes, line loading, data, cloud, the structure link, the AI assistant, limits, validation, references |
| `/verification/` | `src/verification/index.html` | The program's results beside the answers AISC published, measured on the released code; where the program stands on what steel design software has to do; its questions, repeated as FAQ JSON-LD |
| `/pricing/` | `src/pricing/index.html` | Free, signed in, and Pro, with a comparison table and questions |
| `/support/` | `src/support/index.html` | Where to report a bug, ask for a feature or write privately |
| `/privacy/` | `src/privacy/index.html` | Privacy policy |
| `/terms/` | `src/terms/index.html` | Terms of use, including the engineering disclaimer |
| (any 404) | `src/404.html` | Not-found page |

`styles.css` and `site.js` are the family's shared files, the same as FoundaTrix Studio's site (www.foundatrix.com) and
PileTrix Studio's (www.piletrix.com), so the three product sites read as one family; StruTrix Studio's few additions sit at the
end of `styles.css` under their own heading. A change to a shared rule belongs in all three sites. The pages are
hand-written HTML with no build step and no framework. The site uses no cookies, analytics, trackers or third-party
scripts, fonts or images: everything it loads comes from its own folder.

**Every `href` and `src` is root-absolute** (`/styles.css`, `/images/...`, `/pricing/`). The pages live in folders, so a
relative path that works from `/` breaks from `/pricing/`, and for a stylesheet it fails silently: the page still
renders, unstyled.

**No inline styles or scripts.** `staticwebapp.config.json` sends a content security policy with `style-src 'self'` and
`script-src 'self'`, so a `style=` attribute or a script body is ignored by the browser. The one `<script>` with a body is
the home page's JSON-LD block (`application/ld+json`), which is data and is not executed. The SVG artwork uses
presentation attributes only.

## Copy rules

- The company is **RamisoftSolutions**, one word.
- No other company's program is named; where a comparison is needed, the word is "reference".
- Features that are available to administrators only in the program are not advertised. Add them the day they open to
  customers.
- Pricing follows the program's words: free, signed in, Pro, free trial; Pro pricing "to be announced"; no promise of
  anything free for ever. The trial's length is not stated, because the program counts it from the first sign-in to
  StruTrix Studio and its length is a server setting.
- The emphasis is on what the program computes, end to end, and on its engineering accuracy.
- No connection details of the AI-assistant connector (no address, no client id) anywhere.
- Fictional project, client and site names only in any picture or example.

## Pictures

Since 2026-11-07 four pictures are **real captures**, taken from the User's Manual's own tutorial pictures
(`Strutrix/Strutrix.UI/ManualImages` in the program's repository, fictional models, the dark theme) and saved as WebP: `staged-axial-as-built.webp`
and `staged-axial-at-once.webp` (Home `#staged`, the manual's section 13.3 step 8 and 9, side by side), `staged-moment-final.webp`
(Home `#staged`) and `seismic-protected-zones.webp` (Home `#seismic`, section 13.4, cropped of its caption row, its empty command line
and its status line). Choose pictures of the model and of results drawn on it; a table of numbers says nothing to a visitor at a
glance (owner, 2026-11-07). The other product pictures are SVG illustrations drawn in the
program's dark theme from its real layout (the ribbon's tabs, the dock panes, the tables' columns), inside a `.shot`
frame whose bar stands in for the window's caption. Replace each with a real capture when one exists:

| Illustration | Used on | The real screenshot it stands for |
|---|---|---|
| `src/images/screens/studio-overview.svg` | Home (below the hero) | The Design tab on a braced building coloured by utilisation, a column selected, the Model Explorer, Properties and Command Line panes |
| `src/images/screens/modelling.svg` | Home `#features` | The Model tab: the drafting grid and set-out grid lines, a member being drawn to a snap, the Generate menu open |
| `src/images/screens/area-loads.svg` | Home `#features` | The Loads tab: a two-way area load drawn on its beams, and the Combinations table after Generate |
| `src/images/screens/direct-analysis.svg` | Home `#features` | The Results tab: a direct analysis combination on its deformed shape, coloured by moment |
| `src/images/screens/steel-design.svg` | Home `#features` | The Design tab: a frame coloured by utilisation above the Steel Design table |
| `src/images/screens/member-diagrams.svg` | Home `#features`, Features `#results` | Results > Diagram: the moment envelope on every member in the 2D view, and the Member Diagram pane |
| `src/images/screens/tapered-tubes.svg` | Home `#tubes`, Features `#tubes` | An H-frame of tapered tubes coloured by utilisation, beside the Steel Checks table filtered to one shaft |
| `src/images/screens/bim-export.svg` | Home `#pro` | The exported IFC in a BIM viewer (its branding cropped out), with the export's summary |
| `src/images/screens/calc-report.svg` | Features `#data` | Two pages of the calculation report on the app's background (never a PDF reader's window) |

Real captures (WebP, cropped from the pictures of the program's User's Manual, so every one shows a shipped example or a
manual tutorial; caption, command and status lines cropped away):

| Picture | Used on | What it shows |
|---|---|---|
| `src/images/screens/building-utilisation.webp` | Home `#building` | The ten-story office building example coloured by utilisation |
| `src/images/screens/building-typical-floor.webp` | Features `#building` | A typical floor of the same example in its own plan, coloured by section set |
| `src/images/screens/connection-corner-gusset.webp` | Home `#connection-design` | A corner gusset in the connection editor |
| `src/images/screens/connection-rbs.webp` | Features `#connections` | A reduced beam section in the connection editor, from the office example |
| `src/images/screens/floors-by-result.webp` | Home `#composite-deck`, Features `#floors` | The roof deck diaphragm tutorial's building (manual section 13.9), each floor coloured by its design |

`src/llms.txt` is a plain-text summary of the program for AI tools (the llms.txt convention), served at https://www.strutrix.com/llms.txt; keep it to what the pages say.

Not screenshots to replace: `src/images/screens/structure-link.svg` (a diagram of the link: a frame's reactions read by
FoundaTrix Studio and PileTrix Studio; unused while the link is in Coming soon, kept for its return to Home `#link`) and `src/images/assistant-frame.svg` (a generic assistant conversation, deliberately not
any one assistant's interface, creating a building frame through the connector with the tool names the endpoint really
exposes, in the fictional job "Sample Distribution Centre").

When replacing one: a fictional project and client only (never a real one), a dark-theme window of about 1500 x 1000,
cropped below the caption row, saved as WebP at quality 84 to 86 in `src/images/screens/`; then update the `<img>`
`src`, `width`, `height` and `alt`.

Artwork: `src/images/strutrix-mark.svg` (the nav and footer mark) and `src/favicon.svg` (the small mark) are drawn in the
family's style, the navy plate, the isometric lavender faces and the teal ground grid of the FoundaTrix Studio and
PileTrix Studio marks: a one-bay steel frame braced on its front face, a lateral load on its corner. The program's own mark
arrives with its Store package; when it does, convert its `Logo.xaml` and `Logo.Small.xaml` into these two files, as
the sister sites did. `src/images/hero-frame.svg` (the hero) and `src/images/types/*.svg` (the six frames the Generate
menu builds) are illustrations.

## Values still to settle

| What | Where | Now |
|---|---|---|
| Microsoft Store link | `src/index.html`, `#download`; every "Download free" button goes to `/#download` | Listed since 2026-11-01 (Store ID 9PM7B70ZXWRC): the panel's button and the pricing FAQ link to https://apps.microsoft.com/detail/9PM7B70ZXWRC (the announce bar announces the newest release and links `/whats-new/` since 2026-11-07); every "Download free" button goes to `/#download`. `.store-btn--soon` stays in the stylesheet unused; `.badge--soon` marks the Coming soon cards' state (In development, Planned, Next release) |
| The Pro split | Home `#pro`, `#plans`; `/pricing/`; `src/llms.txt` | Stated as the program's premium catalogue has it (checked in the program's code at 1.221): connection design, floor design (composite beams with it), seismic design, staged construction analysis, welded plate girders, composite columns, tapered tubes (with the Pole and H-Frame generators), transmission line design, IFC and Revit export, the firm on the report, search by a structure's inputs, and the structure link; everything else free, the multi-storey building modeller and the examples with a signed-in account. Pro is "sold by our merchant of record once sales open": never say it can be bought until the owner says sales are open |
| The structure link | Home `#link` (art `src/images/screens/structure-link.svg`), `#pro`, `#plans`; Features `#link`; `/pricing/` | Shipped: both readers went live in the Microsoft Store on 2026-11-07 (FoundaTrix Studio 1.168, PileTrix Studio 12.029), after the API redeploy and the structure migrations. The sections came back with issue 87's corrections (by category D, L, Lr, S, R, W and E; a combination with overstrength and a service combination offered to neither reader; the plane chosen in PileTrix Studio). `src/images/soon/structure-link.svg` is unused since, kept with the Coming soon art |
| Staged construction analysis and seismic design | Home `#staged` and `#seismic`, `#pro`, `#plans`; Features `#staged`, `#seismic`, `#limits`; `/pricing/`; `/whats-new/` | Shipped in StruTrix Studio 1.105 (in the Store as 1.1.5.0, 2026-11-07), both Pro. The staged comparison's numbers are the User's Manual's tutorial (section 13.3): 13.2 against 20.6 kip in the existing columns (36% low), 39.6 against 24.7 kip in the new column (60% high), the governing ratio 0.48 against 0.30, the beam's existing sag 49.9 kip-ft. Change them only with the tutorial. `src/images/soon/staged-construction.svg` is unused since |
| Multi-storey buildings, connection design and floor design | Home `#building`, `#connection-design`, `#composite-deck` (the old Coming soon cards' ids, so links to them still land), `#pro`, `#plans`; Features `#building`, `#connections`, `#floors`, `#limits`; `/pricing/`; `/verification/` (the requirements table); `src/llms.txt`; the README | Shipped in StruTrix Studio 1.221 (in the Store as 1.2.21.0, submitted 2026-12-13): the building modeller free with a signed-in account (a building its floors govern is kept in the cloud), connection design and floor design Pro (a model holding either is kept in the cloud). Their Coming soon art (`building-modeler.svg`, `connection-design.svg`, `composite-deck.svg`) was deleted then |
| The pushover | Home `#soon` (its card, art `src/images/soon/pushover.svg`) and `src/llms.txt`, the README's "Coming soon" | In Coming soon ("In development", Pro): the seismic assessment of steel buildings by the nonlinear static procedure of ASCE 41-23. When it ships, move it into the Features page and the Home features, and take the Coming soon section away or give it the next feature |
| Free, with no limits, for real projects | Home: the announce bar (beside the newest release), the hero's assurances, `#free` (two tiles: No limit on model size, Made for real projects), the Free plan; `/pricing/`: the headline, the Free plan, three questions (model size, real projects, a catch); the descriptions of Home, Features and Pricing; `src/llms.txt`; the JSON-LD on Home and `/pricing/` | Stated on 2026-11-07 at the owner's word (AI search tools had read "free to start" as a limited or educational edition). Each claim was checked in the program: no cap on joints, members, cases or combinations (a generator makes up to 20,000 members a run and its preview draws up to 2,000; neither limits a model); no watermark (the report never draws one); the terms restrict no commercial use; developed and timed on the 9,723-member building of `tools/StrutrixPerf`. The Pro features are a separate set and stay named as such. The FAQ's JSON-LD is worked from the page's own questions: change a question, change the block. Never write "free to start" again |
| The assistant connector | Home `#connect`; Features `#connect` | Advertised as the program's manual describes it |

The privacy policy and terms of use follow the sister programs' (www.foundatrix.com/privacy, www.piletrix.com/privacy),
adapted to what StruTrix Studio does (effective October 26, 2026). When the program's Store folder gains its own
`PrivacyPolicy.md` and `TermsOfUse.md`, keep them and these pages one text.

## Local preview

There is no build step. Because the links are root-absolute, serve `src/` with any static file server rather than
opening the files directly, for example:

```bash
python -m http.server 8080 --directory src
```

then open `http://localhost:8080/`.

## Deployment

The site is hosted on **Azure Static Web Apps** (Free plan), as its sister sites are: the app `swa-strutrix-site` in the
resource group `rg-lateralpile`, region West US 2 (tags `product: StruTrix Studio`, `purpose: website`), default host
`black-pebble-0c68c441e.6.azurestaticapps.net`, stable inbound IP `20.29.155.69`. Every push to `main` publishes `src/`
through `.github/workflows/deploy.yml`, which authenticates with the repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN`
(the app's deployment token, set 2026-10-26; without it the job deploys nothing and says so). Pull requests are not
deployed. `src/staticwebapp.config.json` sets trailing slashes, the 404 page and the security headers, including a content
security policy. If the deployment token is ever rotated in Azure, set the repository secret again.

| Address | DNS at GoDaddy | Role |
|---|---|---|
| `https://www.strutrix.com` | `CNAME www` to `black-pebble-0c68c441e.6.azurestaticapps.net` (validated by the CNAME itself) | Primary (canonical) address; Ready, its certificate issued, 2026-10-26 |
| `https://strutrix.com` | `TXT @` with the app's validation token, and `A @` to `20.29.155.69` (the domain's parked A record replaced) | Ready 2026-10-26; redirects to `www` (301, path kept) |
| `black-pebble-0c68c441e.6.azurestaticapps.net` | (Azure's own) | Redirects to `www` (301, path kept) |

`www` is the default domain, set in the Azure portal (the app's Custom domains page, "Set default", which has no CLI
command) on 2026-10-26. The portal keeps a hint "Add a CNAME, ALIAS or A record" beside the apex even with its A record in
place; the apex resolves to the app and redirects, so the hint needs nothing. The canonical links, `og:url`, `robots.txt` and `sitemap.xml` all name `https://www.strutrix.com`.

After each deployment the workflow asks the search engines that take IndexNow to read every page of the sitemap again. Its key is
the file named after it in `src/`; keep the file, and keep the key in `.github/workflows/deploy.yml` the same.
