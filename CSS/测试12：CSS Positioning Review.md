# 测试12：CSS Positioning Review 

## 一、Review

### 1、Working With Floats 

- **Definition**: Floats are used to remove an element from its normal flow on the page and position it either on the left or right side of its container. When this happens, the text will wrap around that floated content.
  **定义** ：**浮点用于将元素从页面上的正常流程中移除，并将其放置在容器的左侧或右侧**。当这种情况发生时，文本会环绕浮动的内容。

```css
float: left;
float: right;
```

- **Clearing Floats**: The clear property is used to determine if an element needs to be moved below the floated content. When you have multiple floated elements stacked next to each other, there could be issues with overlap and collapsing in the layouts. So a clearfix hack was created to fix this issue.
  **清除浮点数**： **清除属性用于判断元素是否需要移动到浮动内容以下。当你有多个浮动元素并排堆叠时，可能会出现布局重叠和折叠的问题。于是我们创建了一个 Clearfix 的破解来解决这个问题**。

```css
.clearfix::after {
  content: "";
  display: block;
  clear: both;
}
```

### 2、Static, Relative and Absolute Positioning 静态、相对与绝对定位

- **Static Positioning**: This is the normal flow for the document. Elements are positioned from top to bottom and left to right one after another.
  **静态定位** ：**这是文档的正常流程。元素依次从上到下、从左到右排列**。
- **Relative Positioning**: This allows you to use the top, left, right and bottom properties to position the element within the normal document flow. You can also use relative positioning to make elements overlap with other elements on the page.
  **相对位置** ：这允许你使用顶部 、 左侧、 右侧和底部属性来将元素置于正常文档流程中。你还可以使用相对位置，使元素与页面上的其他元素重叠。

```css
.relative {
    position: relative;
    top: 30px;
    left: 30px;
}
```

- **Absolute Positioning**: This allows you to take an element out of the normal document flow, making it behave independently from other elements.
  **绝对定位** ：这允许你将某个元素从正常的文档流程中移除，使其独立于其他元素表现。

```css
.positioned {
  position: absolute;
  top: 30px;
  left: 30px;
  background-color: coral;
}
```

### 3、Fixed and Sticky Positioning 固定与粘性定位

- **Fixed Positioning**: When an element is positioned with position: fixed, it is removed from the normal document flow and placed relative to the viewport, meaning it stays in the same position even when the user scrolls. This is often used for elements like headers or navigation bars that need to remain visible at all times.
  **固定位置** ：当元素被定位为 position： fixed 时，它会从正常文档流程中移除，相对于视口放置，这意味着即使用户滚动，元素位置也保持不变。这通常用于像标题或导航栏这样需要始终保持可见的元素。

```css
.navbar {
  position: fixed; 
  top: 0; 
  width: 100%; 
}
```

- **Sticky Positioning**: This type of positioning will act as a hybrid between relative and fixed positioning. Initially, the element behaves as though it's positioned relatively, staying within the flow of the document. However, once the user scrolls the element past a certain point, it "sticks" to the viewport (usually the top) and behaves as though it is fixed. This is great for creating elements like sticky navigation bars, which only become fixed once the user scrolls to a certain position.
  **粘性定位** ：这种定位方式介于相对和固定布局之间。起初，元素表现得像是相对位置，保持在文档的流畅中。然而，一旦用户将元素滚动过某个点，它就会“粘附”在视口（通常是顶部），表现得好像是固定的。这非常适合创建诸如置顶导航栏等元素，只有用户滚动到某个位置后才会固定。

```css
.positioned {
  position: sticky;
  top: 30px;
  left: 30px;
}
```

### 4、Working With the z-index Property 运用 z 指数性质

- **Definition**: The z-index property in CSS is used to control the vertical stacking order of positioned elements that overlap on the page.
  **定义：**CSS 中的 z 索引属性用于控制页面上重叠元素的垂直堆叠顺序。

```css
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
```

## 二、Test

### 1、CSS Positioning Quiz CSS 定位测验

- 1.

  Which position value lets you adjust an element's position with top and left while keeping it within the normal document flow?
  哪个位置值允许你调整元素的上下位置 ，同时保持在正常文档流程内？

  position: static;

  position: absolute;

  position: relative;

  position: fixed;

- 2.

  How does an element with position: sticky; initially behave?
  一个位置为粘性（sticky） 的元素，初始表现如何？

  It behaves like a fixed element until a scroll position is reached.
  它表现得像固定元素，直到达到滚动位置。

  It behaves like a relative element until a specified scroll position is met.
  它表现为相对元素，直到达到指定的滚动位置。

  It is always removed from the normal document flow.
  它总是从正常的文档流程中移除。

  It behaves like an absolute element within its parent.
  它表现得像是其父体中的绝对元素。

- 3.

  Which of the following demonstrates a valid and effective use of the z-index property to make .box-two appear on top of .box-one?
  以下哪一项展示了有效且有效地利用 z-index 属性，使 .box-two 出现在 .box-one 之上？

  

  .box-one {  position: absolute;  stack-order: 1; } .box-two {  position: absolute;  stack-order: 2; } 

  

  .box-one {  float: left;  z-index: 1; } .box-two {  float: left;  z-index: 2; } 

  

  .box-one {  position: absolute;  z-index: 1; } .box-two {  position: absolute;  z-index: 2; } 

  

  .box-one {  position: static;  z-index: 2; } .box-two {  position: static;  z-index: 1; } 

- 4.

  What is the z-index property used for in CSS?
  CSS 中 z-index 属性用于什么？

  It controls the horizontal alignment of elements within a flex container.
  它控制柔性容器内元素的水平对齐。

  It defines the spacing between an element's content and its border.
  它定义了元素内容与边界之间的间距。

  It controls the vertical stacking order of positioned elements that overlap.
  它控制重叠元素的垂直堆叠顺序。

  It sets the zoom level of the page.
  它会设定页面的缩放级别。

- 5.

  When you apply top: 10%; to an element with position: fixed;, what is the 10% calculated in relation to?
  当你对位置为固定的元素应用 top： 10% 时，这 10% 是相对于什么计算的？

  The height of the element itself.
  元素本身的高度。

  The height of its parent container.
  其母容器的高度。

  The height of the viewport.
  观景窗的高度。

  The width of the viewport.
  视窗的宽度。

- 6.

  Which of the code examples is a correct use of the z-index property to place an overlay above other content?
  哪些代码示例是正确使用 z-index 属性来在其他内容上叠加的？

  

  .overlay {  position: absolute;  z-index: 10;  background-color: black; } 

  

  .overlay {  display: block;  z-layer: 1;  background-color: black; } 

  

  .overlay {  float: left;  z-index: 2;  background-color: black; } 

  

  .overlay {  z-index: 5;  background-color: black; } 

- 7.

  Which CSS property is used to control whether an element should be moved below floated elements?
  哪个 CSS 属性用于控制元素是否应该被移动到浮动元素之下？

  float

  clear

  display

  overflow

- 8.

  How will an element with position: relative; and bottom: 25px; be moved?
  位置为相对元素; 底部为 25px 的元素，将如何移动？

  It will move 25px up from its normal position.
  它会比正常位置上升25个百分点。

  It will be positioned 25px from the bottom of the viewport.
  它会被放置在视口底部25像素的位置。

  It will move 25px down from its normal position.
  它会比正常位置向下移动25个百分点。

  It will move 25px to the right of its normal position.
  它会比正常位置向右移动25个像素。

- 9.

  The z-index property will only affect elements that have what CSS property applied?
  z-index 属性只会影响那些应用了 CSS 属性的元素？

  A float value other than none.
  浮动值不是零。

  A position value other than static.
  一个非静态的仓位价值。

  A display value of inline-block.
  显示值为 inline-block。

  A background-color set.
  背景色套装。

- 10.

  What would be the effect of applying float: right; to a logo in a header?
  在头部的 logo 上应用 float：对吧？

  The logo would be removed from its normal flow and placed on the right side of its container, with other content wrapping around it.
  标志会被从正常流程中移除，放置在容器的右侧，其他内容环绕其周围。

  The logo would be taken out of the flow and positioned on the right side of the entire browser viewport, not its container.
  标志会从流程中移除，并放置在整个浏览器视口的右侧，而不是容器中。

  The logo would be aligned to the right, but would remain in the normal document flow, preventing other content from wrapping.
  标志会对齐在右侧，但会保持在正常文档流程中，防止其他内容被打包。

  The logo would become a block-level element that takes up the full width of the header, pushing other elements below it.
  标志会变成一个块级元素，占据头部的全部宽度，将其他元素推到下方。

- 11.

  Which CSS snippet will keep an element fixed to the top of the viewport once it is scrolled to?
  哪个 CSS 片段能让一个元素在被滚动到视图顶部后保持固定？

  

  .header {  position: relative;  top: 0; } 

  

  .header {  position: sticky;  top: 0; } 

  

  .header {  position: absolute;  top: 0; } 

  

  .header {  position: fixed;  top: 0; } 

- 12.

  What is the specific purpose of clear: both; in CSS?
  在 CSS 中，clear： both 的具体目的是什么？

  It ensures the element is moved below any floated elements that appear before it on both the left and right sides.
  它确保元素被移动到左右两侧出现的任何浮动元素下方。

  It cancels out the float property on the element itself, returning it to the normal document flow.
  它抵消了元素本身的浮点属性，使其恢复到正常的文档流程。

  It removes any clear properties that were inherited from a parent element, restoring the default floating behavior.
  它会移除从父元素继承来的所有明显属性，恢复默认的浮空行为。

  It only clears floated elements that are on the right side, allowing left-floated elements to remain as they are.
  它只清除右侧浮动元素，允许左浮子元素保持原样。

- 13.

  Given the following code, how will .child be positioned?
  给定以下代码，.child 将如何定位？

  ```css
  .parent {
    /* No position property set */
    height: 200px;
  }
  .child {
    position: absolute;
    top: 10px;
  }
  ```

  It will be positioned 10px from the top of the browser window, remaining fixed in place even when the user scrolls the page.
  它会位于浏览器窗口顶部10像素的位置，即使用户滚动页面，也会保持固定。

  It will be positioned 10px from the top of the .parent element, as absolute positioning is always relative to the direct parent.
  它的位置会比 .parent 元素顶部 10px 处，因为绝对位置总是相对于直接的父元素。

  It will remain in its default static position because the absolute value is invalid without a z-index property.
  由于没有 z-index 属性， 绝对值无效，它将保持在默认静态位置。

  It will be positioned 10px from the top of the initial containing block, such as the <body>, because its parent is not positioned.
  它会被放置在初始包含块顶部 10px 的位置，比如 <body>，因为它的父块没有被定位。

- 14.

  What effect will the following CSS have on the .box element?
  以下 CSS 对 .box 元素会产生什么影响？

  ```css
  .box {
    position: absolute;
    top: 50px;
    left: 50px;
  }
  ```

  The element will be fixed to the viewport and will stay 50px from the top and 50px from the left, even when the page is scrolled.
  元素会固定在视口上，即使页面滚动，也会保持顶部50像素和左侧50像素。

  The element will be taken out of the normal flow and placed 50px from the top and 50px from the left of its nearest positioned ancestor.
  该元素将从正常流中移除，放置在其最近祖先的顶部50像素和左侧50像素的位置。

  The element will remain in its normal flow but will be indented by 50px from the top and left, pushing other elements away.
  元素会保持正常流畅，但会从顶部和左侧方向缩进50像素，推开其他元素。

  The element will be positioned relative to its own starting point, moving 50px down and 50px to the right without leaving the document flow.
  元素相对于其起始点定位，向下移动50像素，向右移动50像素，同时不离开文档流。

- 15.

  Which of the following position values removes an element entirely from the document's normal flow?
  以下哪一个位置值会完全移除文档的正常流程中的元素？

  position: inherit;

  position: relative;

  position: static;

  position: absolute;

- 16.

  Given a .parent and a .child element, which CSS snippet will correctly position the .child 20px from the top left corner of the .parent element?
  给定一个 .parent 和一个 .child 元素，哪个 CSS 片段能正确地将 .child 从 .parent 元素的左上角 20px 位置定位？

  

  .parent {  position: relative; } .child {  position: relative;  top: 20px;  left: 20px; } 

  

  .parent {  position: relative; } .child {  float: left;  top: 20px;  left: 20px; } 

  

  .parent {  /* position: static; by default */ } .child {  position: absolute;  top: 20px;  left: 20px; } 

  

  .parent {  position: relative; } .child {  position: absolute;  top: 20px;  left: 20px; } 

- 17.

  What is the difference between static and relative positioning?
  静态定位和相对定位有什么区别？

  static positioning is for block-level elements, while relative positioning is only intended for inline elements.
  静态定位适用于方块级元素，而相对定位仅适用于内联元素。

  An element with position: static; can be offset with the top and left properties, while position: relative; cannot.
  位置为静态的元素 ; 可以与顶部和左侧属性相偏移，而位置：相对; 则不能。

  Both keep an element in the normal document flow, but relative allows the element to be offset from its original position.
  两者都保持元素处于正常文档流程中，但相对元素允许该元素偏离其原始位置。

  static positioning removes an element from the document flow, while relative positioning keeps it in the flow.
  静态定位是从文档流程中移除一个元素，而相对位置则保持该元素在流程中。

- 18.

  Which CSS snippet correctly floats an image to the left, allowing other content to wrap around it?
  哪个 CSS 片段能正确地将图像漂浮到左侧，允许其他内容环绕其周围？

  

  .image {  position: absolute;  left: 0; } 

  

  .image {  display: inline-block; } 

  

  .image {  text-align: left; } 

  

  .image {  float: left; } 

- 19.

  What is the difference between absolute and fixed positioning?
  绝对定位和固定定位有什么区别？

  absolute positioning is relative to the viewport, while fixed positioning is relative to the nearest positioned ancestor.
  绝对定位相对于视口，而固定位置相对于最近的祖先。

  absolute positioning is relative to the nearest positioned ancestor, while fixed positioning is relative to the browser viewport.
  绝对定位相对于最近的祖先位置，而固定位置相对于浏览器视口。

  Both are positioned relative to the viewport, but fixed elements will scroll with the page while absolute elements will not.
  两者都相对于视口进行定位，但固定元素会随页面滚动，而绝对元素则不会。

  absolute positioning keeps the element in the normal document flow, while fixed positioning removes it from the flow.
  绝对位置法保持元素在正常文档流中，而固定位置法则将其从流程中移除。

- 20.

  Which position value places an element in the normal document flow and prevents offset properties like top and left from having any effect?
  哪个位置值会把元素放在正常的文档流程中，从而防止偏移属性如顶部和左边产生任何影响？

  position: absolute;

  position: fixed;

  position: relative;

  position: static;