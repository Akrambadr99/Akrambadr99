# Akram Badr

**Frontend Engineer | React & TypeScript | UI/UX, Design Systems, Accessibility & AI-Generated Interface Evaluation.**

I design and build interfaces for people managing work across queues, boards and approvals. My work on two shipped client applications is confidential. These independent projects use sample data. I used AI assistance for the latest portfolio refinements and browser checks.

## Taskora · Moving work across a board

<p><img src="portfolio/Taskora-1360.png" width="74%" alt="Atlas Ops board with issues grouped by stage"> <img src="portfolio/Taskora-390.png" width="22%" alt="Mobile view with focus on the moved issue and confirmation below"></p>

I built drag controls for moving issues. The keyboard alternative restores focus after a move. For dense lists, I reduced cell padding from 16 to 8 px and kept the type at 14 px. The production entry bundle measured 97.14 KiB gzipped.

[Open the board](https://akrambadr99.github.io/Taskora/board/) · [Source](https://github.com/Akrambadr99/Taskora)

## MaintainOps · Scanning work orders

<p><img src="portfolio/maintainops-1360.png" width="74%" alt="Work orders with search, status filters and separate priority labels"> <img src="portfolio/maintainops-390.png" width="22%" alt="Compact work order filters above the mobile table"></p>

I separated priority from status with explicit labels and color. Shared form controls preserve the work order title during a failed lookup, so a technician can retry without starting over.

[Source and local setup](https://github.com/Akrambadr99/maintainops) · Requires a local API

## Four decisions in operational dashboards

Each dashboard card now opens its own record category. On narrow screens a labeled selector replaces the sidebar. The URL preserves the category through refresh and browser navigation.

| Project and source | Interaction to try | Preview |
| --- | --- | --- |
| [PortFlow](https://github.com/Akrambadr99/PortFlow) | [Filter the berth queue](https://akrambadr99.github.io/PortFlow/). The total selection stays visible even when selected rows disappear. | [Desktop](portfolio/PortFlow-1360.png) · [Mobile](portfolio/PortFlow-390.png) |
| [CareRoster](https://github.com/Akrambadr99/CareRoster) | [Search ward shifts](https://akrambadr99.github.io/CareRoster/). Zero matches and an empty clinical queue mean different things. | [Desktop](portfolio/CareRoster-1360.png) · [Mobile](portfolio/CareRoster-390.png) |
| [CoralPoint](https://github.com/Akrambadr99/CoralPoint) | [Open LedgerSpring](https://akrambadr99.github.io/CoralPoint/). Change roles to see who can request, approve or release funding. | [Desktop](portfolio/CoralPoint-1360.png) · [Mobile](portfolio/CoralPoint-390.png) |
| [FactoryOS](https://github.com/Akrambadr99/FactoryOS) | [Inspect order recovery](https://akrambadr99.github.io/FactoryOS/). Separate blocked orders from those ready to retry. | [Desktop](portfolio/FactoryOS-1360.png) · [Mobile](portfolio/FactoryOS-390.png) |

I checked the board, work orders and both the overview and record screens in four dashboards at 390, 820 and 1360 px. After contrast and ARIA fixes, axe-core reported zero violations across those 30 samples. Screen reader testing remains open.

## How I evaluate AI-generated interfaces

[Compare two mobile booking forms](portfolio/review.md). Both lost the connection. Only one kept the order at two seats for $48.

[LinkedIn](https://www.linkedin.com/in/akram-badr-665036248/)
