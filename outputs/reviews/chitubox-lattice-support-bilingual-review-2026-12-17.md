# CHITUBOX 晶格支撑教程｜中英文审校与 YouTube 配音稿

2026 年 12 月 17 日 · 教程长视频-晶格支撑教程-工作表1.csv · 17 镜

英文栏为空，以下英文均为新译。保留原有镜序，先对比普通支撑和晶格支撑，再介绍新功能、首次设置、定向、生成和手动检查。[跳到英文连读稿](#英文连读稿)

## 录制前先看这三处

- **第 2—8 镜让每次对比回答一个问题。** 先看支撑伸到哪里，再看接触点落在哪里，最后用镊子取不出内部支撑的实拍解释为什么这很重要。第 2 镜就点出 Lattice Support，第 9 镜再完整介绍算法和适用模型。
- **第 4、13 镜统一说法。** “优先把支撑点放在交汇处”和“在每个交汇处都生成支撑”含义不同。建议只讲前者，再用枕头展示这次的效果。
- **第 9、10 镜的画面顺序。** 第 9 镜已经进入晶格界面并生成支撑，第 10 镜才介绍首次设置。可把第 9 镜作为效果预览，切换到第 10 镜时加上 First-time setup 字幕。如果切换到“晶格”是必需步骤，在实际切换时补一句 Select Lattice at the top of the screen. 其中位置和名称须与录屏一致。

## 术语与按钮

本稿依据中文台词和画面备注翻译，未查看实际录屏。项目资料中未找到这组新功能的正式英文标签，以下按暂译处理。英文界面如有不同，字幕和配音应跟随界面。

| 中文 | 英文建议 | 用法 |
| --- | --- | --- |
| 晶格支撑 | Lattice Support | 功能名用单数。说具体支撑时用 supports，避免让人误以为支撑本身是晶格形状。 |
| 常规自动支撑 | standard auto-generated supports | 对比生成结果。第 12 镜晶格功能内的“自动支撑”按钮单独称 Auto Support。 |
| 弹性晶格模型 | flexible lattice structures | 指受力后能变形的网格结构。 |
| 支撑点、晶格交汇处 | contact points、where the struts meet | 前者是支撑与模型接触的位置，后者是晶格杆件相交的位置。 |
| 晶格定向 | Lattice Orientation | 与普通定向的对比字幕配套。 |
| 调整支撑、编辑支撑、手动支撑 | Adjust Supports、Edit Supports、Manual Support | 按顺序区分提示入口、编辑界面和补支撑工具。 |

## 逐镜审校

### 第 1 镜　开场｜建议改写

**中文原文**

> 支撑，是影响模型打印成败最重要的因素。

**中文建议**　打印晶格模型时，支撑放在哪里，既影响打印效果，也决定了拆起来有多难。

**英文口播**　When you print a lattice, where you place the supports can make or break the print. It also affects how easily they come off.

**审校说明**　“支撑”后不用逗号。“最重要”缺少比较依据。把开头对准画面中的断层和拆除痕迹，也为下一镜的内外对比铺垫。

### 第 2 镜　内外对比｜保留两次指示

**中文原文**

> 这是普通的自动支撑，支撑会进入腔体。而这，是晶格支撑，支撑只停留在模型外表。（录屏）

**中文建议**　看，常规自动支撑伸进了模型内部。换成晶格支撑，支撑就只落在外侧。

**英文口播**　See how these standard auto-generated supports reach inside the model? With Lattice Support, they stay on the outside.

**审校说明**　两句话各配一幅画面。these 限定为眼前的示例。这里说的是开放网格内部，inside the model 比 cavity 更直观。“录屏”留在制作备注里。

### 第 3 镜　接触点特写｜建议换观察重点

**中文原文**

> 这是普通的自动支撑，细密杂乱。

**中文建议**　再仔细看，普通自动支撑的接触点又密又乱。

**英文口播**　Now look closer. See how crowded and unevenly spaced the contact points are?

**审校说明**　与第 2 镜分工，上一镜看内外，这一镜看局部分布。若画面只看得清支撑杆，可改为 The supports are packed tightly together.

### 第 4 镜　交汇处｜保留限定

**中文原文**

> 而这，是独立算法生成的晶格支撑，支撑点会尽可能落在网状结构交汇处，更方便模型后处理。

**中文建议**　晶格支撑会优先把接触点放在晶格杆件的交汇处，方便打印后拆支撑。

**英文口播**　Lattice Support tries to place the contact points where the struts meet. That makes the supports easier to remove.

**审校说明**　首次提到 struts 时配合交汇处特写。where the struts meet 比直接抛出 nodes 更好懂。算法信息放到第 9 镜完整说明。

### 第 5 镜　切片前清理｜明确对象

**中文原文**

> 普通的自动支撑生成后，需要手动删除内部的每个支撑。

**中文建议**　用普通自动支撑时，像这样伸进模型内部的支撑，得在打印前一根根删掉。

**英文口播**　With standard auto supports, you’d have to delete these internal supports one by one before printing.

**审校说明**　delete 对应在软件里删除，these 指本例中不希望保留的支撑，避免把所有模型的内部支撑都说成必须删掉。

### 第 6 镜　镊子实拍｜修正主语

**中文原文**

> 如果漏删的话，后处理会很难、甚至无法拆除。

**中文建议**　漏掉一根，等打印完再想把它取出来，可能就很难了，甚至根本取不出来。

**英文口播**　Miss one, and you may have a hard time getting it out after printing. Sometimes it’s impossible.

**审校说明**　原文“后处理会很难、甚至无法拆除”前后主语不一致。这里用 get it out，配合镊子够不到内部的画面，第二句给实拍留停顿。

### 第 7 镜　节省准备时间｜限定示例

**中文原文**

> 而使用晶格支撑，模型内部不会生成任何支撑，可以节省前处理用时。

**中文建议**　换成晶格支撑，这个模型里面就没有支撑要删了，打印前能省不少时间。

**英文口播**　With Lattice Support, there’s nothing to delete inside this model. That saves time on print prep.

**审校说明**　将“不会生成任何支撑”限定为当前对比结果。print prep 是口语化的打印准备，不与打印后处理混淆。

### 第 8 镜　拆支撑｜配合实拍

**中文原文**

> 打印完成后放心拆支撑即可。

**中文建议**　打印完，直接从外侧拆掉支撑就行了。

**英文口播**　Once it’s printed, just remove the supports on the outside.

**审校说明**　原句可用。on the outside 回扣第 2 镜，配合拆支撑实拍，不额外承诺零残留。

### 第 9 镜　新功能介绍｜保留独立算法

**中文原文**

> Chitubox的新功能——晶格支撑，采用独立算法，针对弹性晶格模型开发。

**中文建议**　这就是 CHITUBOX 新增的晶格支撑功能。它采用专为弹性晶格模型开发的独立算法。

**英文口播**　That’s Lattice Support, a new feature in CHITUBOX. It uses a dedicated algorithm designed for flexible lattice structures.

**审校说明**　dedicated 强调专用，不会让观众以为算法可以独立运行。flexible 在鞋和枕头的演示里更直观。若要特别强调受力后回弹，可用 elastic lattice structures。

### 第 10 镜　首次设置｜保留三个入口

**中文原文**

> 初次使用时，需要在设置-布局中，勾选编辑支撑、晶格定向与晶格支撑，将其加入到功能栏。

**中文建议**　第一次使用时，打开“设置”里的“布局”，勾选“编辑支撑”“晶格定向”和“晶格支撑”，把这三项加到工具栏。

**英文口播**　The first time you use Lattice Support, go to Settings, then Layout. Check Edit Supports, Lattice Orientation, and Lattice Support to add them to your toolbar.

**审校说明**　用 then 读出菜单层级，保留三个名称和勾选动作。第 9 镜还展示了“晶格”入口，建议给切换动作加字幕。

### 第 11 镜　两种定向对比｜建议补足参照

**中文原文**

> 然后导入模型，点击“晶格定向”，这是摆放效果。
> 对比普通定向，晶格定向会使晶格模型重心贴近平台、竖向摆放，减轻打印时的晃动，同时降低所需支撑数量。

**中文建议**　导入模型，点击“晶格定向”。和常规定向相比，这个模型竖了起来，重心也更靠近打印平台。这样有助于减少打印时的晃动，所需的支撑也更少。

**英文口播**　Import your model and click Lattice Orientation. See the difference? The model now stands upright, and its center of gravity is closer to the build plate than before. That helps reduce wobble during printing and means you need fewer supports.

**审校说明**　按双平台画面分句。重心更靠近平台属于原稿解释，避免暗示所有模型竖放都会降低重心。若画面没有重心依据，可只说 Here, the model stands upright and needs fewer supports. 双平台可分别加字幕 Standard Orientation 和 Lattice Orientation。

### 第 12 镜　生成支撑｜区分入口和开关

**中文原文**

> 点击“晶格支撑”，可以选择打开此处的“自动支撑”按钮，点击“应用”。

**中文建议**　点击“晶格支撑”，打开“自动支撑”，再点“应用”。

**英文口播**　Click Lattice Support, turn on Auto Support, then click Apply.

**审校说明**　原文“可以选择打开此处的……按钮”绕口。这里将 Auto Support 按开关处理。若画面是普通按钮，用 click。

### 第 13 镜　枕头模型｜修正范围

**中文原文**

> 这是生成结果。可以看到，支撑点排布在网状模型的每一个交汇处，且不会进入镂空模型的内部。

**中文建议**　看看这个枕头模型。支撑点落在晶格的交汇处，支撑也没有伸进内部。

**英文口播**　Take a look at this pillow. The supports touch the lattice where the struts meet, and none extend inside.

**审校说明**　“优先落在交汇处”不等于“每个交汇处都有支撑”。建议镜头放大接触点，再展示内部。若没有能看到内部的画面，把后半句改为 and the supports you see here stay on the outside.

### 第 14 镜　调整提示｜明确提示内容

**中文原文**

> 此时chitubox的右下角，会提示需要调整的选项。

**中文建议**　如果有支撑需要调整，右下角会出现提示。

**英文口播**　A message in the bottom-right corner lets you know if any supports need adjusting.

**审校说明**　原稿“需要调整的选项”不够明确。提示说明有支撑需要处理，具体位置交给第 15 镜的标红画面说明。

### 第 15 镜　手动调整｜保留两个名称

**中文原文**

> 我们点击“调整支撑”，则会来到“编辑支撑”的功能界面。
> 
> 把标红的支撑手动调整，使其变为绿色即可。

**中文建议**　点击“调整支撑”，进入“编辑支撑”界面。手动调整标红的支撑，直到它们变成绿色。

**英文口播**　Click Adjust Supports to open the Edit Supports panel. Manually adjust the supports highlighted in red until they turn green.

**审校说明**　一个是操作入口，一个是编辑界面，不能合成一个笼统的 edit。若录屏是整个工作区而非面板，可改为 to open the support editor。

### 第 16 镜　检查与加固｜建议精简

**中文原文**

> 再检查一下模型整体，对支撑比较稀疏的悬空区域，可以使用手动支撑进行二次加固。

**中文建议**　最后再检查一遍整个模型。如果有些悬空部位的支撑太稀，可以用“手动支撑”补几根。

**英文口播**　Give the whole model one last check. If the supports under an overhang look too far apart, use Manual Support to add a few more.

**审校说明**　too far apart 是观众能在屏幕上看到的判断依据。Manual Support 保留为独立功能，避免把本镜与上一镜的调整操作混为一谈。

### 第 17 镜　实拍收尾｜限定打印结果

**中文原文**

> 打印完成后，可以看到：模型没有断层，效果完好。快来试试吧。

**中文建议**　看看打印出来的枕头。用力捏一捏，表面还是完好的，也没看到断层。试试用晶格支撑打印你的下一个模型吧！

**英文口播**　Here’s the finished pillow. Even after a good squeeze, the surface is intact, with no visible layer separation. Give Lattice Support a try on your next lattice print!

**审校说明**　no visible layer separation 表达肉眼未见断层。结论只针对这次实拍。若“断层”指缺层而不是层间分离，则改用 no visible missing layers。

## 英文连读稿

约 333 词。按每分钟 140 词估算，纯配音约 2 分 23 秒，另留操作停顿。保留独立功能介绍和实拍示例，未按模板中的两分钟强行压缩。分段标题不读。

### 01–04　支撑位置对比

When you print a lattice, where you place the supports can make or break the print. It also affects how easily they come off.

See how these standard auto-generated supports reach inside the model? With Lattice Support, they stay on the outside.

Now look closer. See how crowded and unevenly spaced the contact points are?

Lattice Support tries to place the contact points where the struts meet. That makes the supports easier to remove.

### 05–08　打印前删除与打印后拆除

With standard auto supports, you’d have to delete these internal supports one by one before printing.

Miss one, and you may have a hard time getting it out after printing. Sometimes it’s impossible.

With Lattice Support, there’s nothing to delete inside this model. That saves time on print prep.

Once it’s printed, just remove the supports on the outside.

### 09–11　功能介绍与定向

That’s Lattice Support, a new feature in CHITUBOX. It uses a dedicated algorithm designed for flexible lattice structures.

The first time you use Lattice Support, go to Settings, then Layout. Check Edit Supports, Lattice Orientation, and Lattice Support to add them to your toolbar.

Import your model and click Lattice Orientation. See the difference? The model now stands upright, and its center of gravity is closer to the build plate than before. That helps reduce wobble during printing and means you need fewer supports.

### 12–16　生成、调整与检查

Click Lattice Support, turn on Auto Support, then click Apply.

Take a look at this pillow. The supports touch the lattice where the struts meet, and none extend inside.

A message in the bottom-right corner lets you know if any supports need adjusting.

Click Adjust Supports to open the Edit Supports panel. Manually adjust the supports highlighted in red until they turn green.

Give the whole model one last check. If the supports under an overhang look too far apart, use Manual Support to add a few more.

### 17　成品

Here’s the finished pillow. Even after a good squeeze, the surface is intact, with no visible layer separation. Give Lattice Support a try on your next lattice print!

## 标题与模板

原题“晶格支撑教程”没有语病。英文标题可用 **How to Use Lattice Support in CHITUBOX**。若封面配镊子取支撑的镜头，可用 **Supports Stuck Inside?**，呼应开场。

表头中的 Type of vedio 建议改为 Video type，Mirror number 改为 Shot number，Copywriting - Chinese 改为 Chinese script。
