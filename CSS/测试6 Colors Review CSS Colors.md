# 测试6 Colors Review CSS Colors

# 一、Review

## 1、Color Theory 色彩理论

- **Color Theory Definition**: This is the study of how colors interact with each other and how they affect our perception. It covers color relationships, color harmony, and the psychological impact of color.
  **色彩理论定义** ：研究颜色如何相互作用以及它们如何影响我们的感知。它涵盖了色彩关系、色彩和谐以及颜色的心理影响。
- **Primary Colors**: These colors which are **yellow, blue, and red**, are the fundamental hues from which all other colors are derived.
  **原色** ：这些颜色包括**黄色、蓝色和红色**，是所有其他颜色的基础色调。色彩三原色
- **Secondary Colors**: These colors result from mixing equal amounts of two primary colors. Green, orange, and purple are examples of secondary colors.
  **次要色** ：这些颜色是两种原色等量混合而成。**绿色、橙色和紫色**是次要色的例子。
- **Tertiary Colors**: These colors result from combining a primary color with a neighboring secondary color. Yellow-Green, Blue-Green, and Blue-Violet are examples of tertiary colors.
  **三级色** ：这些颜色是将原色与相邻的次色结合而成。黄绿色、蓝绿色和蓝紫色是第三纪颜色的例子。
- **Warm Colors**: These colors which include reds, oranges, and yellows, evoke feelings of comfort, warmth, and coziness.
  **暖色调** ：这些颜色包括红色、橙色和黄色，能带来舒适、温暖和温馨的感觉。
- **Cool Colors**: These colors which include blues, green, and purples, evoke feelings of calmness, serenity, and professionalism.
  **冷色调** ：这些颜色包括蓝色、绿色和紫色，唤起平静、安详和专业的感觉。
- **Color Wheel**: The color wheel is a circular diagram that shows how colors relate to each other. It's an essential tool for designers because it helps them to select color combinations.
  **色轮** ：色轮是一个圆形图，展示颜色之间的关系。它是设计师必备的工具，因为它帮助他们选择颜色组合。
- **Analogous Color Schemes**: These color schemes create cohesive and soothing experiences. They have analogous colors, which are adjacent to each other in the color wheel.
  **类似的配色方案** ：**这些配色方案营造出连贯且舒缓的体验。它们有类似的颜色，在色轮中彼此相邻。**
- **Complementary Color Schemes**: These color schemes create high contrast and visual impact. Their colors are located on the opposite ends of the color wheel, relative to each other.
  **互补色方案** ：**这些色彩方案能带来高对比度和视觉冲击力。它们的颜色位于色轮的相对两端。**
- **Triadic Color Scheme**: This color scheme has vibrant colors. They are made from colors that are approximately equidistant from each other. If they are connected, they form an equilateral triangle on the color wheel.
  **三元配色方案** ：**这种配色方案色彩鲜艳。它们由彼此间距大致等距的颜色组成。如果它们相连，则在色轮上形成一个等边三角形。**
- **Monochromatic Color Scheme**: For this color scheme, all the colors are derived from the same base color by adjusting its lightness, darkness, and saturation. This evokes a feeling of unity and harmony while still creating contrast.
  **单色配色方案** ：**在这种配色方案中，所有颜色都是通过调整明暗和饱和度，从同一底色衍生出来的。这唤起了团结与和谐的感觉，同时又形成了对比。**

## 2、Different Ways to Work with Colors in CSS CSS 中处理颜色的不同方法

- **Named Colors**: These colors are predefined color names recognized by browsers. Examples include blue, darkred, lightgreen.
  **命名颜色** ：**这些颜色是浏览器识别的预定义颜色名称。例如蓝色 、 深红色 、 浅绿色 。**
- **rgb() Function**: RGB stands for Red, Green, and Blue — the primary colors of light. These three colors are combined in different intensities to create a wide range of colors. the rgb() function allows you to define colors using the RGB color model.
  **rgb（） 功能** ：RGB 代表红、绿、蓝——光的三原色。这三种颜色以不同强度组合，创造出丰富的色彩范围。RGB（） 函数允许你用 RGB 颜色模型定义颜色。

```CSS
p {
  color: rgb(255, 0, 0);
}
```

- **rgba() Function**: This function adds a fourth value, alpha, that controls the transparency of the color. If not provided, the alpha value defaults to 1.
  **rgba（） 函数** ：该函数增加了第四个值 alpha，用于控制颜色的透明度。如果未提供，alpha 值默认为 1。

```CSS
div {
  background-color: rgba(0, 0, 255, 0.5);
}
```

- **hsl() Function**: HSL stands for Hue, Saturation, and Lightness — three key components that define a color.
  **hsl（） 功能** ：HSL 代表色相、饱和度和明度——三个定义颜色的关键组成部分。

```CSS
p {
  color: hsl(120, 100%, 50%);
}
```

- **hsla() Function**: This function adds a fourth value, alpha, that controls the opacity of the color.
  **hsla（） 函数** ：该函数增加了第四个值 alpha，用于控制颜色的不透明度。

```CSS
div {
  background-color: hsla(0, 100%, 50%, 0.5);
}
```

- **Hexadecimal**: A hex code (short for hexadecimal code) is a six-character string used to represent colors in the RGB color model. The "hex" refers to the base-16 numbering system, which uses digits 0 to 9 and letters A to F.
  **十六进制**代码：十六进制代码（十六进制代码的缩写）是用于表示 RGB 色彩模型中颜色的六个字符字符串。“十六进制”指的是 16 进制编号系统，使用数字 0 到 9，字母 A 到 F。

```CSS
h1 {
  color: #FF5733; /* A reddish-orange color */
}

p {
  background-color: #4CAF50; /* A shade of green */
}
```

## 3、Linear and Radial Gradients 线性梯度与径向梯度

- **Linear Gradients**: These gradients create a gradual blend between colors along a straight line. You can control the direction of this line using keywords like to top, to right, to bottom right, or angles like 45deg. You can use any valid CSS color and as many color stops as you would like.
  **线性渐变** ：这些渐变沿直线逐渐融合颜色。你可以用关键词控制这条线的方向，比如上 、 右 、 右下 ，或者像 45 度这样的角度。你可以使用任何有效的 CSS 颜色和任意数量的色块。

```CSS
.linear-gradient {
  background: linear-gradient(45deg, red, #33FF11, rgba(100, 100, 255, 0.5));
  height: 40vh;
}
```

- **Radial Gradients**: These gradients create circular or elliptical gradients that radiate from a central point.
  **径向梯度** ：这些梯度形成从中心点辐射出的圆形或椭圆形梯度。

```
.radial-gradient {
  background: radial-gradient(circle, red, blue);
  height: 40vh;
}
```

# 二、Test

## 1、CSS Colors Quiz CSS 颜色测验



To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What are the 3 secondary colors in color theory?
  色彩理论中的三种次要色是什么？

  Blue, Orange, Yellow 蓝色、橙色、黄色

  Purple, Green, Yellow 紫色、绿色、黄色

  Green, Orange, Purple 绿色、橙色、紫色

  Correct! 正确！

  Green, Orange, Pink 绿色、橙色、粉色

- 2.

  What feelings do warm colors evoke?
  暖色调能唤起什么感受？

  Comfort, Warmth, Coziness
  舒适、温暖、温馨

  Correct! 正确！

  Melancholy, Nonchalance, Frostiness
  忧郁、漫不经心、冰冷

  Clarity, Freshness, Cleanliness
  清晰、新鲜、清洁

  Subtlety, Isolation, Loneliness
  微妙、孤独、孤独

- 3.

  Which type of color scheme uses colors that are equidistant from each other on the color wheel?
  哪种配色方案使用色轮上彼此等距的颜色？

  Monochromatic 单色

  Triadic 三元式

  Correct! 正确！

  Analogous 类比

  Complementary 互补

- 4.

  Which type of color scheme uses colors that are derived from the same base color?
  哪种配色方案使用源自同一底色的颜色？

  Monochromatic 单色

  Correct! 正确！

  Complementary 互补

  Triadic 三元式

  Analogous 类比

- 5.

  What is the name of a circular diagram that shows how colors relate to each other?
  一个展示颜色之间关系的圆图叫什么名字？

  Shade Spiral 阴影螺旋

  Color Picker 色彩选择器

  Swatch Wheel 色表轮

  Color Wheel 色轮

  Correct! 正确！

- 6.

  Which of these is not a tertiary color?
  这些颜色中，哪种不是第三色？

  Blue-Violet 蓝紫色

  Blue-Green 蓝绿

  Yellow-Blue 黄蓝

  Correct! 正确！

  Yellow-Green 黄绿色

- 7.

  What are the three primary colors of light?
  光的三种原色是什么？

  Red, Green, Purple 红色、绿色、紫色

  Red, Green, Blue 红、绿、蓝

  Correct! 正确！

  Red, Green, Brown 红色、绿色、棕色

  Red, Yellow, Blue 红色，黄色，蓝色

- 8.

  What does the alpha value control in `rgba`?
  在 `RGBA` 中，alpha 值控制什么？

  Intensity 强度

  Hue 色调

  Saturation 饱和

  Transparency 透明度

  Correct! 正确！

- 9.

  Which of these functions is a valid `hsl` function?
  这些函数中，哪个是有效的 `HSL` 函数？

  `hsl(0, 100%, 150%)`

  `hsl(0, 100%, 50)`

  `hsl(0, 100%, 50%)`

  Correct! 正确！

  `hsl(0%, 100%, 50%)`

- 10.

  Which of these `hsl` functions represents the color black?
  这些 `HSL` 函数中，哪个代表黑色？

  `hsl(283,0%,75%)`

  `hsl(0,0%,100%)`

  `hsl(255,100%,100%)`

  `hsl(255,100%,0%)`

  Correct! 正确！

- 11.

  What is "hex code" short for?
  “hex code”是什么缩写？

  Hexaglyphic code 六角形代码

  Hexagonal code 六边形码

  Hexadecimal code 十六进制码

  Correct! 正确！

  Hexabinary code 六分法码

- 12.

  Which letters can be used in a hex code?
  十六进制代码中可以使用哪些字母？

  A-H

  A-G

  A-E

  A-F

  Correct! 正确！

- 13.

  Which digits can be used in a hex code?
  哪些数字可以用在十六进制码中？

  0-9

  Correct! 正确！

  1-9

  0-10

  10-19

- 14.

  What’s the maximum hue value in an `hsl` color?
  `HSL` 颜色的最大色相值是多少？

  360

  Correct! 正确！

  60

  255

  100

- 15.

  What’s the fourth value in the `hsla()` function?
  `hsla（）` 函数中的第四个值是什么？

  Aura 光环

  Aperture 光圈

  Alpha 阿尔法

  Correct! 正确！

  Absorbtion 吸收

- 16.

  Linear gradients create a gradual blend across what type of line?
  线性渐变会在哪种线条上形成渐进的融合？

  Circular 圆形

  Perpendicular 垂直

  Straight 直线

  Correct! 正确！

  Curved 弯曲

- 17.

  What types of color codes can be used in a gradient?
  在渐变中可以使用哪些类型的颜色编码？

  Any CSS color 任何 CSS 颜色

  Correct! 正确！

  Hex code and HSL 十六进制代码与 HSL

  HSL and RGB HSL 和 RGB

  RGB and Hex code RGB 和十六进制代码

- 18.

  How many color stops can you have in one gradient?
  一个渐变中能有多少色块？

  Up to 5 最多5个

  Unlimited 无限

  Correct! 正确！

  Up to 2 最多2人

  Up to 3 最多3个

- 19.

  Which of these is NOT a valid radial gradient?
  这些中，哪一个不是有效的径向梯度？

  `radial-gradient(circle, #33ff11, rgb(255,0,255))`

  `radial-gradient(circle, #bbb123, blue, rgb(255,0,255))`

  `radial-gradient(circle, red, blue)`

  `radial-gradient(45deg, red, blue)`

  Correct! 正确！

- 20.

  Which of these is NOT a valid gradient?
  这些中哪一个不是有效的梯度？

  `radial-gradient(circle, red, #1168ff, rgba(200,255,0,0.5), hsl(120,100%,50%))`

  `linear-gradient(30deg, blue, hsl(120%,100%,50%))`

  Correct! 正确！

  `radial-gradient(circle, red, blue, green)`

  `linear-gradient(80deg, red, #44bb23, rgba(200,255,0,0.5))`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。