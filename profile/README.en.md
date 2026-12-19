<a href="https://github.com/notbs-org/.github/tree/main/brand"><img src="https://raw.githubusercontent.com/notbs-org/.github/main/brand/svg/app.svg" width="72" alt="Not Another Business System"></a>

# Not Another Business System

[Deutsch](https://github.com/notbs-org/.github/blob/main/profile/README.md) · [Manifesto](https://github.com/notbs-org/.github/blob/main/MANIFESTO.en.md) · [Vision](https://github.com/notbs-org/.github/blob/main/VISION.en.md)

**We build products. We cut red tape.**

We’re a handful of engineers from Germany’s machine-building industry. We got tired of
lists of lists and meetings to prepare for meetings. We want time to build good machines again.

**Not Another Business System** is the idea behind erp4us.

**Free to use and self-host, including for businesses – never a paid enterprise edition.**

*“Can we ship on Friday if the motors arrive a day late?”*

That question connects sales, purchasing, stock and production. We're building a self-hosted,
open-source ERP for small businesses so the people doing the work can ask it in one place,
check the underlying records and decide what to do next.

[Website](https://erp4us.org/en/) · [Deutsch](https://erp4us.org/) · [Installation](https://erp4us.org/en/docs/install/) · [Demos](https://erp4us.org/en/demos/) · [Roadmap](https://github.com/notbs-org/core/blob/main/ROADMAP.md)

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/search.svg" width="22" height="22" alt=""> Try the workspace

Search for `motor` to find parts by name or number. Open an article to check stock or ask
the AI assistant a follow-up question. You review proposed changes before confirming them.

![Workspace search showing a motor mounting plate and two motors](https://raw.githubusercontent.com/notbs-org/.github/main/profile/search.jpg)

<details>
<summary>See today's work and the article list</summary>

![Daily overview with overdue orders and supplier confirmations](https://raw.githubusercontent.com/notbs-org/.github/main/profile/start.jpg)

![Article list showing available quantities, incoming stock and purchase prices](https://raw.githubusercontent.com/notbs-org/.github/main/profile/products.jpg)

</details>

**Early development.** These screenshots show the [Angular workspace](https://github.com/notbs-org/ui/tree/dc8db3cf91832482e524724079b1e2394b49ec96) running with synthetic NovaMotion data.
Use fictional data for evaluation. Our first goal is to take a small machine builder from quotation
through purchasing and goods receipt to shipment.

## Track orders across departments

Available now in the workspace, with synthetic data.

### <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/board.svg" width="22" height="22" alt=""> Order board

Every open order by stage, from order received through procurement, production and inspection
to shipment. Cards flag missing parts, supply delays and overdue dates, so assembly sees which
orders are waiting and sales sees which promises are at risk.

![Order board with twelve orders in five stages; cards flagged Parts missing, Supply delay and Overdue](https://raw.githubusercontent.com/notbs-org/.github/main/profile/board.jpg)

### <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/history.svg" width="22" height="22" alt=""> Order file with a timeline

Open a card to see the linked quotation and purchase orders, a timeline with the supplier's
revised delivery date, the mail that changed it and its attachment, and what to do next.
The next person can see what changed and why.

![Blocked order file: a purchase order arrives two days after the delivery date, with the timeline and the next step](https://raw.githubusercontent.com/notbs-org/.github/main/profile/order-file.jpg)

[Tell us what you would need on the card](https://github.com/notbs-org/core/discussions).

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/people.svg" width="22" height="22" alt=""> Build with us

| Repository | Content |
|---|---|
| [core](https://github.com/notbs-org/core) | Business services (Rust), architecture, roadmap |
| [ui](https://github.com/notbs-org/ui) | Angular workspace with the assistant |
| [sdk](https://github.com/notbs-org/sdk) | Shared technical Rust libraries |
| [platform](https://github.com/notbs-org/platform) | Installation and operations |

Tell us how your business handles a customer ordering ten units when only six are
in stock. [Join the discussion](https://github.com/notbs-org/core/discussions) or
[contribute](https://github.com/notbs-org/core/blob/main/CONTRIBUTING.md).
