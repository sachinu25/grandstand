# GranDStand

GranDStand is a browser-based distribution operations prototype for the TrenDSetter AI & Analytics case. It explores a practical distribution decision: how to improve retailer service and reduce inventory without exceeding limits on distributor credit, storage, vehicles, shelf life, order multiples, territory permissions or scheme approvals.

The prototype lets a reviewer trace a shortage decision, compare replenishment choices and inspect the resulting service and stock trade-offs. It uses derived records from the organiser's **synthetic** case workbook. It is not a live ordering system, and its results are not claims about DS Group or the wider industry.

## Try it

- **[Open the live prototype](https://sachinu25.github.io/grandstand/)** — start with the guided shortage demo or use **Presenter** for a walkthrough.
- [Open the analytics desk](https://sachinu25.github.io/grandstand/Distribution_Desk_Organiser_Data.html) for the organiser-data analysis views.
- [Read the evidence and provenance notes](https://sachinu25.github.io/grandstand/evidence-sources.html) or the [build verification report](https://sachinu25.github.io/grandstand/verification.html).

The repository does not include screenshot files. The live pages above are the available visual demo.

## Features

| Area | What you can do |
| --- | --- |
| Shortage fulfilment | Follow a retailer shortage from stock confirmation through reservation, dispatch and receipt. The workflow checks available, committed and protected stock, deadlines, shelf life and entered trip costs, and records a decision history. |
| Replenishment | Use Constraint Lab to adjust credit, storage, vehicle capacity, order multiples, safety stock, forecast choice and upstream supply, then compare the effect on orders, service and closing stock. |
| Policy comparison | Inspect the replenishment policy search and compare its training results with a selected policy evaluated over the same four-week case window. |
| Distribution analysis | Open the separate Distribution Desk to explore distributor, inventory, territory, order, scheme and outlet signals derived from the case data. |
| Operational controls | Replay queued invoice uploads and retries, review dated territory permissions, and work through scheme and territory triage scenarios. |
| Pilot economics | Adjust investment assumptions, inspect downside sensitivities and use the Day-90 Pilot Gate to consider a pilot decision. |
| Presentation and diagnostics | Use Presenter Mode, search for screens or invoices with **Ctrl+K**, and run the in-app checks and view runtime diagnostics in System Health. |

Some workflows use typed demonstration inputs and simulate operator roles. Model output is advisory; the prototype represents human approvals in the workflow rather than authenticating real users.

## Run locally

There is no package installation or build step. The prototype is made of static HTML files with bundled JavaScript, styles and derived data. A current browser is required; Python 3 is only needed if you want to use the local preview server below. No Node.js packages or external runtime assets need to be installed.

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

Serve the files over HTTP rather than opening them with `file://`; the prototype uses browser storage for practice transactions and scenarios. To preview the analytics desk directly, open <http://localhost:8000/Distribution_Desk_Organiser_Data.html>.

### Requirements and browser storage

| Requirement | Details |
| --- | --- |
| Browser | A current version of Chrome, Firefox, Edge or Safari with JavaScript and browser storage enabled |
| Local web server | Python 3 standard library (`http.server`), or any static HTTP server; not required for GitHub Pages |
| Package manager / build tools | None |
| Environment variables or API credentials | None |

The reservation and scheme ledgers use IndexedDB; preferences and some practice scenarios use browser storage. This state belongs to the browser on the current device. It is not shared with other users or sent to a project server. Clearing site data removes locally saved practice state.

## Suggested walkthrough

1. On the landing page, select **Start guided demo** to follow the four-case shortage for invoice `IL058388` from stock confirmation through receipt.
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

There is no environment file, API key or application-server configuration. The main configurable inputs are exposed within the prototype's scenario and constraint screens.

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
