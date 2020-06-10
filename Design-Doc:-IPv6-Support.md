# Design Doc: IPv6 Support

## Objective

Add full IPv6 support to ddclient, including support for dual-stack systems.

## Background

ddclient's IPv6 support is limited:

  * Users can update either an IPv6 record or an IPv4 record for a host, not both.
  * If SSL is used for an HTTP request, IPv6 will be used if the remote host has a AAAA record, even if the user would rather use IPv4. This breaks `use=web` for IPv4 if the `web` URL's host has a AAAA record.
  * The `use=if` method only works if the user sets `if-skip` to something that skips over all IPv4 addresses in the output of `ifconfig` (or `ip`). If the output contains an IPv4 address after the IPv6 address then `use=if` cannot be used for IPv6.
  * There is no support for falling back to IPv4 if an IPv6 connection fails.
  * `use=if` does not filter out locally scoped or temporary IPv6 addresses.

Some attempts have been made to add more robust IPv6 support:

  * Debian's ddclient package applies a [patch](https://salsa.debian.org/debian/ddclient/-/blob/67a138aa3d98d70f01766123f58ef40e98693fd4/debian/patches/usev6.diff) that adds a new `usev6` option. The `usev6` option can be set to `ip` or `if`, but not any of the other strategies currently available for the `use` option (`web`, `cmd`, `fw`, `cisco`, `cisco-asa`). When set to `ip` or `if`, only IPv6 addresses are considered; IPv4 addresses are ignored. The patch does not change the behavior of the `use` option, so `use=web` or `use=cmd` can be used for IPv6 if pointed at something that only outputs an IPv6 address.
  * [ddclient-curl](https://github.com/astlinux-project/ddclient-curl) is a fork of ddclient that uses curl as the HTTP client (instead of ddclient's own homemade client) for more robust IPv6 support.
  * PR #40 is perhaps the most comprehensive attempt at adding full IPv6 support, but it was never merged and has since bit-rotted. There is renewed effort to rebase the changes and get them merged in. PR #40 adds new options and changes some existing options. The approach taken is to completely isolate IPv4 address detection from IPv6 address detection and require the update protocol callbacks to handle each type of address appropriately.

## Requirements

  * The mechanism for determining the current IPv4 address (the `use` option) must be independently configurable from the mechanism used to determine the current IPv6 address.
  * The user must be able to disable IPv4 address updates without affecting IPv6 updates.
  * The user must be able to disable IPv6 address updates without affecting IPv4 updates.
  * If HTTP polling is used for both IPv4 and IPv6 address discovery, the URL used to determine the IPv4 address (the `web` option) must be independently configurable from the URL used to determine the IPv6 address.
  * The use of IPv4 or IPv6 to update a record must be independent of the type of record (IPv4 or IPv6) being updated.
  * The user must be able to limit the update protocol to IPv4 or IPv6.
  * The callback for the update protocol must be given both addresses, even if only one of the two addresses has changed.
  * The callback for the update protocol must be told which addresses have changed.

### Nice-to-Haves

  * Unless configured otherwise, ddclient should first attempt to update via IPv6 and fall back to IPv4 if the IPv6 connection fails. This behavior can be added later; for now it is acceptable to keep the current behavior (use IPv6 without IPv4 fallback if there is a AAAA record, use IPv4 if there is no AAAA record).
  * Full backwards compatibility with existing config files and flags. The trade-off between migration burden and long-term usability should be carefully considered.
  
## Proposal

  * Track the IPv4 and IPv6 addresses separately.
  * Add new `usev4` and `usev6` settings that are like the current `use` setting except they only apply to IPv4 and IPv6, respectively.
      * `usev4` can be set to one of the following values: `ipv4`, `webv4`, `fwv4`, `ifv4`, `cmdv4`, `ciscov4`, `cisco-asav4`
      * `usev6` can be set to one of the following values: `ipv6`, `webv6`, `fwv6`, `ifv6`, `cmdv6`, `ciscov6`, `cisco-asav6`
  * Add new `ipv4`, `ipv6`, `webv4`, `webv6`, `ifv4`, `ifv6`, etc. settings that behave like their versionless counterparts except they only apply to IPv4 or IPv6. Deprecate the versionless counterparts, and change their behavior to influence the default value of the versioned options. (Example: Suppose `ifv4=ip`. If `ifv4` is not set then `if` is used.) Special notes:
      * The value of `ip` will only serve as the default for `ipv4` (or `ipv6`) if it contains an IPv4 (or IPv6) address.
      * There is currently an `ipv6` boolean setting. To preserve backward compatibility with existing configs, `ipv6` set to a boolean value is ignored (other than a warning).
  * Deprecate the `use` setting. Change `use=foo` to control the default for `usev4` and `usev6`:
      * If neither `usev4` nor `usev6` is set, then `use=foo` is equivalent to `usev4=foov4,usev6=foov6`.
      * If `usev4` is set but not `usev6`, then `use=foo` is equivalent to `usev6=foov6`.
      * If `usev6` is set but not `usev4`, then `use=foo` is equivalent to `usev4=foov4`.
      * If both `usev4` and `usev6` are set, then `use=foo` is ignored.
  * If neither `usev4` nor `use` is set, then the default value for `usev4` depends on other settings:
      * If `ipv4` is set then `usev4` defaults to `ipv4`.
      * Otherwise, if `ip` is set to an IPv4 address then `usev4` defaults to `ipv4`.
      * Otherwise, if `ifv4` is set then `usev4` defaults to `ifv4`.
      * Otherwise, if `if` is set then `usev4` defaults to `ifv4`.
      * Otherwise, if `cmdv4` is set then `usev4` defaults to `cmdv4`.
      * Otherwise, if `cmd` is set then `usev4` defaults to `cmdv4`.
      * Otherwise, if `webv4` is set then `usev4` defaults to `webv4`.
      * Otherwise, if `web` is set then `usev4` defaults to `webv4`.
      * Otherwise, if any of `fwv4`, `ciscov4`, or `cisco-asav4` is set then it is a fatal configuration error.
      * Otherwise, if any of `fw`, `cisco`, or `cisco-asa` is set then a warning is logged.
      * Otherwise, the IPv4 address is not monitored or updated.

    The same pattern applies to IPv6.

## Alternatives Considered

### Repurpose the existing settings for v4

Rather than create new `usev4`, `ifv4`, `cmdv4`, etc. settings, repurpose the existing `use`, `if`, `cmd`, etc. settings for IPv4.

Why this was rejected:
  * There is a usability advantage to the symmetry with the `v6` settings.
  * It is easier to remain compatible with existing configurations.

### Single `if` setting used for both `usev4=if` and `usev6=if`

The proposed design calls for separate `ifv4` and `ifv6` settings. If the user sets `usev4=if,usev6=if`, then the user most likely wants to use the same interface for both IPv4 and IPv6. Rather than create separate `ifv4` and `ifv6` settings, have a single `if` setting used for both `usev4` and `usev6`.

Why this was rejected:
  * Separate `v4` and `v6` settings adds consistency to the configuration.
  * There are cases where a user will want to use a different interface. In particular, an IPv6 over IPv4 tunnel (e.g., https://tunnelbroker.net) involves creating a separate interface that is used only for IPv6.