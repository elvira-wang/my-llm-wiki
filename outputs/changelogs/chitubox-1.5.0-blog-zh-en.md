---
title: "CHITUBOX 1.5.0｜让工具再趁手一点"
language:
  - zh-Hans
  - en
status: draft
source: "[[chitubox-1.5.0-blog-zh-hans]]"
---

# CHITUBOX 1.5.0｜让工具再趁手一点

# CHITUBOX 1.5.0: A handier set of tools

这周，打开 CHITUBOX，会发现工具箱里添了几位新帮手，老朋友们也多了些新本领。

Open CHITUBOX this week and you’ll find a few new helpers in your toolbox. Some old friends have picked up new tricks, too.

有的专为某类模型设计，有的替你省去几道工序，还有的，让你在本就能做到的事情上更加随心所欲。

Some are made for a particular kind of model. Others save you a few steps. And a few give you more freedom to do familiar things your way.

欢迎使用 CHITUBOX 1.5.0。

Welcome to CHITUBOX 1.5.0.

## 让支撑留在晶格之外

## Keep supports on the outside of the lattice

晶格里面的支撑，打印前删起来费劲，打印后拆起来更费劲。「晶格支撑」只在模型外表面生成支撑。搭配「晶格定向」，还能减少支撑用量，减轻打印时的晃动。

Supports deep inside a lattice are a pain to delete before you print. They’re even harder to remove afterward. Lattice Support places supports only on the outer surface. Pair it with Lattice Orient to use fewer supports and keep your model steadier as it prints.

<!-- 视频：晶格定向与晶格支撑 -->

## 支撑与模型，也需要社交距离

## Even supports need a little personal space

支撑主干离模型太近，固化后容易粘连，不仅难以拆除，还可能损伤模型表面。开启「支撑临近检测」，距离过近的支撑会被标红。按提示调整，直至红色变为绿色。

When a support shaft runs too close to your model, the two can fuse as the resin cures. Separating them can damage the surface. Turn on Support Proximity Detection to see which supports are too close. They’ll show up in red. Follow the prompt and adjust them until they turn green.

<!-- 视频：支撑临近检测与调整 -->

## 镂空 or 不镂空？可以选 both

## Hollow or solid? Both, please.

“我想把士兵模型的胸腔镂空，但头部和四肢保留实心。”

“I’d like to hollow out the soldier’s chest but keep the head, arms, and legs solid.”

以前想要局部镂空，还得提前拆件。现在，开启「镂空阻挡」，预镂空后框选或刷选需要保留实心的区域，剩下的照常镂空。

That used to mean splitting the model first. Now you can turn on Hollowing Blocker and use the preview to mark the parts you want to keep solid. Draw a box around them or brush them in. CHITUBOX will hollow out the rest.

<!-- 视频：框选、刷选与镂空后的剖面 -->

## 口扫模型修边填实，一次完成

## Trim a dental scan and add a base in one go

在未封闭的口扫模型上画一条闭合路径，「修边填实」会沿路径修去多余边缘，生成实体底座。画完先预览一下效果，如果不合适，可以调整原来的路径，或重新绘制。

Draw a closed loop around the part of the dental scan you want to keep. Trim and Fill removes the excess and closes off the bottom with a solid base. If the preview looks a little off, you can tweak the line or draw a new one.

<!-- 视频：齿科修边填实与局部调整 -->

## 图片标签新增曲面贴合

## Image labels now follow the curve

同一张图片，两种贴合方式。

One image, two ways to apply it.

「垂直贴合」让整幅图案沿同一方向投射到模型上，「曲面贴合」则让浮雕的每一处都沿着垂直于局部表面的方向延展。

With vertical projection, every part of the image projects in the same direction. Switch to the new curved surface option and the relief follows the contours of your model, rising or dipping at a right angle to the surface at each point.

<!-- 配图：同一圆柱上垂直贴合与曲面贴合的俯视对比 -->

## 其他改进

## A few more things

**镂空性能提升**　无论选择哪档精度，镂空都更快了。在内部高精度测试中，内镂空、外镂空和底部贯穿的速度分别达到 1.4.0 的 25 倍、21 倍和 20 倍。

**Faster hollowing** Hollowing is faster at every precision setting. In our high-precision tests, inward hollowing was 25× as fast as in 1.4.0, outward hollowing was 21× as fast, and hollowing through the bottom was 20× as fast.

**自由切割性能提升**　生成切面预览和执行切割速度更快，内存占用更低。在内部多切面测试中，执行切割的速度最高达到 1.4.1 的 24 倍。

**Faster Free Cut** Free Cut now uses less memory and takes less time to preview and make cuts. In our tests with multiple cutting surfaces, cuts were up to 24× as fast as in 1.4.1.

**支撑底阀角度可调**　新增「底阀边缘角度」参数，给铲刀留出一点空间，方便从平台上取下模型。

**Adjustable raft edges** The new raft edge angle setting gives you a little room to slide a scraper under the raft and lift your print off the build plate.

**模型导入可选三种布局**　模型可以保留原始世界坐标、在当前平台居中，或交给 CHITUBOX 自动排版。

**Three ways to place models on import** Keep the original world coordinates, center your models on the current build plate, or let CHITUBOX arrange them for you.

**右键即可导出模型**　在平台上选中一个或多个模型，点击右键，选择「导出所选模型」即可。

**Right-click to export** Select one or more models on the build plate, then right-click and choose Export Selected Models.

**错误检测壳体更易定位**　在「错误检测」中，可以逐个切换壳体，也可以一次选中多个。视图会自动放大选中的壳体，并用绿色描出轮廓。

**Easier to spot individual shells** In Error Detection, you can switch between shells or select several at once. The view zooms in on your selection and outlines it in green.

羊年将至，辞旧迎新。希望这次新添的工具里，恰好有一件是你一直需要的。

Here’s to a new year and a few new additions to your toolbox. We hope one of them is just what you’ve been looking for.
