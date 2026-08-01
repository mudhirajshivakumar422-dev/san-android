# san-android#!/bin/bash
set -e

echo "== Creating San Android project =="
mkdir -p san-android/app/src/main/java/com/sanx/san
mkdir -p san-android/app/src/main/res/layout
mkdir -p san-android/app/src/main/res/values
cd san-android

cat > settings.gradle.kts <<'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "San"
include(":app")
EOF

cat > build.gradle.kts <<'EOF'
plugins {
    id("com.android.application") version "8.5.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
EOF

cat > app/build.gradle.kts <<'EOF'
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.sanx.san"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.sanx.san"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
}
EOF

cat > app/src/main/AndroidManifest.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.CALL_PHONE" />
    <uses-permission android:name="android.permission.SEND_SMS" />
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />

    <application
        android:allowBackup="true"
        android:label="San"
        android:theme="@style/Theme.San">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".SanNotificationListener"
            android:label="San Notifications"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"
            android:exported="false">
            <intent-filter>
                <action android:name="android.service.notification.NotificationListenerService" />
            </intent-filter>
        </service>
    </application>
</manifest>
EOF

cat > app/src/main/res/values/strings.xml <<'EOF'
<resources>
    <string name="app_name">San</string>
</resources>
EOF

cat > app/src/main/res/values/themes.xml <<'EOF'
<resources>
    <style name="Theme.San" parent="android:Theme.Material.Light.NoActionBar" />
</resources>
EOF

cat > app/src/main/res/layout/activity_main.xml <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#030711"
    android:padding="16dp">

    <EditText
        android:id="@+id/apiKeyInput"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Paste your Anthropic API key here"
        android:textColorHint="#5B7A94"
        android:textColor="#D7F0FF" />

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:layout_marginTop="8dp">
        <TextView
            android:id="@+id/chatLog"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textColor="#D7F0FF"
            android:text="San is ready." />
    </ScrollView>

    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp">

        <EditText
            android:id="@+id/messageInput"
            android:layout_width="0dp"
            android:layout_weight="1"
            android:layout_height="wrap_content"
            android:hint="Message San..."
            android:textColorHint="#5B7A94"
            android:textColor="#D7F0FF" />

        <Button
            android:id="@+id/micButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Mic" />

        <Button
            android:id="@+id/sendButton"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Send" />
    </LinearLayout>
</LinearLayout>
EOF

cat > app/src/main/java/com/sanx/san/MainActivity.kt <<'EOF'
package com.sanx.san

import android.Manifest
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Bundle
import android.speech.RecognizerIntent
import android.speech.tts.TextToSpeech
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import okhttp3.*
import org.json.JSONArray
import org.json.JSONObject
import java.io.IOException
import java.util.Locale

class MainActivity : AppCompatActivity(), TextToSpeech.OnInitListener {

    private lateinit var chatLog: TextView
    private lateinit var messageInput: EditText
    private lateinit var apiKeyInput: EditText
    private lateinit var tts: TextToSpeech
    private val client = OkHttpClient()
    private val history = JSONArray()
    private val REQ_PERMISSIONS = 100
    private val REQ_VOICE = 200

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        chatLog = findViewById(R.id.chatLog)
        messageInput = findViewById(R.id.messageInput)
        apiKeyInput = findViewById(R.id.apiKeyInput)
        tts = TextToSpeech(this, this)

        val prefs = getSharedPreferences("san", MODE_PRIVATE)
        apiKeyInput.setText(prefs.getString("api_key", ""))

        findViewById<Button>(R.id.sendButton).setOnClickListener {
            val text = messageInput.text.toString().trim()
            if (text.isNotEmpty()) {
                prefs.edit().putString("api_key", apiKeyInput.text.toString()).apply()
                messageInput.setText("")
                handleInput(text)
            }
        }

        findViewById<Button>(R.id.micButton).setOnClickListener {
            val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH)
            intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
            intent.putExtra(RecognizerIntent.EXTRA_PROMPT, "Speak to San...")
            startActivityForResult(intent, REQ_VOICE)
        }

        requestNeededPermissions()
    }

    private fun requestNeededPermissions() {
        val perms = arrayOf(
            Manifest.permission.RECORD_AUDIO,
            Manifest.permission.CALL_PHONE,
            Manifest.permission.SEND_SMS
        )
        val missing = perms.filter {
            ContextCompat.checkSelfPermission(this, it) != PackageManager.PERMISSION_GRANTED
        }
        if (missing.isNotEmpty()) {
            ActivityCompat.requestPermissions(this, missing.toTypedArray(), REQ_PERMISSIONS)
        }
    }

    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (requestCode == REQ_VOICE && data != null) {
            val results = data.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS)
            val spoken = results?.get(0) ?: return
            handleInput(spoken)
        }
    }

    private fun appendLog(who: String, text: String) {
        runOnUiThread {
            chatLog.append("\n\n$who: $text")
        }
    }

    private fun handleInput(text: String) {
        appendLog("You", text)
        val lower = text.lowercase(Locale.US)

        if (lower.startsWith("open ")) {
            openApp(lower.removePrefix("open ").trim())
            return
        }
        if (lower.startsWith("call ")) {
            callNumber(text.removePrefix("call ").trim())
            return
        }
        askSan(text)
    }

    private fun openApp(appName: String) {
        val pm = packageManager
        val apps = pm.getInstalledApplications(PackageManager.GET_META_DATA)
        val match = apps.find {
            pm.getApplicationLabel(it).toString().lowercase(Locale.US).contains(appName)
        }
        if (match != null) {
            val launchIntent = pm.getLaunchIntentForPackage(match.packageName)
            if (launchIntent != null) {
                startActivity(launchIntent)
                appendLog("San", "Opening ${pm.getApplicationLabel(match)}.")
                return
            }
        }
        appendLog("San", "I couldn't find an app matching \"$appName\".")
    }

    private fun callNumber(number: String) {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CALL_PHONE)
            != PackageManager.PERMISSION_GRANTED) {
            appendLog("San", "I don't have call permission yet. Grant it in Settings.")
            return
        }
        val intent = Intent(Intent.ACTION_CALL)
        intent.data = Uri.parse("tel:$number")
        startActivity(intent)
        appendLog("San", "Calling $number.")
    }

    private fun askSan(userText: String) {
        val apiKey = apiKeyInput.text.toString().trim()
        if (apiKey.isEmpty()) {
            appendLog("San", "I need an Anthropic API key first. Paste it in the box above.")
            return
        }
        history.put(JSONObject().put("role", "user").put("content", userText))

        val body = JSONObject()
        body.put("model", "claude-sonnet-5")
        body.put("max_tokens", 800)
        body.put("system", "You are San, a personal AI assistant in the style of J.A.R.V.I.S. Be concise and direct.")
        body.put("messages", history)

        val request = Request.Builder()
            .url("https://api.anthropic.com/v1/messages")
            .addHeader("x-api-key", apiKey)
            .addHeader("anthropic-version", "2023-06-01")
            .addHeader("content-type", "application/json")
            .post(RequestBody.create(MediaType.parse("application/json"), body.toString()))
            .build()

        client.newCall(request).enqueue(object : Callback {
            override fun onFailure(call: Call, e: IOException) {
                appendLog("San", "Connection error: ${e.message}")
            }

            override fun onResponse(call: Call, response: Response) {
                val respBody = response.body?.string() ?: return
                val json = JSONObject(respBody)
                val content = json.optJSONArray("content")
                val reply = StringBuilder()
                if (content != null) {
                    for (i in 0 until content.length()) {
                        val block = content.getJSONObject(i)
                        if (block.optString("type") == "text") {
                            reply.append(block.optString("text"))
                        }
                    }
                }
                val finalReply = if (reply.isEmpty()) "No reply received." else reply.toString()
                history.put(JSONObject().put("role", "assistant").put("content", finalReply))
                appendLog("San", finalReply)
                runOnUiThread {
                    tts.speak(finalReply, TextToSpeech.QUEUE_FLUSH, null, null)
                }
            }
        })
    }

    override fun onInit(status: Int) {
        if (status == TextToSpeech.SUCCESS) {
            tts.language = Locale.US
        }
    }
}
EOF

cat > app/src/main/java/com/sanx/san/SanNotificationListener.kt <<'EOF'
package com.sanx.san

import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification
import android.util.Log

class SanNotificationListener : NotificationListenerService() {
    override fun onNotificationPosted(sbn: StatusBarNotification) {
        val title = sbn.notification.extras.getString("android.title") ?: ""
        val text = sbn.notification.extras.getCharSequence("android.text")?.toString() ?: ""
        Log.d("San", "Notification: $title - $text")
    }
}
EOF

echo "== Project files created =="
echo "== Installing Android SDK (takes a few minutes) =="

cd ..
mkdir -p android-sdk
cd android-sdk
if [ ! -d "cmdline-tools/latest" ]; then
  wget -q https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip -O cmdtools.zip
  unzip -q cmdtools.zip
  mkdir -p cmdline-tools/latest
  mv cmdline-tools/bin cmdline-tools/lib cmdline-tools/NOTICE.txt cmdline-tools/source.properties cmdline-tools/latest/ 2>/dev/null || true
fi
export ANDROID_HOME=$(pwd)
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools

yes | sdkmanager --licenses > /dev/null
sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0" > /dev/null

echo "sdk.dir=$ANDROID_HOME" > ../san-android/local.properties

echo "== Getting Gradle =="
cd ../san-android
if [ ! -f gradlew ]; then
  wget -q https://services.gradle.org/distributions/gradle-8.7-bin.zip -O /tmp/gradle.zip
  unzip -q /tmp/gradle.zip -d /tmp
  /tmp/gradle-8.7/bin/gradle wrapper --gradle-version 8.7
fi

echo "== Building San.apk (first build can take several minutes) =="
chmod +x gradlew
./gradlew assembleDebug

echo ""
echo "===================================================="
echo "DONE. Your APK is at:"
echo "san-android/app/build/outputs/apk/debug/app-debug.apk"
echo "===================================================="
