<!-- SPDX-License-Identifier: (MIT OR CC-BY-3.0+) -->

Security is important and challenging. This document describes why we think `@vaccinesignup` is adequately secure.

## Assurance case summary

As a `Twitter::REST::Client`, `@vaccinesignup` is designed to be as safe as the Twitter API, *but no safer*. Within this constraint, we believe the scope for vulnerability is limited because:

* authentication and authorization are mediated only through Twitter's API keys

* any user input is parsed as a zip code

* any non-zip content is discarded

Beyond the security concerns around tweeting, any remaining vulnerabilities will pertain to the Ruby runtime itself. We address the latter concerns by:

* requiring only fully supported Ruby versions

* integrating Dependabot to [patch known vulnerabilities](https://github.com/FoveaCentral/vaccinesignup/pulls?q=is%3Apr+is%3Aclosed+author%3Aapp%2Fdependabot) automatically

* releasing security updates on a monthly cadence

## Help wanted!

Sadly, perfection is rare; we really want your help. If you find a vulnerability, please [file a vulnerability report](https://github.com/FoveaCentral/vaccinesignup/security/policy#reporting-a-vulnerability). For technical background on the code, see [Implementation](https://github.com/FoveaCentral/vaccinesignup/wiki/Implementation).
