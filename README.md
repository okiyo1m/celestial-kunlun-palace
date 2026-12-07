# 昆仑 · 九霄云阙

**在线游览：[进入昆仑天宫](https://okiyo1m.github.io/celestial-kunlun-palace/)**

程序生成的东方天宫三维场景：重檐主殿、双九层八角星阁、七座凌空玉桥、三重旋转浑天星环、云海、26 只白鹤与 360 盏天灯。

![天宫全景](overview.jpg)

## 操作

- `1–4` 切换四个镜头
- `M` 切换朝霞、星夜、青墨三种天象
- 空格触发浑天共鸣仪式
- 拖动环游，滚轮调整远近
- 点击「山海之音」开启程序合成音景

## 离线使用与源码

- 下载 `index.html`，双击即可完全离线运行。所有模型、Canvas2D 纹理、GLSL 和 WebAudio 均内置，无外部资源请求。
- [下载完整源码](kunlun-source.zip)，解压后进入 `celestial-kunlun-palace` 目录，执行 `npm install` 和 `npm run dev`。
- 构建：`npm run build:wall`。输出为 `dist-wall/index.html`。
- 本仓库的根目录 `index.html` 是经过验证的单文件成品，由 GitHub Pages 直接发布。

## 实测验收

macOS 真实 Chrome Metal，1440×810，覆盖全部 12 种镜头与天象组合：0 外部网络请求，0 控制台错误或警告，约 60 FPS。音频 RMS 0.132，峰值 0.355。

验收明细见 [qa-report.json](qa-report.json)，自动化验收脚本和完整工程包含在源码压缩包中。
