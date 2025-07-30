## Release
1. `git checkout -b release/v1.3.3` from master
2. bump version and other stuff that is needed
3. git add .
4. git commit -m "message"
5. git push origin release/v1.3.3
6. Create PR. Once ready, push PR into master
7. Checkout master branch
8. git tag -a v1.3.3 -m "Release v1.3.3"
9. git push origin v1.3.3
10. Release ci workflow should start automatically

## Fix current release workflow
(deprecated, since a tag needs to be pushed after pr is merged)
If you pushed release and release tag but the release workflow fails, here are the actions:
1. git tag -d v1.2.0
2. git push origin --delete v1.2.0
3. make changes and push them to the release branch
4. git tag -a v1.2.0 -m "Release v1.2.0"
5. git push origin v1.2.0