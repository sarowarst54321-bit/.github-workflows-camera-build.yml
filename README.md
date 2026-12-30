name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Write project files
        run: |
          cat > settings.gradle <<'EOF_FILE'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app', ':template'
          EOF_FILE
          cat > build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' version '8.5.2' apply false }
          EOF_FILE
          mkdir -p template
          cat > template/build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' }
          android {
              namespace 'com.h2a.template'
              compileSdk 34
              defaultConfig { applicationId 'com.h2a.gen.aaaaaaaa'; minSdk 29; targetSdk 34; versionCode 1; versionName '1.0' }
              lint { checkReleaseBuilds false }
          }
          EOF_FILE
          mkdir -p template/src/main
          cat > template/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.VIBRATE" />
              <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
              <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
              <uses-permission android:name="android.permission.CAMERA" />
              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
              <uses-feature android:name="android.hardware.camera.any" android:required="false" />
              <application android:label="APPNAME_______________________"
                  android:icon="@drawable/icon"
                  android:theme="@android:style/Theme.Material.Light.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p template/src/main/java/com/h2a/template
          cat > template/src/main/java/com/h2a/template/MainActivity.java <<'EOF_FILE'
          package com.h2a.template;

          import android.Manifest;
          import android.app.Activity;
          import android.app.DownloadManager;
          import android.content.ContentValues;
          import android.print.PrintAttributes;
          import android.print.PrintManager;
          import android.view.View;
          import android.view.ViewGroup;
          import java.io.ByteArrayInputStream;
          import android.content.Intent;
          import android.content.pm.PackageManager;
          import android.net.Uri;
          import android.os.Bundle;
          import android.os.Environment;
          import android.provider.MediaStore;
          import android.util.Base64;
          import android.webkit.*;
          import android.widget.Toast;
          import java.io.IOException;
          import java.io.InputStream;
          import java.io.OutputStream;
          import java.util.ArrayList;
          import java.util.List;
          import java.util.Scanner;

          public class MainActivity extends Activity {
              private static final String HOME = "https://appassets.androidplatform.net/index.html";
              private WebView web;
              private ValueCallback<Uri[]> chooser;
              private PermissionRequest pending;
              private GeolocationPermissions.Callback geo;
              private String geoOrigin;
              private View fullView;
              private WebChromeClient.CustomViewCallback fullDone;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  web = new WebView(this);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setDomStorageEnabled(true);
                  s.setMediaPlaybackRequiresUserGesture(false);
                  web.addJavascriptInterface(new Saver(), "Android");
                  web.setWebViewClient(new WebViewClient() {
                      @Override public WebResourceResponse shouldInterceptRequest(WebView v, WebResourceRequest r) {
                          Uri u = r.getUrl();
                          if (!"appassets.androidplatform.net".equals(u.getHost())) return null;
                          String path = u.getPath();
                          if (path == null || path.equals("")) path = "/";
                          if (path.endsWith("/")) path += "index.html";
                          try {
                              return new WebResourceResponse(typeOf(path), "UTF-8", getAssets().open("www" + path));
                          } catch (IOException e) {
                              return new WebResourceResponse("text/plain", "UTF-8", 404, "Not Found", null,
                                      new ByteArrayInputStream(new byte[0]));
                          }
                      }

                      // tel:, mailto:, whatsapp: and similar links open in their own apps
                      @Override public boolean shouldOverrideUrlLoading(WebView v, WebResourceRequest r) {
                          String url = r.getUrl().toString();
                          if (url.startsWith("http:") || url.startsWith("https:")) return false;
                          try {
                              Intent i = url.startsWith("intent:")
                                      ? Intent.parseUri(url, Intent.URI_INTENT_SCHEME)
                                      : new Intent(Intent.ACTION_VIEW, r.getUrl());
                              i.addCategory(Intent.CATEGORY_BROWSABLE);
                              i.setComponent(null);
                              i.setSelector(null);
                              startActivity(i);
                          } catch (Exception e) {
                              Toast.makeText(MainActivity.this, "No app can open this link", Toast.LENGTH_SHORT).show();
                          }
                          return true;
                      }

                      @Override public void onPageFinished(WebView v, String url) {
                          try (InputStream in = getAssets().open("download.js")) {
                              v.evaluateJavascript(new Scanner(in, "UTF-8").useDelimiter("\\A").next(), null);
                          } catch (IOException e) {
                              Toast.makeText(MainActivity.this, e.toString(), Toast.LENGTH_LONG).show();
                          }
                      }
                  });
                  web.setWebChromeClient(new WebChromeClient() {
                      @Override public void onShowCustomView(View view, CustomViewCallback done) {
                          if (fullView != null) {
                              done.onCustomViewHidden();
                              return;
                          }
                          fullView = view;
                          fullDone = done;
                          view.setBackgroundColor(0xff000000);
                          ((ViewGroup) getWindow().getDecorView()).addView(view, new ViewGroup.LayoutParams(
                                  ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.MATCH_PARENT));
                      }
                      @Override public void onHideCustomView() {
                          closeFull();
                      }
                      @Override public void onGeolocationPermissionsShowPrompt(String origin,
                              GeolocationPermissions.Callback cb) {
                          if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION)
                                  == PackageManager.PERMISSION_GRANTED) {
                              cb.invoke(origin, true, false);
                          } else {
                              geo = cb;
                              geoOrigin = origin;
                              requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION,
                                      Manifest.permission.ACCESS_COARSE_LOCATION}, 3);
                          }
                      }
                      @Override public void onPermissionRequest(final PermissionRequest r) {
                          runOnUiThread(() -> ask(r));
                      }
                      @Override public boolean onShowFileChooser(WebView v, ValueCallback<Uri[]> cb,
                              FileChooserParams p) {
                          if (chooser != null) chooser.onReceiveValue(null);
                          chooser = cb;
                          startActivityForResult(p.createIntent(), 1);
                          return true;
                      }
                  });
                  web.setDownloadListener((url, agent, disposition, mime, length) -> {
                      if (!url.startsWith("http")) return;
                      String file = URLUtil.guessFileName(url, disposition, mime);
                      DownloadManager.Request q = new DownloadManager.Request(Uri.parse(url));
                      q.addRequestHeader("User-Agent", agent);
                      String cookie = CookieManager.getInstance().getCookie(url);
                      if (cookie != null) q.addRequestHeader("Cookie", cookie);
                      q.setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED);
                      q.setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, file);
                      ((DownloadManager) getSystemService(DOWNLOAD_SERVICE)).enqueue(q);
                      Toast.makeText(this, "Downloading " + file, Toast.LENGTH_SHORT).show();
                  });
                  setContentView(web);
                  web.loadUrl(HOME);
              }

              private void closeFull() {
                  if (fullView == null) return;
                  ((ViewGroup) getWindow().getDecorView()).removeView(fullView);
                  fullView = null;
                  fullDone.onCustomViewHidden();
              }

              private static String typeOf(String path) {
                  String ext = path.substring(path.lastIndexOf('.') + 1).toLowerCase();
                  switch (ext) {
                      case "html": case "htm": return "text/html";
                      case "js": case "mjs": return "text/javascript";
                      case "css": return "text/css";
                      case "json": return "application/json";
                      case "svg": return "image/svg+xml";
                      case "wasm": return "application/wasm";
                      case "woff": return "font/woff";
                      case "woff2": return "font/woff2";
                      case "ttf": return "font/ttf";
                      default:
                          String t = MimeTypeMap.getSingleton().getMimeTypeFromExtension(ext);
                          return t != null ? t : "application/octet-stream";
                  }
              }

              // Camera and microphone are requested only when the page asks for them
              private void ask(PermissionRequest r) {
                  List<String> need = new ArrayList<>();
                  for (String res : r.getResources()) {
                      String p = null;
                      if (PermissionRequest.RESOURCE_VIDEO_CAPTURE.equals(res)) p = Manifest.permission.CAMERA;
                      if (PermissionRequest.RESOURCE_AUDIO_CAPTURE.equals(res)) p = Manifest.permission.RECORD_AUDIO;
                      if (p != null && checkSelfPermission(p) != PackageManager.PERMISSION_GRANTED) need.add(p);
                  }
                  if (need.isEmpty()) {
                      r.grant(r.getResources());
                  } else {
                      pending = r;
                      requestPermissions(need.toArray(new String[0]), 2);
                  }
              }

              @Override public void onRequestPermissionsResult(int code, String[] p, int[] r) {
                  if (code == 3 && geo != null) {
                      boolean allowed = false;
                      for (int x : r) allowed = allowed || x == PackageManager.PERMISSION_GRANTED;
                      geo.invoke(geoOrigin, allowed, false);
                      geo = null;
                  }
                  if (code != 2 || pending == null) return;
                  boolean ok = r.length > 0;
                  for (int x : r) ok = ok && x == PackageManager.PERMISSION_GRANTED;
                  if (ok) pending.grant(pending.getResources()); else pending.deny();
                  pending = null;
              }

              @Override protected void onActivityResult(int req, int res, Intent data) {
                  if (req == 1 && chooser != null) {
                      chooser.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(res, data));
                      chooser = null;
                  }
              }

              @Override public void onBackPressed() {
                  if (fullView != null) closeFull();
                  else if (web.canGoBack()) web.goBack();
                  else super.onBackPressed();
              }

              // Saves photos and videos into the phone gallery, one piece at a time
              private class Saver {
                  private Uri uri;
                  private OutputStream out;

                  @JavascriptInterface public boolean begin(String name, String mime) {
                      try {
                          boolean video = mime.startsWith("video/");
                          boolean image = mime.startsWith("image/");
                          ContentValues v = new ContentValues();
                          v.put(MediaStore.MediaColumns.DISPLAY_NAME, name);
                          v.put(MediaStore.MediaColumns.MIME_TYPE, mime);
                          v.put(MediaStore.MediaColumns.RELATIVE_PATH,
                                  video ? "Movies" : image ? "Pictures" : "Download");
                          v.put(MediaStore.MediaColumns.IS_PENDING, 1);
                          uri = getContentResolver().insert(video
                                  ? MediaStore.Video.Media.EXTERNAL_CONTENT_URI
                                  : image ? MediaStore.Images.Media.EXTERNAL_CONTENT_URI
                                  : MediaStore.Downloads.EXTERNAL_CONTENT_URI, v);
                          out = getContentResolver().openOutputStream(uri);
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }

                  @JavascriptInterface public boolean chunk(String data) {
                      try {
                          out.write(Base64.decode(data, Base64.DEFAULT));
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }

                  @JavascriptInterface public void toast(final String text) {
                      runOnUiThread(() -> Toast.makeText(MainActivity.this, text, Toast.LENGTH_LONG).show());
                  }

                  @JavascriptInterface public void printPage() {
                      runOnUiThread(() -> ((PrintManager) getSystemService(PRINT_SERVICE)).print("page",
                              web.createPrintDocumentAdapter("page"), new PrintAttributes.Builder().build()));
                  }

                  @JavascriptInterface public boolean end() {
                      try {
                          out.close();
                          ContentValues v = new ContentValues();
                          v.put(MediaStore.MediaColumns.IS_PENDING, 0);
                          getContentResolver().update(uri, v, null, null);
                          return true;
                      } catch (Exception e) {
                          return false;
                      }
                  }
              }
          }
          EOF_FILE
          mkdir -p app
          cat > app/build.gradle <<'EOF_FILE'
          plugins { id 'com.android.application' }
          android {
              namespace 'com.h2a.converter'
              compileSdk 34
              defaultConfig { applicationId 'com.h2a.converter'; minSdk 29; targetSdk 34; versionCode 3; versionName '3.0' }
              sourceSets { main { assets.srcDirs += "$buildDir/templateAssets" } }
          }
          dependencies { implementation 'com.android.tools.build:apksig:8.5.2' }
          tasks.register('copyTemplate', Copy) {
              dependsOn ':template:assembleRelease'
              from project(':template').file('build/outputs/apk/release/template-release-unsigned.apk')
              into "$buildDir/templateAssets"
              rename { 'template.apk' }
          }
          tasks.named('preBuild') { dependsOn 'copyTemplate' }
          EOF_FILE
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'EOF_FILE'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application android:label="HTML to APK"
                  android:theme="@android:style/Theme.Material.Light">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF_FILE
          mkdir -p app/src/main/java/com/h2a/converter
          cat > app/src/main/java/com/h2a/converter/MainActivity.java <<'EOF_FILE'
          package com.h2a.converter;

          import android.app.Activity;
          import android.content.Intent;
          import android.graphics.Bitmap;
          import android.graphics.BitmapFactory;
          import android.graphics.Color;
          import android.net.Uri;
          import android.os.Bundle;
          import android.security.keystore.KeyGenParameterSpec;
          import android.security.keystore.KeyProperties;
          import android.widget.*;
          import com.android.apksig.ApkSigner;
          import java.io.*;
          import java.nio.charset.StandardCharsets;
          import java.security.*;
          import java.security.cert.X509Certificate;
          import java.util.*;
          import java.util.zip.*;

          public class MainActivity extends Activity {
              private EditText name;
              private TextView status;
              private Map<String, byte[]> site;
              private byte[] icon;
              private ImageView preview;
              private File result;

              @Override protected void onCreate(Bundle b) {
                  su
