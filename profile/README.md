<p align="center"><img src="images/cover.webp" alt="Pai: portfolio dashboard on desktop and phone" width="100%"></p>

**Pai** is a portfolio tracker for investors in Ukraine. It answers the question a broker statement does not: how much did I really earn after taxes, the exchange rate and inflation?

> **Status:** working MVP, presented in December 2026. Release 1.0 is in progress. The source code is private; we are happy to walk through it in an interview.

## Why it exists

A broker shows profit in dollars. A person in Ukraine pays tax in hryvnias at the National Bank rate, and inflation takes its share too. Pai puts stocks, ETFs, government bonds and deposits in one place and shows three returns side by side: **on paper**, **after tax** and **after tax and inflation**.

## What it does

<table>
<tr>
<td width="50%"><img src="images/import.webp" alt="Import preview with errors and warnings"><br><b>Import of broker statements.</b> Interactive Brokers CSV or XLSX is parsed in the browser. Every row is checked before saving, and importing the same file again adds no duplicates.</td>
<td width="50%"><img src="images/asset.webp" alt="Asset page with a price chart and three returns"><br><b>Three returns for every asset.</b> FIFO cost in hryvnias at official rates, dividends with foreign tax, tax-free government bonds. The assumptions behind the numbers are one click away.</td>
</tr>
<tr>
<td width="50%"><img src="images/calendar.webp" alt="Calendar of government bond payments"><br><b>Bond calendar.</b> Coupons and redemptions of Ukrainian government bonds, from the National Bank schedule.</td>
<td width="50%"><img src="images/mobile.webp" alt="Pai on a phone"><br><b>Built for the phone too.</b> The same portfolio, prices and price alerts on a small screen.</td>
</tr>
</table>

<sub>Real screens of the application with made-up data. The interface is in Ukrainian.</sub>

## How it works

```mermaid
flowchart LR
    U([Browser]) --> FE[Frontend<br/>React, TypeScript]
    FE -->|REST + JWT| GW[API gateway<br/>KrakenD]
    AU[Auth0] -.->|public keys| GW
    GW --> CORE[Core API<br/>C#, .NET 10]
    GW --> MD[Market Data<br/>Go]
    GW --> NT[Notifications<br/>Go]
    CORE -->|gRPC| MD
    CORE -->|events| MQ{{RabbitMQ}} --> MD
    NT -->|prices| MD
    CORE & MD & NT --> PG[(PostgreSQL)]
    MD --> RD[(Redis)]
    MD --> EXT[National Bank of Ukraine<br/>Twelve Data]
```

| Service | Responsibility | Built with |
|---|---|---|
| **Core API** | Portfolios, transactions, returns and taxes | C#, .NET 10, PostgreSQL |
| **Market Data** | Prices, NBU rates, inflation, bond schedules | Go, gRPC, PostgreSQL, Redis |
| **Notifications** | Price alerts | Go, PostgreSQL |
| **Gateway** | One entry point, token checks, routing | KrakenD, Auth0 |
| **Frontend** | Web application for desktop and phone | React, TypeScript, Tailwind CSS |
| **Infrastructure** | Environments, deployment, backups, monitoring | Docker Compose, GitHub Actions |

### Decisions that shaped it

| Decision | Advantage |
|---|---|
| **The calculation engine depends on nothing.** It is a separate library with no packages. The database, exchange rates and bond schedules are interfaces it asks for. | Tax rules are tested with plain data, without a server. The same code answers "what was my portfolio worth on 14 March?" |
| **One contract, two protocols.** Market Data is described once in protobuf. | gRPC between services and REST for the browser come from the same file and cannot drift apart |
| **New assets announce themselves.** Core publishes an event after a trade is saved; Market Data starts to follow the price and loads its history. | Adding a trade never waits for a price provider. Core does not know who listens |
| **Every number is backed by data.** Core calculates a value only from a real price and an official exchange rate for the exact day. | People can trust the result: the engine never fills a gap in prices or rates with a guess |

## Problems we enjoyed solving

### You can earn $0 and still owe tax

Income is converted at the exchange rate of the sale, the cost at the rate of each purchase. So the engine keeps every purchase as its own lot with its own rate, splits lots on partial sales, and counts inflation from the date of each one.

```text
buy   1 share × $100 × 41.00 = 4 100 UAH
sell  1 share × $100 × 42.00 = 4 200 UAH
profit in dollars: 0          taxable profit: 100 UAH
```

### The law does not answer every question

Which date sets the rate? Which shares are sold first? Where the tax code is silent, the answer is a parameter, not an `if`. The default never understates the tax, and the API returns the list of assumptions with every number, so the interface can show them. Taxes are never stored as final numbers: when a rule is clarified, the whole history is recalculated from the journal of transactions.

### An alert fires once, even if two checks run at the same time

No distributed lock and no "already sent?" check. Switching the rule off and creating the notification is one atomic statement in the database, so the second check finds nothing left to do.

### 800 price requests a day for everyone

That is the quota of our price provider. Background jobs share one budget and pause together when the provider says stop. Alert checks use a token bucket, and the instrument that has waited longest goes first. If the provider is down, users see the last known price marked as old, and alerts never fire on it.

### The same statement can be imported ten times

The file is parsed in the browser and never uploaded. Each operation gets an ID from a SHA-256 of its content, so it does not depend on the order of rows, and two identical trades in one file still count as two. The server takes a batch of up to 500 operations as all or nothing and skips the ones it already has.

### Releases that roll back on their own

Staging runs an exact commit, never "latest". A deploy waits until the service is healthy, runs a smoke test through the gateway, and returns to the previous version by itself if a check does not pass.

<sub>Behind this: 500+ automated tests, architecture decision records, and a CI check that rejects breaking changes of the protobuf contracts.</sub>

## Team

Student team of Taras Shevchenko National University of Kyiv.

| Who | Role |
|---|---|
| [@yanferens](https://github.com/yanferens) | Team lead, Go developer: architecture, API gateway, Go services |
| [@Maks11100f](https://github.com/Maks11100f) | .NET developer: Core API, tax and return calculations |
| [@daibog9](https://github.com/daibog9) | .NET developer: Core API, tax and return calculations |
| [@XYevhenX](https://github.com/XYevhenX) | Go developer: Market Data |
| [@myrtillum25](https://github.com/myrtillum25) | Go developer: Market Data |
| [@xxieuss](https://github.com/xxieuss) | DevOps engineer and frontend developer: CI/CD, environments, monitoring, web application |
| [@dasha2020](https://github.com/dasha2020) | Frontend developer |
| [@julevitina](https://github.com/julevitina) | UI/UX designer |

<sub>Pai does not give investment or tax advice.</sub>
