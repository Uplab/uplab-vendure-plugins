---
'@uplab/vendure-plugin-change-history': minor
---

Fix the change history page (`/dashboard/change-history`) failing with «Invalid time value» on Vendure 3.8 when no period is selected, which is how it opens. With no period the picker now shows a «Select a period» prompt; picking a preset or a range and clearing it work as before. The «Last month» preset is now the previous calendar month (core's goes 30 days back, which on the 31st gives this month).

**Breaking for Vendure 3.7 dashboards:** the page now uses the period picker of `@vendure-io/ui` 2, which only the Vendure 3.8 dashboard ships, so the `@vendure/dashboard` peer is now `^3.8.0` (new optional peers: `@vendure-io/ui` `^2.0.1`, `date-fns` `^4.0.0`, both installed with `@vendure/dashboard` 3.8). The server plugin still supports Vendure 3.7; on a 3.7 dashboard stay on 0.1.x.
