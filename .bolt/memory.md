# Project memory

## Product intent & audience

- Project is a product page for a gaming t-shirt «Футболка игровая 2K Sport Ultra».
- Includes a customization/print-application panel (панель нанесения), suggesting merch customization for gamers.

## Brand personality & voice

- Russian-language interface and product naming; sporty gaming vibe («2K Sport Ultra»).

## Visual design & UX direction

- Single static HTML page (no framework) serving as the product detail view.
- Emphasis on the customization panel as a key interactive element.

## Decisions, constraints & rationale

- Project was originally plain HTML without `package.json`; added `package.json` with a simple local static server so the Bolt preview can run.
- Rationale: preview requires a runnable project; static server suffices for a single-page product view.

## Open questions & assumptions

- Assumed the customization panel is core functionality; scope of its interactivity (image upload, text, colors) not yet confirmed.
- No backend yet; unclear if product data or orders need persistence.