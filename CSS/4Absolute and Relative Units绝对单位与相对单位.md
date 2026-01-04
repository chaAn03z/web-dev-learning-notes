# 4Absolute and Relative Units绝对单位与相对单位

## 一、使用绝对相对单位

### 1、CSS 中什么是绝对单位，什么时候应该使用它们？

As you design your pages, you will work with different properties like widths, heights, padding, margins, and more. When you define these properties, you will need to specify the length units of measurement you want to use.
**在设计页面时，你会处理不同的属性，比如宽度、高度、填充、边距等**。

定义这些属性时，你需要指定你想使用的长度单位。

There are two types of units you can use to define these properties: relative units and absolute units. In this lesson, we will just focus on absolute units.
**你可以用两种单位来定义这些属性：相对单位和绝对单位**。本课我们只专注于绝对单位。

Absolute length units are of fixed length and are not relative to anything else. Relative means that the length is relative to something else, like the size of the screen or the size of the parent element. We will talk more about relative units in the next few lessons.
**绝对长度单位是固定长度的，且不相对于其他任何单位**。

**相对意味着长度相对于其他因素，比如屏幕大小或父元素大小**。我们会在接下来的几节课中详细讨论相对单位。

The most common absolute unit is the pixel (px). Pixels are a fixed-size unit of measurement in CSS, providing precise control over dimensions. This means that 1px is always equal to 1/96th of an inch.
**最常见的绝对单位是像素（px）**。

**像素是 CSS 中的固定尺寸计量单位，提供对尺寸的精确控制。这意味着 1px 总是等于 1/96 英寸**。

It is important to note that while 1px is standardized as 1/96th of an inch for the purposes of CSS layout, the actual physical size of a pixel may differ depending on the display.
**需要注意的是，虽然 1px 在 CSS 布局中标准化为 1/96 英寸，但像素的实际物理尺寸可能因显示器不同而异**。

Let's take a look at an example of using pixels to set the width and height for a box:
让我们来看一个用像素来设置盒子宽度和高度的例子：

```CSS
<link rel="stylesheet" href="styles.css" />
<div class="box"></div>

.box {
  width: 100px;
  height: 100px;
  background-color: red;
}
```

In this example, we have a red box with a width and height set to 100px. The dimensions for this box will stay the same regardless of changes pertaining to the screen size.
在这个例子中，我们有一个红色框，宽度和高度都设置为 100px。无论屏幕尺寸如何变化，这个盒子的尺寸都不会变。

So, if you are on a device with a small screen, the box will still be 100px wide. If you are on a large desktop screen, the box will still be 100px wide.
**所以，如果你用的是小屏幕的设备，盒子宽度仍然是 100 像素** 。

**如果你在大屏幕上，盒子宽度仍然是 100 像素** 。

So, when should you use absolute units like pixels? Well, it depends on the situation. But generally you will use pixels where you need precise control over element dimensions, spacing, and layout. Sometimes you might use pixels for margins, padding, and borders.
**那么，什么时候应该使用像像素这样的绝对单位呢？这要看具体情况**。

但**通常你会用像素来精确控制元素尺寸、间距和布局**。

**有时你可能会用像素来画边距、填充和边框**。

Here is an example of using pixels to set the margin for two boxes:
这里有一个用像素来设置两个方框边距的示例：

```CSS
.box {
  width: 100px;
  height: 100px;
  background-color: red;
  margin: 10px;//
}
```

Remember that margin is the space outside of the box. So, in this example, the box will have a margin of 10px on all sides.
记住，**margin余距是盒子外的空间**。在这个例子中，**盒子的四边边距将为 10px**。

Other types of absolute units include the following:
其他类型的绝对单位包括以下几种：

- The in (inches) unit, which is equal to 96px
  **in：英寸单位，等于 96px**
- The cm (centimeters) unit, which is equal to 25.2/64 of an inch
  **cm:厘米（ 厘米）单位，等于 25.2/64 英寸**
- The mm (millimeters) unit, which is equal to 1/10th of a centimeter
  **mm:毫米（ 毫米）单位，等于 1/10 厘米**
- The q (quarter-millimeters) unit, which is equal to 1/40th of a centimeter
  **q:q（四分之一毫米）单位，等于 1/40 厘米**
- The pc (picas) unit, which is equal to 1/6th of an inch
  **pc:（picas）单元，等于 1/6 英寸**
- The pt (points) unit, which is equal to 1/72th of an inch
  **pt（点）单位，等于 1/72 英寸**

Most of these units will be used for print and not for screens.
**这些units大多用于印刷，而非屏幕。**

While the most common unit you will use is pixels, it is important to know that the other absolute units exist.
**虽然你最常用的单位是像素，但重要的是要知道其他绝对单位的存在**。

### 2、CSS 中的百分比Percentages是什么，什么时候应该使用？

Percentages in CSS are relative units that allow you to define sizes, dimensions, and other properties as a proportion of their parent element. When you use a percentage value, you're essentially saying, "Make this X% of its container."
CSS 中的百分比是相对单位，允许你定义大小、尺寸和其他属性，作为它们的父元素的比例。当你使用百分比值时，实际上是在说，“把这个容器的 X%做成”。

For example, if you set width: 50% on an element, it will occupy half the width of its parent container. This makes percentages incredibly useful for creating responsive designs that adapt to different screen sizes.
**例如，如果你在某个元素上设置宽度：50%， 它会占据父容器宽度的一半**。

这使得百分比对于创建响应式设计、适应不同屏幕尺寸极为有用。

```CSS
.container {
  width: 400px;
  height: 200px;
  background-color: lightgray;
}

.box {
  width: 50%;
  height: 100%;
  background-color: red;
}
```

Percentages are ideal for creating fluid layouts that adjust to various screen sizes. For instance, setting a container to width: 80% ensures it takes up 80% of its parent's width, regardless of the device.
**百分比是创建能够根据不同屏幕尺寸调整的流畅布局的理想选择**。

例如，将容器设置为宽度：80% 确保它占用父设备宽度的 80%，无论设备如何。

```
<link rel="stylesheet" href="styles.css" />
<div class="parent">
  <div class="child"></div>
</div>

.parent {
  width: 100%;
  height: 300px;
  background-color: lightblue;
}

.child {
  width: 80%;
  height: 100%;
  background-color: red;
}
```

Using percentages for flexible images is another common practice. By applying max-width: 100% to images, you allow them to scale down on smaller screens while maintaining their aspect ratio.
**对于灵活图片使用百分比是另一种常见做法**。

**通过对图像应用最大宽度：100%， 你可以让它们在较小的屏幕上缩小比例，同时保持其宽高比**。

```
img {
  max-width: 100%;
  height: auto;
}
```

While less common, percentages can also be used for font sizes to create scalable typography. For example, font-size: 120% would make the text 20% larger than its parent's font size.
**虽然较少见，但也可用于字体大小，以创建可扩展的排版**。

例如， 字体大小：120% 会使文本比其父字体大小大 20%。

```
.text-container {
  font-size: 16px;
}

.text {
  font-size: 120%;
}
```

Percentages can be particularly handy for vertical centering. Here's an example of how you might use percentages with the transform property to center an element vertically.
**百分比对于垂直居中尤其有用**。

这里有一个例子，说明你可以利用变换transform属性来垂直居中元素。

This example positions the element 50% from the top of its container, then uses transform to move it back up by half its own height, effectively centering it vertically.
**这个例子将元素从容器顶部 50%的位置放置，然后用变换将其往上移动到其高度的一半，从而有效地将其垂直居中**。

```
.centered {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 300px;
  height: 300px;
  background-color: red;
}
```

You will learn more about how absolute positioning and the transform properties work in more detail in future lessons.
你将在未来的课程中更详细地学习绝对定位和变换属性的工作原理。

Remember, percentages are always relative to something. For horizontal properties like width, they're relative to the parent's width. For vertical properties like height, they're usually relative to the parent's height (if specified).
**记住，百分比总是相对于某物。**

**对于水平属性，比如宽度 ，它们是相对于父属性的宽度**。

**对于垂直属性，比如高度 ，它们通常是相对于父属性的高度**（如果有指定的话）。

However, be cautious when nesting elements with percentage-based dimensions, as this can lead to unexpected results. Also, keep in mind that percentage-based heights can be tricky if the parent doesn't have a defined height.
**不过，在将基于百分比的元素嵌套时要小心，因为这可能导致意想不到的结果**。

**另外，如果父元素没有明确的高度，基于百分比的高度可能会比较棘手**。

In summary, percentages in CSS are powerful tools for creating flexible, responsive designs. Use them when you want elements to scale proportionally to their containers or when you need layouts that adapt seamlessly to different screen sizes.
总之，CSS 中的百分比是创建灵活响应设计的强大工具。当你希望元素与容器成比例缩放，或需要无缝适应不同屏幕尺寸的布局时，可以使用百分比。

### 3、CSS 中什么是 EMS 和 REMS，什么时候应该使用它们？

In the previous lesson, we learned about absolute length units like pixels. While absolute units can be helpful in certain situations, there will be times when you want to use relative units.
在上一节课中，我们学到了像像素这样的绝对长度单位。虽然绝对单位在某些情况下很有用，但有时你会想用相对单位。

In this lesson, we will learn about two relative units: ems and rems.
**在本课中，我们将学习两个相对单位：ems 和 rems。**

#### ①EMS

em units are relative to the font size of the element. If you are using ems for the font-size property, **the size of the text will be relative to the font size of the parent element**.
**EM 单位相对于元素的字体大小表示。**

**如果你用 ems 来实现字体大小属性，文本大小会相对于父元素的字体大小。**

To better understand how this works, let's take a look at an example:
为了更好地理解这个原理，我们来看一个例子：

```CSS
<link rel="stylesheet" href="styles.css" />
<p class="para">I am a paragraph element</p>

<div class="blue-box"></div>

.para {
  font-size: 20px;
  margin-bottom: 1.5em;
  border: 2px solid red;
}

.blue-box {
  background-color: blue;
  color: white;
  padding: 10px;
  width: 100px;
  height: 100px;
}
```

For the HTML, we have a paragraph and a div element. The paragraph element has a class of para, and the div element has a class of blue-box.
对于 HTML 来说，我们有一个段落和一个 div 元素。段落元素有一个 para 的类，div 元素有一个 blue-box 的类。

For the para class, we set the font-size to 20px and the margin-bottom to 1.5em. This means that the margin will be 1.5 times the font size of the paragraph element. 1.5em results in 30 pixels of margin at the bottom of the paragraph. We have also set a border of 2px solid red so you can see the margins better.
对于 para 类，**我们把字体大小设为 20px**，边距底部设为 1.5em。

这意味着**边距将是段落元素字体大小的 1.5 倍。1.5em 会导致段落底部有 30 像素的边距**。我们还设置了 2px 实心红色边框 ，这样你能更好地看到边界。

For the blue-box class, we set the background color to blue, the text color to white, and the padding to 10px on all four sides.
对于蓝盒类，我们把背景色设为蓝色 ，文本颜色为白色 ，填充在四边都设置为 10px。

From the example, there'll be a clear space between the bottom of the paragraph element and the blue box.
从示例来看，段落元素底部和蓝色框之间会有空隙。

So what happens if we remove the font-size property from the para class?
那么如果我们从 para 类中移除 font-size 属性，会发生什么？

Well, the bottom margin will be relative to the font size of the parent element. In this case, the parent element is the body element, which has a default font size of 16px.
**底部边距相对于父元素的字体大小表示。**

**在这种情况下，父元素是正体body元素，其默认字体大小为 16px。**

Good use cases for ems would be when you are working with modular components like buttons or cards. By using em units, you can ensure that all aspects of the component (such as padding, margin, and borders) scale proportionally with the font size, keeping consistent proportions.
**EMS 的好用例是你在处理模块化组件，比如按钮或卡片时。**

**通过使用 em 单元，你可以确保组件的所有方面（如填充、边距和边框）与字体大小成比例缩放，保持比例一致。**

So, up until this point, we have been setting the font size for an element using pixels. But that does present some challenges for users.
所以，到目前为止，我们一直用像素来设置元素的字体大小。但这确实给用户带来了一些挑战。

#### 	②REM

For those with visual impairments, they may increase the font size to make it easier to read. But if you are setting pixels for the font sizes in your web designs, the text will not scale proportionally with the rest of the content.
**对于视力障碍者，他们可能会加大字体大小，以便阅读**。

**但如果你在网页设计中设置了字体大小的像素**，**文本就不会与其他内容成比例地缩放**。

One way to address this issue is to use rem units for typography. A rem unit is relative to the font size of the root element, which is the html element.
**解决这个问题的一种方法是使用 rem 单元进行排版**。

**REM 单元相对于根元素的字体大小表示，根元素是 html 元素。**

By default, the font size of the html element is 16px. If the user increases the font size in their browser settings, the font size of the html element will increase, and all rem units will scale proportionally.
**默认情况下，html 元素的字体大小为 16px。**

**如果用户在浏览器设置中增大字体大小，html 元素的字体大小也会增加，所有 REM 单位也会按比例缩放**。

Here is an example of using the rem unit for the font size instead of pixels:
**这里是一个用 rem 单位表示字体大小的例子，而不是像素**：

```
<link rel="stylesheet" href="styles.css" />
<p>This is regular text.</p>
<p class="para">This text is slightly larger.</p>

.para {
  font-size: 1.2rem;
  margin-bottom: 1.5em;
  border: 2px solid red;
}
```

By setting the font size to 1.2rem, the font size of the paragraph element will be 1.2 times the font size of the root element. If the user hasn't changed the default font size, the font size of the paragraph element will be 19.2px because it is 1.2 times 16px.
将字体大小设置为 1.2rem 后，**段落元素的字体大小将是根元素字体大小的 1.2 倍**。

**如果用户没有更改默认字体大小，段落元素的字体大小将是 19.2px，因为它是 1.2 乘以 16px**。

So when should you use rem units? rem units are preferred over pixels for typography because they scale proportionally with the user's browser settings. This makes your content more accessible to users with visual impairments.
那么，什么时候应该使用 REM 单元呢？

**REM 单位在排版中优于像素，因为它们会根据用户浏览器设置的比例调整**。**这使得你的内容对视障用户更易接触**。

`rem` units can also help maintain consistent spacing and layout across different elements.
**`REM` 单元还能帮助保持不同元素间的间距和布局一致**。

### 4、什么是 VH 和 VW 单元，什么时候应该使用它们？

In CSS, vh and vw are viewport-relative units that allow you to size elements based on the dimensions of the browser window. These units are particularly useful for creating responsive designs that adapt to different screen sizes.
**在 CSS 中，vh 和 vw 是视口相对单元，允许你根据浏览器窗口的尺寸为元素大小**。

这些单元特别适合创建响应式设计，适应不同屏幕尺寸。

vh stands for "viewport height," and 1vh is equal to 1% of the viewport's height.
**vh 代表“视窗高度viewport height”**，**1VH 等于视窗高度的 1%**。

Similarly, vw stands for "viewport width," and 1vw is equal to 1% of the viewport's width.
**同样，vw 代表“视口宽度viewport width”，1vw 等于视口宽度的 1%。**

This means that if you set an element's height to 100vh, it will occupy the full height of the viewport, regardless of the actual pixel dimensions of the device.
**！！这意味着如果你把某个元素的高度设置为 100vh，它会占据视口的全部高度，无论设备的实际像素尺寸如何！！**

These units are especially handy when you want to create full-screen layouts or elements that maintain a specific proportion of the screen.
**这些单元在你想创建全屏布局或保持特定屏幕比例的元素时尤其有用**。

For example, you might want to use them to create a hero section that always fills the entire screen (to interact with the example, you will need to enable the interactive editor).
**例如，你可能想用它们创建一个总是占据整个屏幕的英雄部分**（要与示例互动，你需要启用交互式编辑器）。

```CSS
<link rel="stylesheet" href="styles.css" />

<section class="hero">
  <h1>100vh / 100vw Example</h1>
  <p>This section fills the entire browser window.</p>
</section>


body {
  margin: 0;
  font-family: sans-serif;
  border: 5px dashed #333;
}

.hero {
  height: 100vh;
  width: 100vw;
  background-color: #add8e6; 
  padding: 2em;
}

.hero h1 {
  font-size: 2em;
  margin-bottom: 0.5em;
}

.hero p {
  font-size: 1em;
}
```

This CSS ensures that the hero section will always be exactly the size of the viewport, regardless of the device's screen size.
该 CSS 确保英雄部分始终与视口大小完全相同，无论设备屏幕大小如何。

vh and vw units can also be used for typography to create responsive text sizes.
**VH 和 VW 单元也可用于排版，以创建响应式文本大小**。

Enable the interactive editor and try adjusting the size of the preview window to see how the text scales with the viewport size:
启用交互式编辑器，尝试调整预览窗口大小，看看文本随视口大小的缩放：

```CSS
<link rel="stylesheet" href="styles.css" />
<h1>Responsive Heading</h1>
<p>The h1 heading scales with the viewport width.</p>

h1 {
  font-size: 5vw;
}
```

This will set the font size of h1 elements to 5% of the viewport width, allowing the text to scale smoothly with the browser window size.
**这样可以将 h1 元素的字体大小设置为视口宽度的 5%**，**使文本能平滑地随浏览器窗口大小缩放**。

One of the advantages of vh and vw units is that they respond to changes in the viewport size in real-time. This means that if a user resizes their browser window, elements sized with these units will adjust accordingly without needing to reload the page. However, it's important to use these units judiciously. Setting font sizes solely with vw units, for example, can lead to text becoming too small on narrow screens or too large on wide screens.
**VH 和 VW 单元的一个优点是它们能实时响应视口大小的变化**。

**这意味着如果用户调整浏览器窗口大小，使用这些单元的元素会相应调整，而无需重新加载页面**。

**然而，谨慎使用这些单元非常重要**。

**例如，仅用 vw 单位设置字体大小可能导致狭窄屏幕下文字过小或宽屏过大**。

Another consideration is that on mobile devices, the viewport height can change when the browser's address bar appears or disappears, which can cause unexpected layout shifts if you're using vh units extensively.
**另一个需要考虑的是，在移动设备上，浏览器地址栏出现或消失时视口高度可能会变化，**

**如果你大量使用 VH units，这可能导致意想不到的布局变化**。

In summary, vh and vw units are powerful tools for creating responsive layouts and elements that adapt to the viewport size. They're particularly useful for full-screen sections, maintaining aspect ratios, and creating smoothly scaling designs. However, they should be used thoughtfully and often in combination with other CSS techniques to ensure the best user experience across all devices.
总之，**vh 和 vw 单元是创建响应式布局和适应视口大小元素的强大工具**。

它们**特别适合全屏区域、保持宽高比以及创建平滑缩放设计**。

然而，它们**应当谨慎使用，并经常与其他 CSS 技术结合使用，以确保所有设备都能获得最佳用户体验**。

### 5、什么是 calc（）函数，它是如何工作的？

With the calc() function, you can perform calculations directly within your stylesheets to determine property values dynamically. This means that you can create flexible and responsive user interfaces by calculating dimensions based on the viewport size or other elements.
**通过 calc（） 函数，你可以直接在样式表中进行计算，动态确定属性值**。

**这意味着你可以根据视口大小或其他元素计算尺寸，创建灵活且响应式的用户界面**。

calc() is a CSS function. You'll learn more about functions when you start learning about JavaScript, but in this lesson, you're going to learn the basics that you need to know to understand how calc() works.
**calc（） 是 CSS 函数。**

当你开始学习 JavaScript 时，你会学到更多关于函数的内容，但在本课中，你将学习理解 calc（） 工作原理所需的基础知识。

A function is a block of code that performs a specific task. Some functions are already defined in CSS, so you can use them directly and pass any necessary values to them to customize how their tasks will be performed.
**函数是执行特定任务的代码块**。**有些函数已经在 CSS 中定义了**，**所以你可以直接使用它们**，**并把必要的值传递给它们**，**从而自定义它们任务的执行方式**。

In the world of programming, when we run the task performed by a function, we say that we "call" the function. The values that we pass into the function are known as arguments.
**在编程世界里，当我们运行函数执行的任务时，我们说我们“call调用”了该函数**function。

**我们传递到函数中的值称为参数arguments**。

Like you can see in the code below, to call a function, you write its name followed by the arguments within parentheses, separated by commas. There shouldn't be a space between the name of the function and the opening parenthesis:
正如下面的代码所示，**调用函数时，你先写入函数名称，后面用括号内的参数，并用逗号分隔**。函数名称与开头括号之间不应有空格：

function(argument1, argument2, argument3)

A function may only need one value to know what to do. In that case, it will only take one argument. That's what happens with the calc() function. It takes one argument because it needs to know what to calculate.
**一个函数可能只需要一个值来知道该做什么。那样的话，只需要一个参数**。这就是 calc（） 函数的原理。它需要一个参数，因为它需要知道该计算什么。

For this, you pass something called an expression as an argument. An expression is a combination of values and operators that produces a result.
为此，**你通过一个叫做表达式的参数来传递**。**表达式是数值和算子的组合，用以产生结果**。

This is how you can call the calc() function. You write the name calc, followed by parentheses, and within the parentheses, you write the expression:
**这就是你可以调用 calc（） 函数的方式**。

**你写上“calc”，后面加括号，括号内写下表达式：**

calc(expression)

The expression is evaluated to calculate the final result. "Evaluated" just means that the values and operators are converted into a single value behind the scenes. The result is assigned to the CSS property where the calculation is being made.
**通过计算表达式来计算最终结果**。

**“评估Evaluated”仅意味着这些数值和作符在幕后被转换成一个统一的数值。结果被赋予正在进行计算的 CSS 属性。**

You can perform calculations on values that represent length, angle, time, percentages, numbers, and colors. You can also combine different units like pixels, percentages, and ems.
**你可以对代表长度、角度、时间、百分比、数字和颜色的数值进行计算。你还可以组合不同的单位，比如像素、百分比和 EMS。**

With numbers, all the values in the expression, also called the operands, must have their corresponding units, like px, em, and percentage (%). Depending on the operator, different operands may have different units.
**对于数字，表达式中的所有值（也称为作数operands）必须有相应的单位**，

**如 px、em 和百分比（%）**。根据操作员的不同，不同的作数可能有不同的单位。

You can use the addition (+), subtraction (-), multiplication (*), and division (/) operators in the expression.
你可以在表达式中使用加法（+）、减法（-）、乘法（※）和除法（/）运算符。

If there are multiple operands and operators, calc() will follow the standard operator precedence rule. You can also add parentheses to establish the order of the operations if needed.
**如果有多个作数和运算符，calc（） 将遵循标准的算符优先规则**。如果需要，你也可以加上括号来确定作顺序。

In the example below, you can see a div with the text Hello, World!.
在下面的示例中，你可以看到带有 “Hello， World！” 的文字的 div。

Using the CSS type selector for selecting the div, you can style it with white text and a dark blue background:
使用 CSS 类型选择器来选择 div，可以用白色文字和深蓝色背景来样式：

```CSS
<link rel="stylesheet" href="styles.css" />
<div>Hello, World!</div>

div {
  color: white;
  background-color: #1b1b32;
  width: calc(50% - 20px);
}
```

**width: calc(50% - 20px);**

What's new here is that the width is calculated dynamically. Notice how we are calling the calc() function and passing an expression as an argument. The expression has two operands with different units and one operator, the subtraction operator.
这里的新意是宽度是动态计算的。注意我们调用 calc（） 函数并传递一个表达式作为参数。该表达式有两个不同单位的作数和一个算符——减法算子。

Percentage is a relative unit. The value (50%) will be determined by the width of the parent container. Then, 20px is subtracted from the value. The result of this expression will determine the width of the div.
**百分比是一个相对单位。50% 的价值将由父容器的宽度决定。然后，从数值中减去 20px。该表达式的结果将决定 div 的宽度。**

The width of the div is approximately half the total width of its container, and if you resize the parent container, the width will be recalculated automatically.
div 的宽度大约是其容器总宽度的一半，如果你调整父容器的大小，宽度会自动重新计算。

That's the key advantage of using calc(). You can determine the value of a CSS property dynamically based on different aspects of the application or viewport.
**这就是使用 calc（） 的关键优势。你可以根据应用程序或视口的不同方面动态确定 CSS 属性的价值。**

The expression can also contain CSS functions and variables if you need to use them in your calculations. You'll learn more about CSS variables in the next lessons.
**表达式也可以包含 CSS 函数和变量**，**如果你需要在计算中使用它们**。**你将在接下来的课程中学到更多关于 CSS 变量的内容**。

Great. Now that you know about the basics of the calc() function, let's cover some of its best practices.
Great.。既然你已经了解了 calc（） 函数的基础知识，接下来我们来介绍一下它的一些最佳实践。

First, you must surround the addition (+) and subtraction (-) operators with whitespace.
**首先，你必须用空白环绕加法（+）和减法（-）运算符。**

For example, the expression below would not be a valid expression because the subtraction operator is immediately before the second operand.
例如，下面的表达式不是一个有效的表达式，因为减法算子紧邻第二个作数。

```css
calc(100% -30px)
```

The subtraction (-) operator must be surrounded by whitespace, like this. Adding the whitespace will create a valid expression.
减法（-）算符必须被空白环绕，就像这样。添加空白whitespace后，表达式会有效。

**+-加减运算符左右要有空格：**

```css
calc(100% - 30px)
```

This is not necessary for the multiplication and division operators but it's highly recommended.
这对乘除算符来说不是必需的，但强烈推荐。

You can also nest calc() function calls if you need to perform calculations and use those results in other calculations.
如果你需要进行计算，也可以嵌套 calc（） 函数调用，并将这些结果用于其他计算。

Also, if you use the value zero to represent length in the expression that you pass into the calc() function, you must include the units. For example, this expression would not be valid:
**另外，如果你在传递到 calc（） 函数的表达式中用值 0 表示长度，你必须包含单位**。

例如，这个表达式不成立：0必须有单位

```css
calc(100% - 0)
```

You would need to add the units, like px.
你需要添加单位，比如 px。

```css
calc(100% - 0px)
```

You should also know that currently, if you use the multiplication or division operators, one of the operands has to be unitless. For the division operator, specifically the right operand has to be unitless. This would not be a valid expression because both operands have units (pixels). One of the operands, either 5 or 50, must be unitless:
**你还应该知道，目前如果使用乘法或除法算子，其中一个作数必须是无单位的**。

对于除法算子，右作数必须是无单位的。这不是一个有效的表达式，因为两个作数都有单位（像素）。其中一个作数，5 或 50，必须是无单位的：

```css
calc(5px * 50px)
```

**乘除的两个数值其中一个要没有单位**

You would need to omit the units in one of them. Both of these alternatives would be valid:
你需要省略其中一个单位。这两种可能性都是有效的：

```css
calc(5 * 50px)
calc(5px * 50)
```

And this is an example with the division operator. This would not be a valid expression since they both have units:
这是一个用除法算子的例子。这不是一个有效的表达式，因为它们都有单位：

```css
calc(50% / 5%)
```

You should remove the unit from the right operand when you have the division operator:
当你有除法算子时，应该把该单元从右作数中移除：

除法时被除数有单位，除数没有单位

```css
calc(50% / 5)
```

The calc() function can be very helpful for you as a web developer. With this function, you can set property values dynamically to create flexible and responsive designs.
calc（） 函数对你作为网页开发者非常有帮助。通过这个函数，你可以动态设置属性值，创建灵活且响应灵敏的设计。

## 二、案例

### 1、Build an Event Flyer Page活动传单页面

![image-20251212145759097](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251212145759097.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Build an Event Flyer Page</title>
  <link href="styles.css" rel="stylesheet"/>
</head>

<body>
  <header>
    <img class="act-image" src="https://cdn.freecodecamp.org/curriculum/labs/event.jpg" alt="My Party Ev Flyer">
    <h1>My Party Flyer</h1>
    <hr>
  </header>
  <main>
    <section>
      <h2>一些活动Some Activities</h2>
      <h3>活动一：趣味小游戏</h3>
      <ol>
        <li>亲子协作挑战</li>
        <p>“两人三足”、“背夹球”等，考验默契与配合。</p>
        <li>童趣手工角</li>
        <p>提供环保材料，孩子们可自由创作小手工</p>
        <li>轻松小竞赛</li>
        <p>套圈、投沙包等经典游戏，唤醒童年回忆。</p>
      </ol>
      <h3>活动二：简单茶点招待</h3>
      <ol>
        <li>饮品</li>
        <p>酸梅汤、柠檬水、大麦茶。</p>
        <li>点心</li>
        <p>独立包装的小蛋糕、饼干、时令水果拼盘。</p>
        <li>特别安排</li>
        <p>设有“零食分享角”，欢迎小朋友自带一份健康零食（请附配料标签）与伙伴交换分享，传递快乐。</p>
      </ol>
    </section>
    <hr>
    <section>
      <h2>一些注意事项</h2>
      <ul>
        <li>本活动为邻里自发组织，请各位家长全程照看好自己的孩子，注意安全。<li>
        <li>活动区域内请勿快速跑动、大声喧哗，共同维护和谐友好的环境。<li>
        <li>请自带水杯，我们提供饮用水与简单茶点；如有食物过敏，请特别注意。<li>
        <li>爱护公共环境，垃圾请随手放入分类垃圾桶。<li>
        <li>如遇小雨，活动照常（移至中心凉亭）；如天气恶劣，将另行通知调整。<li>
      <ul>
    </section>
    <hr>
  </main>
</body>

</html>
```



#### （2）CSS

```CSS
body {
  padding-top:50px;
  padding-bottom:50px;
  margin:0px auto 0px auto;
  width:50vw;
  min-height:calc(100vh - 100px);
}
.act-image{
  outline:3px solid pink;
}

hr{
  width:100%;
}

section{
  width:80%
}
```

