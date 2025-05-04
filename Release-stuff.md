## Release
1. git checkout -b release/v1.3.0 from master
2. git add .
3. git commit -m "message"
4. git push origin release/v1.3.0
5. git tag -a v1.3.0 -m "Release v1.3.0"
5.1 git push origin v1.3.3
6. Release ci workflow should start automatically
7. Pull request can be created and after success can be merged into master
10. git branch -d release/v1.3.0
11. git push origin --delete release/v1.3.0

## Fix current release workflow
If you pushed release and release tag but the release workflow fails, here are the actions:
1. git tag -d v1.2.0
2. git push origin --delete v1.2.0
3. make changes and push them to the release branch
4. git tag -a v1.2.0 -m "Release v1.2.0"
5. git push origin v1.2.0