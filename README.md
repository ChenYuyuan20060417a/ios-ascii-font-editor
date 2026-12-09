# ios-ascii-font-editor · 英数字体替换工具

纯浏览器端单文件 Web 应用：把 B 字体的英数字形按字符替换进内置 A 字体（SFUI.ttf），导出仍为 SFUI.ttf。不联网、字体不上传服务器，全部在本机完成。

## 功能

- 只导入 B 字体（支持 TTF / OTF / TTC），A 字体已内置
- 固定替换 U+0021 – U+007E 共 94 个英数字符
- 字体大小 / 粗细 / 间距 / 行距 四项调整，预览实时反映
- 导出保持原文件名 SFUI.ttf，字体内部名称不变
- 单文件 `index.html`，内置 SFUI.ttf、opentype.js 与替换引擎，双击即可离线使用

## 使用

浏览器打开 `index.html`，上传 B 字体，按需调整参数，点 START 生成并下载。

## 版权

- 英数字体工具 / 锁屏字体工具替换代码版权归 陈禹源 所有
- 网站 UI 版权归 一只 huami（huami1314/iFont）所有
- 禁止任何形式的倒卖或二次售卖，违者保留追究侵权责任的权利

源码仓库：https://github.com/ChenYuyuan20060417a/ios-ascii-font-editor
