### Let's try gem-release

We merged https://github.com/solidusio/solidus/pull/3060 so on the next release we can try to use it. Please refer to that PR and gem documentation for instruction and try to report the new procedure here.

## Release a new MINOR version

Let's say latest version on master is 2.9.0.alpha and we want to release a new 2.9.0 version.

These are the steps required for the release to happen:

### Make sure CHANGELOG.md is up to date

Our CHANGELOG is where all the major changes are listed. It's a great
resource for developers that want to update their store since they can
walk through it and understand if there are changes that can impact their
stores. Take a look at the current [CHANGELOG](https://github.com/solidusio/solidus/blob/master/CHANGELOG.md) to better understand how to update it.

### Run the gem release command

We can use [gem-release](https://github.com/svenfuchs/gem-release) to 
automate the release here. 

From `master` branch you can run:

```
> gem bump -v 2.9.0 --branch v2.9 --tag --push --remote upstream
> gem release
```

The first command will take care of:

- Checking out a new `v2.9` branch
- Bumping solidus version to `2.9.0` changing it at `core/lib/spree/core/version.rb` 
- Pushing a commit with the change to the new branch in the upstream repository
- Creating and pushing a new git tag `2.9.0`

The `gem release` part will actually push new `2.9.0` gems to RubyGems.

### Create a GH release

Now you can go on GH and create a release into:

https://github.com/solidusio/solidus/releases

### Prepare master for the next version:

In the master branch let's start a 2.10.0.alpha

Open `core/lib/spree/core/version.rb` file and change from:

```ruby
def self.solidus_version
  "2.9.0"
end
```

to:

```ruby
def self.solidus_version
  "2.10.0.alpha"
end
```

and change the CHANGELOG with:

- release date of 2.9.0
- 2.10.0 (unreleased) line

Take a look at [this PR](https://github.com/solidusio/solidus/pull/2846) as example.


### Update extensions matrix

We need to update the extensions matrix on [the new extension template in solidus_cmd](https://github.com/solidusio-contrib/solidus_cmd/blob/master/lib/solidus_cmd/templates/extension/travis.yml) and in all extensions that are part of the matrix. :cry:

Update https://github.com/solidusio/circleci-orbs-extensions for extensions that use the new CircleCI Orb. Once all extensions will use this we can avoid the previous step. 😸

### Notify the community

- Create a blog post for the solidus website (just copying the CHANGELOG is fine)
- Create an update on https://opencollective.com/solidus. 
- Post a Tweet on our SolidusIO account
- Notify on Slack in the #solidus channel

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