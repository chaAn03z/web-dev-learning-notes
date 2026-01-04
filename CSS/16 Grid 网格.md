# 16 Grid 网格

## 一、Working with CSS Grid 使用CSS网格

### 1、什么是 CSS Grid，它和 Flexbox 有什么不同？

CSS Grid is a powerful layout system that allows web developers to create complex and responsive web page layouts with ease.
CSS Grid 是一个强大的布局系统，使网页开发者能够轻松创建复杂且响应式的网页布局。

Imagine you're arranging furniture in a room – CSS Grid is like having an invisible grid on your floor that helps you position everything precisely where you want it.
**想象你在房间里布置家具——CSS Grid 就像地板上有一个隐形网格，帮助你精确地将所有东西摆放到你想要的位置**。

When we build websites, we often need to arrange different elements on the page.
当我们构建网站时，常常需要在页面上安排不同的元素。

Before CSS Grid, this was sometimes tricky, especially for complex layouts. CSS Grid simplifies this process by dividing your web page into rows and columns, creating a grid-like structure.
**在 CSS Grid 出现之前，这有时很棘手，尤其是复杂的布局**。

**CSS Grid 简化了这个过程，将网页划分为行和列，创建了类似网格的结构**。

Let's imagine you were working with a container div with several items nested inside like this:
假设你在处理一个容器 div，里面嵌套了几个项目，像这样：

```CSS
<div class="container">
  <div class="item">Item 1</div>
  <div class="item">Item 2</div>
  <div class="item">Item 3</div>
  <div class="item">Item 4</div>
  <div class="item">Item 5</div>
  <div class="item">Item 6</div>
</div>
```

If you wanted to style those elements in a grid format, you can set the display to grid and apply columns like this:
如果你想用网格格式样式这些元素，可以将显示设置为网格 ，并像这样应用列：

```CSS
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-gap: 20px;
}

.item {
  background-color: lightgray;
  padding: 20px;
  text-align: center;
  border: 1px solid #ccc;
}
```

![image-20251226232219730](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226232219730.png)

In this code, we're telling the browser to create a grid with three equal-width columns, that's what the 1fr 1fr 1fr means, and we're adding a 20-pixel gap between each grid item.
在这段代码中，**我们告诉浏览器创建一个有三列等宽的网格，这就是 1fr 1fr 1fr的意思**，并且我们在每个网格项之间添加一个 20 像素的间隙。

Now, you might be wondering: "What about Flexbox? Isn't that also used for layouts?"
现在，你可能会想：“Flexbox 怎么样？它不也用来做布局吗？”

You're right! Flexbox is another CSS layout model, and it's quite useful too. But there are some key differences.
你是对的！ Flexbox 也是另一种 CSS 布局模型，也相当实用。但它们有一些关键区别。

Flexbox is one-dimensional, while Grid is two-dimensional. This means Flexbox works great for laying things out in a single row or column, while Grid excels at creating layouts with both rows and columns.
**Flexbox 是单维的，而 Grid 是二维的。**

**这意味着 Flexbox 非常适合将内容布局到单行或单列，**

**而 Grid 则擅长创建同时包含行和列的布局**。

Flexbox is content-first, meaning it adjusts the layout based on the content. Grid, on the other hand, is layout-first, allowing you to create the layout and then place items into it. Grid gives you more precise control over placement. You can tell an item exactly which row and column to occupy.
**Flexbox 是内容优先的，意味着它会根据内容调整布局。**

**而 Grid 则是布局优先，允许你创建布局然后放置物品。**

**Grid 则让你对放置有更精准的控制。你可以精确告诉物品该占据哪行和哪列**。

This creates a flex container where the items are spaced evenly along the main axis.
这样就形成了一个弹性容器，物品沿主轴均匀分布。

Both Grid and Flexbox have their strengths, and often, the best layouts use a combination of both. You might use Grid for the overall page layout, and then use Flexbox for aligning items within each grid area.
**Grid和 Flexbox 各有优势，通常最好的布局会结合两者。你可以用网格来做整体页面布局，然后用 Flexbox 来对齐每个网格区域内的物品**。

In summary, CSS Grid is a powerful tool that allows for precise, two-dimensional layouts. While it might seem complex at first, with practice, it becomes an invaluable tool for creating responsive and complex web layouts.
总之，CSS Grid 是一个强大的工具，能够实现精确的二维布局。虽然一开始看起来很复杂，但经过练习，它会成为创建响应式且复杂网页布局的宝贵工具。

### 2、如何使用 fr Unit创建Flexible Grids灵活网格？

In the previous lesson, you were introduced to CSS grid which can be used to create complex and fluid layouts in your web pages. In this lesson, we will explore how to create flexible grid layouts using the fr unit.
在上一课中，你接触到了 CSS 网格，它可以用来创建网页中复杂且流畅的布局。在本课中，我们将探讨如何使用 FR 单元创建灵活的网格布局。

Let's start with this HTML markup which is going to represent our grid container:
让我们从这个 HTML 标记开始，它将代表我们的网格容器：

```html
<div class="grid-container">
  <div class="col"></div>
  <div class="col"></div>
  <div class="col"></div>
  <div class="col"></div>
</div>
```

Inside the CSS, we set the display property to grid for the container.
在 CSS 内部，我们将容器的显示属性设置为网格。



```CSS
html,
body {
  width: 90%;
  height: 50%;
}

.grid-container {
  display: grid;
  grid-template-columns: 25% 25% 25% 25%;
  gap: 15px;
  background-color: darkgray;
  height: 100%;
}

.col {
  background-color: darkslateblue;
}
```

grid-template-columns is used to set the size for each column. In this case, each column size will be 25% of the container. Then the gap property is used to create space around each column.
**网格模板列用于设置每列的大小。在这种情况下，每列大小为容器的 25%**。 

然后利用间隙性质在每列周围创建空间。

So far we have been using percentages for the column size but we can also use the fr unit.
到目前为止，我们用百分比表示列长，但也可以用fr unit单位。

```CSS
	grid-template-columns: 25% 25% 25% 25%;
  	grid-template-columns: 1fr 1fr 1fr;
```

The fr unit is a fractional unit which represents a fraction of the space for the grid container.
fr 单位是一个分数单位，代表网格容器空间的一部分。

Here is what the code will look like when it is refactored to use fr units instead of percentages.
以下是代码重构为使用 fr 单位而非百分比时的样子。

```CSS
html,
body {
  width: 90%;
  height: 50%;
}

.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;网格模板列
  gap: 15px;
  background-color: darkgray;
  height: 100%;
}

.col {
  background-color: darkslateblue;
}
```

Each column will take up one fraction of the available space. Since there are four columns, each column will have an equal share of the space available in the grid container.
每列占用可用空间的一分之一。由于有四列，每列在网格容器中均等份额。

As you start to build your grid layouts, you will find yourself wanting to use fr units more often because they provide a flexible, proportional way to distribute space, allowing you to create responsive layouts that adapt to varying screen sizes without needing to manually adjust pixel values.
**当你开始构建网格布局时，你会更频繁地使用 fr 单位，因为它们提供了灵活且比例比例的空间分配方式，让你能够创建响应式布局，适应不同屏幕尺寸，而无需手动调整像素值**。

**How does the fr unit in CSS grid differ from using percentages?**
**CSS 网格中的法语单位和使用百分比有什么不同？**

**fr units allocate space based on the available space in the container, whereas percentages take up a percentage of the available space.**
**FR 单位根据容器内可用空间分配空间，而百分比则占用可用空间的一部分。**

**What happens when you use grid-template-columns: 1fr 1fr 1fr 1fr; in a CSS grid layout?**
**在 CSS 网格布局中使用 grid-template-columns: 1fr 1fr 1fr 1fr; 时会发生什么？**

**The columns will take up equal fractions of the available space, with the size adjusting automatically when the container resizes.**
**列会占用可用空间的等量比例，随着容器缩小，尺寸会自动调整。**

**Correct! 正确！**

### 3、如何在网格中制造轨道间隙？How Can You Create Gaps Between Tracks in a Grid?

In the previous lessons, we talked a little bit about how to create space between grid items. But in this lesson, we will dive into more detail about how to use the row-gap, column-gap and gap properties in a grid layout.
在之前的课程中，我们稍微讨论了如何在**between grid items网格物品之间**创造空间。但在本课中，我们将更详细地探讨如何在网格布局中使用**行间隙 、 列间隙和间隙属性**。 row-gap, column-gap and gap

But first we need to review what a track is in CSS grid. A track is the space between two neighboring grid lines. These lines are automatically created when you use CSS Grid. In this context, tracks generally refer to the rows and columns that make up the grid layout.
但首先我们需要复习一下 CSS 网格中什么是轨道 track。

**轨道是两条相邻网格线之间的空间**。

**这些线条在使用 CSS 网格Grid时会自动生成**。**在此语境中，轨道通常指构成网格布局的行和列**。

To create gaps between columns in a CSS Grid, you can use the column-gap property. Acceptable values for this property include pixels, the em unit, percentages, or the normal keyword.
要在 CSS 网格中创建列间隙，可以使用**column-gap property列间隙属性**。

**该属性的可接受值**包括**像素px、 em、百分比%或普通normal关键词。**

If you use the normal value for the column-gap property, then the result will be 0 for grid layouts and 1em for multi-column layouts.
**如果你用列间隙属性的normal ，那么网格布局 grid layouts的结果是 0，多列布局multi-column layouts是 1em**。

Here is an example of the markup for a four column grid layout:
以下是四列网格布局的标记示例：

```html
<div class="grid-container">
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

For the CSS, we set the display to grid and the column-gap property to 10 pixels:
对于 CSS，我们将显示设置为网格，**column-gap property to 10 pixels列间隙属性设置为 10 像素**：

```CSS
.grid-container {
  display: grid;
  height: 100px;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  column-gap: 10px;
}

.grid-container div {
  background-color: darkblue;
}
```

If we wanted to change the example to have two rows of blue boxes and create more space between the rows, we can use the row-gap property:
如果我们想将示例改为两行蓝色方框并增加行间距，可以使用**row-gap行间隙性质**：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 10px;
  row-gap: 30px;
}
```

![image-20251227035608340](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227035608340.png)

In this revised example, we are setting the row-gap property to 30 pixels and changing the grid-template-columns to use just two 1fr units instead of four to create two rows of boxes.
在这个修订后的示例中，我们将row-gap property行间隙属性设置为 30 像素，并将网格模板列改为仅使用两个 1fr 单位，而不是四个，从而创建两行方框。

Just like the column-gap property, acceptable values for the row-gap property can include percentages, em, and pixels.
**与 column-gap列间隙性质类似， row-gap行间隙性质的可接受值可以包括百分比、em 和像素。**

If you want to use a shorthand for creating gaps between rows and columns, you can use the gap property. Here is the basic syntax:
**如果你想用简写来在行和列之间制造空隙，可以用间隙gap属性**。以下是基本语法：

```CSS
gap: row-value optional-column-value;
```

f you specify one value for the gap property, then that value will be applied to both rows and columns. If you specify two values, then the first value will go to the row and the second will be applied to the column:
**如果你为 gap 属性指定一个值，那么该值会同时应用到行和列**。

**如果你指定两个值，第一个值会被应用到行，第二个会应用到列**：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px 10px;/*gap:row-value optional-column-value*/
}
```

Acceptable values for the gap shorthand property include percentages, pixels, em and even calc() values. But you cannot use fr units here.
**gap间隙速记属性的可接受值包括百分比%、像素px、 em甚至计算（calc） 值。但你不能在这里使用 fr 单位**。

__gap不能使用fr

The row-gap, column-gap, and gap properties provide flexible ways to control spacing between items in a CSS Grid layout. By using these properties, you can easily create visually appealing grids with consistent and adjustable gaps between rows and columns.
row-gap, column-gap, and gap 行间隙 、 列间隙和间隙属性为 CSS 网格布局中项间距的控制提供了灵活的方式。通过利用这些属性，你可以轻松创建具有一致且可调节行列间隙的视觉美观网格。

### 4、如何在网格布局中重复曲目列表？

In the previous lessons, we have been working with the grid-template-columns property and setting the value to a few fractional units.
在之前的课程中，我们一直在处理网格-模板-列grid-template-columns属性 ，并将值设置为几个小数单位。

```CSS
.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  column-gap: 10px;
}

.box {
  width: 100px;
  height: 100px;
  background-color: darkblue;
}
```

While the following code is completely valid, there is an easier way to repeat a section or all of your track listings.
虽然以下代码完全有效，但有更简单的方法可以重复某一段或全部曲目列表。

The repeat() function is used to repeat a section or all of the tracks for columns or rows. This function takes in a repeat count and the tracks you wish to repeat.
**repeat（） 函数用于重复某一段或所有轨道的列或行**。

**该功能会记录重复次数和你想重复的轨道**。

Here is a revised version of the earlier example using the repeat function:
以下是使用重复函数的修正版本：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);/*repeat(4,1fr);*/
  column-gap: 10px;
}

.box {
  width: 100px;
  height: 100px;
  background-color: darkblue;
}
```

There won't be a change for the styles in the browser, but this is a more concise way to write repeated values for the columns.
浏览器中的样式不会有变化，但这是一种更简洁的方式来写列的重复值。

The repeat() function will accept any valid pattern that you can use for rows or columns.
repeat（） 函数可以接受任何有效的行或列模式。

Here is an example using the repeat() function to set the first and third columns to 20 pixels and the second and fourth columns to one fractional unit.
这里有一个使用 repeat（） 函数将第一和第三列设置为 20 像素，第二和第四列为一个小数单位的例子。

```CSS
.grid-container {
  display: grid;
  grid-template-columns: repeat(2, 20px 1fr);
  column-gap: 10px;
}

.grid-container div {
  height: 100px;
  background-color: darkblue;
}
```

![image-20251227040328363](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227040328363.png)

Sometimes, you might opt to write out each individual value instead of using the repeat() function. But there are times when this function comes in handy, especially when you want to repeat a particular pattern for a track listing.
**有时，你可能会选择写出每个单独的值，而不是使用 repeat（） 函数。但有时这个功能很有用，尤其是当你想为某个曲目列表重复某个特定模式时**。

### 5、隐式Implicit 网格和显式Explicit网格有什么区别？

Implicit grid refers to the rows and columns automatically created by the browser when placing items in a grid layout – those not explicitly defined using grid-template-rows or grid-template-columns.
**隐式网格指的是浏览器在放置项目到网格布局时自动创建的行和列**——

这些行和列未通过网格模板行或网格模板列明确定义（未用grid-template-rows  /grid-template-columns定义）。

```
grid-template-rows
grid-template-columns
```

The properties that control the columns and rows created implicitly by the browser are grid-auto-columns and grid-auto-rows.
**控制浏览器隐式创建的列和行的属性是网格自动列和网格自动行** 。

```
grid-auto-columns
grid-auto-rows
```

For instance, let's say you define only two explicit columns in a grid layout this way:
例如，假设你在网格布局中只定义两个显式列：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: 100px 100px; /* Only 2 explicit columns */
}

.grid-item {
  background-color: burlywood;
  border: 1px solid orangered;
  padding: 0.5rem;
  margin: 0.5rem;
}
```

Two items filled the first row using the two explicit columns – Item 1 in the first column and Item 2 in the second column.
第一行有两个项目使用两个明确的列——第一列为第 1 项，第二列为第 2 项。

The next items start a new row with Item 3 going in the first column of the second row and Item 4 in the second column of the second row, and so on.
接下来的项目会从新行开始，项目 3 放在第二行的第一列，项目 4 放在第二行的第二列，依此类推。

As you've already seen, explicit grids are the areas of the grid you intentionally set up. That is, the rows and columns you explicitly define for a grid layout using the grid-template-rows and grid-template-columns properties.
**正如你已经看到的，显式网格是你有意设置的网格区域。也就是说，你通过 grid-template-rows 和 grid-template-columns 属性，明确定义给网格布局的行和列**。

Here is a table summarizing the differences between implicit and explicit grids:
以下是隐式网格与显式网格差异的总结表：

![image-20251227040841120](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227040841120.png)

|       **Feature 特色**        |                  **Explicit Grid 显式网格**                  |                  **Implicit Grid 隐式网格**                  |
| :---------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|   **Size control 尺寸控制**   | Fully customizable using grid-template-rows and grid-template-columns . 可完全自定义网格模板行和网格模板列 。 | Controlled by grid-auto-rows and grid-auto-columns , or defaults to auto . 由网格自动行和网格自动列控制，或默认为自动 。 |
| **Default Behavior 默认行为** | Does not change unless explicitly defined. 除非明确定义，否则不会改变。 | Automatically adapts to items placed outside the explicit grid. 自动适应放置在明确网格外的物品。 |
|     **Complexity 复杂性**     | Requires more planning for layout structure. 需要更多布局规划。 | Easier to implement for unstructured or variable content. 对于非结构化或可变内容，更容易实现。 |
|    **Flexibility 灵活性**     | Rigid structure with defined rows and columns. 带有明确行列的刚性结构。 | Flexible and adapts to dynamically placed content. 灵活且能适应动态放置的内容。 |
|     **Performance 性能**      | Potentially more performant as the layout is predefined. 随着布局预设，性能可能更高。 | May require additional browser computations for implicit grid generation. 可能需要额外的浏览器计算来生成隐式网格。 |
|     **Use case 使用场景**     | Useful when the grid structure is predictable and defined upfront. 当网格结构可预测且事先明确时，这很有用。 | Useful for dynamic layouts where content is unknown or changes frequently. 对于内容未知或频繁变化的动态布局非常有用。 |

### 6、什么是 minmax（） 函数，它是如何工作的？

The minmax() function defines the range for the size of a grid track, specifying how much space a row or column can occupy.
**minmax（） 函数定义了网格轨道大小的范围，指定一行或一列可占用的空间**。

Remember that you can set the track size with units like px (pixels), rem, or even em, and with fractional units (fr).
**记住，你可以用像素（px）、 （rem）甚至（em）等单位来设置track size，也可以用分数单位（fr）来设置。**

The minmax() function takes things a bit further by allowing you to set a minimum size and a maximum size for the grid track.
**minmax（） 函数更进一步，允许你设置网格轨道的 minimum size and maximum size **。

Here's the syntax of the minmax() function:
这是 minmax（） 函数的语法：

```CSS
minmax(min, max)
```

min is the minimum size of the grid track, which can be set using pixels, percentage, or auto. And max is the maximum size of the grid track which you can set with the same units.
**最小是网格轨道的最小尺寸**，**可以用像素、百分比或自动设置**。 

**最大值是网格轨道的最大尺寸，可以用相同的单位设置**。

The two values work together this way:
这两个值协同工作如下：

- The min value ensures the grid track will never shrink below a set size.
  **最小值确保网格轨道不会缩小到设定大小以下**。
- The max value limits how large the grid track can grow.
  **最大值限制了网格轨道的增长范围**。

The grid track size adjusts dynamically between the min and max values based on content and container size.
网格轨道大小会根据内容和容器大小动态调整最小值和最大值。

Let's look at a practical example:
让我们来看一个实际例子：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: minmax(250px, 300px) 1fr;
  gap: 20px;
}

.grid-container > div {
  background: crimson;
  padding: 20px;
  text-align: center;
}
```

What's happening here?  这里发生了什么？

The first column, minmax(150px, 300px), will always be at least 150px and at most 300px, depending on the available space.
第一列，minmax（150px， 300px）， 根据可用空间，通常至少 150px，最多 300px。

![image-20251227041521684](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227041521684.png)

On the other hand, the second column, 1fr, will take up any available remaining space in the grid container since there are no additional columns to share the space with.
另一方面，**第二列 1fr 会占用网格容器中剩余的空间，因为没有额外的列可以共享**。

The advantage of the minmax() function over fixed sizes and even fr units is that it is more flexible, making it ideal for adaptability and responsiveness.
**minmax（） 函数相较于固定大小甚至 FR 单位的优势在于它更灵活，非常适合适应性和响应性**。

### 7、网格grid-column and grid-row 列属性和网格行属性是如何工作的？

The grid-column and grid-row properties let you specify **the horizontal and vertical placement of grid items** within a grid layout.
**网格列grid-column和网格行grid-row属性允许你指定网格物品在网格布局中的水平和垂直位置**。

In other words, they both allow you to control where a grid item begins and ends by referencing grid lines. These grid lines are the boundaries that separate rows and columns you have already defined using the grid-template-rows and grid-template-columns properties.
换句话说，**它们都允许你通过参考网格线来控制网格物品的起点和终点**。

**这些网格线是你已经用 grid-template-rows 和 grid-template-columns 属性定义的行和列的边界**。

Let's take a look at the syntaxes of both grid-row and grid-column, and also a practical example.
让我们来看一下**网格行和网格列的语法，以及一个实际例子**。

Here's the syntax of the grid-row property:
以下是 grid-row网格行属性的语法：

```CSS
grid-row: <start-line> / <end-line>;
```

And of grid-column:
以及网格列：

```CSS
grid-column: <start-line> / <end-line>;
```

<start-line> is the grid line where the item starts and <end-line> is the grid line where the item ends. Both are 1-indexed, that is, you start counting them from 1, not 0.
**<start-line> 是物品起始的网格线**，**<end-line> 是物品结束的网格线**。

**两者都是 1 索引1-indexed，也就是说，你从 1 开始计数，而不是从 0 开始**。

Remember, grid lines for rows are generated based on the number of rows specified in the grid-template-rows property. The same applies to columns with the grid-template-columns property.
请记住，**行的网格线是根据grid-template-rows网格-模板-行属性中指定的行数生成的**。

同样**适用于带有rid-template-columns网格-模板-列属性的列**。

For the practical example, let's start with the lines generated by the browser when you use both the grid-template-rows and the grid-template-columns properties.
作为实际例子，我们先从浏览器在同时使用网格-模板-行grid-template-rows和网格-模板-列grid-template-columns属性时生成的行说起。

Here is an example grid with 4 columns and 3 rows:
这里是一个4列3行的示例网格：

```CSS
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 equal columns */
  grid-template-rows: repeat(3, 100px); /* 3 equal rows */
  gap: 10px;
}

.grid > div {
  display: grid;
  place-items: center;
  background: crimson;
  color: white;
  font-size: 4rem;
}
```

![image-20251227042256430](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227042256430.png)

Inspecting the grid container (the class grid) shows that each row and column is bounded by two lines – a start line at the beginning of the row or column, and an end line at the end of the row or column.
检查网格容器grid container（类网格 ）**可以发现，每一行和每列都被两条线界定——行或列的起始线，行或列末端的线**。

You can target these lines to start using the grid-row and grid-column properties to determine where you should place an item.
你可以针对这些线条，**开始使用网格行和网格列属性来确定物品应该放置的位置**。

grid-row and grid-column 

Here's how you can make the first grid item occupy the first two columns:
以下是如何让第一个网格物品占据前两列的方法：

```CSS
<link rel="stylesheet" href="styles.css">
<div class="grid">
  <div class="item1">1</div>
  <div class="item2">2</div>
  <div class="item3">3</div>
  <div class="item4">4</div>
  <div class="item5">5</div>
  <div class="item6">6</div>
  <div class="item7">7</div>
  <div class="item8">8</div>
  <div class="item9">9</div>
  <div class="item10">10</div>
  <div class="item11">11</div>
  <div class="item12">12</div>
</div>

.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 equal columns */
  grid-template-rows: repeat(3, 100px); /* 3 equal rows */
  gap: 10px;
}

.grid > div {
  display: grid;
  place-items: center;
  background: crimson;
  color: white;
  font-size: 4rem;
}

.item1 {
  grid-column: 1 / 3;
}
```

![image-20251227042351089](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227042351089.png)

```
.item1 {
  grid-column: 1 / 3;
}
```

![image-20251227042644550](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227042644550.png)

```CSS
.item1 {
  grid-column: 1 / 3;
  grid-row: 1 / 3;
}/*所以第一个占了1-3线的位置*/
```

You can also use the span keyword to tell the grid item which row and column to span across. For example, 1 / 3 is the same as 1 / span 2:
**你也可以用 span 关键字告诉网格项要跨越哪行和哪列。例如，1 / 3 与 1 / span 2 相同**：

span跨越 span 2 跨越2

```CSS
.item1 {
  grid-column: 1 / span 2;
  grid-row: 1 / span 2;
}/*结果跟下面是一样的*/
.item1 {
  grid-column: 1 / 3;
  grid-row: 1 / 3;
}
```

You can continue to apply this technique to any item on the grid and place them wherever you want. 
你可以继续将这个技巧应用到网格上的任何物品，并将它们放置在你想要的位置。

Continuing the process, here's how we made a masonry layout with the items.
继续这个过程，我们是如何用这些物品制作砌体布局的。

This is a new example:
这是一个新例子：

![image-20251227042910638](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227042910638.png)

**这些网格线是你已经用 grid-template-rows 和 grid-template-columns 属性定义的行和列的边界。**

### 8、如何使用 grid-template-areas 属性在网格上定位物品？

The grid-template-areas property lets you design a visual grid layout by using named labels.
**grid-template-areas 属性允许你通过使用命名标签来设计可视化网格布局**。

**grid-template-areas**

You then assign the labels to specific grid items using the grid-area property. So, in other words, those named labels are also called "grid area names".
**然后你用网格区域属性给特定的网格项目分配标签。**

**换句话说，这些命名标签也被称为“grid area names网格区域名称”**。

Here's the basic syntax of the grid-template-areas property:
**以下是网格模板区域属性的基本语法**：

```CSS
grid-template-areas:
 'header header header'
 'left-sidebar main right-sidebar'
 'footer footer footer';
```

Here are the points to take away from the basic syntax:
以下是从基本语法中要注意的要点：

- Values like header and main are the names of the grid areas.
  **像 header 和 main 这样的值是网格区域的名称。**
- Each space-separated value within a string corresponds to a column.
  **字符串中的每个空格分隔值对应一列。**
- Each string represents a row in the grid.
  **每根字符串代表网格中的一行。**

So, in the syntax, we have a 3 by 3 grid container.
在语法中，我们有一个 3x3 的网格容器。

After defining the template, you then have to use the grid-area property and the named labels (or areas) as values to tell CSS that a specific element belongs in that area of the grid.
**定义模板后，你必须使用网格区域属性和命名标签（或区域）作为值，告诉 CSS 某个特定元素属于网格的该区域**。

The grid-area property connects the grid item to the named region you define in the grid-template-areas.
**网格区域属性将网格项与你在网格模板区域中定义的指定区域连接起来**。

A popular way to demonstrate the capabilities of the grid-template-areas property is by creating the classic Holy Grail layout.
展示grid-template-areas属性能力的一个常见方法是创建经典的圣杯布局。

If you don't know what it is, the Holy Grail layout is a web design pattern with a header, footer, two sidebars, and a main content area. It ensures the main content takes priority, while sidebars and other sections adjust responsively within the layout.
如果你不知道它是什么，圣杯布局是一种网页设计模式，**带有页眉、页脚、两个侧边栏和一个主内容区域**。**它确保主内容优先，侧边栏和其他部分在布局中响应调整**。

Many solutions exist to implement the holy grail layout, but using grid-template-areas and the grid-area property is the most straightforward way to create it.
**有许多实现圣杯布局的解决方案，但使用网格模板面积和网格面积属性是最直接的创建方式**。

Here's an example for the holy grail layout:
这里有一个圣杯布局的示例：

```CSS
<link rel="stylesheet" href="styles.css">
<div class="grid-container">
  <div class="header">
    <h2>Header</h2>
  </div>
  <div class="sidebar-left">
    <h2>Left Sidebar</h2>
  </div>
  <div class="main"><h2>Main Content</h2></div>
  <div class="sidebar-right">
    <h2>Right Sidebar</h2>
  </div>
  <div class="footer">
    <h2>Footer</h2>
  </div>
</div>

.grid-container {
  display: grid;
  grid-template-areas:
    'header header header'
    'sidebar-left main sidebar-right'
    'footer footer footer';
  grid-gap: 10px;
  background-color: #2196F3;
  padding: 10px;
}

.header {
  grid-area: header;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 20px;
  text-align: center;
}

.sidebar-left {
  grid-area: sidebar-left;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 20px;
  text-align: center;
}

.main {
  grid-area: main;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 20px;
  text-align: center;
}

.sidebar-right {
  grid-area: sidebar-right;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 20px;
  text-align: center;
}

.footer {
  grid-area: footer;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 20px;
  text-align: center;
}
```

![image-20251227043644972](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251227043644972.png)

Please note that both the grid-template-areas and grid-area properties can be used independently of each other.
**请注意， 网格模板区域grid-template-areas和网格区域grid-area属性都可以独立使用。**

The grid-template-areas property is specifically used to define a visual layout by mapping out named grid areas within the grid container.
**grid-template-areas 属性专门用于定义可视化布局，通过在网格容器内映射出命名网格区域**。

On the other hand, the grid-area property is used to position individual grid items, either by specifying their row and column positions or by referencing the named areas defined with the grid-template-areas property.
另一方面， 网格区域属性用于定位单个网格项目，要么指定其行和列位置，要么引用用网格模板-区域属性定义的命名区域。

```CSS
.grid-container {
  display: grid;
  grid-template-areas:
    'a1 a1 a1'
    'a2 a3 a4'
    'a5 a5 a5';
}
.header {
  grid-area: a1;
}
.sidebar-left {
  grid-area: a2;
}
.main {
  grid-area: a3;
}
.sidebar-right {
  grid-area: a4;
}
.footer {
  grid-area: a5;

}
```

另一方面， **grid-area网格区域属性用于定位单个网格项目，要么指定其行和列位置，要么引用grid-template-areas用网格模板-区域属性定义的命名区域**

## 二、实践

### 1、Build a Magazine

![image-20251229230628577](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251229230628577.png)

将`img`元素的`loading`属性设置为`lazy`可指示浏览器延迟加载图像资源，仅在需要时（即用户滚动到图像可见区域）才进行加载。此举的额外优势在于：延迟加载的元素会等待非延迟元素加载完毕后才开始加载——这意味着网速较慢的用户无需等待图像加载完成即可浏览页面内容。

将rel属性设置为noreferrer可从HTTP请求中省略来源页信息。请为您的a元素添加rel属性并设为noreferrer值

```CSS
<div class="social-icons">
          <a href="https://www.facebook.com/freecodecamp/">
            <i class="fab fa-facebook-f"></i>
          </a>
          <a href="https://twitter.com/freecodecamp/">
            <i class="fab fa-twitter"></i>
          </a>
          <a href="https://instagram.com/freecodecamp">
            <i class="fab fa-instagram"></i>
          </a>
          <a href="https://www.linkedin.com/school/free-code-camp/">
            <i class="fab fa-linkedin-in"></i>
          </a>
          <a href="https://www.youtube.com/freecodecamp">
            <i class="fab fa-youtube"></i>
          </a>
        </div>
```

![image-20251229232146741](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251229232146741.png)

Now you are ready to start putting together the grid layout. In previous lessons you learned that CSS Grid offers a two-dimensional grid-based layout, allowing you to center items horizontally and vertically while still retaining control to do things like overlap elements.
现在你准备好开始组装网格布局了。在之前的课程中，你了解到 CSS 网格提供了基于二维网格的布局，允许你在保持元素重叠等作时，可以水平和垂直置中。

```CSS
main{
  display:grid;
gird-template-columns:1fr 94rem 1fr;
}
```

The object-fit property tells the browser how to position the element within its container. In this case, cover will set the image to fill the container, cropping as needed to avoid changing the aspect ratio.
**对象拟合object-fit属性告诉浏览器如何将元素置于容器内**。在这种情况下， **封面会设置图像填满容器，并根据需要裁剪以避免改变宽高比**。

```CSS
@media only screen and (max-width:600px){
  .text-with-images{
    grid-template-columns:1fr;
  }
}
```



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Magazine</title>
    <link
      href="https://fonts.googleapis.com/css?family=Anton%7CBaskervville%7CRaleway&display=swap"
      rel="stylesheet"
    />
    <link
      rel="stylesheet"
      href="https://use.fontawesome.com/releases/v5.8.2/css/all.css"
    />
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <main>
      <section class="heading">
        <header class="hero">
          <img
            src="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"
            alt="freecodecamp logo"
            loading="lazy"
            class="hero-img"
          />
          <h1 class="hero-title">OUR NEW CURRICULUM</h1>
          <p class="hero-subtitle">
            Our efforts to restructure our curriculum with a more project-based
            focus
          </p>
        </header>
        <div class="author">
          <p class="author-name">
            By
            <a href="https://freecodecamp.org" target="_blank" rel="noreferrer"
              >freeCodeCamp</a
            >
          </p>
          <p class="publish-date">March 7, 2019</p>
        </div>
        <div class="social-icons">
          <a href="https://www.facebook.com/freecodecamp/">
            <i class="fab fa-facebook-f"></i>
          </a>
          <a href="https://twitter.com/freecodecamp/">
            <i class="fab fa-twitter"></i>
          </a>
          <a href="https://instagram.com/freecodecamp">
            <i class="fab fa-instagram"></i>
          </a>
          <a href="https://www.linkedin.com/school/free-code-camp/">
            <i class="fab fa-linkedin-in"></i>
          </a>
          <a href="https://www.youtube.com/freecodecamp">
            <i class="fab fa-youtube"></i>
          </a>
        </div>
      </section>
      <section class="text">
        <p class="first-paragraph">
          Soon the freeCodeCamp curriculum will be 100% project-driven learning. Instead of a series of coding challenges, you'll learn through building projects - step by step. Before we get into the details, let me emphasize: we are not changing the certifications. All 6 certifications will still have the same 5 required projects. We are only changing the optional coding challenges.
        </p>
        <p>
          After years - years - of pondering these two problems and how to solve them, I slipped, hit my head on the sink, and when I came to I had a revelation! A vision! A picture in my head! A picture of this! This is what makes time travel possible: the flux capacitor!
        </p>
        <p>
          It wasn't as dramatic as Doc's revelation in Back to the Future. It
          just occurred to me while I was going for a run. The revelation: the entire curriculum should be a series of projects. Instead of individual coding challenges, we'll just have projects, each with their own seamless series of tests. Each test gives you just enough information to figure out how to get it to pass. (And you can view hints if that isn't enough.)
        </p>
        <blockquote>
          <hr />
          <p class="quote">
            The entire curriculum should be a series of projects
          </p>
          <hr />
        </blockquote>
        <p>
          No more walls of explanatory text. No more walls of tests. Just one
          test at a time, as you build up a working project. Over the course of passing thousands of tests, you build up projects and your own understanding of coding fundamentals. There is no transition between lessons and projects, because the lessons themselves are baked into projects. And there's plenty of repetition to help you retain everything because - hey - building projects in real life has plenty of repetition.
        </p>
        <p>
          The main design challenge is taking what is currently paragraphs of explanation and instructions and packing them into a single test description text. Each project will involve dozens of tests like this. People will be coding the entire time, rather than switching back and forth from "reading mode" to "coding mode".
        </p>
        <p>
          Instead of a series of coding challenges, people will be in their code editor passing one test after another, quickly building up a project. People will get into a real flow state, similar to what they experience when they build the required projects at the end of each certification. They'll get that sense of forward progress right from the beginning. And freeCodeCamp will be a much smoother experience.
        </p>
      </section>
      <section class="text text-with-images">
        <article class="brief-history">
          <h3 class="list-title">A Brief History</h3>
          <p>Of the Curriculum</p>
          <ul class="lists">
            <li>
              <h4 class="list-subtitle">V1 - 2014</h4>
              <p>
                We launched freeCodeCamp with a simple list of 15 resources,
                including Harvard's CS50 and Stanford's Database Class.
              </p>
            </li>
            <li>
              <h4 class="list-subtitle">V2 - 2015</h4>
              <p>We added interactive algorithm challenges.</p>
            </li>
            <li>
              <h4 class="list-subtitle">V3 - 2015</h4>
              <p>
                We added our own HTML+CSS challenges (before we'd been relying on
                General Assembly's Dash course for these).
              </p>
            </li>
            <li>
              <h4 class="list-subtitle">V4 - 2016</h4>
              <p>
                We expanded the curriculum to 3 certifications, including Front
                End, Back End, and Data Visualization. They each had 10 required
                projects, but only the Front End section had its own challenges.
                For the other certs, we were still using external resources like
                Node School.
              </p>
            </li>
            <li>
              <h4 class="list-subtitle">V5 - 2017</h4>
              <p>We added the back end and data visualization challenges.</p>
            </li>
            <li>
              <h4 class="list-subtitle">V6 - 2018</h4>
              <p>
                We launched 6 new certifications to replace our old ones. This was
                the biggest curriculum improvement to date.
              </p>
            </li>
          </ul>
        </article>
        <aside class="image-wrapper">
          <img
            src="https://cdn.freecodecamp.org/testable-projects-fcc/images/random-quote-machine.png"
            alt="image of the quote machine project"
            loading="lazy"
            class="image-1"
            width="600"
            height="400"
          />
          <img
            src="https://cdn.freecodecamp.org/testable-projects-fcc/images/calc.png"
            alt="image of a calculator project"
            loading="lazy"
            class="image-2"
            width="400"
            height="400"
          />
          <blockquote class="image-quote">
            <hr />
            <p class="quote">
              The millions of people who are learning to code through freeCodeCamp
              will have an even better resource to help them learn these
              fundamentals.
            </p>
            <hr />
          </blockquote>
          <img
            src="https://cdn.freecodecamp.org/testable-projects-fcc/images/survey-form-background.jpeg"
            alt="four people working on code"
            loading="lazy"
            class="image-3"
            width="600"
            height="400"
          />
        </aside>
      </section>
    </main>
  </body>
</html>
```



#### （2）CSS

```CSS
*,
::before,
::after {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

html {
  font-size: 62.5%;
}

body {
  font-family: 'Baskervville', serif;
  color: linen;
  background-color: rgb(20, 30, 40);
}

h1 {
  font-family: 'Anton', sans-serif;
}

h2, h3, h4, h5, h6 {
  font-family: 'Raleway', sans-serif;
}

a {
  text-decoration: none;
  color: linen;
}

main {
  display: grid;
  grid-template-columns: minmax(2rem, 1fr) minmax(min-content, 94rem) minmax(2rem, 1fr);
  row-gap: 3rem;
}

img {
  width: 100%;
  object-fit: cover;
}

hr {
  margin: 1.5rem 0;
  border: 1px solid rgba(120, 120, 120, 0.6);
}

.heading {
  grid-column: 2 / 3;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  row-gap: 1.5rem;
}

.text {
  grid-column: 2 / 3;
  font-size: 1.8rem;
  letter-spacing: 0.6px;
  column-width: 25rem;
  text-align: justify;
}

.hero {
  grid-column: 1 / -1;
  position: relative;
}

.hero-title {
  text-align: center;
  color: orangered;
  font-size: 8rem;
}

.hero-subtitle {
  font-size: 2.4rem;
  color: orangered;
  text-align: center;
}

.author {
  font-size: 2rem;
  font-family: "Raleway", sans-serif;
}

.author-name a:hover {
  background-color: #306203;
}

.publish-date {
  color: rgba(255, 255, 255, 0.5);
}

.social-icons {
  display: grid;
  font-size: 3rem;
  grid-template-columns: repeat(5, 1fr);
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  align-items: center;
}

.first-paragraph::first-letter {
  font-size: 6rem;
  color: orangered;
  float: left;
  margin-right: 1rem;
}

.quote {
  color: #00beef;
  font-size: 2.4rem;
  text-align: center;
  font-family: "Raleway", sans-serif;
}

.quote::before {
  content: '" ';
}

.quote::after {
  content: ' "';
}

.text-with-images {
  display: grid;
  grid-template-columns: 1fr 2fr;
  column-gap: 3rem;
  margin-bottom: 3rem;
}

.lists {
  list-style-type: none;
  margin-top: 2rem;
}

.lists li {
  margin-bottom: 1.5rem;
}

.list-title, .list-subtitle {
  color: #00beef;
}

.image-wrapper {
  display: grid;
  grid-template-columns: 2fr 1fr;
  grid-template-rows: repeat(3, min-content);
  gap: 2rem;
  place-items: center;
}

.image-1, .image-3 {
  grid-column: 1 / -1;
}

@media only screen and (max-width: 720px) {
  .image-wrapper {
    grid-template-columns: 1fr;
  }
}

@media only screen and (max-width: 600px) {
  .text-with-images {
    grid-template-columns: 1fr;
  }
}

@media only screen and (max-width: 550px) {
  .hero-title {
    font-size: 6rem;
  }
  
  .hero-subtitle,
  .author,
  .quote,
  .list-title {
    font-size: 1.8rem;
  }
  
  .social-icons {
    font-size: 2rem;
  }

  .text {
    font-size: 1.6rem;
  } 
}

@media only screen and (max-width:420px){
  .hero-title{
    font-size:4.5rem;
  }
}
```

### 2、Design a Newspaper Layout 设计报纸版面

![image-20251230011048879](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251230011048879.png)

#### （1）HTML

```CSS
<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="utf-8">
<title>Newspaper Layout</title>
<link href="styles.css" rel="stylesheet">
</head>

<body>
  <main class="newspaper-layout">
    <header class="title">
       <h1>display the newspaper's name.</h1>
    </header>
    <article class="feature-article">
      <h2>article title</h2>
      <p>Soon the freeCodeCamp curriculum will be 100% project-driven learning. Instead of a series of coding challenges, you'll learn through building projects - step by step. Before we get into the details, let me emphasize: we are not changing the certifications. All 6 certifications will still have the same 5 required projects. We are only changing the optional coding challenges.</p>
    </article>
    <article class="small-article1">
      <h3>small-article1</h3>
      <p>We launched freeCodeCamp with a simple list of 15 resources,including Harvard's CS50 and Stanford's Database Class.</p>
    </article>
    <article class="small-article2">
      <h3>small-article2</h3>
      <p>We added our own HTML+CSS challenges (before we'd been relying onGeneral Assembly's Dash course for these).</p>
    </article>
    <article class="small-article3">
      <h3>small-article3</h3>
      <p> We launched 6 new certifications to replace our old ones. This wasthe biggest curriculum improvement to date.</p>
    </article>

    <article class="secondary-article">
      <h2>secondary-article</h2>
      <p> We expanded the curriculum to 3 certifications, including Front
                End, Back End, and Data Visualization. They each had 10 required
                projects, but only the Front End section had its own challenges.
                For the other certs, we were still using external resources like
                Node School.</p>
    </article>
    <figure class="cover-image">
    <img
            src="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"
            alt="freecodecamp logo"
            loading="lazy"
            class="hero-img"
            width="100%";
          />
    </figure>
  </main>
</body>

</html>
```



#### （2）CSS

```CSS
/* 基础样式 */
.newspaper-layout {
  display: grid;
  /* 3等分列 */
  grid-template-columns: 1fr 1fr 1fr;
  /* 第一行自动高度，其他行平均分配剩余空间 */
  grid-template-rows: auto 1fr 1fr 1fr;
  /* 网格区域定义 */
  grid-template-areas:
    "title title title"
    "feature-article feature-article cover-image"
    "secondary-article secondary-article cover-image"
    "small-article1 small-article2 small-article3";
  /* 网格项之间的间隙 */
  gap: 20px;
}
.title{
  grid-area:title;
}
.feature-article{
  grid-area:feature-article;
}
.cover-image{
  grid-area:cover-image;
}
.secondary-article{
  grid-area:secondary-article;
}
.small-article1{
  grid-area:small-article1;
}
.small-article2{
  grid-area:small-article2;
}
.small-article3{
  grid-area:small-article3;
}

.cover-image img {
  max-width: 100%;
}
```

```css
/* 基础样式 */
.newspaper-layout {
  display: grid;
  /* 3等分列 */
  grid-template-columns: 1fr 1fr 1fr;
  /* 第一行自动高度，其他行平均分配剩余空间 */
  grid-template-rows: auto 1fr 1fr 1fr;
  /* 网格区域定义 */
  grid-template-areas:
    "title title title"
    "feature-article feature-article cover-image"
    "secondary-article secondary-article cover-image"
    "small-article1 small-article2 small-article3";
  /* 网格项之间的间隙 */
  gap: 25px;
  /* 美化：添加背景和内边距 */
  background-color: #f5f5f5;
  padding: 30px;
  min-height: 100vh;
  font-family: 'Georgia', 'Times New Roman', serif;
}

/* 标题样式美化 */
.title {
  grid-area: title;
  background: linear-gradient(135deg, #2c3e50, #4a6491);
  color: white;
  padding: 30px;
  text-align: center;
  border-radius: 10px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  font-size: 2.5em;
  font-weight: bold;
  letter-spacing: 2px;
  text-transform: uppercase;
  border-bottom: 5px solid #e74c3c;
}

/* 主文章样式美化 */
.feature-article {
  grid-area: feature-article;
  background-color: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-left: 4px solid #3498db;
}

.feature-article:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.12);
}

.feature-article h2 {
  color: #2c3e50;
  font-size: 1.8em;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid #ecf0f1;
}

.feature-article p {
  color: #34495e;
  line-height: 1.7;
  font-size: 1.1em;
}

/* 封面图片容器美化 */
.cover-image {
  grid-area: cover-image;
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  transition: transform 0.3s ease;
}

.cover-image:hover {
  transform: scale(1.02);
}

.cover-image img {
  max-width: 100%;
  height: auto;
  border-radius: 6px;
  transition: transform 0.5s ease;
}

.cover-image:hover img {
  transform: scale(1.05);
}

/* 次要文章样式美化 */
.secondary-article {
  grid-area: secondary-article;
  background-color: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
  border-left: 4px solid #2ecc71;
  transition: all 0.3s ease;
}

.secondary-article:hover {
  transform: translateX(5px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.secondary-article h2 {
  color: #2c3e50;
  font-size: 1.6em;
  margin-bottom: 15px;
}

.secondary-article p {
  color: #34495e;
  line-height: 1.6;
}

/* 小文章统一样式美化 */
.small-article1,
.small-article2,
.small-article3 {
  background-color: white;
  padding: 25px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.small-article1:hover,
.small-article2:hover,
.small-article3:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

/* 为每个小文章添加不同的边框颜色 */
.small-article1 {
  grid-area: small-article1;
  border-top: 4px solid #e74c3c;
}

.small-article2 {
  grid-area: small-article2;
  border-top: 4px solid #f39c12;
}

.small-article3 {
  grid-area: small-article3;
  border-top: 4px solid #9b59b6;
}

/* 小文章标题样式 */
.small-article1 h3,
.small-article2 h3,
.small-article3 h3 {
  color: #2c3e50;
  font-size: 1.4em;
  margin-bottom: 15px;
  position: relative;
  padding-left: 20px;
}

.small-article1 h3:before,
.small-article2 h3:before,
.small-article3 h3:before {
  content: "•";
  color: inherit;
  position: absolute;
  left: 0;
  font-size: 1.8em;
  line-height: 0.8;
}

/* 小文章段落样式 */
.small-article1 p,
.small-article2 p,
.small-article3 p {
  color: #555;
  line-height: 1.6;
  font-size: 1em;
}

/* 添加一些装饰性元素 */
.small-article1:after,
.small-article2:after,
.small-article3:after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, transparent, rgba(0,0,0,0.1), transparent);
}

/* 响应式设计优化 */
@media (max-width: 1024px) {
  .newspaper-layout {
    gap: 20px;
    padding: 20px;
  }
  
  .feature-article,
  .secondary-article,
  .small-article1,
  .small-article2,
  .small-article3 {
    padding: 20px;
  }
}

@media (max-width: 768px) {
  .newspaper-layout {
    grid-template-columns: 1fr;
    grid-template-rows: auto;
    grid-template-areas:
      "title"
      "feature-article"
      "cover-image"
      "secondary-article"
      "small-article1"
      "small-article2"
      "small-article3";
    gap: 15px;
    padding: 15px;
  }
  
  .title {
    font-size: 2em;
    padding: 20px;
  }
}

/* 添加打印样式优化 */
@media print {
  .newspaper-layout {
    gap: 10px;
    padding: 0;
    background-color: white;
  }
  
  .feature-article,
  .secondary-article,
  .small-article1,
  .small-article2,
  .small-article3,
  .cover-image {
    box-shadow: none;
    border: 1px solid #ddd;
  }
}
```

## 三、Debugging CSS CSS调试

### 1、How Can You Use the DevTools Inspection Tool and CSS Validators to Debug Your CSS? 如何使用 DevTools 检查工具和 CSS 验证器来调试你的 CSS？

Developer tools, inspection tools, and CSS validators are essential resources for debugging CSS issues and ensuring your stylesheets are error-free and optimized.
**Developer tools开发者工具、**

 **inspection tools检查工具**

 **CSS validatorsCSS 验证器**

是调试 CSS 问题、确保样式表无错误且优化的关键资源。

These tools provide invaluable insights into how your CSS is being applied and can help identify potential problems.
这些工具为你如何应用 CSS 提供了宝贵的见解，有助于发现潜在问题。

Let's start with browser developer tools, commonly known as DevTools. Most modern browsers, including Chrome, Firefox, and Safari, come with built-in DevTools. To access them, you can right-click on an element on your webpage and select "Inspect" or use keyboard shortcuts like F12 or Cmd+Option+I (on macOS).
**我们先从浏览器开发工具说起，通常称为 DevTools**。

大多数现代浏览器，包括 Chrome、Firefox 和 Safari，都内置了开发工具。要访问它们，你可以右键点击网页上的元素，选择“检查”，或者使用键盘快捷键，比如 F12 或 Cmd+Option+I（macOS 上）。

DevTools allow you to inspect and modify your CSS in real-time. The Styles pane shows all the CSS rules applied to the selected element, including inherited styles.
**DevTools 允许你实时检查和修改你的 CSS。**

**样式面板显示了所有应用于所选元素的 CSS 规则，包括继承的样式**。

You can toggle individual properties on and off, edit values, and even add new rules directly in the browser. This immediate feedback is incredibly useful for experimenting with different styles without modifying your source code.
**你可以在浏览器中直接开关单个属性，编辑数值，甚至添加新规则。这种即时反馈对于尝试不同风格非常有帮助，无需修改源代码**。

The inspection tool, which is part of DevTools, allows you to hover over elements on your page and see their box model, including margins, borders, padding, and content area. This is particularly useful for diagnosing layout issues or understanding why elements are positioned in a certain way.
**inspection tool检查工具是 DevTools 的一部分，允许你将鼠标悬停在页面上的元素上，查看它们的框模型，包括边距、边界、填充和内容区域**。

**这对于诊断布局问题或理解元素为何会以某种方式排列尤其有用**。

CSS validators are another important tool for debugging. The W3C CSS Validator is a popular choice. It checks your CSS against the official specifications and reports any errors or warnings. To use it, you can either upload your CSS file, input your CSS directly, or provide a URL to validate.
**CSS 验证器是调试中另一个重要的工具**。**W3C CSS 验证器是一个受欢迎的选择**。

**它会将你的 CSS 与官方规范对照，并报告任何错误或警告**。

使用时，你可以上传 CSS 文件、直接输入 CSS，或者提供一个 URL 进行验证。

```CSS
.container {
  width: 100%;
  height: 200px
  background-color: #F0F0F0;
}
```

**The validator would point out that there's a missing semicolon after the height property**. This kind of error can be easy to overlook but can cause significant issues in your stylesheet.
**validator会指出高度属性后面缺少一个分号**。

**这种错误很容易被忽略，但却可能在样式表中引发重大问题**。

When debugging responsive designs, the device emulation feature in DevTools is invaluable. It allows you to simulate how your site looks on various screen sizes and devices. This can help you identify breakpoint issues or styles that don't scale well across different viewport sizes.
在调试响应式设计时，**DevTools 中的device emulation feature设备仿真功能非常宝贵。**

**它允许你模拟网站在不同屏幕尺寸和设备上的效果。**

**这有助于你识别断点问题或在不同视口大小下不适合扩展的样式**。

By mastering these tools, you can significantly speed up your CSS debugging process and create more robust, error-free stylesheets.
掌握这些工具后，你可以显著加快 CSS 调试流程，创建更强大、无错误的样式表。

Regular use of these debugging techniques will not only help you solve immediate issues but also improve your overall understanding of CSS and how it interacts with your HTML.
定期使用这些调试技巧不仅能帮助你解决眼前的问题，还能提升你对 CSS 及其与 HTML 交互的整体理解。