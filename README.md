# GranDStand

GranDStand is a browser-based distribution operations prototype for the TrenDSetter AI & Analytics case. It helps a reviewer work through a retailer shortage, inspect available distributor stock, test operating constraints and credit scenarios, and review the resulting service and stock trade-offs.

It is a demonstrator built around derived records from the organiser's **synthetic** case workbook. It is not a live ordering system, and its results are not claims about DS Group or the wider industry.

## Try it

- **[Open the live prototype](https://sachinu25.github.io/grandstand/)** — start with the guided shortage demo or use **Presenter** for a walkthrough.
- [Open the analytics desk](https://sachinu25.github.io/grandstand/Distribution_Desk_Organiser_Data.html) for the organiser-data analysis views.
- [Read the evidence and provenance notes](https://sachinu25.github.io/grandstand/evidence-sources.html) or the [build verification report](https://sachinu25.github.io/grandstand/verification.html).

The repository does not include screenshot files. The live pages above are the available visual demo.

## What it does

- **Walk through a shortage:** inspect a retailer's missing cases, confirm stock, reserve inventory, and follow dispatch and receipt actions with a decision history.
- **Test operating constraints:** use Constraint Lab to explore how credit, storage, vehicle capacity, order multiples, safety stock, forecast choice and upstream supply affect the replay.
- **Compare replenishment policies:** inspect policy-search results and evaluate a selected policy against the same four-week case window.
- **Review distributor and inventory signals:** explore distributor risk, inventory, donor availability and analytics derived from the case data.
- **Rehearse operational controls:** replay queued invoice uploads, check retry handling and dated territory permissions, and work through scheme and territory review scenarios.
- **Examine pilot economics:** adjust investment assumptions, view downside sensitivities and use the Day-90 Pilot Gate to consider pilot decisions.
- **Present and inspect the prototype:** use Presenter Mode, search screens and invoices with **Ctrl+K**, and open System Health to run in-app checks and view runtime diagnostics.

Some workflows use typed demonstration inputs and simulate operator roles. Model output is advisory; the prototype represents human approvals in the workflow rather than authenticating real users.

## Run locally

There is no package installation or build step. The prototype is made of static HTML files with bundled JavaScript, styles and derived data. A modern browser and Python 3 (for the local web server) are sufficient; there are no Node.js packages or external runtime assets to install.

```bash
git clone https://github.com/sachinu25/grandstand.git
cd grandstand
python3 --version
python3 -m http.server 8000 --directory docs
```

Open <http://localhost:8000/> in your browser. The server serves `docs/index.html` by default, matching the GitHub Pages entry point. Press **Ctrl+C** in the terminal to stop it. If port 8000 is already in use, choose another port, for example:

```bash
python3 -m http.server 8765 --directory docs
```

Serve the files over HTTP rather than opening them with `file://`; the prototype uses browser storage for practice transactions and scenarios.

### Browser and storage

Use a current version of Chrome, Firefox, Edge or Safari with JavaScript and browser storage enabled. The reservation and scheme ledgers use IndexedDB; preferences and some practice scenarios use local storage. This state belongs to the browser on the current device. It is not shared with other users or sent to a project server.

## Suggested walkthrough

1. On the landing page, select **Start guided demo** to follow a retailer shortage from stock confirmation through receipt.
2. Open **Constraint Lab** and adjust a constraint to compare the resulting orders, fill and closing stock.
3. Use **Policy Optimiser** to inspect the policy search; distinguish its training results from the frozen evaluation.
4. Open **Integration Replay** to examine queued uploads and retries, then review **Scheme & Territory Triage**.
5. Finish with **Investment Downside**, **Day-90 Pilot Gate** and **System Health**.

For a shorter presentation, select **Presenter** from the prototype. Use **Ctrl+K** to find a screen or invoice. On small screens, the navigation adapts to a compact menu.

## Project structure

```text
grandstand/
├── README.md
└── docs/
    ├── .nojekyll
    ├── index.html                         # Landing page, results and guided walkthrough
    ├── GranDStand_Prototype_v5.html       # Main interactive operations prototype
    ├── Distribution_Desk_Organiser_Data.html # Standalone case-data analytics desk
    ├── evidence-sources.html              # Dataset and case provenance
    └── verification.html                  # Release verification notes
```

The pages in `docs/` are the deployable application. The main prototype and analytics desk contain their own markup, styles and scripts; there is no separate application server, source-module tree or build configuration in this repository. The Python data-preparation pipeline and the organiser's original workbook are not included. GitHub Pages serves the static site from the `main` branch's `docs/` directory.

## Architecture and data boundaries

```text
Organiser's synthetic workbook
              │ derived records bundled in the pages
              ▼
Static HTML + CSS + JavaScript ──► browser-based views and replay engines
                                           │
                                           └──► IndexedDB / localStorage
                                                practice state on this device
```

The prototype includes browser-side replay and decision workflows; it does not call a project API or connect to a sales application or distributor-management system. The original workbook is distributed by the organiser rather than stored in this repository. See [Evidence and provenance](https://sachinu25.github.io/grandstand/evidence-sources.html) for the source description and dataset fingerprint.

Treat outputs according to their labels in the app: source observations, historical replays, scenarios and practice transactions are different kinds of evidence. In particular, the four-week replay is limited evidence, and weekly fill can include stock received after a retailer request; the prototype also presents a stricter timely-fill proxy. Read the in-app method notes before interpreting a result as a recommendation.

## Technologies

| Technology | Use |
| --- | --- |
| HTML5 and CSS | Static pages, responsive layouts and interface styling |
| JavaScript | Browser-side screens, simulations, search, charts and guided workflows |
| IndexedDB and localStorage | Local practice ledgers, preferences and scenario state |
| Python 3 standard library | Optional local static web server (`http.server`) |
| GitHub Pages | Hosting the static site from `docs/` |

No dependency manager or third-party runtime library is required to preview the checked-in pages.

## Configuration and troubleshooting

There is no environment file, API key or server configuration. The main configurable inputs are exposed within the prototype's scenario and constraint screens.

| Problem | What to try |
| --- | --- |
| The page does not load at `localhost` | Keep the `http.server` process running, check the port printed in the terminal, and use that port in the browser. If the port is occupied, restart with a different port such as `8765`. |
| Practice state does not persist | Use a normal browser window over `http://localhost`, not `file://` or private browsing. Check that site data and JavaScript are allowed. Browser storage is device- and browser-specific. |
| The app reports an error or a check fails | Open **System Health** in the prototype for self-check results and runtime diagnostics; reload the page and retry the affected workflow. |
| A result is unclear | Check its source/replay/scenario label and the method and limitations notes in the relevant screen and the [evidence page](https://sachinu25.github.io/grandstand/evidence-sources.html). |

## Verification

The prototype includes **System Health** with quick and deep in-app checks. The repository's [verification page](https://sachinu25.github.io/grandstand/verification.html) records the release checks. This repository does not contain a package-based build or standalone test command.

## Future improvements

The project materials identify these as possible next steps, not current capabilities:

- Test a frozen policy prospectively in a matched, shadow-mode pilot, using timely service measures and a Day-90 decision gate.
- Replace the single-device browser ledger with a server-side transaction store, authenticated operators and finance approvals.
- Add event-based integration with sales and distributor-management systems, including reliable request and receipt timestamps.
- Evaluate a min-cost-flow donor allocator when per-lane and per-trip cost data are available.

## Contributing

Contributions should preserve the distinction between source data, replay results, scenarios and practice inputs. Keep data provenance and limitations visible, and do not describe the synthetic case data as live business data.

For a change to the prototype, preview the affected page using the local server instructions above, exercise the relevant workflow, and run **System Health**. Update the related evidence, verification or README text when behavior or claims change. There is no separate contribution or automated build process in the repository.
