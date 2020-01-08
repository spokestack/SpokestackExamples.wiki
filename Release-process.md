Run the following commands to release SpokestackRSSReader (should be from the Spokestack fork).

```bash
$ cd SpokestackRSSReader
$ bundle install
$ bundle exec fastlane increment
$ git add */project.pbxproj */Info.plist
$ git commit -m "Increment build numbers"
$ git tag $VERSION_NUMBER
$ git push origin develop --tags
```