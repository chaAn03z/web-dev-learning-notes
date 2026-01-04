# 测试10CSS Typography Review

## 一、Review

### 1、Introduction to Typography 排版导论

- **Definition**: Typography is the art of choosing the right fonts and format to make text visually appealing and easy to read. "Type" refers to how the individual characters are designed and arranged.
  **定义** ：Typography排版是选择合适的字体和格式，使文本视觉上吸引人且易于阅读的艺术。“类型”指的是各个角色的设计和排列方式。
- **Typeface Definition**: A typeface is the overall design and style of a set of characters, numbers, and symbols. It's like a blueprint for a family of fonts.
  **字体定义** ：**typeface字体是一组字符、数字和符号的整体设计和风格**。它就像一个字体家族的蓝图。
- **Font Definition**: A font is a specific variation of a typeface with specific characteristics, such as size, weight, style, and width.
  **字体定义** ：**font字体是具有特定特征的字体变体**，如**大小、粗细、风格和宽度**。
- **Serif Typeface**: This typeface has a classical style with small lines at the end of characters. Serif typefaces are commonly used for printed materials, like books.
  **衬线字体** ：这种字体具有古典风格，字符末尾带有细线条。**衬线字体常用于印刷品，如书籍**。
- **Sans Serif Typeface**: This typeface has a more modern look, without the small lines at the end of characters. Sans Serif typefaces are commonly used in digital design because they are easy to read on screen. Some examples include Helvetica, Arial, and Roboto.
  **无衬线字体** ：**该字体外观更现代，没有字符末尾的小线条。无衬线字体在数字设计中常被使用，因为它们在屏幕上易于阅读。（例如 Helvetica、Arial 和 Roboto）**。
- **Font Weight**: This is the thickness of the characters, including light, regular, bold, and black.
  **字体粗细** ：指字符的厚度，包括轻色、常规色、粗体和黑色。
- **Font Style**: This is the slant and orientation of the characters, like italic and oblique.
  **字体样式** ：指字符的倾斜和方向，如斜体和斜体。
- **Font Width**: This is the horizontal space occupied by characters, like condensed and expanded.
  **字体宽度** ：这是字符所占据的横向空间，如压缩和扩展。
- **Baseline**: This is the imaginary line on which most characters rest.
  **基线** ：这是大多数角色所依赖的假想线。
- **Cap Height**: This is the height of uppercase letters, measured from the baseline to the top.
  **大写字母高度** ：这是大写字母的高度，从基线到顶部测量。
- **X-height**: This is the average height of lowercase letters, excluding ascenders and descenders.
  **X-高度** ：这是小写字母的平均高度，不包括升和降。
- **Ascenders**: These are the parts of lowercase letters that extend above the x-height, such as the tops of the letters 'h', 'b', 'd', and 'f'.
  **上升部分** ：这些是小写字母中超出 x 高度的部分，如字母'h'、'b'、'd'和'f'的顶部。
- **Descenders**: These are the parts of lowercase letters that extend below the baseline, such as the tails of 'y', 'g', 'p', and 'q'.
  **降行部分** ：这些是小写字母中延伸到基线以下的部分，如“y”、“g”、“p”和“q”的尾部。
- **Kerning**: This is how space is adjusted between specific pairs of characters to improve their readability and aesthetics. For example, reducing the space between the letters A and V.
  **字距调整** ：**这是通过调整特定字符对之间的间距**，以提升其可读性和美观性。例如，缩小字母 A 和 V 之间的空隙。
- **Tracking**: This is how space is adjusted between all characters in a block of text. It's essentially the distance between the characters. It affects how dense and open the text will be.
  **追踪** ：**这是在文本块中调整所有字符间距的方式**。本质上就是 characters.之间的距离。这会**影响文本的密度和开放程度**。
- **Leading**: This is the vertical space between lines of text. It's measured from the baseline of one line to the baseline of the next line.
  **引导** ：**这是文本行之间的垂直空格。它是从一条线的基线测量到下一线的基线baseline**。
- **Best Practices with Typography**: You should choose clear and simple fonts to make your designs easy to understand. This is particularly important for the main text of your website. Users are more likely to engage with your content if the font is easy to read. You should use two or three fonts at most to create a visual consistency. Using too many fonts can make the text more difficult to read and weaken your brand's identity. This can also impact the user experience by increasing the load time of the website. You can use font size to create a visual hierarchy for headings, subheadings, paragraphs, and other elements. For example, the main heading on a webpage should have a larger font, followed by subheadings with smaller font sizes. This will give every element in the hierarchy a specific font size that helps users navigate through the structure visually.
  **排版最佳实践** ：应选择清晰简洁的字体，使设计更易理解。这对你网站的主文尤为重要。如果字体易于阅读，用户更有可能与你的内容互动。你最多应该用两到三种字体来营造视觉一致性。使用过多字体会使文字更难阅读，削弱品牌形象。这也会通过增加网站加载时间来影响用户体验。你可以用字体大小为标题、副标题、段落及其他元素创建视觉层级结构。例如，网页的主标题应使用较大字体，其次是字体较小的副标题。这将为层级结构中的每个元素提供特定的字体大小，帮助用户直观地浏览结构。

### 2、CSS font-family Property CSS  字体族属性

- **Definition**: A font family is a group of fonts that share a common design. All the fonts that belong to the same family are based on the same core typeface but they also have variations in their style, weight, and width. You can specify multiple font families in order of priority, from highest to lowest, by separating them with commas. These alternative fonts will act as fallback options. You should always include a generic font family at the end of the font-family list.
  **定义** ：**字体家族是一组拥有共同设计的字体**。**同一家族的所有字体都基于相同的核心字体，但在风格、粗细和宽度上也有差异**。**你可以用逗号分隔，按优先级顺序指定多个字体家族**。这些替代字体将作为备选方案。你应始终在字体家族列表的末尾包含一个通用字体家族。

```css
font-family: Arial, Lato;
```

- **Common Font Families**: Here are some common font families used in CSS: **serif, sans-serif, monospace, cursive, fantasy**
  **常见字体家族** ：以下是 CSS 中常用的一些字体家族：衬线字体、无衬线字体、单宽字体、草写体、奇幻字体

### 3、Web Safe Fonts 网络安全字体

- **Definition**: These fonts are a subset of fonts that are very likely to be installed on a computer or device. When the browser has to render a font, it tries to find the font file on the user's system. But if the font is not found, it will usually fall back to a default system font.
  **定义** ：这些字体是很可能会安装在电脑或设备上的字体子集。当浏览器需要渲染字体时，会尝试在用户系统中找到该字体文件。但如果找不到该字体，通常会退回到默认的系统字体。
- **Web Safe Fonts**: **网页安全字体** ：
  - Sans-serif fonts are commonly used for web development because they don't have small "feet" or lines at the end of the characters, so they're easy to read on screen. Some examples of web-safe sans-serif fonts are: Arial, Verdana, and Trebuchet MS.
    无衬线字体常用于网页开发，因为它们没有小“脚”或字符末尾的线条，因此在屏幕上易于阅读。**（一些网页安全的无衬线字体示例有：Arial、Verdana 和 Trebuchet MS）。**
  - In contrast, serif fonts do have small "feet" at the end of the characters, so they're commonly used for traditional print. Web safe serif fonts include: Times New Roman and Georgia.
    相比之下，衬线字体在字符末尾有小“脚”，所以它们通常用于传统印刷。**（网络安全衬线字体包括：Times New Roman 和 Georgia）。**

### 4、At-rules and the @font-face At-rule At-rules 和 @font 面  At-rule

- **Definition**: At-rules are statements that provide instructions to the browser. You can use them to define various aspects of the stylesheet, such as media queries, keyframes, font faces, and more.
  **定义** ：**At-rules 是向浏览器提供指令的语句。你可以用它们来定义样式表的各个方面，比如媒体查询、关键帧、字体等**。
- **@font-face**: This allows you to define a custom font by specifying the font file, format, and other important properties, like weight and style. For the @font-face at-rule to be valid, you also need to specify the src property. This property contains references to the font resources.
  **@font 字：** **这允许你通过指定字体文件、格式以及其他重要属性（如粗细和样式）来定义自定义字体。为了使 @font 面 at 规则有效，你还需要指定 src 属性。该属性包含对字体资源的引用**。

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2"),
       url("path/to/font.woff"),
       url("path/to/font.otf");
}
```

- **Font Formats**: For each font resource, you can also specify the format. This is optional. It's a hint for the browser on the font format. If the format is omitted, the resource will be downloaded and the format will be detected after it's downloaded. If the format is invalid, the resource will not be downloaded. Possible font formats include collection, embedded-opentype, opentype, svg, truetype, woff, and woff2.
  **字体格式** ：**对于每个字体资源，你也可以指定format格式**。这是可选的。这是给浏览器字体格式的提示。如果格式被省略，资源会被下载，格式会被检测到。如果格式无效，资源将不会被下载。可能的字体格式包括 **collection、embedded-opentype、opentype、svg、truetype、woff 和 woff2**。

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2") format("woff2"),
       url("path/to/font.otf") format("opentype"),
       url("path/to/font.woff") format("woff");
}
```

- **woff and woff2**: woff stands for "Web Open Font Format." It's a widely used font format developed by Mozilla in collaboration with Type Supply, LettError, and other organizations. The difference between woff and woff2 is the algorithm used to compress the data.
  **woff 和 woff2**：**woff 代表“Web Open Font Format”**。这是一种由 Mozilla 与 Type Supply、LettError 及其他组织合作开发的广泛使用的字体格式。woff 和 woff2 的区别在于**用于压缩数据的算法**。
- **OpenType**: This is a format for scalable computer fonts developed by Microsoft and Adobe that allows users to access additional features in a font. It's widely used across major operating systems.
  **OpenType**：这是一种由 Microsoft 和 Adobe 开发的**可扩展计算机字体格式**，**允许用户访问字体中的额外功能**。**它在主要作系统中被广泛使用**。
- **tech()**: This is used to specify the technology of the font resource. This is optional.
  **tech（）**：用于指定字体资源的技术。这是可选的。

```css
@font-face {
  font-family: "MyCustomFont"; 
  src: url("path/to/font.woff2") format("woff2"),
       url("path/to/font.otf") format("opentype") tech(color-COLRv1),
       url("path/to/font.woff") format("woff");
}
```

### 5、Working With External Fonts 使用外部字体

- **Definition**: An external font is a font file that is not included directly within your project files. They're usually hosted on a separate server. To include these external fonts inside your project, you can use a link element or @import statement inside your CSS.
  **定义** ：**外部字体是指不直接包含在项目文件中的字体文件**。**它们通常托管在独立的服务器上**。要在项目中包含这些外部字体，**你可以在 CSS 中使用链接元素或 @import 语句**。
- **Google Fonts**: This is a Google service that offers a collection of fonts, many of which are designed specifically for web development.
  **Google 字体** ：这是一个提供一系列字体的 Google 服务，其中许多专为网页开发设计。

Here is an example using the link element:
**这里有一个使用链接LINK元素的示例：**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap" rel="stylesheet">
```

```css
.roboto-thin {
  font-family: "Roboto", sans-serif;
  font-weight: 100;
  font-style: normal;
}
```

Here is an example using the @import statement:
**以下是使用 @import 语句的示例：**

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap');
```

- **Font Squirrel**: This is another popular resource that you can use for adding custom external fonts to your projects.
  **Font Squirrel**：这是另一个很受欢迎的资源，可以用来为你的项目添加自定义外部字体。

### 6、text-shadow Property 文本阴影财产

- **Definition**: This property is used to apply shadows to text. You need to specify the X and Y offset, which represent the horizontal and vertical distance of the shadow from the text, respectively. These values are required. Positive values of the X offset and Y offset will move the shadow right and down, respectively, while negative values will move the shadow left and up.
  **定义** ：该属性用于给文本应用阴影。你需要指定 X 和 Y 偏移，分别代表阴影与文本的水平和垂直距离。这些数值是必需的。X 偏移和 Y 偏移的正值分别会让阴影向右和向下移动，负值则会让阴影向左和向上移动。

```css
p {
  text-shadow: 3px 2px;
}
```

- **Shadow Color**: You can also customize the color of the shadow by specifying this value before or after the offset. If the color is not specified, the browser will determine the color automatically, so it's usually best to set it explicitly.
  **阴影颜色** ：你也可以在偏移前或之后指定阴影颜色。如果没有指定颜色，浏览器会自动确定颜色，所以通常最好明确设置。

```css
p {
  text-shadow: 3px 2px #00ffc3;
}
```

- **Blur Radius**: The blur radius is optional but will make the shadow look a lot smoother and more subtle. The default value of the radius blur is zero. The higher the value, the bigger the blur, which means that the shadow becomes lighter.
  **模糊半径** ：模糊半径是可选的，但会让阴影看起来更平滑、更细腻。半径模糊的默认值为零。数值越高，模糊越大，这意味着阴影变得更浅。

```css
p {
  text-shadow: 3px 2px 3px #00ffc3;
}
```

- **Applying Multiple Text Shadows**: The text can have more than one shadow. The shadows will be applied in layers, from front to back, with the first shadow at the top.
  **应用多重文本阴影** ：文本可以有多个阴影。阴影会分层叠加，从前到后，第一个阴影位于顶部。

```css
p {
  text-shadow: 
    3px 2px 3px #00ffc3, 
    -3px -2px 3px #0077ff, 
    5px 4px 3px #dee7e5;
}
```

## 二、Test

### 1、CSS Typography Quiz CSS 排版测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  Which of the following is the correct way to write an `@font-face` rule in CSS?
  以下哪种方法是 CSS 中写出`正@font 规则`的正确方式？

  `@font-face { font-family: 'MyFont'; src: url('myfont.woff2'); }`

  Correct! 正确！

  `@font-face { font: 'MyFont'; size: 12px; }`

  `@font-family { url: 'myfont.ttf'; }`

  `font-face: 'MyFont', sans-serif;`

- 2.

  How do the offset values in the CSS `text-shadow` property affect the shadow's appearance?
  CSS `文本-阴影`属性中的偏移值如何影响阴影的外观？

  They remove the text from the path of the shadow.
  他们会将文字从阴影路径中移除。

  They control the position of the shadow relative to the text.
  它们控制阴影相对于文本的位置。

  Correct! 正确！

  They adjust the weight and color of the shadow.
  他们会调整阴影的重量和颜色。

  They change the color of the shadow.
  它们会改变阴影的颜色。

- 3.

  What does kerning refer to in the context of typography?
  字距调整在排版语境中指什么？

  How the overall spacing of a text block is adjusted for visual purposes.
  文本块整体间距如何为视觉效果调整。

  How the space between lines of text is adjusted to improve readability and aesthetics.
  如何调整文字行间距以提升可读性和美观性。

  How the font size is adjusted for accessibility purposes.
  字体大小如何调整以方便无障碍。

  How the space between specific pairs of characters is adjusted to improve readability and aesthetics.
  如何调整特定字符对之间的距离，以提升可读性和美观性。

  Correct! 正确！

- 4.

  What is a font family in the context of typography?
  在排版语境中，字体家族是什么？

  A collection of text options for formatting text.
  一组用于格式化文本的文本选项。

  A set of visually consistent colors used for text.
  一套视觉上一致的颜色用于文本。

  A group of fonts that share similar design characteristics.
  一组具有相似设计特征的字体。

  Correct! 正确！

  A specific font style used for headings and body text.
  用于标题和正文的特定字体样式。

- 5.

  How do you import the `Roboto` font from Google Fonts into your CSS using the `@import` rule?
  如何使用 `@import` 规则将 Google Fonts 的 `Roboto` 字体导入 CSS？

  `@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');`

  Correct! 正确！

  `@font-face { font-family: 'Roboto'; url: 'https://fonts.googleapis.com/css2?family=Roboto&display=swap'; }`

  `link: 'https://fonts.googleapis.com/css2?family=Roboto';`

  `@import google-font('Roboto');`

- 6.

  Which one of the following is a web safe font?
  以下哪一种字体是网页安全的？

  Times New Roman 新罗马时代

  Correct! 正确！

  Impact 影响

  Papyrus 纸莎草

  Comic Sans MS

- 7.

  What is the purpose of the `@font-face` rule in CSS?
  CSS 中 `@font 面`规则的目的是什么？

  It creates a fallback font for web pages.
  它为网页创建了备用字体。

  It defines the font size.
  它定义了字体大小。

  It allows you to use custom fonts by importing them.
  它允许你通过导入自定义字体来使用它们。

  Correct! 正确！

  It adjusts the line height for text.
  它会调整文本的行高。

- 8.

  What is the baseline in the context of typography?
  在排版的背景下，基准是什么？

  The parts of lowercase letters that extend above the `x-height`.
  小写字母中超出 `x 高度`的部分。

  The height of uppercase letters, measured from the baseline to the top.
  大写字母的高度，从基线到顶部测量。

  The imaginary line on which most characters rest.
  大多数角色都依靠的那条虚构的线。

  Correct! 正确！

  The average height of lowercase letters, excluding ascenders and descenders.
  小写字母的平均高度，不包括升字和降字。

- 9.

  Why is it important to include multiple font options in the `font-family` property?
  为什么在 `font-family` 属性中包含多个字体选项很重要？

  It ensures a consistent user experience in case the custom font doesn't load.
  这样可以确保用户体验一致，即使自定义字体加载不了也一样。

  Correct! 正确！

  It prevents browser compatibility issues by providing multiple options.
  它通过提供多种选项，防止浏览器兼容性问题。

  Incorrect. 不對。

  It makes the web page more engaging and interactive.
  它让网页更具吸引力和互动性。

  It reduces page load time by optimizing the process of loading fonts.
  它通过优化字体加载流程来减少页面加载时间。

- 10.

  What is the purpose of the `text-shadow` property in CSS?
  CSS 中`文本-阴影`属性的目的是什么？

  It makes the text bold and adjusts the space between the characters.
  它会让文字加粗，并调整字符间距。

  It adds a decorative border and background color to the text.
  它为文字添加了装饰性边框和背景色。

  It changes the color and font family of the text.
  它会改变文本的颜色和字体族。

  It creates a visual effect by adding a blurred or offset duplicate of the text.
  它通过添加模糊或偏移的文本复制品来制造视觉效果。

  Correct! 正确！

- 11.

  What is leading in the context of Typography?
  在排版的语境下，什么是“领先”？

  A group of fonts that share a common design.
  一组拥有共同设计的字体。

  The vertical space between lines of text.
  文字行之间的垂直间距。

  Correct! 正确！

  How space is adjusted between all characters in a block of text.
  在文本块中所有字符之间的间距如何调整。

  How space is adjusted between specific pairs of characters in a block of text.
  在一段文本中，特定字符对之间的空间如何调整。

- 12.

  Why is typographic hierarchy important in design?
  为什么排版层级在设计中很重要？

  It helps organize content and guide users through the information.
  它帮助组织内容并引导用户了解信息。

  Correct! 正确！

  It ensures that all text elements are the same size.
  它确保所有文本元素大小相同。

  It improves the readability of large blocks of text.
  它提高了大块文本的可读性。

  It ensures consistency across different devices.
  它确保了不同设备之间的一致性。

- 13.

  Which of the following is NOT a CSS property related to fonts?
  以下哪一项不是与字体相关的 CSS 属性？

  `font-padding`

  Correct! 正确！

  `font-weight`

  `font-size`

  `font-family`

- 14.

  Which of the following is a correct example of the `text-shadow` property in CSS?
  以下哪一个是 CSS 中`文本-阴影`属性的正确示例？

  `text-shadow: solid 5px black;`

  `text-shadow: 5px blur black;`

  `text-shadow: inset 2px 2px white;`

  `text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);`

  Correct! 正确！

- 15.

  What are web safe fonts?
  什么是网页安全字体？

  Fonts that automatically adjust to the user's preferred settings.
  字体会自动根据用户偏好设置调整。

  Fonts that are very likely to be available on most devices and browsers.
  这些字体很可能在大多数设备和浏览器上都能使用。

  Correct! 正确！

  Fonts that are specifically designed for print media.
  专门为印刷媒体设计的字体。

  Fonts that provide advanced typographic features.
  提供高级排版功能的字体。

- 16.

  Why are sans-serif fonts generally considered easier to read on screens than serif fonts?
  为什么无衬线字体通常被认为比衬线字体更容易在屏幕上阅读？

  Because they have simple and clean lines.
  因为它们线条简洁干净。

  Correct! 正确！

  Because they are primarily used for decorative purposes.
  因为它们主要用于装饰。

  Because they were specifically designed for print media.
  因为它们是专门为印刷媒体设计的。

  Because they have small lines at the end of characters.
  因为它们在字符末尾有短线。

- 17.

  How do you specify multiple font families in the `font-family` property in CSS?
  如何在 CSS 的 `font-family` 属性中指定多个字体族？

  By enclosing them in curly braces and listing the preferred font first.
  通过用卷括并优先列出偏好字体。

  By separating them with commas and listing the preferred font first.
  用逗号分隔，并先列出偏好字体。

  Correct! 正确！

  By separating them with commas and listing the preferred font last.
  通过用逗号分隔，并将偏好字体列在最后。

  By separating them with spaces and listing the preferred font last.
  通过用空格分隔，最后列出偏好字体。

- 18.

  In the `@font-face` rule, which property specifies where the font file is located?
  在 `@font 字规则`中，哪个属性指定了字体文件的位置？

  `font-size`

  `url`

  `font-family`

  `src`

  Correct! 正确！

- 19.

  Which of the following is a good practice when using fonts in web design?
  在网页设计中使用字体时，以下哪一项是好的做法？

  Using decorative fonts for both headings and body text.
  标题和正文均使用装饰性字体。

  Always using at least eight different font families throughout the website.
  网站始终使用至少八种不同的字体家族。

  Avoiding fallback fonts whenever possible.
  尽量避免使用备用字体。

  Using no more than two or three font families to ensure visual consistency.
  字体家族不超过两到三个，以确保视觉一致性。

  Correct! 正确！

- 20.

  What is tracking in the context of typography?
  在排版的语境下，什么是追踪？

  The parts of lowercase letters that extend below the baseline.
  小写字母中延伸至基线以下的部分。

  How space is adjusted between all characters in a block of text.
  在文本块中所有字符之间的间距如何调整。

  Correct! 正确！

  The average height of lowercase letters, excluding ascenders and descenders.
  小写字母的平均高度，不包括升字和降字。

  How space is adjusted between all lines of text in a block of text.
  在一个文本块中，所有行之间的间距如何调整。

You have 19 out of 20 questions correct.
你20题中有19题答对了。