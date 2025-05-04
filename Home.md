Welcome to the HateItOrRateIt wiki!

1. [Privacy Policy](https://github.com/Grigoriym/HateItOrRateIt/wiki/Privacy-Policy)
2. [FDroid Privacy policy](https://github.com/Grigoriym/HateItOrRateIt/wiki/FDroid-Privacy-policy)


## Definitionshttps://github.com/Grigoriym/HateItOrRateIt/wiki/Home/_history

1. **Original folder**: the folder that is created upon creating the Product with
   images, e.g., `files/products/1_2024-01-18_15-49-21`
2. **Backup folder**: the folder where the initial state of images is saved to be
   accessed if we remove original images and want to revert everything
   `files/products/1_2024-01-18_15-49-21_backup`
3. **Temp folder**: the folder where we store newly added images in the product
   being edited, so that we can remove them easily in case of reverting.
   e.g., `files/products/1_2024-01-18_15-49-21_temp`

## Useful Gradle commands
1. ./gradlew check
2. ./gradlew jacocoAggregatedReport
3. ./gradlew app:cAT
4. ./gradlew data:db:cAT
5. ./gradlew addKtlintCheckGitPreCommitHook
6. ./gradlew generateModulesGraphStatistics

## Something useful
1. Remove all local branches except the "master" for Windows: `git branch | %{ $_.Trim() } | ?{ $_ -ne 'master' } | %{ git branch -D $_ }`
2. Prepare google-services.json for github secrets
`fun encodeFileToBase64(filePath: String): String {`
    `val bytes = File(filePath).readBytes()`
    `val result = Base64.getEncoder().encodeToString(bytes)`
    `return result`
`}`
3. Which version of sqlite is used in every android version: https://developer.android.com/reference/android/database/sqlite/package-summary.html
4. To use modules-graph-assert with Graphviz on Windows, 
a. we need to install Graphviz
b. In the project run this command: `./gradlew generateModulesGraphvizText -P modules.graph.output.gv=result.dot`
c. To convert the dot file to svg use this command: `dot -Tsvg result.dot -o result.svg`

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

## How to use fastlane on Windows
1. Use WSL
2. This ruby-bundle-stuff is pain in the ass, some fixes: apt-get install -y build-essential