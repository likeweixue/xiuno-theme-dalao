# 仿大佬论坛主题 · Xiuno BBS

> 一款仿 `bing.you`（病友论坛 / 大佬论坛）米黄纸质风格的 Xiuno BBS 4.0 主题。
> **只改样式，不动功能**——以标准插件形式提供，可在后台随时启用 / 停用 / 切换。

![主题预览](preview.jpg)

> 预览图为带示例数据的效果演示。也可见[原图（图床）](https://img.seedvault.cn/i/2026/12/18/QQ_2026-12-18_20-05-216b2521ec33f24264.png)。

## 效果特点

- **米黄纸质背景**：`#d8d1cb` 底色 + 纸张纹理，固定背景
- **褐灰导航栏**：`#806f5a` 顶部导航，浅色文字，橙色高亮
- **橙色强调色**：`#dd8518` 用于链接悬停、当前标签、页脚装饰线
- **纸张质感卡片**：`#F7F6F1` 卡片、`#E5E2D5` 卡头，扁平无重边框
- **细节还原**：置顶图标、头像、分页、编辑器纹理等一应俱全

## 安装

### 方式一：直接放置（推荐）

1. 把本仓库的 `plugin/` 目录整体上传到 Xiuno 站点根目录（与 `view`、`upload` 同级）
2. 完成后目录结构应为：
   ```
   站点根目录/
   └── plugin/
       └── xiuno_theme_dalao/
           ├── conf.json
           ├── hook/
           ├── view/
           └── img/
   ```
3. 登录后台 → **插件**，找到「仿大佬论坛主题」，确认已安装并启用
4. 清空 `tmp/` 目录缓存（后台清理缓存，或删除 `tmp/` 内文件），刷新首页即可看到效果

插件的 `conf.json` 中已预设 `"installed": 1`、`"enable": 1`，放入即启用。

### 方式二：后台安装

若后台支持本地插件上传，也可将 `plugin/xiuno_theme_dalao` 打包为 ZIP 后在插件管理页安装。

## 启用 / 停用

- **停用主题**：后台 → 插件 → 停用「仿大佬论坛主题」，清空缓存后即恢复 Xiuno 默认样式
- **重新启用**：再次启用并清空缓存即可

主题样式完全由插件注入，不修改任何核心 CSS / 模板文件，因此切换安全、可逆。

## 目录结构

```
xiuno-theme-dalao/
├── README.md                       # 本文档
├── preview.jpg                     # 主题预览图
└── plugin/
    └── xiuno_theme_dalao/
        ├── conf.json               # 插件元数据（名称、版本、启用状态）
        ├── hook/
        │   └── header_bootstrap_bbs_after.htm   # 注入主题 CSS 的钩子
        ├── view/
        │   ├── css/
        │   │   ├── anhui.css       # 主题样式（米黄纸质风格）
        │   │   └── bootstrap-bbs.css
        │   └── img/                # 背景纹理图（skin3_*、texture）
        └── img/                    # 内容区装饰图（content-box、VIP 等）
```

## 实现说明

- 主题基于 Xiuno 的 **hook 机制**：`hook/header_bootstrap_bbs_after.htm` 在 `bootstrap-bbs.css` 之后注入 `<link>` 加载 `anhui.css`，覆盖默认视觉样式。
- 所有图片资源已**本地化**并改为插件内绝对路径（`/plugin/xiuno_theme_dalao/...`），不依赖任何外部 CDN，离线可用。
- 目录名含 `_theme_`，符合 Xiuno 主题插件规范，后台会将其识别为主题。
- 适配 Xiuno BBS 4.0.4，纯 CSS 覆盖，无 PHP 功能改动。

## 署名

由 **WorkBuddy** 与 **likeweixue** 联合制作。主题视觉参考 `bing.you`（大佬论坛 / 病友论坛），仅用于样式仿制与学习交流。

## 许可

可自由使用与修改，请保留署名。
