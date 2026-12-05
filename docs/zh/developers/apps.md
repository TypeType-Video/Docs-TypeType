# 电视和 Android 应用

两个应用都使用 Kotlin 和 Jetpack Compose，只与 TypeType 服务器通信，彼此不共享代码。

## 电视应用 {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) 是 Android TV 客户端，采用 GPL-3.0 许可证。

| 模块 | 作用 |
| --- | --- |
| `app` | Activity、启动和路由栈 |
| `core:data` | 模型、API、会话和网络 |
| `core:playback` | 格式选择、SABR 播放器和标准播放器 |
| `core:ui`、`core:resources` | 主题、组件、文字和图片 |
| `feature:*` | 每类界面一个模块：首页、搜索、媒体库、设置、合集、详情、播放器、登录 |
| `player` | SABR 播放所用的 Media3 数据源 |

```sh
./gradlew testDebugUnitTest :app:assembleDebug
```

需要 JDK 17 或更高版本以及 Android SDK，并设置 `ANDROID_HOME`。

影响代码的因素：

- **遥控器。** 每个界面都能用方向键、确定键和返回键操作。每个列表都会滚动到获得焦点的项目，每个可获得焦点的
  元素都会告诉 TalkBack 它是什么、按确定键会做什么。
- **内存。** 电视盒子给每个应用大约 128 MB 的 Java 堆。列表逐页加载，在接近末尾前几项时加载下一页，媒体缓冲
  按字节设上限。
- **速度。** 请在真实电视盒子上用 release 构建评估；debug 构建要慢好几倍。

## Android 应用 {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) 是手机和平板客户端。它使用 Material 3、
Media3、Retrofit 和 OkHttp、Room 和 DataStore、WorkManager 和 Hilt，支持 Android 6（API 23）及以上版本。

```sh
./gradlew :app:assembleDebug
```

它的 `CONTRIBUTING.md` 介绍了各模块和提交拉取请求前要运行的检查，包括插桩测试
（`./gradlew :feature:home:connectedDebugAndroidTest`）。

## 两个应用的共同点 {#both}

- 它们在运行时获取实例提供的功能（`/instance`），因此某个功能可能取决于服务器版本。
- 用代码登录使用 `/auth/device/start` 和 `/auth/device/token`；用户在 `/link` 上批准。
- 文字是翻译后的资源；新文字要加入每个语言文件。
