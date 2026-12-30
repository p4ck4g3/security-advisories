# Security advisories

Public security advisories for open-source packages that I reported (or contributed to as analyst),
published by the projects' maintainers through GitHub Security Advisories.

The main table lists only advisories the maintainers have already published. Reports the maintainers
made public without an advisory are in a [separate section](#public-without-an-advisory). Reports still
under coordinated disclosure are not included until they are public.

| Published | Package | Advisory | Severity | Vulnerable | Patched | Credit |
|---|---|---|---|---|---|---|
| 2026-12-30 | `passlib`, `libpass` (PyPI) | [GHSA-g5mc-xhv5-hcc3](https://github.com/notypecheck/passlib/security/advisories/GHSA-g5mc-xhv5-hcc3)<br>passlib: new TOTP keys and salts hold less than half of the random bits they should | Medium | `passlib >= 1.5, <= 1.9.6`<br>`libpass >= 1.7.5, <= 1.9.6` | `1.10.0` [⁴](#note-4) | Reporter |
| 2026-12-24 | `nokogiri` (RubyGems) | [GHSA-v6f4-g4fj-6x42](https://github.com/sparklemotion/nokogiri/security/advisories/GHSA-v6f4-g4fj-6x42)<br>Quadratic parse time in `DocumentFragment.parse` without a context node | Medium | `< 1.19.8` | `1.19.8` | Reporter |
| 2026-12-23 | `puma` (RubyGems) | [GHSA-g9rf-rjhq-wqqj](https://github.com/puma/puma/security/advisories/GHSA-g9rf-rjhq-wqqj) / [CVE-2026-162730](https://www.cve.org/CVERecord?id=CVE-2026-162730)<br>Chunked request bodies with very small chunks allow one client to stall other connections | High | `< 7.2.5`<br>`>= 8.0.0, < 8.0.6`<br>`>= 8.1.0, < 8.1.5`<br>`>= 8.2.0, < 8.2.1` | `7.2.5`<br>`8.0.6`<br>`8.1.5`<br>`8.2.1` | Reporter |
| 2026-12-21 | `axios` (npm) | [GHSA-vwp8-gcp6-rrjw](https://github.com/axios/axios/security/advisories/GHSA-vwp8-gcp6-rrjw) / [CVE-2026-144328](https://www.cve.org/CVERecord?id=CVE-2026-144328)<br>Axios Node.js HTTP adapter uses proxy environment variables inherited from a polluted Object.prototype | High | `>= 1.0.0, <= 1.21.0`<br>`>= 0.14.0, <= 0.34.0` | `1.22.0`<br>`0.36.0` | Reporter [³](#note-3) |
| 2026-12-21 | `carrierwave` (RubyGems) | [GHSA-563m-v72w-m489](https://github.com/carrierwaveuploader/carrierwave/security/advisories/GHSA-563m-v72w-m489)<br>carrierwave: content_type_allowlist approves a type the stored file is never served as (stored XSS on File storage) | Medium | `< 3.1.5`<br>`>= 4.0.0.beta, < 4.0.0.rc2` | `3.1.5`<br>`4.0.0.rc2` | Reporter |
| 2026-12-21 | `carrierwave` (RubyGems) | [GHSA-r5h3-w88f-vgwr](https://github.com/carrierwaveuploader/carrierwave/security/advisories/GHSA-r5h3-w88f-vgwr)<br>CarrierWave remote URL download reads the whole body into memory and the cache before size_range is checked | Medium | `< 3.1.5`<br>`>= 4.0.0.beta, < 4.0.0.rc2` | `3.1.5`<br>`4.0.0.rc2` | Reporter |
| 2026-12-19 | `excon` (RubyGems) | [GHSA-fr63-34gf-g4xj](https://github.com/excon/excon/security/advisories/GHSA-fr63-34gf-g4xj)<br>excon: a server can keep a client busy for minutes with repeated headers, ignoring :timeout | Medium | `<= 1.16.0` | `1.17.0` | Reporter |
| 2026-12-19 | `rails_admin` (RubyGems) | [GHSA-qwcw-956x-6245](https://github.com/railsadminteam/rails_admin/security/advisories/GHSA-qwcw-956x-6245)<br>rails_admin: an update the authorization refuses leaves its association changes written | Medium | `>= 2.0.0.rc, <= 3.3.1`<br>`>= 4.0.0.beta, < 4.0.0.rc2` | `3.3.2`<br>`4.0.0.rc2` | Reporter |
| 2026-12-19 | `rails_admin` (RubyGems) | [GHSA-qj9h-wg43-pvm5](https://github.com/railsadminteam/rails_admin/security/advisories/GHSA-qj9h-wg43-pvm5)<br>rails_admin: the history pages, and an empty policy scope on Mongoid, show records outside the user's authorization scope | Medium | `<= 3.3.1`<br>`>= 4.0.0.beta, < 4.0.0.rc2` | `3.3.2`<br>`4.0.0.rc2` | Reporter |
| 2026-12-13 | `down` (RubyGems) | [GHSA-853h-j857-jr2j](https://github.com/janko/down/security/advisories/GHSA-853h-j857-jr2j)<br>Down::NetHttp: max_size does not limit redirects, so one URL can use gigabytes of memory | Medium | `>= 6.1.0, <= 6.1.2` | `6.1.3` | Reporter |
| 2026-12-13 | `protocol-rack` (RubyGems) | [GHSA-rqf6-ghmm-r36j](https://github.com/socketry/protocol-rack/security/advisories/GHSA-rqf6-ghmm-r36j)<br>Failed `rack.input` read leaves HTTP/1 connections open, allowing connection and memory exhaustion. | High | `< 0.23.1` | `0.23.1` | Reporter |
| 2026-12-11 | `rodauth-rails` (RubyGems) | [GHSA-qfc7-5qm2-73gf](https://github.com/janko/rodauth-rails/security/advisories/GHSA-qfc7-5qm2-73gf) | Medium | `<= 2.2.3` | `2.2.4` | Reporter |
| 2026-12-09 | `alchemy_cms` (RubyGems) | [GHSA-5p8g-6282-pjfh](https://github.com/AlchemyCMS/alchemy_cms/security/advisories/GHSA-5p8g-6282-pjfh)<br>Missing authorization on the admin Files and Menus pages discloses draft and members-only pages | Medium | `>= 7.4.16, < 8.3.13`<br>`>= 8.4.0, < 8.4.8` | `8.3.13`<br>`8.4.8` | Reporter |
| 2026-12-07 | `avo` (RubyGems) | [GHSA-pr58-cqg9-j6fc](https://github.com/avo-hq/avo/security/advisories/GHSA-pr58-cqg9-j6fc)<br>Stored XSS through field help text on Avo 4 | Medium | `>= 4.0.0.beta.1, < 4.5.1` | `4.5.1` | Reporter |
| 2026-12-07 | `avo` (RubyGems) | [GHSA-763x-5938-qwp2](https://github.com/avo-hq/avo/security/advisories/GHSA-763x-5938-qwp2)<br>Stored XSS through the action name in the Actions dropdown | Medium | `>= 3.5.6, < 3.35.2`<br>`>= 4.0.0.beta.1, < 4.5.2` | `3.35.2`<br>`4.5.2` | Reporter |
| 2026-12-07 | `avo` (RubyGems) | [GHSA-588g-rm6g-9xrw](https://github.com/avo-hq/avo/security/advisories/GHSA-588g-rm6g-9xrw)<br>Create-through-parent params write belongs_to foreign keys past `disabled:` and `attach_scope` | Low | `>= 1.20.0, < 3.35.3`<br>`>= 4.0.0.beta.1, < 4.5.3` | `3.35.3`<br>`4.5.3` | Reporter |
| 2026-12-06 | `http` (RubyGems) | [GHSA-ghqf-g6r6-74qp](https://github.com/httprb/http/security/advisories/GHSA-ghqf-g6r6-74qp)<br>apply_cookies sends every jar cookie on a cross-origin redirect, leaking session cookies | Medium | `>= 6.0.0, < 6.0.5` | `6.0.5` | Analyst [¹](#note-1) |
| 2026-12-06 | `shrine` (RubyGems) | [GHSA-fwrf-4qxv-qph3](https://github.com/shrinerb/shrine/security/advisories/GHSA-fwrf-4qxv-qph3)<br>shrine derivation_endpoint: options read from an unsigned GET body bypass the URL signature (expiry, and with `upload: true` on FileSystem, overwrite / read of other stored files) | High | `>= 2.15.0, < 3.12.1` | `3.12.1` | Reporter |
| 2026-12-06 | `mini_magick` (RubyGems) | [GHSA-5hp9-2p37-89mq](https://github.com/minimagick/minimagick/security/advisories/GHSA-5hp9-2p37-89mq)<br>Tool#stack dispatches hash keys as Ruby methods, allowing code execution | High | `>= 4.11.0, <= 5.4.0` | `5.4.1` | Reporter [²](#note-2) |
| 2026-12-06 | `sequel` (RubyGems) | [GHSA-5943-vhvr-v4cv](https://github.com/jeremyevans/sequel/security/advisories/GHSA-5943-vhvr-v4cv)<br>Sequel::Model decimal values from forms expand exponent strings into huge SQL literals | Medium | `<= 5.111.0` | `5.111.1` | Reporter |
| 2026-11-30 | `ai-cache` (Higress plugin) | [GHSA-qm3q-7mqj-v688](https://github.com/higress-group/higress/security/advisories/GHSA-qm3q-7mqj-v688)<br>Higress ai-cache: default vector threshold accepts any cached answer, leaking one consumer's data to every other consumer | Medium | `<= 2.0.3` | `2.0.4` | Reporter |
| 2026-11-27 | `@letoribo/mcp-graphql-enhanced` (npm) | [GHSA-9826-j357-9v6x](https://github.com/letoribo/mcp-graphql-enhanced/security/advisories/GHSA-9826-j357-9v6x)<br>Credential leak: configured HEADERS are sent to any GraphQL endpoint a tool call names | Medium | `>= 4.15.0, <= 4.18.0` | `5.0.0` | Reporter |
| 2026-11-25 | `avo` (RubyGems) | [GHSA-m2gp-mw28-29mh](https://github.com/avo-hq/avo/security/advisories/GHSA-m2gp-mw28-29mh)<br>Stored XSS through the radio field's index and show pages on Avo 3 | High | `>= 3.14.1, < 3.34.4`<br>`>= 4.0.0.beta.1, < 4.0.0.beta.17` | `3.34.4`<br>`4.0.0.beta.17` | Reporter |

Notes:

1. <a id="note-1"></a>**Duplicate, co-credited.** The issue was first reported by [@NotAFlightRisk](https://github.com/NotAFlightRisk). My independent report was closed as a duplicate, and the maintainers added me to this advisory as analyst.
2. <a id="note-2"></a>**Moved upstream.** I reported this to `image_processing`. The maintainer fixed the root cause in `mini_magick` and published the advisory there, crediting me as reporter.
3. <a id="note-3"></a>**Duplicate, co-credited.** The issue was first reported by [@blah-blah-cell](https://github.com/blah-blah-cell). My report was closed as a duplicate, and the maintainers added me to this advisory as reporter.
4. <a id="note-4"></a>**Patched version.** The advisory lists no patched version. The maintainer's [1.10.0 release notes](https://github.com/notypecheck/passlib/releases/tag/1.10.0) state that the fix is included.

## Public without an advisory

Reports of mine that the maintainers disclosed in a public pull request, crediting me, without publishing
a security advisory.

| Public since | Package | Fix | Vulnerable | Patched | Credit |
|---|---|---|---|---|---|
| 2026-12-28 | `python-hcl2` (PyPI) | [amplify-education/python-hcl2#379](https://github.com/amplify-education/python-hcl2/pull/379)<br>`hq` restricted evaluator sandbox escape allows arbitrary Python execution, and `::` in a query activates the evaluator without a flag | `8.3.0` | Not released yet (merged 2026-12-28) | Reporter |

## Duplicates (already fixed)

Reports of mine that were closed as duplicates of an earlier report and are fixed in a released version.
I am not credited on these (except where noted); they are listed for the record only.

| Fixed | Package | Advisory / fix | Patched | Note |
|---|---|---|---|---|
| 2026-11-12 | `actionview` (RubyGems) | [GHSA-68p9-83h6-5wpj](https://github.com/advisories/GHSA-68p9-83h6-5wpj) / [CVE-2026-126069](https://www.cve.org/CVERecord?id=CVE-2026-126069) | `8.0.5.2`<br>`8.1.4.1` | Closed as a duplicate: another researcher reported it first. |

Machine-readable lists: [advisories.json](advisories.json), [no-advisory.json](no-advisory.json), [duplicates.json](duplicates.json).
