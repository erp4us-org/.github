<img src="https://raw.githubusercontent.com/erp4us-org/erp4us-ui/main/public/brand/symbol.svg" width="54" alt="">

# erp4us

**ERP by everyone, for everyone.**

*“Can we ship on Friday if the motors arrive a day late?”*

That question connects sales, purchasing, stock and production. We're building a self-hosted,
open-source ERP for small businesses so the people doing the work can ask it in one place,
check the underlying records and decide what to do next.

[Website](https://erp4us.org/) · [Deutsch](https://erp4us.org/de/) · [Installation](https://erp4us.org/docs/install/) · [Demos](https://erp4us.org/demos/) · [Roadmap](https://github.com/erp4us-org/erp4us/blob/main/ROADMAP.md)

## <img src="https://raw.githubusercontent.com/erp4us-org/.github/main/profile/search.svg" width="22" height="22" alt=""> Try the workspace

Search for `motor` to find parts by name or number. Open an article to check stock or ask
the AI assistant a follow-up question. You review proposed changes before confirming them.

![Workspace search showing a motor mounting plate and two motors](https://raw.githubusercontent.com/erp4us-org/.github/main/profile/search.jpg)

<details>
<summary>See today's work and the article list</summary>

![Daily overview with overdue orders and supplier confirmations](https://raw.githubusercontent.com/erp4us-org/.github/main/profile/start.jpg)

![Article list showing available quantities, incoming stock and purchase prices](https://raw.githubusercontent.com/erp4us-org/.github/main/profile/products.jpg)

</details>

**Early development.** These screenshots show the [Angular workspace](https://github.com/erp4us-org/erp4us-ui/tree/250a3e2c5f2af6cad41e419da93476f89187fe76) running with synthetic NovaMotion data.
Use fictional data for evaluation. Our first goal is to take a small machine builder from quotation
through purchasing and goods receipt to shipment.

## A design idea for tracking orders

### <img src="https://raw.githubusercontent.com/erp4us-org/.github/main/profile/board.svg" width="22" height="22" alt=""> One Kanban board across departments

Imagine moving from the morning overview to a board of open orders. An order is waiting
for motors. Its card shows the promised ship date, the missing parts and who is following up.

### <img src="https://raw.githubusercontent.com/erp4us-org/.github/main/profile/history.svg" width="22" height="22" alt=""> One order file with a timeline

Open the card to see the supplier's revised delivery date alongside the purchase order,
the email that changed the plan and the decision to reschedule assembly. The next person
can see what changed and why.

Both views are concepts. [Tell us what you would need on the card](https://github.com/erp4us-org/erp4us/discussions).

## <img src="https://raw.githubusercontent.com/erp4us-org/.github/main/profile/people.svg" width="22" height="22" alt=""> Build with us

erp4us is free to use and self-host, including for businesses. There will never be a paid
enterprise edition.

| Repository | Content |
|---|---|
| [erp4us](https://github.com/erp4us-org/erp4us) | Business services (Rust), architecture, roadmap |
| [erp4us-ui](https://github.com/erp4us-org/erp4us-ui) | Angular workspace with the assistant |
| [erp4us-sdk](https://github.com/erp4us-org/erp4us-sdk) | Shared technical Rust libraries |
| [erp4us-platform](https://github.com/erp4us-org/erp4us-platform) | Installation and operations |

Tell us how your business handles a customer ordering ten units when only six are
in stock. [Join the discussion](https://github.com/erp4us-org/erp4us/discussions) or
[contribute](https://github.com/erp4us-org/erp4us/blob/main/CONTRIBUTING.md).
