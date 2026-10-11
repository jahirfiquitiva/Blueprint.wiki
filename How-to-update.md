## How to update?

Updating is usually easy, but some times, it requires a few extra steps. 

#### First

Upgrade the Blueprint library version.

To do it, go to the `buildSrc/src/main/java/Versions.kt` file.

Then look for these lines:
```kotlin
const val blueprint = "x.x.x"
```

Update the version code with the latest, which currently is:  ![](https://img.shields.io/github/v/release/jahirfiquitiva/Blueprint?label=%20)  (ignore the `v` character)

#### Next

The following steps are to apply some more specific or complex changes that are required every now and then to keep the apps completely up to date.

This might be a bit overwhelming at first, but once you get used to it, it will become easier.

The first thing you need to do, is check what version of Blueprint are you currently using and which one is the latest.

Let's say you are currently at version `2.3.0` and the latest is `2.3.7`.

You **must** go version by version like: `2.3.1`, then `2.3.2`, then `2.3.3`, and so forth, until you get to `2.3.7`.

If you don't see a version listed below, for example `2.3.1`, then it means no additional changes are required for that specific version, and you can move on with the next one, which would be `2.3.2`. 

Check below for the [additional required changes](https://github.com/jahirfiquitiva/Blueprint/wiki/How-to-update#additional-required-changes). They usually have a link to a commit or a comparison, that looks like the following:

<img src="https://github.com/jahirfiquitiva/Blueprint/assets/10360816/f4045830-7545-4089-9dd8-056cdb07275c" width="720" />
<br/><br/>

Some things to note:
- Red means code that was removed.
- Green means code that was added.
- Always, the whole line will be highlighted, but it doesn't mean the whole line was removed/added. And you might find small parts of the code in a line being highlighted with a darker color.


If you still need help, you can always join the [discord server](https://discordapp.com/invite/78h7xgj) and ask any questions you have or ask for help.


------

### Additional required changes:
Whenever a new release is available **and** it requires extra changes for your setup, this is the section where they will be mentioned.

#### v2.6.0
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/2a3a2594d7044c137a5ddfdcacac191e17f88776)

#### v2.5.1
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/57d9c36087f01d05aaf26d3a85a5b04845fada6c) and [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/c6165f22e4ce9e7f73b009ccac11724be8ca8f92)

#### v2.5.0
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/d97d1bb1eacf4087db081c6e5568b8fb6c8bf714)

#### v2.4.4

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/2b41d1c7b138e2bfeda7f729a0417e091d1b3c43)

#### v2.4.3

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/72e1edd05b0b5c63ca15a219842b75723a1cb1f5)

#### v2.4.2

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/48cf7f31b1b38faa4fb15d495d7f1ccc93407b49)

#### v2.4.1

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/9f4d66760b4c086f7bf7addb4edaf857236db648)

#### v2.4.0

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/8b6276f7d13dd4a0c7450dc574629674a4ed5afd)

#### v2.3.9

Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/9e7b4b7991ec0e546defba066eaf02effb2becd2)

#### v2.3.7
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/0560a1e271bd756959c91d21aba4abb3cf5a0c85)

#### v2.3.6
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/9ba24c3ce34aa060e47e0f46c9c1c7256b084374)

#### v2.3.5
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/5bda8e26c1eb094ae2430ccc36cdebbad303800a)

#### v2.3.4
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/aaa611ccc8a0f7513f43631121dd204d8b91fbf6)

And make sure to update the Gradle configuration in Android Studio like this:

<img width="512" src="https://user-images.githubusercontent.com/10360816/219970595-19f72a5d-8b5f-4c98-b7f6-502be994ca18.png" />

#### v2.3.0
Apply the changes from [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/496c48fc1d59b468a8bcf4c181ec6801203b0227).

#### v2.2.8
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/acb4e78af6c540185a7b9e3ff4ace1e83c41c60e)

#### v2.2.6
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/a9f2d0d8a7bdd48e28c0e99b815e77d8e5570ec8)

#### v2.2.5
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/bf0f7154a5543568fb1cb5ff84eb9ac6b15d813a)

#### v2.2.4
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/62d25d4d80c6708a5a390c0dcbabf171e747360a)

#### v2.2.3
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/cfbbf6fdf5fff15697ce01d0fd7a4eb570d60ec7)

#### v 2.2.2
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/deef0e121e958c6b197bd7bb8d291f5183bbf308)

#### v2.1.8
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/ba2e59cbff6b3db78735c332f91f509c43acf5b2)

#### v2.1.5
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/fb86996d295552fdfe083a1afee7bf346c16f226)

#### v2.1.4
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/1ae48de54a2dd2d06ad6a9c4b0f0778a56e12a7f)

#### v2.1.1
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/077d45da68c9a1459588905ba8dc9c6fa044e761)

#### v2.1.0
Add `<item>oneplus</item>` to [`supported_launchers.xml`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/supported_launchers.xml)

#### v2.0.6
- Apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/d039e97c0fb4605e842d59891a981c30518990bd)
- You can now change [snackbars](https://material.io/components/snackbars) colors. Be sure to set them up in [`colors.xml` file](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/colors.xml)

#### v2.0.2
If you want to customize your app even more that you already can, you might want to apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/fb25e7094f4f6d826ff4c1cbaa033be1a3d990c5)

#### v2.0.0
Dashboard has been rewritten from scratch and many things have changed. It's probably easier to start from scratch. Save your assets, icons and xmls files. Many of them will work fine.

#### v1.4.9 and v1.5.0
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/4e3c7c9a74630b0a6ec4828e72725059019fd70c) and [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/d710402720bcdff821309c0cb2e53fad5b7eef52)

#### v1.4.2
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/799ea353b7bff49c48e8036613378d8cf71479c9)

#### v1.4 and newer
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/2eaab89bc4b2400efec70caed600161d2a6b9c55).

Then delete the folder `.idea/libraries/` and all `build` folders, and then restart Android Studio using the `Invalidate Caches and Restart` option.

#### v1.3.0
Check the changes in [this commit](https://github.com/jahirfiquitiva/Blueprint/commit/96c8408e9ffa2fac283a35993cf56b9b948f8e3e)

#### v1.2.9
Provide links for your [`Privacy Policy` and/or `Terms and Conditions`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/strings.xml#L31) in order to avoid issues with Play Store. [Generate them here](https://app-privacy-policy-generator.firebaseapp.com/).

#### v1.2.8
Update the [`app/build.gradle`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/build.gradle), [`launchers.xml`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/launchers.xml) and [`dependencies.gradle`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/dependencies.gradle) files.

#### v1.2.7
Update your `AndroidManifest.xml` as done [in this commit](https://github.com/jahirfiquitiva/Blueprint/commit/d764658515e4454e361e766bdb33eeccf2b35798).

#### v1.2.6
Update the [`app/build.gradle`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/build.gradle) and [`dependencies.gradle`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/dependencies.gradle) files.

#### v1.2.4
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/2aec21edd02a797088172b2d694fe2ac517088bd) shows.

#### v1.2.3
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/de649afc2a4c2bcadb502bab21ee2905848fd735) shows.

#### v1.2.0
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/fc306d4097433e4cfbad60de71776d4ef7787a04) shows.

#### v1.1.8
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/93f46d3596bde409752fd828af7f0a86b2099b46) shows.

#### v 1.1.5
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/97ef8ba91458d5da9a9a2ea405440472f3da7242) shows. Basically just some minor version updates :wink:

#### v1.1.4
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Blueprint/commit/71343ab54e771df946a5e4d17ac4de44a8836b4b) shows. Basically just some minor version updates.

#### v1.1.3
1. There's a new [`launchers.xml` file](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/launchers.xml) where you can remove the launchers you don't want to show in the "Apply" section.
2. There's a new [`bool` config](https://github.com/jahirfiquitiva/Blueprint/blob/121db2c562a7a9cd4dca1c812e4af4d203722be2/app/src/main/res/values/blueprint_configs.xml#L30) in [`blueprint_configs.xml`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/src/main/res/values/blueprint_configs.xml) in case you want to hide the "General Information" in "Home" section.

#### v1.1.1
1. Update your build.gradle to match the new [`app/build.gradle` file](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/build.gradle)
2. Update the proguard files:
    * [`proguard-android-optimize.txt`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/proguard-android-optimize.txt)
    * [`proguard-rules.pro`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/proguard-rules.pro)

#### v1.0.4

Update the [`proguard-rules.pro`](https://github.com/jahirfiquitiva/Blueprint/blob/sample/app/proguard-rules.pro) file.