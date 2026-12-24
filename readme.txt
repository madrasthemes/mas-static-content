=== MAS Static Content ===
Contributors: madrasthemes
Tags: cpt, megamenu, static content
Requires at least: 7.1
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

MAS Static Content is a free plugin that allows you to to create a custom post type static content and use it with shortcode.

== Description ==

MAS Static Content is a free plugin that allows you to to create a custom post type static content and use it with shortcode.

Use the `[mas_static_content]` shortcode with id attribute to display static content. You can also add class attribute for wrapper class so you can modify the specific output with custom CSS.

== Installation ==

= Minimum Requirements =

* PHP version 7.4 or greater (PHP 8.3 or greater is recommended)

= Automatic installation =

Automatic installation is the easiest option as WordPress handles the file transfers itself and you don’t need to leave your web browser. To do an automatic install of MAS Static Content, log in to your WordPress dashboard, navigate to the Plugins menu and click Add New.

In the search field type “MAS Static Content” and click Search Plugins. Once you’ve found our plugin you can view details about it such as the point release, rating and description. Most importantly of course, you can install it by simply clicking “Install Now”.

= Manual installation =

The manual installation method involves downloading our plugin and uploading it to your webserver via your favourite FTP application. The WordPress codex contains [instructions on how to do this here](https://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation).

= Updating =

Automatic updates should work like a charm; as always though, ensure you backup your site just in case.

== Frequently Asked Questions ==

= Will MAS Static Content work with my theme? =

Yes; MAS Static Content will work with any theme.

= How can I use ACF field shortcode inside static content? =
Here is how you use the ACF field shortcode from the calling post inside the static content: `[acf field="author" post_id="inherit"]`

= Where can I report bugs or contribute to the project? =

Bugs can be reported either in our support forum or preferably on the [MAS Static Content GitHub repository](https://github.com/madrasthemes/mas-static-content/issues).

= Can I contribute? =

Yes you can! Join in on our [GitHub repository](https://github.com/madrasthemes/mas-static-content/) :)

== Screenshots ==

1. Static Contents admin.

== Changelog ==

= 1.1.4 - 2026-11-26 =
* Security - Prevent `[mas_static_content]` shortcode from rendering non-mas_static_content post types, password-protected posts, or unpublished statuses (draft, pending, future, trash) to unauthorized users. Special thanks to Zackary Loevseth ([ZackaryLoevseth](https://github.com/ZackaryLoevseth)) for independently identifying and responsibly disclosing the draft content exposure vulnerability.
* Fix - Add recursion guard to shortcode and MegaMenu block rendering to prevent infinite loops on self-referential static content.
* Fix - Guard admin list table column array keys (`cb`, `title`) for PHP 8.4 compatibility.
* Fix - Properly handle `wrap="0"` and `wrap="false"` in `[mas_static_content]` shortcode.
* Fix - Internationalize MegaMenu block labels and guard against missing post titles in the block editor.
* Tweak - Tested up to WordPress 7.2 and PHP 8.4.

= 1.1.3 - 2026-09-30 =
* Fix - PHP warning "Attempt to read property "ID" on null" when the shortcode is used where there is no global post, such as 404 pages, headers and megamenus.
* Fix - MegaMenu block crashing in the editor while static contents are loading.
* Fix - MegaMenu block displaying private, draft and password-protected static contents to visitors.
* Tweak - MegaMenu block registered from block.json using block API version 3.
* Tweak - Requires WordPress 7.1. Tested up to WordPress 7.1 and PHP 8.5.
* Dev - Updated development dependencies.

= 1.1.2 - 2025-11-03 =
* Fix - Static content select issue in the MegaMenu block.

= 1.1.1 - 2025-10-23 =
* Feature - Added Static Content Megamenu Block in the navigation menu.

= 1.1.0 - 2025-10-16 =
* Feature - Added Static Content Block 

= 1.0.9 - 2024-09-14 =
* Fix - Issue related to reading private shortcodes
* Feature - Compatible with WordPress 6.6.x

= 1.0.8 - 2024-02-05 =
* Compatible with WordPress 6.4.x

= 1.0.7 - 2024-02-05 =
* Feature - Support for ACF shortcodes

= 1.0.6 - 2024-01-25 =
* Tested with PHP 8.2

= 1.0.5 - 2023-04-13 =
* Compatible with WordPress 6.2

= 1.0.4 - 2021-03-29 =
* Tested PHP version upto 5.7

= 1.0.3 - 2020-09-30 =
* Enhancement – Shortcode column added in admin panel

= 1.0.2 - 2020-01-31 =
* Enhancement – Category taxonomy added

= 1.0.1 - 2019-10-23 =
* Tweak – [mas_static_content] shortcode updated

= 1.0.0 - 2019-04-01 =
* Initial Release
