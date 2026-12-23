# Unity Android JDK / SDK / NDK 离线整理手册

> 适用场景：离线安装 Unity 安卓开发环境。编辑器、Android Support、Windows IL2CPP 等是 exe 安装包，双击就能装；JDK / SDK / NDK 是 zip 压缩包，没有安装程序，需要手动解压并整理目录结构，Unity 才能识别。
>
> 本文讲的是通用整理方法，不绑定某个 Unity 版本。具体版本用到的文件清单见文末附录示例。

## 零、方案定位与注意事项

### 这是不是正规做法

是。Unity 官方支持两种方式配置安卓依赖：

1. **推荐方式**：用 Unity Hub 安装 Android Build Support、Android SDK & NDK Tools、OpenJDK 三个模块，由 Unity 自动放好；
2. **自定义方式**：在 External Tools 里取消 `Installed with Unity (recommended)`，自己指定 JDK / SDK / NDK 文件夹。

本文属于第 2 种。手工整理出的 `sdk` 目录结构与 Hub 安装后的 `AndroidPlayer\SDK` 结构一致，Unity 可以正常识别。

### 什么时候用这种方式

适用于只有离线压缩包、没有 Hub 联网下载条件的情况。

如果有一台已经用 Hub 装好安卓环境的机器，可以直接把 `Editor\Data\PlaybackEngines\AndroidPlayer\` 下的 `SDK`、`NDK`、`OpenJDK` 三个文件夹整体复制过来，再按第五节指定路径，更省事。

### 版本必须匹配

- 文中的版本号（build-tools 版本、`android-XX`、NDK 版本、JDK 版本）都是示例，**每个 Unity 版本要求的具体版本不同**；
- 指定自定义路径后，Unity 可能提示「not officially supported」，表示 Unity 只对自带版本做过测试，不影响使用。

### sdk-tools

`sdk-tools-windows-4333796.zip` 解压出 `tools` 目录，放入 `sdk\tools`。它是旧版 SDK 工具，已被 `cmdline-tools` 取代，Unity 官方模块清单里仍然带有它。

## 一、整体思路

1. 查清你的 Unity 版本要求的 JDK、SDK、NDK 版本；
2. 下载对应的 zip 包；
3. 整理成 `jdk`、`ndk`、`sdk` 三个文件夹；
   - JDK 一个文件夹；
   - NDK 一个文件夹；
   - SDK 是把多个 zip 解压后合并进同一个 `sdk` 文件夹；
4. 在 Unity 的 External Tools 里指定这三个文件夹。

## 二、第 1 步：确认版本并下载

### 怎么确认需要哪个版本

- Unity Hub 里该版本的模块列表（Android Build Support、OpenJDK、Android SDK & NDK Tools）；
- 或在 Unity 的 `External Tools` 面板里看提示，版本不对会有黄色警告。

### 用 Release API 查某个版本的包清单和改名规则

Unity 官方的 Release API 会返回每个版本的全部模块信息，包括下载地址、解压到哪个目录、解压后要改什么名字。网址里的 `version` 换成你的版本号：

```
https://services.api.unity.com/unity/editor/release/v1/releases?version=2022.3.61f1&platform=WINDOWS
```

返回的 JSON 里，按下面的层级找安卓相关内容：

- `results[0].downloads[0]`：编辑器主包，`url` 是编辑器 exe 的下载地址；
- `downloads[0].modules[]`：模块列表，找 `"id": "android"`（Android Build Support）；
- `android` 模块的 `subModules[]`：NDK、JDK 和各个 SDK 组件，每一项有：
  - `url`：zip 下载地址；
  - `destination`：解压到哪个目录（`{UNITY_PATH}` 代表编辑器安装目录）；
  - `extractedPathRename`：有的话，表示解压后需要改名，`from` 是解压出来的名字，`to` 是要改成的名字；没有这个字段就表示解压出来直接放对位置即可。

把 `subModules[]` 里每个 zip 下载下来，按 `destination` 和 `extractedPathRename` 解压整理，得到的就是和 Hub 安装完全一致的目录。

### JDK 的两种来源

| 来源 | 举例 | 说明 |
|---|---|---|
| Unity 模块自带的 OpenJDK | `jdk11.0.14.1-...` | 跟随 Unity 模块下载，也可以用 Hub 直接装 |
| Oracle 官网的标准 JDK | `jdk-11.0.26` | 自己去 Oracle 官网下载 |

只要大版本一致（比如都是 JDK 11），两种都可以用。

## 三、第 2 步：整理成三个文件夹

最终结构：

```
jdk\
ndk\
sdk\
```

- `jdk`：JDK 压缩包解压后的文件夹（里面能看到 `bin`、`lib` 等）；
- `ndk`：NDK 压缩包解压后的文件夹（里面能看到 `build`、`toolchains` 等）；
- `sdk`：按下节结构，把多个 zip 的内容合并进去。

## 四、第 3 步：SDK 内部结构（重点）

```
sdk\
├── build-tools\                  # build-tools 的 zip 解压后，改名为 build-tools
│   └── <版本号>\                 # 里面必须是版本号目录，例如 34.0.0
├── platforms\                    # 新建 platforms 文件夹
│   └── android-<API级别>\        # 各个 platform 的 zip 解压后放到这里，例如 android-33
├── platform-tools\               # platform-tools 的 zip 解压后，改名为 platform-tools
│   └── adb.exe
├── tools\                        # sdk-tools 的 zip 解压后，把里面的 tools 放到这里
│   └── bin\
├── cmdline-tools\                # commandlinetools 的 zip 解压后，改名为 cmdline-tools
│   └── <版本号>\                 # 里面的 cmdline-tools 文件夹改名，例如 6.0
│       ├── bin\
│       │   └── sdkmanager.bat
│       ├── lib\
│       └── NOTICE.txt
└── cmake\                        # 如果 Unity 提示需要 cmake，放在这里
    └── <版本号>\                 # 例如 3.22.1
        └── bin\
```

### 命名规则

1. **build-tools**：必须是 `build-tools\<版本号>\`（比如 `34.0.0`），不能用 `android-14` 这类名字。
2. **platforms**：必须统一放在 `platforms\android-XX\` 下面，Unity 才能找到对应的 API Level。注意有些 platform 的 zip 解压出来的文件夹名是错的（例如 `platform-33_r02.zip` 解压出来是 `android-13`），必须改成 `android-33`。
3. **cmdline-tools**：必须能找到 `cmdline-tools\<目录>\bin\sdkmanager.bat`，否则 Unity 报 "Command-line tools not found"。`<目录>` 用版本号（Unity 官方模块安装时用的是版本号，例如 `6.0`）或 `latest` 都可以。
4. **platform-tools**：文件夹名就是 `platform-tools`，不要带 `_r32.0.0-windows` 之类的后缀。
5. **带版本后缀的文件夹**（如 `platform-tools_r32.0.0-windows`），统一改成不带后缀的标准名字，Unity 会直接识别。
6. **改名的依据**：每个版本具体哪些文件夹要改名，以 Release API 返回的 `extractedPathRename` 为准，见第二节。

## 五、第 4 步：在 Unity 里指定路径

菜单：`Edit > Preferences > External Tools > Android`

| 项目 | 操作 |
|---|---|
| JDK | 取消 `JDK Installed with Unity (recommended)` 勾选，指定 `jdk` 文件夹 |
| SDK | 取消 `Android SDK Tools Installed with Unity (recommended)` 勾选，指定 `sdk` 文件夹 |
| NDK | 取消 `Android NDK Installed with Unity (recommended)` 勾选，指定 `ndk` 文件夹 |

- 路径指到文件夹根目录，不要指到里面的子目录；
- 右侧的 `Copy Path` 按钮可以复制当前路径。

### 多个 Unity 版本并存时

其他非离线安装的 Unity 可能会受影响。处理办法：

1. 手动勾选 `Installed with Unity (recommended)`，然后点 `Copy Path` 复制默认路径；
2. 路径不完整时，按该路径新建对应文件夹，把 `sdk`、`ndk` 复制过去；
3. JDK 也可以这样处理；如果它不影响其他版本，可以不管。

## 六、核对清单

- [ ] JDK、SDK、NDK 的版本和 Unity 版本要求的一致；
- [ ] `sdk\build-tools\<版本号>\` 层级正确；
- [ ] `sdk\platforms\android-XX\` 层级正确；
- [ ] `sdk\cmdline-tools\<目录>\bin\sdkmanager.bat` 存在；
- [ ] `sdk\platform-tools` 名称没有版本后缀；
- [ ] External Tools 里三个路径都指到根目录，且没有黄色警告。

---

## 附录：示例（Unity 2022.3.61f1）

> 以下信息来自 Release API 对该版本的返回结果，文件名、大小、改名规则均为官方数据。

### 需要下载的文件

| 文件 | 类型 | 大小 |
|---|---|---|
| `UnitySetup64-2022.3.61f1.exe` | 编辑器，双击安装 | 约 3.65 GB |
| `UnitySetup-Android-Support-for-Editor-2022.3.61f1.exe` | 安卓支持，双击安装 | 约 477 MB |
| `UnitySetup-Windows-IL2CPP-Support-for-Editor-2022.3.61f1.exe` | Windows IL2CPP，双击安装 | 约 102 MB |
| `jdk11.0.14.1-1_85218201fea144521d643808d167605d6d46cd4fe44ee4001991a3a4b76fdd64.zip` | JDK（OpenJDK 11.0.14.1） | 约 120 MB |
| `android-ndk-r23b-windows.zip` | NDK r23b | 约 789 MB |
| `sdk-tools-windows-4333796.zip` | SDK 组件 | 约 156 MB |
| `build-tools_r34-windows.zip` | SDK 组件 | 约 58 MB |
| `platform-tools_r32.0.0-windows.zip` | SDK 组件 | 约 12 MB |
| `platform-33_r02.zip` | SDK 组件 | 约 67 MB |
| `platform-34-ext7_r02.zip` | SDK 组件 | 约 63 MB |
| `platform-35_r01.zip` | SDK 组件 | 约 64 MB |
| `commandlinetools-win-8092744_latest.zip` | SDK 组件 | 约 120 MB |

> 这个示例中，JDK 也可以换成从 Oracle 官网下载的 `jdk-11.0.26`，与 Unity 自带的 OpenJDK `11.0.14.1` 二选一即可。

### 下载地址

```
编辑器：
https://download.unity3d.com/download_unity/6c53ebaf375d/Windows64EditorInstaller/UnitySetup64-2022.3.61f1.exe

安卓支持：
https://download.unity3d.com/download_unity/6c53ebaf375d/TargetSupportInstaller/UnitySetup-Android-Support-for-Editor-2022.3.61f1.exe

Windows IL2CPP：
https://download.unity3d.com/download_unity/6c53ebaf375d/TargetSupportInstaller/UnitySetup-Windows-IL2CPP-Support-for-Editor-2022.3.61f1.exe

JDK（OpenJDK）：
https://download.unity3d.com/download_unity/open-jdk/open-jdk-win-x64/jdk11.0.14.1-1_85218201fea144521d643808d167605d6d46cd4fe44ee4001991a3a4b76fdd64.zip

NDK：
https://dl.google.com/android/repository/android-ndk-r23b-windows.zip

SDK 组件（同一前缀）：
https://dl.google.com/android/repository/sdk-tools-windows-4333796.zip
https://dl.google.com/android/repository/build-tools_r34-windows.zip
https://dl.google.com/android/repository/platform-tools_r32.0.0-windows.zip
https://dl.google.com/android/repository/platform-33_r02.zip
https://dl.google.com/android/repository/platform-34-ext7_r02.zip
https://dl.google.com/android/repository/platform-35_r01.zip
https://dl.google.com/android/repository/commandlinetools-win-8092744_latest.zip
```

### 校验值

官方只给部分文件提供了校验值：

| 文件 | 校验值 |
|---|---|
| `UnitySetup64-2022.3.61f1.exe` | md5-8peyDRxuqKfPAAEgwFW16w== |
| `UnitySetup-Android-Support-for-Editor-2022.3.61f1.exe` | md5-+xHwrXkMaUJqMI124FFKbw== |
| `UnitySetup-Windows-IL2CPP-Support-for-Editor-2022.3.61f1.exe` | md5-42kWoiCCWwYFMYVX3wYKtg== |
| `commandlinetools-win-8092744_latest.zip` | sha384-6GxY+DdT0kW+u6YxLeijGDgzUR+rDn4K4f33Q/awCCRT+WarEskTttnkiAFsukA1 |

> 校验值是 base64 编码，不是十六进制。

### 这个示例里 SDK 各目录的来源

「官方改名」一列来自 Release API 的 `extractedPathRename`，是 Unity Hub 安装时实际执行的操作。

| 目标目录 | 来源 zip | 官方改名 |
|---|---|---|
| `ndk\` | `android-ndk-r23b-windows.zip` | 解压出 `android-ndk-r23b`，改名为 `NDK` |
| `jdk\` | `jdk11.0.14.1-1_852...zip` | 不需要改名 |
| `sdk\build-tools\34.0.0\` | `build-tools_r34-windows.zip` | 解压出 `android-14`，改名为 `34.0.0` |
| `sdk\platforms\android-33\` | `platform-33_r02.zip` | 解压出 `android-13`，改名为 `android-33` |
| `sdk\platforms\android-34\` | `platform-34-ext7_r02.zip` | 不需要改名 |
| `sdk\platforms\android-35\` | `platform-35_r01.zip` | 不需要改名 |
| `sdk\platform-tools\` | `platform-tools_r32.0.0-windows.zip` | 不需要改名 |
| `sdk\tools\` | `sdk-tools-windows-4333796.zip` | 不需要改名 |
| `sdk\cmdline-tools\6.0\` | `commandlinetools-win-8092744_latest.zip` | 解压出 `cmdline-tools`，改名为 `6.0` |

说明：

- `cmdline-tools` 下的目录名，官方安装时用的是版本号 `6.0`，用 `latest` 同样可以。
- `cmake` 不在这个版本的官方模块清单里，只有 Unity 打包时提示需要才添加。

### 这个示例里的路径填写

| 项目 | 示例路径 |
|---|---|
| JDK | `C:\Sdk\jdk\jdk-11.0.26` |
| SDK | `C:\Sdk\Environment\2022.3.61f1\sdk` |
| NDK | `C:\Sdk\Environment\2022.3.61f1\ndk` |

### 该版本的状态

- 发布日期：2025-04-10；
- 官方标记了安全警告：用此版本编辑器制作的应用存在已知安全问题，发布前应更新编辑器；
- 支持截止日期：2026-05-08。
