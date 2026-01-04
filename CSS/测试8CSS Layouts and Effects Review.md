### 测试8CSS Layouts and Effects Review

## 一、Review

### 1、CSS Overflow Property CSS 溢出属性

- **Definition**: Overflow refers to the way elements handle content that exceeds, or "overflows", the size of the containing element. Overflow is two-dimensional.
  **定义** ：溢出指的是元素处理超过或“溢出”的内容，这些内容的大小超出所包含元素的大小。溢出是二维的。
- **overflow-x**: The x-axis determines horizontal overflow.
  **溢出-x**：x 轴决定水平溢出。
- **overflow-y**: the y-axis determines vertical overflow.
  **溢出 Y** 轴：Y 轴决定垂直溢出。
- **overflow**: Shorthand property for overflow-x and overflow-y. If given one value, both overflows will use it. If given two values, the overflow-x will use the first, and the overflow-y will use the second.
  **溢出 **：溢出 x 和溢出 y 的简写性质。如果给定一个值，两个溢出都会使用该值。如果给定两个值， 溢出 x 会使用第一个值， 溢出 y 则使用第二个值。

### 2、CSS Transform Property CSS 变换属性

- **Definition**: This property enables you to apply various transformations to elements, such as rotating, scaling, skewing, or translating (moving) them in 2D or 3D space.
  **定义** ：该特性使你能够对元素应用各种变换，如旋转、缩放、倾斜，或在二维或三维空间中平移（移动）。
- **translate() Function**: This function is used to move an element from its current position.
  **translation（） 函数** ：该函数用于将元素从当前位置移动。
- **scale() Function**: This function allows you to change the size of an element.
  **scale（） 函数** ：该函数允许你更改元素的大小。
- **rotate() Function**: This function allows you to rotate an element.
  **rotate（） 函数** ：该函数允许你旋转元素。
- **skew() Function**: This function allows you to skew an element.
  **skew（） 函数** ：**该函数允许你对元素进行偏斜**。
- **Transforms and Accessibility**: If you're using transform to hide or reveal content, make sure that the content is still accessible to screen readers and keyboard navigation. Hidden content should be truly hidden, such as by using display: none or visibility: hidden, rather than simply being visually moved off-screen.
  **变换与可访问**性：如果你使用变换来隐藏或揭示内容，确保内容仍对屏幕阅读器和键盘导航开放。隐藏内容应当真正隐藏，比如使用显示：无或可见性：隐藏 ，而不仅仅是视觉上移到屏幕外。

### 3、The Box Model 盒子模型

- **Definition**: In the CSS box model, every element is surrounded by a box. This box consists of four components: the content area, padding, border, margin.
  **定义** ：在 CSS 盒子模型中，每个元素都被一个盒子包围。**这个盒子由四个部分组成：内容区、 填充 、 边框 、 边界 。**
- **Content Area**: The content area is the innermost part of the box. It's the space that contains the actual content of an element, like text or images.
  **内容区** ：内容区是盒子最内侧的部分。它是包含元素实际内容的空间，比如文本或图片。
- **padding**: The padding is the area immediately after the content area. It's the space between the content area and the border of an element.
  **填充 **：填充是指紧接内容区域之后的区域。它是内容区域和元素边界之间的空间。
- **border**: The border is the outer edge or outline of an element in the CSS box model. It's the visual boundary of the element.
  **边框 **：边框是 CSS 盒子模型中元素的外缘或轮廓。它是元素的视觉边界。
- **margin**: The margin is the space outside the border of an element. It determines the distance between an element and other elements around it.
  **边距 **：边距是元素边界外的空间。它决定了一个元素与其周围其他元素之间的距离。

### 4、Margin Collapse 边距崩溃

- **Definition**: This behavior occurs when the vertical margins of adjacent elements overlap, resulting in a single margin equal to the larger of the two. This behavior applies only to vertical margins (top and bottom), not horizontal margins (left and right).
  **定义** ：**当相邻元素的垂直边距重叠时，出现一个等于较大边距的单一边距。这种行为仅适用于垂直边缘（上下），不适用于水平边缘（左右）。**

### 5、The content-box and border-box Property Values 内容框和边框框属性值

- **box-sizing Property**: This property is used to determine how the final width and height are calculated for an HTML element.
  **框大小属性** ：该属性用于确定 HTML 元素的最终宽度和高度的计算方式。
- **content-box Value**: In the content-box model, the width and height that you set for an element determine the dimensions of the content area but they don't include the padding, border, or margin.
  **content-box 值** ：在 content-box 模型中，你为元素设置的宽度和高度决定了内容区域的尺寸，但不包括填充 、 边框或边距 。
- **border-box Value**: With border-box, the width and height of an element include the content area, the padding, and the border, but they don't include the margin.
  **border-box 值** ：在 border-box 中，元素的宽度和高度包含内容区域、 填充和边界 ，但不包含边距 。

### 6、CSS Reset CSS 重置

- **Definition**: A CSS reset is a stylesheet that removes all or some of the default formatting that web browsers apply to HTML elements. Third party options for CSS resets include sanitize.css and normalize.css.
  **定义** ：**CSS 重置是一种样式表，用于去除网页浏览器对 HTML 元素应用的全部或部分默认格式。第三方的 CSS 重置选项包括 sanitize.css 和 normalize.css。**

### 7、CSS Filter Property CSS 滤波器属性

- **Definition**: This property can be used to create various effects such as blurring, color shifting, and contrast adjustment.
  **定义** ：该特性可用于制造各种效果，如模糊、色移和对比度调整。
- **blur() Function**: This function applies a Gaussian blur to the element. The amount is defined in pixels and represents the radius of the blur.
  **模糊（） 函数** ：该函数对元素施加高斯模糊。模糊的数量以像素为单位，代表模糊的半径。
- **brightness() Function**: This function adjusts the brightness of the element. A value of 0% will make the element completely black, while values over 100% will increase the brightness.
  **brightness（） 函数** ：该函数调节元素的亮度。值为 0%时，元素会完全变黑，而值超过 100%则会增加亮度。
- **contrast() Function**: This function adjusts the contrast of the element. A value of 0% will make the element completely grey, 100% will make the element appear normally, and values greater than 100% will increase the contrast.
  **对比（） 函数** ：**该函数调节元素的对比度。值为 0 时元素完全变灰，100%显示正常，值大于 100%则增加对比度**。
- **grayscale() Function**: This function converts the element to grayscale. The amount is defined as a percentage, where 100% is completely grayscale and 0% leaves the image unchanged.
  **灰度（） 函数** ：该函数将元素转换为灰度。这个比例以百分比表示，100%完全是灰度，0%则保持图像不变。
- **sepia() Function**: This function applies a sepia tone to the element. Like grayscale, it uses a percentage value.
  **sepia（） 功能** ：该功能为元素施加棕褐色调。和灰度一样，它使用百分比值。
- **hue-rotate() Function**: This function applies a hue rotation to the element. The value is defined in degrees and represents a rotation around the color circle.
  **hue-rotate（） 函数** ：**该函数对元素施加色调旋转。该数值以度数定义，代表绕颜色圆圈旋转**。

## 二、Test

# CSS Layout and Effects Quiz CSS 布局与效果测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What term is used in CSS to describe when an element's content exceeds the size of its container?
  在 CSS 中，当元素内容超过其容器大小时，用什么术语来描述？

  Compression 压缩

  Padding 填充

  Overflow 溢出

  Correct! 正确！

  Underflow 下溢

- 2.

  What is the default behavior of CSS when content overflows an element?
  当内容溢出元素时，CSS 的默认行为是什么？

  Hiding the content. 隐藏内容。

  Clipping the content. 剪辑内容。

  Keeping the content visible.
  保持内容可见。

  Correct! 正确！

  Resizing the content. 调整内容大小。

- 3.

  Why does CSS typically avoid hiding content when there is overflow?
  为什么 CSS 通常避免在溢出时隐藏内容？

  To maintain the original layout and design.
  保持原有的布局和设计。

  To ensure all content is accessible to users.
  以确保所有内容都能被用户访问。

  Correct! 正确！

  To prevent performance issues in the browser.
  为了防止浏览器性能问题。

  To allow for better search engine optimization.
  以便实现更好的搜索引擎优化。

- 4.

  How can you handle vertical overflow in CSS by hiding content or displaying scrollbars?
  你如何通过隐藏内容或显示滚动条来处理 CSS 中的垂直溢出？

  Use `overflow-y: visible` to hide content and `overflow-y: auto` to always display scrollbars.
  使用 `overflow-y：可见`隐藏内容，使用 `overflowy：auto` 来始终显示滚动条。

  Use `overflow-y: hidden` to hide content and `overflow-y: scroll` to always display scrollbars.
  使用 `overflow-y：hidden` 来隐藏内容，使用 `overflow-y：scroll` 来始终显示滚动条。

  Correct! 正确！

  Use `overflow-y: none` to hide content and `overflow-y: show` to display scrollbars.
  使用`溢出 y： none` 隐藏内容，使用 `overflow-y： show` 显示滚动条。

  Use `overflow-y: collapse` to hide content and `overflow-y: expand` to display scrollbars.
  使用 `overflow-y： collapse` 隐藏内容，使用 `overflow-y： expand` 显示滚动条。

- 5.

  How can you specify different horizontal and vertical scrolling behaviors in CSS?
  你如何在 CSS 中指定不同的水平和垂直滚动行为？

  By specifying two values for the `overflow` property, where the first value applies to `overflow-x` and the second value to `overflow-y`.
  通过为`溢出`性质指定两个值，第一个值适用于`溢出 x`，第二个值适用于溢`出 y`。

  Correct! 正确！

  By using the `scroll-x` and `scroll-y` properties.
  通过使用 `scroll-x` 和 `scroll-y` 属性。

  By specifying two values for the `overflow` property, where the first value applies to `overflow-y` and the second value to `overflow-x`.
  通过为`溢出`性质指定两个值，第一个值用于溢`出-y`，第二个值用于`溢出-x`。

  By specifying the same value for `overflow-x` and `overflow-y`.
  通过对`溢出 `x 和`溢出 y` 指定相同的值。

- 6.

  What does the `transform` CSS property allow you to do?
  `transform` CSS 属性允许你做什么？

  Change the color and font style of an element.
  更改元素的颜色和字体样式。

  Adjust the margin and padding of an element.
  调整元素的边距和填充。

  Rotate, scale, skew, and translate an element.
  旋转、缩放、倾斜和平移元素。

  Correct! 正确！

  Modify the visibility and display of an element.
  修改元素的可见性和显示。

- 7.

  How does the `transform: translate(15px, 200px)` property modify an element?
  属性如何 `transform: translate(15px, 200px)` 修改元素？

  It moves the element 15 pixels to the left and 200 pixels down from its original position.
  它会将元素向左移动15像素，向下移动200像素。

  It moves the element 15 pixels to the right and 200 pixels down from its original position.
  它会将元素向右移动15像素，向原位置向下移动200像素。

  Correct! 正确！

  It moves the element 15 pixels to the right and 200 pixels up from its original position.
  它会将元素向右移动15像素，向上移动200像素。

  It rotates the element 15 degrees in a clockwise direction.
  它使元件顺时针旋转15度。

- 8.

  What is the purpose of the CSS properties `overflow-x` and `overflow-y`?
  CSS 属性 `overflow-x` 和 `overflow-y` 的目的是什么？

  They control the horizontal and vertical overflow of an element's content.
  它们控制元素内容的水平和垂直溢出。

  Correct! 正确！

  They adjust the padding and margin of an element.
  它们调整元素的填充和边距。

  They define the visibility and display properties of an element.
  它们定义了元素的可见性和显示属性。

  They set the background color and font style of an element.
  它们设定元素的背景颜色和字体样式。

- 9.

  What is the purpose of the `margin` property in CSS?
  CSS 中 `margin` 属性的目的是什么？

  It defines the space around an element, outside of its border.
  它定义了一个元素边界之外的空间。

  Correct! 正确！

  It defines the space between the content and the border of an element.
  它定义了内容与元素边界之间的空间。

  It defines the space between the border and the padding of an element.
  它定义了元素边界与填充之间的空间。

  It defines the width and height of an element.
  它定义了元素的宽度和高度。

- 10.

  What does the content area of an element represent in CSS?
  元素的内容区域在 CSS 中代表什么？

  It defines the margins and padding around the element.
  它定义了元素周围的边距和填充。

  It contains the actual content of the element, such as text, images, and videos.
  它包含元素的实际内容，如文本、图片和视频。

  Correct! 正确！

  It defines the thickness of the element's border.
  它定义了元素边界的厚度。

  It controls the visibility of the element on the page.
  它控制该元素在页面上的可见性。

- 11.

  What is the difference between `content-box` and `border-box` in CSS?
  CSS 中 `content-box` 和 `border-box` 有什么区别？

  `content-box` is used for 2D elements, while `border-box` is used for 3D elements.
  `content-box` 用于二维元素，而`边框`框用于三维元素。

  `content-box` includes padding and border, while `border-box` includes only content dimensions.
  `content-box` 包含填充和边界，而 `border-box` 仅包含内容尺寸。

  `content-box` includes only content dimensions, while `border-box` includes content, padding, and border in the dimensions.
  `content-box` 仅包含内容维度，而 `border-box` 则包含内容、填充和边界。

  Correct! 正确！

  Both `content-box` and `border-box` include only the border dimensions.
  `content-box` 和 `border-box` 都只包含边界维度。

- 12.

  What is the purpose of CSS resets?
  CSS 重置的目的是什么？

  To minimize the size of CSS files by removing unused styles.
  通过移除未使用的样式来最小化 CSS 文件的大小。

  To apply default styles to all elements for faster loading.
  为所有元素应用默认样式以加快加载速度。

  To optimize images and fonts for better performance.
  为了优化图片和字体以提升性能。

  To remove default browser styling and ensure consistent styling across browsers.
  去除默认浏览器样式并确保各浏览器样式一致。

  Correct! 正确！

- 13.

  Which of the following is a common example of a CSS reset?
  以下哪一个是常见的 CSS 重置示例？

  normalize.css

  Correct! 正确！

  undo.css

  restore.css

  bootstrap.css

- 14.

  Which CSS property is used to apply changes such as rotation, scaling, and translation to elements?
  用哪个 CSS 属性来对元素应用旋转、缩放和平移等变化？

  `box-shadow`

  `z-index`

  `transform`

  Correct! 正确！

  `opacity`

- 15.

  How is the total width of an element calculated in CSS when using the `border-box` value for the `box-sizing` property?
  在 CSS 中，当使用 `border-box` 值作为 `box 大小`属性时，元素的总宽度是如何计算的？

  Total Width = Content Width
  总宽度 = 内容宽度

  Total Width = Content Width + Padding + Border + Margin
  总宽度 = 内容宽度 + 填充 + 边框 + 边距

  Total Width = Content Width + Padding + Border
  总宽度 = 内容宽度 + 填充 + 边框

  Correct! 正确！

  Total Width = Content Width + Border + Margin
  总宽度 = 内容宽度 + 边框 + 边距

- 16.

  What is the purpose of the `filter` property in CSS?
  CSS 中`过滤器`属性的目的是什么？

  Modifying the visual appearance of an element by using various graphical effects.
  通过使用各种图形效果来修改元素的视觉外观。

  Correct! 正确！

  Changing the background color and texture of an element.
  改变元素的背景颜色和纹理。

  Altering the size and position of an element.
  改变元素的大小和位置。

  Changing the scale and rotation of an element.
  改变元素的比例和旋转。

- 17.

  What does the CSS property `filter: grayscale(50%);` do to an element?
  CSS 属性`过滤：灰度（50%）;` 对元素做什么？

  It decreases the contrast of the element by 50%.
  它会使元素的对比度降低50%。

  It applies a 50% grayscale effect to the element.
  它会给元素施加50%的灰度效果。

  Correct! 正确！

  It increases the brightness of the element by 50%.
  它会使元素亮度增加50%。

  It applies a sepia effect to the element.
  它会给元素施加棕褐色效果。

- 18.

  What is the purpose of the `contrast()` function in CSS?
  CSS 中 `contrast（）` 函数的目的是什么？

  It adjusts the brightness of the image, where `0%` makes it black and `100%` makes it white.
  它会调整图像的亮度，0`%` 是黑色，`100%` 是白色。

  It adjusts the contrast of the image, where `100%` makes it grey, `0%` has no effect, and values over `100%` increase contrast.
  它会调整图像的对比度，`100%` 会变成灰色，`0%` 不影响，超过 `100%` 的值会增加对比度。

  It adjusts the contrast of the image, where `0%` makes it grey, `100%` has no effect, and values over `100%` increase contrast.
  它会调整图像的对比度，0`%` 会变灰，`100%` 不影响，值大于 `100%` 会增加对比度。

  Correct! 正确！

  It adjusts the opacity of the image, where `0%` makes it transparent and `100%` makes it opaque.
  它会调整图像的不透明度，0`%` 是透明的，`100%` 是不透明的。

- 19.

  What is the purpose of the `hue-rotate()` function in CSS?
  CSS 中 `hue-rotate（）` 函数的目的是什么？

  It rotates an image clockwise by a certain number of degrees.
  它会顺时针旋转图像一定度数。

  It applies a color shift, where the `angle` value defines the number of degrees to rotate around the color circle.
  它应用了色移，` 角度值决定`了绕颜色圆旋转的度数。

  Correct! 正确！

  It adjusts the saturation and contrast of an image.
  它通过调整图像的饱和度和对比度。

  It changes the brightness of an image.
  它改变了图像的亮度。

- 20.

  What is margin collapsing in CSS?
  CSS 中的 margin 崩溃是什么？

  When the margin of an element is set to a negative number and this causes issues in the layout.
  当元素的边缘被设置为负数时，这会在布局中引发问题。

  When the margin of an element is decreased by the padding and this changes the element's dimensions.
  当元素的边界被填充物减小，从而改变该元素的尺寸时。

  When the margin of an element is ignored by the browser, so it's not visible.
  当浏览器忽略元素的边界，导致它不可见时。

  When the vertical margins of adjacent elements overlap, so they are combined into a single margin.
  当相邻元素的垂直边距重叠时，它们会合并成一个边际。

  Correct! 正确！

You have 20 out of 20 questions correct.
你答对了20道题中的20道。