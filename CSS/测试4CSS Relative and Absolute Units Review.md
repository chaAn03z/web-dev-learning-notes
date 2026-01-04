# 测试4CSS Relative and Absolute Units Review

## 一、Review

Absolute Units  绝对单位

- px (Pixels): This absolute unit is a fixed-size unit of measurement in CSS. It is the most common absolute unit and provides precise control over dimensions. 1px is always equal to 1/96th of an inch.

  px（像素）： 此绝对单位是 CSS 中的固定大小计量单位。它是最常见的绝对单位，能够精确控制尺寸。1px 总是等于 1/96 英寸。

- in (Inch): This absolute unit is equal to 96px.

  in （英寸） 中：这个绝对单位等于 96px。

- cm (Centimeters): This absolute unit is equal to 25.2/64 of an inch.

  cm厘米 （厘米）： 这个绝对单位等于 25.2/64 英寸。

- mm (Millimeters): This absolute unit is equal to 1/10th of a centimeter.

  mm毫米 （毫米）： 该绝对单位等于 1/10 厘米。

- q (Quarter-Millimeters): This absolute unit is equal to 1/40th of a centimeter.

  q（四分之一毫米）： 该绝对单位等于 1/40 厘米。

- pc (Picas): This absolute unit is equal to 1/6th of an inch.

  PC（皮卡斯）： 这个绝对单位等于 1/6 英寸。

- pt (Points): This absolute unit is equal to 1/72th of an inch.

  pt点数（pt）： 这个绝对单位等于 1/72 英寸。

Relative Units  相对单位

- Percentages: These relative units allow you to define sizes, dimensions, and other properties as a proportion of their parent element. For example, if you set width: 50%; on an element, it will occupy half the width of its parent container.

  Percentages百分比 ：这些相对单位允许你定义尺寸、尺寸及其他属性，作为其父元素的比例。例如，如果你在一个元素上设置宽度：50%， **它会占据父容器宽度的一半**。

- em Unit: These units are relative to the font size of the element. If you are using ems for the font-size property, the size of the text will be relative to the font size of the parent element.

  em Unit：**这些单位相对于元素的字体大小表示。如果你用 ems 来实现字体大小属性，文本大小会相对于父元素的字体大小。**

- rem Unit: These units are relative to the font size of the root element, which is the html element.

  rem 单元 ：**这些单位相对于根元素的字体大小（ 即 html 元素）表示。**

- vh Unit: vh stands for "viewport height" and 1vh is equal to 1% of the viewport's height.

  VH 单元 ：vh 代表 “视窗高度”，1vh 等于视窗高度的 1%。

- vw Unit: vw stands for "viewport width" and 1vw is equal to 1% of the viewport's width.

  vw单元 ：vw 代表 “视口宽度”，1vw 等于视窗宽度的 1%。

calc Function  微积分功能

- calc() Function: With the calc() function, you can perform calculations directly within your stylesheets to determine property values dynamically. This means that you can create flexible and responsive user interfaces by calculating dimensions based on the viewport size or other elements.

  calc（） 函数 ：使用 calc（） 函数，你可以直接在样式表中进行计算，动态确定属性值。这意味着你可以根据视口大小或其他元素计算尺寸，创建灵活且响应式的用户界面。

## 二、Test

CSS Relative and Absolute Units Quiz
CSS 相对单位与绝对单位测验
To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

1.

What is an absolute unit?
什么是绝对单位？

Fixed length units that are not relative to anything else.
固定长度单位，不相对于其他任何东西。
Correct!  正确！

Units that adjust dynamically based on screen size.
根据屏幕尺寸动态调整的单元。
Units measured in percentages of the viewport.
单位单位以视窗的百分比衡量。
Units that depend on the font size of the parent element.
依赖于父元素字体大小的单位。
2.

What does 100vw cover in terms of screen width?
100vw 覆盖的屏幕宽度是多少？

100% of the viewport height.
视窗高度的 100%。
100% of the viewport width.
视口宽度的 100%。
Correct!  正确！

100% of the parent's width.
100% 的父体宽度。
100% of the screen width.
屏幕宽度的 100%。
3.

Which of the following is a relative unit?
以下哪一个是相对单位？

pt
em
Correct!  正确！

mm
cm
4.

If the root font size is 20px, what is 1rem equal to?
如果根字体大小是 20px，1rem 等于多少？

16px
10px
20px
Correct!  正确！

18px
5.

What can the calc() function do in CSS?
calc（） 函数在 CSS 中能做什么？

Add, subtract, multiply, or divide different units.
加、减、乘或除不同的单位。
Correct!  正确！

Modify colors dynamically.
动态修改颜色。
Set a fixed width.  设定固定宽度。
Only work with percentages.
只用百分比来做。
6.

Which unit is the most commonly used absolute unit in CSS?
CSS 中最常用的绝对单位是哪个单位？

%
px
Correct!  正确！

rem
inch
7.

If the viewport height is 800px, what would 50vh be?
如果视口高度是 800 像素 ，50vh 会是多少？

100px
400px
Correct!  正确！

200px
50px
8.

What does setting an element's width to 100% mean?
将元素宽度设置为 100% 意味着什么？

It takes up the full width of its parent.
它占据了其父峰的全部宽度。
Correct!  正确！

It takes up 100px.
它占用了 100 像素 。
It takes up the full width of the screen.
它占据了整个屏幕的宽度。
It takes up the full width of the document.
它占据了整个文档的宽度。
9.

What happens with calc(10px + 20%) in CSS?
CSS 中的微积分（10px + 20%） 会发生什么？

It adds 10px to 20% of the parent's width.
它会增加 10 像素到父节点宽度的 20%。
Correct!  正确！

It always equals 30px.
它总是等于 30px。
It adds 10px to 20% of the screen width.
它会将屏幕宽度增加 10 像素 ，增加 20%。
It adds 10px to 10% of the document width.
它会增加 10px 到 10% 的文档宽度。
10.

Which unit is relative to the font size of the root element?
哪个单位相对于根元素的字体大小？

%
pt
rem
Correct!  正确！

px
11.

With a root font size of 16px, how big is 10rem?
根字体大小为 16px，10rem 有多大 ？

160px
Correct!  正确！

100px
10px
140px
12.

Why might you use point instead of pixels in design?
为什么设计中会用点而不是像素 ？

Points are better for responsive layouts.
点数对响应式布局更有利。
Points are scalable.  积分是可扩展的。
Points are for print design.
积分是用于印刷设计的。
Correct!  正确！

Points are easier to manage on screens.
屏幕上的积分管理更容易。
13.

Why are rem units preferred over pixels in typography?
为什么在排版中，REM 单位比像素更受青睐？

Because they provide fixed sizing regardless of screen resolution.
因为它们无论屏幕分辨率如何都能固定尺寸。
Because they are easier to implement in responsive designs.
因为它们在响应式设计中更容易实现。
Because they ensure compatibility with older browsers.
因为它们确保与旧浏览器的兼容性。
Because they scale proportionally with the user’s browser settings.
因为它们会根据用户的浏览器设置比例调整。
Correct!  正确！

14.

How much screen space does 80vw take?
80vw 占用多少屏幕空间？

80% of the parent's width.
母体宽度的 80%。
100% of the viewport height.
视窗高度的 100%。
80% of the viewport width.
视口宽度的 80%。
Correct!  正确！

80px
15.

Which units should you use if you want to make an element occupy a certain width or height by the percentage of the screen?
如果你想让元素按屏幕百分比占据一定宽度或高度，应该用哪些单位？

vw and vh
大众和 VH
Correct!  正确！

pt and pc
物理治疗师和和平队
pt and px
体力和药效
rem and em
快速眼动睡眠和 EM
16.

What does vw stand for?
大众代表什么？

Virtual Width.  虚拟宽度。
Viewport Width.  视窗宽度。
Correct!  正确！

Variable Width.  宽度可变。
Vertical Width.  垂直宽度。
17.

What's the key difference between rem and em in CSS?
CSS 中 REM 和 EM 的关键区别是什么？

rem is relative to desktop width, while em is relative to mobile width.
REM 相对于桌面宽度表示， 而 EM 相对于移动端宽度。
em is relative to the font size of the parent element, while rem is relative to the root element.
EM 相对于父元素的字体大小表示， 而 REM 相对于根元素表示。
Correct!  正确！

em is relative to the root element, while rem is relative to the parent element.
EM 相对于根元素表示， 而 REM 相对于父元素表示。
rem is relative to the user-defined width, while em is relative to the browser width.
REM 相对于用户定义的宽度表示， 而 EM 相对于浏览器宽度表示。
18.

What is a vh unit?
什么是 VH 设备？

A unit that adjusts based on font size.
一个根据字体大小调整的单元。
A unit based on the width of the viewport.
基于视窗宽度的单位。
A unit based on the height of the element.
基于元素高度的单位。
A unit equal to 1% of the viewport height.
一个等于视口高度1%的单位。
Correct!  正确！

19.

What does setting an element's width to auto do in CSS?
在 CSS 中，将元素宽度设置为自动会有什么作用？

It sets the width to 50% of the viewport unless other styles override it.
它会将宽度设置为视口的 50%， 除非其他样式覆盖。
It allows the browser to determine the width based on the content and container.
它允许浏览器根据内容和容器确定宽度。
Correct!  正确！

It sets the width to 0px if no content or padding is present.
如果没有内容或填充，它会将宽度设置为 0px。
It sets the width to 100% of the parent element by default.
它默认将宽度设置为父元素的 100%。
20.

What’s a key advantage of the calc() function?
calc（） 函数的主要优势是什么？

It automatically minifies your CSS files for better performance.
它会自动将你的 CSS 文件最小化，以提升性能。
It enables the use of variables within CSS without any preprocessors.
它使得在 CSS 中无需任何预处理器即可使用变量。
It lets you determine the value of a CSS property dynamically based on different aspects of the application or viewport.
它允许你根据应用程序或视口的不同方面动态确定 CSS 属性的价值。
Correct!  正确！

It allows embedding JavaScript expressions directly within CSS rules.
它允许直接在 CSS 规则中嵌入 JavaScript 表达式。
You have 20 out of 20 questions correct.
你答对了20道题中的20道。