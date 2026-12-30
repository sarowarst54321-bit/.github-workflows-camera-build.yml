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
                  super.onCreate(b);
                  LinearLayout box = new LinearLayout(this);
                  box.setOrientation(LinearLayout.VERTICAL);
                  box.setPadding(48, 64, 48, 48);
                  TextView title = new TextView(this);
                  title.setText("HTML to APK");
                  title.setTextSize(28);
                  title.setTextColor(Color.rgb(21, 101, 192));
                  name = new EditText(this);
                  name.setHint("অ্যাপের নাম (সর্বোচ্চ ৩০ অক্ষর)");
                  preview = new ImageView(this);
                  status = new TextView(this);
                  status.setTextSize(16);
                  status.setText("HTML অথবা ZIP ফাইল বাছাই করুন");
                  box.addView(title);
                  box.addView(name);
                  box.addView(button("১. HTML / ZIP ফাইল বাছাই", v -> pick(1, "*/*")));
                  box.addView(button("২. আইকন বাছাই (ইচ্ছা হলে)", v -> pick(3, "image/*")));
                  box.addView(preview, new LinearLayout.LayoutParams(192, 192));
                  box.addView(button("৩. APK তৈরি ও সেভ", v -> make()));
                  box.addView(status);
                  ScrollView scroll = new ScrollView(this);
                  scroll.addView(box);
                  setContentView(scroll);
              }

              private Button button(String text, android.view.View.OnClickListener l) {
                  Button b = new Button(this);
                  b.setText(text);
                  b.setOnClickListener(l);
                  return b;
              }

              private void pick(int req, String type) {
                  Intent i = new Intent(Intent.ACTION_OPEN_DOCUMENT);
                  i.addCategory(Intent.CATEGORY_OPENABLE);
                  i.setType(type);
                  startActivityForResult(i, req);
              }

              private void make() {
                  String n = name.getText().toString().trim();
                  if (site == null || n.isEmpty() || n.length() > 30) {
                      status.setText("ফাইল বাছাই করুন ও ৩০ অক্ষরের মধ্যে নাম দিন");
                      return;
                  }
                  status.setText("তৈরি হচ্ছে...");
                  new Thread(() -> {
                      try {
                          result = build(n);
                          runOnUiThread(() -> {
                              Intent i = new Intent(Intent.ACTION_CREATE_DOCUMENT);
                              i.addCategory(Intent.CATEGORY_OPENABLE);
                              i.setType("application/vnd.android.package-archive");
                              i.putExtra(Intent.EXTRA_TITLE, n + ".apk");
                              startActivityForResult(i, 2);
                          });
                      } catch (Exception e) {
                          runOnUiThread(() -> status.setText("সমস্যা: " + e));
                      }
                  }).start();
              }

              @Override protected void onActivityResult(int req, int res, Intent data) {
                  if (res != RESULT_OK || data == null) return;
                  Uri uri = data.getData();
                  try {
                      if (req == 2) {
                          try (InputStream in = new FileInputStream(result);
                               OutputStream out = getContentResolver().openOutputStream(uri)) {
                              out.write(read(in));
                          }
                          status.setText("APK সেভ হয়েছে");
                          return;
                      }
                      byte[] d;
                      try (InputStream in = getContentResolver().openInputStream(uri)) {
                          d = read(in);
                      }
                      if (req == 1) {
                          site = null;
                          site = load(d);
                          status.setText("নেওয়া হয়েছে: " + site.size() + " টি ফাইল");
                      } else {
                          Bitmap bm = BitmapFactory.decodeByteArray(d, 0, d.length);
                          if (bm == null) throw new IOException("ছবি পড়া যায়নি");
                          Bitmap small = Bitmap.createScaledBitmap(bm, 192, 192, true);
                          ByteArrayOutputStream o = new ByteArrayOutputStream();
                          small.compress(Bitmap.CompressFormat.PNG, 100, o);
                          icon = o.toByteArray();
                          preview.setImageBitmap(small);
                      }
                  } catch (Exception e) {
                      status.setText("সমস্যা: " + e.getMessage());
                  }
              }

              // A ZIP keeps its folders; the folder that holds index.html becomes the root
              static Map<String, byte[]> load(byte[] d) throws IOException {
                  Map<String, byte[]> out = new LinkedHashMap<>();
                  if (d.length < 2 || d[0] != 'P' || d[1] != 'K') {
                      out.put("index.html", d);
                      return out;
                  }
                  Map<String, byte[]> all = new LinkedHashMap<>();
                  long total = 0;
                  try (ZipInputStream in = new ZipInputStream(new ByteArrayInputStream(d))) {
                      for (ZipEntry e; (e = in.getNextEntry()) != null; ) {
                          if (e.isDirectory() || e.getName().startsWith("__MACOSX")) continue;
                          byte[] f = read(in);
                          total += f.length;
                          if (total > 80_000_000) throw new IOException("ZIP ফাইলটি অনেক বড়");
                          all.put(e.getName(), f);
                      }
                  }
                  String root = null;
                  for (String k : all.keySet()) {
                      if (k.equals("index.html") || k.endsWith("/index.html")) {
                          String r = k.substring(0, k.length() - "index.html".length());
                          if (root == null || r.length() < root.length()) root = r;
                      }
                  }
                  if (root == null) throw new IOException("ZIP-এ index.html নেই");
                  for (Map.Entry<String, byte[]> e : all.entrySet()) {
                      if (e.getKey().startsWith(root)) out.put(e.getKey().substring(root.length()), e.getValue());
                  }
                  return out;
              }

              private static byte[] read(InputStream in) throws IOException {
                  ByteArrayOutputStream o = new ByteArrayOutputStream();
                  byte[] buf = new byte[8192];
                  for (int n; (n = in.read(buf)) > 0; ) o.write(buf, 0, n);
                  return o.toByteArray();
              }

              // Replaces a UTF-16 string in the binary manifest with one of equal length
              private static void patch(byte[] data, String from, String to) throws IOException {
                  byte[] a = from.getBytes(StandardCharsets.UTF_16LE);
                  byte[] b = to.getBytes(StandardCharsets.UTF_16LE);
                  int hits = 0;
                  for (int i = 0; i + a.length <= data.length; i++) {
                      int j = 0;
                      while (j < a.length && data[i + j] == a[j]) j++;
                      if (j == a.length) {
                          System.arraycopy(b, 0, data, i, b.length);
                          hits++;
                      }
                  }
                  if (hits == 0) throw new IOException("Template text not found: " + from);
              }

              private File build(String appName) throws Exception {
                  // Same name gives same package, so a rebuilt app installs as an update
                  byte[] h = MessageDigest.getInstance("SHA-256").digest(appName.getBytes(StandardCharsets.UTF_8));
                  StringBuilder id = new StringBuilder("com.h2a.gen.");
                  for (int i = 0; i < 8; i++) id.append((char) ('a' + (h[i] & 255) % 26));
                  StringBuilder label = new StringBuilder(appName);
                  while (label.length() < 30) label.append(' ');

                  File unsigned = new File(getCacheDir(), "unsigned.apk");
                  File signed = new File(getCacheDir(), "signed.apk");
                  Count count = new Count(new FileOutputStream(unsigned));
                  try (ZipInputStream in = new ZipInputStream(getAssets().open("template.apk"));
                       ZipOutputStream out = new ZipOutputStream(count)) {
                      for (ZipEntry e; (e = in.getNextEntry()) != null; ) {
                          if (e.getName().startsWith("assets/www/")) continue;
                          byte[] d = read(in);
                          if (e.getName().equals("AndroidManifest.xml")) {
                              patch(d, "com.h2a.gen.aaaaaaaa", id.toString());
                              patch(d, "APPNAME_______________________", label.toString());
                          }
                          if (icon != null && e.getName().startsWith("res/") && e.getName().endsWith(".png")) d = icon;
                          put(out, count, e.getName(), d, e.getMethod() == ZipEntry.STORED);
                      }
                      for (Map.Entry<String, byte[]> f : site.entrySet()) {
                          put(out, count, "assets/www/" + f.getKey(), f.getValue(), false);
                      }
                  }

                  KeyStore ks = KeyStore.getInstance("AndroidKeyStore");
                  ks.load(null);
                  if (!ks.containsAlias("h2a")) {
                      KeyPairGenerator g = KeyPairGenerator.getInstance("RSA", "AndroidKeyStore");
                      g.initialize(new KeyGenParameterSpec.Builder("h2a", KeyProperties.PURPOSE_SIGN)
                              .setKeySize(2048)
                              .setDigests(KeyProperties.DIGEST_SHA256, KeyProperties.DIGEST_SHA512)
                              .setSignaturePaddings(KeyProperties.SIGNATURE_PADDING_RSA_PKCS1)
                              .build());
                      g.generateKeyPair();
                  }
                  ApkSigner.SignerConfig signer = new ApkSigner.SignerConfig.Builder("h2a",
                          (PrivateKey) ks.getKey("h2a", null),
                          Collections.singletonList((X509Certificate) ks.getCertificate("h2a"))).build();
                  signed.delete();
                  new ApkSigner.Builder(Collections.singletonList(signer))
                          .setInputApk(unsigned).setOutputApk(signed)
                          .setMinSdkVersion(29)
                          .setV1SigningEnabled(false).setV2SigningEnabled(true)
                          .build().sign();
                  return signed;
              }

              private static void put(ZipOutputStream out, Count count, String name, byte[] d, boolean stored)
                      throws IOException {
                  ZipEntry e = new ZipEntry(name);
                  if (stored) {
                      CRC32 crc = new CRC32();
                      crc.update(d);
                      e.setMethod(ZipEntry.STORED);
                      e.setSize(d.length);
                      e.setCompressedSize(d.length);
                      e.setCrc(crc.getValue());
                      out.flush();
                      long start = count.n + 30 + name.getBytes(StandardCharsets.UTF_8).length;
                      int pad = (int) ((4 - start % 4) % 4);
                      if (pad > 0) {
                          byte[] extra = new byte[4 + pad]; // 4-byte header keeps the same alignment
                          extra[0] = 0x35;
                          extra[1] = (byte) 0xd9;
                          extra[2] = (byte) pad;
                          e.setExtra(extra);
                      }
                  }
                  out.putNextEntry(e);
                  out.write(d);
                  out.closeEntry();
              }

              private static class Count extends FilterOutputStream {
                  long n;
                  Count(OutputStream o) { super(o); }
                  @Override public void write(int b) throws IOException { out.write(b); n++; }
                  @Override public void write(byte[] b, int off, int len) throws IOException {
                      out.write(b, off, len);
                      n += len;
                  }
              }
          }
          EOF_FILE
          mkdir -p template/src/main/assets
          cat > template/src/main/assets/download.js <<'EOF_FILE'
          (function () {
            if (window.__dl || !window.Android) return;
            window.__dl = true;
            window.print = () => Android.printPage();
            let queue = Promise.resolve();
            const b64 = blob => new Promise(res => {
              const r = new FileReader();
              r.onload = () => res(r.result.slice(r.result.indexOf(';base64,') + 8));
              r.readAsDataURL(blob);
            });
            function save(url, name) {
              const data = fetch(url).then(r => r.blob()); // start now, before the page revokes the link
              queue = queue.then(async () => {
                const blob = await data, mime = blob.type.split(';')[0] || 'application/octet-stream';
                const ext = (mime.split('/')[1] || 'bin').split('+')[0].replace('octet-stream', 'bin').replace('plain', 'txt');
                const file = name || 'file_' + Date.now() + '.' + ext;
                let ok = Android.begin(file, mime);
                for (let i = 0; ok && i < blob.size; i += 262144) ok = Android.chunk(await b64(blob.slice(i, i + 262144)));
                ok = Android.end() && ok;
                Android.toast(ok ? 'Saved: ' + file : 'Save failed: ' + file);
              }).catch(e => Android.toast('Save failed: ' + e));
            }
            const local = a => a && a.href && /^(blob|data):/.test(a.href);
            const click = HTMLAnchorElement.prototype.click;
            HTMLAnchorElement.prototype.click = function () {
              if (local(this)) save(this.href, this.download); else click.call(this);
            };
            document.addEventListener('click', e => {
              const a = e.target.closest && e.target.closest('a');
              if (local(a)) { e.preventDefault(); save(a.href, a.download); }
            }, true);
          })();
          EOF_FILE
          mkdir -p template/src/main/res/drawable-nodpi
          echo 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 | base64 -d > template/src/main/res/drawable-nodpi/icon.png
      - name: Build
        run: gradle --no-daemon :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: html-to-apk
          path: app/build/outputs/apk/debug/app-debug.apk
