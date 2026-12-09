=== CrowdHandler virtual waiting room ===
Contributors: rickmutt
Tags: waiting room, traffic management, queue management, ecommerce, CrowdHandler, 
Requires at least: 5.6
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.16
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

During periods of heavy traffic, our queue management solution helps safeguard your website from crashing and protects your sales.

== Description ==

We handle the crowd, so you can handle the sales.

**Protect your sales**
During periods of heavy traffic, our queue management solution helps safeguard your website from crashing and protects your sales.

**Keep customers happy**
During an important on-sale your customers become their most vocal. Make sure they’re saying lovely things

**Always on protection**
Not just for when you’re expecting company, make sure your website is always protected from nasty surprises.

**Get it running in no time**
This plugin provides a simple installation of CrowdHandler on your WordPress site, giving you immediate access to our virtual waiting room in minutes.

You will need to create an account at [crowdhandler.com](https://www.crowdhandler.com/sign-up?utm_source=WordPress&utm_medium=Plugin_Dir). Free and paid plans are available.

== Installation ==

= Simple installation =

The CrowdHandler plugin is available to install via the WordPress plugin directory.

= Manual installation =

1. Download the CrowdHandler plugin as a zip file
1. Unzip `crowdhandler-wordpress.zip`
1. Upload the `crowdhandler-wordpress` folder to the `/wp-content/plugins/` directory
1. Activate the plugin through the 'Plugins' menu in WordPress

= Configuration =

After installation, you need to configure the plugin:

1. Go to [https://www.crowdhandler.com/sign-up](https://www.crowdhandler.com/sign-up) to create a CrowdHandler account.
1. Log into your account at [admin.crowdhandler.com](https://admin.crowdhandler.com) 
1. Work through the onboarding guide to set up your waiting room.
1. Select ‘WordPress’ as your implementation at the end and follow the instructions to connect to your plugin.
1. Note you do not need to install the CrowdHandler JavaScript when using the WordPress plugin 

Optional settings:

* **Override index.php**: activating this option allows CrowdHandler to run in place of your WordPress website's default homepage. If you do not wish to do this, then your own server will take the load for all traffic to the homepage. For periods of very high demand, this may not be ideal.

== Frequently Asked Questions ==

= Do I need a CrowdHandler account to use this plugin? =

Yes. You can [sign up at crowdhandler.com](https://www.crowdhandler.com/sign-up?utm_source=WordPress&utm_medium=Plugin_Dir). Free and paid plans are available.

= I've set things up, but how do I configure my waiting room? =

This plugin installs CrowdHandler's waiting room onto your WordPress site. CrowdHandler settings are configured in your CrowdHandler dashboard at [https://admin.crowdhandler.com/](https://admin.crowdhandler.com/). Any changes will be reflected immediately on the WordPress site where you have loaded CrowdHandler.

= Where can I get more help with setting things up? =

Our [knowledge base](https://www.crowdhandler.com/support) contains in depth documentation on CrowdHandler. If there is anything else you need to know, please submit a [support ticket](https://support.crowdhandler.com/support/tickets/new)

= What are the CrowdHandler Terms of Service? =

The full [terms of service are available here](https://www.crowdhandler.com/terms).

= Where can I find the CrowdHandler Privacy Policy? =

Our privacy policy is located at [www.crowdhandler.com/privacy](https://www.crowdhandler.com/privacy). It details our policy in relation to personal data, GDPR, cookie law and automated decision making.

= What cookies are used by CrowdHandler and for what purposes? =

Please see our [cookie policy](https://www.crowdhandler.com/cookies).

= Is CrowdHandler GDPR compliant? =

For most cases, CrowdHandler doesn't transmit or store personal data covered by GDPR. This allows you to continue to operate in a GDPR compliant manner whilst benefiting from CrowdHandler's service. There are some exceptions to this which are [outlined here](https://support.crowdhandler.com/support/solutions/articles/80000060300-gdpr-personal-data).

= How do I remove CrowdHandler from my site? =

You can uninstall the plugin at any time to remove CrowdHandler from your site. Alternatively, you can temporarily deactivate CrowdHandler by deselecting the "enabled" option in the CrowdHandler plugin settings. Disabling CrowdHandler using either of these methods does not affect your account in any way; if you need to close your account or change your subscription this needs to be done at [https://admin.crowdhandler.com/](https://admin.crowdhandler.com/).


== Changelog ==
= 1.1.16 =
* Tested up to WordPress 7.2
* Text domain now matches the plugin slug, so translations from translate.wordpress.org are loaded
* Removed the manual load_plugin_textdomain() call, which WordPress has not needed since 4.6
* The index.php override is now generated without heredoc syntax; the generated file is unchanged
* SERVER_ADDR is validated as an IP address before it is used
* Prefixed the remaining global function and variable names
* consts.php is now loaded by absolute path, so the plugin no longer depends on the working directory
* Fixed the Override index.php setting being dropped on save when index.php is not writable, and added a warning when the override could not be updated
= 1.1.15 =
* Tested up to WordPress 7.1
* Fixed a PHP warning emitted on every front-end request when SERVER_ADDR is not set
* Fixed a PHP warning when no public key has been saved
* Declared Requires at least and Requires PHP in the plugin header and readme
* Updated the CrowdHandler PHP SDK to 1.0.10, clearing PHP 8.4 deprecations
= 1.1.14 =
* Updated the CrowdHandler PHP SDK
* Fixed the waiting room being skipped on sites behind a reverse proxy that terminates TLS upstream
* Diagnostics header now reports index override and enabled state as separate flags
= 1.1.13 =
* Compatibility change for crowdhandler-php-skd release 1.0.8
= 1.1.12 =
* Updated installation guide
= 1.1.11 =
* Compatibility change for crowdhandler-php-skd release 1.0.7 and updated crowdhandler diagnostics
= 1.1.10 =
* Compatibility change for crowdhandler-php-skd release 1.0.6 and added crowdhandler diagnostics
= 1.1.9 =
* Compatibility change for crowdhandler-php-skd release 1.0.5 and added crowdhandler diagnostics
= 1.1.8 =
* Compatible with WP v6.0 
= 1.1.7 =
* Updated readme.txt. 
= 1.1.6 =
* Improvements to WordPress and WooCommerce admin functionality while a queue is engaged. 
* Updated php-sdk. 
= 1.1.5 =
* Set Trust On Fail to true
= 1.1.4 =
* Updated php-sdk
= 1.1.3 =
* Updated readme.txt.
* Updated version numbers.
= 1.1.2 =
* Updated readme.txt.
* Updated test up to value.
= 1.1.1 =
* Updated readme.txt.
* Updated version numbers.
= 1.1 =
* Added additional variable escaping for admin options.
= 1.0 =
* Initial release.
