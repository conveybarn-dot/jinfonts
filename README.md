# 锦字库 JinFonts

为 AI 开发者而做的**免费商用开源字体库**：授权写清、来源可查、在线预览、一键接入、子集打包。

> 字体随便用，不用怕律师函。

## 为什么做这个

开发者做 APP / 网站 / 海报时最怕两件事：字体不能商用、授权条款看不懂。锦字库只收录授权清晰、可免费商用的字体（以 SIL OFL 1.1 为主），每款给出授权卡与官方下载直达，并提供网页 CSS、Android Compose 接入代码和字体子集瘦身工具。

实测：霞鹜文楷全字库 25MB，只打包 APP 用到的几十个字后 **8.4KB**（见 `demo-subset.woff2`）。

## 收录字体（v0.1）

| 字体 | 类别 | 授权 | 状态 |
|---|---|---|---|
| 锦手写体 Jin Handwriting | 原创 · 手写标题 | SIL OFL 1.1（计划） | 样张阶段 |
| 霞鹜文楷 LXGW WenKai | 手写 · 楷体 | SIL OFL 1.1 | 可下载 |
| 得意黑 Smiley Sans | 标题 · 黑体 | SIL OFL 1.1 | 可下载 |
| 思源黑体 Noto Sans SC | 正文 · 黑体 | SIL OFL 1.1 | 可下载 |
| 思源宋体 Noto Serif SC | 正文 · 宋体 | SIL OFL 1.1 | 可下载 |
| Maple Mono | 代码 · 等宽 | SIL OFL 1.1 | 可下载 |
| JetBrains Mono | 代码 · 等宽 | SIL OFL 1.1 | 可下载 |
| Inter | 英文 · 界面 | SIL OFL 1.1 | 可下载 |

目录数据见 [`fonts.json`](fonts.json)，预览站见 [`index.html`](index.html)。

## 授权一句话

OFL 字体：免费商用、可嵌入 APP/网页、可修改再分发、无需署名；不能把字体文件本身单独出售，衍生字体须保持 OFL 并改名。最终以各字体官方仓库授权文件为准。

## 原创字体计划

1. **锦手写体**（进行中）：手写标题体，先 1000–1500 高频字 + 数字英文标点，逐字校对，再扩 3500 字。
2. 锦黑体（规划）：界面/标题。
3. 锦国风体（规划）：国风/戏曲/品牌。

## 子集瘦身

```bash
pip install fonttools brotli
pyftsubset LXGWWenKai-Regular.ttf --text="你的APP文案" --flavor=woff2 --output-file=jin-subset.woff2
```

---

*JinFonts is a free-for-commercial-use open font library for developers: clear licenses (mainly SIL OFL 1.1), live preview, copy-paste integration code, and font subsetting tools. Original typefaces by Jin are in development, starting with a handwritten display font.*
