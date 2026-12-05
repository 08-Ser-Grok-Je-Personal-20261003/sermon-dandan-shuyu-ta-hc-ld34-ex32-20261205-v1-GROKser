# 救赎我们的神要我们单单属于祂 · 出埃及记32章 · 海德堡要理问答主日34
# The God Who Redeemed Us Wills That We Belong to Him Alone · Exodus 32 · Heidelberg Catechism Lord's Day 34

## 线上链接 / Live links

- GitHub Pages: https://08-ser-grok-je-personal-20261003.github.io/sermon-dandan-shuyu-ta-hc-ld34-ex32-20261205-v1-GROKser/
- Surge: https://dandan-shuyu-ta-hc-ld34-ex32-20261205-v1-grokser.surge.sh
- Repository: https://github.com/08-Ser-Grok-Je-Personal-20261003/sermon-dandan-shuyu-ta-hc-ld34-ex32-20261205-v1-GROKser

讲题：救赎我们的神要我们单单属于祂。要点：① 不安的心制造偶像　② 偶像夺取神的荣耀　③ 中保领罪人归向神。
诗歌只列编号：圣诗第10首（唱两遍）· 韵诗19篇1–3节 · 韵诗14篇 · 韵诗第1篇 · 圣诗第9首。

静态多页网站（HTML / CSS / 原生 JS，无外部库）。结构、语料、构建与校验沿用主日31站点；版式沿用该站 v1.1 的对比度安全配色。

## 结构 / Structure

| 文件 | 内容 |
|---|---|
| `index.html` | 总入口、一句话总结、三点默想、视觉脊柱、站点地图、三条线上链接 |
| `sermon.html` | 完整讲章、礼拜编号、出32大意、四个闭环、12道讨论、信条原文 |
| `points.html` | 三点专题：流程图、亚伦／摩西／基督、两张示意图、导图、时间线 |
| `creeds-read.html` | 三大信经阅读与背诵 |
| `forms-read.html`, `hc.html`, `belgic.html`, `dort.html` | 三项联合信条全文 |
| `compare.html` | 三信经与三信条比较：相同、差别、各自的问题、为何是三份，以及与本主日的连接 |
| `memorize.html` | 闪卡、填空、测验、打印摘要 |
| `resources.html` | 出处 |
| `corpus/` | 信经与信条 JSON（CCI 文本，来自 ccifellowship.org） |
| `build.py` | 由 `src/` 与 `corpus/` 生成页面 |
| `verify_verbatim.py` | 逐字校验与漏引扫描 |

## 版本说明 / Version notes

### v1.0 · 2026-12-05

- 新站：救赎我们的神要我们单单属于祂（出埃及记32:1–35；海德堡主日34，问92–95）。讲章按会众稿接入：一句话、最感动的三点、口诀“造、夺、领”、18道讨论、14道填空、15条总结、七天复习，以及八张图。
- 三个要点贯穿首页脊柱、讲章与专题页。专题页对照亚伦、摩西与基督，并画出埃及至西奈、以及但与伯特利的示意图（地点加框，不标经纬度）。
- 三大普世信经与三项联合信条只由 `corpus/` 生成。问92–95在讲章与专题页中整段载入。
- 圣经讲解标为“大意”。威斯敏斯特信条第二十一章与小要理第45–48问只以标明的概述出现。
- 诗歌只列编号，不转录歌词。

## 如何重新生成

```bash
python3 build.py
python3 verify_verbatim.py
python3 tools/check_links.py
python3 tools/qa.py /tmp/shots-ld34 --shots
python3 tools/contrast_audit.py /tmp/contrast-ld34
```

引文指令如 `{{HC 94}}`、`{{BC 26}}`、`{{DORT 2 2}}` 只从 `corpus/` 取文。

## 保留与限制

- 地图标明为示意图。歌珊、渡海之处与西奈／何烈的现代位置有争论，图上用虚线框表示，不指定山峰，不标经纬度。出埃及的世纪不下结论。
- 出32:14的“转意”按叙事保留：眼前的灭绝被收回；不把它写成神的永恒计划像人一样摇摆，也不取消随后的追讨。
- 利未人的刀留在盟约叙事里，不转移成教会的做法。
- 第一条诫（主日34）与第二条诫（主日35）分开。牛犊两样都犯了，本讲照要理停在“信靠谁”。
- 闪卡进度只存在访问者浏览器的 localStorage。
