# Vladyslav Turchynovych

**E-commerce operations · Product data · Workflow automation**

I work with marketplace catalogs, inventory, orders and returns. My favorite problems start with two systems telling different stories about the same product. I use JTL-Wawi, Amazon Seller Central, eBay and Shopify in my day-to-day work. I use Codex and Claude Code to build and test automation tools.

## Main project · [Order Casebook](https://github.com/VTurchynovych/order-casebook)

A shop marks an order as shipped. The carrier only has a label. Can support tell the buyer the parcel is on its way?

Open the [English and Polish demo](https://github.com/VTurchynovych/order-casebook/raw/refs/heads/main/demo.html) locally. Test a claim on BK-4101, add a collection scan and compare the two decisions. The full Python and SQLite application also imports carrier CSV files, keeps review history and catches stale changes across tabs.

[Requirements](https://github.com/VTurchynovych/order-casebook/blob/main/docs/REQUIREMENTS.md) · [24 proposal checks](https://github.com/VTurchynovych/order-casebook/blob/main/examples/claims.csv) · [Next milestone: split shipments](https://github.com/VTurchynovych/order-casebook/blob/main/docs/ROADMAP.md)

## Ten smaller projects

| Question | Project | What to try |
|---|---|---|
| Can 120 units balance while six notebooks land on the wrong SKU? | [Cutover audit](https://github.com/VTurchynovych/cutover-audit) · Node.js, SQLite | Switch between four trial loads in the PL/EN viewer. Inspect the colour swap, missing key and stale snapshot. |
| Is there time to finish a video call before the room closes? | [Venue fit](https://github.com/VTurchynovych/venue-fit-evals) · Python, SQLite | Compare 20 fictional cases. Check a five-minute break, disputed call rules or a closure at midnight in the PL/EN demo. |
| What if a customer replies before a reminder goes out? | [Quote follow-up](https://github.com/VTurchynovych/quote-follow-up) · n8n, JavaScript | Open the PL/EN demo and toggle a reply or booking. Three candidates become one draft. |
| Can every accessory fit the same model? | [Fitment Explorer](https://github.com/VTurchynovych/fitment-explorer) · Python, SQLite, JavaScript | Launch the app and compare two revisions. Inspect why an apparently similar model is missing from the shared list. |
| Can a longer planning period mean buying less? | [Replenishment workbench](https://github.com/VTurchynovych/replenishment-workbench) · Python | Change the review period from 7 to 10 days. A delivery enters the window and the suggested order falls from 12 to 6. |
| Did the store refund a payment twice? | [Order reconciliation](https://github.com/VTurchynovych/order-reconciliation-sql) · SQL | Compare a replayed payment with an event that reused a key for a different amount. |
| Which variants need a photo check? | [Variant Guard](https://github.com/VTurchynovych/variant-guard-dotnet) · C# | Find duplicate size and shade combinations and photos reused across colors. |
| Which parcel event should be trusted? | [Parcel event engine](https://github.com/VTurchynovych/parcel-event-engine) · TypeScript | Replay a whole batch. The decisions must stay the same even if duplicate counters change. |
| Is the translated catalog ready? | [Catalog release checks](https://github.com/VTurchynovych/catalog-release-checks) · PowerShell | Try the Polish sample with a pack-size mismatch and an older translation revision. |
| What if a calendar fails during a booking? | [Commerce automation lab](https://github.com/VTurchynovych/commerce-automation-lab) · JavaScript | Follow the timeout branch in the offline workflow or preview an inventory correction. |

Each repository contains synthetic inputs, expected results and runnable checks. These are independent portfolio exercises. I ran the booking and quote workflows locally in n8n 2.50.22 with simulated inputs. No messages were sent or appointments booked.

[Interactive portfolio](https://vladyslav-turchynovych-work.przemyslawlesinski.chatgpt.site/) · [Wersja polska](https://vladyslav-turchynovych-work.przemyslawlesinski.chatgpt.site/?lang=pl) · [LinkedIn](https://www.linkedin.com/in/vladyslav-turchynovych-65a797256/)
