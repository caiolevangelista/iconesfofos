
Transparent Icons Pack
======================

This project was generated from your Transparent icon folder.

Included icons and mappings:

- Camera.png -> camera
  - com.sec.android.app.camera/com.sec.android.app.camera.Camera
- Chat.png -> chat
  - com.google.android.apps.messaging/com.google.android.apps.messaging.ui.ConversationListActivity
  - com.samsung.android.messaging/com.samsung.android.messaging.ui.view.main.WithActivity
- Clock.png -> clock
  - com.sec.android.app.clockpackage/com.sec.android.app.clockpackage.ClockPackage
- Discord.png -> discord
  - com.discord/com.discord.main.MainActivity
- Gallery.png -> gallery
  - com.sec.android.gallery3d/com.sec.android.gallery3d.app.GalleryActivity
- Letter.png -> letter
  - com.google.android.gm/com.google.android.gm.ConversationListActivityGmail
  - com.samsung.android.email.provider/com.samsung.android.email.ui.launcher.LauncherActivity
- Mini Totoro.png -> mini_totoro
  - com.whatsapp/com.whatsapp.HomeActivity
- Moon.png -> moon
  - com.sec.android.app.sbrowser/com.sec.android.app.sbrowser.SBrowserMainActivity
- Music.png -> music
  - com.spotify.music/com.spotify.music.MainActivity
  - com.sec.android.app.music/com.sec.android.app.music.MainActivity
- Shop.png -> shop
  - com.android.vending/com.google.android.finsky.activities.MainActivity
  - com.sec.android.app.samsungapps/com.sec.android.app.samsungapps.MainForChina
- Susuwatari.png -> susuwatari
  - org.telegram.messenger/org.telegram.ui.LaunchActivity
- Tiny Plant.png -> tiny_plant
  - com.android.chrome/com.google.android.apps.chrome.Main
  - com.google.android.apps.nexuslauncher/com.google.android.apps.nexuslauncher.NexusLauncherActivity
- Tulip.png -> tulip
  - com.instagram.android/com.instagram.mainactivity.MainActivity
- Twitch.png -> twitch
  - tv.twitch.android.app/tv.twitch.android.app.core.LandingActivity
- Youtube.png -> youtube
  - com.google.android.youtube/com.google.android.apps.youtube.app.WatchWhileActivity

How to build in Android Studio:
1. Extract this zip.
2. Open the folder in Android Studio.
3. Let Android Studio download the Android SDK/Gradle dependencies.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your Samsung phone.

How to apply on Samsung:
1. Install Good Lock and Theme Park.
2. Install the APK.
3. Open Theme Park.
4. Go to Icons.
5. Choose a third-party icon pack and select this app.
6. Apply the icon theme.

Note:
Some activity names can vary by app version. If one or two icons do not apply automatically, the icon pack still works for compatible launchers and you can manually assign icons in many launchers.


Build APK online with GitHub Actions
====================================

1. Create a new GitHub repository.
2. Upload the CONTENTS of the "icon_pack_project" folder to the repository root.
   Important: "settings.gradle" must be at the repository root, not inside an extra nested folder.
3. Open the repository on GitHub.
4. Go to Actions.
5. Open "Build APK".
6. Click "Run workflow".
7. When it finishes, open the completed workflow run.
8. Download the artifact named "TransparentIconsPack-debug-apk".
9. Extract the artifact ZIP. Inside it will be "app-debug.apk".
10. Send app-debug.apk to your phone and install it.

The debug APK is signed automatically by Android's debug signing process, so it should be installable after enabling "Install unknown apps" for the app you use to open it.
