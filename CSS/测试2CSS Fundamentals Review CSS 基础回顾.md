# 测试2CSS Fundamentals Review CSS 基础回顾

# 一、回顾

## CSS Basics CSS 基础

- **What is CSS?**: Cascading Style Sheets (CSS) is a markup language used to apply styles to HTML elements. CSS is used for colors, background images, layouts and more.
  **什么是 CSS？**：层叠样式表（CSS）是一种用于为 HTML 元素应用样式的标记语言。CSS 用于颜色、背景图像、布局等。
- **Basic Anatomy of a CSS Rule**: A CSS rule is made up of two main parts: a selector and a declaration block. A selector is a pattern used in CSS to identify and target specific HTML elements for styling. A declaration block applies a set of styles for a given selector or selectors.
  **CSS 规则的基本结构** ：CSS 规则由两个主要部分组成：选择器和声明块。选择器是 CSS 中用于识别和定位特定 HTML 元素以进行样式设计的模式。声明块为给定的选择器应用一组样式。

Here is the general syntax of a CSS rule:
以下是 CSS 规则的一般语法：

```css
selector {
    property: value;
}
```

- **`meta name="viewport"` Element**: This `meta` element gives the browser instructions on how to control the page's dimensions and scaling on different devices, particularly on mobile phones and tablets.
  **`meta name=“viewport”` 元素** ：**该`元`元素向浏览器提供了如何在不同设备上控制页面尺寸和缩放的指令，特别是在手机和平板上。**
- **Default Browser Styles**: Each HTML element will have default browser styles applied to them. This usually includes items like default margins and paddings.
  **默认浏览器样式** ：**每个 HTML 元素都会被应用默认浏览器样式**。这通常包括默认边距和填充等项目。

## Inline, Internal, and External CSS 内联、内部和外部 CSS

- **Inline CSS**: These styles are written directly within an HTML element using the `style` attribute. Most of the time you will not be using inline CSS due to separation of concerns.
  **内联 CSS**：这些样式直接通过 `style` 属性在 HTML 元素中编写。大多数情况下，由于关注点分离，你不会使用内联 CSS。

Here is an example of inline CSS:
这里是一个内联 CSS 的示例：

```html
<p style="color: red;">This is a red paragraph.</p>
```

- **Internal CSS**: These styles are written within the `<style>` tags inside the `head` section of an HTML document. This can be useful for creating short code examples, but usually you will not need be using internal CSS.
  **内部 CSS**：这些样式写在 HTML 文档`标题`部分的 `<style>` 标签中。这对创建短代码示例很有用，但通常你不需要使用内部 CSS。
- **External CSS**: These styles are written in a separate CSS file and linked to the HTML document using the `link` element in the `head` section. For most projects, you will use an external CSS file over internal or inline CSS.
  **外部 CSS**：这些样式写入独立的 CSS 文件，并通过`头`部的`链接`元素与 HTML 文档链接。对于大多数项目，你会使用外部 CSS 文件，而不是内部或内联 CSS。

## Working With the `width` and `height` Properties 处理`宽度`和`高度`属性

- **`width` Property**: This property specifies the width of an element. If you do not specify a width, then the default is set to `auto`. This lets the browser determine the element's width based on its content, parent, and display type.
  **`宽度`性质** ：该性质指定元素的宽度。如果你没有指定宽度，那么默认设置为`自动auto `。这使得浏览器可以根据元素内容、父元素和显示类型来确定元素的宽度。
- **`min-width` Property**: This property specifies the minimum width for an element.
  **`最小宽度`性质** ：该性质指定元素的最小宽度。
- **`max-width` Property**: This property specifies the maximum width for an element.
  **`最大宽度`性质** ：该性质指定元素的最大宽度。
- **`height` Property**: This property specifies the height of an element. Similarly, the height is `auto` by default, which means it will adjust to the content inside.
  **`height` 属性** ：该属性指定元素的高度。同样，高度默认是`自动`的，这意味着它会根据内部内容调整。
- **`min-height` Property**: This property specifies the minimum height for an element.
  **`最小高度`性质** ：该性质指定元素的最小高度。
- **`max-height` Property**: This property specifies the maximum height for an element.
  **`最大高度`性质** ：该性质指定元素的最大高度。

## Different Types of CSS Combinators 不同类型的 CSS 组合器

- **Descendant Combinator**: This combinator is used to target elements that are descendants of a specified parent element. The following example will target all `li` items inside `ul` elements.
  **后裔组合子** ：**该组合子用于定位指定父元素的后代元素。以下示例将针对 `ul` 元素内的所有 `li` 项目。**

```html
<ul>
    <li>Example item one</li>
    <li>Example item two</li>
    <li>Example item three</li>
</ul>
ul li {
    background-color: yellow;
}
```

- **Child Combinator (`>`)**: This combinator is used to select elements that are direct children of a specified parent element. The following example will target all `p` elements that are direct children of the `container` class.
  **子组合器（`>`）：** **该组合器用于选择指定父元素的直接子元素。以下示例将`针对所有容器``类的`直接子元素。**

```html
<div class="container">
  <p>This will get styled.</p>

  <div>
    <p>This will not get styled.</p>
  </div>
</div>
.container > p {
  background-color: black;
  color: white;
}
```

- **Next-sibling Combinator (`+`)**: This combinator selects an element that immediately follows a specified sibling element. The following example will select the paragraph element that immediately follows the `h2` element.
  **下一个兄弟组合子（`+`）：** **该组合子选择紧接指定兄弟元素之后的元素。以下示例将选择紧接 `h2` 元素后的段落元素。**

```html
<h2>I am a sub heading</h2>

<p>This paragraph element will get a red background.</p>
h2 + p {
  background-color: red;
}
```

- **Subsequent-sibling Combinator (`~`)**: This combinator selects all siblings of a specified element that come after it. The following example will style only the second paragraph element because it is the only one that is a sibling of the `ul` element and shares the same parent.
  **后续兄弟组合子（`~`）：** **该组合子选择指定元素之后的所有兄弟姐妹。以下示例只对第二段元素进行样式，因为它是唯一与 `ul` 元素同为兄弟且共享同一父元素的元素。**

```html
<div class="container">
  <p>This will not get styled.</p>
  <ul>
    <li>Example item one</li>
    <li>Example item two</li>
    <li>Example item three</li>
  </ul>
  <p>This will get styled.</p>
</div>
<p>This will not get styled.</p>
ul ~ p {
  background-color: green;
}
```

## Inline, Block, and Inline-Block Level Elements 直联、区间和内联区间电平元素

- **Inline Level Elements**: Inline elements only take up as much width as they need and do not start on a new line. These elements flow within the content, allowing text and other inline elements to appear alongside them. Common inline elements are `span`, `anchor`, and `img` elements.
  **内联关卡元素** ：内联元素只占用所需的宽度，且不会从新线开始。这些元素在内容中流动，使文本和其他内联元素能够与之并存。常见的内联元素有`跨度 `、` 锚点`和`中矩`单元。
- **Block Level Elements**: Block-level elements start on a new line and take up the full width available to them by default, stretching across the width of their container. Some common block-level elements are `div`, `paragraph`, and `section` elements.
  **区块级元素** ：区块级元素从新一行开始，默认占据其可用的全部宽度，横跨其容器的宽度。一些常见的块级元素包括 `div`、` 段落`和 `section` 元素。
- **Inline-Block Level Elements**: You can set an element to `inline-block` by using the `display` property. These elements behave like inline elements but can have a `width` and `height` set like block-level elements.
  **内联块层级元素** ：你可以使用`显示`属性将元素设置为内`联块 `。这些元素的行为类似于内联元素，但`宽度和``高度`可以像块级元素一样设置。

## Margin and Padding 边距与填充

- **`margin` Property**: This property is used to apply space outside the element, between the element's border and the surrounding elements.
  **`边距`属性** ：该属性用于在元素边界与周围元素之间应用空间。
- **`padding` Property**: This property is used to apply space inside the element, between the content and its border.
  **`填充`属性** ：该属性用于在元素内部，内容与边界之间应用空间。
- **`margin` Shorthand**: You can specify 1–4 values to set the margin sides. One value applies to all four sides; two values set `top` and `bottom`, then `right` and `left`; three values set `top`, horizontal (`right` and `left`), then `bottom`; four values set `top`, `right`, `bottom`, `left`.
  **`边距`速记** ：你可以指定 1 到 4 个值来设置边距。四个面都有一个数值;两个值分别设置`在上下 ``，然后`是`左右 `;`` 三个值分别设置`在顶部 `、水平（` 左右 ``）和``底部 `;四个值分别设置`在上 `、` 右 `、` 下 `、` 左 `。
- **`padding` Shorthand**: You can specify 1–4 values to set the padding sides. One value applies to all four sides; two values set `top` and `bottom`, then `right` and `left`; three values set `top`, horizontal (`right` and `left`), then `bottom`; four values set `top`, `right`, `bottom`, `left`.
  **`填充`简写** ：你可以指定 1 到 4 个值来设置填充边。四个面都有一个数值;两个值分别设置`在上下 ``，然后`是`左右 `;`` 三个值分别设置`在顶部 `、水平（` 左右 ``）和``底部 `;四个值分别设置`在上 `、` 右 `、` 下 `、` 左 `。

## CSS Specificity CSS 特异性

- **Inline CSS Specificity**: Inline CSS has the highest specificity because it is applied directly to the element. It overrides any internal or external CSS. The specificity value for inline styles is (1, 0, 0, 0).
  **内联 CSS 专一**性：内联 CSS 具有最高的专一性，因为它直接应用于元素。它覆盖任何内部或外部的 CSS。内联样式的特殊性值为 （1， 0， 0， 0）。
- **Internal CSS Specificity**: Internal CSS is defined within a `style` element in the `head` section of the HTML document. It has lower specificity than inline styles but can override external styles.
  **内部 CSS 专一**性：内部 CSS 定义在 HTML 文档`的标题`部分的`样式`元素中。它的特异性低于内联样式，但可以覆盖外部样式。
- **External CSS Specificity**: External CSS is linked via a `link` element in the `head` section and is written in separate `.css` files. It has the lowest specificity but provides the best maintainability for larger projects.
  **外部 CSS 专一**性：外部 CSS 通过`标题`部分的`链接`元素链接，并写入独立`的 .css` 文件。它专一性最低，但为大型项目提供了最佳的可维护性。
- **Universal Selector (`\*`)**: a special type of CSS selector that matches any element in the document. It is often used to apply a style to all elements on the page, which can be useful for resetting or normalizing styles across different browsers. The universal selector has the lowest specificity value of any selector. It contributes 0 to all parts of the specificity value (0, 0, 0, 0).
  **通用选择器（`\*`）：** 一种特殊类型的 CSS 选择器，可以匹配文档中的任何元素。它通常用于对页面上的所有元素应用样式，这对于在不同浏览器间重置或规范化样式非常有用。通用选择器具有所有选择器中最低的特异性值。它对特异性值的所有部分（0， 0， 0， 0）贡献为 0。
- **Type Selectors**: These selectors target elements based on their tag name. Type selectors have a relatively low specificity compared to other selectors. The specificity value for a type selector is (0, 0, 0, 1).
  **类型选择器** ：这些选择器根据标签名称定位元素。类型选择器的特异性相对较低。类型选择器的特异性值为 （0， 0， 0， 1）。
- **Class Selectors**: These selectors are defined by a period (`.`) followed by the class name. The specificity value for a class selector is (0, 0, 1, 0). This means that class selectors can override type selectors, but they can be overridden by ID selectors and inline styles.
  **类别选择器** ：这些选择器由句号（`.`）和类别名称定义。类选择器的特异性值为 （0， 0， 1， 0）。这意味着类别选择器可以覆盖类型选择器，但它们也可以被 ID 选择器和内联样式覆盖。
- **ID Selectors**: ID selectors are defined by a hash symbol (`#`) followed by the ID name. ID selectors have a very high specificity, higher than type selectors and class selectors, but lower than inline styles. The specificity value for an ID selector is (0, 1, 0, 0).
  **ID 选择器** ：ID 选择器由哈希符号（`#`）和 ID 名称定义。ID 选择器的特异性非常高，高于类型选择器和类别选择器，但低于内联样式。ID 选择器的特异性值为 （0， 1， 0， 0）。
- **`!important` keyword**: used to give a style rule the highest priority, allowing it to override any other declarations for a property. When used, it forces the browser to apply the specified style, regardless of the specificity of other selectors. You should be cautious when using `!important` because it can make your CSS harder to maintain and debug.
  **`！重要`关键词** ：用于赋予样式规则最高优先级，使其能够覆盖属性的其他声明。使用时，它会强制浏览器应用指定的样式，无论其他选择器的具体性如何。使用 `！important` 时要小心，因为它会让你的 CSS 维护和调试变得更难。
- **Cascade Algorithm**: An algorithm used to decide which CSS rules to apply when there are multiple styles targeting the same element. It ensures that the most appropriate styles are used, based on a set of well-defined rules.
  **级联算法** ：用于决定在针对同一元素的多个样式时应用哪些 CSS 规则的算法。它确保使用最合适的风格，基于一套明确定义的规则。
- **CSS Inheritance**: The process by which styles are passed down from parent elements to their children. Inheritance allows you to define styles at a higher level in the document tree and have them apply to multiple elements without explicitly specifying them for each element.
  **CSS 继承** ：样式从父元素传递给子元素的过程。继承允许你在文档树更高级层面定义样式，并让样式应用到多个元素，而无需为每个元素具体指定样式。

# 二、评测

# CSS Fundamentals Quiz CSS 基础测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What are the main parts of a CSS rule?
  CSS 规则的主要部分有哪些？

  Selectors and declaration blocks
  选择器和声明块

  Correct! 正确！

  Elements and attributes 元素与属性

  Scripts and values 文字与数值

  Style and sheets 样式与表格

- 2.

  Which of the following is the correct syntax for a CSS rule?
  以下哪一种是 CSS 规则的正确语法？

  

  `body {  font-family; Arial: } `

  

  `body {  font-family: Arial; } `

  Correct! 正确！

  

  `body [  font-family: Arial; ] `

  

  `font-family {  body: Arial; } `

- 3.

  What are default browser styles?
  默认的浏览器样式有哪些？

  They are mandatory styles that you must use for specific HTML elements.
  它们是你必须为特定 HTML 元素使用必备样式。

  The CSS rules that browsers apply automatically.
  浏览器会自动应用的 CSS 规则。

  Correct! 正确！

  HTML elements that have the same styling properties regardless of the browser.
  HTML 元素无论浏览器如何都具有相同的样式属性。

  They are the color themes for the various browsers.
  它们是各种浏览器的颜色主题。

- 4.

  What is the default value for the `width` property?
  `宽度`属性的默认值是多少？

  `0`

  `auto`

  Correct! 正确！

  `none`

  `100%`

- 5.

  What does the `min-height` property specify?
  `最小高度`性质具体规定了什么？

  The height for an element.
  元素的高度。

  The minimum height for an element.
  元素的最低高度。

  Correct! 正确！

  The maximum height for an element.
  元素的最大高度。

  The starting height for an element.
  元素的起始高度。

- 6.

  Which of the following is TRUE about the universal selector `*`?
  关于通用选择器 `*`，以下哪一项是正确的？

  It has the highest specificity because it can style all the elements on a page.
  它最具体，因为它可以为页面上的所有元素做样式。

  It has the lowest specificity value of any selector.
  它是所有选择器中特异性值最低的。

  Correct! 正确！

  It contributes 1 to all parts of the specificity value.
  它对特异性值的所有部分贡献1。

  It cannot reset styles across different browsers.
  它不能在不同浏览器间重置样式。

- 7.

  Which selector correctly targets `li` elements for an ordered list?
  哪个选择器能正确定位有序列表的 `li` 元素？

  `ol + li {}`

  `ol li {}`

  Correct! 正确！

  `li {}`

  `ul li {}`

- 8.

  Which selector targets the paragraph elements of a `div` element?
  哪个选择器针对 `div` 元素的段落元素？

  `div p {}`

  Correct! 正确！

  `p, div {}`

  `p div {}`

  `div, p {}`

- 9.

  Where does the `margin` apply styling properties?
  `边距`在哪里应用样式属性？

  The space outside the element.
  元素之外的空间。

  Correct! 正确！

  The space inside element.
  内部空间元素。

  Between the content and the border.
  内容和边界之间。

  On the border of the element.
  在元素的边界上。

- 10.

  Where does the `padding` property apply styling?
  `填充`属性在哪里应用样式？

  On the border of the element.
  在元素的边界上。

  Between the elements border and the surrounding elements.
  位于元素边界与周围元素之间。

  The space inside the element.
  元素内部的空间。

  Correct! 正确！

  The space outside the element.
  元素之外的空间。

- 11.

  Which statement is FALSE about block-level elements?
  关于区块级元素，哪个说法是错误的？

  Block-level elements start on a new line and take up the full width of their container.
  区块级元素从新线开始，占据整个容器宽度。

  Common block level elements include `div`, `paragraph`, and `section`.
  常见的块级元素包括 `div`、` 段落`和 `section`。

  They cannot take up the full width available as they are blocked from doing so.
  它们无法占据可用的全部宽度，因为被阻挡。

  Correct! 正确！

  They can stretch to fit the width of their container.
  它们可以拉伸成适合容器宽度的容器。

- 12.

  Which statement is FALSE when using the `inline-block` value?
  使用`内联块`值时，哪个语句是 FALSE？

  Elements retain inline flow but allow setting `width` and `height`.
  元素保持内联流畅，同时允许设置`宽度`和`高度 `。

  They can have `width` and `height` properties.
  它们可以有`宽度`和`高度`属性。

  They do not share properties with inline or block level elements.
  它们不与内联或块级元素共享属性。

  Correct! 正确！

  `inline-block` elements behave like inline elements.
  `内联块`元素的行为类似于内联元素。

- 13.

  Which is TRUE about the `!important` keyword?
  关于`重要`关键词，哪一个是真的？

  They make CSS rules easier to maintain.
  它们让 CSS 规则更易维护。

  They override the specificity of other selectors.
  它们覆盖了其他选择者的具体性。

  Correct! 正确！

  They are used to make comments for an important CSS property.
  它们用于为重要的 CSS 属性进行注释。

  They make sure a CSS property has the correct syntax.
  他们确保 CSS 属性的语法正确。

- 14.

  What character precedes a class selector name?
  哪个角色在职业选择器名称前？

  `.`

  Correct! 正确！

  `*`

  `#`

  `$`

- 15.

  Which is FALSE about inline level elements?
  关于内联关卡元素，哪一个是错误的？

  They take up only as much space as they need.
  它们只占用所需的空间。

  They always start on a new line.
  他们总是从新线开始。

  Correct! 正确！

  They do not start on a new line.
  它们不会从新线开始。

  Common inline elements include `span` and `img`.
  常见的内联元素包括`跨度`和`中矩。`

- 16.

  Where are internal CSS styles accessed?
  内部 CSS 样式在哪里被访问？

  They are stored inside the `body` element when there is only one web page to style.
  当只有一个网页需要样式时，它们会存储在`正体`中。

  They are written within the `style` section within the `head` element.
  它们写在`头`部元素的`样式`部分。

  Correct! 正确！

  They are styles that are important to the project, so are not shared externally.
  这些风格对项目很重要，所以不会对外共享。

  Since they form the core styling of the project, they are saved in the `styles.css` file so other web pages can access them.
  由于它们构成了项目的核心样式，因此保存在 `styles.css` 文件中，方便其他网页访问。

- 17.

  What is the order for applying the `padding` property when using the shorthand syntax?
  使用简写语法时，应用`填充`属性的顺序是什么？

  `left`, `right`, `top`, `bottom`
  `左 `，` 右 `，` 上 `，` 下`

  `right`, `top`, `left`, `bottom`
  `右 `、` 上 `、` 左 `、` 下`

  `top`, `bottom`, `left`, `right`
  `上 `、` 下 `、` 左 `、` 右`

  `top`, `right`, `bottom`, `left`
  `上 `、` 右 `、` 下 `、` 左`

  Correct! 正确！

- 18.

  What is the order for applying the `margin` property when using the shorthand syntax?
  使用简写语法时，应用`边距`属性的顺序是什么？

  `top`, `right`, `bottom`, `left`
  `上 `、` 右 `、` 下 `、` 左`

  Correct! 正确！

  `left`, `right`, `top`, `bottom`
  `左 `，` 右 `，` 上 `，` 下`

  `right`, `top`, `left`, `bottom`
  `右 `、` 上 `、` 左 `、` 下`

  `top`, `bottom`, `left`, `right`
  `上 `、` 下 `、` 左 `、` 右`

- 19.

  What are inline CSS styles used for?
  内联 CSS 样式是用来做什么的？

  They are used to style elements only when they all appear on the same line of the browser viewport.
  它们仅用于当所有元素都出现在浏览器视口的同一行时。

  They are used to resolve the issue with separation of concerns.
  它们用于解决利益分离的问题。

  They are used to style inline elements only.
  它们仅用于内嵌元素的样式。

  They are used to directly style within the element, instead of using internal or external CSS.
  它们用于直接在元素内部样式样式，而不是使用内部或外部的 CSS。

  Correct! 正确！

- 20.

  What symbol precedes the ID selector?
  ID 选择器前面是哪个符号？

  `#`

  Correct! 正确！

  `*`

  `.`

  `$`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。