=== BimBeau Privacy Analytics – Simple, Private WordPress Statistics ===
Contributors: BimBeau
Tags: analytics, statistics, privacy, web analytics, real-time analytics
Requires at least: 6.4
Tested up to: 7.1
Requires PHP: 7.4
Stable Tag: 8.86.18
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Privacy-friendly WordPress analytics: real-time visitor stats, top pages, referrers and countries, stored in your own database. No external account.

== Description ==

= A WordPress analytics plugin you can trust =

Understand your website traffic directly from WordPress with clear, real-time analytics designed with privacy in mind.

BimBeau Privacy Analytics stores your analytics data in your own WordPress database. No third-party analytics account is required, and your reports are available directly from the WordPress dashboard.

= Why choose BimBeau Privacy Analytics =

* **Your data stays on your website.** Reports are built from your own WordPress database, with no third-party analytics account.
* **Privacy-conscious by design.** No tracking cookies or cross-site advertising identifiers, and optional Do Not Track and Global Privacy Control handling.
* **Clear reports where you work.** Real-time visitors, top pages, traffic sources and countries, without leaving WordPress.

= Who is it for? =

* Website owners who want useful statistics without a third-party analytics account.
* Agencies and freelancers who manage client websites and want each site to keep its own data.
* Websites in Europe and elsewhere that pay close attention to privacy rules.

= See what matters at a glance =

BimBeau Privacy Analytics gives you the insights you need to understand how people find and use your website:

* Visits, page views, and recent activity.
* Active visitors in real time.
* Top pages and content performance.
* Traffic sources, referrers, campaigns, and acquisition channels.
* Devices, browsers, operating systems, and screen sizes.
* Country-level geolocation.
* Internal searches.
* 404 errors and missing pages.
* Visitor activity and engagement insights.

Everything is presented inside a clean WordPress interface, so you can understand your traffic without leaving your site.

Simple to install, easy to understand, and built for website owners who want useful analytics without depending on a traditional external analytics platform.

= Included in the Free plugin =

BimBeau Privacy Analytics on WordPress.org is the complete Free plugin.

Its Free analytics features work without a license, payment, quota, or time limit. No third-party analytics account is required.

The Free plugin also includes configurable data retention, role exclusions, optional Do Not Track and Global Privacy Control handling, privacy settings, country-level geolocation, and real-time analytics.

A separate Pro edition is available from the author outside WordPress.org and replaces the Free plugin when installed.

= Privacy and consent =

BimBeau Privacy Analytics is designed around privacy-conscious analytics workflows.

Two levels of measurement are available:

* **Essential statistics** use the base tracker and are intended for situations where consent exemption applies.
* **Advanced statistics** use an enriched tracker that may require prior consent depending on local rules and your website configuration.

BimBeau Privacy Analytics does not provide a consent banner, decide whether consent has been granted, or store consent records.

The plugin does not use tracking cookies or cross-site advertising identifiers. Essential tracking may use a temporary first-party browser storage identifier to group activity, prevent technical duplicate hits, and produce aggregated or anonymized audience statistics. It is not used for advertising, cross-site tracking, or visitor profiling.

BimBeau Privacy Analytics does not make a website GDPR-compliant by itself. Site owners remain responsible for their legal basis, privacy policy, consent configuration, and applicable legal requirements.

= Pro edition =

BimBeau Privacy Analytics Pro is a separate edition for users who want to go further with their analytics.

Depending on the active license, site configuration, consent setup, and available analytics data, Pro can add:

* Analytics exports for supported reports.
* Page Details for deeper page-level analysis.
* City geolocation reports and interactive map markers.
* Custom event tracking and event configuration.
* Conversion funnels that show where visitors drop off between your events.
* WooCommerce order attribution, revenue per acquisition channel and a ready-made purchase funnel.
* Daily, weekly or monthly email summaries.
* Content analytics directly inside WordPress content lists and the editor.
* An installable Stats App for desktop and mobile.
* Panel visibility customization for the analytics navigation.
* Additional detailed reports and analysis tools.

Learn more about Pro:

* [Pro version overview](https://bimbeau-privacy-analytics.com/pro/overview/)
* [Pro pricing](https://bimbeau-privacy-analytics.com/pricing/)

The WordPress.org Free package remains fully usable without the Pro edition.

= Documentation and support =

* [Official plugin website](https://bimbeau-privacy-analytics.com/)
* [Getting started guide](https://bimbeau-privacy-analytics.com/getting-started/)
* [Source code on GitHub](https://github.com/BimBeau/bimbeau-privacy-analytics)

= External services =

The core analytics reports use data stored in your WordPress installation. A small number of optional or account-related features can contact external services when they are explicitly configured or used.

**BimBeau GeoIP Database Service** — Used to download the optional local database for country-level geolocation. Automatic database downloads are disabled by default. A request is made only after an administrator manually requests a download/update or later enables automatic updates. The service can receive the WordPress server IP address and a technical User-Agent; visitor IP addresses are not sent to BimBeau for local GeoIP lookups.

[BimBeau GeoIP Database Service](https://github.com/BimBeau/bimbeau-geoip-database)
[BimBeau Terms of Use](https://bimbeau-privacy-analytics.com/legal/terms-of-use/)
[BimBeau Privacy Policy](https://bimbeau-privacy-analytics.com/privacy-policy/)

**Referrer favicons** — When this optional feature is enabled, the WordPress server may contact a referring website to retrieve its icon. The administrator browser uses the locally stored copy rather than requesting the icon directly from the referring website.

**MaxMind** — MaxMind API mode is optional and remains disabled until an administrator selects it and provides their own MaxMind credentials. When configured, MaxMind receives the IP address being resolved. The local GeoIP database mode does not use the MaxMind API.

[MaxMind GeoLite EULA](https://www.maxmind.com/en/geolite/eula)
[MaxMind privacy policy](https://www.maxmind.com/en/privacy-policy)

**Freemius** — The plugin can use Freemius for account, licensing, pricing, upgrade, support, uninstall, and package-related functionality. These services are separate from the analytics reports stored in WordPress.

[Freemius Terms of Service](https://freemius.com/terms/)
[Freemius Privacy Policy](https://freemius.com/privacy/)

= Debug logging =

Optional diagnostic logging is available for troubleshooting. BimBeau Privacy Analytics writes diagnostic information only when Debug mode is enabled and an appropriate WordPress debug log destination or plugin-safe log destination is available.

== Installation ==

1. Install **BimBeau Privacy Analytics** from the WordPress Plugins screen or upload the plugin manually.
2. Activate the plugin.
3. Open **BimBeau Privacy Analytics** from the WordPress admin menu.
4. Follow the configuration assistant to choose your analytics and privacy settings.
5. If you use advanced statistics where prior consent is required, configure your CMP to control `bbpa-advanced-tracker` / `assets/js/bbpa-advanced-tracker.js`.

You can change all configuration choices later from the plugin settings.

== Frequently Asked Questions ==

= Is BimBeau Privacy Analytics free? =

Yes. The WordPress.org edition provides its Free analytics features without a license, payment, quota, or time limit.

A separate Pro edition is available for additional analytics and customization features.

= Where is my analytics data stored? =

Analytics data is stored in your own WordPress database.

Your reports are generated directly from data stored inside your WordPress installation.

= Does BimBeau Privacy Analytics use tracking cookies? =

No. BimBeau Privacy Analytics does not use tracking cookies or cross-site advertising identifiers.

Essential tracking may use a temporary first-party browser storage identifier for technical visitor grouping, duplicate-hit prevention, and aggregated or anonymized statistics. It is not used for advertising or cross-site tracking.

= Does BimBeau Privacy Analytics replace a CMP? =

No.

BimBeau Privacy Analytics does not provide a consent banner, decide whether consent has been granted, or store consent records.

When advanced statistics require prior consent, configure your CMP to control the advanced tracker.

For consent-based setups, configure your consent management platform (CMP) to block `bbpa-advanced-tracker` / `assets/js/bbpa-advanced-tracker.js` before consent and release it only after the visitor accepts the Analytics / Statistics category.

= Can I use BimBeau Privacy Analytics alongside Google Analytics or another analytics tool? =

Yes.

BimBeau Privacy Analytics can run alongside other analytics solutions as long as your tracking scripts, consent configuration, and privacy documentation are configured appropriately.

= Can I exclude administrators and other internal users? =

Yes.

Role exclusions can be configured so administrators, editors, contributors, or other internal roles are not included in your analytics according to your website policy.

= Can I track campaign traffic? =

Yes.

Campaign parameters, referrer information, and available acquisition signals can be used to understand traffic from campaigns, search engines, social networks, email, paid traffic, referrals, and other sources.

= Does it slow down my website? =

The essential tracker is a single script of about 8 KB once compressed by the server. It sends page views to your own website through the WordPress REST API, with no request to a third-party analytics service.

= Does it work with page caching and optimization plugins? =

Yes. Visits are recorded by the browser script, so cached pages are still counted. The tracker scripts carry the usual exclusion attributes for optimization plugins. If an optimization plugin still delays or combines them, exclude them as described in the [troubleshooting guide](https://bimbeau-privacy-analytics.com/help/common-issues/).

= Are bots and crawlers counted? =

No. Known crawlers, headless browsers, and automated clients are recognized from their User-Agent and kept out of visit, visitor, and page-view figures.

= Does it work on multisite? =

Yes. The plugin can be activated on each site or for the whole network. Each site keeps its own statistics.

= How long is data kept, and what happens when I uninstall? =

You choose the retention period in the settings, and older data is removed automatically. When you uninstall the plugin, your analytics data is kept unless you enabled **Delete plugin tables on uninstall**.

= What does the Pro edition add? =

The separate Pro edition adds advanced features such as exports, Page Details, city-level geolocation, event tracking, WordPress content analytics, the installable Stats App, and analytics panel visibility controls.

The Pro edition is not required to use the Free plugin.

= Is technical knowledge required? =

No coding is required for normal installation and everyday analytics.

More advanced privacy configurations, especially consent-based tracking, should be configured according to your website's legal and technical requirements.

== Screenshots ==

1. Dashboard overview with visits, page views, top pages, referrers, and recent activity.
2. See active visitors in real time on an interactive world map.
3. Analyze page-view trends and identify your best-performing content.
4. Review visitor activity with privacy-conscious details and consent-aware context.
5. See which websites and domains send traffic to your site.
6. Understand visitor devices, browsers, operating systems, and screen sizes.
7. Explore traffic by country on an interactive geolocation report.
8. Pro — Analyze city-level traffic with top cities and interactive map markers.
9. Discover what visitors search for on your website.
10. Compare top pages with page views, trends, and average time on page.
11. Configure role access and, with Pro, analytics panel visibility.
12. Configure essential and advanced statistics, privacy, and consent-related tracking settings.
13. Configure country geolocation with the local GeoIP database or MaxMind.
14. Manage retention, cleanup, and analytics data maintenance.
15. Pro — Configure and open the PWA Stats App from plugin settings.
16. Contact support from WordPress with topic selection and built-in FAQs.
17. Pro — Add Quick Stats directly to WordPress content lists.
18. Pro — Open page-level insights with summaries, trends, charts, and heatmaps.
19. Pro — Configure custom events and actions and inspect tracked activity.
20. Pro — Export filtered analytics data to CSV, JSON, or Excel.
21. Pro — Install and use the standalone PWA Stats App on desktop or mobile.
22. Pro — Choose visible panels and configure Quick Stats.

== Upgrade Notice ==

= 8.86.18 =
Acquisition reports now work on a site whose database is SQLite.

== Changelog ==

= 8.86.18 =
Fixed: on a site whose database is SQLite rather than MySQL, Referring sites, Acquisition and the channel filters came back empty. They now report as they do everywhere else.

= 8.86.17 =
Fixed: when countries are resolved through the MaxMind API, the dashboard no longer reports the GeoIP database as missing.
The Live Preview of the plugin directory now opens on a sample month of traffic, with the setup assistant already completed, so the reports can be read straight away.
Housekeeping: the rest of this release improves the listing and the development tooling of the plugin. The plugin itself is unchanged.

= 8.86.7 =
Core — Report lists can now be sorted by Change and by Avg. time on page, from the column menus and from the Sort by control in View options.
Core — These two sortings rank up to the 1,000 most viewed rows of the period, and a note under the list says so when the period holds more.
Core — Rows with too little data stay after the ranked ones in page-view order: for Change, rows compared with fewer than 10 page views in the previous period, while new rows rank at the top on their own traffic.
Core — For Avg. time on page, rows under 10 page views or with no measured time stay after the ranked ones.
Core — When fewer than 3 rows have enough data, the whole list is ranked, and a footnote under the list explains the rule that applied.
Core — Top pages has a new Author column showing the avatar and name of each page's author.
Core — The author avatar follows your Discussion settings, falls back to colored initials that stay the same across periods, and addresses with no matching post show a dash.
Core — The Author column can be hidden from View options and cannot be sorted.
Improvements — Page addresses keep the parameters that identify the page, such as search, filters, pagination or language, and the complete address stays available on hover, in exports and in the stored data.
Improvements — Real-time map markers for the same page are now merged, so visits with different tracking codes no longer list the page twice.
Improvements — The dashboard hourly heatmap now shows its busiest slot in a separate footer band, matching the neighboring cards.
Compatibility — Screen readers now announce the readable page address instead of the tracking string.

= 8.85.3 =
New: a CMP check under Settings → Tracking & privacy tells you whether your consent tool (CMP) blocks the advanced statistics script before consent and releases it afterwards. It shows the shares over the last 7 days, a daily chart, the script tag read on your home page, the CMP it detected, and what to do when something looks wrong.
New: when that check finds a problem (the script is never released after consent, is not blocked, or is missing from your pages), a notice on the other plugin screens links to it.
New: after two weeks of use, a dismissible notice invites you to leave a review on WordPress.org.
Improved: a visit arriving from an AI assistant link that carries no referrer (utm_source=chatgpt.com) now names that assistant as its origin site in the AI Assistants channel, instead of showing no origin site.
Improved: the busiest slot of the hourly heatmap now explains what it counts through an info icon.
Fixed: the plugin loads its own translations before the WordPress.org language pack, so its screens no longer mix English with your language.
Security: updated the bundled Freemius SDK to 2.13.5, which fixes a stored cross-site scripting issue in admin notices, installation metadata readable by any logged-in user, and pricing page content that could be altered through URL parameters.

= 8.82.4 =
[UI] The hourly heatmap (dashboard and page details) shows colour only: the value of each cell appears on hover. A cell without activity stays grey, and the square-root colour scale keeps one busy slot from washing out the rest.
[UI] Weekdays are rows and hours columns, labelled every 3 hours (every 6 on phones): the grid fits a phone without horizontal scrolling.
[Feature] A heatmap legend gives the scale, and a sentence names the busiest slot of the week, outlined in the grid.
[A11y] The heatmap is a real table with weekday and hour headers, so screen readers read every value.
[UI] Visitors lists show "Private" once per private visitor and a quiet dash in its other columns.
[UI] Referring sites: a visit whose site was not sent shows its channel, for example "Paid Search (site not shared)", instead of "Referrer unavailable".
[Fix] Updated the bundled country flag icons (flag-icons 7.6.0).
The plugin website moves to bimbeau-privacy-analytics.com.

= 8.80.0 =
[Fix] Admin: badge labels are vertically centred.

= 8.78.17 =
[Fix] Admin notices are now one compact tinted line with the plugin mark, the message and its buttons on the right, on every plugin screen and at every screen width.
[Fix] Settings > Geolocation: the GeoIP database status now loads on sites without pretty permalinks (plain `?rest_route=` REST URLs) instead of showing "Unable to load the GeoIP database status.".

= 8.78.14 =
[Fix] Visits from ChatGPT links (`utm_source=chatgpt.com`) are now counted in the AI Assistants channel instead of Organic Social, and visits already recorded with an AI assistant referrer are moved to AI Assistants when the plugin is updated.
[Fix] Social networks are recognized by their exact domain or subdomains: sites such as microsoft.com, netflix.com or dropbox.com are no longer counted as Organic Social.

= 8.78.13 =
[Fix] French translation reviewed against the WordPress French glossary and style guide: consistent terms (évènement, exportation, statistiques, internaute), inclusive wording and French typography.

= 8.78.8 =
[Fix] The browser tab title of the Real-time screen no longer shows the active visitor count twice (for example "Real-time 11 active visitor" with one visitor). The count stays in the menu badge.

= 8.78.7 =
[Feature] Each list of the statistics now remembers its sort, its number of items per page and its density for the current user, separately from the other lists, like its columns.
[Feature] Every list of the statistics now has the same toolbar: search, filter button and view options, in the same order. A list with nothing to filter shows no filter button.
[Feature] The page lists can be filtered: Top pages by channel and content type, Entry pages and Exit pages by content type.
[Feature] Referring sites can be filtered by channel.
[Feature] The acquisition channels can be filtered and searched.
[Feature] The country lists can be filtered by continent and sorted by country name.
[Feature] The visitors of a page can be filtered by consented data, like the Visitors report, in addition to country, device and channel.
[Feature] Real-time: the recent activity list now reads as sentences, one line per page view ("Arrives on Home page", "Views Le défi des vignes"), with the page title, the address underneath without its ad tracking parameters, and the source of each new visit (Google Ads, a newsletter, a referring site or direct access).
[Feature] Real-time: the dot of an action stays blue during its first minute, like the fresh map markers, and an action received while the panel is open sends one halo (no animation when reduced motion is requested).
[Improvement] Real-time map: every point now beats gently, each city at its own pace, and a new action sends a few sharp-edged halo waves from its point for a few seconds, instead of a halo that waved continuously on every point.
[Improvement] Dashboard: the Pages and Top referrers cards are lighter. They show their first 10 rows, without search, filters, view options or pagination (still available on the report pages), and a "View all" link on the title line. The Pages card shows the page titles only, one line per page, at the same height as the referrers card.
[Improvement] Lists: the filter and view options buttons of the report lists no longer have an outline. They get a light gray background on hover and while their menu is open.
[Improvement] Admin menu: the "Upgrade to Pro" entry shows "Pro" as a small blue badge again, without the look of a WordPress update counter.
[Fix] Filters always open from the filter button: the Data filter of the visitors no longer locks the filter bar open.
[Fix] The page details lists and the content tabs keep their own sort, columns and density instead of sharing those of another list.
[Fix] Lists: the number of active filters now sits inside the filter button instead of covering its outline, the active filters get some space under the list header, "Add filter" is hidden once every filter of the list is shown, and the toolbar buttons are aligned with the search field.
[Fix] Real-time: the recent activity feed is paginated, each page filling the height of the map, and shows the last 20 actions instead of 10. The panel no longer shows several scrollbars or a blank space under the map.
[Fix] Real-time: the light sweep on the current page of each visit now runs at a regular interval, at the same moment on every row.
[Fix] Real-time: removed the double vertical line between the map and the recent activity feed.

= 8.73.11 =
[Fix] Page lists show each page as its title with its address underneath, in a single column, instead of separate URL and Title columns. The address can be hidden from View options for every page list at once.

= 8.73.10 =
[Fix] Lists: long page addresses no longer run over the next columns in the triggered events list and the robots list of the Visitors report; they end with an ellipsis and show in full on hover.

= 8.73.7 =
[Feature] Period filter: calendar periods (this month, last month, this year, last year) next to the rolling ones, arrows to move to the previous or next period, the comparison period shown under the dates, date fields and an Apply button for custom ranges, and a bottom sheet on phones.
[Feature] Acquisition report: a detail panel next to the table, opened on the channel with the most visits and on any channel you click: visits and difference against the previous period, the sites its visits come from with proportional bars and their trend, an explanation for direct visits, and a link to the referrers or entry pages report.
[Feature] Real-time: a compact Recent activity timeline (flag, page and time since the last page view) sits next to the map; hovering a line highlights the visitor on the map.
[Feature] Real-time map markers are a point with a soft halo that pulses: visits seen in the last minute pulse faster and older visits fade.
[Feature] Geolocation: the map shows the visitors of the period with a compact ranking of countries next to it, and the countries table gains a Share column. Hovering a country darkens its color, and the map Reset button sits to the left of the zoom buttons.
[Feature] The Devices report compares each browser, operating system, device and screen share with the previous period of the same length, in percentage points.
[Feature] The Authors report shows each author with an avatar and the role of the author on a second line. The avatar follows the Show avatars setting of WordPress (Settings > Discussion): the WordPress avatar of the author when it is on, the initials otherwise or when the author has no avatar. Both can be hidden from the view options.
[Improvement] Browser, operating system and screen shares keep one decimal so that they add up to 100%, page views without these details are shown apart as "Not identified", and each card states how many page views its shares are based on. Bars are thinner, with the percentage aligned on the right.
[Improvement] Screen widths are named (Mobile, Tablet, Laptop, Large screen) and get the icon of their device; the operating systems card is titled "Operating systems", and the Devices report no longer offers the "Include robots" switch.
[Improvement] Lists shown in a card carry their title on the same row as the search, filters, view options and export buttons, which removes a row and its margins above each list.
[Improvement] Every icon button of the plugin pages has the same look: a thin gray outline at rest, a light gray fill with a black outline on hover or while its menu is open, and a black ring on keyboard focus (list toolbars and pagination, map zoom and full screen, window and notice close buttons, calendar and period arrows). Key figure, list and notice icons stay gray and black.
[Improvement] "New", information and privacy mode badges are gray; success, warning and error badges keep their colors.
[Changed] The real-time visitors button has the same height as the period filter and stays visible on phones, as a compact count; the Real-time card is removed from the dashboard KPIs.
[Changed] The admin header shows the name of the current screen (Dashboard, Pages…) instead of "Statistics".
[Fix] The statistics screens keep their own colors whatever admin color scheme is selected in the user profile (or set by an admin theme plugin): buttons, bars and charts no longer turn black, red or brown.
[Fix] The "New" badge of the report lists has the same width as the changes, so it no longer touches the visit count in narrow cards.
[Fix] The ascending and descending arrows of the list view options are smaller, in line with the other options.
[Fix] List pagination uses single chevrons, grayed out when there is no previous or next page.
[Fix] Admin notices have an even outline again, and informational notices are blue instead of yellow.

= 8.68.6 =
Core — Report lists now display the change against the previous period and the daily trend in dedicated columns, with numbers aligned to the end in the main text color.
Core — Changes of 1,000% or more now use a compact format (e.g., +2.5k%), and hovering over a change reveals the previous value and the difference.
Core — The compared period is now named under the lists, trend lines share one scale, the Share bar of the largest row fills its track (including in Acquisition), and the average time on page is displayed as minutes and seconds (e.g., 1:06).
Core — In title display, the page address is now shown under the title, and the filter and view options buttons now use filled icons.
Fixes — Fixed an issue where a row without a value in the previous period read "New" instead of "+100%", and corrected the change display for rows missing from a longer previous list.

= 8.68.5 =
[Docs] WordPress.org screenshots refreshed with the current interface: dashboard, reports and settings.
[Fix] The referrers list of the dashboard counts visits instead of page views, like the Referrers report.
[Fix] The Direct row of report lists shows its trend against the previous period instead of a constant +100 %.
[Feature] The `/referrers` REST route accepts `count_visits=true` to return the visits of each referrer.
[Fix] The setup wizard keeps the choices already made when it is closed with "Finish later" and resumed.
[Fix] The two buttons of the "Continue without geolocation?" confirmation are no longer stuck together.
[Fix] The Devices report counts every visitor of the range instead of the 500 most recent ones.
[Feature] New REST route `GET /visitors/breakdowns` with the browser, operating system, device and resolution totals of the visitors.
[Fix] The visitor identifier column of the Visitors and Realtime lists has a shorter title ("Visitor ID").
[Fix] Lists whose filters are always displayed no longer show a disabled filter button.

= 8.66.1 =
[Feature] Pages report: new Content types, Categories and Authors tabs, with each group's page views, share of the page views, number of contents viewed, comparison with the previous period, daily trend and, with advanced statistics, the average time on page.
[Feature] Pages report: the Top pages and Entry pages lists show the share of each page, with a bar and a percentage of the page views or entries of the period.
[Feature] Add the `GET /bbpa/v1/top-content` report route, which groups page views by post type, category or author.
[Feature] Visitors report: new Humans and Robots tabs. The Robots tab lists the crawlers and other automated visits that are excluded from all statistics, names each robot (Googlebot, GPTBot, ClaudeBot…) from its browser signature without keeping the signature itself, and shows their connection time, last activity, page views, entry page and device.
[Feature] Visitors report: new "Hide private visitors" switch on the Humans tab, saved for your account, to list only visitors with advanced (consented) data; the item count shows how many private visitors are hidden.
[Feature] Dashboard: the help of the Visitors card says that visitors are humans only and how many robots were excluded in the selected period.
[Feature] Devices report: new "Include robots" switch on the Device usage breakdown card, to compare robot page views with desktop, smartphone and tablet traffic; every other card and report stays human-only.
[Feature] Settings → General → Role access has a new Account group: administrators can let selected roles (editor level or above) open the Account page in read-only mode. Billing details stay hidden for these roles, and only administrators can change the account or this group. No role has this access by default.
[Feature] Lists: every report list (Pages, Referring sites, Acquisition channels, Search terms, Geolocation countries, Visitors, Real-time active visitors, dashboard and page details lists) uses the WordPress list component: search at the top, filters shown as removable chips, column header sorting, View options for density (compact, balanced or comfortable), 5 to 100 items per page and the columns shown, then WordPress pagination under the list. The density and columns you choose are kept for your account.
[Change] Pages report: the URL and Title display becomes two columns that can be shown together or alone; the tabs sit in a single Pages card.
[Change] Page details: the header shows the page title with its address under it.
[Change] Admin header: shows the "Statistics" title in the site language instead of the logo, and the interface branding option is removed from the settings.
[Change] Lists: numbers aligned under their column header, with thousands separators and trends written as "+14 %"; the first column in dark text, longer share bars, a grey search field.
[Change] Settings: compact "Save settings" button, status badges in the WordPress style and smaller section titles; secondary buttons use blue text.
[Fix] Real-time map markers pulse again, with a size and opacity weighted by activity; the animation stays off when the system asks for reduced motion.
[Fix] Show the correct device icon instead of a question mark when the admin language translates device names, and label bot visitors "Bot" in device breakdowns.
[Fix] Return the post ID of each Top pages row, so the page details screen can link to the post in WordPress.
[Fix] WordPress dashboard widget: shows the same human visitors as the Visitors card of the plugin dashboard, followed by the number of robots excluded in the period, instead of the number of visits.
[Fix] Period picker: the active quick range keeps its blue look when focused, without the dark WordPress focus ring.
[Fix] Geolocation and page details: the search field of the countries list finds a country by its name or its two-letter code, with or without accents.
[Fix] REST API: requests authenticated with a WordPress application password can read the reports and use the settings routes, as the WordPress API allows.
[Fix] Pages: titles with an apostrophe or an ampersand display as written, without codes such as &rsquo;.
[Fix] Header: the Statistics title stays dark instead of turning blue, and still opens the dashboard.
[Fix] Settings: the data icons of the Tracking and privacy tab are back to their small size instead of filling their pill.
[Fix] Translations: on English sites, 47 admin labels and messages showed another sentence (for example the Entry channel column of the Visitors list was named "Entry pages"). They show their own text again.

= 8.47.3 =
[Improvement] Improve referrer favicon discovery, loading feedback and compatibility while preserving SSRF and SVG security protections.
[Fix] Improve French translations across the plugin and align wording, labels, punctuation and plural forms with WordPress conventions.
[Fix] Prevent the setup assistant from resetting unrelated settings and improve its error handling and recovery.
[Security] Improve MaxMind credential handling by keeping saved license keys out of browser responses and debug logs.
[Performance] Optimize plugin settings loading and reduce unnecessary database, cache and filesystem operations.
[Fix] Restore full admin compatibility with WordPress 6.4 and 6.5.
[Improvement] Improve admin accessibility, translations, date/number formatting and keyboard navigation.
[Fix] Improve Real-time visitor counting, polling, table rendering and bot exclusion.
[Performance] Reduce Real-time requests, prevent overlapping polling and pause background requests when unnecessary.
[Performance] Optimize database upgrades, schema checks and migrations to avoid repeated or unnecessary queries and `ALTER TABLE` operations.
[Fix] Make database upgrades and repairs safer with locking, retry limits and resumable migrations.
[Fix] Improve tracking compatibility with Plain permalinks, custom REST configurations and script optimization plugins.
[Fix] Correct role and path exclusions so excluded visitors and pages are consistently ignored across analytics.
[Fix] Improve bot detection for crawlers, headless browsers, SEO tools, Lighthouse/PageSpeed and uptime monitors.
[Fix] Improve visit, entry/exit and visitor counting to prevent internal navigation, concurrent page loads or delayed heartbeats from creating incorrect statistics.
[Fix] Improve active-time tracking while reducing heartbeat requests.
[Improvement] Strengthen Do Not Track and Global Privacy Control handling.
[Fix] Improve GeoIP database downloading, updating, migration and error recovery.
[Performance] Reduce GeoIP file, cache and MaxMind API operations.
[Security] Strengthen GeoIP storage, temporary-file handling and protection against direct database downloads.
[Security] Improve referrer favicon fetching protections, including DNS rebinding and private-network checks.
[Fix] Improve Top Pages, Referrers, Entry/Exit Pages and 404 reports, including campaign URLs, trailing slashes and subdirectory WordPress installations.
[Fix] Correct handling of accented, non-Latin and encoded page URLs across tracking, visitors, realtime, Top Pages, Entry/Exit Pages and 404 reports.
[Fix] Consolidate equivalent encoded URLs correctly instead of merging them with unrelated pages or the home page.
[Feature] Add an Excluded paths setting to prevent selected pages from being included in analytics.
[Fix] Improve Excluded paths parsing and matching, including query strings, trailing slashes, letter case and comma-separated paths.
[Fix] Make analytics periods, retention, visitor counts, trends, 404s and searches consistently use the WordPress site timezone.
[Fix] Correct period comparisons around UTC offsets and daylight-saving changes.
[Performance] Move raw logs and Real-time visitor data to dedicated database tables for better scalability and concurrency.
[Performance] Improve analytics caching, retention cleanup and batch processing on larger datasets.
[Security] Strengthen public hit ingestion with improved IP parsing, rate limiting, timestamp validation and optional proxy restrictions.
[Security] Limit abusive 404, search-term and page-title requests from bots or scanners.
[Improvement] Improve multisite activation, deactivation, uninstall and data-cleanup behaviour.
[Fix] Make manual and automatic retention cleanup follow the same rules.
[Improvement] Consolidate shared tracking, privacy, REST permission, caching and database-detection logic.
[Fix] Improve admin session-expiration handling so expired sessions show a clear reload message instead of broken reports.
[Performance] Reduce duplicate report, map and admin requests and reuse already loaded data where possible.
[Improvement] Improve debug logging consistency across REST, GeoIP, favicons and tracking.
[Build] Improve release packaging, translation generation and validation to keep Free packages clean and reliable.
[Build] Harden deployment and release tooling and remove unused development files from distributed packages.
[Improvement] Reduce plugin package size by removing files that WordPress does not use.

= 8.45.183 =
Fixes — Prevent Free/Pro activation conflicts from being reported as fatal WordPress errors.

= 8.45.182 =
Improvements — Refresh the WordPress.org listing with clearer, more engaging content focused on self-hosted, privacy-conscious analytics.

= 8.45.181 =
Improvements — Improve the WordPress.org plugin description, screenshot captions, tags, and listing consistency.
Fixes — Fix readme validation after the WordPress.org listing restructure.

= 8.45.179 =
Fix and sync WordPress.org screenshot captions in readme.txt.
Correct WordPress.org screenshot captions and links.
Localize the analytics date picker with the active WordPress admin interface locale instead of react-day-picker's built-in English locale.
Use the active interface locale for admin date/time formatting fallbacks.
Reject pagination translations that accidentally contain placeholders such as `%s`.
Prevent `Previous` from being fuzzy-remapped to `Previous %s` during the Free-package `msgmerge` pass.
Preserve `Next`, `Rows`, and `Country` translations in the generated Free runtime JSON across all distributed locales.
Generate `assets/js/admin-pro.js` translation JSON only when the Premium admin source exists.
Apply the same package-aware target selection to the runtime i18n audit.
Use a neutral unified-source marker when selecting runtime translation targets.

= 8.45.170 =
Improvements — Separate Previous and Next pagination controls across analytics listings.
Improvements — Restore centered mobile version footer.
Improvements — Restore dashboard KPI navigation.
Improvements — Contain realtime map and table on mobile.
Improvements — Allow shared realtime visits CSS in Free package.
Improvements — Migrate GeoIP database storage under bbpa uploads.
Improvements — Improve content links (animated underline) and limit Dashboard Pages labels to 50 chars.
Improvements — Restrict accent color to listing links.
Fixes — Fix country geolocation visitor scale.
Fixes — Fix aggregated retention cleanup when the object-cache entry for a table has not been initialized.
Fixes — Fix standard SVG favicon validation.
Fixes — Preserve the threshold color scale passed to Nivo so its internal domain assignment cannot replace the legend thresholds, prevent empty or inverted legend ranges, derive the sampled palette from the actual number of valid ranges, and keep country fill colors visible on hover and focus using a stronger outline.
Fixes — Harden admin header branding and package verifiers.
Fixes — Fix admin branding bundle verification.
Fixes — Accept passive SVG favicon structures safely.
Fixes — Update WorldMap stylesheet to use fill-opacity for country hover effects while preserving current fill colors and normal white borders.
Miscellaneous — Require complete, non-fuzzy translations for all distributed locales.
Miscellaneous — Update readme.txt

= 8.45.134 =
Build the initial WordPress.org archive
