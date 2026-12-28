---
title: LinkAce v2 Changelog
---

{{< alert type="info" >}}
**LinkAce is temporarily entering a maintenance-only phase.** There will be no new features or enhancements in the near future. Read more: https://github.com/Kovah/LinkAce/discussions/1224
{{</ alert >}}

## 2.7.0

_Released at 2026-12-28_

{{< alert type="warning" >}}
**Check the requirements before you upgrade.** LinkAce now needs PHP 8.3 or newer, and there are no Docker images for ARM v7 (32-bit ARM) anymore. If you use the Helm chart, read the [upgrade notes for chart version 1.2.0](https://github.com/Kovah/LinkAce/blob/2.x/deploy/README.md#upgrading-to-chart-version-120) first.
{{</ alert >}}

### Changed requirements

- **Support for PHP 8.2 was dropped. LinkAce only supports PHP 8.3 to 8.6.**
- **Docker images are only available for AMD64 and ARM64. Support for ARM v7 was dropped.**

### Changes for SSO users

- If SSO is enabled, users can no longer change their own email address. Administrators can still change it in the user management.
- The first time an existing account is connected to an SSO provider, its password, two-factor authentication and API tokens are removed and all other sessions end. Affected users see a message and have to create new API tokens if they need them.

{{< alert type="warning" >}}
**Using SSO, or planning to enable it?** Check the audit log for email address changes you do not recognize. Before this version, users could set an address that belongs to somebody else and wait for that person's first SSO login. Addresses that were changed earlier are not reset.
{{</ alert >}}

### Security fixes

- Fixed an account hijacking issue where the first SSO login of a user could be connected to another user's account that had claimed the same email address. See the changes for SSO users above.
- Fixed a cross-site scripting issue in the simple link list, where a prepared link URL could run scripts.
- Database settings entered during the setup are now escaped, which prevents that the `APP_KEY` can be sent to a foreign database server.
- Once an admin account exists, all remaining setup steps except the final page are closed.
- The history of links, lists and tags is now only visible to their owner, as it could contain values from a time when the entry was private.
- The link edit form no longer shows private lists and tags of other users.
- System API tokens now only receive the lists and tags of links if they have the `lists.read` and `tags.read` abilities. Integrations without these abilities no longer get the `lists` and `tags` fields.
- Blocked users can no longer open the bookmarklet with an existing session.
- Thumbnail URLs can no longer add custom CSS to link pages.
- The import queue page now only processes the import jobs of the current user.

### Bug fixes and other improvements

- New tags and lists are now kept if the link form fails validation by @jayhemnani9910 ({{<issuelink 938>}})
- HTML entities in URLs, titles and tags are now decoded when importing bookmarks by @jayhemnani9910 ({{<issuelink 1199>}})
- Guests can now see the full link description in the detailed view by @aaqilmohamedkt ({{<issuelink 989>}})
- Helm chart: Values containing an equals sign, such as the `APP_KEY`, are no longer lost. ({{<issuelink 1201>}})
- Helm chart: Backups are now always stored on the backup volume. ({{<issuelink 1202>}})
- Fixed mixed up translations for backup notifications in the Docker image.
- The Docker base image now uses PHP 8.5.14.
- LinkAce now uses Laravel 13, and all other dependencies were updated.

## 2.6.5

_Released at 2026-12-13_

### Security fixes

- System API tokens now also respect their granted abilities in the bulk edit and bulk delete endpoints and in the tag and list search.
- Fixed an information disclosure issue where tag and list pages showed private tags of other users on links. Guest pages no longer show internal tags either.
- If SSO is enabled and `REGULAR_LOGIN_DISABLED` is set to `true`, LinkAce now refuses password logins and password resets. Before, the login form was only hidden. If your SSO provider is unavailable, set `REGULAR_LOGIN_DISABLED=false` to use password logins again.
- Fixed a cross-site scripting issue in the warning about possible duplicates after adding a link. All notification messages are now escaped.
- The invitation token is now only accepted as text during registration, which prevents a bypass of the token check on MySQL and MariaDB.
- Changing or resetting your password now also ends other sessions for the Atom feeds and the bookmarklet.

## 2.6.4

_Released at 2026-11-21_

### Security fixes

- System API tokens now always respect their granted abilities, including for entities owned by the system user, the trash endpoints, and creating lists, tags and notes.
- Changing or resetting your password now ends all other sessions.
- Private lists and tags of other users can no longer be used as search filters to find out which links they contain.
- Usernames now stay unique when updating the profile or logging in via SSO. If the name from the SSO provider is already taken, existing users keep their name and new users get a number appended.

### Bug fixes and other improvements

- Fixed the sort direction on list, tag and guest pages by @jayhemnani9910 ({{<issuelink 1184>}})
- Saving a link with an empty title now shows a validation error instead of a server error by @jayhemnani9910 ({{<issuelink 1185>}})
- Fixed a JavaScript error on the dashboard caused by the URL field. ({{<issuelink 1186>}})
- Fixed a missing translation in the link history. ({{<issuelink 1171>}})
- The setup can no longer be completed without an admin account.
- Dependencies were updated.

## 2.6.3

_Released at 2026-10-21_

### Security fixes

- The web setup no longer opens when the database is unreachable. It is now only available if the database is reachable but LinkAce was not set up yet.
- The setup no longer shows the configured database password in the form. Leave the field empty to keep the existing password.

### Bug fixes and other improvements

- The error page now hints at a missing SQLite database file during the first setup.
- The Docker base image now uses PHP 8.5.12.
- Dependencies were updated.

## 2.6.2

_Released at 2026-10-07_

{{< alert type="warning" >}}
**Using SSO? Check your email verification.** LinkAce links a provider login to an existing account by email address. If your provider lets users set an unverified address, they can take over the account using it. Set `SSO_REQUIRE_VERIFIED_EMAIL=true` if your provider supports it, see [the details]({{< relref path="docs/v2/configuration/sso-oauth-oidc.md#email-address-verification" >}}).
{{</ alert >}}

### Security fixes

- Fixed a remote code execution vulnerability in the setup process, where the SQLite database path could be used to inject additional configuration options into the `.env` file.
- Fixed a server-side request forgery (SSRF) issue where private and internal IP addresses could still be reached during metadata fetching, because the validator and the HTTP client resolved hostnames separately. Validated addresses are now pinned into the request, and resolution failures block the request instead of allowing it.
- Fixed an information disclosure issue where the import queue overview showed the import jobs of all users instead of only the current user's jobs.
- Fixed an information disclosure issue where private tags and lists of other users could appear in link listings, search results, the link edit form and the link history.
- Fixed an information disclosure issue where a note could be moved to another user's link, exposing that link's private URL and title in the trash.
- Password reset links are now always generated from the configured `APP_URL` and can no longer be redirected to an attacker-controlled host.
- Two-factor recovery codes are now only displayed after the user confirms their password, so a stolen session can no longer be turned into a permanent two-factor bypass.
- The two-factor authentication challenge is now rate-limited, which prevents brute forcing of one-time codes.
- Invitation-based registration now binds the registration to the invited email address and invalidates the invitation immediately, so a single invitation can no longer be used for arbitrary email addresses or for multiple accounts.
- Admin-issued API tokens are now correctly checked against their granted permissions for link search, link notes, feeds, link checks and the link listings of lists and tags.
- User settings are now validated, which prevents HTML injection through the date and time format settings and a permanent lockout caused by an invalid locale or timezone.
- An invalid locale can no longer break the administration audit log. All audit modifiers now handle unknown values, and the guest and general system settings forms validate their actual fields again, so `cron_token` and `setup_completed` are no longer writable through them.
- Unauthenticated requests now have a maximum page size. Previously `per_page=0` returned all available items in a single response, which could be used to exhaust server resources.

### Bug fixes and other improvements

- docs: Offer private vulnerability reporting in the issue chooser by @MrBeldum ({{<issuelink 1166>}})
- Fix bookmark import rejected for valid HTML exports (libmagic MIME misdetection) by @lihe6666 ({{<issuelink 1160>}})
- The internal search now uses pagination correctly. ({{<issuelink 1152>}})
- Fixed an error page when viewing the trash with a note whose link was deleted as well, and fixed restoring such a note.
- Dependencies were updated.

## 2.6.1

_Released at 2026-08-03_

- Fixed a server-side request forgery (SSRF) issue where private/internal IP addresses could still be reached during metadata fetching due to inconsistent DNS resolution between the validator and the HTTP client.
- Fixed a CSV formula injection vulnerability in the bookmark export feature that could allow malicious spreadsheet formulas embedded in a link's title or description to execute when the exported file was opened.
- Fixed a stored XSS vulnerability where javascript: URLs could bypass URL validation during bookmark import and execute when a user clicked the imported link.
- Fixed a stored XSS vulnerability in Markdown-rendered links that could be used to trick an administrator into creating and leaking a privileged system API token.
- Fixed an information disclosure issue where HTML bookmark exports could reveal the names of private tags belonging to other users.

## 2.6.0

_Released at 2026-07-03_

### A new Search System for LinkAce

LinkAce now features a completely rebuilt search system with pluggable backends. Choose between lightweight database search (default, no setup required) or Meilisearch for advanced full-text search with typo tolerance and better ranking. Both options support filtering by tags and lists. Database search works out of the box; to use Meilisearch, configure it alongside LinkAce, run `php artisan search:setup`, and then `php artisan search:rebuild` to index your links. Administrators can also rebuild search indexes via a new button in System Settings. See the [upgrade guide]({{< relref path="docs/v2/upgrade/index.md#to-version-260" >}}) for detailed instructions.

Guests can now search through publicly shared links without an account. Guest search respects your existing privacy settings—only content marked as public appears to visitors.

### New Languages

- Added Czech (Čeština) translation, thanks to tomo90!
- Added Ukrainian (Українська) translation, thanks to tolik8
- Added Vietnamese (Tiếng Việt) translation, thanks to Dzung Do

### Bug fixes and other improvements

- Kubernetes Helm chart now includes Meilisearch deployment
- Improved data validation in link repository
- Fixed handling of model relationships after stores and updates
- Enhanced visibility and privacy controls
- Better database configuration compatibility
- Updated all dependencies to latest stable versions
- Expanded automated test coverage for search functionality
- Mass assignment of user IDs through the API is no longer possible
- It is no longer possible to find out other users private links through probing with the bookmarks importer
- Users are not correctly authenticated when viewing link feeds for lists and tags

## 2.5.8

_Released at 2026-06-06_

- Dependencies were updated.

## 2.5.7

_Released at 2026-05-25_

- Security fixes:
  - API: The bulk-submitting of links now properly disallows `javascript:` in URLs
- Dependencies were updated.

## 2.5.6

_Released at 2026-05-10_

- **Security fixes:**
  - Users are now prohibited from editing other users entities.
  - User names are now properly escaped in activity logs.
  - Line breaks are now disallowed in database configurations during the setup process.
- LinkAce now provides a `TRUSTED_HOSTS` .env configuration variable that can be used to change which hostnames are allowed for accessing your instance.
- There is now a debug command (`php artisan debug`) which shows essential configuration parameters.
- Dependencies were updated.

## 2.5.5

_Released at 2026-04-12_

- Links are now re-checked after 2 weeks if they are broken. The number of weeks can be configured using the `BROKEN_LINK_RECHECK_INTERVAL_WEEKS` .env setting. ({{<issuelink 1093>}})
- The broken status of links is now rest if the URL is changed. ({{<issuelink 1092>}})
- Migration from Laravel Mix to Vite for CSS and JS.
- Update of dependencies

## 2.5.4

_Released at 2026-04-03_

### Important Changes

{{< alert type="danger" >}}
**LinkAce now requires you to add `APP_URL=https://my-linkace-domain.com` to your .env file or alternatively to your docker compose file.**

Replace `https://my-linkace-domain.com` with the actual URL of your LinkAce instance.
{{</ alert >}}

This is needed to mitigate a possible security issue if you don't have trusted proxies configured, which is the default for LinkAce. Not adding this setting will break some features such as password reset emails.

#### Other changes

- Private IPs and hostnames are now checked during the link checks.
- Updated dependencies


## 2.5.3

_Released at 2026-03-24_

- Private notes are no longer visible to internal users.
- Requests to private IP ranges are blocked on IP and hostname level.
- Several updates for dependencies, including security fixes.

## 2.5.2

_Released at 2026-03-08_

- **Change of default behavior**: due to possible security concerns, meta generation is now disabled by default for internal IP ranges (e.g. 192.168.x.x). You can enable this again by adding `META_ALLOW_PRIVATE_IP_RANGES=true` to your .env file.
- Private tags or lists from other users can no longer be added to your links by using internal IDs.
- Several updates for dependencies, including security fixes.

## 2.5.1

_Released at 2026-02-12_

- Fixes an issue where the web setup for SQLite could not be completed. ({{<issuelink 1066>}})

## 2.5.0

_Released at 2026-02-08_

- **Support for PHP 8.1 was dropped. LinkAce only supports PHP 8.2 to 8.5.**

## 2.4.3

_Released at 2026-02-08_

- Security patch: RSS feeds now contain proper escaping of HTML and XML.
- Minor dependency updates, including security patches.

## 2.4.2

_Released at 2025-12-18_

- Sorting of lists and tags by link count was fixed.  ({{<issuelink 1047>}})
- A password can now be passed when registering a new user via CLI.  ({{<issuelink 1046>}})
- Minor dependency updates, including security patches.

## 2.4.1

_Released at 2025-11-21_

- LinkAce now officially supports PHP 8.5.
- Minor dependency updates, including possible security patches.

## 2.4.0

_Released at 2025-10-24_

- **Important security patches, please update as soon as possible**:
    - Sharing of links is now properly escaped within the application, preventing XSS attacks
    - RSS feeds no longer contain private links.
    - Private links are no longer exported in HTML exports.
    - Minor change: LinkAce won't fetch keyword suggestions for tags from private and reserved IP addresses like `192.168.x.x` or `10.72.x.x`.
    - Permission checks of system tokens were corrected to reflect the actual API usage, not the in-browser UI.
- Private RSS feeds can be accessed by using `?api_token=3|tq3K7r...` within the URL again ({{<issuelink 1034>}})
- Filter tags by search in the tags overview @Alitindrawan24 ({{<issuelink 1028>}})
- System tokens don't fail while updating links via the API anymore ({{<issuelink 1013>}})
- System tokens are now able to properly delete entities via the API
- Lists and tags starting with numbers like `10 best Soup recipes` are correctly parsed in the List and Tags select while adding Links ({{<issuelink 1017>}})
- Dependencies were updated.

## 2.3.1

_Released at 2025-09-16_

- Fix for disabling TLS verification for SMTP connections ({{<issuelink 1012>}})
- Minor security fix: user names are only allowed to have alpha-numeric characters and dashes.
- Dependencies were updated.

## 2.3.0

_Released at 2025-09-07_

- Allow more configuration options for connecting to the database via SSL, see [.env Settings]({{< relref path="docs/v2/configuration/env-settings.md" >}}) for details ({{<issuelink 949>}})
- Improvement for handling existing (even trashed)  links during adding or editing links ({{<issuelink 1004>}})
- Improve handling of non-existing links, lists or tags for Postgres databases ({{<issuelink 1005>}})
- Adding new tags or lists correctly takes default privacy settings into account ({{<issuelink 1001>}}))
- Link sharing button is removed when no sharing services are enabled ({{<issuelink 991>}}))
- New option for OIDC logins: SSO_OIDC_VERIFY_JWT which enables JWT verification and now defaults to true
- Dependencies were updated

## 2.2.0

_Released at 2025-08-31_

- Allow disabling TLS/SSL verification when using SMTP for sending mails ({{<issuelink 986>}}
- Selecting tags or lists now prefer existing entries instead of creating new ones ({{<issuelink 992>}}
- Allow users to search shared links by @KobyW in {{<issuelink 976>}}
- Fix markdown rendering in link lists by using formatted_description attribute in {{<issuelink 994>}}
- Add comprehensive GitHub Copilot instructions for LinkAce development in {{<issuelink 996>}}
- LinkAce now uses the official Redis docker image instead of the Bitnami one, as Bitnami deprecated their images.
- Dependencies were updated

## 2.1.9

_Released at 2025-07-14_

- Fixes a minor security issue where existing links could be updated with Javascript code.
- Dependencies were updated.

## 2.1.8

_Released at 2025-06-19_

- Tag and List relations are now properly removed for deleted Links. ({{<issuelink 941>}})
- Dependencies were updated.

## 2.1.7

_Released at 2025-03-27_

- Links can now properly be sorted on the details page of Lists. ({{<issuelink 941>}})
- Minor fixes and adjustments for the SQLite web setup.
- Dependencies were updated.

## 2.1.6

_Released at 2025-03-21_

- Fixes the search after it was not working correctly when searching with tags or lists

## 2.1.5

_Released at 2025-03-20_

- The SSO login is now correctly shown in when using the bookmarklet. Thanks to [@geoffholden](https://github.com/geoffholden) for his first contribution. {{<issuelink 932>}}
- Handling of tag and list selects was overhauled to fix ghost-tags being created during bulk-editing. ({{<issuelink 936>}})
- The setup now uses psql instead of pg_restore for Postgres databases for better compatibility.
- Minor design fixes.
- Dependencies were updated.


## 2.1.4

_Released at 2025-02-26_

- **The API now validates `content-type` and `accept` headers for POST, PATCH and DELETE requests.** Those headers were required for the API to work properly, so client should send them already. If you run into issues where LinkAce responds with `415` HTTP errors, please make sure that your client properly sets the required `content-type` and `accept` headers. Thanks to [@prplecake](https://github.com/prplecake) for his awesome debugging and contribution. {{<issuelink 885>}}
- Internal or private links are now properly displayed on tag and list pages. ({{<issuelink 914>}})
- The setup handles database passwords with special characters now. ({{<issuelink 927>}})
- Permissions for the `storage` directory were adjusted for Docker and PHP release packages. ({{<issuelink 879>}})
- Dependencies were updated.

## 2.1.3

_Released at 2025-02-16_

- Fixes the 2.1.2 release.


## 2.1.2

_Released at 2025-02-15_

- Adds Bluesky as a sharing option. ({{<issuelink 909>}})
- Fixes issue with sorting links on tag or list pages randomly.
- You can now configure some more advanced settings via the .env file. See [.env Settings]({{< relref path="docs/v2/configuration/env-settings.md" >}}) for more details.


## 2.1.1

_Released at 2025-02-11_

- Fixes critical issue where links were deleted when bulk-deleting tags. ({{<issuelink 897>}})
- Fixes and issue where bulk-editing tags or lists for links resulted in an unexpected behavior. ({{<issuelink 905>}})
- Links are now properly displayed when viewing lists of another user. ({{<issuelink 902>}})
- Adds missing `SSO_KEYCLOAK_BASE_URL` to the configuration ({{<issuelink 904>}})
- Dependencies were updated.


## 2.1.0

_Released at 2025-02-06_

- Adds a new unversioned API endpoint which returns the current supported API version. ({{<issuelink 892>}})
  Details can be found in the [API docs]({{< param "ApiDocsV2" >}})
- Backups should now run again properly, caused due to the handling of disabled notifications.
- Fixes issue with tags and lists in guest mode where the controller crashed due to incorrect URLs.
- Dependencies were updated.

## 2.0.0

_Released at 2025-01-31_

{{< alert type="warning" >}}
Please consult the [dedicated upgrade guide]({{< relref path="docs/v2/upgrade/from-v1.md" >}}) to update from LinkAce 1 to version 2.
{{</ alert >}}

### Support for multiple users

LinkAce now supports working with **multiple users**, which also includes a more advanced permission scheme as well as a new visibility setting for links, lists and tags ({{<issuelink 165>}})
  - Administrators can now control various system settings and invite new users.
  - Links, lists and tags can now be public, internal or private, which controls the visibility to the public as well as logged-in users.
  - Links, lists and tags are now displayed with the actual author so it's clear who added it.
  - Each user has its own API keys which can be used to work in the name of the user from third party applications. Additionally, admins can create system-wide API keys.
  - Link checks are now run for each user individually. Users only get notifications about broken oder unavailable links they own.

Additionally, LinkAce now supports **Single Sign On** with OAuth or OIDC. 12 providers are already built-in, including one generic OIDC provider. Please consult the [dedicated SSO setup guide]({{< relref path="docs/v2/configuration/sso-oauth-oidc.md" >}}) for more details.

### User Interface

- Overhaul of the user interface for a clearer structure, fewer inconsistencies and more readable lists. ({{<issuelink 553>}})
  - LinkAce now has three redesigned modes for displaying links: compact, detailed and as cards. This setting can be controlled directly from the interface, no settings are needed.
  - The main navigation bar was adjusted so users need fewer clicks.
  - Lists and tags are now loaded up-front when adding or editing links. This speeds up the process and allows near-instant searches. 
- Links, lists and tags can now be bulk-edited. ({{<issuelink 26>}})
- Meta information was added for all relevant pages so your browser now displays more information. Contributed by chrissawyerfan4. ({{<issuelink 494>}})
- The HTML templates now contain a lot of semantic and special CSS classes for easier customization. ({{<issuelink 437>}})
- Customize LinkAce with a custom logo text, additional footer link or a custom contact page. ({{<issuelink 862>}} {{<issuelink 863>}} {{<issuelink 864>}})

### Administration

- Audit logs were rewritten and now also log events on the system level. ({{<issuelink 467>}})
- There is a dedicated CLI command to test the email configuration. ({{<issuelink 500>}})
- Importing & Exporting
  - The import process was overhauled for better processing of large import files. Importing of links is now done in the background. ({{<issuelink 287>}}) 
  - A unique tag is added to all links processed during an import, to identify them later on. ({{<issuelink 757>}})
- Backups: you can now configure the hour when backups and cleaning tasks are started and disable any email notifications.

### Running LinkAce

- The Docker image for LinkAce was rewritten, is now based on the Caddy web server and runs rootless by default. ({{<issuelink 502>}})
- A Helm chart is available for easily deploying LinkAce to your Kubernetes cluster. ({{<issuelink 870>}})
- The setup was overhauled and now supports SQLite and PostgreSQL too. ({{<issuelink 831>}})
- The way settings are stored was completely rewritten and is now more solid for both system and user settings. ({{<issuelink 494>}})
- Lots of smaller corrections, adjustments and rewritten features to make LinkAce more stable.

### API

- Bulk editing for links, lists and tags is now available
- Bulk adding for links, lists and tags is now available

The complete API documentation can be found at [**api-docs.linkace.org**]({{< param "ApiDocs" >}}).

---

{{< alert type="info" >}}
Earlier releases can be found in the [changelog for version 1]({{< relref path="docs/v1/general/changelog.md" >}}).
{{</ alert >}}
