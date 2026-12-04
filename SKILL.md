---
name: soft-lit-life
description: Use when the user asks to use 微光日常 (Soft-Lit Life), reuse the Midjourney p132xds style, the rooftop woman with gold round glasses and a beige knit sweater, or this character's everyday scenes and 情绪空镜.
---

# 微光日常

用这套提示词延续同一组人物镜头和生活空镜。英文正文写画面中能看见的内容，画风沿用原提示词的 Midjourney 个性化参数。

## 按需校正

仅当用户明确要求用原提示词校正时，读取[天台镜头原提示词](references/original-prompt.md)，只比对和修改用户要求校正的内容。

## 人物镜头

1. 开头写景别、机位、地点、人物在画面中的位置和一个定格动作。用 `a young woman` 引出人物。
2. 场景中写入能辨认地点的物件。远景中要交代人物与环境的位置关系。需要前景虚焦时，写清谁或什么在前景、人物在中景的哪个位置。
3. 逐字拼接下方人物原文，再拼接固定参数。只换画面内容时，改写范围到人物原文之前为止。

### 人物原文

~~~text
Dark brown, fine, soft hair cut to her ears with wispy bangs; thin gold round-framed glasses; a loose-fitting beige knit sweater with a soft knit texture; a black glossy leather backpack with its strap slung diagonally over her right shoulder. Fair skin, delicate features, an overall quiet, weary, slightly wistful demeanor.
~~~

## 情绪空镜

写景别、机位和可见的物或空间，直接接固定参数。空镜省略人物原文和可见人物。如果空镜要接在某条人物镜头之后，用同一场景里出现过的一件物品或空间细节衔接，例如从她在窗边剥橘子切到窗台上剥了一半的橘子。用画面里的动作和物件承载情绪。

## 固定参数

~~~text
--ar 16:9 --raw --profile p132xds --stylize 1000 --hd
~~~

整串放在每条提示词末尾，逐字复制。个性化风格由 `--profile p132xds` 引导，`--stylize 1000` 调节其发挥程度。只换画面内容时，删除额外的画风段落，正文也省去参考图反推的风格词（例如 `dreamy soft focus`、`muted lavender-blue palette`、`glowing bokeh`）。按构图需要，可以指明某个前景物件或某一区域虚焦。已有原作生成记录时，沿用其中的模型版本设置，原参数串照抄。

## 交付格式

用中文短标题标明场景、景别和动作，下方用独立代码块给出一条可直接复制的完整英文提示词。批量创作时按用户指定的数量变化场景、景别和动作。交付前逐条核对参数末尾，人物镜头再核对人物原文。
