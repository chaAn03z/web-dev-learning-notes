# 9Flexbox

## 一、Working with CSS Flexbox

### 1、什么是 CSS Flexbox，什么时候应该使用它？

CSS flexbox is a one-dimensional layout model that allows you to arrange elements in rows and columns within a container. You can also control their order and orientation. Web developers use it to create responsive websites and web applications that adapt to different screen sizes and orientations. We refer to flexbox as a one-dimensional layout model because it focuses on arranging elements along a single axis at a time. The axis can be either horizontal or vertical.
**CSS Flexbox 是一种一维布局模型，允许你在容器内将元素排列成行列**。

你还可以控制它们的顺序和方向。网页开发者利用它创建响应式网站和网页应用，适应不同的屏幕尺寸和方向。

我们称 flexbox 为一维布局模型，因为它专注于一次将元素沿单一轴排列。

轴可以是水平的，也可以是垂直的。

There are two key concepts that you should know about before you start working with flexbox: flex container and flex item.
在开始使用 flexbox 之前，**有两个关键概念你应该了解**：**flex container 和 flex item。**

A flex container is an HTML element with a flex layout. You can arrange and align elements in various ways within a flex container. To make an HTML element a flex container, you need to add display: flex to its CSS styles.
 **flex container容器是一个带有 flex 布局的 HTML 元素**。

你可以在 Flex 容器内以不同方式排列和对齐元素。

**要将 HTML 元素设置为 flex 容器，你需要在它的 CSS 样式中添加 display： flex。**

Flex items are the direct children of a flex container. These elements can be arranged and aligned within a flex container based on its properties. They can also shrink or expand to fit the available space.
**Flex items 物品是 Flex 容器的直接子产品**。

**这些元件可以根据其特性在柔性容器内排列和对齐**。它们还可以根据可用空间收缩或扩展。

This is an example with a main container and three child div elements:
这是一个带有主容器和三个子 div 元素的示例：

```html
<main>
  <div id="first-div"></div>
  <div id="second-div"></div>
  <div id="third-div"></div>
</main>
```

If you set only the **width, height, and background-color** of these div elements in the CSS stylesheet, every child element will be placed on its own row because the container is not flex by default.
**如果你只在 CSS 样式表中设置这些 div 元素的宽度 、 高度和背景颜色 ，**

**每个子元素都会被放在单独的行，因为容器默认不是 flex。**

```CSS
div {
  width: 80px;
  height: 50px;
}

#first-div {
  background-color: #4d70b2;
}

#second-div {
  background-color: #5c4db2;
}

#third-div {
  background-color: #4da3b2;
}
```

But if you add display: flex to the main container, the div elements will be rearranged to fit on the same row and they will shrink if necessary (to see the previews, enable the interactive editor):
**但如果你在主容器中添加了 display： flex**，

**div 元素会被重新排列以适应同一行**，并且如有必要会缩小（要查看预览，请启用交互式编辑器）：

![image-20251219151729163](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219151729163.png)

```CSS
main {
  display: flex;
}
```

By default, a flex container will be a block-level element, so the container itself will be on its own row relative to other elements and containers.
**默认情况下，Flex 容器将是一个块级元素，因此容器本身相对于其他元素和容器会处于独立行**。

Now that you know more about flex containers and flex items, you should also know about flex properties. These properties determine how flex items will be arranged, resized, and distributed within the flex container. Some of the most commonly used ones are flex-direction, justify-content, align-items, and flex-wrap.
**既然你对弹性容器和弹性物品有了更多了解，也应该了解弹性特性**。

**这些属性决定了弹性物品在弹性容器内的排列、调整大小和分布方式**。

**一些最常用的有弹性方向 flex-direction、 正当化内容justify-content 、 排列项align-items和弹性包裹flex-wrap** 。

Great. Now let’s talk a little bit about the flex model. This model defines how flex items are arranged within a flex container. Every flex container has two axes:
太好了。现在我们来聊聊 Flex 模型。

**该模型定义了弹性物品在弹性容器中的排列方式**。每个柔性容器都有两个轴：

- The main axis. **主轴线。**
- The cross axis. **横轴。**

The orientation of these axes determines how different properties will affect the layout and distribution of the flex items. By default, the main axis of a flex container is horizontal and the cross axis is vertical. Flex items are arranged in the direction of the main axis. The cross axis is perpendicular to the main axis.
**这些轴的方向决定了不同属性如何影响弹性物品的布局和分布**。

**默认情况下，flex container容器的主轴是水平的，横轴是垂直的**。

**Flex 物品沿主轴方向排列。横轴垂直于主轴**。

The flex-direction property sets the direction of the main axis. The default value of flex-direction is row, which places all the flex items on the same row, in the direction of your browser's default language (left to right or right to left):
**flex-direction性质决定了主轴的方向**。

flex-direction 的**默认值是 row**，它**将所有 flex 项目放在同一行**，**方向与浏览器默认语言（从左到右或从右到左）**：

```css
flex-direction: row; /* Default */
```

To reverse the items in the row, you can use flex-direction: row-reverse:
要反转行中的物品，可以使用 **flex-direction： row-reverse：**

```CSS
main {
  display: flex;
  flex-direction: row-reverse; 
}
```

![image-20251219152239746](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219152239746.png)

This will reverse the order of the flex items. If you want to align the flex items vertically instead, you just need to set flex-direction to column in the flex container. This will change the direction of the main axis:
这样会反转 flex 项目的顺序。如果你想垂直对齐 flex 项目，只需在 flex 容器中将 flex-direction 设置为列。这样主轴的方向就会改变：

```CSS
main {
  display: flex;
  flex-direction: column; 
}
```

Now the div elements will be aligned vertically because the main axis will be vertical and the cross axis will be horizontal.
现在 div 元素会垂直对齐，因为主轴是垂直的，横轴是水平的。

You can also reverse the order of the flex items vertically with flex-direction: column-reverse:
你也可以用 **flex-direction: column-reverse ：**reverse

![image-20251219152339995](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219152339995.png)

CSS flexbox is a powerful layout model that provides a flexible and efficient way to arrange elements within a container. By understanding the key concepts of flex containers, flex items, and the various flex properties, you can create dynamic and responsive websites that adapt to different screen sizes and orientations.
**CSS Flexbox 是一个强大的布局模型**，**提供了一种灵活高效的方式来在容器内排列元素**。通过理解灵活容器、弹性物品及各种弹性属性的关键概念，你可以创建动态且响应式的网站，适应不同的屏幕尺寸和方向。

### 2、有哪些常见的弹性特性，它们是如何工作的？ Common Flex Properties

Flex properties are properties that you can apply to flex containers to determine the distribution of child elements. We'll cover some of the most commonly used ones: flex-wrap, justify-content, and align-items.
**Flex  properties属性是你可以应用到 Flex containers容器上来确定子元素分布的属性。**

我们将介绍一些最常用的：**flex-wrap、justify-content 和 align-items。**

Let's start with flex-wrap. This property determines how flex items are wrapped within a flex container to fit the available space. flex-wrap can take three possible values: nowrap, wrap, and wrap-reverse. nowrap is the default value—flex items won't be wrapped onto a new line, even if their width exceeds the container's width.

#### ①flex-wrap弹性缠绕

**我们先从flex-wrap弹性缠绕开始**。

**该特性决定了 flex items弹性物品如何wrapped包裹在flex container灵活容器内以适应可用空间**。

**flex-wrap 可以取三种可能的值：nowrap、wrap 和 wrap-reverse** 。

**nowrap 是默认值**——**即使 Flex 项目的宽度超过容器宽度，也不会被包裹到新行**。

In the code below, we have three div elements. Let's focus on the width. The main container bordered in red has a width of 200px, while its three child div elements combined have a width of 240px (80px each):
在下面的代码中，我们有三个 div 元素。我们先关注宽度 。红色边框的主容器宽度为 200px，而其三个子 div 元素的宽度为 240px（ 每个 80px）：

```CSS
main {
  width: 200px;
  display: flex;
  border: 2px solid red;
}

div {
  width: 80px;
  height: 50px;
}
```

The width of the div elements exceeds the width of their container, but by default they will be shrunk to fit the available space. If you do want to wrap them when they exceed the width of their container, you can set flex-wrap: wrap on the flex container:
**div 元素的宽度超过容器宽度，但默认情况下会被缩小以适应可用空间**。

**如果你想在它们超过容器宽度时包裹它们，可以设置 flex-wrap：wrap在 flex 容器上**：

![image-20251219152948699](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219152948699.png)

![image-20251219153133381](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219153133381.png)

```CSS
main {
  width: 200px;
  display: flex;
  flex-wrap: wrap;
  border: 2px solid red;
}

div {
  width: 80px;
  height: 50px;
}
```

The div elements will be rearranged in rows when they exceed the width of their container. You can wrap flex items in reverse order with flex-wrap: wrap-reverse. The flex-flow property is a shorthand property for flex-direction and flex-wrap. In this example, we set flex-direction to column and flex-wrap to wrap-reverse:
**当 div 元素超过容器宽度时，它们会被重新排列成行**。

你可以用 flex-wrap：wrap-reverse，反向包裹 flex 商品。

**flex-flow 性质是 flex-direction 和 flex-wrap 的简写性质**。（  flex-flow: column wrap-reverse;）

在这个例子中，我们将 flex-direction 设置为列 ，flex-wrap 设置为 wrap-reverse：

#### ②justify-content正当性内容

Great. Now let's talk about justify-content. justify-content aligns the child elements along the main axis of the flex container. If you assign the value flex-start to justify-content, the flex items will be aligned to the start of the main axis. This could be horizontal or vertical:
太好了。现在我们来谈谈正当性内容justify-content 。

**Justify-Content 将子元素沿 Flex 容器的主轴对齐**。

**如果你把 flex-start 赋值到 justify-content，flex 项目会对齐到主轴的起点**。这可以是水平的，也可以是垂直的：

```CSS
main {
  display: flex;
  justify-content: flex-start;
  border: 2px solid red;
}
```

With justify-content: flex-end, flex items are aligned to the end of the main axis, horizontally or vertically.
在 **justify-content： flex-end** 中，**flex 项目会水平或垂直对齐到主轴的末端**。

```CSS
main {
  display: flex;
  justify-content: flex-end;
  border: 2px solid red;
}
```

![image-20251219153719045](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219153719045.png)

To center the flex items along the main axis, you can use justify-content: center.
要将 flex 项目沿主轴置中，可以使用 **justify-content： center**。

```CSS
main {
  display: flex;
  justify-content: center;
  border: 2px solid red;
}
```

To distribute the elements evenly along the main axis, you can use justify-content: space-between. This will add some space between the flex items if needed.
为了沿主轴均匀分布元素，可以使用 **justify-content: space-between** 。如果需要，这样可以增加弹性物品之间的空间。

```CSS
main {
  display: flex;
  justify-content: space-between;
  border: 2px solid red;
}
```

![image-20251219153818340](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219153818340.png)

justify-content: space-around distributes flex items evenly within the main axis, adding a space before the first item and after the last item. This additional space is half of the space between each pair of adjacent items. If there's only one item to distribute, it will be centered.
**Justify-Content：Space-Around** 在主轴上均匀分布弹性项目，在第一个项目前和最后一个项目后添加一个空格。

**这个额外的空间是每对相邻物品之间间距的一半**。如果只有一个物品需要分发，它会置中。

```CSS
main {
  display: flex;
  justify-content: space-around;
  border: 2px solid red;
}
```

And last but not least, we have justify-content: space-evenly, which distributes the items evenly along the main axis. The space between the items and the space before and after the first and last elements, are exactly the same:
最后但同样重要的是，我们有 justify-content： space-evenly，它将项目均匀分布在主轴上。

**项目之间的空间以及前后元素之间的空间完全相同**：

```CSS
main {
  display: flex;
  justify-content: space-evenly;
  border: 2px solid red;
}
```

![image-20251219154021332](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219154021332.png)

#### ③align-items

Great. Now you know how to distribute flex items along the main axis. But you may also want to distribute them along the cross axis. Remember that the cross axis is perpendicular to the main axis. You can do this with the align-items property. To center the items along the cross axis, you just need to add align-items: center to the flex container:
**太好了。现在你知道如何沿主轴分布灵活物品了**。

**但你也可以把烟雾沿横轴分布**。**记住，横轴与主轴垂直**。

**你可以用 align-items 属性来实现这一点**。

**要将物品沿横轴置中，只需在 flex 容器中添加 align-items： center：**

```CSS
main {
  height: 300px;
  display: flex;
  align-items: center;
  border: 2px solid red;
}
```

In this example, the flex items are centered along the cross axis, which is vertical by default. If the cross axis is horizontal, they will be centered horizontally instead. In contrast, align-items: flex-start aligns the items to the start of the cross axis:
**在这个例子中，柔性部件沿横轴居中，而该横轴默认是垂直的。如果横轴是水平的，则它们会水平居中**。

相比之下， **align-items: flex-start对齐项目：灵活起始将物品对齐到横轴的起点**：

```CSS
main {
  height: 300px;
  display: flex;
  align-items: flex-start;
  border: 2px solid red;
}
```

![image-20251219154247557](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219154247557.png)

The opposite is align-items: flex-end. This will align flex items to the end of the cross axis, vertically or horizontally.
相反的是对齐物品：弹性端**align-items: flex-end**。 这样可以将柔性物品垂直或水平对齐到横轴末端。

```CSS
main {
  height: 300px;
  display: flex;
  align-items: flex-end;
  border: 2px solid red;
}
```

To stretch the flex items along the cross axis, you can use align-items: stretch. This also works with elements that are automatically sized, such as those without set width or height, or with only a minimum width or height. The flex items will stretch to fill the container in the direction of the cross axis.
**要沿横轴拉伸弯曲物品**，可以使用**对齐物品：拉伸align-items: stretch** 。

这同样适用于自动尺寸的元素，比如没有固定宽度或高度 ，或者只有最小宽度或高度的元素。弹性部件会拉伸，填满容器，朝横轴方向。

```CSS
.container {
  display: flex;
  align-items: stretch;
  border: 2px solid #444;
  height: 200px; 
}

```

![image-20251219154831580](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219154831580.png)

And finally, you can use the align-self property to assign a different alignment on the cross axis to an individual flex item. For example, you can stretch it with **align-self: stretch**.
最后，你可以利用 **align-self** 属性，为单个柔性物品在横轴上分配不同的对齐。例如，你可以用 **align-self： stretch** 来拉伸它。

```CSS
.container {
  display: flex;
  align-items: flex-start; 
  border: 2px solid #444;
  height: 200px; 
}

.box {
  width: 100px;
  border: 1px solid #888;
  background-color: lightblue;
  margin: 4px;
}

.special {
  align-self: stretch; 
  background-color: lightcoral;
}
```

![image-20251219155012630](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219155012630.png)

**align-self对单个柔性物品在横轴上分配不同的对齐**

```CSS
.special {
  align-self: center; center
  background-color: lightcoral;
}
.special {
  align-self: flex-start; flex-start
  background-color: lightcoral;
}
.special {
  align-self: flex-end; 
  background-color: lightcoral;
}
```

![image-20251219155135693](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219155135693.png)

There are other flex properties and values that you can choose from to create the responsive layout that you envision, but these are the most commonly-used ones. With these CSS flex properties and your new knowledge of the CSS flex model, you can start creating responsive layouts to create a smooth and inclusive user experience across devices.
还有其他 flex 属性和值，你可以选择来创建你设想的响应式布局，但这些是最常用的。凭借这些 CSS flex 属性和你对 CSS flex 模型的新了解，你可以开始创建响应式布局，打造跨设备流畅且包容的用户体验。

## 二、Test

### 1、Build a Flexbox Photo Gallery 照片画廊

![image-20251219155532153](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219155532153.png)

Align your .header text in the center. Make the text uppercase using the text-transform property with uppercase as the value.

```CSS
.header{
  text-transform:uppercase全部大写
}
```

To use it, give an element a display property of flex. This will make the element a flex container. Any direct children of a flex container are called flex items.
**使用时，给元素一个显示属性 flex。 这样元件就是一个柔性容器** 。**任何 flex 容器的直接子节点都称为 flex items**。Any direct children of a flex container are called flex items.

Flexbox has a main and cross axis. The main axis is defined by the flex-direction property, which has four possible values:
Flexbox 有主轴和横轴。主轴由柔性-方向性质定义，该性质有四个可能的值：

row (default): horizontal axis with flex items from left to right
行 （默认 ）：水平轴，从左到右排列柔性物品
row-reverse: horizontal axis with flex items from right to left
行反： 水平轴，从右到左排列柔性物品
column: vertical axis with flex items from top to bottom
列 ：垂直轴，从上到下排列柔性物品
column-reverse: vertical axis with flex items from bottom to top
列反转 ：垂直轴，弹性物品从下到上排列



Notice how some of your images have become distorted. This is because the images have different aspect ratios. Rather than setting each aspect ratio individually, you can use the object-fit property to determine how images should behave.
注意你的一些图像已经变形了。这是因为这些图像的宽高比不同。你不必单独设置每个宽高比，**而是使用object-fit物体拟合属性来判断图像应如何表现**。

Give your .gallery img selector the object-fit property and set it to cover. This will tell the image to fill the img container while maintaining aspect ratio, resulting in cropping to fit.
**给你的 .gallery img 选择器赋予 object-fit 属性，并将其设置为覆盖 。这样图像会在保持宽高比的同时填充 img 容器，从而裁剪以适应**。



Your images need some space between them.
你的图片之间需要一些空间。

The gap CSS shorthand property sets the gaps, also known as gutters, between rows and columns. The gap property and its row-gap and column-gap sub-properties provide this functionality for flex, grid, and multi-column layout. You apply the property to the container element.
**间隙gap CSS 速记特性将行和列之间的间隙（也称为沟槽）设置起来**。 **gap间隙属性及其row-gap行间隙和column-gap列间隙**子属性为弹性、网格和多列布局提供了此功能。你把该属性应用到容器元素上。

```CSS
.container::after {
  content: "";
  width: 860px;
}
.gallery::after{
  content:"";
  width:350px;
}
```

![image-20251219163402789](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251219163402789.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Photo Gallery</title>
    <link rel="stylesheet" href="./styles.css">
  </head>
  <body>
    <header class="header">
      <h1>css flexbox photo gallery</h1>
    </header>
    <div class="gallery">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/1.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/2.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/3.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/4.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/5.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/6.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/7.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/8.jpg"alt="">
      <img src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/9.jpg"alt="">
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: sans-serif;
  background: #f5f6f7;
}

.header {
  text-align: center;
  text-transform: uppercase;
  padding: 32px;
  background-color: #0a0a23;
  color: #fff;
  border-bottom: 4px solid #fdb347;
}

.gallery {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 16px;
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px 10px;
}

.gallery img {
  width: 100%;
  max-width: 350px;
  height: 300px;
  object-fit: cover;
  border-radius: 10px;
}

.gallery::after {
  content: "";
  width: 350px;
}

```

### 2、Design a Pricing Plans Layout Page

![image-20251225173243328](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251225173243328.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Pricing Plans Layout Page</title>
    <link href="styles.css" rel="stylesheet">
  </head>
  <body>
    <h1>Pricing Plans</h1>
    <div class="pricing-container">
      <div class="pricing-card basic-plan">
        <h2>Basic</h2>
        <p>$9/month</p>
      </div>

      <div class="pricing-card pro-plan ">
        <h2>Pro</h2>
        <p>$19/month</p>
      </div>

      <div class="pricing-card premium-plan">
        <h2>Premium</h2>
        <p>$29/month</p>
      </div>
    </div>
  </body>
</html>
```

#### （2）CSS

```CSS
.pricing-container{
  display:flex;
  flex-wrap:wrap;
}
.pricing-card{
  display:flex;
  flex-direction:column;
justify-content:space-between;
  border:2px solid black;
  flex:0 0 200px;
}
.basic-plan{
  order:0;
}
.pro-plan{
  order:1;
  flex-grow:2;
}

.premium-plan{
  order:2;

}
```

