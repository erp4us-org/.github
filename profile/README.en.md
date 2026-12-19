<a href="https://github.com/notbs-org/.github/tree/main/brand"><img src="https://raw.githubusercontent.com/notbs-org/.github/main/brand/svg/app.svg" width="72" alt="Not Another Business System"></a>

# Not Another Business System

[Deutsch](https://github.com/notbs-org/.github/blob/main/profile/README.md) · [Manifesto](https://github.com/notbs-org/.github/blob/main/MANIFESTO.en.md) · [Vision](https://github.com/notbs-org/.github/blob/main/VISION.en.md)

**We build products. We cut red tape.**

We’re a handful of engineers from Germany’s machine-building industry. We got tired of
lists of lists and meetings to prepare for meetings. We want time to build good machines again.

**Not Another Business System** is an open-source ERP built by a community with roots in Germany’s machine-building industry.
It’s for small and medium-sized businesses, from local workshops to custom machine builders and manufacturing companies.
You decide where it runs, how you adapt it and who owns your data.

**Free. Forever. Including for commercial use.**

[Website](https://notbs.org/en/) · [Installation](https://notbs.org/en/docs/install/) · [Demos](https://notbs.org/en/demos/) · [Roadmap](https://github.com/notbs-org/core/blob/main/ROADMAP.md)

## Can we ship on Friday if the motor arrives a day late?

The answer depends on purchasing, the warehouse and sales. In a small business, one
person often handles several of those jobs. We want everyone to be able to open the
same order and see what’s missing, who promised what and what to do next.

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/search.svg" width="22" height="22" alt=""> Try the workspace

Search for `motor` in the [live demo](https://demo.notbs.org/) to find parts by name
or number. Open an article to check stock or ask the AI assistant a follow-up question.
You review proposed changes before confirming them.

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

[Tell us what you would need on the card](https://github.com/orgs/notbs-org/discussions).

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/people.svg" width="22" height="22" alt=""> Build with us

| Repository | Content |
|---|---|
| [core](https://github.com/notbs-org/core) | Business services (Rust), architecture, roadmap |
| [ui](https://github.com/notbs-org/ui) | Angular workspace with the assistant |
| [sdk](https://github.com/notbs-org/sdk) | Shared technical Rust libraries |
| [platform](https://github.com/notbs-org/platform) | Installation and operations |

Tell us how your business handles a customer ordering ten units when only six are
in stock. [Join the discussion](https://github.com/orgs/notbs-org/discussions) or
[contribute](https://github.com/notbs-org/core/blob/main/CONTRIBUTING.md).

You can also support our work through [GitHub Sponsors](https://github.com/sponsors/notbs-org).
