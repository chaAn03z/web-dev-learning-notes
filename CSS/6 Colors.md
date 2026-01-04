# 6 Colors

## 一、Working with Colors in CSS

### 1、什么是设计中的色彩理论？ Color Theory

Color theory is the study of how colors interact with each other and how they affect our perception. It covers color relationships, color harmony, and the psychological impact of color. Let's start diving into this world. Colors can be classified as either primary, secondary, or tertiary.
色彩理论是研究颜色如何相互作用以及它们如何影响我们的感知的学科。它涵盖了色彩关系、色彩和谐以及颜色的心理影响。让我们开始深入了解这个世界。颜色可以分为原色、次色或三色。

Primary colors, yellow, blue, and red, are the fundamental hues from which all other colors are derived.
原色——黄色、蓝色和红色，是所有其他颜色的基础色调。

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/lecture-what-is-color-theory-in-design-1.png" alt="Color classification diagram" style="zoom:33%;" />

Secondary colors result from mixing equal amounts of two primary colors. Green, orange, and purple are examples of secondary colors.
次要色是通过混合两种原色等量产生的。绿色、橙色和紫色是次要色的例子。

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/lecture-what-is-color-theory-in-design-2.png" alt="Primary colors diagram" style="zoom:33%;" />

For example, green is the result of combining yellow and blue.
例如，绿色是黄色和蓝色结合的结果。

Tertiary colors result from combining a primary color with a neighboring secondary color. Yellow-Green, Blue-Green, and Blue-Violet, are examples of tertiary colors.
三级颜色是将原色与邻近的次要色结合而成。黄绿、蓝绿和蓝紫是第三纪颜色的例子。

This is a fundamental classification in the world of color theory, but there are other ways to classify colors. They can be classified as warm or cool, based on their temperature.
**这是色彩理论领域的基本分类，但还有其他分类方式。它们可以根据温度分为暖型和冷型**。

Warm colors, like reds, oranges, and yellows, evoke feelings of comfort, warmth, and coziness.
温暖的颜色，如红色、橙色和黄色，唤起舒适、温暖和温馨的感觉。

Cool colors, like blues, green, and purples, evoke feelings of calmness, serenity, and professionalism.
冷色调，如蓝色、绿色和紫色，唤起平静、安详和专业的感觉。

Colors can also be represented through color models. They are essential for describing and reproducing colors in a standard way. Frequently used color models include the RGB model, the HSV model, and the HSL model. They represent colors based on different properties. You will learn more about them in future lessons.
**颜色也可以通过颜色模型来表示**。

**它们对于以标准方式描述和再现颜色至关重要**。

**常用的彩色模型包括 RGB 模型、HSV 模型和 HSL 模型**。

**它们代表基于不同属性的颜色**。你将在未来的课程中学到更多关于它们的内容。

Great. Now that you know more about this, let's talk about a fundamental tool that designers use to represent colors and their relationships.
太好了。**既然你对此有了更多了解，让我们来谈谈设计师用来表现颜色及其关系的基本工具**。

The color wheel is a circular diagram that shows how colors relate to each other. It's an essential tool for designers because it helps them to select color combinations. This is very helpful for creating color palettes and color schemes.
色轮是一个圆形图，展示了颜色之间的关系。它是设计师必备的工具，因为它帮助他们选择颜色组合。这对创建色彩搭配和配色方案非常有帮助。

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/lecture-what-is-color-theory-in-design-7.png" alt="Color wheel diagram" style="zoom: 33%;" />

A color scheme is the set of colors chosen for a specific design or project. They are usually based on the principles of color theory. By understanding the relationships between colors on the wheel, you can develop different types of color schemes. Let's see some of them.
**配色方案是为特定设计或项目选择的一组颜色**。**它们通常基于色彩理论的原理**。

**通过理解转盘上颜色之间的关系，你可以开发出不同类型的配色方案**。让我们看看其中一些。

Analogous color schemes create cohesive and soothing experiences. They have analogous colors, which are adjacent to each other in the color wheel.
**类似的色彩方案营造出连贯且舒缓的体验**。**它们有类似的颜色，在色轮中彼此相邻**。

Complementary color schemes create high contrast and visual impact. Their colors are located on the opposite ends of the color wheel, relative to each other.
**互补色方案能带来高对比度和视觉冲击力。它们的颜色位于色轮的相对两端**。

Color contrast is essential for web accessibility. It ensures that text and other important elements are clearly distinguishable from their background. This is especially important for people with visual disabilities.
**色彩对比对于网页无障碍至关重要**。

**它确保文本和其他重要元素与背景清晰区分**。这对视障人士尤为重要。

In an RGB color wheel, complementary colors are located at the opposite ends of the wheel. For example, magenta is complementary to green and blue is complementary to yellow and so on.
**在 RGB 色轮中，互补色位于色轮的两端**。例如，**品红与绿色互补，蓝色与黄色互补**，依此类推。

A triadic color scheme has vibrant colors. They are made from colors that are approximately equidistant from each other. If they are connected, they form an equilateral triangle on the color wheel.
**三元色彩方案具有鲜艳的色彩**。**它们由彼此间距大致等距的颜色组成**。

**如果它们相连，则在色轮上形成一个等边三角形**。

And finally, we have the monochromatic color scheme. In this color scheme, all the colors are derived from the same base color by adjusting its lightness, darkness, and saturation. This evokes a feeling of unity and harmony while still creating contrast.
**最后是单色配色方案。在这种配色方案中，所有颜色都是通过调整明暗和饱和度，从同一个基色衍生出来的**。

这唤起了**团结与和谐的感觉**，同时又形成了对比。

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/lecture-what-is-color-theory-in-design-11.png" alt="Monochromatic color scheme example" style="zoom:50%;" />

And finally, here are some tips for using color effectively in web development:
最后，以下是一些在网页开发中有效使用色彩的建议：

- Create a color scheme that defines your website's branding.
  为你的网站品牌设计**一个色彩方案**。
- Use colors to evoke the emotions and perceptions that align with your goals.
  用**颜色唤起与你目标相符的情感和感知**。
- Choose colors with enough contrast to make your website accessible for everyone.
  选择**对比度足够高的颜色**，**使你的网站对所有人都易于访问**。
- Use color to highlight important elements of your website, like buttons.
  **用颜色突出网站的重要元素，比如按钮**。
- Use color consistently and use it to create a visual hierarchy.
  **持续使用颜色，并以此来构建视觉层级**。

Color theory is a core aspect of design. By understanding color psychology, harmonies, and accessibility, you can create effective designs, evoke emotions, and enhance user experience.
色彩理论是设计的核心方面。**通过理解色彩心理学、和谐和无障碍，你可以创造有效的设计，激发情感，提升用户体验**。

### 2、CSS 中有哪些颜色是命名颜色，什么时候应该使用它们？Named Colors

In CSS, colors play a crucial role in designing web pages, enhancing readability, setting the mood, and improving user experience. One of the simplest ways to define colors in CSS is by using named colors. Named colors are predefined color names recognized by browsers. Here is an example of using a named color for a paragraph element:
在 CSS 中，**颜色在网页设计、提升可读性、营造氛围和提升用户体验中起着关键作用**。

**在 CSS 中定义颜色最简单的方法之一是使用命名颜色**。

**命名颜色是浏览器识别的预定义颜色名称**。这里是一个为段落元素使用命名颜色的示例：

```
p {
  color: red;
}
```

In this example, we're using the named color red to style the text in a paragraph.
在这个例子中，我们使用命名的红色来为段落中的文本做样式。

Named colors in CSS are a collection of 140 standard color names like red, blue, yellow, aqua, fuchsia, black, and so on. These names are simple to use and make your code more readable, and they are self-descriptive.
**CSS 中的命名颜色包含 140 个标准颜色名称**，如红色 、 蓝色 、 黄色 、 水绿色aqua 、 紫红色fuchsia 、 黑色等。**这些名称使用简单，使代码更易读，且具有自我描述性**。

Named colors are useful for quick prototyping, simple designs, and improving code readability. Here is an another example of using named colors for an h1 selector:
**命名颜色对于快速原型制作、简单设计和提升代码可读性非常有用**。

这里还有一个使用命名颜色作为 h1 选择器的例子：

```
h1 {
  color: navy;
  background-color: lightgray;
}
```

In this example, the heading text will be styled in navy, with a light gray background. The readability of the code improves since named colors provide an immediate visual understanding of the intended style.
**在这个例子中，标题文本将采用藏青色，背景为浅灰色。**

**代码的可读性提升了，因为命名颜色能立即直观地理解所设计的样式**。

Named colors in CSS are convenient but limited, with only 140 available options. They may not offer the precise shade needed for more detailed designs.
**CSS 中的命名颜色方便但有限制**，**只有 140 种可选颜色**。

它们可能**无法提供更精细设计所需的精确色调**。

Named colors in CSS are a great way to apply colors quickly and descriptively. While they are useful for basic designs, prototyping, and improving code readability, their limited range makes them less suitable for complex designs requiring precise color control.
CSS 中的命名颜色是快速且描述性地应用颜色的好方法。

**虽然它们适合基础设计、原型设计和提升代码可读性，但其有限的范围使其不适合需要精确色彩控制的复杂设计**。

By understanding the strengths and limitations of named colors, you can determine when it’s best to use them over more detailed color models like RGB or HSL, which you will learn about in future lessons.
**通过了解命名颜色的优缺点，你可以判断何时更适合使用命名颜色，而非更详细的颜色模型如 RGB 或 HSL，这些你将在后续课程中学习**。

### 3、什么是 RGB 色彩模型，CSS 中的 RGB 功能是如何工作的？

When working with colors in CSS, understanding the RGB color model is essential. RGB stands for Red, Green, and Blue — the primary colors of light. These three colors are combined in different intensities to create a wide range of colors.
在 CSS 中处理颜色时，理解 RGB 色彩模型至关重要。

RGB 代表红、绿、蓝——光的三原色。

这三种颜色以不同强度组合，创造出丰富的色彩范围。

The RGB color model is an additive color model, which means colors are created by combining light at varying intensities.
**RGB 色彩模型是一种加色模型，意味着通过将不同强度的光线组合而成**。

The intensity of each color can range from 0 (which means no light) to 255 (which means full light). By mixing different levels of red, green, and blue, you can produce any color you see on your screen. For example:
每种颜色的强度可以从 0（表示无光）到 255（表示完全光）不等。**通过混合不同层次的红、绿、蓝，你可以制造屏幕上看到的任何颜色**。例如：

- Black is represented by `rgb(0, 0, 0)`, which means no light for any of the three colors.
  黑色用 rgb（0， 0， 0） 表示，这意味着三种颜色中没有任何颜色的光。
- White is represented by `rgb(255, 255, 255)`, which means full light intensity for all three colors.
  白色用 rgb（255， 255， 255） 表示，这意味着三种颜色的光强度都达到了全部。
- Red is represented by `rgb(255, 0, 0)`, with full intensity for red and none for green or blue.
  红色用 rgb（255， 0， 0） 表示，红色全强度，绿色或蓝色则无强度。

In CSS, the rgb() function allows you to define colors using the RGB color model. The function takes three values, each representing the intensity of red, green, and blue light, respectively. Here is the basic syntax:
在 CSS 中，rgb（） 函数允许你用 RGB 颜色模型定义颜色。该函数取三个值，分别代表红光、绿光和蓝光的强度。以下是基本语法：element{ color:rgb(red,green,blue);}

```CSS
element {
  color: rgb(red, green, blue);
}
```

The values for red, green, and blue can range from 0 to 255, where 0 represents the absence of that color, and 255 represents full saturation. Here is an example of how you might use the rgb() function in CSS:
红、绿、蓝的数值范围为 0 到 255,0 表示该颜色的缺失，255 表示完全饱和。这里有一个你可以在 CSS 中使用 rgb（） 函数的示例：

```
p {
  color: rgb(255, 0, 0);
}
```

This code would change the text color of the paragraph to red because the red value is set to 255, while green and blue are set to 0.
这个代码会把段落的文字颜色改为红色，因为红色值设为 255，而绿色和蓝色设为 0。

CSS also provides the rgba() function, which adds a fourth value —alpha— that controls the transparency of the color. The alpha value ranges from 0 (completely transparent) to 1 (completely opaque). Here is an example of using rgba():
CSS 还提供了 rgba（） 函数，该函数增加了第四个值 α，用于控制颜色的透明度。**alpha 值范围从 0（完全透明）到 1（完全不透明）**。以下是使用 rgba（） 的一个示例：rgb&alpha

```CSS
div {
  background-color: rgba(0, 0, 255, 0.5);
}
```

This code would apply a semi-transparent blue background to a div element because the red and green values are set to 0, the blue value is set to 255, and the alpha value is set to 0.5 (50% transparency).
这段代码会为 div 元素应用半透明的蓝色背景，因为红色和绿色值设为 0，蓝色值设为 255，

**alpha 值设为 0.5（透明度为 50%）**。

The RGB color model is especially useful for digital media because it directly corresponds to how screens display colors. Monitors and displays use tiny red, green, and blue pixels to create the colors you see. By controlling the intensity of these pixels through RGB values, you can achieve a wide range of colors for your web design.
**RGB 色彩模型对数字媒体尤其有用，因为它直接对应屏幕显示颜色的方式**。

**显示器和显示器使用极小的红、绿、蓝像素来创造你看到的颜色**。

**通过通过 RGB 值控制这些像素的强度，你可以为网页设计实现广泛的颜色范围**。

Additionally, the RGB model is ideal when working with dynamic designs. For instance, if you want to create animations or color effects that require real-time changes, the flexibility of the RGB function allows you to modify colors programmatically.
此外，**RGB 模型在动态设计中非常理想**。

**例如，如果你想制作需要实时变化的动画或色彩效果，RGB 函数的灵活性允许你通过程序修改颜色**。

By understanding the RGB color model and how to use the rgb() and rgba() functions in CSS, you'll have greater control over how colors are displayed on your web pages. You can create vibrant designs, transparency, and even programmatically adjust colors for dynamic effects.
**通过理解 RGB 色彩模型以及如何使用 CSS 中的 rgb（） 和 rgba（） 函数，你将能更好地控制网页上颜色的显示方式**。

你可以创造鲜艳的设计、透明度，甚至通过程序调整颜色以实现动态效果。

### 4、什么是 HSL 色彩模型，HSL 函数在 CSS 中是如何工作的？HSL Color Model

When styling websites, one of the most versatile and intuitive ways to work with color is by using the HSL color model. HSL stands for Hue, Saturation, and Lightness — three key components that define a color.
在设计网站时，使用 HSL 色彩模型是最灵活且直观的方式之一。

**HSL 代表色相Hue、饱和度Saturation和明度Lightness**——三个定义颜色的关键组成部分。Hue\Saturation\Lightness

The HSL color model represents colors in a way that is more in line with how humans perceive color. In this lesson, we will explore what the HSL color model is and how the hsl() function is used in CSS.
**HSL 色彩模型以更符合人类对颜色感知的方式来表示颜色**。

在本课中，我们将探讨什么是 HSL 颜色模型以及 hsl（） 函数在 CSS 中的应用。

The hue is the color type, represented as an angle on the color wheel, which ranges from 0 to 360 degrees. For example, 0 degrees represents red, 120 degrees is green, and 240 degrees is blue. By adjusting the hue, you shift through different colors on the spectrum.
**色调是颜色类型，以色轮上的角度表示，范围从 0 到 360 度不等**。

**例如，0 度代表红色，120 度代表绿色，240 度代表蓝色。通过调整色相，你可以在光谱上切换不同的颜色**。

Saturation refers to the intensity or purity of the color. It is measured as a percentage from 0% (a completely desaturated, grayscale color) to 100% (the most vibrant form of that color). A color with 100% saturation is fully vivid, while a color with 0% saturation appears as a shade of gray.
**饱和度指的是颜色的强度或纯度**。

**它是从 0%（完全去饱和的灰度颜色）到 100%（该颜色最鲜艳的形式）的百分比来测量的**。

**饱和度为 100% 的颜色是完全鲜明的，而饱和度为 0 的颜色则呈现为灰色调**。

Lightness determines how light or dark the color is, again measured as a percentage. A lightness value of 0% will produce black, 50% will give you the normal tone of the hue, and 100% will result in white.
**明度决定了颜色的明暗，同样以百分比来衡量**。

**亮度值为 0%会呈现黑色，50% 会得到正常色调，100% 则是白色**。

In CSS, the hsl() function is used to define colors using the HSL color model. Here is the basic syntax:
在 CSS 中，hsl（） 函数用于利用 HSL 色彩模型定义颜色。以下是基本语法：

```
element {
  color: hsl(hue, saturation, lightness);
}
```

Let's break this down with an example:
我们用一个例子来拆解一下：

```
body {
  background-color: hsla(0, 0%, 1%, 1.00);
}

p {
  color: hsl(120, 100%, 50%);
}
```

In this case, the hue is 120 degrees, which corresponds to green. The saturation is 100%, so the green will be fully vivid. The lightness is 50%, so it's at its normal tone — neither too dark nor too light. As a result, the text color of the paragraph will be a bright green.
**此时色相为 120 度，对应绿色**。**饱和度是 100%， 所以绿色会非常鲜艳**。

**亮度是 50%， 所以是正常色调——既不暗也不浅**。因此，段落的文本颜色将是鲜绿色。

One of the main advantages of the HSL color model is its intuitive nature. It makes it easy to adjust a color’s vibrancy or lightness by tweaking the saturation and lightness values without having to alter the core color (hue).
**HSL 彩色模型的主要优势之一是其直观性**。

**它使得通过调整饱和度和明度值来轻松调节颜色的鲜艳度或明度，而无需改变核心颜色（色相）**。

For instance, if you want to create different shades or tints of the same color, you can simply adjust the lightness value.
**例如，如果你想创造同色的不同色调或色调，只需调整明度值即可**。

```CSS
div.light {
  background-color: hsl(240, 100%, 80%);
}

div.dark {
  background-color: hsl(240, 100%, 20%);
  color: hsl(0, 0%, 100%);
}
```

Here, both div elements are using the same hue (240 degrees, which is blue), but one has a lightness of 80% (a lighter shade of blue), and the other has a lightness of 20% (a darker shade of blue).
这里，两个 div 元素使用相同的色调（240 度，即蓝色），但一个是 80% 的浅蓝色，另一个是 20% 的浅蓝色（较深的蓝色）。

Just like the RGB model has an rgba() function to include transparency, the HSL model has an hsla() function. The fourth parameter in this function represents the alpha value, which controls the opacity of the color. Here is the basic syntax:
**就像 RGB 模型有一个 rgba（） 函数来包含透明度一样，HSL 模型也有 hsla（） 函数**。

该函数中的第四个参数表示 alpha 值，控制颜色的不透明度。以下是基本语法：

```CSS
element {
  background-color: hsla(hue, saturation, lightness, alpha);
}
```

Let's take a look at an example:
让我们来看一个例子：

```CSS
div {
  background-color: hsla(0, 100%, 50%, 0.5);
}
```

This code would give the div a semi-transparent red background, where the hue is set to 0 degrees (red), saturation is 100%, lightness is 50%, and alpha is 0.5 (50% opacity). You can also specify the alpha as a percentage — for example, hsla(0, 100%, 50%, 50%) is equivalent to hsla(0, 100%, 50%, 0.5).
该代码会为 div 提供半透明的红色背景，色调设置为 0 度（红色），饱和度为 100%， 亮度为 50%，alpha 为 0.5（50% 不透明度）。你也可以指定 alpha 为百分比——例如，hsla（0， 100%， 50%， 50%） 等同于 hsla（0， 100%， 50%， 0.5）。

The HSL color model is particularly useful when you need to create color schemes and adjust shades or tints easily.
**HSL 色彩模型在需要创建色彩方案和轻松调整色调时尤其有用**。

Because HSL separates the hue from saturation and lightness, you can keep a consistent color theme while tweaking lightness for shadows or highlights. This level of flexibility makes HSL a favorite for designers and developers alike.
**由于 HSL 将色调与饱和度、明度分开，你可以保持统一的色彩主题，同时调整阴影或高光的明暗度**。

**这种灵活性使 HSL 成为设计师和开发者的喜爱**。

Additionally, HSL makes color values more readable and understandable when compared to other methods like hex codes or RGB. You can more clearly see the intent behind the color and adjust accordingly, especially when experimenting with different designs.
此外，**HSL 使颜色值比十六进制码或 RGB 等其他方法更易读和易于理解**。

**你能更清楚地看到颜色背后的意图，并据此调整，尤其是在尝试不同设计时**。

With the HSL color model, you gain more flexibility in controlling color tones, saturation, and lightness, making it a powerful tool for creating rich and dynamic designs in CSS.
**通过 HSL 色彩模型，你可以在控制色调、饱和度和明度方面获得更多灵活性，使其成为创建丰富且动态设计的强大工具**。

### 5、什么是十六进制代码，它们在 CSS 中是如何工作的？Hex Codes

When working with CSS to style a webpage, one of the most common methods for defining colors is by using hex color values. Hexadecimal color values, or hex codes, are a concise way to represent colors in the RGB color model. In this lesson, we'll explore what hex codes are, how they work in CSS, and when to use them.
**在使用 CSS 来为网页做样式时，定义颜色最常见的方法之一是使用十六进制颜色值**。hex color values

**Hexadecimal color values十六进制颜色值，/hex codes或称十六进制代码，是 RGB 颜色模型中用来简洁表示颜色的方法**。

在本课中，我们将探讨什么是十六进制代码，它们在 CSS 中如何工作，以及何时使用它们。

A hex code (short for hexadecimal code) is a six-character string used to represent colors in the RGB color model. The "hex" refers to the base-16 numbering system, which uses digits 0 to 9 and letters A to F.
**十六进制码**（十六进制码的缩写）**是 RGB 色彩模型中用于表示颜色的六个字符字符串**。

**“十六进制”指的是 16 进制编码系统，使用数字 0 到 9，字母 A 到 F**。

In the context of colors, hex codes specify the amounts of red, green, and blue (RGB) that make up a particular color. Each hex code starts with a hash symbol (#), followed by six characters that define the intensity of red, green, and blue in the color.
**在颜色的语境中，十六进制代码指定了构成特定颜色的红、绿、蓝（RGB）数量**。

**每个十六进制代码以hash symbol (#)哈希符号（#）开头**，**后面跟六个字符，定义颜色中红、绿、蓝的强度。**

For example, the hex code for black is #000000, and the hex code for white is #FFFFFF. The first two characters represent the red value, the next two represent green, and the last two represent blue.
例如，**黑色的十六进制代码是 #0000000**，**白色的十六进制代码是 #FFFFFF**。

**前两个字符代表红色值，接下来两个字符代表绿色，最后两个字符代表蓝色。**

In CSS, you can apply colors to elements by using hex codes. Here is the basic syntax:
在 CSS 中，**你可以用十六进制代码为元素应用颜色。以下是基本语法**：

```CSs
element {
  color: #RRGGBB;
}
```

Here, #RRGGBB is a placeholder for the actual hex code. The RR, GG, and BB pairs each represent the intensity of red, green, and blue, respectively.
这里，#RRGGBB 是实际十六进制码的占位符。

**RR、GG 和 BB 对分别代表红、绿、蓝的强度**。

These pairs can range from 00 (the lowest intensity) to FF (the highest intensity). The higher the number, the more of that color will be present in the final mix. For example, let's apply some hex colors to a few elements:
**这些颜色对可以从 00（最低强度）到 FF（最高强度）不等。数字越大，最终混合中该颜色的含量就越多。例如，我们给几个元素应用一些十六进制颜色**：

```CSS
h1 {
  color: #FF5733; /* A reddish-orange color */
}
p {
  background-color: #4CAF50; /* A shade of green */
}
```

In the first case, #FF5733 is a reddish-orange color. Here’s the breakdown:
第一种情况下，#FF5733 呈红橙色。以下是分解：

- `FF` is the highest value for red (fully saturated).
  **`FF` 是红色（完全饱和）的最高值。**
- `57` is a moderate amount of green.
  **`57` 是中等比例的绿色。**
- `33` is a small amount of blue.
  **`33` 是少量蓝色。**

In the second case, #4CAF50 is a shade of green:
在第二种情况下，#4CAF50 是一种绿色的色调：

- `4C` is a low value for red.
  `**4C` 是红色的低值。**
- `AF` is a strong value for green.
  **`AF对`应是绿色的强值。**
- `50` is a moderate value for blue.
  **`50` 是蓝色的中等值。**

Hex codes are popular because they are precise and easy to use. They allow you to fine-tune your colors, making them ideal for designs where consistency is important.
**十六进制代码之所以受欢迎，是因为它们精准且易于使用。**

**它们允许你微调颜色，非常适合注重一致性的设计**。

Most design software, such as Adobe Photoshop or Figma, provides hex codes for the colors you select, which makes it easy to copy and paste these values directly into your CSS files.
**大多数设计软件，如 Adobe Photoshop 或 Figma，都会为你选择的颜色提供十六进制代码，方便你直接复制粘贴这些数值到 CSS 文件中**。

In web development, hex codes are often used for defining text colors, backgrounds, borders, and other visual elements. For example:
在网页开发中，**十六进制代码常用于定义文本颜色、背景、边界及其他视觉元素**。例如：

```CSS
body {
  background-color: #F0F0F0; /* Light gray background */
}

button {
  background-color: #007BFF; /* A shade of blue */
  color: #FFFFFF; /* White text */
}
```

This ensures that your colors remain consistent across your entire website or application.
这确保了你整个网站或应用中的颜色保持一致。

In some cases, you may notice hex codes written in shorthand format, using only three characters instead of six. This is possible when both characters in each color pair are the same. For instance, #FF5733 cannot be shortened, but #FFFFFF (white) can be written as #FFF.
在某些情况下，**你可能会注意到十六进制代码用简写格式写成，只用三个字符而不是六个字符**。

**当每对颜色中的两个字符相同时，这种情况是可能的**。

**例如，#FF5733 不能缩短，但 #FFFFFF（白色）可以写成 #FFF**。

```CSS
body {
  background-color: #000;
}

h2 {
  color: #FFF; /* White in shorthand */
}
```

The shorthand #FFF is equivalent to #FFFFFF. Similarly, #000 would represent black which is #000000 in full form.
简写 #FFF 相当于 #FFFFFF。同样，#000 代表黑色，即完整形式的 #000000。

Hex codes are popular for their precision and compatibility, allowing for over 16 million colors across all browsers. They're ideal when you need specific branding colors, want to control exact shades that aren't easily defined by named colors or HSL, or when you're copying colors from design software that provides hex codes by default.
十六进制码因其精准性和兼容性而广受欢迎，允许在所有浏览器中支持超过 1600 万种颜色256×256×256。当你需要特定的品牌颜色，想要控制那些难以用命名颜色或 HSL 定义的具体色调，或者当你复制默认提供十六进制代码的设计软件颜色时，它们非常适合使用。

### 6、什么是线性梯度和径向梯度，它们在 CSS 中是如何工作的？Linear and Radial Gradients

In a previous lesson, you learned how to start working with linear and radial gradients. In this lesson, we are going to dive deeper into how to work with the CSS properties to create more visually appealing and complex designs.
**在之前的课程中，你学到了如何开始处理线性和径向梯度**。

在本课中，**我们将深入探讨如何利用 CSS 属性，创造更具视觉吸引力和复杂性的设计**。

Gradients in CSS allow you to create smooth transitions between two or more specified colors. They are often used to add depth, texture, and visual interest to web designs without the need for image files.
**CSS 中的渐变Gradients 允许你在两种或多种指定颜色之间创建平滑过渡**。

**它们常用于为网页设计增加深度、质感和视觉趣味，而无需图片文件**。

CSS supports two main types of gradients: **linear gradients and radial gradients**.
**CSS 支持两种主要梯度类型：线性梯度和径向梯度**。

Linear gradients create a gradual blend between colors along a straight line. You can control the direction of this line and the colors used. Here's a basic example of a linear gradient:
**线性渐变沿直线逐渐融合颜色**。

**你可以控制这条线的方向和使用的颜色**。**这里有一个线性梯度的基本例子**：

```CSS
.linear-gradient {
  background: linear-gradient(to right, red, blue);/45deg
  height: 40vh;
}
```

This creates a gradient that transitions from red on the left to blue on the right. The to right parameter specifies the direction of the gradient. You can use other directions like to left, to top, to bottom, or even specify angles like 45deg.
**这会产生一个渐变，从左侧的红色过渡到右侧的蓝色**。 

右侧参数指定梯度方向。**你还可以用其他方向，比如向左 、 向上 、 到向下 ，甚至指定角度，比如 45 度** 。

You can also use multiple color stops in a linear gradient:
你也可以在线性渐变中使用多个色块：

```CSs
.multi-color-gradient {
  background: linear-gradient(to right, red, yellow, blue);
  height: 40vh;
}
```

This creates a gradient that transitions from red to yellow to blue, evenly spaced across the element.
这样会形成一个从红色到黄色再到蓝色的渐变，均匀分布在元素上。

Radial gradients, on the other hand, create circular or elliptical gradients that radiate from a central point. Here's an example:
**而径向梯度则是从中心点辐射出圆形或椭圆形梯度**。举个例子：

```CSS
.radial-gradient {
  background: radial-gradient(circle, red, blue);
  height: 40vh;
}
```

This creates a circular gradient that starts with red in the center and transitions to blue at the edges. You can also specify the shape and size of radial gradients:
**这形成了一个圆形渐变，从中心的红色开始，边缘逐渐过渡到蓝色**。

你也可以指定径向梯度的形状和大小：

```CSS
.custom-radial-gradient {
  background: radial-gradient(ellipse at top left, red, blue);左上角的椭圆
  height: 40vh;
}
```

This creates an elliptical gradient starting from the top left corner of the element. Both linear and radial gradients allow you to specify color stops at precise positions. For example:
这会形成从元素左上角开始的椭圆形梯度。线性和径向渐变都允许你在精确位置指定色彩停止。例如：

```CSS
.precise-gradient {
  background: linear-gradient(to right, red 20%, yellow 40%, blue 80%);
  height: 40vh;
}
```

This creates a gradient where red takes up the first 20%, then transitions to yellow at 40%, and finally to blue at 80%.
**这形成了一个渐变，红色占据前 20%， 然后在 40% 时过渡到黄色，最后在 80% 时变成蓝色**。

Gradients can be used wherever you'd use an image in CSS. This makes them versatile for creating backgrounds, buttons, or even text effects when combined with other CSS properties.
渐变可以在你用 CSS 中任何图片的地方使用。这使得它们在与其他 CSS 属性结合时，能够灵活地创建背景、按钮甚至文本效果。

Remember, while gradients can enhance the visual appeal of your website, it's important to ensure sufficient contrast for accessibility, especially when using gradients behind text.
请记住，虽然渐变可以增强网站的视觉吸引力，但确保足够的对比度以保证无障碍，尤其是在文本后方使用渐变时。

### 二、测试

### 1、※Bulid a Set of Colored Markers马克笔制作※

![image-20251215123712456](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251215123712456.png)

1. HTML的class属性特性
在HTML中，**class属性可以包含多个类名，用空格分隔**：

html

```HTML
<div class="marker one"></div>
```

这个元素同时拥有 marker 和 one 两个类。


The linear-gradient function is very flexible — here is the basic syntax you'll review in this tutorial:
线性梯度函数非常灵活——这是你将在本次教程中复习的基本语法：

Example Code  示例代码
**linear-gradient(gradientDirection, color1, color2, ...);**

With the CSS opacity property, you can control how opaque or transparent an element is. With the value 0, or 0%, the element will be completely transparent, and at 1.0, or 100%, the element will be completely opaque like it is by default.
**通过 CSS 的opacity不透明度属性，你可以控制元素的透明度或不透明度**。

当值为 0 或 0%时，元素将完全透明;而在 1.0 或 100%时，元素将完全不透明，就像默认一样。

Another way to set the opacity for an element is with the alpha channel. Similar to the opacity property, the alpha channel controls how transparent or opaque a color is.
**另一种设置元素不透明度的方法是使用 alpha 通道 。**

类似于不透明度属性，alpha 通道控制颜色的透明度或透明度。

All HTML elements have borders, though they're usually set to none by default. With CSS, you can control all aspects of an element's border, and set the border on all sides, or just one side at a time. For a border to be visible, you need to set its width and style.
**所有 HTML 元素都有边框borders，但通常默认设置为无边框**。用 CSS 时，你可以控制元素边界的所有方面，并在所有边界上设置，或者一次只设置一边。要让边框可见，你需要设置它的宽度和样式。



The box-shadow property lets you apply one or more shadows around an element. Here is basic syntax:
box-shadow 属性允许你在元素周围应用一个或多个阴影。以下是基本语法：

Example Code  示例代码

```cSS
box-shadow: offsetX offsetY color;C
```

Here's how the offsetX and offsetY values work:
以下是 offsetX 和 offsetY 值的工作原理：

​	both offsetX and offsetY accept number values in px and other CSS units
**offsetX 和 offsetY 都接受 px 和其他 CSS 单位的数字值**
​	a positive offsetX value moves the shadow right and a negative value moves it left
**正偏移 X 值使阴影向右移动，负值则向左移动**
​	a positive offsetY value moves the shadow down and a negative value moves it up
**正偏移 Y 值使阴影向下移动，负值则向上移动**
​	if you want a value of zero (0) for any or both offsetX and offsetY, you don't need to add a unit. Every 	browser understands that zero means no change.
**如果你想让任何一个或两个 offsetX 和 offsetY 都值为零（0），你不需要添加单位。每个浏览器都明白零意味着没有变化。**

The height and width of the shadow is determined by the height and width of the element it's applied to. You can also use an optional spreadRadius value to spread out the reach of the shadow. More on that later.
阴影的高度和宽度由它应用的元素的高度和宽度决定。**你也可以选择使用一个可选的 spreadRadius 值来扩展阴影的范围**。后面会详细说。

Notice that the edges of the shadow are sharp. This is because there is an optional blurRadius value for the box-shadow property:
注意阴影的边缘很锐利。这是因为 box-shadow 属性有一个可选的模糊半径值：

Example Code  示例代码

```CSs
box-shadow: offsetX offsetY blurRadius color;
```

If a blurRadius value isn't included, it defaults to 0 and produces sharp edges. The higher the value of blurRadius, the greater the blurring effect is.
**如果没有包含模糊半径值，它默认为 0，产生锐利的边缘。 模糊半径值越大，模糊效果越明显**。

But what if you wanted to expand the shadow out further? You can do that with the optional spreadRadius value:
**但如果你想把阴影扩展得更远呢？你可以用可选的 spreadRadius 值来实现**：

Example Code  示例代码

```CSS
box-shadow: offsetX offsetY blurRadius spreadRadius color;
```

Like blurRadius, spreadRadius defaults to 0 if it isn't included.
和 blurRadius 一样，如果不包含 spreadRadius，默认是 0。



### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Colored Markers</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <h1>CSS Color Markers</h1>
    <div class="container">
      <div class="marker red">
        <div class="cap"></div>
        <div class="sleeve"></div>
      </div>
      <div class="marker green">
        <div class="cap"></div>
        <div class="sleeve"></div>
      </div>
      <div class="marker blue">
        <div class="cap"></div>
        <div class="sleeve"></div>
      </div>
    </div>
  </body>
</html>
```



### （2）CSS

```CSS
h1 {
  text-align: center;
}

.container {
  background-color: rgb(255, 255, 255);
  padding: 10px 0;
}

.marker {
  width: 200px;
  height: 25px;
  margin: 10px auto;
}

.cap {
  width: 60px;
  height: 25px;
}

.sleeve {
  width: 110px;
  height: 25px;
  background-color: rgba(255, 255, 255, 0.5);
  border-left: 10px double rgba(0, 0, 0, 0.75);
}

.cap, .sleeve {
  display: inline-block;
}

.red {
  background: linear-gradient(rgb(122, 74, 14), rgb(245, 62, 113), rgb(162, 27, 27));
  box-shadow: 0 0 20px 0 rgba(83, 14, 14, 0.8);
}

.green {
  background: linear-gradient(#55680D, #71F53E, #116C31);
  box-shadow: 0 0 20px 0 #3B7E20CC;
}

.blue {
  background: linear-gradient(hsl(186, 76%, 16%), hsl(223, 90%, 60%), hsl(240, 56%, 42%));
  box-shadow: 0 0 20px 0 hsla(223, 59%, 31%, 0.8);
}

```

### 2、※Design a Set of Colored Boxes※彩色盒子



### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Colored Boxes</title>
    <link href="styles.css" rel="stylesheet">
</head>
<body>
    <div class="color-grid">
        <div class="color-box color1"></div>
        <div class="color-box color2"></div>
        <div class="color-box color3"></div>
        <div class="color-box color4"></div>
        <div class="color-box color5"></div>
    </div>
</body>
</html>
```



### （2）CSS

```css
body{
  background:#f4f4f4;
}
.color-box{
  width:200px;
  height:50px;
}
.color1{
  background-color:#800080;
}
.color2{
  background-color:rgb(128,128,0)
}
.color3{
  background-color:pink;
}
.color4{
  background-color:hsl(0,40%,50%)
}
.color5{
  background-color:hsl(120,30%,50%)
}
```

