# Research how others solve it

The aim is to see how widely used products solve the same need, and what has become the standard, before drawing anything.

## The brief

Give the sub-agent the need, not a solution: "people need to see and change their billing plan", not "a pricing table with toggles". Ask it to:

- Find 3 to 5 widely used products that solve this need. Good sources are product pages, help-centre articles with screenshots, public pattern galleries (Mobbin, Page Flows) and design write-ups.
- For each product, give its name, how it solves the need (structure, key patterns, states shown) and the URL of the exact page that shows it. Drop a product with no such page.
- Say what most of them share, which is the standard, and where they diverge. Bound every claim to the products reviewed.
- Skip content that needs a login, and return a short report.

Without sub-agents, run the same search yourself. When your harness cannot search the web, tell the user and carry on from conventions and any inspiration they gave. The variant notes then say "convention" instead of naming a product.

## What to do with it

- Before round 1, give the user 3 to 5 bullets (product, one line, link) and one line on what is standard, in the same message as round 1 or just before it.
- These products show what exists, not what works. They feed the variants, but never override the ground sheet: in an existing codebase they shape structure only.
- Each variant note names the product it draws from.
- When a later level raises a question the first search did not cover, such as an empty state or an error recovery, run a new, narrow search before building that round, and give its finding in one line in that round's handover.
