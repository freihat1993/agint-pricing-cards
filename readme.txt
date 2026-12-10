=== Agint Pricing Cards ===
Contributors: mohammed-freihat
Tags: pricing, pricing table, pricing cards, shortcode, plans
Requires at least: 6.0
Tested up to: 6.5
Requires PHP: 7.4
Stable tag: 1.0.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Responsive pricing cards with an admin manager: add/edit/reorder plans, per-card icon toggle, description above the feature list, and a Popular badge. Render anywhere with [agint_pricing_cards].

== Description ==

Responsive pricing cards with an admin manager: add/edit/reorder plans, per-card icon toggle, description above the feature list, and a Popular badge. Render anywhere with [agint_pricing_cards].

Manage plans under the **Pricing Cards** menu in wp-admin:

* Add, edit, reorder (drag, or up/down) and remove plans — no code.
* Per-plan **icon** picked from the Media Library, with a show/hide toggle.
* A **description** line shown above the feature list.
* Features managed one-per-line.
* Currency, price and period text per plan.
* Mark any plan **Popular** to highlight it and show the badge.
* Global accent colour (used for price, bullets, badge, hover border and the button corner) and custom badge text.
* **Grid or Carousel** layout. The carousel is dependency-free (no jQuery/Swiper) with responsive slides-per-view (desktop/tablet/mobile), prev/next arrows, pagination dots, loop, autoplay (configurable speed) and touch/drag swipe.

Shortcodes (interchangeable):

* `[agint_pricing_cards]`
* `[apc_pricing_cards]`

Optional attributes:

* `columns` (1–4, default 3) — cards per row / per view. E.g. `[agint_pricing_cards columns="2"]`.
* `layout` (`grid` or `carousel`) — overrides the saved Display setting for one placement. E.g. `[agint_pricing_cards layout="carousel"]`.

== Changelog ==

= 1.0.2 =
* New: drag plans by their handle to reorder them.
* Fix: the Popular plan now has an accent-colour border, as the admin hint describes.

= 1.0.1 =
* Fix: Save changes was blocked because the browser rejected the default `#` button link. Relative links and anchors are now accepted too.

= 1.0.0 =
* Initial release.
