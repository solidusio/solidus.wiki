# Releasing a patch

1. Check [the release draft](https://github.com/solidusio/solidus/releases) (this is kept up to date with workflow automations)
2. Run the [prepare release workflow](https://github.com/solidusio/solidus/actions/workflows/prepare_release.yml) selecting the maintenance branch of the relevant minor (e.g. to release `v1.2.3` you need to select the `v1.2` branch)
3. Check and merge the automatically generated PR updating the version numbers and the changelog
4. Checkout and update the relevant maintenance branch (e.g. `git checkout v1.2; git reset --hard origin/v1.2`) *)
5. Build and release the gems to RubyGems `bundle exec rake release` (you'll be asked for 2FA for each of the gems)

_See also [this section](https://github.com/solidusio/solidus/wiki/Release-pipeline-automation#preparing-a-release) for more details on the *prepare release workflow*._

> *) Assuming your Solidus remote is called `origin`. If you use a fork your `origin` is most likely your fork and you should have a `upstream` remote pointing to `https://github.com/solidusio/solidus.git`.

# Releasing a minor

There are many steps still required to release a minor, please create a new issue using the `new_minor_release.md` template and let it guide you step by step.

[Click here to create a new issue with the `new_minor_release.md` template](https://github.com/solidusio/solidus/issues/new?assignees=&labels=enhancement&projects=&template=new_minor_release.md&title=Release+vX.Y.Z)

# Releasing a major

**Notice about major releases**

To release a new Major version, we try to respect this simple principle: 

> The only difference between a Major version and the last Minor of the past series is the removal of deprecated code. 

For example, v2.11 is identical to v3.0. The only difference is that in v3.0, we removed all of the code deprecated during the v2.x cycle. 

This is not always possible. Some things cannot be easily deprecated. For those exceptions, we just make the change in the major, being as explicit as possible about it in the upgrade instructions. 

Please, always check if there are PRs on hold with the label `release:major` before releasing a new major.

**Notice about `solidus_frontend` removal from the meta-gem**

For Solidus `~> 3.2`, please remember to bump [solidus_frontend](https://github.com/solidusio/solidus_frontend) at the target version before releasing a new version of the core gems.

Before releasing, we also need to bump the `solidus_frontend` dependency on the [main `.gemspec` file](https://github.com/solidusio/solidus/blob/1c4b1ffbcf08ff6d907bdb2c77699b67a331b4fe/solidus.gemspec#L29).
