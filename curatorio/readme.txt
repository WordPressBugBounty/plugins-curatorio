=== Curator.io ===
Contributors: curatorio
Tags: social media aggregator, social media feed, instagram feed, google reviews, tiktok feed
Requires at least: 4.0
Tested up to: 7.2
Stable tag: 1.9.8
License: GNUGPLv3

Social media aggregator for WordPress. Embed Instagram, Facebook, TikTok, YouTube, Google Reviews and more in one beautiful, brandable feed.

== Description ==
Curator.io is a social media aggregator that pulls your posts, hashtags and reviews from all your channels into one feed, and lets you embed it anywhere on your WordPress site.

Add a feed in seconds with the Curator Feed Embed block or a shortcode. Choose what shows up, pick a layout, and match it to your brand.

= Why Curator.io? =
* **All your channels in one feed.** Combine Instagram, Facebook, TikTok, YouTube, Google Reviews and more in a single social media wall.
* **You decide what shows.** Approve or hide posts before they appear on your site.
* **Layouts for every page.** Waterfall, grid, carousel, panel, list and more. Use the same feed on as many pages as you like.
* **Looks like your site.** The feed is added as HTML, CSS and JavaScript, not an iframe, so you can style it with your own branding.
* **Always up to date.** New posts are pulled in automatically, so your site stays fresh without extra work.
* **Free plan available.** Sign up at [curator.io](https://curator.io) and create your first feed for free.

= Supported sources =
Instagram, Facebook, TikTok, YouTube, Threads, X (Twitter), LinkedIn, Google Reviews, Yelp, Glassdoor, Reddit, Vimeo, Flickr, Tumblr, Slack, Behance, DeviantArt, Giphy and RSS.

Missing a network you need? Get in touch and let us know.

= Great for =
* Showing customer reviews and social proof on your home page
* Event and hashtag walls
* Brand and product pages with user-generated content
* Agencies managing feeds for many clients

Visit [curator.io](https://curator.io) for more information.

== Installation ==
1. In your WordPress admin, go to Plugins > Add New, search for "Curator.io", then install and activate it. (Or upload the plugin folder to `/wp-content/plugins/` and activate it.)
2. Sign up at [app.curator.io](https://app.curator.io) and create a feed for free.
3. Copy your feed's public key from the Curator dashboard.
4. Add the feed to any post or page:
   * In the block editor, add the **Curator Feed Embed** block and paste your feed key, or
   * Use the shortcode `[curator feed_public_key="FEED_PUBLIC_KEY"]`

You can also set a default feed in the Curator menu of your WordPress admin, and show it on any page with the Curator Feed Embed block or the `[curator]` shortcode.

== Changelog ==
= 1.9.8 =
* Compatibility check for WordPress 7.2
* Updated the Curator Feed Embed block to the latest block API (version 3)
* Fixed a PHP 8.2+ deprecation notice on the settings page
* Fixed code examples on the Usage tab
* Restored support for WordPress 4.0 to 5.1 (1.9.7 stopped working on these versions)
* Restored support for PHP versions older than 7.3 on the settings page
* Updated plugin description and tags
= 1.9.7 =
* Added Curator Feed Embed block for Block Editor
* Updated usage instructions and settings page
* Improved security and input validation
= 1.9.6 =
* Added CSRF protection to settings
* Enhanced input validation for feed IDs
* Security hardening improvements
* Renamed generic constants to use CURATOR_ prefix to avoid conflicts
= 1.9.5 =
* Compatibility check for Wordpress 6.8.1
= 1.9.4 =
* Fix for JS not loading on some sites
= 1.9.3 =
* Security updates
= 1.9.2 =
* Security updates
= 1.9.1 =
* Supported version up to 6.6.2
* Security updates
= 1.9 =
* Supported version up to 6.3.2
* Compatibility changes for PHP 8.2
= 1.8 =
* Supported version up to 6.0
* Minor bug fixes
= 1.7 =
* Supported version up to 5.8.2
* Minor bug fixes
= 1.6 =
* Supported version to 5.8.1
* Updated plugin settings interface
= 1.5 =
* Minor bug fixes
= 1.4 =
* Supported Wordpress 5.8.1
= 1.3 =
* Remove Linked In from supported networks
= 1.2 =
* Test on Wordpress 5.5
* Update FEED_ID example image
* Remove WP_TEMP_DIR reference
= 1.1 =
* Fix default feed_id not working
= 1.0 =
* Initial Version

== Upgrade Notice ==
No problems should be encountered when upgrading.
