# YuShin Watch Public Brief

## One-line Positioning

YuShin Watch is a private AI-assisted cockpit for finding luxury watch resale opportunities before they are obvious.

## The Idea

The project asks a simple question:

**Can a personal agent watch the watch market continuously and surface only the listings worth a serious human look?**

The system is built around a human-in-the-loop workflow. It monitors, compares, explains, and alerts. The operator still decides.

## Technology

| Layer | Role |
| --- | --- |
| Marketplace monitors | Track active and sold listings across resale sources. |
| Price engine | Compares buy-now prices against sold-price baselines and fair-value estimates. |
| Reference extractor | Normalizes listing titles toward exact references such as model numbers and family names. |
| Catalog layer | Adds known retail price, model traits, fake-risk notes, and official references. |
| Vision analysis | Uses listing photos to catch non-watch items, weak condition, incomplete sets, and suspicious evidence. |
| Telegram operations | Pushes high-value candidates and status updates to the operator. |
| Web dashboard | Shows alerts, trends, stats, watch information, and the system guide. |

## Principle

The system is not an auto-buyer. It is a deal-intelligence assistant.

It tries to answer:

- Is the listing actually the model it claims to be?
- Is the price attractive against recent market evidence?
- Is the margin large enough after realistic resale assumptions?
- Does the image evidence support the recommendation?
- Should a human review this now?

## Modal-level Proof Points

| Live modal | What it shows | Why it matters |
| --- | --- | --- |
| Recommendation thesis | Buy-now price, fair-value reference, margin, ref mismatch handling, condition, authenticity, photos, comparison links, and the selling-strategy entry point. | A buyer can understand why a listing is worth review before opening the marketplace. |
| Model / reference intelligence | Sold samples, median value, catalog context, counterfeit-risk notes, representative refs, residual signal, and recent alerts. | The monitor behaves like a watch research cockpit, not a keyword scraper. |
| Fair-value calculation | The sample set and IQR-style valuation logic behind the fair-value estimate. | The recommendation is backed by inspectable market evidence instead of a black-box score. |

## Public Dashboard Links

- [Dashboard](https://yushin.watch)
- [Trends](https://yushin.watch/#trends)
- [Stats](https://yushin.watch/#stats)
- [Watch Info](https://yushin.watch/#watchinfo)
- [Guide](https://yushin.watch/#guide)

## What The Showcase Proves

- The system is already more than a crawler.
- It has a real operator dashboard.
- It tracks model-level market evidence.
- It separates monitoring from final purchase judgment.
- It can become a private authenticated product without exposing source code or private data.

## What Is Not Public

- crawler source code
- marketplace credentials
- private prompts
- runtime database
- logs
- private scoring rules
- deployment hostnames
- operator-only workflows

## Contact

For architecture questions, collaboration, or future beta interest:

**[juwon1405.jp@gmail.com](mailto:juwon1405.jp@gmail.com)**

Nothing in this brief is financial advice or a resale-profit guarantee.
