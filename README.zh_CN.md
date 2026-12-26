[English](README.md)

# ✨ 夜空 NightSky

**今晚打开这个页面，里面的月亮就是今晚的月亮。**

不是素材图，也不是随机月相——夜空按朔望月算出月亮的真实月龄，把天上那轮月亮原样挂进网页，角落里还写着它的名字：上弦、亏凸……周围是程序生成的星空在闪，七大行星缓缓飘过，还有音乐。这是一扇值得一直开着的窗。

[![▶ 在线演示](https://img.shields.io/badge/%E2%96%B6_%E5%9C%A8%E7%BA%BF%E6%BC%94%E7%A4%BA-x.kkii.org-2ea44f?style=for-the-badge)](https://x.kkii.org)
[![GitHub stars](https://img.shields.io/github/stars/sunorz/NightSky?style=for-the-badge&color=f5c518)](https://github.com/sunorz/NightSky/stargazers)

[![夜空在线演示](screenshots/nightsky-moon.jpg)](https://x.kkii.org)

[![夜空参考文献](screenshots/nightsky-references.jpg)](https://x.kkii.org)

## 为什么值得留一个标签页

- 🌙 **月亮是真的。** 月龄从已知新月（2000-01-06 18:14 UTC）出发、按朔望月 29.530588853 天取模算出，24 帧渲染、晨昏线分明，还标着正经的月相名。过一周再来，它会变——因为天上的也变了。
- ⭐ **每次打开都不一样。** 星星的位置、大小、闪烁都是现生成的，这片天只属于你这一次。
- 🪐 **七大行星巡游。** 从水星到海王星，各自带着自己的脸，从星野里慢慢飘过。
- 🎵 **为停留而做。** 背景音乐、慢动作、不用点、不用赢。放在副屏上，房间都会安静一点。
- 📚 **它交作业。** 内置参考文献页，收了银河笔记背后的 NASA 与天文来源——一个会引用出处的玩具。

> 诚实的小字：月亮的*月相*按真实日期计算；星星和行星的位置、大小是艺术加工，不是星历表。这是一首诗，只是月光算对了。

## 月亮是怎么算的

```js
// 月龄（天）：从 2000-01-06 新月出发，
// 按朔望月 29.530588853 天取模。
// 帧号 = floor(月龄 / 29.53 * 24)，钳制在 0-23。
```

月龄决定 24 帧月亮图中的一帧，也决定八个具名月相中的一个（新月 → 眉月 → …… → 残月），所以角落里的名字永远和光对得上。

## 本地运行

静态页面，不需要构建：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 技术

- Canvas 星空：星星位置、大小、闪烁全部程序生成
- 月相：朔望月算术 + 24 帧渲染
- 原生 JavaScript + jQuery，行星与月亮图片在 `images/`

## ⭐ 喜欢这片天？

给它一颗 Star——这是这个页面自己生成不出来的那种星星。它能帮其他夜猫子找到他们的窗。

**Sunplace 的另一个小世界：** [🌕 照顾月亮](https://github.com/sunorz/toys)——按一按、搓一搓、转一转游泳圈里的月亮。

© 2026 Sunplace
