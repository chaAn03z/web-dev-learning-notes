# 测试9CSS Flexbox Review

## 一、Review

### 1、Introduction to CSS Flexbox and Flex Model CSS Flexbox 与 Flex 模型介绍

- **Definition**: CSS flexbox is a one-dimensional layout model that allows you to arrange elements in rows and columns within a container.
  **定义** ：**CSS flexbox 是一种一维布局模型，允许你在容器内将元素排列成行和列**。
- **Flex Model**: This model defines how flex items are arranged within a flex container. Every flex container has two axes: the main axis and the cross axis.
  **Flex 模型** ：**该模型定义 Flex 物品在 Flex 容器中的排列方式。每个柔性容器有两个轴线：主轴和横轴**。

### 2、The flex-direction Property 灵活方向性质

- **Definition**: This property sets the direction of the main axis. The default value of flex-direction is row, which places all the flex items on the same row, in the direction of your browser's default language (left to right or right to left).
  **定义** ：该性质决定了主轴的方向。flex-direction 的默认值是 row，它将所有 flex 项目放在同一行，方向对应浏览器默认语言（从左到右或从右到左）。
- **flex-direction: row-reverse;**: This reverses the items in the row.
  **flex-direction： row-reverse;**： 这会反转该行中的物品。
- **flex-direction: column;**: This will align the flex items vertically instead of horizontally.
  **flex-direction： column;**： 这将使 flex 项目垂直对齐，而非水平对齐。
- **flex-direction: column-reverse;**: This reverses the order of the flex items vertically.
  **flex-direction: column-reverse;** ：这会将弹性物品的垂直顺序反转。

### 3、The flex-wrap Property 弹性包裹性质

- **Definition**: This property determines how flex items are wrapped within a flex container to fit the available space. flex-wrap can take three possible values: nowrap, wrap, and wrap-reverse.
  **定义** ：该属性决定了弹性物品如何包裹在灵活容器内以适应可用空间。flex-wrap 可以取三种可能的值：nowrap、wrap 和 wrap-reverse 。

- **flex-wrap: nowrap;**: This is the default value. Flex items won't be wrapped onto a new line, even if their width exceed the container's width.
  **flex-wrap： nowrap;**： 这是默认值。**Flex 物品即使宽度超过容器宽度，也不会被重新包裹到新的行上。**

- **flex-wrap: wrap;**: This property will wrap the items when they exceed the width of their container.
  **flex-wrap： wrap;**： 当物品超过容器宽度时，该属性会对物品进行包裹。

- **flex-wrap: wrap-reverse;**: This property will wrap flex items in reverse order.
  **flex-wrap： wrap-reverse;**： 该属性将使 flex 项目以反向顺序包裹。

- **flex-flow Property**: This property is a shorthand property for flex-direction and flex-wrap.
  **flex-flow 性质** ：该性质是 flex-direction 和 flex-wrap 的简写性质。

  ```css
  flex-flow: column wrap-reverse;
  ```

### 4、The justify-content Property 对齐内容性质

- **Definition**: This property aligns the child elements along the main axis of the flex container.
  **定义** ：该性质将子元素沿柔性容器的主轴对齐。
- **justify-content: flex-start;**: In this case, the flex items will be aligned to the start of the main axis. This could be horizontal or vertical.
  **justify-content： flex-start;**： 此时，**flex 项将对齐到主轴的起点。这可以是水平或垂直**。
- **justify-content: flex-end;**: In this case, the flex items are aligned to the end of the main axis, horizontally or vertically.
  **justify-content： flex-end;**： 此时，**flex 项与主轴末端水平或垂直对齐**。
- **justify-content: center;**: This centers the flex items along the main axis.
  **justify-content： center;**： 此功能将弹性项沿主轴居中。
- **justify-content: space-between;**: This will distribute the elements evenly along the main axis.
  **justify-content: space-between;** 这样可以均匀分布元素沿主轴。
- **justify-content: space-around;**: This will distribute flex items evenly within the main axis, adding a space before the first item and after the last item.
  **justify-content: space-around;** ：这将使弹性物品在主轴上均匀分布，在第一个物品前后各增加一个空格。
- **justify-content: space-evenly;**: This will distribute the items evenly along the main axis.
  **justify-content: space-evenly;** ：这将使物品沿主轴均匀分布。

### 5、The align-items Property 对齐项属性

- **Definition**: This property is used to distribute items along the cross axis. Remember that the cross axis is perpendicular to the main axis.
  **定义** ：该属性用于沿横轴分配物品。记住，横轴与主轴垂直。
- **align-items: center;**: This is used to center the items along the cross axis.
  **align-items： center;**： 用于沿横轴置中。
- **align-items: flex-start;**: This aligns the items to the start of the cross axis.
  **align-items： flex-start;**： 将物品对齐到横轴的起点。
- **align-items: stretch;**: This is used to stretch the flex items along the cross axis.
  **对齐项：拉伸;**： 用于沿横轴拉伸弹性项。

## 二、Test

### 1、CSS Flexbox Quiz CSS Flexbox 测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What is the purpose of a one-dimensional layout model like Flexbox?
  像 Flexbox 这样的一维布局模型的目的是什么？

  To handle layout in two dimensions, both rows and columns at the same time.
  为了处理二维布局，同时处理行和列。

  Incorrect. 不對。

  To create 3D transforms and complex animations on page elements.
  在页面元素上创建 3D 变换和复杂动画。

  To control the stacking order of positioned elements using `z-index`.
  利用 `z 指标`控制定位元素的堆叠顺序。

  To lay out items along a single line or axis, either as a row or as a column.
  可以将项目按单一线或一条轴排列，无论是行还是列。

  Correct! 正确！

- 2.

  Which CSS property will align all the flex items to the right side of the `.container` element?
  哪个 CSS 属性会把所有 flex 项目对齐到 `.container` 元素的右侧？

  ```css
  .container {
    display: flex;
    flex-direction: row;
  }
  ```

  `justify-content: space-between;`

  `align-items: flex-end;`

  `justify-content: flex-start;`

  `justify-content: flex-end;`

  Correct! 正确！

- 3.

  What are the two axes that define the direction of item layout in the Flex Model?
  在 Flex 模型中，定义物品布局方向的两个轴是什么？

  The horizontal axis and the vertical axis.
  水平轴和垂直轴。

  The x-axis and the y-axis.
  横轴和纵轴。

  The main axis and the cross axis.
  主轴和横轴。

  Correct! 正确！

  The primary axis and the secondary axis.
  主轴和次轴。

- 4.

  Which of the following CSS rules will arrange items in a vertical column and also center them horizontally within their container?
  以下哪条 CSS 规则能将物品排列成垂直列，并且在容器内水平居中？

  

  `.container {  display: flex;  flex-direction: row;  justify-content: center; } `

  

  `.container {  display: flex;  flex-direction: column;  justify-content: center; } `

  

  `.container {  display: flex;  flex-direction: column;  align-items: center; } `

  Correct! 正确！

  

  `.container {  display: flex;  flex-direction: row;  align-items: center; } `

- 5.

  What is the main purpose of the `flex-wrap` property?
  `Flex-wrap` 特性的主要用途是什么？

  It aligns flex items along the main axis of the container.
  它会将弹性部件沿集装箱的主轴对齐。

  It sets the direction that flex items are placed in the flex container.
  它设定了 Flex 物品放入 Flex 容器的方向。

  It aligns flex items along the cross axis of the container.
  它将弹性物品沿集装箱的横轴对齐。

  It determines if flex items should wrap onto new lines to fit available space.
  它决定弹性物品是否应该包裹到新的线上以适应可用空间。

  Correct! 正确！

- 6.

  What is the default behavior of the `flex-wrap: nowrap;` declaration?
  flex-wrap 的默认行为是什么 `：nowrap;` 声明？

  It forces flex items to wrap onto a new line if they are too wide for the container.
  如果弹性物品太宽，它会强制绕到新的绳子上。

  It forces flex items to remain on a single line, even if they overflow the container.
  它强制软性物品保持在同一条线上，即使它们溢出了容器。

  Correct! 正确！

  It prevents the flex container from being larger than its parent element.
  它防止柔性容器大于其父元件。

  It wraps items onto a new line, but in the reverse order.
  它会将物品包裹到新行，但顺序相反。

- 7.

  Which CSS property is a shorthand for setting both the `flex-direction` and `flex-wrap` properties at once?
  哪个 CSS 属性可以同时设置 `flex-方向`和 `flex-wrap` 属性？

  `flex-box`

  `flex-align`

  `flex-container`

  `flex-flow`

  Correct! 正确！

- 8.

  What is the effect of setting `flex-direction: column-reverse;` on a flex container?
  在软性容器上放置 `flex-direction: column-reverse;` 会有什么影响？

  It reverses the items in a row, but keeps them on a single line.
  它会将物品顺序反转，但保持在同一行上。

  It arranges items horizontally from right to left.
  它将物品从右向左水平排列。

  It arranges items vertically from top to bottom.
  它将物品从上到下垂直排列。

  It arranges items vertically in a reverse order from bottom to top.
  它将物品按倒序从下到上竖排排列。

  Correct! 正确！

- 9.

  Which CSS snippet correctly arranges flex items in a vertical column and allows them to wrap onto a new column if they overflow the container's height?
  哪个 CSS 片段能正确地将 flex 项目排列成垂直列，并且如果它们超出容器高度，可以将其包裹到新列上？

  

  `.container {  display: flex;  flex-flow: column wrap; } `

  Correct! 正确！

  

  `.container {  display: flex;  justify-content: center;  align-items: center; } `

  

  `.container {  display: flex;  flex-flow: row wrap; } `

  

  `.container {  display: flex;  flex-direction: column;  flex-wrap: nowrap; } `

- 10.

  Which `justify-content` value aligns all flex items to the end of the container's main axis?
  哪个 `justify-content` 值能把所有 flex 项目对齐到容器主轴的末端？

  `justify-content: flex-end;`

  Correct! 正确！

  `justify-content: end;`

  `justify-content: flex-start;`

  `justify-content: center;`

- 11.

  What is the effect of the following CSS rule on flex items?
  以下 CSS 规则对灵活物品有什么影响？

  ```css
  .container {
    flex-flow: row nowrap;
  }
  ```

  Items are arranged in a column and will overflow if they don't fit.
  物品被列成一列，如果不合适就会溢出。

  Items are arranged in a column and will wrap to a new column.
  项目被排列成一列，并会换行到新的列。

  Items are arranged in a row and will overflow the container if they don't fit.
  物品排成一排，如果放不下会溢出容器。

  Correct! 正确！

  Items are arranged in a row and will wrap to a new row.
  物品会排成一行，并会包裹到新的一行。

- 12.

  How does `justify-content: space-evenly;` align flex items?[ 重试 错误原因](javascript:void(0))

  ```css
  .container {
    display: flex;
    justify-content: space-evenly;
  }
  ```

  Items have equal space between them and at both ends of the container.
  物品之间以及容器两端的间距相等。

  Correct! 正确！

  Items are packed together in the center of the container.
  物品被集中在集装箱中央。

  Items are pushed to the right side of the container, with equal spacing between them.
  物品被推到容器的右侧，保持等距。

  Items are evenly spaced, with no space at the start or end.
  物品间距均匀，起点和结尾都没有空隙。

- 13.

  Which property would you use to vertically center items when `flex-direction: row;` is set?
  当 `flex-direction： row;` 是设置时，你会用哪个属性来垂直居中物品？

  `text-align: center;`

  `vertical-align: middle;`

  `justify-content: center;`

  `align-items: center;`

  Correct! 正确！

- 14.

  What does the `flex-start` value for the `justify-content` property do?
  `justify-content` 属性的`弹性启动`值是做什么的？

  It stretches items to fill the container's main axis.
  它会拉伸物品以填满容器的主轴线。

  It centers all the items along the main axis.
  它会把所有物品都按主轴置中。

  It aligns items to the beginning of the container's main axis.
  它会将物品对齐到容器主轴的起点。

  Correct! 正确！

  It aligns items to the start of the cross axis.
  它会将物品对齐到横轴的起点。

- 15.

  How would you set up a flex container to arrange its items from right-to-left on a single line, and also position them at the top of the container?
  你会如何设置一个柔性容器，将物品从右到左排列成一条单线，同时又将它们放置在容器顶部？

  

  `.container {  display: flex;  flex-wrap: wrap-reverse;  align-items: flex-start; } `

  

  `.container {  display: flex;  flex-direction: row-reverse;  align-items: center; } `

  

  `.container {  display: flex;  flex-direction: column-reverse;  align-items: flex-start; } `

  

  `.container {  display: flex;  flex-direction: row-reverse;  align-items: flex-start; } `

  Correct! 正确！

- 16.

  Which of the following is a valid declaration for the `flex-flow` property?
  以下哪一项是 `flex-flow` 性质的有效声明？

  `flex-flow: row space-between;`

  `flex-flow: column reverse;`

  `flex-flow: center wrap;`

  `flex-flow: column wrap-reverse;`

  Correct! 正确！

- 17.

  Which of the following CSS rules will result in flex items being centered horizontally and stretched vertically to fill the height of the container?
  以下哪条 CSS 规则会导致弹性物品水平居中并垂直拉伸以填满容器高度？

  

  `.container {  display: flex;  justify-content: flex-start;  align-items: stretch; } `

  

  `.container {  display: flex;  justify-content: stretch;  align-items: center; } `

  

  `.container {  display: flex;  justify-content: center;  align-items: stretch; } `

  Correct! 正确！

  

  `.container {  display: flex;  justify-content: center;  align-items: center; } `

- 18.

  What effect does `align-items: stretch;` have when `flex-direction` is set to `column`?
  当 `flex-direction` 设置为`列`时，`align-items： stretch;` 会有什么效果？

  It stretches items vertically to match the tallest item.
  它会让物品垂直拉伸，以匹配最高的物品。

  It has no effect when the direction is `column`.
  当方向是`列`时，它没有影响。

  It stretches items vertically to fill the container's height.
  它会垂直拉伸物品以填满容器高度。

  It stretches items horizontally to fill the container's width.
  它会将物品水平拉伸以填满容器的宽度。

  Correct! 正确！

- 19.

  If you want to reverse the order of items in a horizontal row, which declaration should you use?
  如果你想反转水平行中物品的顺序，应该用哪个声明？

  `flex-wrap: wrap-reverse;`

  `flex-direction: column-reverse;`

  `flex-direction: row-reverse;`

  Correct! 正确！

  `flex-direction: reverse-row;`

- 20.

  Which value of `align-items` will position items at the top of a container whose `flex-direction` is `row`?
  哪个对`齐项`值会将物品放在一个弹性`方向`为`行`的容器顶部？

  `align-items: stretch;`

  `justify-content: flex-start;`

  `align-items: flex-start;`

  Correct! 正确！

  `align-items: top;`

You have 19 out of 20 questions correct.
你20题中有19题答对了。

## 三、Certification Project

### 1、※Bulid a Page of Playing Cards※

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Playing Cards</title>
  <link href="styles.css" rel="stylesheet">

</head>

<body>
  <main id="playing-cards">
    <div class="card">
      <div class="left">2</div>
      <div class="middle">♥</div>
      <div class="right">2</div>
    </div>
    <div class="card">
      <div class="left">1</div>
      <div class="middle">♥</div>
      <div class="right">1</div>
    </div>
    
    <div class="card">
      <div class="left">3</div>
      <div class="middle">♥</div>
      <div class="right">3</div>
    </div>
  </main>
</body>

</html>
```



#### （2）CSS

```CSS
#playing-cards{
  display:flex;
  flex-direction:row;
  flex-wrap:wrap;
  justify-content:center;
  gap:20px;
}

.card{
  display:flex;
  flex-direction:row;
  width:137px;
  height:200px;
  color:white;
  border-radius:5px;
  background-color:midnightblue;
  justify-content:space-between;
}

.left{
  display:flex;
  align-self:flex-start;
}
.middle{
  flex-direction:column;
  display:flex;
  align-self:center;
  
}
.right{
  display:flex;
  align-self:flex-end;
}
```

