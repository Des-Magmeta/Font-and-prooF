# 虚假开源字体事件之「汀鹭文楷」
## 简介
GitHub 项目 `Euphrosina/TingLuWenKai` 疑似未经授权使用「仓耳今楷 05 W04」并以 SIL OFL 1.1 发布，经群众发现后，曾通过相关视频评论区、仓库 Issue 等途径揭露此问题，但均被删除，Issue 功能被关闭。

## 项目情况

GitHub 仓库：https://github.com/Euphrosina/TingLuWenKai

当前主分支 commit：`d4cfead080ef05178badfc2154b3546d159f3c84`（2026-12-21）

仓库内直接包含涉事字体文件：
- `fonts/TingLuWenKai-Regular.ttf`
- `fonts/TingLuWenKai-Light.ttf`

该仓库的 README、字段说明及 OFL.txt 将字体作者写为「穗穗念」，以 SIL Open Font License 1.1 发布，并声明保留字体名「汀鹭文楷」「TingLuWenKai」。仓库的 GitHub 许可标识也被识别为 OFL-1.1。

## 技术比对

将仓库中的 `TingLuWenKai-Regular.ttf` 与从北京仓耳文字技术有限公司（下称「仓耳字库」）官网下载的「仓耳今楷 05 W04」进行逐表比对，以下为进行比较的字体信息。

- 涉事组：
  - 字体名称：TingLuWenKai-Regular.ttf
  - SHA-256：`7389c2be321adc761d37f335ad00223dbc7747728530cab9d19adf62e62b0c7b`
- 对照组：
  - 字体名称：仓耳今楷 05 W04
  - 版本号：Version 0.001
  - SHA-256：`ef34724937baf938fb35a079d3b7f8f175cf56070870e60b90e02a96a633d27f`

对比结果如下：
- 两枚字体的字形数均为 29,063，码位数均为 29,093，UPM 均为 1000；
- `glyf` 表 SHA-256 均为 `225da4237aaa533836a1aa631ca84a9b9cba0d6c481e8be257cbb9182a8b433e`；
- `loca`、`hmtx`、`hhea`、`maxp`、`post`、`GSUB`、`GDEF`、`cvt`、`fpgm`、`gasp`、`prep` 等表逐字节一致，`cmap` 映射一致，`head.created` 也相同（3723823421）；
- 差异集中在元数据：
  - name 表中原本的版权声明及「**Before using this font, you must be authorized by Beijing Tsanger Character Technology Co., Ltd.**」（以及对应的中文「**无论您以何种方式使用该字体，您必须事先获得北京仓耳文字技术有限公司的正式书面许可**」）被替换为「穗穗念」及 SIL OFL 1.1 内容；
  - OS/2 的 `fsType` 由 8 改为 0；
  - 家族名、PostScript 名、版本号分别改为 TingLuWenKai / TingLuWenKai-Regular / 1.000；
  - 原字体的 `DSIG` 表被删除。

该仓库的字段说明自己写明「本次仅补充元数据，未修改任何字形轮廓」，与上述 `glyf` 表逐字节一致的结果相符。换言之，该 Regular 字体使用的就是仓耳字库「仓耳今楷05 W04」的原始字形数据，但只改换名称、版权和许可信息。

`TingLuWenKai-Light.ttf` 目前尚未进行逐个字形比对；但仓库对两枚字体作了相同的作者与 OFL 声明，推测很有可能也有类似问题。

## 许可核对

仓耳字库官网「免费字体」栏目列出的 6 套 22 款字体中不包含《仓耳今楷》：
https://www.tsanger.cn/category/114

「仓耳今楷 05 W04」产品页显示其属于**商用需授权**的字体：
https://www.tsanger.cn/product/48

仓耳字库的免费字体授权声明本身也不是 SIL OFL，且要求衍生字体仍按该协议分发：
https://www.tsanger.cn/107.html

另外，原「仓耳今楷 05 W04」的 name 表本身已写明，**使用该字体须事先取得贵司的书面许可**。

## 公开传播情况

哔哩哔哩（下称「B 站」）上另有一条该字体的宣传短片：
- 链接：https://www.bilibili.com/video/BV1YcUfz4ESj
- UP 主：与我短暂相爱；发布时间：2026-12-21 17:54（UTC+8）；时长约 1 分 37 秒
- 视频简介提及：
  > 「汀鹭文楷」是一支开源中文手写楷体，由穗穗念制作……许可：SIL OFL 1.1，保留字名「汀鹭文楷」「TingLuWenKai」，可免费使用、修改与原样分发……  
  > 作者：穗穗念；  
  > 开源仓库：https://github.com/Euphrosina/TingLuWenKai
- UP 主置顶评论：
  > 字体仓库放在这里啦：……采用 SIL OFL 1.1 许可，可以免费使用和原样分发但是要遵守开源许可协议哦。喜欢的小伙伴可以给我点点 Star……

该视频不直接托管字体文件，但在公开宣传这一未经仓耳字库核实的 OFL 授权，并通过置顶评论和简介把观众引向上述 GitHub 仓库，是典型的侵权行为。

## 行为性质评价（个人观点，仅供参考）
- 该博主将商业需授权的字体稍作修改，调整字体信息，即当作开源字体，并以 OFL 协议发布，此举不仅违反 OFL 协议相关内容，更是侵犯了原版权方的著作权。此专栏的编者对此行为表示强烈抵制！
- 在字体爱好者曾通过相关视频评论区、仓库 Issue 等途径揭露此问题后，评论均被删除，Issue 功能被关闭。尽管在 Issue 功能关闭前收到回复，亦有邮箱记录留痕，但其回复语言有明显 AI 风格，态度不端，明显敷衍。由此可见，该博主对此问题不仅毫不关心，甚至用 AI 接管大脑，试图让使用者在收到版权方的律师函后售后无门，其心可诛！

对比报告完成时间：Dec 22, 2026  
共同编写者：[@lxgw](https://github.com/lxgw)、[@diaowinner](https://github.com/diaowinner)
