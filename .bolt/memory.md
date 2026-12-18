# Project memory

## Product intent & audience

- Product page for a gaming t-shirt «Футболка игровая 2K Sport Ultra» with a customization/print-application panel (панель нанесения) for gamers.
- Customization supports player entries (Игрок 1, Игрок 2, …) with editable name fields (max 20 characters) and priced options: Фамилия/команда (290 ₽), Большой номер (190 ₽), Малый номер (150 ₽).
- Customized items are added to cart with specified parameters; confirmation dialog reflects edited player names.

## Brand personality & voice

- Russian-language interface and product naming; sporty gaming vibe («2K Sport Ultra»).
- Legal/commercial notices presented in a friendly but clear tone.

## Visual design & UX direction

- Single static HTML page (no framework) as the product detail view; customization panel is the key interactive element.
- Prices are shown as separate badge/plates (плашки) under the option name, not in parentheses next to the name.
- Disclaimer under «Добавить в корзину» is left-aligned.
- Warning «товары с нанесением не подлежат возврату и требуют предоплаты» is displayed with a background plate (подложка) under the text.
- Duplicate player-form markup exists for saved vs. new players — both must be kept in sync when changing form behavior.

## Decisions, constraints & rationale

- Added `package.json` with a simple local static server so Bolt preview can run (originally plain HTML).
- Prices moved from parentheses into standalone price badges under option names — per user request for cleaner labels.
- Player name fields editable, limited to 20 characters.

## Open questions & assumptions

- Assumed the customization panel is core functionality; full interactivity scope (image upload, text, colors) not yet confirmed.
- No backend yet; unclear if product data or orders need persistence.
- Price values are currently hardcoded in markup; source of truth for pricing not defined.