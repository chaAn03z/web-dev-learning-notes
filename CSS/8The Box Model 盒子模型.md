# 8The Box Model 盒子模型

## 一、使用CSS变换、溢出和过滤器CSS、Transforms Overflow、Filters

### 1、CSS 中的溢出是什么，它是如何工作的？Overflow

**Overflow refers to the way elements handle content that exceeds or overflows the size of the containing element.** For example, the text content of a div element can overflow out of its borders.
**溢出是指元素处理超过或溢出内容的方式**。

**content that exceeds or overflows the size of the containing element**

例如，**div 元素的文本内容可能会溢出其边界**。

Overflow is two-dimensional, the x-axis determines horizontal overflow, and the y-axis determines vertical overflow.
**溢出是二维的，横轴决定水平溢出，纵轴决定垂直溢出**。

Let's fix the overflow on our example using the overflow-y CSS property. First we can hide the overflow entirely with hidden like this:
**我们用 overflow-y CSS 性质来修复示例中的溢出问题**。

首先，我们可以这样完全隐藏溢出：overflow-y:hidden;

```CSS
div {
  height: 200px;
  overflow-y: hidden;
}
```

![image-20251217161056155](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251217161056155.png)

This resolves the overflow problem but now the extra content becomes completely unreachable. Instead we can use scroll to force the element to become scrollable:
**这解决了溢出问题，但额外内容完全无法访问**。

相反，**我们可以用滚动强制元素变得可滚动**：overflow-y:scroll;

```CSS
div {
  height: 200px;
  overflow-y: scroll;
}
```

![image-20251217161152022](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251217161152022.png)

Now this turns the container into a scrollable element, allowing all the content to be viewed by scrolling the element independently of the page scroll. We could also let the browser handle it on its own with auto value. It's worth noting that vertical scrolling is generally considered okay while horizontal scrolling might be questioned as it's generally not a common design decision.
**现在，容器变成了可滚动的元素，允许通过滚动元素独立于页面滚动来查看所有内容**。

**我们也可以让浏览器自己用自动值来处理**。

**值得注意的是，纵向滚动通常被认为是可以接受的，而横向滚动则可能受到质疑，因为这通常不是常见的设计选择**。

With this knowledge, you can now control how your content overflows giving you more power over the layout of your pages.
有了这些知识，你现在可以控制内容的溢出情况，从而让你对页面布局拥有更多掌控权。

### 2、什么是 CSS 变换属性，它是如何工作的？Transform Property

The CSS transform property is a powerful tool that allows you to modify the visual presentation of elements on your webpage without affecting the layout of other elements. It enables you to apply various transformations to elements such as rotating, scaling, skewing, or translating (moving) them in 2D or 3D space.
CSS 变换属性是一个强大的工具，**允许你修改网页上元素的视觉呈现，而不影响其他元素的布局**。

它允许你对元素施加各种变换，比如**旋转、缩放、倾斜，或在二维或三维空间中平移（移动）**。

The transform property works by applying a mathematical transformation to an element's coordinate system. This means you can manipulate an element's shape and position while keeping it's original place and document flow intact.
**transform变换性质通过对元素的坐标系应用数学变换来起作用**。

这意味着你可以在保持元素原始位置和文档流畅的同时，调整其形状和位置。

Let's explore some common transform functions. Here's an example of a box element:
让我们来探讨一些常见的变换函数。这里有一个盒子元素的例子：

```CSS
body {
  border: 2px solid black;
}

.box {
  width: 200px;
  height: 200px;
  background-color: red;
}
```

We have set the body to have a solid black border so that you can see the .box element nested inside the body element.
我们设置了主体的实心黑色边框，这样你可以看到.box 元素嵌套在主体元素内。

The translate function moves an element from its current position. Here's an updated example using the translate function:
**translate平移函数将元素从当前位置移动。这里有一个使用翻译函数更新的示例**：

transform:translate();

```CSS
body {
  border: 2px solid black;
}

.box {
  width: 200px;
  height: 200px;
  background-color: red;
  transform: translate(50px, 100px);
}
```

![image-20251218140634021](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251218140634021.png)

This CSS rule will move the element with the class box 50 pixels to the right and 100 pixels down from its original position.
这个 CSS 规则会将带有类框的元素从原位置向右移动 50 像素，向下移动 100 像素。

The rotate function rotates an element around a fixed point and this is an example of using the rotate function for the .box element from earlier:
**旋转函数绕固定点旋转元素，这是之前用旋转函数处理 .box 元素的一个例子**：

transform:rotate();

```CSS
.box {
  margin: 100px;
  width: 200px;
  height: 200px;
  background-color: red;
  transform: rotate(45deg);
}
```

This will rotate the element forty five degrees clockwise.
这会使元件顺时针旋转45度。

The scale function allows you to change the size of an element. Here's an example:
缩放函数允许你改变元素的大小。举个例子：

transform:scale();

```CSS
.box {
  margin: 100px;
  width: 200px;
  height: 200px;
  background-color: red;
  transform: scale(1.5, 2);
}
```

This will make the element one and a half times wider and twice as tall as its original size.
这将使元件宽度扩大一倍半，高度增加一倍。

You can combine multiple transformations in a single declaration:
你可以在一个声明中组合多个变换：

```CSS
.box {
  margin: 100px;
  width: 200px;
  height: 200px;
  background-color: red;
  transform: translate(50px, 50px) rotate(45deg) scale(1.5);
}
```

transform:translate() rotate() scale();

This will move the element 50 pixels to the right and down, rotate it 45 degrees, and scale it to be one and a half times its original size.
这会将元素向右和向下移动50像素，旋转45度，并使其缩放到原始尺寸的1.5倍。

While the transform property is powerful for creating visually appealing designs, it's important to consider accessibility when using it. Here are some important accessibility concerns to keep in mind.
**虽然变形特性在创造视觉吸引力的设计方面非常强大，但在使用时考虑可及性也很重要**。

以下是一些重要的无障碍问题需要注意。

Screen readers may not accurately convey transformed content. For example, if you use transform to rearrange the visual order of elements, screen readers will still read the content in the original DOM order. This can lead to confusion for users relying on screen readers.
**屏幕阅读器可能无法准确传达转换后的内容**。

**例如，如果你用变换来重新排列元素的视觉顺序，屏幕阅读器仍然会按照原始的 DOM 顺序读取内容**。

这可能会让依赖屏幕阅读器的用户感到困惑。

When using scale to resize text be cautious not to make it too small or too large. Extremely small text can be difficult to read while overly large text might overflow its container and become unreadable. It's generally better to use proper font styling techniques for text resizing.
**使用缩放调整文字大小时，要注意不要让文字过小或过大**。

**极小的文字可能难以阅读，而过大的文字可能会溢出容器，变得难以阅读**。

通常在调整文本大小时，使用正确的字体样式技术会更好。

If you are using transform for animations effects, be mindful of users who are sensitive to motion. Excessive or rapid animations can cause discomfort or even trigger seizures for some people. Consider providing a way for users to reduce or turn off animations. When using 3D transforms, remember that not all users perceive depth in the same way. Ensure any critical information conveyed through 3D effects is also available in a 2D format or through text.
**如果你用变换来做动画效果，要注意那些对动作敏感的用户**。

**过度或快速的动作可能会引起不适，甚至引发癫痫发作**。

**考虑为用户提供减少或关闭动画的功能**。

**使用 3D 变换时，请记住并非所有用户对深度的感知方式相同**。

**确保通过 3D 特效传达的任何关键信息也能以 2D 格式或文本形式提供**。

If you are using transform to hide or reveal content, make sure the content is still accessible to screen readers and keyboard navigation. Hidden content should be truly hidden such as by using display: none; or visibility: hidden;, rather than just being visually moved offscreen.
**如果你用 transform 隐藏或揭示内容，确保内容仍能被屏幕阅读器和键盘导航访问**。

**隐藏内容应当真正隐藏，比如使用display: none显示：无; 或visibility: hidden可见性：隐藏;**，

而不仅仅是视觉上移出屏幕。

When applying transform to interactive elements like buttons or links, ensure that the clickable area remains intuitive and easily targetable. A drastically transformed button might be visually confusing or difficult to click especially for users with motor impairments.
**在对按钮或链接等交互元素应用变换时，确保可点击区域直观且易于定位**。

**一个大幅变化的按钮可能在视觉上令人困惑或难以点击，尤其是对于有运动障碍的用户**。

In conclusion, while the CSS transform property is a powerful tool for creating visually dynamic web designs, it's essential to use it responsibly with accessibility in mind. Always test your transformed elements with various assisted technologies and consider providing alternative ways to access information or functionality that might be affected by transforms.
总之，虽然 CSS 变换属性是创建视觉动态网页设计的强大工具，**但必须负责任地使用，并考虑无障碍性**。始终用各种辅助技术测试您的转换元素，并考虑提供可能受转换影响的信息或功能访问替代方式。

### 3、什么是 CSS Box 模型，它是如何工作的？CSS Box Model

The CSS box model is a fundamental concept for web development. It defines how HTML elements are structured and positioned. If you understand this model you will be able to control the size, spacing and appearance of the elements on your website.
**CSS 盒子模型是网页开发的一个基本概念**。

**它定义了 HTML 元素的结构和定位方式**。

如果你**了解这个模型，你就能控制网站元素的大小、间距和外观**。

In the CSS box model, every element is surrounded by a box. This box consists of four elements: the content area, the padding, the border, and the margin.
**在 CSS 盒子模型中，每个元素都被一个盒子包围**。

这个框由四个元素组成：**内容区、填充、边框和边界**。（**the content area, the padding, the border, and the margin**）

The content area is the innermost part of the box. It's the space that contains the actual content of an element like text or images.
**content area内容区是盒子最内侧的部分**。

它是**包含文本或图片等元素实际内容的空间**。

The padding is the area immediately after the content area. It's the space between the content area and the border of an element. With the padding you can add space around the content to improve it's readability. You can set different values for the top, right, bottom and left padding with the padding property.
**padding填充区域是内容区域紧接之后的区域**。

**它是内容区域和元素边界之间的空间**。

**有了填充，你可以在内容周围增加空白，提高可读性**。

**你可以用填充属性设置顶部、右边、底部和左侧填充的不同值**。

This is an example with the padding shorthand property, where we set the top padding to fifteen pixels, the right padding to five pixels, the bottom padding to two pixels and the left padding to eight pixels:
这是一个用填充速记性质的例子，我们设置顶部填充为 15 像素，右填充为 5 像素，底部填充为 2 像素，左填充为 8 像素：

```css
padding: 15px 5px 2px 8px;
```

The border is the outer edge or outline of an element in the CSS box model. It's the visual boundary of the element. You can customize the border style, width, color and other properties using the border property. Here's an example where we set the border to a width of five pixels, the style to solid and a color of blue:
**border边框是 CSS 盒子模型中元素的外缘或轮廓**。

**它是元素的视觉边界**。**你可以用 border 属性自定义边框样式、宽度、颜色和其他属性**。

这里有一个例子，我们将边框宽度设置为五像素，样式设置为实心，颜色为蓝色：

```css
border: 5px solid blue;
```

If you omit a value the default property of that value will be used. That's `medium` for the width, `none` for the style and the current color for the color.
**如果你省略某个值，该值的默认属性将被使用**。

宽度是medium`中`等硬度，` 样式和`当前颜色是none。

You can set these three properties directly in the shorthand border property if you want all sides to be exactly the same. But if you want to assign a different style to each side you can use the border-width, border-style and border-color properties.
如果你想让所有边完全相同，可以在简写边界属性中直接设置这三个属性。

但**如果你想为每面分配不同的样式，可以使用 border-width、border-style 和 border-color 属性**。

```css
border-width: 2px 4px 7px 12px;
border-style: dashed solid solid dashed;
border-color: blue red green black;
```

You can write up to four values for each one of these properties. They will be applied in a clockwise sequence starting from the top. If you only write one value it will be applied to all four sides.
**你可以为这些属性写最多四个值**。**它们将从顶部顺时针方向进行**。

**如果你只写一个值，它会被应用到四个边**。

Finally, the margin is the space outside the border of an element. It determines the distance between an element and other elements around it. You can set different margin values for the top, right, bottom and left sides of the element using the margin property.
最后，**边距是元素边界外的空间**。

**它决定了一个元素与其周围其他元素之间的距离**。

**你可以用边距属性为元素的顶部、右侧、下方和左侧设置不同的边距值**。

So in this example the top margin is three pixels, the right margin is twelve pixels, the bottom margin is nine pixels and the left margin is seven pixels:
在这个例子中，上边距是三像素，右边距是十二像素，下边距是九个像素，左边距是七个像素：

```css
margin: 3px 12px 9px 7px;
```

These four components are essential for calculating the total width and height of an element.
**这四个组成部分对于计算元素的总宽度和高度至关重要**。

In the next few lessons, you will learn more about how this is handled by the browser and how you can customize it. The CSS box model is a fundamental concept for web development.
接下来的几节课中，你将更多地了解浏览器如何处理这些内容以及如何自定义它。CSS 盒子模型是网页开发的一个基本概念。

Understanding how these components interact and contribute to an element's dimensions is essential for implementing web designs.
理解这些组件如何相互作用并贡献元素的维度对于实施网页设计至关重要。

### 4、什么是边距折叠Margin Collapsing，它是如何运作的？

Margin collapsing is a fundamental concept in CSS that often confuses newcomers to web development.
**margin collapling 是 CSS 中的一个基本概念，常让网页开发新手感到困惑。**

This behavior occurs when the vertical margins of adjacent elements overlap, resulting in a single margin equal to the larger of the two.
**当相邻元素的垂直边界重叠时**，**会产生一个等于较大边距的单一边距**。

Understanding margin collapsing is important for precise control over spacing and layout in web design. So, let's get into how margin collapsing works and explore some common scenarios where it occurs.
**理解边距折叠对于精确控制网页设计中的间距和布局非常重要**。

那么，让我们来了解一下边距折叠是如何运作的，并探讨一些常见的情形。

In CSS when two vertical margins come into contact with each other they'll collapse, this means that instead of adding together the larger margin wins and determines the space between the elements. This behavior applies only to vertical margins top and bottom and not horizontal margins, not the left and right. So, here's an example to illustrate this concept:
在 CSS 中，**当两个垂直边距接触时会塌陷，这意味着相加的边距较大，决定了元素之间的空间**。

**这种行为仅适用于上下的垂直边缘，不适用于横边，也不适用于左右两侧**。

所以，这里有一个例子来说明这个概念：

```CSS
<style>
  .box1 {
    margin-bottom: 20px;
    background-color: lightblue;
  }
  .box2 {
    margin-top: 30px;
    background-color: lightgreen;
  }
</style>

<div class="box1">Box 1</div>
<div class="box2">Box 2</div>
```

In this example, you might expect the total space between .box1 and .box2 to be 50 pixels (20 pixels plus 30 pixels). However, due to margin collapsing the actual space will be 30 pixels, which is the larger of the two margins.
**在这个例子中，你可能会预期 .box1 和 .box2 之间的总空间是 50 像素（20 像素加 30 像素）。然而，由于边距会塌陷，实际空间将是 30 像素，这是两个边际中较大的。**

As we saw in the previous examples, margins of the adjacent sibling elements will collapse. This is the most straight forward case of margin collapsing. Let's explore more cases where margin collapsing can occur.
**正如我们在前面的例子中看到的，相邻兄弟元素的边缘会塌陷**。

这是最直接的边距崩溃案例。让我们探讨更多可能发生边距崩溃的案例。

Margins can also collapse between a parent element and its first or last child. If there's no border, padding, inline content, or clearance to separate the parent's margin from the child's, they will collapse.
**边距也可以在父元素与其第一个或最后一个子元素之间折叠**。

**如果没有border, padding, inline content, or clearance边框、缓冲、内联内容或间隙来分隔父方和子方的边距，这些空间就会崩溃**。

```HTML
<style>
  .parent {
    margin-top: 40px;
    background-color: lightyellow;
  }
  .child {
    margin-top: 30px;
    background-color: lightpink;
  }
</style>

<div class="parent">
  <div class="child">Child element</div>
</div>
```

In this case you might expect the child to be 70 pixels from the top (40 pixels plus 30 pixels). However, the margins collapse and the larger margin 40 pixels is used.
在这种情况下，你可能会预期孩子距离顶部70像素（40像素加30像素）。然而，边距会缩小，采用更大的40像素边距。

If an element has no content, padding, or border, its top and bottom margins can collapse into a single margin.
**如果元素没有内容、填充或边界，其上下边缘可能会合并为一个单独的边界**。

```HTML
<style>
  .empty-block {
    margin-top: 20px;
    margin-bottom: 10px;
    height: 0;
  }
  .next-block {
    background-color: lightgray;
  }
</style>

<div class="empty-block"></div>
<div class="next-block">Next block</div>
```

In this example, the empty-block's top and bottom margins collapse into a single 20 pixels margin, the larger of the two.
在这个例子中， **空块的上下边距合并为一个 20 像素的边距，即两者中较大的边距**。

Here's another example of preventing collapse using padding:
这里还有一个用衬垫防止倒塌的例子：

```HTML
<style>
  .parent {
    margin-top: 40px;
    padding-top: 1px;
    background-color: lightyellow;
  }
  .child {
    margin-top: 30px;
    background-color: lightpink;
  }
</style>

<div class="parent">
  <div class="child">Child element</div>
</div>
```

In this case the one pixel padding on the parent prevents the margin from collapsing resulting in a total space of 71 pixels from the top of the parent to the top of the child content.
**在这种情况下，父内容的一像素填充防止了边界的塌陷，导致从父内容顶部到子内容顶部的总空间为71个像素**。

Understanding margin collapsing is important for precise control over layout and spacing in CSS. While it can sometimes lead to unexpected results, it's a feature designed to create more aesthetic and consistent spacing in documents. By knowing when margin collapsing occurs and how to prevent it when necessary, you can create more predictable and maintainable layouts in your web designs.
**理解边距折叠对于 CSS 中布局和间距的精确控制非常重要**。

**虽然有时会导致意想不到的结果，但这是一项旨在让文档间距更美观、更一致的功能**。

通过了解何时出现边距崩溃以及如何在必要时预防，你可以在网页设计中创建更可预测且易于维护的布局。

### 5、content-box 和 border-box 有什么区别？

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251218151730885.png" alt="image-20251218151730885" style="zoom:33%;" />

The box-sizing property can be set to either content-box or border-box to control how the width and height of elements are calculated.
**box-sizing属性可以设置为 content-box 或 border-box**，**以控制元素的宽度和高度计算方式**。

This property can be set on the universal selector (*) to apply to all the elements in the document:
该属性可在通用选择器（※）上设置，适用于文档中的所有元素：

```css
* {
  box-sizing: border-box;
}
```

The value of the box-sizing property is content-box by default, but you can choose border-box if you need to. We will explore content-box first and then we will go into border-box.
**框大小box-sizing属性默认值是 content-box**，

**但如果需要，也可以选择 border-box**。

我们先探索内容框 ，然后再进入边界框 。

To understand how the models work, you need to be familiar with the four core concepts from the CSS box model. Let's review them quickly.
**要理解模型的工作原理，你需要熟悉 CSS 盒子模型box model中的四个核心概念。让我们快速回顾一下**。

- The content area is the space occupied by the element's content.
  **content area内容区是元素内容所占用的空间。**
- The padding is the space between the content area and the border.
  **padding填充是指内容区域与边界之间的空间。**
- The border is the outline that surrounds the content area and the padding.
  **border边框是环绕内容区域和填充物的轮廓。**
- The margin is the space outside the border that separates the element from other elements.
  **margin边距是边界外将元素与其他元素分隔开的空间。**

In the content-box model, the width and height that you set for an element determine the dimensions of the content area, but they don't include the padding, border, or margin. Use content-box when you need precise control over the content area. When you set width and height, you're only setting the size of the content itself.
**在内容框content-box模型中**，**你为元素设置的宽度和高度决定了内容区域的尺寸**，**但不包括填充、边界或边距**。

**需要对内容区域进行精确控制时，可以使用 content-box**。

**当你设置宽度和高度时，你只是在设置内容本身的大小**。

To find the total width of the element, you will need to add the left and right padding, and the left and right borders. Likewise, the total height of an element can be found by adding the content height, the top and bottom padding, and the top and bottom borders.
**要计算元素的总宽度，你需要添加左右填充，以及左右边框**。

**同样，元素的总高度可以通过添加内容高度、上下填充以及上下边界来确定**。

For example, here we have a CSS type selector for all the div elements.
例如，这里我们有一个 CSS 类型选择器，适用于所有 div 元素。

```CSS
<link rel="stylesheet" href="styles.css">
<div></div>

div {
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 4px solid black;
}
```

In this case, if content-box is used the content area will be 300px by 200px. The total rendered size includes padding and borders — for example, total width = 300px (content) + 40px (padding) + 8px (borders) = 348px; the total height is calculated in the same way.
在这种情况下，**如果使用 content-box**，**内容区域将是 300px x 200px**。

**总渲染尺寸包括填充和边框——例如，总宽度 = 300px（内容）+ 40px（填充）+ 8px（边框）= 348px**;

总高度的计算方式相同。

Great — now let's explore border-box. It's different because the width and height you set include the element's content, padding, and border (but not its margin). Use border-box when you want the element's total size to stay fixed even if padding or borders change — that's often helpful in responsive layouts.
**太好了——现在让我们来探讨边界盒border-box**. 。

**不同之处在于你设置的宽度和高度包含元素的内容、填充和边界（但不包括margin边距）**。

**当你希望元素的总大小保持固定**，**即使填充或边界发生变化时**，**使用border框**——**这在响应式布局中通常很有帮助**。

With border-box, padding and borders are included inside the element's specified size. The width and height you set become the element's total dimensions: content + padding + border; margins remain excluded.
**使用 border-box 时，填充和边界包含在元素指定的大小内**。

**你设置的宽度和高度就是元素的总尺寸：内容 + 填充 + 边框**;margin边缘边距情况仍不包括。

In the following example, there are two div elements with the same dimensions but different box-sizing values. Notice how this results in different total sizes when viewed in the browser:
在下面的例子中，有两个 div 元素，它们的尺寸相同但box-sizing盒子大小不同。注意这导致浏览器中查看时总大小不同：

box-sizing:content-box;/box-sizing:border-box;

```CSS
.box {
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 4px solid black;
  margin: 10px;
}

#red-div {
  box-sizing: content-box;
  background-color: red;
}

#blue-div {
  box-sizing: border-box;
  background-color: blue;
}
```

![image-20251218144812714](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251218144812714.png)

You can see that they both have the same width, height, padding, border and margin. The only differences are the colors and the value of the box-sizing property. This small difference has a very important impact on the final dimensions.
你可以看到它们的宽度 、 高度 、 填充 、 边框和边距都一样。唯一的区别是颜色和盒子尺寸属性的值。这一微小差异对最终尺寸有非常重要的影响。

Choosing between content-box and border-box really depends on the specific needs of your project. While border-box is becoming increasingly popular for its simplicity and flexibility, understanding both models is important for implementing effective CSS layouts.
**选择内容框还是边框框，真的取决于你项目的具体需求**。

**虽然边框因其简洁和灵活而日益流行，但理解这两种模型对于实现有效的 CSS 布局至关重要**。

### 6、什么是 CSS 重置？有哪些常见的例子？Reset

A CSS reset is a stylesheet that removes all or some of the default formatting that web browsers apply to HTML elements. For example, you might have noticed that certain elements, like paragraphs and headings, already have margins by default even if you don't define them explicitly in your custom stylesheets.
**CSS 重置是一种样式表**，**它去除了网页浏览器对 HTML 元素应用的全部或部分默认格式**。

**例如，你可能注意到某些元素，比如段落和标题，即使你在自定义样式表中没有明确定义，默认就已经有边距**。

You will also see this with various properties in a wide range of HTML elements. Different browsers may also apply different default styles to HTML elements. The default styles in Google Chrome may not be exactly the same as in Mozilla Firefox or Microsoft Edge. This can result in inconsistent styles across browsers which you should avoid as much as possible.
**你也会在各种 HTML 元素中的各种属性中看到这种情况**。

**不同的浏览器也可能对 HTML 元素应用不同的默认样式**。

Google Chrome 的默认样式可能与 Mozilla、Firefox 或 Microsoft Edge 中的样式不完全相同。这可能导致不同浏览器之间的样式不一致，你应尽量避免。

To handle this, a CSS reset removes the default styles. By removing all or some of the default styles, you can get a consistent baseline for your design and minimize the potential inconsistencies across browsers and devices. Removing default styles can also make the styling process easier because you will only see the styles that you have applied explicitly in your custom stylesheets. There are two main approaches to CSS resets: you can either define custom CSS resets or use third-party CSS resets.
**为此，CSS 重置会移除默认样式**。

**通过移除全部或部分默认样式，你可以为设计建立一致的基线，最大限度减少浏览器和设备间可能存在的不一致**。

**移除默认样式还能让样式制作过程更简单，因为你只会看到自定义样式表中明确应用的样式**。

**CSS 重置主要有两种方法：你可以定义自定义 CSS 重置，或者使用第三方 CSS 重置**。

Custom CSS resets are stylesheets that you create from scratch to fit the need of your project. This way you can control the specific styles that will be reset with a lot of room for flexibility. However, you also need to invest time to develop and maintain the stylesheets. Here's an example of a very common CSS rule for resetting the margin and padding of all HTML elements:
**自定义 CSS 重置是你从零开始创建的样式表，以满足项目的需求**。

**这样你可以控制将要重置的具体样式，并且有很大的灵活性**。

**不过，你也需要投入时间来开发和维护样式表**。

这里有一个非常常见的 CSS 规则示例，用于重置所有 HTML 元素的边距和填充：

```CSS
* {
  margin: 0;
  padding: 0;
}
```

It's usually written at the top of the CSS stylesheet. The asterisk star selector is a wildcard selector that matches all HTML elements, so they will have a default margin of zero and a default padding of zero on all four sides. This will give you a starting point and then you can customize them in more specific CSS selectors further down in the stylesheet.
**通常写在 CSS 样式表顶部**。

**星号选择器（通配符*）是一个万用卡选择器，匹配所有 HTML 元素，因此它们的四边边界为零，填充为零**。

这会给你一个起点，然后你可以在样式表更细的 CSS 选择器中自定义它们。

You can use this approach to select any HTML element and reset its default styles, just create a custom stylesheet and use the appropriate CSS selectors to match the elements and set the styles.
你可以用这种方法选择任意 HTML 元素并重置其默认样式，只需创建一个自定义样式表，并使用相应的 CSS 选择器匹配元素并设置样式即可。

But this can be a time intensive process if you want to save time you can also use a third-party CSS reset. These stylesheets are already pre-built so you can just download them and add them to your project directly. A great example of a third-party CSS reset is Normalize.css. This stylesheet normalizes styles for a wide range of HTML elements while still keeping some useful default styles especially those that are important for accessibility. It also corrects bugs and style inconsistencies.
**但如果你想节省时间，也可以使用第三方 CSS 重置工具。这些样式表已经预建好，你可以直接下载并添加到项目中**。

**第三方 CSS 重置的一个很好的例子是 Normalize.css**。**该样式表规范了各种 HTML 元素的样式，同时保留了一些有用的默认样式，尤其是对无障碍很重要的样式**。它还能修正错误和样式不一致。

Another option is sanitize.css. This is a CSS library that you can use to ensure that default styles will be consistent across all major modern browsers. This library is developed alongside Normalize.css so they evolve together. It also has individual stylesheets that you can download for specific purposes like normalizing forms and typography.
**另一个选择是 sanitize.css**。**这是一个 CSS 库，你可以用它确保默认样式在所有主流现代浏览器中保持一致**。

**这个库是与 Normalize.css 一起开发的，因此它们可以一起演进。它还有独立的样式表，你可以下载用于特定用途，比如规范化表单和排版**。

There are many options available but you should choose the ones that best fit the needs of your project. You can also combine both approaches using third-party CSS resets with custom resets.
有很多选择，但你应该选择最适合你项目需求的。你也可以用第三方 CSS 重置和自定义重置结合这两种方法。

When working with CSS resets, it's also important to take accessibility into account. Your web application should be accessible to everyone. So, you shouldn't reset styles that might be helpful for screen readers or other assistive technologies. You should also consider the impact that these additional stylesheets may have on your applications performance, because they have to be downloaded before the custom styles are applied.
在处理 CSS 重置时，考虑无障碍性也很重要。你的网页应用应对所有人开放。**因此，你不应重置可能对屏幕阅读器或其他辅助技术有帮助的样式**。**你还应考虑这些额外样式表对应用性能的影响，因为它们必须在应用自定义样式之前下载**。

By removing the default styles, CSS resets give you a blank starting point to implement your design. This results in a more uniform and consistent user experience across browsers and across devices.
**通过移除默认样式，CSS 重置为你提供了一个全新的起点来实现你的设计**。

这会带来更统一、更一致的用户体验，跨浏览器和各设备。

[sanitize.css](https://csstools.github.io/sanitize.css/)

[Normalize.css: Make browsers render all elements more consistently.](https://necolas.github.io/normalize.css/)

### 7、什么是 CSS 滤镜属性，有哪些常见的例子？CSS filter

The CSS filter property is a powerful tool that allows you to apply graphical effects to elements on a web page. It's particularly useful for adjusting the visual presentation of images, backgrounds, and even text without modifying the original asset.
**CSS 过滤器CSS filter属性是一个强大的工具，允许你对网页上的元素应用图形效果**。

**它特别适合在不修改original asset原始资产的情况下调整图片、背景甚至文本的视觉表现**。

The filter property can be used to create various effects, such as blurring, color shifting, and contrast adjustments. Let's discuss how the filter property works and explore some common examples. The basic syntax for a filter property is straightforward:
滤镜特性filter property可用于创造各种效果，**如模糊、色移和对比度调整**。

让我们来讨论滤波器性质的工作原理，并探讨一些常见的例子。 滤波器属性的基本语法很简单：

```css
selector {
  filter: function(amount);
}
```

Here, function represents the specific filter effect you want to apply, and amount is typically a value that determines the intensity of the effect. Now let's look at some common filter functions and their uses.
**这里， 函数function代表你想应用的特定滤波效果， 而数量amount通常是决定效果强度的值**。

现在让我们看看一些常见的滤波函数及其用途。

```CSS
img {
  filter: blur(2px);
}
```

The blur function applies a Gaussian blur to the element, the amount is specified in pixels and represents the radius of the blur. This CSS rule will apply a 2-pixel blur to all images on the page. The blur effect can be useful for creating depth in your design or for obscuring parts of an image.
**blur模糊函数对元素应用高斯Gaussian blur模糊**，**模糊量以像素表示，表示模糊的半径**。

**该 CSS 规则会对页面上的所有图像应用 2 像素模糊**。 

模糊效果有助于为设计增添深度，或遮挡图像的部分区域。

The brightness function adjusts the brightness of the element. A value of 0% will make the element completely black, while values over 100% will increase the brightness.
**brightness亮度函数用于调节元件的亮度**。**值为 0%时，元素会完全变黑，而值超过 100% 则会增加亮度**。

```CSS
img {
  filter: brightness(150%);
}
```

This CSS rule increases the brightness of the image element by 50%. Brightness adjustments can be used to make images pop or create a washed-out effect.
该 CSS 规则使图像元素亮度增加 50%。 亮度调节可以用来让图像更突出或制造淡化效果。

The grayscale function converts the element to grayscale. The amount is defined as a percentage, where 100% is completely grayscale and 0% leaves the image unchanged.
**grayscale灰度函数将元素转换为灰度**。这个比例以百分比表示，**100% 完全是灰度，0% 则保持图像不变**。

```CSS
img {
  filter: grayscale(100%);
}
```

This rule will convert the image element to full grayscale. grayscale can be used to create a vintage look or de-emphasize certain elements on a page.
该规则会将图像元素转换为全灰度。**灰度可以用来营造复古风格或淡化页面上的某些元素**。

The sepia function applies a sepia tone to the element. Like grayscale, it uses a percentage value:
**棕褐色sepia功能为该元素施加棕褐色调**。和灰度一样，它使用百分比值：

```CSS
img {
  filter: sepia(80%);
}
```

This rule applies an 80% sepia effect to the image element. The sepia effect is great for creating a vintage or old-timey look.
该规则对图像元素施加 80% 的棕褐色效果。**棕褐色效果非常适合营造复古或复古风格**。

The hue-rotate function applies a hue rotation to the element. The value is defined in degrees, and represents a rotation around the color circle.
**hue-rotate色相旋转函数对元素施加色相旋转**。**该值以度数定义，代表绕色圈旋转**。

```CSS
img {
  filter: hue-rotate(90deg);
}
```

This rule rotates the hue of the image element by 90 degrees. Hue rotation can be used to create psychedelic effects or to adjust the overall color scheme of an image.
**该规则使图像元素的色调旋转 90 度**。**色相旋转可用于创造迷幻效果或调整图像的整体色彩方案**。

One of the most powerful aspects of the filter property is the ability to combine multiple effects. You can apply several filters to the same element by separating them with spaces:
**滤波器特性最强大的方面之一是能够组合多种效果**。

你可以通过**用空格分隔**，对同一元素应用多个过滤器：

```CSS
img {  
  filter: contrast(150%) brightness(110%) sepia(30%);  
}C
```

This rule applies increased contrast, slightly increased brightness, and a subtle sepia effect to the image element.
该规则对图像元素施加了增强对比度、略微增强亮度和微妙的棕褐色效果。

By combining filters, you can create complex and unique visual effects tailored to your design needs. The CSS filter property is a versatile tool that allows for creative visual manipulation of web elements.
通过组合滤镜，**你可以创造出根据设计需求量身定制的复杂且独特的视觉效果**。CSS 过滤器属性是一个多功能工具，允许对网页元素进行创造性的视觉作。

While we have covered some of the most common filter functions, there are others available, such as contrast, invert, and saturate. As with any powerful feature, it's important to be careful with how you use the filters to enhance your design without overwhelming your users or compromising accessibility.
虽然我们已经介绍了一些最常见的滤波函数，但还有其他功能，**如对比度contrast、 反相invert和饱和度saturate** 。

和任何强大功能一样，使用滤镜时要谨慎，以增强设计效果，同时避免让用户感到负担过重或影响可访问性。

## 二、实践

### 1、※Design a Rothko Painting罗斯科画作※

![image-20251218154014799](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251218154014799.png)

Step 33  第33步
The colors and shapes of your painting are too sharp to pass as a Rothko.
你的画作色彩和形状太鲜明，无法被当作罗斯科。

Use the filter property to blur the painting by 2px in the .canvas element.
用滤镜属性在 .canvas 元素中将画作模糊 2 像素 。

Here's an example of a rule that add a 3px blur:
这里有一个添加 3 像素模糊的规则示例：

Example Code  示例代码

```
p {
  filter: blur(3px);
}
```



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Rothko Painting</title>
    <link href="./styles.css" rel="stylesheet">
  </head>
  <body>
    <div class="frame">
      <div class="canvas">
        <div class="one"></div>
        <div class="two"></div>
        <div class="three"></div>
      </div>
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
.canvas {
  width: 500px;
  height: 600px;
  background-color: #4d0f00;
  overflow: hidden;
  filter: blur(2px);
}

.frame {
  border: 50px solid black;
  width: 500px;
  padding: 50px;
  margin: 20px auto;
}

.one {
  width: 425px;
  height: 150px;
  background-color: #efb762;
  margin: 20px auto;
  box-shadow: 0 0 3px 3px #efb762;
  border-radius: 9px;
  transform: rotate(-0.6deg);
}

.two {
  width: 475px;
  height: 200px;
  background-color: #8f0401;
  margin: 0 auto 20px;
  box-shadow: 0 0 3px 3px #8f0401;
  border-radius: 8px 10px;
  transform: rotate(0.4deg);
}

.one, .two {
  filter: blur(1px);
}

.three {
  width: 91%;
  height: 28%;
  background-color: #b20403;
  margin: auto;
  filter: blur(2px);
  box-shadow: 0 0 5px 5px #b20403;
  border-radius: 30px 25px 60px 12px;
  transform:rotate(-0.2deg);
}
```

### 2、※Build a Confidential Email Page 建立保密邮件页面※

​	![image-20251218155441905](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251218155441905.png)

### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Confidential Email</title>
  <link href="styles.css" rel="styelsheet">
</head>

<body>
  <main id="email">
    <div id="confidential">CONFIDENTIAL</div>
    <div id="top-secret">TOP SECRET</div>
    <p>asfsaASASAdsa<span class="blurred">AAAAA</span>dsda</p>
    <p>asf<span class="blurred">sadsadsadads</span>dADBGFHGa</p>
    <p>asfs<span class="blurred">ad</span>sadsadadJFNNAUNIJSAIDAsda</p>
  </main>
</body>

</html>
```



### （2）CSS

```CSS
#email{
  padding:50px;
  width:500px;
  border:2px;   background-color:midnightblue;
  box-sizing:border-box;
  color:#ffafaf；
  margin-top:50px;
}

#confidential,#top-secret{
  display:inline-block;
  padding:30px;
  margin-left:10px;
  border:5px solid pink;
  color:pink;
  transform:rotate(-1deg);
}

.blurred{
  filter:blur(3px);
}
```

