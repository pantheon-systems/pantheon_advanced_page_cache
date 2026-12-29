# Pantheon Advanced Page Cache

[![CircleCI](https://circleci.com/gh/pantheon-systems/pantheon_advanced_page_cache.svg?style=svg)](https://circleci.com/gh/pantheon-systems/pantheon_advanced_page_cache)
[![Actively Maintained](https://img.shields.io/badge/Pantheon-Actively_Maintained-yellow?logo=pantheon&color=FFDC28)](https://pantheon.io/docs/oss-support-levels#actively-maintained-support)


Pantheon Advanced Page Cache module is a bridge between [Drupal cache metadata](https://www.drupal.org/docs/8/api/cache-api/cache-api) and the [Pantheon Global CDN](https://pantheon.io/docs/global-cdn/).

## Requirements

- PHP 8.1 or later (compatible with PHP 8.1, 8.3, 8.4, 8.5)
- Drupal 10, or 11

Just by turning on this module your Drupal site will start emitting the HTTP headers necessary to make the Pantheon Global CDN aware of data underlying the response. Then, when the underlying data changes (nodes and taxonomy terms are updated, user permissions changed) this module will clear only the relevant pages from the edge cache.

This module has no configuration settings of its own, just enable it and it will pass along information already present in Drupal 8 to the Global CDN.

If you want to take finer grain control of how Drupal is handling it's cache data (in ways that will interact with both the Global CDN and internal Drupal caches) consider using [Views Custom Cache Tags](https://www.drupal.org/project/views_custom_cache_tag) and [Cache Control Override](https://www.drupal.org/project/cache_control_override).

## Module Incompatibilities

### Big Pipe Module

The **Big Pipe** module is incompatible with Pantheon Advanced Page Cache. Both modules handle page rendering and caching differently, and Big Pipe can interfere with the advanced caching mechanisms provided by this module.

**Warning:** Enabling Big Pipe alongside Pantheon Advanced Page Cache can cause fatal errors, such as 504 Gateway Timeout errors, and may break your site. Do not use these modules together.

**Recommendation:** Big Pipe module should not be enabled on Pantheon, even in absence of Pantheon Advanced Page Cache. Big Pipe requires that web results be streamed to the browser, which Pantheon does not support.

If Big Pipe is enabled, an error will be shown on the Drupal status report page (`/admin/reports/status`) warning about the incompatibility and risk of fatal errors. You must disable or uninstall Big Pipe manually.

## Debugging

By default, Pantheon's infrastructure strips out the `Surrogate-Key` response header before responses are served to clients. The contents of this header can be viewed as `Surrogate-Key-Raw` by adding on a debugging header to the request.

A direct way of inspecting headers is with `curl -I`. This command will make a request and show just the response headers. Adding `-H "Pantheon-Debug:1"` will result in `Surrogate-Key-Raw` being included in the response headers. The complete command looks like this:

 `curl -IH "Pantheon-Debug:1" https://dev-cache-tags-demo.pantheonsite.io/`

 Piping to `grep` will filter the output down to just the `Surrogate-Key-Raw` header:

`curl -IH "Pantheon-Debug:1" https://dev-cache-tags-demo.pantheonsite.io/ | grep -i Surrogate-Key-Raw`

## Changing Listing Tags

Prior to the 1.2 release, this module would change the cache tags used on default listings.
This changing of was done to make cache hits more likely but resulted in [confusing cache clearing behavior](https://www.drupal.org/project/pantheon_advanced_page_cache/issues/2944229).
Sites that installed this module prior to 1.2 should uninstall and reinstall or run this command to update their settings.

```
terminus drush [MACHINE-NAME-OF-SITE].[ENV-NAME] -- config:set pantheon_advanced_page_cache.settings --input-format=yaml   "override_list_tags" "false"
```

## Limit on header size

Pantheon's nginx configuration limits total header size to 32k.
This module caps the `Surrogate-Key` at 25,000 bytes to minimize the chances that a very long `Surrogate-Key` header combines with other long headers to trigger a 502 error.
This limit can be reached if your site renders thousands of entities in a single response.
You will see warning messages in your log directing you to [the issue queue](https://www.drupal.org/project/pantheon_advanced_page_cache/issues/2973861) if this limit is reached.

## Override Surrogate Key Header Limit

For your local environment, you can override the surrogate key header limit, which defaults to 25,000 bytes, by adding the following line to your site's settings.php file and adjusting the value as needed. Note that the maximum value is capped at 25,000 bytes.

`$config['pantheon_advanced_page_cache.settings']['surrogate_key_header_limit'] = 10000;`

## Feedback and collaboration

For real time discussion of the module find Pantheon developers in our [Power Users Slack channel](https://pantheon.io/docs/power-users/). Bug reports and feature requests should be posted in [the drupal.org issue queue.](https://www.drupal.org/project/issues/pantheon_advanced_page_cache?categories=All) For code changes, please submit pull requests against the [GitHub repository](https://github.com/pantheon-systems/pantheon_advanced_page_cache) rather than posting patches to drupal.org.

## drupal.org mirror

Every branch pushed to GitHub is mirrored to drupal.org by `.github/workflows/mirror.yml`, which only pushes and never deletes. When you delete a feature branch on GitHub (for example after a merge), the mirrored copy stays on drupal.org, so prune it afterwards with [`prune-dorg-branches.sh`](https://github.com/pantheon-systems/scratchpad/blob/main/pwtyler/site-5788-dorg-mirror-cleanup/prune-dorg-branches.sh). Run `prune-dorg-branches.sh pantheon_advanced_page_cache pantheon_advanced_page_cache` for a dry-run list of stale branches; actually deleting them needs drupal.org maintainer access.

If the mirror push is rejected as non-fast-forward, the drupal.org branch has diverged from GitHub (for example after a force push). The mirror will keep failing for that branch until a drupal.org maintainer deletes or resets it.
