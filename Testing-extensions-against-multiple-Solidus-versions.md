## TravisCI

We usually test our extensions on TravisCI and make use of their build matrix feature to test across multiple Solidus version (as well as both MySQL and PostgreSQL databases).

Here's an example `.travis.yml` testing versions 1.4 through 2.1 and `master`:

``` yaml
language: ruby
rvm:
  - 2.3.1
env:
  matrix:
    - SOLIDUS_BRANCH=v1.4 DB=postgres
    - SOLIDUS_BRANCH=v2.0 DB=postgres
    - SOLIDUS_BRANCH=v2.1 DB=postgres
    - SOLIDUS_BRANCH=master DB=postgres
    - SOLIDUS_BRANCH=v1.4 DB=mysql
    - SOLIDUS_BRANCH=v2.0 DB=mysql
    - SOLIDUS_BRANCH=v2.1 DB=mysql
    - SOLIDUS_BRANCH=master DB=mysql
```

## Gemfile

To use the versions of Solidus specified from the TravisCI build matrix, we need to use those environment variables in the `Gemfile`. Here's an example:

``` ruby
source "https://rubygems.org"

branch = ENV.fetch('SOLIDUS_BRANCH', 'master')
gem "solidus", github: "solidusio/solidus", branch: branch

if branch == 'master' || branch >= "v2.0"
  gem "rails-controller-testing", group: :test
else
  gem "rails", '~> 4.2.7' # workaround for bundler resolution issue
  gem "rails_test_params_backport", group: :test
end

gem 'pg'
gem 'mysql2'

gemspec
```

Currently (as of 2017-02-07) we need to specify `rails ~> 4.2.7` to work around [bundler/bundler#5359](https://github.com/bundler/bundler/issues/5359)

## Migrations

Rails 5.0 deprecates inheriting directly from `ActiveRecord::Migration`. Doing so is an error under Rails 5.1. To be able to support both Rails 5.1 and Rails 4.2 from the same extension, we use a helper from [`solidus_support`](https://github.com/solidusio/solidus_support).

1. Add a dependency on `solidus_support` from the `.gemspec`

``` ruby
s.add_dependency 'solidus_core', ['>= 1.1', '< 3']
s.add_dependency 'solidus_support'
```

2. Require `solidus_support` from the gem's top-level .rb file

``` ruby
require 'solidus_core'
require 'solidus_support'
```

3. Replace all occurrences of ActiveRecord::Migration

``` ruby
class MyAwesomeMigration < SolidusSupport::Migration[4.2]
  # ...
end
```

This can be done automatically with

``` bash
sed -i 's/ActiveRecord::Migration/SolidusSupport::Migration[4.2]/' db/migrate/*.rb
```

## extensions.solidus.io

[extensions.solidus.io](http://extensions.solidus.io) provide an easy to read matrix of the status of various extensions across multiple versions. It's generated from a [simple script](https://github.com/solidusio/extensions.solidus.io).

If you'd like to have an extension added, please bring it up in the `#solidus` Slack.

## Rails 5 request specs

Rails 5 changed the syntax for making requests in tests from

``` ruby
get :users, {id: '123'}, { user_id: 1 }
```

to

``` ruby
get :users, params: { id: '123'}, session: { user_id: 1 }
```

To allow both of these in a test suite side-by-side we make use of the [rails_test_params_backport](https://github.com/zendesk/rails_test_params_backport) gem.

This can be fixed automatically using the [rails5-spec-converter](https://github.com/tjgrathwell/rails5-spec-converter) gem.

## Bundler issues

This shouldn't be necessary. But every recent version of bundler is completely broken, and fails to resolve dependencies correctly if it is given too complex a problem. See [bundler/bundler#5633](https://github.com/bundler/bundler/issues/5633)

As a horrible hack^W^W workaround, we can specify Rails versions explicitly, which seems to un-confuse bundler enough to finish bundling.

```
if branch == 'master' || branch >= "v2.3"
  gem 'rails', '~> 5.1.0' # HACK: broken bundler dependency resolution
elsif branch >= "v2.0"
  gem 'rails', '~> 5.0.0' # HACK: broken bundler dependency resolution
else
  gem "rails", '~> 4.2.0' # HACK: broken bundler dependency resolution
end
```