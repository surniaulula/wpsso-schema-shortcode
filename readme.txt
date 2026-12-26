=== WPSSO Schema Shortcode ===
Plugin Name: WPSSO Schema Shortcode
Plugin Slug: wpsso-schema-shortcode
Text Domain: wpsso-schema-shortcode
Domain Path: /languages
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl.txt
Assets URI: https://surniaulula.github.io/wpsso-schema-shortcode/assets/
Tags: schema, shortcode
Contributors: jsmoriss
Requires Plugins: wpsso
Requires PHP: 7.4.33
Requires At Least: 6.0
Tested Up To: 7.2
Stable Tag: 2.3.0

Schema shortcode to define and customize additional properties and types for sections of the content.

== Description ==

<!-- about -->

<p>The <a href="https://wordpress.org/plugins/wpsso/">WPSSO Core plugin</a> provides support for hundreds of Schema types, and can read data from dozens of supported third-party plugins and service APIs. The most popular Schema properties can be customized easily in the <em>Document SSO</em> metabox, and if required, the <code>&#91;schema&#93;</code> shortcode can be used to define additional properties and types for sections of the content.</p>

<p>Please note that the <code>&#91;schema&#93;</code> shortcode is meant for <strong>advanced users only</strong> and is not required for WPSSO Core to create complete and accurate Schema JSON-LD markup for the content. You should avoid using the <code>&#91;schema&#93;</code> shortcode unless you're very familiar with <a href="https://schema.org">https://schema.org</a> markup and have very specific, non-standard requirements. If you use the <code>&#91;schema&#93;</code> shortcode, make sure you always validate any change with the <a href="https://validator.schema.org/">Schema Markup Validator</a> and the <a href="https://search.google.com/test/rich-results">Google Rich Results Test</a> tool.</p>

<!-- /about -->

<p><a href="https://wpsso.com/docs/plugins/wpsso-schema-shortcode-documentation/notes-and-documentation-for-wpsso-ssc/schema-shortcode/">You can view the complete Schema shortcode guide here</a>.</p>

<h3>WPSSO Core Required</h3>

WPSSO Schema Shortcode is an add-on for the [WPSSO Core plugin](https://wordpress.org/plugins/wpsso/), which creates extensive and complete structured data to present your content at its best for social sites and search results – no matter how URLs are shared, reshared, messaged, posted, embedded, or crawled.

== Installation ==

<h3 class="top">Install and Uninstall</h3>

* [Install the WPSSO Schema Shortcode add-on](https://wpsso.com/docs/plugins/wpsso-schema-shortcode/installation/install-the-plugin/).
* [Uninstall the WPSSO Schema Shortcode add-on](https://wpsso.com/docs/plugins/wpsso-schema-shortcode/installation/uninstall-the-plugin/).

== Frequently Asked Questions ==

<h3 class="top">Frequently Asked Questions</h3>

* None.

<h3>Notes and Documentation</h3>

* None.

== Screenshots ==

== Changelog ==

<h3 class="top">Version Numbering</h3>

Version components: `{major}.{minor}.{bugfix}[-{stage}.{level}]`

* {major} = Major structural code changes and/or incompatible API changes (ie. breaking changes).
* {minor} = New functionality was added or improved in a backwards-compatible manner.
* {bugfix} = Backwards-compatible bug fixes or small improvements.
* {stage}.{level} = Pre-production release: dev &lt; a (alpha) &lt; b (beta) &lt; rc (release candidate).

<h3>Standard Edition Repositories</h3>

* [GitHub](https://surniaulula.github.io/wpsso-schema-shortcode/)

<h3>Development Version Updates</h3>

<p><strong>WPSSO Core Premium edition customers have access to development, alpha, beta, and release candidate version updates:</strong></p>

<p>Under the SSO &gt; Update Manager settings page, select the "Development and Up" (for example) version filter for the WPSSO Core plugin and/or its add-ons. When new development versions are available, they will automatically appear under your WordPress Dashboard &gt; Updates page. You can reselect the "Stable / Production" version filter at any time to reinstall the latest stable version.</p>

<h3>Changelog / Release Notes</h3>

**Version 2.4.0-rc.1 (2026/12/26)**

* **New Features**
	* None.
* **Improvements**
	* Update for WPSSO Core v22.10.5 common and abstracted libraries.
* **Bugfixes**
	* None.
* **Developer Notes**
	* None.
* **Requires At Least**
	* PHP v7.4.33.
	* WordPress v6.0.
	* WPSSO Core v22.10.5-rc.1.

**Version 2.3.0 (2026/12/21)**

* **New Features**
	* None.
* **Improvements**
	* Updated instantiation syntax for PHP 7/8+.
* **Bugfixes**
	* None.
* **Developer Notes**
	* None.
* **Requires At Least**
	* PHP v7.4.33.
	* WordPress v6.0.
	* WPSSO Core v22.10.0.

**Version 2.2.0 (2026/12/20)**

* **New Features**
	* None.
* **Improvements**
	* Updated the minimum required version for WPSSO Core v22.9.0.
* **Bugfixes**
	* None.
* **Developer Notes**
	* None.
* **Requires At Least**
	* PHP v7.4.33.
	* WordPress v6.0.
	* WPSSO Core v22.9.0.

**Version 2.1.0 (2024/08/25)**

* **New Features**
	* None.
* **Improvements**
	* None.
* **Bugfixes**
	* None.
* **Developer Notes**
	* Changed the main instantiation action hook from 'init_objects' to 'init_objects_preloader'.
* **Requires At Least**
	* PHP v7.4.33.
	* WordPress v6.0.
	* WPSSO Core v18.20.0.

== Upgrade Notice ==

= 2.4.0-rc.1 =

(2026/12/26) Update for WPSSO Core v22.10.5 common and abstracted libraries.

= 2.3.0 =

(2026/12/21) Updated instantiation syntax for PHP 7/8+.

= 2.2.0 =

(2026/12/20) Updated the minimum required version for WPSSO Core v22.9.0.

= 2.1.0 =

(2024/08/25) Changed the main instantiation action hook from 'init_objects' to 'init_objects_preloader'.

