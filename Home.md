**Leia esta página em português do Brasil** clicando [aqui](https://github.com/tglima/myfluttercrypto/wiki/In%C3%ADcio).

***

## What is MyFlutterCrypto?

Is a cross-platform application that allows you to encrypt and decrypt texts in a simple way.

![Screenshot MyFlutterCrypto](https://github.com/tglima/myfluttercrypto/raw/main/docs/images/app_linux_desktop.png)

## What is the use of MyFlutterCrypto?

Quite simply, MyFlutterCrypto uses a keyword to scramble/unscramble the entered text, this keyword can be changed in the application's settings. Without the exact keyword it is not possible to unscramble text that has been scrambled before. Whenever the application is closed, the keyword goes back to its initial value, preventing them from discovering the keyword you use to scramble your texts.

Shuffled text example, using the application's default keyword:

```
CcTtdGQydi6O9/ZvAN4oiPt4DyzSyMtgP5M7xEakIermDMZSjVc6/nWxAYvxpaL7fTjs9lhPBEZH6CpdJ2VSxg==
```

When we unscramble this text it will look like this:

```
And ye shall know the truth, and the truth shall make you free.
```

## Where to download?

Currently the application is only available for Windows(64 bits) and Linux(64 bits), but a version for Android should be out soon.  Click on the link below corresponding to your option:
* Linux Desktop (64 bits)
  * [Flatpak Package](https://flathub.org/apps/details/com.github.tglima.Myfluttercrypto)
  * [tar.gz](https://github.com/tglima/myfluttercrypto/releases/download/MyFlutterCrypto_1.0.20211017/myfluttercrypto_linux_x64.tar.gz)
* [Windows(64 bits) 7,8 e 10](https://github.com/tglima/myfluttercrypto/releases/download/MyFlutterCrypto_1.0.20211017/myfluttercrypto_win_x64.zip)
* [Android](https://github.com/tglima/myfluttercrypto/releases/download/MyFlutterCrypto_1.0.20211017/myfluttercrypto_android.apk)

### Android Requirements
* Android 7 or higher
* Permission to install apps outside the Google Play

### Desktop Requirements
* Minimum resolution of 720x480
* **No need to install**, unzip the package, click on the executable file and you're done!

## Known issues

Below are some known issues that will be fixed in the future.

_**I can't find the app in the Google Play Store**_

There are no plans to make the app available in the Google app store yet. Maybe in the future!

_**Application does not allow switching to English language**_

At the moment it is not possible to change the language of the application, but soon it will be. If your device's language isn't Portuguese, the app will load in English automatically, there are already plans to make new translations available.

_**Does not work on my Linux/Desktop**_

If the application doesn't work on your Linux distro try:

_**Install the libraries:**_

You may need to install the following libraries:

* libgtk-3-0
* libblkid1
* liblzma5

_**Check permission:**_

Check if the file myfluttercrypto has execute permission, open the folder with the application files and run the command below:

```bash
ls -l myfluttercrypto 
```

To learn more about linux file and folder permissions read this [article](https://wiki.archlinux.org/title/File_permissions_and_attributes).

_**Run through the terminal:**_

Open a terminal inside the application folder and type:

```sh
./myfluttercrypto
```

## Information for developers

* Don't forget to favorite this project and follow me here on Github.
* The application uses the AES algorithm to encrypt and decrypt the texts.  To simplify development, the [encrypt](https://pub.dev/packages/encrypt) package was used.
* Devs, feel free to send a pull-request with suggestions, improvements and fixes.
* Found an error, open an [issue](https://github.com/tglima/myfluttercrypto/issues)
* As mentioned in the Readme.md file the source code of this application is under MIT License, but feel free to fork the project.  Invite me later to know your application.
