# GranDStand

GranDStand is an interactive distribution workbench built for the **TrenDSetter 5.0 AI & Analytics** case. A distributor can test a replenishment order, a finance reviewer can trace a retailer’s scheme benefit, and a sales manager can check whether a delivery has permission to cross a territory boundary.

**[Launch the live prototype](https://grandstand-demo.netlify.app/)** · [Open the analytics desk](https://grandstand-demo.netlify.app/distribution_desk_organiser_data) · [View release checks](https://grandstand-demo.netlify.app/verification)

## Follow one shortage from invoice to receipt

Retailer **O0394** ordered six cases of chilli. The organiser’s invoice records two billed. Open the prototype, choose **Open guided walkthrough → Start guided demo**, and see how much of the four-case shortage distributor **D024** can cover.

![Invoice IL058388 records six requested and two billed. In the practice run, D024 has six cases on hand, two promised and two protected. The retailer receives two more and remains two short.](assets/readme/shortage.png)

The invoice quantities come from the synthetic workbook. The donor count and delivery are practice inputs. Watch the available balance go from **2 to 0** when you reserve the stock. Dispatch and receipt then complete the transfer without changing the original invoice.

## Try the controls

In **Orders**, the distributor is reviewing a proposal for 32 cartons of turmeric. Type `3` into **Distributor change → Cases** to see the two-carton order rule in action. Change it back to `32` and the release status updates immediately. [Try the order](https://grandstand-demo.netlify.app/distribution_desk_organiser_data#orders)

![Live screen recording of the Cases field. Entering 3 triggers the order-multiple warning. Entering 32 restores eligibility for release.](assets/readme/order-entry.gif)

| Open a screen | Change one input | What to look for |
| --- | --- | --- |
| [Credit scenarios](https://grandstand-demo.netlify.app/grandstand_prototype_v5#credit-shock) | Apply the cut to **All 96 distributors**. Try **20%**, then **80%**. | The first cut leaves orders unchanged. The larger cut pushes case fill below the 97% service target. |
| [Category expansion](https://grandstand-demo.netlify.app/distribution_desk_organiser_data#expansion) | Find Ajmer grocer **O0222**, then switch **Arm** from **Treatment** to **Control**. | All 12 comparable outlets buy the category this grocer lacks. The control sample gives the pilot a way to test whether the offer increases adoption. |
| [Scheme benefits](https://grandstand-demo.netlify.app/distribution_desk_organiser_data#schemes) | Enter invoice line **IL018295** and select **Trace**. | Finance reimbursed the distributor **₹880**. The invoice and credit notes show **₹0** passed to the retailer, leaving **₹880 owed**. |
| [Territory queue](https://grandstand-demo.netlify.app/distribution_desk_organiser_data#territory) | In **Check an approval**, use **D001 / O1401 / Spice / 7 April 2026**. Change only the outlet to **O0012** and select **Check**. | Approval **EX0047** covers the first delivery. The second has no matching approval and goes to a manager for review. |
| [Pilot & investment](https://grandstand-demo.netlify.app/distribution_desk_organiser_data#pilot) | Change **Pilot fill, %** from **99.19** to **96.1**. | The decision changes from **Scale this supply path** to **Stop and fix service**. The proposed 90-day pilot costs **₹7.66 lakh** against an **₹8 lakh** cap. |

## What the credit experiment shows

The four-week replay uses **111,940 requested cases** from **7 September–4 October 2026**. Every policy starts with the same inventory and faces the same retailer requests. The credit slider changes how much additional stock distributors can fund.

![At normal credit and a 20% cut, simulated fill is 99.58% and average closing stock is ₹591.88 lakh. At an 80% cut, fill falls to 96.11% and stock to ₹385.11 lakh. Recorded practice had 98.47% fill and ₹555.86 lakh stock.](assets/readme/credit-replay.png)

With normal credit, the proposed policy misses **474 cases** versus **1,718** under recorded practice, but carries **₹36.02 lakh more** average closing stock. The 80% cut lowers stock and misses **4,360 cases**. The case target of **15% lower average stock while maintaining at least 97% fill remains unproven**.

<details>
<summary><strong>See the counts behind the chart</strong></summary>

| Four-week policy | Upstream cartons ordered | Retail cases missed | Case fill | Average weekly closing stock |
| --- | ---: | ---: | ---: | ---: |
| Recorded practice | 99,558 | 1,718 | 98.47% | ₹555.86 lakh |
| Proposed policy, normal credit | 105,780 | 474 | 99.58% | ₹591.88 lakh |
| Proposed policy, 20% cut | 105,780 | 474 | 99.58% | ₹591.88 lakh |
| Proposed policy, 80% cut | 75,522 | 4,360 | 96.11% | ₹385.11 lakh |

Upstream orders are what distributors order from their suppliers. Missed cases are observed retailer requests that go unfilled. Stock is valued at landed cost. Two design choices were informed by the evaluation period, and weekly totals cannot establish every within-week delivery time. A prospective pilot is still needed.

</details>

## Data and implementation

The organiser’s synthetic case covers **26 weeks, 83,200 invoice lines, 96 distributors and 1,600 outlets**. The published build contains derived data. Practice reservations and review actions stay in the browser. The in-app source labels identify workbook observations, replay estimates and practice inputs. [Workbook provenance and fingerprint](https://grandstand-demo.netlify.app/evidence-sources)

```mermaid
flowchart LR
    A["Organiser workbook"] --> B["Derived records in the static app"]
    B --> C["Invoice and approval lookup"]
    B --> D["Replenishment and credit replay"]
    B --> E["Practice stock ledger"]
    E --> F["Reserve → dispatch → receive"]
```

## Run locally

From the repository root, serve the prebuilt site with Python 3.

```sh
python -m http.server 8000 --directory docs
```

Open [localhost:8000](http://localhost:8000/). Select **Open guided walkthrough** to enter the workbench or press **Ctrl+K** inside the prototype to find an invoice, distributor or screen. **Presenter** opens the in-app case walkthrough. GitHub Pages serves the static entry point from the `docs/` directory on `main`. [GitHub Pages site](https://sachinu25.github.io/grandstand/)
