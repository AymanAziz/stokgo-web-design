---
name: stokgo-web-design
description: Apply the approved StokGo 2.0 web design to a new website, portal or dashboard. Use when the user asks for the StokGo look, their saved white-and-glass web style, or invokes this skill.
---

## Match the approved design

Inspect [the desktop dashboard](references/desktop.png) and [the mobile item list](references/mobile.png) before choosing the layout. Open [the working example](assets/example.html) to see how a different product inherits the style. Its [CSS](assets/stokgo.css) and fonts are portable. In an existing application, map these tokens to its components and keep selectors scoped.

- Start with a pure white canvas. Use deep leaf green for headings and selected navigation, golden yellow for the main action, and quiet green-grey rules to separate records. Status needs a written label as well as a colour. Follow the target project's explicit branding and use its own names, logo and photography.
- Use Manrope for headings and controls and DM Sans for dense data. Align numeric columns and use tabular figures. Keep the largest type for the page title or the one number that drives a decision.
- Use glass on floating navigation. Show content through a translucent fill with blur and a fine reflective edge. Leave enough space at the end of the page for the last action to clear the dock and the device safe area. Use solid white for forms, tables and dialogs.
- Make primary buttons flat. Give the sign-in button a solid gold fill and dark text. Change the fill on hover and press. Keep the button stationary and its keyboard focus ring visible.
- At **767 px and below**, render each interactive table record as a labelled item. Retain identity, values, totals, sort, search, pagination and actions. Give buttons and editable fields at least **44 × 44 px** of hit area. This includes receipts, import previews and drilldown dialogs. Keep desktop and print views tabular. See the markup and CSS in the example for a row with a full-width action.
- Keep copy tied to an action, value or decision. Give an image meaningful alt text. Use the approved sign-in composition with an uncaptioned photograph where the project calls for login.

## Choose patterns that fit the requested website

- **Sign-in.** [Login reference](references/login.png). Put the form first on phones. On desktop, place it beside a real photograph with the logo and language switch above. Demo accounts and a language switch belong to projects that ask for them.
- **Reporting.** [Dashboard reference](references/desktop.png). Lead with one prominent metric, then supporting comparisons. A selected metric or chart point should reveal the contributing records and arithmetic. Show the selected reporting period and distinguish missing records from zero.
- **Operational lists.** [Selection and detail reference](references/inventory-order.png). Start with a full-width ledger. When a user selects the first item, open the related action panel on the right or beneath the list on phones. Keep edits while filtering. Close the panel after the last selection is removed.
- **Navigation.** In a multi-module application, provide a direct tap for the module and a separate submenu control. Where hover or long press opens a menu, also support keyboard activation and Escape. Choose the modules and labels from the new project.
- **Public sites.** Carry over the type, palette, flat controls, white space and photography. Let the site's primary visitor action determine the layout.

Verify the requested flow in a browser at desktop and phone widths. Check a long label, empty or missing data, focus visibility and the bottom-most action. For mobile-only changes, compare desktop before and after. Use the project's real content to judge density and legibility.
