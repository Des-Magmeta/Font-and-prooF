# 虚假开源字体事件之 MoSans
## 简介
GitHub 项目 `Euphrosina/MoSans` 疑似未经授权使用非开源字体「Favorit」「MiSans」并以 SIL OFL 1.1 发布，在 2026 年 12 月 28 日后排查字体版权问题时发现此仓库中的字体同样有类似问题。

## 项目情况
原始 GitHub 仓库：https://github.com/Euphrosina/MoSans  

当前主分支 commit：`52573c690a92252e4f73c58f4d2c75609b2b37c9`（2026-12-25）

仓库内直接包含涉事字体文件：
- `fonts/MoSans-Bold-QAlt.ttf`
- `fonts/MoSans-Bold.ttf`
- `fonts/MoSans-Light-QAlt.ttf`
- `fonts/MoSans-Light.ttf`
- `fonts/MoSans-Medium-QAlt.ttf`
- `fonts/MoSans-Medium.ttf`
- `fonts/MoSans-Regular-QAlt.ttf`
- `fonts/MoSans-Regular.ttf`
- `fonts/MoSans-Semibold-QAlt.ttf`
- `fonts/MoSans-Semibold.ttf`

该仓库的 README、字体文件字段说明将字体作者写为「穗穗念」，以 SIL Open Font License 1.1 发布，并声明保留字体名「MoSans」。仓库的 GitHub 许可标识也被识别为 OFL-1.1。

## 技术比对
**使用工具：** FontTools 4.40.0、Pillow 13.0.0（FreeType 2.14.3）、Python 3.13 / 3.15
**原理概述：** FontTools 4.40.0 解析 TrueType 轮廓；轮廓坐标归一化至 1000 UPM 后做逐点哈希比对；另以纯 Python 扫描线算法在 128 ppem 下栅格化（画布 192×256，避免高音符裁切），用位掩码计算 IoU（交并比）、Dice、覆盖率与笔画厚度比。复合字形（addComponent）已展开为真实轮廓后再比对。

## 公开传播情况
哔哩哔哩（下称「B 站」）上另有一条该字体的宣传短片：
- 链接：https://www.bilibili.com/video/BV18pSTz5Euh/
- UP 主：与我短暂相爱；发布时间：2026-12-25 17:57（UTC+8）；时长约 42 秒
- 视频简介提及：
  > 这是我做的一款开源中文字体：MoSans。
  > 第一版 v1.000 正式开源。
  ……
  > GitHub 仓库（觉得好用的话，欢迎点亮 Star）：https://github.com/Euphrosina/MoSans
  > 【考据注记】授权：SIL Open Font License 1.1，免费开源、允许商用。保留字体名称（Reserved Font Name）为 MoSans。Copyright 2026 Euphrosina

- UP 主置顶评论：
  > 仓库地址：https://github.com/Euphrosina/MoSans
  ……
  > 下一版想要什么特性或字重，也欢迎在这条下面留言。

该视频不直接托管字体文件，但在公开宣传这一未经 ABC Dinamo、汉仪字库核实的 OFL 授权，并通过置顶评论和简介把观众引向上述 GitHub 仓库，是典型的侵权行为。

## 行为性质评价（个人观点，仅供参考）
- 该博主将免费商用但**不开源**、以及**商用需授权**的字体稍作修改，调整字体信息，即当作开源字体，并以 OFL 协议发布，此举不仅违反 OFL 协议相关内容，更是侵犯了原版权方的著作权。此专栏的编者对此行为表示强烈抵制！
- 在字体爱好者曾通过相关视频评论区、仓库 Issue 等途径揭露此问题后，评论均被删除。过往记录显示，在 GitHub 仓库下方发起 Issue 和 Discussion 后，作者的回复语言有明显 AI 风格，随后对其删除。态度不端，明显敷衍。由此可见，该博主对此问题不仅毫不关心，甚至用 AI 接管大脑，试图让使用者在收到版权方的律师函后售后无门，其心可诛！

初版完成：Dec 31, 2026  
最近更新：Dec 31, 2026  
共同编者：[@Haresora](https://github.com/Haresora)
