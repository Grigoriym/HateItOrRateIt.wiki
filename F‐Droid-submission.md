Here I will present info that I did to submit my ap on f-droid.

1. Did some code changes for f-droid particularly. [The first release with f-droid builds](https://gitlab.com/fdroid/rfp/-/issues/3042). https://github.com/Grigoriym/HateItOrRateIt/pull/237

1.1. The main problem was removing google services from the build. After checking the app in jadx, I didn't notice any google stuff in f-droid build. Let's see if that will suffice.

2. Submission ticket for f-droid: https://gitlab.com/fdroid/rfp/-/issues/3042

3. Interesting Analysis report from F-Droid Bot on the app. https://gitlab.com/fdroid/rfp/-/issues/3042#note_2398771495

4. An article about gradle security issue: https://commonsware.com/blog/2016/09/19/reminder-check-projects-before-importing.html and https://commonsware.com/blog/2023/01/28/applying-distributionSha256Sum-gradle-android-studio.html

5. [MR for app recipe](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/22247)


Update gradle wrapper:
* ./gradlew wrapper --gradle-version 8.13 --gradle-distribution-sha256-sum 20f1b1176237254a6fc204d8434196fa11a4cfb387567519c61556e8710aed78
* ./gradlew wrapper --gradle-version 8.14.3 --gradle-distribution-sha256-sum bd71102213493060956ec229d946beee57158dbd89d0e62b91bca0fa2c5f3531
* ./gradlew wrapper --gradle-version 9.2.1 --gradle-distribution-sha256-sum 72f44c9f8ebcb1af43838f45ee5c4aa9c5444898b3468ab3f4af7b6076c5bc3f