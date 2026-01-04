# 12 Poitioning定位

## 一、Understanding How to Work with Floats and Positioning in CSS浮点和定位

### 1、使用浮点的常见用例有哪些？它们是如何工作的？

Floats in CSS are a technique originally designed to allow text to wrap around an element, such as an image. Over time, however, developers found new ways to use floats, applying them to layout design in creative ways. While modern layout methods like Flexbox and Grid are now more commonly used, understanding floats is still important, especially when working with older code or needing to achieve specific layout effects.
**CSS 中的浮点Floats元最初设计用于允许文本环绕元素，例如图像**。

然而，随着时间推移，开发者发现了新的floats运用方法，并以创造性的方式将其应用于布局设计中。

**虽然现代布局方法如 Flexbox 和 Grid 现在更为常用，但理解浮点数依然很重要，尤其是在处理旧代码或需要实现特定布局效果时**。

When an element is floated, it's taken out of the normal document flow and pushed to the left or right of its container. The content that follows will wrap around the floated element, filling the remaining space. One classic use is wrapping text around images, where an image is floated to one side, and text wraps around it. This technique is still widely used, especially in articles and blogs where images need to be placed alongside text. Here is the code example:
**当元素浮动时，它会从正常的文档流程中被移除，推到容器的左侧或右侧。接下来的内容会包裹浮点元素，填补剩余空间**。

**一个经典的用法是将文本包裹在图像上，即将图像漂浮到一侧，文本围绕其展开**。

这种技术仍然被广泛使用，尤其是在需要将图片与文本并置的文章和博客中。以下是代码示例：

```CSS
.container {
  border: 1px solid black;
  padding: 10px;
}

img {
  float: left;
  margin-right: 20px;
}
```

![image-20251223212459778](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223212459778.png)

In the above example, the container doesn't wrap around the floated image. The image is out of the normal document flow, and the container collapsed to zero height because it doesn't "see" the floated children elements.
**在上面的例子中，容器没有包裹浮点图像。图片不符合正常文档流程，容器也因为没有“看到”浮动的子元素而折叠到零高度**。

Floats were also popular for creating multi-column layouts before Flexbox and Grid became widespread. By floating elements next to each other, developers could create columns that aligned horizontally. However, when using floats, it's important to handle the problem of collapsing parent elements when their child elements are floated. The clearfix technique solution is applied to the class container element to fix this issue.
**在 Flexbox 和 Grid 普及之前，浮点也曾被用于创建多列布局**。**通过将元素并排漂浮，开发者可以创建水平对齐的列**。

**然而，使用 float 时，处理父元素在子元素被 float 时导致其崩溃的问题非常重要**。**Clearfix 技术的解决方案应用到类容器元素中以解决这个问题**。

```CSS
.container {
  border: 1px solid black;
}

/* Clearfix CSS */
.container::after {
  content: "";  
  display: block;
  clear: both;
}

img {
  float: left;
  margin-right: 20px;
}
```

![image-20251223212740118](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223212740118.png)

- ::after is a pseudo-element that adds an invisible block after the content of the container.
  **：：after 是一个伪元素，在容器内容后面添加一个看不见的块**。
- content: "" ensures the pseudo-element is present but doesn’t display any content.
  **内容：“” 确保伪元素存在但不显示任何内容**。
- display: block makes the pseudo-element a block-level element.
  **显示：块使伪元素成为块级元素。**
- clear: both ensures the pseudo-element clears both sides of any floated elements above it.
  清除：两者都确保伪元素清除其上方浮动元素的两侧。

In the above example, we've added a new paragraph element to make the collapse more noticeable. Because the paragraph remains in the normal document flow, the container expands just enough to wrap around it. Then, we apply the clearfix technique to fix the collapse and make the container's border display correctly. You can try removing the clearfix rule to see the container collapse again.
**在上面的例子中，我们添加了一个新的段落元素，使折叠更明显**。

**由于段落保持在正常的文档流程中，容器会稍微扩展到足以环绕段落的部分**。

**然后，我们应用 clearfix 技术修复折叠，使容器边界正确显示**。**你可以尝试取消 Clearfix 规则，看看容器再次塌陷**。

The clearfix technique ensures the parent element wraps around its floated children properly. Clearfix forces the parent container to "see" the floated child elements by adding a clear property after the floated content.
**clearfix 技术确保父元素能正确包裹其浮动子元素**。**Clearfix 通过在浮点内容后添加 clear 属性，强制父容器“看到”浮点子元素**。

While floats are no longer the go-to method for complex layouts due to more modern techniques like Flexbox and Grid, they still play an essential role in certain scenarios. Whether you're wrapping text around images or working on legacy projects, understanding how floats work and how to clear them properly is key to maintaining well-structured and responsive layouts.
**虽然由于 Flexbox 和 Grid 等现代技术的普及，浮点已不再是复杂布局的首选方法，但在某些场景中它们仍然发挥着重要作用**。

**无论你是在将文字包裹在图片上，还是处理遗留项目，理解浮点的工作原理以及如何正确清除它们，都是保持结构良好且响应灵敏布局的关键**。

### 2、什么是相对位置 Relative Positioning，它与默认的静态位置Default Static Positioning有何不同？

In CSS, positioning allows us to control how elements are laid out on a page. Two common types of positioning are static positioning and relative positioning. By default, elements are statically positioned. This means they follow the normal flow of the document, one after another, from top to bottom, left to right.
**在 CSS 中，定位让我们能够控制元素在页面上的布局。两种常见的定位类型是静态定位和相对定位**。

**默认情况下，元素是静态定位的。这意味着他们按照文档的正常流程，从上到下，从左到右依次**。

Static positioning is the default for all elements and doesn't need any special declaration in CSS. You won’t notice anything different when using static positioning because it just keeps elements where they naturally occur in the document. Here is an example of a paragraph using default static positioning:
**Static positioning静态定位是所有元素的默认配置，不需要在 CSS 中做任何特殊声明**。

**使用静态定位时你不会注意到有什么不同，因为它只是让元素保持在文档中自然出现的位置**。这里有一个使用默认静态位置的段落示例：

```HTML
<p>This paragraph is statically positioned.</p>
```

When rendered in the browser, this paragraph will appear in its natural position, following the normal document flow. No special styling is applied to move it, and it remains where it would naturally appear in the layout.
**在浏览器中渲染时，该段落将以自然位置显示，遵循正常的文档流程**。

**没有特殊样式来移动它，它会保持在布局中自然出现的位置**。

Relative positioning, on the other hand, allows an element to be shifted from its normal position without disrupting the flow of the document. Think of it as moving the element from its default static position by giving it new coordinates. Here is how you might apply relative positioning:
**而相对位置则允许元素从正常位置移动而不破坏文档的流程**。

**可以把它看作是通过赋予元素新的坐标，将元素从默认静止位置移动**。以下是你可以应用相对位置的方法：

```CSS
<link rel="stylesheet" href="styles.css">
<p class="relative">This paragraph is positioned relatively.</p>

body {
  border: solid 1px black;
}

.relative {
  position: relative;
  top: 30px;
  left: 30px;
}
```

In this example, the paragraph will appear 30px down and 30px to the right from its original position. However, the space it would have occupied in the normal flow remains preserved. Relative positioning is very useful when you want to move an element slightly without affecting the rest of the layout.
在这个例子中，段落会显示在原位向下 30 像素 ，右侧 30 像素 。然而，它在正常流速中所占用的空间仍然保留。**当你想稍微移动一个元素而不影响布局的其他部分时，相对位置非常有用**。

### 3、什么是绝对定位，它是如何工作的？Absolute Positioning

Absolute positioning allows you to take an element out of the normal document flow, making it behave independently from other elements. When an element is positioned absolutely, it is placed in its own layer, completely separate from everything else in the layout. This makes it useful for creating floating UI features such as modals, tooltips, or dropdown menus, which can overlap other elements on the page.
**绝对定位允许你将某个元素从正常的文档流程中移除，使其独立于其他元素表现**。

**当元素被完全定位时，它会被放在自己的独立图层中，完全独立于布局中的其他部分**。

这使得它适合创建浮动的 UI 功能，如模态、工具提示或下拉菜单，这些功能可能与页面上的其他元素重叠。

For example, setting top: 30px and left: 30px will move the element 30px away from the top and left edges of the containing block. Here's an example of how to apply absolute positioning to an element in CSS:
例如，将顶部：30px 和左：30px，会使元素从包含方块的顶部和左边移动 30px。以下是如何在 CSS 中将绝对定位应用于元素的一个示例：

![image-20251223215222587](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223215222587.png)

```CSS
body {
  background-color: #eeeeee;
}

.positioned {
  position: absolute;
  top: 30px;
  left: 30px;
  background-color: coral;
}
```

When this code is applied, the element will be removed from the normal document flow and placed 30px away from the top and left of its containing block.
**应用该代码后，元素将从正常文档流程中移除，并放置在其包含块顶部和左侧 30 像素处**。

Absolute positioning can be especially helpful for creating elements that are meant to float over the rest of the content, like overlays or modal windows. However, since the element is removed from the document flow, it can also create gaps or cause other elements to collapse together if not handled properly.
**绝对定位对于创建那些需要悬浮在其他内容上的元素尤其有用，比如叠加层或模态窗口**。

**然而，由于该元素被从文档流程中移除，如果处理不当，也可能造成空隙或导致其他元素合并**。

### 4、什么是固定和粘性定位Fixed and Sticky Positioning，它与绝对定位Absolute Positioning有何不同？

Fixed and sticky positioning are two important CSS positioning strategies, each offering distinct behaviors compared to absolute positioning. When an element is positioned with position: fixed, it is removed from the normal document flow and placed relative to the viewport, meaning it stays in the same position even when the user scrolls. This is often used for elements like headers or navigation bars that need to remain visible at all times. For example, if you want a heading to stay fixed at the top of the page, you can use the following code:
固定定位和粘性定位是两种重要的 CSS 定位策略，各自表现出与绝对定位截然不同的行为。

**当元素被定位为 position： fixed 时，它会从正常文档流程中移除，并相对于视口放置，这意味着即使用户滚动，它仍保持不变**。

**这通常用于像标题或导航栏这样需要始终保持可见的元素**。例如，如果你希望标题保持在页面顶部，可以使用以下代码：

```CSS
body {
  margin: 0;
  padding-top: 60px;
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

h1 {
  position: fixed;
  top: 0;
  width: 500px;
  background: white;
  padding: 10px;
  border-bottom: 2px solid #ccc;
}

p {
  max-width: 600px;
  margin: 20px auto;
}
```

![image-20251223215545611](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223215545611.png)

In this example, the h1 element will stick to the top of the viewport, and even when the user scrolls, it will remain in place. This is especially useful for creating persistent UI elements, like sticky headers or always-visible navigation.
**在这个例子中，h1 元素会粘在视口顶部，即使用户滚动，它依然保持原位**。

这对于**创建持久的界面元素尤其有用，比如置顶页眉或始终可见的导航**。

position: sticky behaves as a hybrid between relative and fixed positioning. Initially, the element behaves as though it's positioned relatively, staying within the flow of the document. However, once the user scrolls the element past a certain point, it "sticks" to the viewport (usually the top) and behaves as though it is fixed. This is great for creating elements like sticky navigation bars, which only become fixed once the user scrolls to a certain position. Here's how you can apply sticky positioning:
**position: sticky位置：粘性表现为相对位置和固定位置的混合体**。**起初，元素表现得像是相对位置，保持在文档的流畅中**。

**然而，一旦用户将元素滚动过某个点，它就会“粘附”在视口（通常是顶部），表现得好像是固定的fixed**。这非常适合创建诸如置顶导航栏等元素，只有用户滚动到某个位置后才会固定。以下是你如何应用粘性定位的方法：

```CSS
h1 {
  position: sticky;
  top: 30px;
  left: 30px;
}
```

![image-20251223215905321](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223215905321.png)

In this example, the h1 element will behave normally until the user scrolls it 30px away from the top, at which point it will "stick" to the top of the viewport.
在这个例子中，h1 元素会正常表现，直到用户将其从顶部滚动 30 像素 ，这时它会“粘”在视口顶部。

Here are some key differences between absolute, fixed and sticky positioning:
以下是绝对定位、固定定位和粘性定位的一些关键区别：

- Absolute positioning removes an element from the document flow and positions it relative to the nearest positioned ancestor, or the initial containing block if none exists. The element stays in that position regardless of scrolling.
  **绝对定位法是从文档流程中移除一个元素，并将其相对于最近的祖先，或者如果不存在，则与初始包含块进行定位**。**无论如何滚动，元素都会保持在该位置**。
- Fixed positioning also removes the element from the document flow but fixes it relative to the viewport, meaning it will stay visible in the same spot even as the page is scrolled.
  **固定位置还会将该元素从文档流中移除，但相对于视口固定，这意味着即使页面滚动，它仍会保持在同一位置可见**。
- Sticky positioning keeps the element in the normal flow initially but allows it to stick in place after scrolling past a defined threshold.
  **粘性定位最初保持元素在正常流程中，但滚动超过定义阈值后仍能保持固定**。

These strategies allow you to create layouts that include floating elements, sticky headers, and more dynamic UI components, enhancing user experience by making important information always accessible.
这些策略允许你创建包含浮动元素、粘性页眉和更动态界面组件的布局，通过让重要信息始终可访问来提升用户体验。

### 5、什么是 Z-index 属性，它如何控制定位元素的堆叠？

The z-index property in CSS is used to control the vertical stacking order of positioned elements that overlap on the page. When multiple elements are stacked on top of each other, the z-index value determines which element appears on top. The higher the z-index value, the closer the element is to the viewer, while lower values place the element farther back in the stack.
CSS 中的 z 索引属性用于控制页面上重叠元素的垂直堆叠顺序。

**当多个元素叠加在一起时，z-指标值决定了哪个元素出现在顶部**。**z 指数越高，元素离查看器越近;值越低，元素在堆栈中越靠后。**

However, the z-index only works on elements that are positioned, which means the element must have a position value other than static, such as relative, absolute, or fixed. The default z-index value is auto, which places the element in the default stacking order. Let's take a look at an example with three boxes:
**然而，z-指标仅适用于已定位的元素，这意味着该元素必须具有非静态的位置值，如相对 、 绝对或固定** 。**默认的 z-index 值是 auto，这也就是将元素置于默认堆叠顺序中**。让我们来看一个有三个方框的例子：

```CSS
<div class="container">
  <div class="box1">Box 1</div>
  <div class="box2">Box 2</div>
  <div class="box3">Box 3</div>
</div>
```

```CSS
.container {
  position: relative;
  width: 300px;
  height: 300px;
  border: 1px solid black;
}

.box1 {
  position: absolute;
  z-index: 1;
  background: lightcoral;
  top: 20px;
  left: 20px;
  width: 100px;
  height: 100px;
}

.box2 {
  position: absolute;
  z-index: 3;
  background: gold;
  top: 40px;
  left: 40px;
  width: 100px;
  height: 100px;
}

.box3 {
  position: absolute;
  z-index: 2;
  background: lightgreen;
  top: 60px;
  left: 60px;
  width: 100px;
  height: 100px;
}
```

![image-20251223220605324](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223220605324.png)

For the container, the positioning will be set to relative and all of the boxes nested inside will be set to absolute positioning. Each box has a different value for the z-index which results in the boxes being layered on top of each other.
**对于容器container，位置设置为相对relative ，所有嵌套的盒子都设置为绝对位置。**

**每个方块的 z-index 值不同，因此这些方块会叠加在一起。**

You can think of z-index as a way to create layers on a webpage, and elements with higher z-index values will be placed above those with lower values. This is especially useful for controlling how overlapping elements behave in complex layouts, such as modals, pop-ups, or tooltips.
**你可以把 z-index 看作是在网页上创建图层，z-index 高的元素会放在低 z-index 的元素之上**。这对于控制复杂布局中重叠元素的行为尤其有用，比如模态、弹出窗口或工具提示。

## 二、实践

### 1、Build a Cat Painting 猫咪画像

![image-20251223221058633](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223221058633.png)



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>fCC Cat Painting</title>
    <link rel="stylesheet" href="./styles.css">
</head>
<body>
    <main>
      <div class="cat-head">
        <div class="cat-ears">
          <div class="cat-left-ear">
            <div class="cat-left-inner-ear"></div>
          </div>
          <div class="cat-right-ear">
            <div class="cat-right-inner-ear"></div>
          </div>
        </div>

        <div class="cat-eyes">
          <div class="cat-left-eye">
            <div class="cat-left-inner-eye"></div>
          </div>
          <div class="cat-right-eye">
            <div class="cat-right-inner-eye"></div>
          </div>
        </div>
        
        <div class="cat-nose"></div>

        <div class="cat-mouth">
          <div class="cat-mouth-line-left"></div>
          <div class="cat-mouth-line-right"></div>
        </div>

        <div class="cat-whiskers">
          <div class="cat-whiskers-left">
            <div class="cat-whisker-left-top"></div>
            <div class="cat-whisker-left-middle"></div>
            <div class="cat-whisker-left-bottom"></div>
          </div>
          <div class="cat-whiskers-right">
            <div class="cat-whisker-right-top"></div>
            <div class="cat-whisker-right-middle"></div>
            <div class="cat-whisker-right-bottom"></div>
          </div>
        </div>

      </div>
    </main>
</body>
</html>
```



#### （2）CSS

```CSS
* {
  box-sizing: border-box;
}

body {
  background-color: #c9d2fc;
}

.cat-head {
  position: absolute;
  right: 0;
  left: 0;
  top: 0;
  bottom: 0;
  margin: auto;
  background: linear-gradient(#5e5e5e 85%, #45454f 100%);
  width: 205px;
  height: 180px;
  border: 1px solid #000;
  border-radius: 46%;
}

.cat-left-ear {
  position: absolute;
  top: -26px;
  left: -31px;
  z-index: 1;
  border-top-left-radius: 90px;
  border-top-right-radius: 10px;
  transform: rotate(-45deg);
  border-left: 35px solid transparent;
  border-right: 35px solid transparent;
  border-bottom: 70px solid #5e5e5e;
}

.cat-right-ear {
  position: absolute;
  top: -26px;
  left: 163px;
  z-index: 1;
  transform: rotate(45deg);
  border-top-left-radius: 90px;
  border-top-right-radius: 10px;
  border-left: 35px solid transparent;
  border-right: 35px solid transparent;
  border-bottom: 70px solid #5e5e5e;
}

.cat-left-inner-ear {
  position: absolute;
  top: 22px;
  left: -20px;
  border-top-left-radius: 90px;
  border-top-right-radius: 10px;
  border-bottom-right-radius: 40%;
  border-bottom-left-radius: 40%;
  border-left: 20px solid transparent;
  border-right: 20px solid transparent;
  border-bottom: 40px solid #3b3b4f;
}

.cat-right-inner-ear {
  position: absolute;
  top: 22px;
  left: -20px;
  border-top-left-radius: 90px;
  border-top-right-radius: 10px;
  border-bottom-right-radius: 40%;
  border-bottom-left-radius: 40%;
  border-left: 20px solid transparent;
  border-right: 20px solid transparent;
  border-bottom: 40px solid #3b3b4f;
}

.cat-left-eye {
  position: absolute;
  top: 54px;
  left: 39px;
  border-radius: 60%;
  transform: rotate(25deg);
  width: 30px;
  height: 40px;
  background-color: #000;
}

.cat-right-eye {
  position: absolute;
  top: 54px;
  left: 134px;
  border-radius: 60%;
  transform: rotate(-25deg);
  width: 30px;
  height: 40px;
  background-color: #000;
}

.cat-left-inner-eye {
  position: absolute;
  top: 8px;
  left: 2px;
  width: 10px;
  height: 20px;
  transform: rotate(10deg);
  background-color: #fff;
  border-radius: 60%;
}

.cat-right-inner-eye {
  position: absolute;
  top: 8px;
  left: 18px;
  transform: rotate(-5deg);
  width: 10px;
  height: 20px;
  background-color: #fff;
  border-radius: 60%;
}

.cat-nose {
  position: absolute;
  top: 108px;
  left: 85px;
  border-top-left-radius: 50%;
  border-bottom-right-radius: 50%;
  border-bottom-left-radius: 50%;
  transform: rotate(180deg);
  border-left: 15px solid transparent;
  border-right: 15px solid transparent;
  border-bottom: 20px solid #442c2c;
}

.cat-mouth div {
  width: 30px;
  height: 50px;
  border: 2px solid #000;
  border-radius: 190%/190px 150px 0 0;
  border-color: black transparent transparent transparent;
}

.cat-mouth-line-left {
  position: absolute;
  top: 88px;
  left: 74px;
  transform: rotate(170deg);
}

.cat-mouth-line-right {
  position: absolute;
  top: 88px;
  left: 91px;
  transform: rotate(165deg);
}

.cat-whiskers-left div {
  width: 40px;
  height: 1px;
  background-color: #000;
}

.cat-whiskers-right div {
  width: 40px;
  height: 1px;
  background-color: #000;
}

.cat-whisker-left-top {
  position: absolute;
  top: 120px;
  left: 52px;
  transform: rotate(10deg);
}

.cat-whisker-left-middle {
  position: absolute;
  top: 127px;
  left: 52px;
  transform: rotate(3deg);
}

.cat-whisker-left-bottom {
  position: absolute;
  top: 134px;
  left: 52px;
  transform: rotate(-3deg);
}

.cat-whisker-right-top {
  position: absolute;
  top: 120px;
  left: 109px;
  transform: rotate(-10deg);
}

.cat-whisker-right-middle {
  position: absolute;
  top: 127px;
  left: 109px;
  transform: rotate(-3deg);
}

.cat-whisker-right-bottom {
  position: absolute;
  top: 134px;
  left: 109px;
  transform:rotate(3deg);
}
```

### 2、Build a House Painting 房屋画

![image-20251223235506318](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251223235506318.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>House Painting</title>
    <link href="styles.css" rel="stylesheet">
</head>
<body>
    <div id="house">
        <div id="chimney"></div>
        <div id="roof"></div>
        <div id="window-1"></div>
        <div id="window-2"></div>
        <div id="door"></div>
    </div>
</body>
</html>
```



#### （2）CSS

```CSS
*{
  box-sizing:border-box;
}
#house{
  position:relative;
  top:50px;
  width:500px;
  height:400px;
  background-color:pink;
  border-radius:60px;
  border-top-left-radius:110px;
  border-top-right-radius:110px;
  border:8px solid black;
}
#house div{
  position:absolute;
}

#roof{
  top:0;
  left:-5px;
  width:490px;
  height:100px;
  background-color:red;
  border:6px solid black;
  border-top-left-radius:120px;
  border-top-right-radius:120px;
}
#door{
  left:300px;
  bottom:0;
  width:120px;
  height:200px;
  background-color:green;
  border:5px solid black;

}
#window-1,#window-2{
  width:100px;
  height:120px;
  background-color:#a1e1ff;
  border:5px solid black;
}
#window-1{
  top:190px;
  left:50px;
}
#window-2{
  top:190px;
  left:145px;
}
#chimney{
  top:-121px;
  left:90px;
  z-index:-1;
  width:90px;
  height:120px;
  background:brown;
  border:8px solid black;
}
```

