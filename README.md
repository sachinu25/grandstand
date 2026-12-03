<div align="center">

# GranDStand

### A browser-based distribution operations workbench

Explore retail shortages, distributor stock, replenishment constraints, and pilot decisions using a transparent synthetic case-data prototype.

[![HTML5](https://img.shields.io/badge/HTML5-static%20pages-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-responsive%20UI-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-browser%20logic-F7DF1E?logo=javascript&logoColor=222)](https://developer.mozilla.org/docs/Web/JavaScript)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222?logo=githubpages&logoColor=white)](https://pages.github.com/)

**[Launch the demo](https://sachinu25.github.io/grandstand/)** ·
[Open the operations workbench](https://sachinu25.github.io/grandstand/GranDStand_Prototype_v5.html) ·
[Explore the analytics desk](https://sachinu25.github.io/grandstand/Distribution_Desk_Organiser_Data.html)

</div>

> **Prototype, not a production ordering system.** GranDStand uses derived records from the organiser's synthetic case workbook. It does not represent live DS Group data, authenticate real operators, or submit real orders.

## Project overview

GranDStand is a static, browser-run decision-support prototype for the TrenDSetter AI & Analytics distribution case. It brings shortage resolution, replenishment analysis, operating constraints, and pilot economics into one demonstrable workspace. The UI distinguishes source observations, historical replays, what-if scenarios, and practice transactions so that evidence and assumptions are not conflated.

**[Try the guided walkthrough](https://sachinu25.github.io/grandstand/GranDStand_Prototype_v5.html#executive-overview)** to follow a four-case shortage from stock confirmation to receipt, or use **Presenter** for a judge-friendly tour.

## Problem statement

Distribution teams must serve retailer demand while managing limited distributor stock, credit, storage, vehicle capacity, shelf life, order multiples, territory permissions, and scheme obligations. A policy that improves one measure can worsen another: reducing stock without checking service, timing, and operational constraints can produce a misleading result.

GranDStand makes these trade-offs inspectable. It combines source-data analysis with constrained replays and operator-led practice flows, while keeping approvals and model outputs in their proper roles: **the model is advisory; accountable decisions remain with a person.**

## Key features

| Capability | What you can inspect |
| --- | --- |
| **Shortage fulfilment** | Confirm physical stock, commitments, and protected reserve; place a timed hold; dispatch; confirm receipt; inspect decision history. |
| **Replenishment & constraints** | Explore forecast and safety-stock choices alongside credit, storage, shelf-life, vehicle, and order-multiple limits. |
| **Policy Optimiser** | Review a 144-policy training search and a separately frozen evaluation; inspect the method and limitations before interpreting results. |
| **Distributor & inventory analytics** | Explore stock, service, donor availability, ordering, and territory-level analysis in the standalone analytics desk. |
| **Integration Replay** | Rehearse offline invoice uploads, reconnect/retry behavior, and duplicate-safe event handling. |
| **Scheme & Territory Triage** | Review scheme benefits, dated territory permissions, disputes, and approval workflows. |
| **Pilot economics** | Adjust investment assumptions, explore downside sensitivity, and examine the Day-90 pilot gate. |
| **Presentation & diagnostics** | Use Presenter Mode, search screens and invoices with **Ctrl+K**, and run the in-app System Health checks. |

## System architecture

The project is intentionally serverless: GitHub Pages serves static files, while the browser runs the interface and analysis. There is no project API or application server.

```mermaid
flowchart LR
    Source["Organiser's synthetic workbook<br/>(not included in this repository)"]
    Derived["Derived case records<br/>bundled in static HTML"]

    subgraph Hosting["GitHub Pages · docs/"]
        Home["index.html<br/>overview and case analysis"]
        App["GranDStand_Prototype_v5.html<br/>operations workbench"]
        Desk["Distribution_Desk_Organiser_Data.html<br/>analytics desk"]
        Notes["Evidence and verification pages"]
    end

    subgraph Client["User's browser"]
        UI["HTML and CSS interface"]
        Logic["JavaScript replays,<br/>calculations and workflows"]
        State[("IndexedDB<br/>local practice ledger")]
        Prefs[("localStorage<br/>preferences and scenarios")]
    end

    Source -. "prepared outside this repository" .-> Derived
    Derived --> Home
    Derived --> App
    Derived --> Desk
    Home --> UI
    App --> UI
    Desk --> UI
    UI <--> Logic
    Logic --> State
    Logic --> Prefs
    Notes --> UI

    classDef source fill:#fff4d6,stroke:#bd8b2c,color:#30240a
    classDef hosted fill:#eaf1fb,stroke:#5b83b2,color:#14263b
    classDef runtime fill:#e6f4ee,stroke:#398164,color:#173a2b
    class Source,Derived source
    class Home,App,Desk,Notes hosted
    class UI,Logic,State,Prefs runtime
```

### Data flow and boundaries

```mermaid
flowchart TD
    Workbook["Synthetic organiser workbook<br/>distributed separately"]
    Records["Prepared / derived records<br/>embedded in the checked-in pages"]
    Browser["Browser loads static pages"]
    Analysis["Client-side analysis<br/>tables, charts, replays"]
    Display["Results shown with source,<br/>replay, or scenario context"]
    Input["Operator-entered practice actions"]
    Local[("IndexedDB / localStorage<br/>this browser and device")]

    Workbook --> Records --> Browser --> Analysis --> Display
    Input --> Analysis
    Input --> Local
    Local --> Analysis
```

The original workbook and the Python preparation pipeline are not in this repository. Browser storage is device- and browser-specific; practice state is not sent to a project server or shared with other users. Treat outputs according to their in-app labels and method notes.

## How it works

The guided shortage workflow makes stock availability and each operator action explicit. Holds expire after 15 scenario minutes; the workbench records the practice transaction locally.

```mermaid
flowchart TD
    A["Choose a retailer shortage"] --> B["Inspect invoice line and requested quantity"]
    B --> C["Confirm donor's physical stock"]
    C --> D["Subtract commitments and protected reserve"]
    D --> E{"Enough available stock?"}
    E -- "No" --> F["Review another donor or adjust the scenario"]
    F --> C
    E -- "Yes" --> G["Set offer quantity, travel time, and deadline"]
    G --> H["Reserve a timed offer"]
    H --> I{"Proceed with fulfilment?"}
    I -- "No" --> J["Release hold or let it expire"]
    I -- "Yes" --> K["Dispatch"]
    K --> L["Confirm receipt and on-time status"]
    L --> M["Review decision history and local ledger"]
```

## Technology stack

| Technology | Role |
| --- | --- |
| HTML5 | Self-contained application and documentation pages |
| CSS | Responsive layouts, diagrams, tables, and interface styling |
| JavaScript | Browser-side workflows, data analysis, simulations, search, and charts |
| IndexedDB | Local shortage reservation and practice transaction ledger |
| `localStorage` | Browser-local preferences and selected practice scenarios |
| Python 3 standard library | Optional local static-file server (`http.server`) |
| GitHub Pages | Static hosting from the repository's `docs/` directory |

There is no dependency manager, package installation, separate application server, or build step for running the checked-in site.

## Installation & setup

**Requirements:** Git, Python 3, and a current browser with JavaScript and browser storage enabled.

```bash
git clone https://github.com/sachinu25/grandstand.git
cd grandstand
python3 --version
python3 -m http.server 8000 --directory docs
```

Open <http://localhost:8000/>. The server serves `docs/index.html` as the landing page. Stop it with **Ctrl+C**. If port `8000` is occupied, use another port:

```bash
python3 -m http.server 8765 --directory docs
```

Serve the pages over HTTP rather than opening them with `file://`; the prototype uses browser storage for practice transactions and scenarios.

## Usage guide

1. Select **Start guided demo** to follow a retailer shortage from stock confirmation through receipt.
2. In **Constraint Lab**, change an operating constraint and compare the resulting orders, fill, and closing stock.
3. Use **Policy Optimiser** to distinguish training-search results from the frozen evaluation.
4. Open **Integration Replay**, then **Scheme & Territory Triage**, to inspect upload retries and approval scenarios.
5. Finish with **Investment Downside**, **Day-90 Pilot Gate**, and **System Health**.

For a presentation, select **Presenter**. Press **Ctrl+K** to find a screen or invoice. On small screens, use the compact navigation menu.

## Screenshots & demo

These are screenshots captured from the actual pages in this repository. The demo links open the live GitHub Pages deployment.

**Landing page and case overview**

[![GranDStand landing page showing the case overview and headline data](docs/screenshots/landing-page.png)](https://sachinu25.github.io/grandstand/)

**Interactive operations workbench**

[![GranDStand workbench showing shortage fulfilment and browser-local practice controls](docs/screenshots/workbench-overview.png)](https://sachinu25.github.io/grandstand/GranDStand_Prototype_v5.html)

More views: [analytics desk](https://sachinu25.github.io/grandstand/Distribution_Desk_Organiser_Data.html) · [evidence and provenance](https://sachinu25.github.io/grandstand/evidence-sources.html) · [build verification](https://sachinu25.github.io/grandstand/verification.html).

## Performance & results

The landing page reports these **case-data indicators** from the issued synthetic workbook. They describe the dataset; they are not app throughput or evidence of a real-world intervention.

| Reported indicator | Value |
| --- | ---: |
| Retail invoice lines | 83,200 |
| Reconciled case fill rate | 98.42% |
| Average weekly closing stock | ₹578.97 lakh |
| Distributors across territories | 96 across 8 territories |
| Outlets | 1,600 |

Case fill and the brief's minimum target share a percentage scale. The chart compares those two case-context values; it does **not** show an intervention effect or a production service guarantee.

```mermaid
xychart-beta
    title "Case fill and brief minimum target"
    x-axis ["Reported case fill", "Brief minimum"]
    y-axis "Percent" 0 --> 100
    bar [98.42, 97]
```

The [verification report](docs/verification.html) records release checks for version 5.1.3: 27 Python data/contrast contracts, 56 quick and 61 deep in-app health checks, and seven judge steps completed with keyboard navigation. It also records that a second reservation for the same stock was refused. The Python preparation and contract-test code is not included here, and the repository has no standalone build/test command.

The four-week replay and policy comparisons have explicit limitations in the app; weekly fill can include stock received after a request, so the prototype also shows a stricter timely-fill proxy. No reproducible runtime benchmark or before/after performance study is published, so no benchmark chart is claimed here. Use the app's charts and method notes for the underlying case analyses.

## Project structure

```text
grandstand/
├── README.md
└── docs/
    ├── .nojekyll
    ├── index.html                           # Project overview and case analysis
    ├── GranDStand_Prototype_v5.html         # Main interactive operations workbench
    ├── Distribution_Desk_Organiser_Data.html # Standalone case-data analytics desk
    ├── evidence-sources.html                # Case-data provenance and limitations
    ├── verification.html                    # Recorded release verification
    └── screenshots/
        ├── landing-page.png                 # Screenshot of the project landing page
        └── workbench-overview.png           # Screenshot of the live workbench UI
```

The deployable application is in `docs/`; the main prototype and analytics desk bundle their own markup, styles, JavaScript, and derived data. GitHub Pages serves the `main` branch's `docs/` directory.

## Future improvements

These are proposed next steps, not current capabilities:

- Prospectively evaluate a frozen replenishment policy in a matched, shadow-mode pilot using timely service measures and a Day-90 decision gate.
- Replace browser-local ledgers with a secure shared transaction service, authenticated operators, and finance approvals.
- Add event-based integration with sales and distributor-management systems, including reliable request and receipt timestamps.
- Evaluate a min-cost-flow donor allocator when per-lane and per-trip cost data are available.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The page does not load on `localhost` | Keep `http.server` running, use the port printed in the terminal, and check that Python 3 is installed. |
| Port `8000` is already in use | Start the server on another port, for example `8765`, and open that port in the browser. |
| Practice state does not persist | Use a normal browser window over `http://localhost`, not `file://` or private browsing. Allow JavaScript and site storage; state is local to this browser and device. |
| An in-app check fails | Open **System Health** in the prototype for quick/deep checks and runtime diagnostics, then reload and retry the affected workflow. |
| A result is unclear | Check its source/replay/scenario label and read the method and limitations notes in the relevant screen and the [evidence page](docs/evidence-sources.html). |

## Contributors

| Contributor | Role |
| --- | --- |
| [@sachinu25](https://github.com/sachinu25) | Project owner and maintainer |
| [@sachinak880-cyber](https://github.com/sachinak880-cyber) | Contributor |

See the [repository contributor graph](https://github.com/sachinu25/grandstand/graphs/contributors) for the full contribution history.

## Evidence & responsible use

GranDStand is a demonstrator built around derived records from the organiser's **synthetic** case workbook. The raw workbook is distributed separately and is not checked in. The [evidence and provenance page](docs/evidence-sources.html) records the source description and dataset fingerprint.

Outputs are limited evidence, not operating recommendations. Source observations, historical replays, what-if scenarios, and practice transactions represent different evidence types. Operator roles and approvals are simulated; the prototype does not connect to a sales application, distributor-management system, or project API.
