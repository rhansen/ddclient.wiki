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

  * Debian's ddclient package applies a [patch](https://salsa.debian.org/debian/ddclient/-/blob/67a138aa3d98d70f01766123f58ef40e98693fd4/debian/patches/usev6.diff) that adds a new `usev6` option. The `usev6` option can be set to `ip` or `if`, but not any of the strategies available for the `use` option (`web`, `cmd`, `fw`, `cisco`, `cisco-asa`). When set to `ip` or `if`, only IPv6 addresses are considered; IPv4 addresses are ignored. The patch does not change the behavior of the `use` option, so `use=web` or `use=cmd` can be used for IPv6 if pointed at something that only outputs an IPv6 address.
  * [ddclient-curl](https://github.com/astlinux-project/ddclient-curl) is a fork of ddclient that uses curl as the HTTP client (instead of ddclient's own homemade client) for more robust IPv6 support.
  * PR #40 is perhaps the most comprehensive attempt at adding full IPv6 support, but it was never merged and has since bit-rotted. There is renewed effort to rebase the changes and get them merged in. PR #40 adds new options and changes some existing options. The approach taken is to completely isolate IPv4 address detection from IPv6 address detection and require the protocol implementations to handle each type of address appropriately.

## Requirements

  * The mechanism for determining the current IPv4 address (the `use` option) must be independently configurable from the mechanism used to determine the current IPv6 address.
  * The user must be able to disable IPv4 address updates without affecting IPv6 updates.
  * The user must be able to disable IPv6 address updates without affecting IPv4 updates.
  * If HTTP polling is used for both IPv4 and IPv6 address discovery, the URL used to determine the IPv4 address (the `web` option) must be independently configurable from the URL used to determine the IPv6 address.
  * The use of IPv4 or IPv6 to update a record must be independent of the type of record (IPv4 or IPv6) being updated.
  * The user must be able to limit the update protocol to IPv4 or IPv6.
  * Protocol implementations must be able to simultaneously update both types of records if both addresses change (if supported by the dynamic DNS service).

### Nice-to-Haves

  * Unless configured otherwise, ddclient should first attempt to update via IPv6 and fall back to IPv4 if the IPv6 connection fails.
  * Full backwards compatibility with existing config files and flags. Note that this is not a requirement, but any compatibility breakage should be carefully considered to weigh the burden of migration against the long-term usability benefits.
  
## Proposal

  * Add new `usev4` and `usev6` settings that are like the current `use` setting except they only apply to IPv4 and IPv6, repspectively.
  * Change `use=foo` to control the default for `usev4` and `usev6`:
    * If neither `usev4` nor `usev6` is specified, then `use=foo` is equivalent to `usev4=foo,usev6=foo`.
    * If both `usev4` and `usev6` are specified, then `use=foo` is ignored.
    * If `usev4` is specified but not `usev6`, then `use=foo` is equivalent to `usev6=foo`.
    * If `usev6` is specified but not `usev4`, then `use=foo` is equivalent to `usev4=foo`.
  * Add a new `ipv4` setting that acts like the current `ip` setting except it only accepts an IPv4 address. Used if `usev4=ip`.
  * Change the `ipv6` setting so that it acts like the current `ip` setting except it only accepts an IPv6 address. Used if `usev6=ip`.
  * `usev4=ip` (or `usev6=ip`) falls back to `ip` if `ipv4` (or `ipv6`) is unset.

## Alternatives Considered

