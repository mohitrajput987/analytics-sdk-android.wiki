This SDK is published to GitHub Packages. If you know more about what is GitHub Packages, read [this article](https://dev.to/mohitrajput987/publish-android-library-using-github-packages-4lnf).

To integrate this, add following dependency to app level `build.gradle` file:

```gradle
implementation "com.otb:analytics-sdk:0.0.1"
```

Now add this in root level `build.gradle` file:

```gradle
repositories {
   maven {
       url = "https://maven.pkg.github.com/mohitrajput987/analytics-sdk"
       credentials {
           username = GITHUB_USER
           password = GITHUB_TOKEN
       }
   }
}
```

Replace `GITHUB_USER` with username of your GitHub and `GITHUB_TOKEN` with the token.
This GitHub token should have `repo` and `read packages` permissions. If you have any doubt on creating token, read [this article]().

Integration part is completed. Now it's time to use this feature in your app.
Read our [tutorial document](https://github.com/mohitrajput987/analytics-sdk-android/wiki/Tutorials) for this.