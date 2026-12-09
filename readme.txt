=== Paid Memberships Pro - Address For Free Levels Add On ===
Contributors: strangerstudios
Tags: pmpro, paid memberships pro, ecommerce
Requires at least: 5
Tested up to: 7.2
Stable tag: 0.6.5

Capture name and address at checkout for free levels or when your gateway does not collect a billing address.

== Description ==

Capture name and address at checkout for free levels or when your gateway does not collect a billing address.

The address fields are also shown and required on paid checkouts when your gateway doesn't collect a billing address itself (for example, an offsite gateway like PayPal, or Stripe with billing address fields turned off).

== Installation ==

1. Upload the `pmpro-address-for-free-levels` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the issues section of GitHub and we'll fix it as soon as we can. Thanks for helping. https://github.com/strangerstudios/pmpro-address-for-free-levels/issues

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at https://www.paidmembershipspro.com for more documentation and our support forums.

Please Note: This plugin is meant as a temporary solution. Most updates and fixes will be reserved for when this functionality is built into Paid Memberships Pro. We may not fix the pmpro-addon-packages plugin itself unless it is critical.

== Changelog ==
= 0.6.5 - 2026-12-09 =
* BUG FIX: Fixed the "Address" heading not replacing "Billing Address" on free-level checkouts with PMPro 3.8.1+. #29 (@dparker1005)

= 0.6.4 - 2026-09-29 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #28 (@dparker1005)
* BUG FIX: Fixed billing names and addresses with apostrophes being saved with a stray backslash on free-level orders. #28 (@dparker1005)

= 0.6.3 - 2026-09-22 =
* BUG FIX: Fixed an issue where free level checkouts could fail with a required fields error when the hidden card type field was not filled in. #27 (@dparker1005)

= 0.6.2 - 2026-01-20 =
* BUG FIX: Fixes an issue where the default test gateway would not interfere with free checkouts, and possibly other gateways. (@WTEK-PW3)

= 0.6.1 - 2026-01-08 =
* BUG FIX: Fixes an issue where free checkouts would not complete when capturing address fields.

= 0.6 - 2025-11-27 =
* BUG FIX: Fixed issue where billing fields weren't required for free level checkouts. (@andrewlimaza)
* BUG FIX: Fixed an issue where the billing fields title would not correctly changed based on free or paid checkouts. (@andrewlimaza)

= 0.5 - 2021-08-03 =
* ENHANCEMENT: Strings wrapped for localization.
* BUG FIX/ENHANCEMENT: Fixed issue where the "Billing" label in the heading wasn't being hidden properly for free levels.
* BUG FIX: Fixed issues with session handling when using PayPal Express/etc. Fields were not being saved on some sites.

= .4 =
* SECURITY: Sanitizing the billing fields before adding them to free orders.
* BUG FIX/ENHANCEMENT: Using pmpro_checkout_before_change_membership_level to update user meta to support gateways like PayPal Standard.
* ENHANCEMENT: Updated for some WordPress Coding Standards.

= .3.3 =
* BUG FIX: Fixed issue where name fields weren't updating WordPress when PayPal Express was used.

= .3.2 =
* BUG: Fixed a warning.

= .3.1 =
* BUG: Now filtering required billing fields after gateway actions.
* ENHANCEMENT: Now using pmpro_require_billing_fields filter instead of pmpro_required_user_fields which doesn't require fields for existing members.
* BUG: Now storing billing fields in session for Twocheckout as well.

= .3 =
* BUG: Forcing billing address fields to be included for PayPal Express, PayPal Standard, and Twocheckout. Since PMPro v1.8 these fields are not rendered for these gateways. (Thanks, many folks.)
* ENHANCEMENT: Hiding the billing fields on the review page if using PayPal Express, PayPal Standard, or Twocheckout.

= .2.1 =
* BUG: Fixed issue where existing users checking out via PayPal Express wouldn't have their data updated.
* BUG: Avoiding potential warnings when unsetting SESSION vars.

= .2 =
* Added support for PayPal Express and friends by storing address fields in $_SESSION.

= .1 =
* Initial release.
