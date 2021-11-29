# Implementation

<!-- SPDX-License-Identifier: (MIT OR CC-BY-3.0+) -->

`@vaccinesignup` is a Twitter bot that notifies users who DM their zip codes about available vaccine-appointment Locations in their area.

This file provides information on how it's implemented, in the hopes that it will help people make improvements. Many of these sections are notes on how to repeat some task in the future,
or notes that may help future changes. This document is named "implementation", but it also covers verification issues including testing.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for information on how to contribute to this project, and the [Developers section](https://github.com/FoveaCentral/vaccinesignup#developers) of the README for information on both how to install this software (e.g., for development) and a "quick start" guide.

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

You can make cryptographically random values (such as keys) using "rails secret".  E.g., to create 64 random hexadecimal digits, use:

```bash
rails secret | head -c64 ; echo
```

On Heroku, using `config:set` to set a value will automatically restart the application, causing it to take effect.

The TZ (timezone) environment variable is set to ":/usr/share/zoneinfo/UTC" on all tiers.  We want all logging to be done in UTC (because then moving the servers has no affect on logs).  Using leading-colon helps performance on many systems, especially many Rails systems (because it skips many system calls), and it's easy enough to do.  More information is at [How setting the TZ environment variable avoids thousands of system calls](https://blog.packagecloud.io/eng/2017/02/21/set-environment-variable-save-thousands-of-system-calls/). This was implemented with:

```bash
heroku config:set --app vaccinesignup TZ=:/usr/share/zoneinfo/UTC
```

## Security

See the separate [security](security.md) document for more about security.

## Internationalization (i18n) and localization (l10n)

This application is "internationalized", that is, it allows users to select their locale, and then presents information (such as human-readable text) in the selected locale. If no locale is indicated, 'en' (English) is used.

To learn more about Rails and internationalization, please read the [Rails Internationalization guide](http://guides.rubyonrails.org/i18n.html).

We can *always* use help in localizing (that is, in providing translations of text to various locales) - please help!

The directory config/locales/ contains the text for various locales in YAML format. The en.yml (English) file is the source file, the rest of the locales are translations.

Don't store comments in the en.yml file. The YAML format supports comments, but the reformatter we sometimes use removes comments.

Pluralization is tricky in some languages. Rails specially handles pluralization when the special field "count" is used.  It then looks for keys which in the general case can be {zero, one, two, few, many, other}. The key "one" isn't necessarily used for just 1 in a language. For more information, see the Unicode plural rules:

<http://cldr.unicode.org/index/cldr-spec/plural-rules>
<http://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html>

We include keys for the forms we don't use in some languages so that translation.io will generate the keys in the translation files. If the required keys are missing, an exception may be raised depending on the count (this would lead to the inability to display a page). Sadly, translation.io ignores empty keys. Thus, we can't add empty keys and leave them untranslated, because then the locales that need the keys (like Russian) don't have the keys they need for translation.

Here is an example, where "few" and "many" are needed for Russian:

~~~~yml
  projects_count:
    zero: Zero Projects
    one: "%{count} Project"
    few: "%{count} Projects"
    many: "%{count} Projects"
    other: "%{count} Projects"
~~~~

The key "misc.in_javascript.show_met_title" includes "&amp;". The "&amp;" is escaped by Rails since it's not marked as HTML safe.

We include some entries for testing. The key "hello" is used in some tests to ensure that we get correct values for at least some specific keys. The last entry in en.yml is "last_entry", there for test purposes so that we can detect some problems in YAML formatting of this file. The test suite includes tests that check the value of every string segment for every locale, including checking for common errors and ensuring that only acceptable HTML tags and attributes are used. See [security.md](./security.md) for more information.

### Requesting the locale at run-time

Users indicate the locale via the URL.
The recommended form is at the beginning of that path, e.g.,
<https://bestpractices.coreinfrastructure.org/fr/projects/>
selects the locale "fr" (French) when displaying "/projects".
This even works at the top page, e.g.,
<https://bestpractices.coreinfrastructure.org/fr/>.
It also supports the locale as a query parameter, e.g.,
<https://bestpractices.coreinfrastructure.org/projects?locale=fr>

### Fixing locale data

Almost all locale-specific data is stored in the "config/locales"
directory (one file for each locale, named LOCALE.yml). This data is
automatically loaded by Rails.  A few of the static files are served
directly, with a separate file for each locale;
see the "app/views/static_pages" directory.
If you need to fix a translation, that's where the data is.

### Adding a new locale

We use the translation.io to help us translate text; those results
are later stored in our git repo (so if we stopped using translation.io
we would not lose our completed translations).

To add a new locale so translation can begin:

* Modify file `config/initializers/translation.rb`
  and edit the assignment of `config.target_locales` to add
  the new locale. Be sure to use `-` (dash) and not `_` (underscore)
  if there's a territory, e.g., `zh-CN` and `pr-BR`.
* Modify file "config/locales/en.yml" and look for `locale_name:`;
  add the new locale as a key. Its text should be
  "English name of language / Language's name for itself (LOCALE)".
* Run "rake translation:sync".
  The system will now permit translators to request it.
  You probably need to log into translation.io to add invite the
  translators.

Run "rake translation:sync" occasionally to sync the keys
and get the new translations.  Spotcheck the new translation work.

It's best if translators prioritize the translations for the front
page first.  On the left-hand side of the screen, to the right of
the word "Filters", is a text box.  Use that to search for the keys
“static_pages.home.”, “layouts.” and "locale_name." - and
translate those.  Once those are done, the front page would be
(essentially) translated.

To make it possible to *select* a new language (after non-trivial
translation has gone on):

* Modify the file `config/initializers/i18n.rb`
  and edit the assignment of `I18n.available_locales` to add
  the new locale.  The system will now permit users to request it.
* Update app/assets/javascripts/criteria.js.erb
  to depend on the new locale's yml file, this allows the precompiler to be
  to be notified if the contents of criteria.js should have changed.
  (note the hyphen vs. dash difference here).
  Simply add the following line to the top of criteria.js.erb:

~~~~
    depend_on NEW_LOCALE.yml
~~~~

Note that the robots.txt automatically prevents crawling of
user accounts in every locale, per `app/views/static_pages/robots.text.erb`.

### Old approaches for handling locales directly (not used)

Here are notes if you change the system to stop using
current support mechanisms, and switch back to older approaches.
The text in this section does not currently apply.

We use the translation.io service.  You don't have to.
You could instead create a stub locale file in the
"config/locales" directory named LOCALE.yml.  A decent way to start is:

~~~~
cd config/locales
cp en.yml NEW_LOCALE.yml
~~~~

Edit the top of the file to change "en:" to your locale name.

Now the hard part: actually translating.
Edit the '.yml' (YAML) file to create the translations.
As always, you need to conform to YAML syntax.
For example,
strings that end in a colon (":") *must* be escaped (e.g., by
surrounding them with double-quotes).
Keys are *only* in lower case and never use dash (they use underscore).

However, we find using a translation service to be easier.

At one time we suggested going to this page to get locale information
for Rails built-ins, and including that:
<https://github.com/svenfuchs/rails-i18n/blob/master/rails/locale/>
However, we now include the gem 'rails-i18n', and that provides
the same kind of functionality while being easier to maintain.

At one time we had to create new static pages in
"app/views/static_pages/" for new locales, but that is no longer needed.

### Programmatically accessing a locale

To learn more about Rails and internationalization, please read the
[Rails Internationalization guide](http://guides.rubyonrails.org/i18n.html).

Inside views you can use the 't' helper, e.g.,

~~~~
    <%= t('hello') %>
    <%= t('.current_scope') %>
~~~~

Inside other code (e.g., in a flash message), use `I18n.t`:

~~~~
    I18n.t 'hello'
~~~~

You can access 'I18n.locale' to see the current locale's value
(this is a thread-local query, so this works fine when multiple
threads are active).

## Database content viewing and editing

## Natural Language Translation

The primary text for the application is in English, and the English text presented to users is stored in "config/locales/en.yml".

To send the English text to the translators for other languages, and copy those translations into the "config/locales" directory, run:

~~~~sh
    rake translation:sync
~~~~

## Cleaning up development environment storage space

If you develop for a period of time within an environment, you may start to run short of storage space. If so, here are some steps you can take:

### Remove old logs

The file log/test.log, in particular, gets huge if you routinely run tests locally.

~~~~sh
    rm log/*.log
~~~~

### Remove Ruby packages for Ruby versions you don't use

~~~~
    rm -fr ~/.rbenv/versions/RUBY_VERSION_YOU_DONT_USE
~~~~

### Reduce git repo size

Running git's garbage collector manually may give you a few K, but is unlikely to help much, because git occasionally runs it automatically. That said, there's no harm in running it, here's how:

~~~~
    git gc
~~~~

git gc's has an "--aggressive" option, but I suggest avoiding it, as that is almost never what you want.

If you are desparate for space you can make the repo a shallow copy instead, but then you do not have the full git history.

## API

See [api](api.md) for the application programming interface (API), including how to download data for analysis.

## Memory quota exceeded

You may see error messages in the executing tiers in the following form:

> heroku/web.1: Error R14 (Memory quota exceeded)

This message is further explained in [R14 - Memory Quota Exceeded in Ruby (MRI)](https://devcenter.heroku.com/articles/ruby-memory-use).

It simply means that normal memory has been exceeded, and that slower swap is being used instead. Services are still operating, just at a slightly lower performance than desired. So there is no reason to panic over these messages, but it is worth trying to fix.

## See also

Project participation and interface:

* [CONTRIBUTING.md](../CONTRIBUTING.md) - How to contribute to this project
* [INSTALL.md](INSTALL.md) - How to install/quick start
* [governance.md](governance.md) - How the project is governed
* [roadmap.md](roadmap.md) - Overall direction of the project
* [background.md](background.md) - Background research
* [api](api.md) - Application Programming Interface (API), inc. data downloads

Criteria:

* [Criteria for passing badge](https://bestpractices.coreinfrastructure.org/criteria/0)
* [Criteria for all badge levels](https://bestpractices.coreinfrastructure.org/criteria)

Development processes and security:

* [requirements.md](requirements.md) - Requirements (what's it supposed to do?)
* [design.md](design.md) - Architectural design information
* [implementation.md](implementation.md) - Implementation notes
* [testing.md](testing.md) - Information on testing
* [security.md](security.md) - Why it's adequately secure (assurance case)
