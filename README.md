# Senior UI/UX Designer Take-Home Test: SportsBet

Thank you for your interest in joining our team! This take-home project is designed to assess your skills in design systems, product thinking, and advanced Figma practices.

This is a **Figma-only test**. There is no coding component. Your goal is to produce a production-ready Figma file that demonstrates your ability to build a scalable system and hand it off to engineers.

**Inspiration**: Look at existing sports betting platforms for examples of functional layouts, fixture grids, and match-level tab navigation.

**Our Brand**: Adapt your design to our brand values:

* **Trustworthy & Clear**: Users must be able to read odds and data without confusion.
* **Fast & Performant**: The UI should feel responsive and data-focused.
* **Professional**: Use greens for positive actions (e.g., favorites, rising odds) and reds for risks, with a clean, neutral base.

## Task Overview

The project is broken into two phases, all to be completed within a single Figma file.

### Phase 1: The Foundation (Design System)

On a dedicated page in your Figma file named "Design System", create the foundations for the SportsBet app. We want to see your ability to think systematically.

* **Design Tokens**:
    * **Colors**: Define a clear, accessible color palette (e.g., Primary, Secondary, Danger, Success, and a 5-step Neutral gray scale).
    * **Typography**: Define a responsive and semantic type scale (e.g., H1, H2, Body, Caption).
    * **Spacing**: Define a semantic 8pt-based spacing system (e.g., `space-xs: 4px`, `space-s: 8px`, `space-m: 16px`).
    * **Effects**: Define tokens for `border-radius` and `box-shadow`.
    * *(Bonus)*: Use Figma's "Variables" feature to set up these tokens.

* **Components**:
    * Create a set of reusable **master components** built using your tokens.
    * **Atoms**: Design core elements like `Button`, `Input (Search)`, `Badge/Tag`, `Tab`, and `Icon Wrappers`.
    * **Molecules**: Design composite components like `Fixture Card` (for the listings page), `Header`, and `Site Navigation`.
    * **Advanced Practices**:
        * All components **must** use **Auto-Layout**.
        * Key components (like `Button` or `Fixture Card`) **must** include **Variants** for different states (e.g., `default`, `hover`, `focus`, `disabled`, `primary`, `secondary`).
        * Use component properties (booleans, instance swaps) where appropriate.

* **Documentation**:
    * Organize your components on the "Design System" page with clear labels.
    * Showcase the different variants for each component. This page should be clear enough for a developer to understand your system at a glance.

### Phase 2: The Application (Product Design & Prototyping)

On separate pages in your Figma file, use the components from your Design System to build the following product screens.

1.  **Fixtures Page (Homepage)**:
    * **Content**: A grid or list of upcoming matches (showing teams, time, league, etc.).
    * **Controls**: Must include a search bar and filters (e.g., filter by league, sport).
    * **Responsiveness**: This is critical. Design **two responsive breakpoints** (Mobile and Desktop) for this page. The layouts **must** be built with auto-layout to demonstrate how they reflow.

2.  **Fixture Details Page**:
    * **Content**: A detailed view for a *single* match.
    * **Navigation**: Must include tabs (e.g., **Overview**, **Odds**, **Stats**, **Lineups**).
    * **Data**: Show betting markets (e.g., Win/Draw/Win odds) and a prominent note on responsible gambling.
    * Design this page for at least one breakpoint (e.g., Desktop).

3.  **Interactive Prototype**:
    * Connect your screens to create a simple, clickable prototype.
    * The prototype must demonstrate this user flow:
        1.  User lands on the **Fixtures Page**.
        2.  User clicks a **match** from the list.
        3.  User is taken to the **Fixture Details Page** for that match.
        4.  User can click between the **Overview**, **Odds**, and **Stats** tabs.

## What We're Looking For

We will be assessing your submission based on the following criteria:

* **Design System Architecture**: Is your Figma file well-organized? Are your tokens and components scalable, reusable, and built with best practices (variants, auto-layout)?
* **Product & UX Thinking**: How did you handle the data density? Are the user flows intuitive? Is the information hierarchy clear and logical?
* **Visual Design & Polish**: Does the design look professional and align with the "trustworthy" and "data-focused" brand values? Is your use of typography, color, and spacing consistent?
* **Advanced Figma Craftsmanship**: How well did you implement responsive layouts using auto-layout? Is your prototyping effective? Is your file clean and easy for an engineer to inspect?

## How to Submit

Please reply to our email with:

1.  A **public link** to your Figma design file.
    * Please ensure sharing permissions are set to **"Anyone with the link can view"**.
2.  (Optional) A few sentences explaining any major design decisions you made or trade-offs you considered.

Good luck! We are excited to see your work.
