## Release on RubyGems

Being sure you are on master:

```bash
gem bump -v minor --tag --release --push
```

or, if the main repo is in another git remote:

```bash
gem bump -v minor --tag --release --push --remote upstream
```

## Update CHANGELOG

```bash
bundle exec github_changelog_generator --user EXTENSION_ORG --project EXTENSION_NAME --token YOUR_TOKEN
git commit -am 'Update CHANGELOG'

git push master
# or
git push upstream master
```




