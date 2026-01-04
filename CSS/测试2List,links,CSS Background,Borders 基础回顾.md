# 测试2List,links,CSS Background,Borders 基础回顾

## 一、Lists, Links, CSS Background and Borders Review 列表、链接、CSS 背景与边界评测

### 1、Styling Lists 造型列表

- **`line-height` Property**: This property is used to create space between lines of text. The accepted `line-height` values include the keyword `normal`, numbers, percentages and length units like the `em` unit.
  **行高属性line-height** ：该属性用于在**文本行之间创建空隙**。被接受的行高**值**包括关键词**法线、数字 、百分比和长度单位，如em单位**。**`normal`, numbers, percentages** and **length units like the `em`** unit
- **`list-style-type` Property**: This property is used to specify the marker for a list item. Acceptable values can include a circle, disc, or decimal.
  **列表样式类型list-style-type属性** ：该属性**用于指定列表项的标记器**。可接受的数值可以**包括圆圈、圆盘或十进制。 circle, disc, or decimal.**
- **`list-style-position` Property**: This property is used to set the position for the list marker. The only two acceptable values are inside and outside.
  **list-style-position列表样式位置属性** ：该属性用于设置列表标记的位置。唯一可接受的两个数值是**内侧和外侧 inside and outside。**inside 和 outside 可以用于将标记与列表内容对齐
- **`list-style-image` Property**: This property is used to use an image for the list item marker. A common use case is to use the `url` function with a value set to a valid image location.
  **list-style-image 属性** ：该属性用于使用图片作为列表项标记。一个常见的用例是使用 **URL 函数**， 并将值设置为有效的图片位置。

### 2、Spacing list items using `margin` 使用边距来间距列表项

- Apart from `line-height`, margins can also be used in CSS to enhance the spacing and readability of list items.
  **除了line-height外，边距margins还可以在 CSS 中用于提升列表项的间距和可读性。**
- Margins create space outside each `li` element, allowing control over the gap between list items.
  边距在**每个li元素外留出空间**，便于**控制列表项目之间的间隙**。
- `margin-bottom` is used to create space below each list item. For example, `margin-bottom: 10px;` will create a 10-pixel gap below each list item.
  **margin-bottom用于在每个列表项目下方留出空格**。例如，`margin-bottom： 10px;` 会在每个列表项下方形成 10 像素的空隙。

### 3、Styling Links 样式链接

- **`pseudo-class`**: This is a keyword added to a selector that allows you to select elements based on a particular state. Common states would include the `:hover`, `:visited` and `:focus` states.
  **pseudo-class伪类**：这是一个**添加到选择器中的关键字**，**允许你根据特定状态选择元素**。常见状态**包括 ：hover、：visited 和 ：focus 状态。**
- **`:link pseudo-class`**: This pseudo-class is used to style links that have not be visited by the user.
  **:link pseudo-class**：该伪类**用于为用户未访问的链接进行样式**。
- **`:visited pseudo-class`**: This pseudo-class is used to style links where a user has already visited.
  **：visited** 伪类 ：该伪类用于为用户**已访问的链接进行样式化**。
- **`:hover pseudo-class`**: This pseudo-class is used to style an elements where a user is actively hovering over them.
  **：hover 伪类** ：该伪类用于设计用户主动滑鼠在元素上方的元素。
- **`:focus pseudo-class`**: This pseudo-class is used to style an element when it receives focus. Examples would include `input` or `select` elements where the clicks or tabs on the element to focus it.
  **：focus 伪类** ：该伪类用于在元素获得焦点时进行样式。例如输入或选择元素，点击或按键聚焦元素。
- **`:active pseudo-class`**: This pseudo-class is used to style an element that was activated by the user. A common example would be when the user clicks on a button.
  **：active 伪类** ：该伪类用于为用户**激活的元素**进行样式化。一个常见的例子是用户点击按钮。

### 4、Working with Backgrounds and Borders 与背景与边界合作

- **`background-size` Property**: This property is used to set the background size for an element. Some common values include `cover` for the background image to cover the entire element and `contain` for the background image to fit within the element.
  **background-size属性：**该属性用于**设置元素的背景大小**。一些常见的值包括覆盖覆盖整个元素的背景**图像的 cover，以及contain的背景图像以适应元素。**
- **`background-repeat` Property**: This property is used to determine how background images should be repeated along the horizontal and vertical axes. The default value for `background-repeat` is `repeat` meaning the image will repeat both horizontally and vertically. You can also specify that there should be no repeat by using the `no-repeat` property.
  **背景重复性质`background-repeat Property** ：该性质用于确定背景图像在水平和垂直轴上的重复方式。 **背景重复的默认值是重复** ，意味着图像会在水平和垂直方向上重复。你也可以用无重复性质指定不重复。
- **`background-position` Property**: This property is used to specify the position of the background image. It can be set to a specific length, percentage, or keyword values like `top`, `bottom`, `left`, `right`, and `center`.
  **background-position Property背景位置属性**：该属性用于指定背景图像的位置。**它可以设置为特定的长度、百分比或关键词值，如top, bottom, left, right, and center.**
- **`background-attachment` Property**: This property is used to specify whether the background image should scroll with the content or remain fixed in place. The main values are `scroll` (default), where the background image scrolls with the content, and `fixed`, where the background image stays in the same position on the screen.
  **background-attachment 属性** ：该属性用于**指定背景图像是否应随内容滚动或保持固定**。主要数值是**滚动 （默认），scroll（default）背景图像随内容滚动 ;固定（fixed）， 背景图像保持在屏幕上的同一位置**。
- **`background-image` Property**: This property is used to set the background image of an element. You can set multiple background images at the same time and use either the `url`, `radial-gradient` or `linear-gradient` functions as values.
  **background-image Property背景图像属性** ：该属性用于**设置元素的背景图像**。你可以同时设置多个背景图像，**并使用url网址 、 radial-gradient径向渐变或linear-gradient线性渐变函数作为数值**。
- **`background` Property**: This is the shorthand property for setting all background properties in one declaration. Here is an example of setting the background image and setting it to not repeat: `background: no-repeat url("example-url-goes-here");`
  **backgroundProperty**：这是**将所有背景属性集中在一个声明中设置的简写属性**。这里有一个设置背景图像并设置不重复的示例： **background: no-repeat url("example-url-goes-here")**;
- **Good Contrast for Background and Foreground Colors**: It is important to ensure that the background and foreground colors have good contrast to make the text readable. The Web Content Accessibility Guidelines (WCAG) recommend a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text.
  **背景和前景色的良好对比度：确保背景和前景色对比度良好，使文本易于阅读非常重要。网页内容无障碍指南（WCAG）建议普通文本的最低对比度为 4.5：1，大文字为 3：1。**

### 5、Borders 边界

- **`border-top` Property**: This property is used to set the styles for the top border of an element. `border-top: 3px solid blue;` sets a **3-pixel-wide solid** blue border on the top side of the element.
  **border-top 属性** ：该属性用于设置元素顶部边界的样式。 **边框顶部：3px 纯蓝色**; 在元素顶部设置一个 3 像素宽的实心蓝色边框。**border-top: 3px solid blue**
- **`border-right` Property**: This property is used to set the styles for the right border of an element. `border-right: 2px solid red;` sets a 2-pixel-wide solid red border on the right side of the element.
  **border-right 属性** ：该属性用于设置元素右边界的样式。 右边边界：2 像素实心红色; 在元素右侧设置一个 2 像素宽的实心红色边框。border-right: 2px solid red
- **`border-bottom` Property**: This property is used to set the styles for the bottom border of an element. `border-bottom: 1px dashed green;` sets a 1-pixel-wide dashed green border on the bottom side of the element.
  **border-bottom 属性** ：该属性用于设置元素底部边界的样式。在元素底部 border-bottom: 1px dashed green; 设置一个 1 像素宽的虚线绿色边框。
- **`border-left` Property**: This property is used to set the styles for the left border of an element. `border-left: 4px dotted orange;` sets a 4-pixel-wide dotted orange border on the left side of the element.
  **border-left 属性** ：该属性用于设置元素左边界的样式。在元素左侧 border-left: 4px dotted orange; 设置一个 4 像素宽的虚点橙色边框。
- **`border` Property**: This is the shorthand property for setting the width, style, and color of an element's border. **`border: 1px solid black;` sets a 1-pixel-wide solid black border.**
  border 属性 ：这是设置元素边界宽度、样式和颜色的简写属性。 边框：1px 纯黑; 设置一个宽 1 像素的实心黑色边框。
- **`border-radius` Property**: This property is used to create rounded corners for an element's border.
  **border-radius 属性 ：该属性用于为元素的边界创建圆角。**
- **`border-style` Property**: This property is used to set the style of an element's border. Some accepted values include `solid`, `dashed`, `dotted`, and `double`.
  **border-style 属性 ：该属性用于设置元素边界样式。一些被接受的数值包括实心 、 虚线 、 虚线和双线 。**

### 6、Gradients 梯度

- **`linear-gradient()` Function**: This CSS function is used to create a transition between multiple colors along a straight line.
  **线性渐变函数linear-gradient() Function ：该 CSS 函数用于在直线上创建多种颜色之间的过渡。**
- **`radial-gradient()` Function**: This CSS function creates an image that radiates from a particular point, like a circle or an ellipse, and gradually transitions between multiple colors.
  **radial-gradient() Function径向渐变函数 ：该 CSS 函数从特定点（如圆或椭圆）辐射出图像，并逐渐在多种颜色间过渡。**

## 二、测试

CSS Backgrounds and Borders Quiz
CSS 背景与边界测验
To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

1.

What kind of values can the line-height property accept?
线高属性能接受哪些类型的值？

Only keyword values like inherit
只有像继承这样的关键词值
Numbers, percentages, and length units
数字、百分比和长度单位
Correct!  正确！

Only pixel values  只有像素值
Only em units  仅以单位为单位
2.

Which of the following is not a valid value for line-height?
以下哪一项不是行高的有效值？

150%
2em
bold
Correct!  正确！

normal
3.

What does list-style-type control?
列表类型控制什么？

The alignment of list items
列表项目的对齐
The position of a list marker
列表标记的位置
The marker symbol used in a list
列表中使用的标记符号
Correct!  正确！

The spacing of list items
列表项目的间距
4.

Which value is not valid for list-style-type?
列表样式类型中哪个值不适用？

hexagon
Correct!  正确！

disc
circle
square
5.

What are the two acceptable values for list-style-position?
列表式位置的两个可接受值是什么？

top and bottom
顶部和底部
inside and outside
内外
Correct!  正确！

inline and block
直联与分组
left and right
左和右
6.

Which CSS property adds spacing outside each list item to improve readability?
哪个 CSS 属性会在每个列表项外增加间距以提高可读性？

padding
text-indent
line-height
margin
Correct!  正确！

7.

What does the :link pseudo-class target?
：link 伪职业的目标是什么？

Unvisited links  未访问链接
Correct!  正确！

Already visited links  已访问链接
Hovered links  悬浮链接
All hyperlinks  所有超链接
8.

What pseudo-class styles a link when the user has already clicked on it?
当用户已经点击链接时，什么伪类会为链接做样式？

:hover
:focus
:link
:visited
Correct!  正确！

9.

Which pseudo-class styles an element when it gains input focus?
哪个伪职业在元素获得输入焦点时会为它做样式？

:visited
:focus
Correct!  正确！

:hover
:target
10.

When does the :active pseudo-class apply?
：active 伪职业什么时候适用？

When the browser finishes rendering
当浏览器完成渲染时
When the link is first loaded
链接首次加载时
When the user is not interacting
当用户不参与时
When a user clicks or taps the element
当用户点击或点击元素时
Correct!  正确！

11.

Which pseudo-class is used for hover effects?
悬浮效果用的是哪个伪职业？

:link
:click
:hover
Correct!  正确！

:active
12.

What does background-size: cover do?
背景大小：封面是做什么的？

Scales the image to fill the element while preserving aspect ratio
将图像缩放以填满元素，同时保持宽高比
Correct!  正确！

Fixes the image in one position
将图像固定在一个位置
Crops the image  裁剪图像
Repeats the image in all directions
在所有方向重复该图像
13.

Which value of background-repeat will repeat the background image both horizontally and vertically?
哪个背景重复值会同时重复背景图像的水平和垂直方向？

space
repeat-x
no-repeat
repeat
Correct!  正确！

14.

Which property sets where the background image is placed?
哪些属性设置了背景图像的位置？

background-location
background-place
background-origin
background-position
Correct!  正确！

15.

What value of background-attachment keeps the image fixed when scrolling?
背景附加值是多少让画面在滚动时保持固定？

sticky
static
fixed
Correct!  正确！

scroll
Incorrect.  不對。

16.

Which of the following correctly sets a background image that doesn’t repeat and is centered?
以下哪种方法能正确设置一个不重复且居中的背景图像？

background: no-repeat-center img("img.png");
background-position: center no-repeat url("img.png");
background: center no-repeat url("img.png");
Correct!  正确！

background: image url("img.png") center;
17.

Which property is used to set the top, right, bottom, and left borders in a single declaration?
在单一声明中，使用哪个属性来设置顶部、右边、底部和左边框？

border
Correct!  正确！

outline
border-radius
border-style
18.

What effect does setting border-radius: 10px; have on an element?
设置边界半径：10px; 对元素有什么影响？

It changes the border's opacity
它改变了边界的不透明性
It rounds the corners of the element
它会圆润元素的角
Correct!  正确！

It creates a 10-pixel border
它会生成一个10像素的边框
It adds a 10px shadow
它会增加10像素的阴影
19.

Which of the following CSS rules correctly creates a linear gradient from red to yellow?
以下哪条 CSS 规则正确地创建了从红色到黄色的线性渐变？

background: gradient-linear(red to yellow);
background: linear-gradient(red, yellow);
Correct!  正确！

background: linear(red, yellow);
background-color: gradient(red, yellow);
20.

Which of the following CSS declarations correctly applies a radial gradient from white in the center to blue at the edges?
以下哪项 CSS 声明正确地将中心白色到边缘蓝色的径向渐变应用？

background: linear-gradient(white to blue);
background: radial-gradient(blue, white);
background: radial-gradient(white, blue);
Correct!  正确！

background: gradient-radial(white to blue);
You have 19 out of 20 questions correct.
你20题中有19题答对了。