---
layout: post
title: "從零開始在 Android 專案接入 Chaquopy"
date: '2026-11-26 10:43:33 +0800'
tags:
  - Android
  - Kotlin
  - Python
  - Chaquopy
permalink: /android-chaquopy-getting-started
categories: Android
excerpt: >-
  示範如何在全新的 Kotlin + Gradle Kotlin DSL Android App 中接入 Chaquopy 17.2 並執行 Python 函式，包含專案設定、Kotlin 呼叫範例、常見問題與 PhoneGo 差異說明。
---

這份文件示範在一個全新的 **Kotlin + Gradle Kotlin DSL** Android App 中執行 Python 函式。範例以 2026-11-26 的 [Chaquopy 17.2 官方文件](https://chaquo.com/chaquopy/doc/current/android.html) 為準；PhoneGo 本身使用 Chaquopy 16.0.0，差異見文末。

## 1. 建立 Android 專案

在 Android Studio 建立 **Empty Views Activity**，語言選 Kotlin，建置腳本選 Kotlin DSL。以下假設模組名稱是 `app`。

先確認專案的 `settings.gradle.kts` 在 `pluginManagement.repositories` 中包含 `mavenCentral()`。使用 Chaquopy 17.2 時，`minSdk` 至少為 **24**；一個 App 只應在**一個**模組套用 Chaquopy 插件。Android Gradle Plugin（AGP）版本須與 Chaquopy 版本相容，請核對[官方版本表](https://chaquo.com/chaquopy/doc/current/versions.html)。

```kotlin
// settings.gradle.kts：保留新專案原有內容，確認 pluginManagement 有這些來源。
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
```

## 2. 加入 Gradle 插件

在**專案根目錄**的 `build.gradle.kts` 加入 Chaquopy 版本；保留 Android Studio 產生的其他插件宣告：

```kotlin
plugins {
    id("com.chaquo.python") version "17.2.0" apply false
}
```

在 `app/build.gradle.kts` 套用插件，設定裝置 ABI、Python 版本及必要套件：

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.chaquo.python")
}

android {
    // 保留新專案原有的 namespace、compileSdk 等設定。
    defaultConfig {
        minSdk = 24
        ndk {
            // Apple Silicon 模擬器可用 arm64；一般桌面模擬器常用 x86_64。
            abiFilters += listOf("arm64-v8a", "x86_64")
        }
    }
}

chaquopy {
    defaultConfig {
        version = "3.10"
        buildPython("python3.10")
        pip {
            install("requests") // 只有範例 Python 程式真的需要時才加入。
        }
    }
}
```

`buildPython` 指的是**建置電腦**上的 Python，不是手機上的 Python。它的主、次版本必須與 `version` 一致；這個範例需要電腦能執行 `python3.10`。如果範例不用第三方套件，可以刪掉整個 `pip` 區塊。Chaquopy 會把選定的 Python 執行環境與相容套件封裝進 APK，手機不用另外安裝 Python。[官方 buildPython 與 pip 說明](https://chaquo.com/chaquopy/doc/current/android.html)

## 3. 建立 Python 檔案

Chaquopy 預設讀取 `app/src/main/python/`。建立：

```text
app/
└── src/main/
    ├── java/com/example/myapp/MainActivity.kt
    └── python/
        └── hello.py
```

`app/src/main/python/hello.py`：

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

Python 模組名稱是 `hello`，函式名稱是 `greet`。若程式碼在 `python/mypackage/hello.py`，則要有 `mypackage/__init__.py`，Kotlin 端以 `mypackage.hello` 載入。

## 4. 從 Kotlin 呼叫 Python

在 Activity 或 Service 中，先初始化 Python，再載入模組及呼叫函式。範例把工作放在背景執行緒，回主執行緒更新 UI：

```kotlin
import android.os.Bundle
import android.util.Log
import android.widget.TextView
import android.app.Activity
import com.chaquo.python.Python
import com.chaquo.python.android.AndroidPlatform

class MainActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val label = TextView(this)
        setContentView(label)

        Thread {
            try {
                if (!Python.isStarted()) {
                    Python.start(AndroidPlatform(applicationContext))
                }
                val module = Python.getInstance().getModule("hello")
                val answer = module.callAttr("greet", "Android").toString()
                runOnUiThread { label.text = answer }
            } catch (error: Exception) {
                Log.e("ChaquopyDemo", "Python 呼叫失敗", error)
                runOnUiThread { label.text = error.toString() }
            }
        }.start()
    }
}
```

![加入 Android 後的 Hello World 程式碼](/images/chaquopy/chaquopy_01.png)

範例使用 Android 內建的 `Activity`，不依賴 AppCompat。`Python.start` 每個程序只需呼叫一次；另一種方式是在 `AndroidManifest.xml` 的 `<application>` 設定 `android:name="com.chaquo.python.android.PyApplication"`，讓 App 啟動時初始化。[官方啟動方式與 Java/Kotlin API](https://chaquo.com/chaquopy/doc/current/java.html)

## 5. 同步、建置與驗證

1. 在 Android Studio 按 **Sync Project with Gradle Files**。
2. 選擇與 `abiFilters` 相符的模擬器或裝置，按 **Run**。
3. 畫面應顯示 `Hello, Android!`。

也可在專案根目錄使用 Gradle Wrapper：

```bash
./gradlew :app:assembleDebug
```

Windows 使用 `gradlew.bat :app:assembleDebug`。Python 程式碼變更後重新 Build/Run 即可；放在預設 `src/main/python` 的檔案**不需要先手動複製**。Gradle 輸出中的 `generateDebugPythonRequirements`、`mergeDebugPythonSources` 等任務可用來確認插件有參與建置。[官方原始碼與封裝說明](https://chaquo.com/chaquopy/doc/current/android.html)

## 6. 使用另一個 Python 原始碼目錄

若 Python 套件由專案其他位置共用，Chaquopy 17.2 支援在 `app/build.gradle.kts` 加入來源目錄，不必寫複製腳本：

```text
project/
├── app/
└── shared-python/
    └── mypackage/
        ├── __init__.py
        └── logic.py
```

```kotlin
chaquopy {
    sourceSets {
        getByName("main") {
            srcDir("../shared-python")
        }
    }
}
```

此時 Kotlin 可用 `getModule("mypackage.logic")`。注意加入的是**套件的父目錄**；同一個 build variant 的不同來源目錄也不應包含重複的 Python 檔名。[官方 sourceSets 設定](https://chaquo.com/chaquopy/doc/current/android.html)

## 常見問題

| 現象 | 檢查方向 |
|---|---|
| `No module named hello` | 檢查檔案是否在 `app/src/main/python/hello.py`、模組名稱是否正確，並重新 Build。 |
| `buildPython` 版本不符或 `.pyc` 編譯警告 | 電腦端 Python 的主、次版本要與 `chaquopy.defaultConfig.version` 相同。官方說明指出 `.pyc` 編譯失敗時可退回原始碼封裝，但會增加啟動成本。 |
| APK 無法安裝到模擬器 | 模擬器 ABI 必須包含在 `abiFilters` 中。 |
| Python 例外看不到 | 查 Android Studio Logcat 的 `python.stdout`、`python.stderr` 和 App 自己的錯誤 Log。[官方 Logcat 說明](https://chaquo.com/chaquopy/doc/current/android.html) |
| Python 寫檔失敗 | 原始碼目錄可能是唯讀；使用 App 私有儲存空間，例如 Python 的 `os.environ["HOME"]`。[官方檔案路徑說明](https://chaquo.com/chaquopy/doc/current/android.html) |

## 與 PhoneGo 的做法有何關係

PhoneGo 目前使用 `com.chaquo.python` **16.0.0**、AGP **8.7.3**，並把 ABI 限定為 `arm64-v8a`。它的 Python 主原始碼在儲存庫根目錄的 `phoneagent/`；`android-app/sync-python.sh` 先將其複製到 `app/src/main/python/`，接著 Gradle/Chaquopy 才封裝該目錄。**直接執行 Gradle Build 不會自動執行這個腳本。**

這是 PhoneGo 自己的建置流程，不是 Chaquopy 的必要步驟。從零建立的新專案可直接把 `.py` 放在 `src/main/python`，或依目前官方文件使用 `chaquopy.sourceSets` 指向共用目錄。PhoneGo 的 Gradle 檔案中「Chaquopy 沒有 Kotlin DSL `srcDir` API」註解與**目前**官方文件不一致；若要改動 PhoneGo 的 16.0.0 專案，應先核對該版本相容性，再決定是否移除複製腳本。

## 參考資料

- [Chaquopy Gradle plugin 官方文件](https://chaquo.com/chaquopy/doc/current/android.html)
- [Chaquopy 版本相容表](https://chaquo.com/chaquopy/doc/current/versions.html)
- [Chaquopy Java/Kotlin API](https://chaquo.com/chaquopy/doc/current/java.html)
