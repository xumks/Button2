# Button

一个简单的 Android 布局示例项目，演示 `LinearLayout` 的横向、纵向排列以及 `layout_weight` 的空间分配效果。

## 项目简介

本项目使用 Java 与 Android Gradle Plugin 构建，主界面由 `activity_main.xml` 定义，包含：

- 顶部横向排列的 4 个彩色区域：`red`、`green`、`blue`、`yellow`
- 中间纵向排列的 4 行文本：`row one`、`row two`、`row three`、`row four`
- 底部一个占满宽度的按钮区域

## 运行截图

![运行截图](./ScreenShot_2026-06-27_201839_514.png)

## 项目结构

```text
Button2/
├── app/
│   ├── src/main/java/ice/hrbeu/button/MainActivity.java
│   ├── src/main/res/layout/activity_main.xml
│   └── src/main/res/values/strings.xml
├── gradle/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── ScreenShot_2026-06-27_201839_514.png
```

## 环境要求

- Android Studio
- JDK 8 或更高版本
- Android SDK Platform 34
- Gradle Wrapper，项目已自带 `gradlew` 与 `gradlew.bat`

## 快速开始

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle 同步完成。
3. 连接 Android 设备或启动模拟器。
4. 点击 Android Studio 的 `Run` 按钮运行应用。

也可以在 Windows 终端中执行：

```powershell
.\gradlew.bat assembleDebug
```

生成的 Debug APK 位于：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 核心文件

- `app/src/main/java/ice/hrbeu/button/MainActivity.java`：应用入口 Activity，加载主界面布局。
- `app/src/main/res/layout/activity_main.xml`：主界面布局文件，定义彩色区域、文本行和按钮。
- `app/src/main/res/values/strings.xml`：应用名称和按钮文本等字符串资源。

## 技术要点

- 使用 `LinearLayout` 组织页面结构。
- 使用 `android:orientation="horizontal"` 实现横向彩色分栏。
- 使用 `android:orientation="vertical"` 实现纵向文本列表。
- 使用 `android:layout_weight` 控制控件在父容器中的空间占比。

