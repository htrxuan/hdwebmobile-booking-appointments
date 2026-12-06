=== HDWebmobile Booking & Appointments ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: booking, appointments, reservation, schedule, bookable services
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Sell bookable services, consultations, and time-slot appointments directly in WooCommerce with server-side availability and HPOS support.

== Description ==

HDWebmobile Booking & Appointments turns any simple WooCommerce product into a bookable service. Customers pick an available date and time slot on the product page; the booking is confirmed the moment their order completes, and they can view or cancel it later under My Account.

= Key Features =
* Turn any simple product into a bookable service from its own Product Data > Booking tab
* Configurable available days, time slots, lead time, and how many days ahead to offer
* Per-slot capacity -- a slot stops being offered once it's full
* Booking is confirmed automatically when the order is marked Completed
* A "Bookings" tab under My Account to view and cancel upcoming bookings
* If a slot fills up between add-to-cart and checkout, the order still completes normally and the admin is emailed to help reschedule -- no booking is ever double-booked

= Technical & Security Highlights =
* **Bookings belong to the customer who paid.** A booking is linked to the customer of the order when it is completed, and that link never changes afterwards.
* **Customers see only their own bookings.** The My Account list and cancel action only ever show the logged-in customer's bookings.
* **No overbooking.** Slot capacity is enforced by the database, so two customers can never take the last place at the same time.
* **Passwords untouched.** The plugin never changes WordPress accounts or passwords.
* **Block and classic Checkout.** The booking travels with the cart item and is saved to the order on both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Simple products only in this version -- no variable-product support
* No staff/resource assignment -- a slot's capacity is a single shared number, not per-staff-member
* No calendar sync (Google Calendar, iCal, etc.) in this version

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-booking-appointments/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-booking-appointments/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-booking-appointments` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit a simple product, open its new "Booking" tab under Product Data, and configure availability.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The booking travels with the cart item and is saved to the order on both the block-based and the classic Checkout.

= Will it work with my theme? =
The date and time picker is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Configure a bookable product =
On a simple product's "Booking" tab, check "Bookable service", set available days, time slots (one per line), lead time, and capacity per slot.

= 2. Customer books =
On the product page, the customer picks a date and time slot before adding to cart -- exactly like any other WooCommerce purchase.

= 3. Booking confirmed =
Once the order is marked Completed, the booking is confirmed and appears under the customer's My Account > Bookings, where they can cancel it if needed.

== Screenshots ==

1. The "Booking" tab on a product, with availability and capacity settings.
2. The date/time picker on a product page.
3. The Bookings list under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: per-product availability and capacity, atomic slot claiming on order completion, "Bookings" My Account tab with cancellation, shortage handling with admin notification.
