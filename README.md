# YuShin Watch Showcase

**A private AI-assisted luxury watch opportunity monitor, shown publicly through live dashboard captures.**

YuShin Watch is my personal market-intelligence project for luxury watch resale research. It watches sold-price baselines, active listings, model references, catalog data, and image evidence so a human operator can find interesting opportunities faster.

The real monitor is private. This repository is the public showcase: live dashboard captures, product concept, architecture notes, dashboard links, and enough detail to make people curious without exposing the source.

> No crawler source code, marketplace credentials, prompts, runtime database, logs, private scoring rules, or deployment files are included here.

[Open the live dashboard](https://yushin.watch) · [Read the public brief](PROMO_REPORT.md) · [Contact](mailto:juwon1405.jp@gmail.com)

![YuShin Watch live dashboard](assets/live-dashboard.png)

## Why It Is Interesting

Watch resale is fast, visual, and detail-heavy. A listing can look cheap because it is a real opportunity, or because the reference is wrong, the condition is poor, the watch is incomplete, or the market baseline is noisy.

YuShin Watch is built as an operator cockpit:

- monitor the market continuously
- compare active listings against sold-price evidence
- extract exact references where possible
- use catalog context and image checks
- explain why an alert is worth a look
- keep the final purchase decision human-controlled

## Live Dashboard Tabs

| Tab | Live Link | What You Can Inspect |
| --- | --- | --- |
| Dashboard | [yushin.watch](https://yushin.watch) | Samples, alerts, monitored models, extracted refs, catalog match rate, live timeline, and alert history. |
| Trends | [#trends](https://yushin.watch/#trends) | Hot models, residual-value signals, external watch media, brand references, and Japanese market links. |
| Stats | [#stats](https://yushin.watch/#stats) | Source mix, verdict distribution, catalog coverage, model samples, margin trends, and ref rankings. |
| Watch Info | [#watchinfo](https://yushin.watch/#watchinfo) | A watch encyclopedia view for model families, references, specs, and context. |
| Guide | [#guide](https://yushin.watch/#guide) | Architecture, data sources, strategy, vision analysis, price engine, database, dashboard, and Telegram flow. |

## How It Works

The system combines market evidence and AI-assisted inspection.

- **Sold-price baseline:** historical auction and marketplace evidence forms a fair-value reference.
- **Active listing scan:** candidate listings are checked against margin and model criteria.
- **Reference extraction:** titles and metadata are normalized toward exact model references.
- **Catalog matching:** known model families, retail prices, specs, and reference notes enrich scoring.
- **Vision review:** image evidence helps filter non-watch listings, suspicious condition, and quality gaps.
- **Human-in-the-loop decision:** the system recommends and explains; it does not auto-buy.

## Benefits

- Spots candidate deals before manual browsing would.
- Reduces noise from mismatched references and weak listings.
- Keeps model-level learning visible instead of burying it in a crawler log.
- Gives Telegram and dashboard surfaces for fast review.
- Can evolve into an authenticated subscription service with private watchlists and account-specific recommendations.

## Live Preview Screens

### Dashboard

![Dashboard](assets/live-dashboard.png)

### Trends

![Trends](assets/live-trends.png)

### Stats

![Stats](assets/live-stats.png)

### Watch Info

![Watch info](assets/live-watch-info.png)

### Guide

![Guide](assets/live-guide.png)

## Deep-dive Modal Previews

These captures are taken from the live dashboard and show the decision surface behind the top-level cards.

### Recommendation & Resale Thesis

![Recommendation thesis modal](assets/modal-recommendation-thesis.png)

One recommendation view combines buy-now price, fair-value reference, estimated margin, reference-mismatch handling, condition grade, authenticity score, listing photos, external comparison links, and the selling-strategy entry point.

### Model / Reference Intelligence

![Model reference modal](assets/modal-model-reference.png)

The model view turns a brand or reference into research context: sold samples, fair-value median, catalog notes, counterfeit-risk hints, representative references, residual signal, and recent alert history.

### Fair-value Calculation

![Fair-value modal](assets/modal-fair-value.png)

The valuation modal explains why the system considers a listing underpriced. It is designed to reduce blind trust in a single margin number and make the evidence inspectable.

## Future Direction

If the private monitor proves useful over a longer verified runway, the likely product direction is an authenticated service:

- private watchlists per user
- configurable margin thresholds
- account-specific recommendation feeds
- Telegram and dashboard delivery
- no shared marketplace credentials
- no exposure of private monitoring data

## Interested?

If you collect watches, resell watches, build market-intelligence systems, or just want to know how this was built, email **[juwon1405.jp@gmail.com](mailto:juwon1405.jp@gmail.com)**.

This is not financial advice, a purchase recommendation, or a resale-profit guarantee.
