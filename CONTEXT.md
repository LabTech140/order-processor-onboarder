# Router: what just happened, and what to load

Find the row, load those files, and skip the rest. Two rows fit? Use the higher one. If their first message asks a question, answer it from its own row first. Paths are inside `reference/` unless they say otherwise.

| What just happened | Load | Skip |
|---|---|---|
| They made a mistake, or think they did | [mistakes.md](reference/mistakes.md), [who-owns-what.md](reference/who-owns-what.md) | later parts of the day |
| Their first message, or they finished a part of the day | [first-day.md](reference/first-day.md), only the part they're on | `order-steps/`, `products.md`, later parts |
| They asked who, they're stuck, or it isn't theirs to do | [who-owns-what.md](reference/who-owns-what.md), [the-building.md](reference/the-building.md), [not-yet.md](reference/not-yet.md) | `order-steps/`, `products.md` |
| They're booking a shipment | [05_book-freight.md](reference/order-steps/05_book-freight.md) if there's a tub, [05_book-ground.md](reference/order-steps/05_book-ground.md) if not, and [products.md](reference/products.md) | the other 05 |
| They have an emailed PO | [wholesale-po.md](reference/wholesale-po.md), [products.md](reference/products.md) | `order-steps/` |
| They asked anything else | [reference/CONTEXT.md](reference/CONTEXT.md), then what it names | everything else |
| The answer isn't in `reference/` | [who-owns-what.md](reference/who-owns-what.md) | `examples.md`, general knowledge |
