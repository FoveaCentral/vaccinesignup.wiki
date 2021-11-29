# Implementation

<!-- SPDX-License-Identifier: (MIT OR CC-BY-3.0+) -->

`@vaccinesignup` is a Twitter bot that notifies users who DM their zip codes about available vaccine-appointment Locations in their area.

This file provides information on how it's implemented, in the hopes that it will help people make improvements. Many of these sections are notes on how to repeat some task in the future,
or notes that may help future changes. This document is named "implementation", but it also covers verification issues including testing.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for information on how to contribute to this project, and the developers section of the README for information on both [how to install this software and a quick-start guide](https://github.com/FoveaCentral/vaccinesignup#developers).

If you have the privilege to access the production database directly, or any copy of it, be especially careful about protecting it. We want to ensure we comply with various laws about user privacy, including the EU General Data Protection Regulation (GDPR).

In this document we'll use the term "open source software" (OSS), and treat Free/Libre and Open Source Software (FLOSS) as a synonym.

## Running locally

Once your development environment is ready, you can run the bot using the two main rake tasks:

```bash
rake vaccinesignup:read_and_notify      # Read DMs and, if there are subscribed zip codes, notify users
rake vaccinesignup:sync_and_notify      # Sync Locations and, if there are changes, notify users
```

The README documents all [available tasks](https://github.com/FoveaCentral/vaccinesignup#available-tasks).

## Environment variables

The six [environment variables](https://github.com/FoveaCentral/vaccinesignup#mirror-production-locally), used to configure the Postgres and Twitter clients, are summarized in the README.

On Heroku, using `config:set` to set a value will automatically restart the application, causing it to take effect.

The TZ (timezone) environment variable is set to ":/usr/share/zoneinfo/UTC" on all tiers. We want all logging to be done in UTC (because then moving the servers has no affect on logs). Using leading-colon helps performance on many systems, especially many Rails systems (because it skips many system calls), and it's easy enough to do. More information is at [How setting the TZ environment variable avoids thousands of system calls](https://blog.packagecloud.io/eng/2017/02/21/set-environment-variable-save-thousands-of-system-calls/). This was implemented with:

```bash
heroku config:set --app vaccinesignup TZ=:/usr/share/zoneinfo/UTC
```

## Security

See the separate [security document](https://github.com/FoveaCentral/vaccinesignup/wiki/Security) for more about security.

## Cleaning up development environment storage space

If you develop for a period of time within an environment, you may start to run short of storage space. If so, here are some steps you can take:

### Remove old logs

The file log/test.log, in particular, gets huge if you routinely run tests locally.

```sh
    rake log:clear
```

### Remove Ruby packages for Ruby versions you don't use

```
    rbenv uninstall [version number]
```

### Reduce git repo size

Running git's garbage collector manually may give you a few K, but is unlikely to help much, because git occasionally runs it automatically. That said, there's no harm in running it, here's how:

```
    git gc
```

git gc's has an "--aggressive" option, but I suggest avoiding it, as that is almost never what you want.

If you are desparate for space you can make the repo a shallow copy instead, but then you do not have the full git history.

## Memory quota exceeded

You may see error messages in the executing tiers in the following form:

> heroku/web.1: Error R14 (Memory quota exceeded)

This message is further explained in [R14 - Memory Quota Exceeded in Ruby (MRI)](https://devcenter.heroku.com/articles/ruby-memory-use).

It simply means that normal memory has been exceeded, and that slower swap is being used instead. Services are still operating, just at a slightly lower performance than desired. So there is no reason to panic over these messages, but it is worth trying to fix.
