### Let's try gem-release

We merged https://github.com/solidusio/solidus/pull/3060 so on the next release we can try to use it. Please refer to that PR and gem documentation for instruction and try to report the new procedure here.

## Release a new MINOR version

Let's say latest version on master is 2.7.0.alpha and we want to release a new
2.7 versions.

These are the steps required for the release to happen:

### Make sure CHANGELOG.md is up to date

Our CHANGELOG is where all the major changes are listed. It's a great
resource for developers that want to update their store since they can
walk through it and understand if there are changes that can impact their
stores. Take a look at the current [CHANGELOG](https://github.com/solidusio/solidus/blob/master/CHANGELOG.md) to
better understand how to update it.

### Prepare the repository

Open `core/lib/spree/core/version.rb` file and change from

```ruby
def self.solidus_version
  "2.7.0.alpha"
end
```

to

```ruby
def self.solidus_version
  "2.7.0"
end
```

Do create a PR on master. When it's merged you can create a new
version branch (`v2.7`) that will help us understand what's inside each
version in the future and relase new PATCH level versions.

```sh
git fetch -a upstream
git checkout -b v2.7 upstream/master
git push -u upstream v2.7
```

### Publish the new version on Rubygems

Now it's time to build and push gems to rubygems. Be sure you have right
rubygems permissions, take a look at [their guides](https://guides.rubygems.org/publishing/).

We need to release all gems that compose `solidus` individually before pushing
it, let's do every step with these commands:

```sh
export SOLIDUS_RELEASE_VERSION=2.7.0
cd core && gem build solidus_core && gem push solidus_core-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd api && gem build solidus_api && gem push solidus_api-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd frontend && gem build solidus_frontend && gem push solidus_frontend-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd backend && gem build solidus_backend && gem push solidus_backend-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd sample && gem build solidus_sample && gem push solidus_sample-$SOLIDUS_RELEASE_VERSION.gem && cd .. && gem build solidus.gemspec && gem push solidus-$SOLIDUS_RELEASE_VERSION.gem && rm backend/solidus_backend-$SOLIDUS_RELEASE_VERSION.gem core/solidus_core-$SOLIDUS_RELEASE_VERSION.gem frontend/solidus_frontend-$SOLIDUS_RELEASE_VERSION.gem sample/solidus_sample-$SOLIDUS_RELEASE_VERSION.gem solidus-$SOLIDUS_RELEASE_VERSION.gem
```

This command will also clean up our folders with gems files created during with the `gem build` command.

### Create a GH release

Now you can go on GH and create a release into:

https://github.com/solidusio/solidus/releases


### Prepare master for the next version:

In the master branch let's start a 2.8.0.alpha

Open `core/lib/spree/core/version.rb` file and change from:

```ruby
def self.solidus_version
  "2.7.0"
end
```

to:

```ruby
def self.solidus_version
  "2.8.0.alpha"
end
```

and change the CHANGELOG with:

- release date of 2.7.0
- 2.8.0 (unreleased) line

Take a look at [this PR](https://github.com/solidusio/solidus/pull/2846) as example.


### Update extensions matrix

We need to update the extensions matrix on [the new extension template in solidus_cmd](https://github.com/solidusio-contrib/solidus_cmd/blob/master/lib/solidus_cmd/templates/extension/travis.yml) and in all extensions that are part of the matrix. :cry:

### Notify the community

- Create a blog post for the solidus website (just copying the CHANGELOG is fine)
- Create an update on https://opencollective.com/solidus. This will also **post a Tweet** on our SolidusIO account and **send a Slack notification** in the #solidus channel.

## Release a new PATCH version

Suppose latest 2.6.x is 2.6.0 and we want to release a new 2.6.1 version.

First thing to do is checking out to the right branch:

```
git checkout v2.6
```

Open `core/lib/spree/core/version.rb` file and change from

```ruby
def self.solidus_version
  "2.6.0"
end
```

to

```ruby
def self.solidus_version
  "2.6.1"
end
```

### Publish the new version on Rubygems

Now it's time to build and push gems to rubygems. Be sure you have right
rubygems permissions, take a look at [their guides](https://guides.rubygems.org/publishing/).

We need to release all gems that compose `solidus` individually before pushing
it, let's do every step with these commands:

```sh
export SOLIDUS_RELEASE_VERSION=2.6.1

cd core && gem build solidus_core && gem push solidus_core-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd api && gem build solidus_api && gem push solidus_api-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd frontend && gem build solidus_frontend && gem push solidus_frontend-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd backend && gem build solidus_backend && gem push solidus_backend-$SOLIDUS_RELEASE_VERSION.gem && cd .. && cd sample && gem build solidus_sample && gem push solidus_sample-$SOLIDUS_RELEASE_VERSION.gem && cd .. && gem build solidus.gemspec && gem push solidus-$SOLIDUS_RELEASE_VERSION.gem && rm backend/solidus_backend-$SOLIDUS_RELEASE_VERSION.gem core/solidus_core-$SOLIDUS_RELEASE_VERSION.gem frontend/solidus_frontend-$SOLIDUS_RELEASE_VERSION.gem sample/solidus_sample-$SOLIDUS_RELEASE_VERSION.gem solidus-$SOLIDUS_RELEASE_VERSION.gem
```

This command will also clean up our folders with gems files created during with the `gem build` command.

### Create a GH release

Now you can go on GH and create a release into:

https://github.com/solidusio/solidus/releases