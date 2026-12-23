# 锦字库 JinFonts — 免费商用字体下载｜开源中文字体库

为 AI 开发者与企业而做的**免费商用开源字体库**（free commercial use open-source Chinese & English fonts）：授权写清、来源可查、在线预览、一键接入、子集打包。

> 字体随便用，不用怕律师函。

## 为什么做这个

开发者做 APP / 网站 / 海报时最怕两件事：字体不能商用、授权条款看不懂。锦字库只收录授权清晰、可免费商用的字体（以 SIL OFL 1.1 为主），每款给出授权卡与官方下载直达，并提供网页 CSS、Android Compose 接入代码和字体子集瘦身工具。

实测：霞鹜文楷全字库 25MB，只打包 APP 用到的几十个字后 **8.4KB**（见 `fonts/demo-subset.woff2`）。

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

目录数据见 [`fonts.json`](fonts.json)，在线预览站：https://conveybarn-dot.github.io/jinfonts/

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

## 三款原创字体已发布：锦手写体 v0.5（清瘦行书，2560字）、锦钢笔体 v0.3（日常行楷，1536字）、锦圆体 v0.3（圆润标题，1536字），均可在线试字与下载。锦手写体 v0.3

第一款原创字体「锦手写体」清瘦行书：2560 高频字 + 标题常用字 + 英文数字标点，2660+ 字符，SIL OFL 免费商用。

- 下载：[JinHandwriting.ttf](JinHandwriting.ttf) · [JinHandwriting.woff2](JinHandwriting.woff2)
- 在线试字：https://conveybarn-dot.github.io/jinfonts/#tester

![锦手写体样张](poster-v01.png)

## 作者与联系

锦字库由 **李锦（Jin）** 发起与维护——软件与软硬件开发、工作流与智能体、企业 AI 落地的全栈实战派。业务版图：软件开发（APP/小程序/Web 全流程独立交付，《写给》APP 海内外各大应用商店上架运营）、软硬件结合（终端到云端的完整链路）、工作流自动化（内容生产与运营流水线全自动）、智能体系统（多 Agent 协作 24 小时干活）、企业 AI 落地（选型、接入、流程改造、降本增效）、小游戏开发与海内外双线发行、AI 音乐创作发行与定制（网易云/汽水音乐认证音乐人）、开源字体、海外发行与增长。

字体定制、产品合作、企业 AI 落地、工作流与智能体系统，欢迎扫码加微信（备注「锦字库」优先通过）。如果这个项目帮到了你，也欢迎请作者喝杯咖啡，支持会变成下一款原创字体。

<img src="wechat-qr.png" alt="作者微信二维码" width="240">

也可以通过 Star、Fork、提 Issue 支持这个项目。
