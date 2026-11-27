# 实时字幕翻译（中文化增强版）

基于 [SakiRinn/LiveCaptions-Translator](https://github.com/SakiRinn/LiveCaptions-Translator) 的界面中文化与悬浮字幕重做版本。

原版是一个复用 Windows 11 实时字幕（Live Captions）做实时语音翻译的轻量工具：系统负责语音识别，程序只接管字幕文本、调用翻译接口、以悬浮窗展示译文。

本仓库在原版基础上只改界面与展示层，翻译链路、接口适配、调度逻辑均未改动。

---

## 与原版的差异

### 1. 界面全面中文化

| 界面 | 改动内容 |
| --- | --- |
| 主窗口 | 标题、四个导航项（字幕 / 设置 / 历史 / 关于）、标题栏四个功能按钮的悬停提示 |
| 设置页 | 全部字段标签；五个 ⓘ 气泡的完整说明文案 |
| 接口设置窗 | 提示词、模型名称、温度、接口地址、API Key、APP ID、APP Secret、新建 / 删除 / 加载模型，以及各接口的地址拼接说明 |
| 历史页 | 表头（时间 / 原文 / 译文 / 接口）、分页、搜索、导出、删除、刷新 |
| 开始使用页 | 三步引导全文 |
| 悬浮窗 | 11 个控制按钮的悬停提示 |
| 运行时提示 | 复制成功 / 失败、保存成功 / 失败、删除确认、检查更新、显示 / 隐藏按钮 |

接口名与品牌名（Ollama、OpenAI、DeepL、Youdao、Baidu 等）保持英文，避免歧义。

### 2. 悬浮字幕窗重新设计

原版原文与译文同色，字号比固定为 `1 : 1.25`，视觉上主次不分。改造后：

```text
┃ 最终我决定这么做。                          ← 29.7px 粗体，纯白
┃ Eventually I decided to go to graduate.   ← 13.6px，灰蓝 #9AA4B2
```

- 左侧新增 3px 浅蓝竖线（`#7FA6D9`），上下各留 14px 内缩
- 字号比例改为 `原文 ×0.62` / `译文 ×1.35`，以设置为基准（默认 `FontSize = 22`）
- 原文强制使用灰蓝色，不再跟随字体颜色循环变化，与译文形成层级
- 背景改为 `#CC0E1218` 深蓝黑，圆角 6，默认不透明度 78%
- 卡片内边距归零，文字贴近竖线
- 字体指定为 `Microsoft YaHei UI`，中文显示更稳

涉及文件：`src/windows/OverlayWindow.xaml`、`src/windows/OverlayWindow.xaml.cs`

### 3. 附带

- `nuget.config` 增加了腾讯云 NuGet 镜像，国内还原依赖更快；不需要可直接删除该文件
- 原版说明保留在 `README.upstream.md` / `README.upstream.zh-CN.md`

---

## 构建

环境：Windows 11、[.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

```powershell
# 单文件发布（依赖已安装的 .NET 8 桌面运行时）
dotnet publish -c Release -r win-x64 --self-contained false `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

产物：`publish/LiveCaptionsTranslator.exe`

若需完全免安装运行时，把 `--self-contained false` 改为 `true`。

## 运行前提

1. Windows 11 22H2 及以上（需可用的「实时字幕」功能）
2. 已在「设置 → 辅助功能 → 字幕」中下载对应语言的语音包
3. 实时字幕内将「位置」设为「叠加在屏幕上」

## 许可

沿用上游 [Apache-2.0](LICENSE)。原始版权归 SakiRinn 及贡献者所有，本仓库仅为界面层的修改版本，修改内容见上文。
