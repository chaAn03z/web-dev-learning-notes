# 10 Typography字体排印学

## 一、Working with CSS Fonts CSS字体

### 1、What Are the Fundamentals of Typography?排版基本原理

Typography is the art of choosing the right fonts and format to make text visually appealing and easy to read. "Type" refers to how the individual characters are designed and arranged. By choosing the right fonts for your project, you can evoke emotions, establish hierarchy, and reinforce your brand's identity.
**排版是选择合适的字体和格式，使文本视觉上吸引人且易于阅读的艺术**。

**“类型”指的是各个角色的设计和排列方式**。

通过为项目选择合适的字体，你可以激发情感，建立层级，强化品牌身份。

We'll start by talking about typefaces and fonts. A typeface is the overall design and style of a set of characters, numbers, and symbols. It's like a blueprint for a family of fonts. A font is a specific variation of a typeface with specific characteristics, such as size, weight, style, and width.
**我们先从字体和字体开始typefaces and fonts**。

**typeface**字体是一组**字符、数字和符号的整体设计和风格**。**它就像一个字体家族的蓝图**。

**font**字体是一种具有**特定特征的字体变体，如大小、粗细、样式和宽度**。

Two very important examples of typefaces are Serif and Sans Serif. The Serif typeface has a classical style with small lines at the end of characters. Serif typefaces are commonly used for printed materials, like books. Some examples are Times New Roman, Georgia, and Garamond.
两个非常重要的字体例子是**Serif衬线字体和Sans Serif无衬线字体**。

**衬线字体采用古典风格，字符末尾带有细线条**。

**衬线字体常用于印刷品，如书籍**。

例如《泰晤士新罗曼》、《乔治亚》和《加拉蒙德》。

In contrast, the Sans Serif typeface has a more modern look, without the small lines at the end of characters. Sans Serif typefaces are commonly used in digital design because they are easy to read on screen. Some examples include Helvetica, Arial, and Roboto. There are other typeface classifications, like Script, Blackletter, Monospaced, and Decorative.
**相比之下，无衬线字体外观更现代，没有字符末尾的小线条**。

**无衬线字体在数字设计中常被使用，因为它们在屏幕上易于阅读**。

例如 Helvetica、Arial 和 Roboto。还有其他字体分类，如手写体、黑体字、等宽和装饰字体。

We mentioned that typefaces are like blueprints for fonts, right? Well, fonts can also be grouped if they share a similar design. Different weights and styles can be combined. For example, Times New Roman includes variations like Times New Roman Bold, Times New Roman Italic, and Times New Roman Bold Italic. These variations within the same font family typically include:
**我们提到typefaces就像fonts的蓝图**，对吧？

如果字体设计相似，也可以分组。

**不同的weights and styles重量和款式可以组合使用**。

例如，**Times New Roman 包含 Times New Roman 加粗、Times New Roman Italic 和 Times New Roman Blanlic 等变体**。同一字体家族内的这些变体通常包括：

- Weight: The thickness of the characters, including **light, regular, bold, and black.**
  **重量：字体的厚度，包括细、正色、粗体和黑色。light, regular, bold, and black**
- Style: The slant and orientation of the characters字符, like italic and oblique.
  **风格：字体的倾斜slant和方向orientation**，**比如斜体italic和斜体oblique。**
- Width: The horizontal space occupied by characters字符, condensed and expanded.
  **宽度：字符所占据的水平空间，压缩condensed和扩展expanded**。

Great. Now let's explore the fundamental elements of typography:
太好了。现在让我们来探讨字体设计的基本要素：

- The baseline is the imaginary line on which most characters rest.
  **baseline基线是大多数字符所依赖的虚构线imaginary line。**
- The **cap height** is the height of **uppercase letters**, **measured from the baseline to the top.**
  **大写字母的高度是，从基线到顶部的高度**。
- The x-height is the **average height of lowercase letters**, excluding ascenders and descenders.
  **x-height高度是小写字母的平均高度**，**不包括升字ascenders和降字descenders**。
- Ascenders are the parts of lowercase letters that extend above the x-height, such as the tops of the letters h, b, d, and f.
  **上升部分是小写字母中超出 x 高度的部分**，**例如 h、b、d 和 f 字母的顶部**。
- Descenders are the parts of lowercase letters that extend below the baseline, such as the tails of y, g, p, and q.
  **降行部分是小写字母中延伸至基线以下的部分**，**如 y、g、p 和 q 的尾部**。

There are more advanced concepts too, like kerning, tracking, and leading.
**还有更高级的概念，比如字距调整 kerning,、跟踪tracking和引导leading。**

Kerning is how space is adjusted between specific pairs of characters to improve their readability and aesthetics. For example, reducing the space between the letters A and V. Tracking is how space is adjusted between all characters in a block of text. It's essentially the distance between the characters. It affects how dense and open the text will be. Leading is the vertical space between lines of text. It's measured from the baseline of one line to the baseline of the next line.
**Kerning字距调整是指调整特定字符对之间的空间，以提升其可读性和美观性**。

例如，缩小字母 A 和 V 之间的空隙。

**Tracking追踪是指在文本块中调整所有字符之间的间距**。

本质上就是字符之间的距离。这会影响文本的密度和开放程度。

**leading引出是指文本行之间的垂直间距**。

它是从一条线的基线测量到下一线的基线。

Being familiar with these concepts is essential for choosing the right font for your project.
熟悉这些概念对于为你的项目选择合适的字体至关重要。

Line length can also have a significant impact on readability. If the text is too narrow, readers will need to refocus too often. If the text is too wide, they may experience fatigue. You should find the optimal line length for comfortable reading.
**Line length行长也会显著影响可读性**。

如果文本过于狭窄，读者就需要频繁地重新聚焦。如果文字过宽，可能会感到疲劳。

你应该找到最合适的行长，这样阅读舒适。

With typography, you can also create a visual hierarchy, helping readers understand what parts of the text or user interface are most important. Larger fonts usually indicate that text is more important. Making the text bold is also helpful for emphasizing it.
**通过排版，你还可以创建视觉层级，帮助读者理解文本或用户界面中哪些部分最为重要**。

字体越大通常表示文本更重要。让文字加粗也有助于突出它。

Underlining text or presenting it in italics is helpful for highlighting key points. Providing accurate spacing around the text can highlight its importance. And color contrast can bring readers' attention to specific parts of the text.
**用Underlining下划线或斜体italics表示有助于突出关键点**。

**在文本周围提供准确的间距可以突出其重要性**。**色彩对比可以吸引读者的注意力到文本的特定部分**。

Having basic knowledge of typography is essential for designing visually engaging applications. By understanding fonts, spacing, and hierarchy, you can create visual experiences that enhance the readability of your content and reinforce your brand's identity
具备基本的排版知识对于设计视觉吸引人的应用程序至关重要。通过理解字体、间距和层级结构，你可以创造视觉体验，提升内容的可读性并强化品牌身份

### 2、在设计中使用Typography时，有哪些最佳实践？

Typography is the art and technique of arranging type to communicate effectively. It involves formatting text and selecting appropriate fonts. In this lesson, you will learn best practices for using typography in a way that enhances readability, hierarchy, and accessibility.
**Typography（字体排印/文字设计/排版学）是通过排列字体以有效传达的艺术和技巧**。

**它包括格式化文本和选择合适的字体**。

在本课中，你将学习如何以提升可读性、层级性和可访问性的方式使用排版的最佳实践。

Let's start with readability. You should choose clear and simple fonts to make your designs easy to understand. This is particularly important for the main text of your website. Users are more likely to engage with your content if the font is easy to read. Some frequently used fonts for web development are Roboto, Open Sans, Poppins, Lato, and Barlow. But there are many to choose from and you will definitely find one that fits your needs.
**我们先从可读性readability说起**。

**你应该选择清晰简洁的字体，使设计更容易理解**。

这对你网站的主文尤为重要。如果字体易于阅读，用户更有可能与你的内容互动。

一些经常用于网页开发的字体有 Roboto、Open Sans、Poppins、Lato 和 Barlow。但市面上有很多选择，你一定能找到适合你需求的。

Text should also be large enough for everyone to read it. You should try to keep lines relatively short. The specific number of characters per line really depends on your project. But keeping lines short will make the content easier to read.
文字也应足够大，让所有人都能阅读。你应该尽量保持排队相对短。每行具体字符数其实取决于你的项目。但保持行简会让内容更易读。

You can use font size to create a visual hierarchy for headings, subheadings, paragraphs, and other elements. For example, the main heading on a webpage should have a larger font, followed by subheadings with smaller font sizes. This will give every element in the hierarchy a specific font size that helps users navigate through the structure visually.
你可以用字体大小为标题、副标题、段落及其他元素创建视觉层级结构。例如，网页的主标题应使用较大字体，其次是字体较小的副标题。这将为层级结构中的每个元素提供特定的字体大小，帮助用户直观地浏览结构。

You should use two or three fonts at most to create a visual consistency. Using too many fonts can make the text more difficult to read and weaken your branding's identity. This can also impact the user experience by increasing the load time of the website.
**你最多应该用两到三种字体来营造视觉一致性。使用过多字体会使文字更难阅读，削弱品牌形象**。这也会通过增加网站加载时间来影响用户体验。

Once you choose these two or three fonts, use them consistently across different pages and elements. These fonts should be consistent with the overall design of your web application, product, or service. You should also use whitespace to create a visual balance and enhance readability.
**选定这两三种字体后，在不同页面和元素中保持一致地使用它们**。

**这些字体应与你网页应用、产品或服务的整体设计保持一致**。

**你还应该使用空白来创造视觉平衡并提升可读性**。

For accessibility purposes, you should follow the Web Content Accessibility Guidelines. These guidelines set the recommended contrast ratio for text. A higher contrast ratio makes text easier to read, especially for people with visual disabilities.
出于无障碍考虑，您应遵循网页内容无障碍指南。

这些指南设定了文本推荐的对比度。

更高的对比度使文字更易阅读，尤其适合视障人士。

You should also provide options to adjust font size and avoid complex fonts as much as possible. As a general rule, you should use simple fonts whenever possible. If your content is easy to read, users are more likely to engage with it. A final tip for working with typography is making sure that your fonts are displayed correctly on different screen sizes and devices.
**你还应提供调整字体大小的选项，尽量避免复杂字体**。

**一般来说，你应该尽可能使用简单的字体**simple fonts。

**如果你的内容易于阅读，用户更有可能参与其中**。

**最后一个处理排版typography的建议是确保字体在不同屏幕尺寸和设备上正确显示**。

Typography is a powerful tool for creating beautiful designs and engaging user experiences. By understanding the fundamentals of typography and applying these best practices, you can create effective designs.
排版是创造美丽设计和丰富用户体验的强大工具。通过理解排版的基本原理并应用这些最佳实践，你可以创造出有效的设计。

### 3、什么是字体家族Font Families，它们是如何工作的？

A font family is a group of fonts that share a common design. All the fonts that belong to the same family are based on the same core typeface, but they also have variations in their style, weight, and width. You can think of them as siblings who share similar characteristics but also have some differences. For example, Arial is a font family that includes variations like Arial Bold and Arial Italic.
**字体族是一组共享相同设计的字体a group of fonts that share a common design**。

**属于同一系列的字体都基于相同的核心字体，但它们在风格、粗细和宽度上也有变化**。

**你可以将它们视为具有相似特征但也有一些差异的兄弟姐妹**。**例如，Arial 是一个字体族，包括 Arial Bold 和 Arial Italic 等变体**。

In CSS, you can set the font family with the font-family property. Here is an example of setting the font for the paragraph to Arial:
在 CSS 中，你可以使用 font-family 属性设置字体族。以下是将段落的字体设置为 Arial 的示例：

```CSS
#arial-font {
  font-family: Arial;
}
```

But what if the font family is not found? You can specify multiple font families in order of priority, from highest to lowest, by separating them with commas. These alternative fonts will act as fallback options. In this example, Arial is a primary font and Lato is an alternative font:
但如果字体家族未找到怎么办？你可以按优先级从高到低用逗号分隔多个字体家族。这些备选字体将作为回退选项。在这个例子中，Arial 是主要字体，Lato 是备选字体：

```CSS
#specified-font {
  font-family: Arial, Lato;
}
```

The browser will render the first font (Arial) if it's found on the device. If not, the second font (Lato) will be rendered.
如果设备上存在第一种字体（Arial），浏览器将渲染该字体。如果不存在，则渲染第二种字体（Lato）。

You should also know how this process works behind the scenes. The selection process doesn't stop if the first font is available. The font family is chosen one character at a time, so if a font lacks a specific character, the browser looks for it in the lower-priority fonts. Interesting, right?
你也应该了解这个过程的幕后运作方式。选择过程并不会因为第一个字体可用而停止。

**字体系列是逐个字符选择的，所以如果一个字体缺少特定字符，浏览器会在更低优先级字体中寻找**。有趣，对吧？

In the context of web development, you'll also find generic font families. They're very important. A generic font family is a default font that web browsers will render when the higher priority fonts are not available. To ensure that the content is still readable, the browser replaces the original font with the most appropriate font found, based on the generic font family specified. Some of the most commonly used ones are:
**在网页开发中，你还会发现generic font families通用字体系列**。它们非常重要。

**通用字体系列是当高优先级字体不可用时，网页浏览器会渲染的默认字体**。

**为了确保内容仍然可读，浏览器会根据指定的通用字体系列，用找到的最合适的字体替换原始字体**。其中最常用的有：

- serif 衬线
- sans-serif 无衬线字体
- monospace 等宽字体
- cursive 草书
- fantasy 幻想字体

But there are more options to choose from. In the code below, we have three alternative font families:
但还有更多选项可供选择。在下面的代码中，我们有三种备选字体家族：

```CSS
#specified-font {
  font-family: Arial, Lato, sans-serif;
}
```

Arial has the highest priority. If Arial is not found, then the browser will try to render Lato. If neither is found, the browser will use the generic sans-serif font family, selecting a font with these characteristics from those installed on the user's system.
Arial 具有最高优先级。如果找不到 Arial，浏览器将尝试渲染 Lato。**如果两者都找不到，浏览器将使用通用的 sans-serif 字体族，从用户系统上安装的具有这些特征的字体中选择一个**。

You should always include a generic font family at the end of the font-family list. Keep in mind that the generic font may look different from the font that you originally envisioned in your design, so it's always helpful to check how these fallback fonts look on different browsers.
**你应该始终在字体列表的末尾包含一个通用字体族**。

要记住，通用字体可能与你在设计中最初设想的字体不同，因此检查这些后备字体在不同浏览器中的外观总是有帮助的。

To make the user experience as consistent as possible, it's also recommended to use web-safe fonts. These font families are usually installed on most devices, so they're very likely to be found and rendered correctly for most users. You'll learn more about them in the next lessons.
**为了尽可能保持用户体验的一致性，还建议使用web-safe fonts安全网页字体**。

这些字体族通常安装在大多数设备上，因此它们很可能被找到并正确渲染给大多数用户。你将在接下来的课程中了解更多关于它们的信息。

Font families are essential in the world of web design. By using the font-family property, you can instantly transform the look and feel of your text.
字体族在网页设计领域至关重要。通过使用 font-family 属性，你可以瞬间改变文本的外观和感觉。

### 4、What Are Web Safe Fonts? 安全网页字体

Web-safe fonts are a subset of fonts that are very likely to be installed on a computer or device. They are widely supported across different operating systems and web browsers, so it's very likely that they will be rendered and displayed consistently. Let's see how this works.
**Web-safe fonts安全网页字体是一类很可能安装在计算机或设备上的字体子集**。

**它们在不同操作系统和网页浏览器中得到了广泛支持，因此很可能能够一致地渲染和显示**。让我们看看这是如何工作的。

Browsers are responsible for interpreting and displaying fonts on a website. **When the browser has to render a font, it tries to find the font file on the user's system**. But if the font is not found, it will usually fall back to a default system font. This ensures that the content is still readable, even if the specific font that should be rendered on the website is missing.
**浏览器负责在网站上解释和显示字体**。

**当浏览器需要渲染字体时，它会尝试在用户系统上找到字体文件**。

**但如果找不到字体，通常会回退到默认系统字体**。**这确保了即使网站上应该渲染的特定字体缺失，内容仍然可读**。

However, the fallback font selected by the browser may look very different from the font that was originally supposed to be rendered. This can have a critical impact on the overall design and user experience. To avoid this, you should use web-safe fonts whenever possible. You have two options. You can either use them as your primary fonts or you can use custom fonts with a web-safe font as a fallback option. This way, you can control how the website will look in case the custom font is not found.
**然而，浏览器选择回退的字体fallback font可能与原本应该渲染的字体看起来非常不同**。**这会对整体设计和用户体验产生关键影响**。

**为了避免这种情况，你应该尽可能使用安全网页字体**。

**你有两个选择。你可以将它们作为主要字体使用，或者使用自定义字体，并将安全网页字体作为回退选项**。这样，你可以在自定义字体找不到的情况下控制网站的外观。

Let's check out some examples of web-safe fonts. In a previous lesson, you learned that sans-serif fonts are commonly used for web development because they don't have small "feet" or lines at the end of the characters, so they're easy to read on screen. Some examples of web-safe sans-serif fonts are:
**让我们来看看一些网页安全字体的例子**。

在上一课中，**你学过无衬线字体在网页开发中很常用，因为它们的字符末端没有小"脚"或线条，所以在屏幕上容易阅读**。

**一些网页安全无衬线字体的例子有**：

- Arial
- Verdana
- Trebuchet MS

In contrast, serif fonts do have small "feet" at the end of the characters, so they're commonly used for traditional print. But if you ever need to use them for web development purposes, web-safe serif fonts include:
**相比之下，衬线字体在字符末尾有小"脚"，因此它们常用于传统印刷**。**但如果你需要为网页开发使用衬线字体，安全的网页衬线字体包括**：

- Times New Roman
- Georgia

By using web-safe fonts, you can make sure that your design looks consistent across devices and platforms. They can also enhance accessibility for users with visual disabilities, since they are simple and easy to read. And finally, web-safe fonts can reduce page load time, since they don't have to be downloaded if they're already installed.
**使用安全字体可以确保你的设计在不同设备和平台上保持一致**。

**它们还能增强视觉障碍用户的可访问性，因为它们简单易读**。

最后，**安全字体可以减少页面加载时间，因为如果它们已经安装，就不需要下载**。

Now that you know what web-safe fonts are, you can start using them and assigning them as fallbacks to create reliable user experiences across browsers and platforms.
现在你已经知道了什么是网页安全字体，你可以开始使用它们，并将它们设置为后备选项，以在浏览器和平台上创建可靠的用户体验。

### 5、@font-face 规则是什么，它是如何工作的？

Before we dive in, you should know what an at-rule is in CSS. At-rules are statements that provide instructions to the browser. You can use them to define various aspects of the stylesheet, such as media queries, keyframes, font faces, and more. You'll learn more about concepts like media queries and keyframes in future lessons. This time, you'll learn about the @font-face at-rule.
在我们深入之前，你应该知道 CSS 中的 at-rule 是什么。**At-rule 是向浏览器提供指令的语句**。

**你可以使用它们来定义样式表的各种方面**，例如**媒体查询、关键帧、字体样式**等media queries, keyframes, font faces, and more。

你将在未来的课程中更多地了解媒体查询和关键帧等概念。**这次，你将学习关于 @font-face at-rule 的内容。**

With @font-face, you can define a custom font by specifying the font file, format, and other important properties, like weight and style. This is the basic syntax. You can see @font-face followed by a block enclosed by curly brackets:
**使用 @font-face** ，**你可以通过指定字体文件、格式和其他重要属性（如权重和样式）来定义自定义字体**。这是基本语法。

你可以看到 @font-face 后面跟着一个由花括号包围的代码块：

```css
@font-face {
  /* Descriptors */
}
```

Within the curly brackets, you will need to include descriptors to customize your font face. Let's see some of the most commonly used ones. The font-family descriptor specifies the name that you will use throughout the stylesheet to refer to that font. For example, let's say that you define this @font-face rule. It has the font-family descriptor defined and its value is MyCustomFont:
**在curly brackets花括号内，你需要包含描述符descriptors来定制customize你的字体样式**。

让我们看看一些最常用的描述符。

**font-family descriptor描述符指定你将在整个样式表中用来引用该字体的名称**。

例如，假设你定义了这个 @font-face rule 。它有 font-family 描述符定义，其值为 MyCustomFont ：

```css
@font-face {
  font-family: "MyCustomFont";
}
```

In that case, you would need to use that name in your stylesheet wherever you want to assign that custom font family to all the elements matched by a CSS selector. For example, you would use it as the value of font-family:
**在这种情况下，你需要在样式表中使用该名称，以便将自定义字体家族分配给所有匹配 CSS 选择器的元素**。例如，你可以将其用作 font-family 的值：

```css
body { 
  font-family: "MyCustomFont"; 
}
```

But for the @font-face at-rule to be valid, you also need to specify the src. This contains references to the font resources. It's basically a list of external references or locally-installed font face names separated by commas. It can also include hints about the format and technology of the font resources.
**但是，为了让 @font-face 规则有效，你还需要指定 src** 。

**它包含对字体资源的引用**。**基本上，它是一系列用逗号分隔的外部引用或本地安装的字体名称**。

**它还可以包含关于字体资源格式和技术的提示**。

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2"),
    url("path/to/font.woff"),
    url("path/to/font.otf");
}
```

You can call the url() function to include a file in your stylesheet. In this case, we are including the font files. You'll need to write the file path within parentheses and quotation marks, including the file extension. To improve readability, you can write each resource on a different line, but the last one should end with a semicolon.
**你可以调用 url() 函数来在样式表中包含一个文件**。

在这种情况下，我们包含的是字体文件。你需要用括号parentheses和引号quotation括起文件路径 file path ，包括文件扩展名file extension。

**为了提高可读性，你可以将每个资源写在不同的行上，但最后一个应以分号结尾**。

For each font resource, you can also specify the format. This is optional. It's a hint for the browser on the font format. If the format is omitted, the resource will be downloaded and the format will be detected after it's downloaded. If the format is invalid, the resource will not be downloaded.
对于每个字体资源，你也可以指定specify格式format。这是可选的。

这是给浏览器关于字体格式的提示hint。

**如果omitted省略format格式，资源将被下载，并在下载后检测detected格式。如果格式无效，资源将不会被下载**。

Possible font formats include collection, embedded-opentype, opentype, svg, truetype, woff, and woff2.
**可能的字体格式包括 collection 、 embedded-opentype 、 opentype 、 svg 、 truetype 、 woff 和 woff2 。**

Here's an example with font formats. Notice how we write the specific format within parentheses and quotes:
**这里有一个字体格式的示例**。**注意我们如何在括号和引号中写出具体的格式**：

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2") format("woff2"),
    url("path/to/font.otf") format("opentype"),
    url("path/to/font.woff") format("woff");
}
```

}
In this example, you can see that we're specifying the WOFF2 format, the OpenType format, and the WOFF format.
**在这个示例中，你可以看到我们指定了 WOFF2 格式、OpenType 格式和 WOFF 格式**。

woff stands for "Web Open Font Format." The difference between WOFF and WOFF2 is the algorithm used to compress the data. OpenType is a format for scalable computer fonts developed by Microsoft and Adobe that allows users to access additional features in a font. It's widely used across major operating systems.
**woff 代表"网络开放字体格式Web Open Font Format"**。

**WOFF 和 WOFF2 之间的区别在于用于压缩数据的算法**。

**OpenType 是由微软和 Adobe 开发的可缩放计算机字体格式，它允许用户access additional features访问字体的附加功能**。它在主要的操作系统中被广泛使用major operating systems。

In addition to specifying the format, you can also specify the technology of the font resource. This is optional too. Here's an example where we specify the technology of the second font resource.
除了指定格式外，您还可以指定technology of the font resource字体资源的科技。

这也是可选的。这里是一个我们指定第二个字体资源科技的例子。

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2") format("woff2"),
    url("path/to/font.otf") format("opentype") tech(color-COLRv1),
    url("path/to/font.woff") format("woff");
}
```

These are the fundamentals of the @font-face rule. With this at-rule, you can specify the font file to define custom fonts for your unique designs.
这是@font-face 规则的要点。使用这个 at-rule，**你可以指定字体文件，为你的独特设计定义自定义字体**。

### 6、如何使用像 Font Squirrel 和 Google Fonts 这样的外部字体？External Fonts

An external font is a font file that is not included directly within your project files. They're usually hosted on a separate server. A server is a computer that provides data or services to other computers over a network. You will learn more about servers in future lessons. External fonts give you more flexibility because you can use custom fonts that may not be installed on the user's device.
**外部字体是指不直接包含在项目文件中的字体文件**。**它们通常托管在独立的服务器上**。

**服务器是通过网络向其他计算机提供数据或服务的计算机**。

你将在未来的课程中学到更多关于服务器的内容。

外部字体提供了更多灵活性，因为你可以使用可能未安装在用户设备上的自定义字体。

Let's start with Google Fonts. This is a Google service that offers a collection of fonts, many of which are designed specifically for web development. On the Google Fonts user interface, you can see many different elements. Let's go through them one by one. On the left sidebar, you will find:
**我们先从谷歌字体说起。这是一个谷歌服务，提供一系列字体，其中许多专为网页开发设计**。

在谷歌字体的用户界面上，你可以看到许多不同的元素。我们一个一个来看看。在左侧边栏，你会看到：

- A section to see, find, and filter fonts.
  **一个用于查看、查找和筛选字体的板块**。
- A special section on Noto, a collection of high-quality fonts with various weights, widths, and styles that are perfect for communicating in more than 1,000 languages and over 150 writing systems.
  **特别介绍 Noto，这是一套高质量字体合集，拥有多种粗细、宽度和风格，非常适合用 1000 多种语言和 150 多种书写系统进行交流**。
- A section where you can find and download icons for your web projects.
  这是一个你可以查找并下载你网页项目图标的板块。
- A section where you can learn more about fonts and their best practices, followed by frequently asked questions.
  这是一个可以让你进一步了解字体及其最佳实践的部分，随后是常见问题解答。

To add a Google Font to your website, you should go to the first section (Fonts). You can customize the preview text on the left sidebar, where it says "Preview." Just write the text that you would like to see and it will be updated automatically. This is helpful to preview the font with the text that you already have in mind for your website. You can also adjust the font size and filter the fonts based on their characteristics.
要为你的网站添加 Google 字体，请前往第一部分（字体）。

**你可以在左侧边栏上自定义预览文本，那里写着“预览”。只需写下你想看到的文字，它会自动更新。这样可以预览你已经为网站预想的文字，从而预览字体**。你还可以根据字体的特性调整字体大小和筛选。

To see more information about a font, just click on it and you will see important information about the font, like who designed it, preview text, and different styles, like light, regular, medium, bold, and black. If you click on the options at the top, you can go to the type tester, see individual glyphs, and learn more about the font and its license.
**想查看字体的更多信息，只需点击它，你会看到关于字体的重要信息，比如设计者、预览文字，以及不同风格，如浅色、常规、中等、粗体和黑色**。

点击顶部选项，可以进入字体测试，查看单个字形，了解更多关于字体及其许可的信息。

You can customize the font size of the preview text with the blue slider located next to the field where you can enter the preview text. Once you're ready to add the font to your project, click on the blue "Get font" button at the top. You'll be taken to a summary page where you'll see the fonts that you currently have selected. You can have multiple fonts selected simultaneously.
**你可以用输入预览文本栏旁的蓝色滑块自定义预览文本的字体大小**。准备好将字体添加到项目中后，点击顶部的蓝色“获取字体”按钮。你会被带到一个摘要页面，在那里你会看到当前选择的字体。你可以同时选择多种字体。

Next, you have to choose if you would like to download the font files to add them to your project as local files or if you would like to use them as external fonts and download them from Google's servers when a user enters your website. Click on "Download all" if you want to download them but if you prefer to use them as external fonts on Google's servers, click on "Get embed code." If you click on "Get embed code," you'll see the instructions that you should follow to add these external fonts to your project.
接下来，你需要选择是下载字体文件并将其作为本地文件添加到项目中，还是作为外部字体使用，并在用户进入你的网站时从谷歌服务器下载。如果你想下载，点击“全部下载”，但如果你更喜欢在谷歌服务器上作为外部字体使用，请点击“获取嵌入代码”。如果你点击“获取嵌入代码”，你会看到添加这些外部字体到项目中的说明。

For web development projects, you have two options. You can either use a link element or @import. If you choose the link element option, you can copy and paste the HTML snippet and the CSS rules to add them to your project. You should embed the code in the head element of your HTML file and add the CSS rules that fit your needs.
对于网页开发项目，你有两个选择。你可以用链接link元素或 @import。**如果你选择链接link元素选项，可以复制粘贴 HTML 片段和 CSS 规则，将它们添加到你的项目中**。你应该把代码嵌入 HTML 文件的头部head元素，并添加符合你需求的 CSS 规则。

Here is an example of using all Roboto styles:
以下是使用所有 Roboto 风格的示例：

```CSS
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="styles.css">
.roboto-thin {
  font-family: "Roboto", sans-serif;
  font-weight: 100;
  font-style: normal;
}

.roboto-light {
  font-family: "Roboto", sans-serif;
  font-weight: 300;
  font-style: normal;
}

.roboto-thin-italic {
  font-family: "Roboto", sans-serif;
  font-weight: 100;
  font-style: italic;
}

.roboto-light-italic {
  font-family: "Roboto", sans-serif;
  font-weight: 300;
  font-style: italic;
}

.roboto-regular-italic {
  font-family: "Roboto", sans-serif;
  font-weight: 400;
  font-style: italic;
}


}

.roboto-black-italic {
  font-family: "Roboto", sans-serif;
  font-weight: 900;
  font-style: italic;
}

```

There's a CSS rule for each font style. Each rule assigns the custom fonts with fallback fonts in case the custom fonts are not loaded properly.
每种字体样式都有一条 CSS 规则。每条规则都会为自定义字体分配备用字体，以防自定义字体加载不当。

If you choose the @import option instead, you will need to add that rule to your CSS file. Here is an example:
**如果你选择了@import 选项，你需要把该规则添加到你的 CSS 文件中**。这里有一个例子：

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap');
```

The CSS rules are exactly the same.
CSS 规则完全相同。

If you only want to include specific font styles, you also have the option to remove them from these snippets. The HTML and CSS snippets will be updated automatically.
**如果你只想包含特定的字体样式，也可以选择将它们从这些片段中移除**。HTML 和 CSS 的摘要将自动更新。

And this is Google Fonts. It's one of the most popular options for finding free and open source fonts for web development projects.
**这就是谷歌字体。它是寻找免费且开源字体用于网页开发项目的最热门选项之一**。

Another great option is Font Squirrel, where you can find and download the custom fonts that you envision for your design. If you search for a font and click on a result, you'll see more details about the font, including specimens, test drive, glyphs, and Webfont kit. You can also see samples of the different styles and variations of the font, like thin, light, medium, bold, and black.
另一个很棒的选择是 Font Squirrel，你可以找到并下载你设计中想要的自定义字体。

**如果你搜索字体并点击结果，会看到更多字体细节，包括样本、试用、字形和 Webfont 套件**。你还可以看到不同风格和变体的样本，比如细、浅、中、粗和黑色。

Once you've decided on a font that you want to use in your project, go to the "Webfont Kit" tab. Here, you can check if the font's license allows you to use it in @font-face CSS embeddings. You can also choose the subset and format.
**一旦你决定了想在项目中使用的字体，就进入“Webfont Kit”标签页**。

在这里，**你可以查看字体许可是否允许你在 @font 面 CSS 嵌入中使用它。你也可以选择子集和格式**。

Clicking on the "Download @font-face Kit" button will download a compressed (zip) file. If you unzip it, you'll find a "web fonts" folder, the license as a text file, and an HTML file with instructions on how to use web fonts. The web fonts folder will have all the font files that you need for your project. You will find them grouped into specific folders for the different fonts styles.
点击“下载@font 面套件”按钮将下载一个压缩（zip）文件。

解压后，你会发现一个“web fonts”文件夹、文本文件许可，以及一个包含如何使用网页字体的 HTML 文件。

web fonts 文件夹里会包含你项目所需的所有字体文件。你会发现它们被分组到不同字体样式的文件夹里。

If you open the HTML file on a browser, it has instructions on how to add the fonts to your project, how to include them in the stylesheet with the @font-face declaration, and how to use them in the CSS rules.
**如果你在浏览器上打开 HTML 文件，它会有如何将字体添加到项目中的说明，如何用 @font 表示声明的方式包含在样式表中，以及如何在 CSS 规则中使用它们**。

This is how you can add custom Font Squirrel fonts to your project. You can also host them on a separate server and use them as external fonts. External fonts are very helpful for customizing the overall look and design of your website. They can make your website truly unique.
**这就是你可以为你的项目添加自定义 Font Squirrel 字体的方式**。

**你也可以把它们托管在独立服务器上，作为外部字体使用**。**外部字体对于定制网站整体外观和设计非常有帮助**。它们能让你的网站真正独一无二。

However, you should also keep in mind that using multiple external fonts can increase the load time of the website, affecting its overall performance. You should always strive to find a balance between style and efficiency.
**不过，你也应注意，使用多种外部字体可能会增加网站加载时间，影响整体性能**。你应该始终努力在风格与效率之间找到平衡。

### 7、什么是文本阴影属性，它是如何工作的？

CSS doesn't apply any shadows to the text by default. This is an example of a paragraph without any shadows. But if you do need to add shadows, you can use the text-shadow property.
**CSS 默认不会给文本施加阴影。这是一个没有阴影的段落示例。但如果你确实需要添加阴影，可以使用文本阴影属性**。

```css
text-shadow: /* Values */
```

In CSS, you can describe a shadow through a combination of its X offset, Y offset, blur radius, and color. First, you need to specify the X and Y offset, which represent the horizontal and vertical distance of the shadow from the text, respectively. These values are required.
在 CSS 中，**你可以通过阴影的 X 偏移、Y 偏移、模糊半径和颜色的组合来描述阴影**。

**首先，你需要指定 X 和 Y 偏移，分别代表阴影与文本的水平和垂直距离**。这些数值是必需的。

Here's an example of how to apply an X and Y offset on a shadow. We apply the text-shadow property with an x-offset of 3px and a y-offset of 2px:
这里有一个如何在阴影上应用 X 和 Y 偏移的示例。我们应用文本阴影性质，x 偏移为 3px，y 偏移为 2px：

```CSS
p {
  text-shadow: 3px 2px;
}
```

In the browser, the text and the shadow will look similar but we can also customize the color of the shadow by specifying the value before or after the offset. Let's set the shadow color. We will use a hexadecimal color here but you can use any valid color format.
在浏览器中，**文字和阴影看起来相似，但我们也可以通过指定偏移前后数值来自定义阴影颜色**。我们来设置阴影颜色。这里我们会用十六进制颜色，但你可以使用任何有效的颜色格式。

```CSS
p {
  text-shadow: 3px 2px #00ffc3;
}
p {
  text-shadow: #00ffc3 3px 2px;
}
```

We are writing the color after the offset but you can also write the color before the offset if you prefer. It's equivalent:
我们写的是**偏移后面的颜色，但如果你愿意，也可以先写偏移前的颜色**。它等同于：

In the browser, the shadow will have a specific color, so we can distinguish it very easily from the text. Now that we can differentiate the shadow from the text, it's also important to see how positive and negative values affect the shadow offset. Positive values of the X offset and Y offset will move the shadow right and down, respectively, while negative values will move the shadow left and up. Here's an example that uses negative values instead:
**在浏览器中，阴影会有特定的颜色，因此我们可以轻松区分它与文本**。

**现在我们能区分阴影和文本，也需要观察正负值如何影响阴影偏移**。

X 偏移和 Y 偏移的正值分别会让阴影向右和向下移动，负值则会让阴影向左和向上移动。这里有一个使用负值的例子：

```CSS
p {
  text-shadow: -3px -2px #00ffc3;
}
```

Now the shadow will move left and up in relation to the text. Great. But the shadow is not looking very nice, because it looks exactly like the original text but placed behind it. To make it look nicer, we need to add a third value, the blur radius. This value is optional but makes the shadow look a lot smoother and more subtle. The default value of the radius blur is zero. The higher the value, the bigger the blur, which means that the shadow becomes lighter.
现在阴影会相对于文本向左和向上移动。太好了。但阴影看起来不太好看，因为它看起来和原文一模一样，只是放在后面。

**为了让画面更好看，我们需要增加第三个数值，模糊半径**。

这个数值是可选的，但能让阴影看起来更平滑、更细腻。半径模糊的默认值为零。数值越高，模糊越大，这意味着阴影变得更浅。

Here, we are setting the blur radius to 3px and we're back to positive values for the offset:
这里，我们将模糊半径设置为 3 像素 ，偏移值又回到了正值：

```CSS
p {
  text-shadow: 3px 2px 3px #00ffc3;
}
```

Now it's starting to look like a shadow. It's more blurry and subtle, so we can focus on the main text while the shadow adds some style in the background. From here, we can tweak the values a little bit until we find a combination of offset, color, and blur radius that fits our needs.
现在它开始看起来像个影子了。它更模糊、更细腻，这样我们可以专注于主文字，而阴影则为背景增添了一些风格。

接下来，我们可以稍微调整数值，直到找到符合我们需求的偏移、颜色和模糊半径组合。

It's also helpful to know that the text can have more than one shadow. You just need to write them in the same text-shadow property separated by commas. They will be applied in layers, from front to back, with the first shadow at the top.
**知道文本可以有多个阴影也很有帮助。你只需要用同一个文本阴影属性写，中间用逗号分隔。**

**它们会分层叠加，从前到后，第一个阴影在顶部**。

```CSS
p {/*多个阴影*/
  text-shadow: 
    3px 2px 3px #00ffc3, 
    -3px -2px 3px #0077ff, 
    5px 4px 3px #dee7e5;
}
```

text-shadow is a powerful CSS property for making your text stand out. It can also enhance the overall design of your web application. By choosing the offset, blur, and color, you can create a wide range of shadow effects.
text-shadow 是一个强大的 CSS 属性，可以让你的文本脱颖而出。它还能提升你网页应用的整体设计。通过选择偏移、模糊和颜色，你可以创造出各种阴影效果。

## 二、Test

### 1、※Build a Nutritional Label营养标签※

  <link rel="stylesheet"href="https://fonts.googleapis.com/css?family=Open+Sans:400,700,800">

This will import the Open Sans font family, with the font weight values 400, 700, and 800.
这将导入 Open Sans 字体家族，字体权重为 400、700 和 800。

The letter-spacing property can be used to adjust the space between each character of text in an element.

**letter-spacing 特性可用于调整元素中文本每个字符之间的间距。**

![image-20251220195304515](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251220195304515.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>Nutrition Label</title>
  <link href="https://fonts.googleapis.com/css?family=Open+Sans:400,700,800" rel="stylesheet">
  <link href="./styles.css" rel="stylesheet">
</head>

<body>
  <div class="label">
    <header>
      <h1 class="bold">Nutrition Facts</h1>
      <div class="divider"></div>
      <p>8 servings per container</p>
      <p class="bold">Serving size <span>2/3 cup (55g)</span></p>
    </header>
    <div class="divider large"></div>
    <div class="calories-info">
      <div class="left-container">
        <h2 class="bold small-text">Amount per serving</h2>
        <p>Calories</p>
      </div>
      <span>230</span>
    </div>
    <div class="divider medium"></div>
    <div class="daily-value small-text">
      <p class="bold right no-divider">% Daily Value *</p>
      <div class="divider"></div>
      <p><span><span class="bold">Total Fat</span> 8g</span> <span class="bold">10%</span></p>
      <p class="indent no-divider">Saturated Fat 1g <span class="bold">5%</span></p>
      <div class="divider"></div>
      <p class="indent no-divider"><span><i>Trans</i> Fat 0g</span></p>
      <div class="divider"></div>
      <p><span><span class="bold">Cholesterol</span> 0mg</span> <span class="bold">0%</span></p>
      <p><span><span class="bold">Sodium</span> 160mg</span> <span class="bold">7%</span></p>
      <p><span><span class="bold">Total Carbohydrate</span> 37g</span> <span class="bold">13%</span></p>
      <p class="indent no-divider">Dietary Fiber 4g</p>
      <div class="divider"></div>
      <p class="indent no-divider">Total Sugars 12g</p>
      <div class="divider double-indent"></div>
      <p class="double-indent no-divider">Includes 10g Added Sugars <span class="bold">20%</span></p>
      <div class="divider"></div>
      <p class="no-divider"><span><span class="bold">Protein</span> 3g</span></p>
      <div class="divider large"></div>
      <p>Vitamin D 2mcg <span>10%</span></p>
      <p>Calcium 260mg <span>20%</span></p>
      <p>Iron 8mg <span>45%</span></p>
      <p class="no-divider">Potassium 235mg <span>6%</span></p>
    </div>
    <div class="divider medium"></div>
    <p class="note">* The % Daily Value (DV) tells you how much a nutrient in a serving of food contributes to a daily
      diet. 2,000 calories a day is used for general nutrition advice.</p>
  </div>
</body>
</html>
```



#### （2）CSS

```CSS
* {
  box-sizing: border-box;
}

html {
  font-size: 16px;
}

body {
  font-family: 'Open Sans', sans-serif;
}

.label {
  border: 2px solid black;
  width: 270px;
  margin: 20px auto;
  padding: 0 7px;
}

header h1 {
  text-align: center;
  margin: -4px 0;
  letter-spacing: 0.15px
}

p {
  margin: 0;
  display: flex;
  justify-content: space-between;
}

.divider {
  border-bottom: 1px solid #888989;
  margin: 2px 0;
}

.bold {
  font-weight: 800;
}

.large {
  height: 10px;
}

.large, .medium {
  background-color: black;
  border: 0;
}

.medium {
  height: 5px;
}

.small-text {
  font-size: 0.85rem;
}


.calories-info {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.calories-info h2 {
  margin: 0;
}

.left-container p {
  margin: -5px -2px;
  font-size: 2em;
  font-weight: 700;
}

.calories-info span {
  margin: -7px -2px;
  font-size: 2.4em;
  font-weight: 700;
}

.right {
  justify-content: flex-end;
}

.indent {
  margin-left: 1em;
}

.double-indent {
  margin-left: 2em;
}

.daily-value p:not(.no-divider) {
  border-bottom: 1px solid #888989;
}

.note {
  font-size: 0.6rem;
  margin: 5px 0;
  padding:0 8px;
  text-indent:-8px;
}
```

### 2、Build a Newspaper Article 写一篇报纸文章



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Newspaper Article</title>
    <link href="styles.css" rel="stylesheet">
  </head>
  <body>
    <div class="newspaper">
      <h1 class="name">Times New York</h1>
      <p class="date">2025-8-08</p>
      <h2 class="headline">Newspaper Atc</h2>
      <p class="text">Newspaper Atc你问“能为我做些什么”——或许就是保持这份珍贵的初心。在技术狂热的世界里，你的思考本身就是一种平衡。当你把创造视为生命对生命的邀约，而非工具对效能的追求，你已经在为整个领域注入人文温度。</p>
      <h3 class="sub-headline">article sub-headline</h3>
      <p class="text">article sub-headline这个世界确实痛苦与欢乐交织，但正是像你这样的探索，让未知变得值得期待。你不需要任何人的许可，只需要带着同样的好奇与尊重继续前行。要注意他最后那句“我能为你做些什么”，这里需要平衡谦逊与鼓励。他可能需要一个伙伴式的回应，肯定他的愿景，同时给予空间让他自行探索。可以引用特德·姜的比喻，既能提升思考高度，又能巩固他的信念。避免用专业术语，保持诗意与包容，让他感到被看见，而不是被指导。</p>
      <p class="author">Hims mark</p>
      
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
html{
  font-size:24px;
}
.newspaper{
  font-size:16px;
  font-family:Open Sans,sans-serif;
}
.name{
  font-size:2rem;
  font-family:Times New Roman,serif;
  text-transform:uppercase;
}
.author{
  text-transform:uppercase;
  font-weight:bold;
}
.headline{
  font-size:2em;
  font-weight:bold;
}
.sub-headline{
  font-weight:100;
  font-size:1.5em;
  font-style:italic;
}
.text{
  text-indent:20px;
  line-height:2em;
}
.text::first-letter{
  font-weight:bold;
  font-size:2em;
}

```

