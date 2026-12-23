# Unity Release API 使用说明

> 用途：获取 Unity 编辑器版本、模块（JDK / SDK / NDK 等）的元数据，用来批量离线下载，替代从本地 `modules.json` 提取链接。
>
> 注意：这是国际版接口，团结引擎（unity.cn）/ 国服不能混用；接口属于官方 v1，不保证永久无变动，有风控、限流、国内网络超时等风险。

## 一、两个链接的用法

### 链接 1：只指定版本，不限平台

```
https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1
```

说明：
- 返回该版本所有可用平台（Windows / macOS / Linux）的 release 信息；
- 结果是数组，可能包含多条不同平台的下载分支；
- 适合先确认这个版本是否存在。

### 链接 2：版本 + 平台过滤（推荐）

```
https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS
```

平台可选值：
- `WINDOWS`
- `MACOS`
- `LINUX`

说明：
- 只返回对应平台的一条 release 条目；
- 里面包含编辑器主包、各配套模块（Android NDK / SDK、WebGL、文档等）的元数据；
- 结构包含：版本信息、发布时间、`downloads`、`modules` 数组，模块内有下载地址、校验值、大小等信息。

### 两个链接的区别

| 项目 | 链接 1（只有 version） | 链接 2（version + platform） |
|---|---|---|
| 过滤条件 | 只按版本文本筛选 | 额外限定平台 |
| 返回结果 | 可能返回多个平台的条目 | 只返回对应平台的一条条目 |
| 底层接口 | 同一个 v1 接口 | 同一个 v1 接口 |

## 二、命令行示例

### Windows PowerShell

```powershell
# 只查版本
Invoke-RestMethod "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1"

# 查版本 + 平台
Invoke-RestMethod "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS"
```

### macOS / Linux（curl）

```bash
# 只查版本
curl "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1"

# 查版本 + 平台
curl "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS"
```

## 三、返回 JSON 的结构说明

主要字段（按层级）：

- `results[]`：匹配到的版本列表
  - `version`：完整版本号，如 `2020.3.44f1`
  - `releaseDate`：发布日期
  - `downloads[]`：下载条目（其中包含编辑器主包）
    - `url`：下载地址
    - `downloadSize`：文件大小，`value` 为数值，`unit` 为单位（`BYTE`）
    - `integrity`：校验值，格式为 `md5-...` 或 `sha384-...`，base64 编码；很多模块为空
    - `modules[]`：配套模块列表（Android Build Support、WebGL、文档等）
      - `id`：模块标识，如 `android`、`webgl`
      - `name`：模块名称
      - `url`：模块下载地址
      - `destination`：安装或解压到哪个目录，`{UNITY_PATH}` 代表编辑器安装目录
      - `extractedPathRename`：解压后需要改名的目录，`from` 为解压出来的名字，`to` 为要改成的名字；没有此字段表示不需要改名
      - `integrity`：校验值
      - `downloadSize`：文件大小
      - `subModules[]`：子模块，字段与 `modules[]` 相同；Android 的 JDK、NDK、SDK 各组件都在 `"id": "android"` 模块的 `subModules[]` 里

## 四、提取全部下载链接（jq 工具）

前提：已安装 jq。Android 的 JDK、NDK、SDK 组件在 `subModules[]` 里，提取时要连这一层一起取。

```bash
# 一次性提取主包 + 所有模块 + 子模块的下载地址
curl "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS" \
  | jq -r '.results[].downloads[] | .url, (.modules[]? | .url, .subModules[]?.url)' \
  | grep -v null
```

只提取模块和子模块（不含主包）：

```bash
curl "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS" \
  | jq -r '.results[].downloads[].modules[]? | .url, .subModules[]?.url' \
  | grep -v null
```

提取「模块名 + 下载地址 + 校验值」：

```bash
curl "https://services.api.unity.com/unity/editor/release/v1/releases?version=2020.3.44f1&platform=WINDOWS" \
  | jq -r '.results[].downloads[].modules[]? | "\(.name)\t\(.url)\t\(.integrity)", (.subModules[]? | "  \(.name)\t\(.url)\t\(.integrity)")'
```

## 五、重要风险清单

1. 接口是国际版，国内访问容易超时、403、限流；
2. 返回的 JSON 不等于 Hub 本地目录里的 `modules.json`（本地那份是带勾选状态的状态文件）；
3. 有频率限制，不要循环暴力请求；
4. 老版本有可能出现模块字段缺失；
5. 团结引擎（unity.cn）有独立接口，不能使用这个地址。

## 六、备选方案（兜底）

1. Unity 新版 CLI：`unity modules list <version> --format json`
2. 抓包 Unity Hub 请求，拿到内部 manifest
3. 已有安装好的同版本编辑器，直接复制本地 `modules.json`
4. 社区维护的第三方清单（非官方，风险高）
