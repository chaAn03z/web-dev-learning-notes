# 测试14 Responsive Web Design Review

## 一、Review

### 1、Responsive Web Design 响应式网页设计

- **Definition**: The core principle of responsive design is adaptability – the ability of a website to adjust its layout and content based on the screen size and capabilities of the device it's being viewed on.
  **定义** ：响应式设计的核心原则是适应性——网站能够根据所观看设备的屏幕大小和功能调整布局和内容。
- **Fluid grids**: These use relative units like percentages instead of fixed units like pixels, allowing content to resize and reflow based on screen size.
  **流动网格** ：这些网格使用相对单位，如百分比，而非固定单位如像素，允许内容根据屏幕大小调整大小和重排。
- **Flexible images**: These are set to resize within their containing elements, ensuring they don't overflow their containers on smaller screens.
  **灵活图片** ：这些图片会在其包含的元素内调整大小，确保在较小屏幕上不会溢出容器。

### 2、Media Queries 媒体查询

- **Definition**: This allows developers to apply different styles based on the characteristics of the device, primarily the viewport width.
  **定义** ：这允许开发者根据设备的特性，主要是视口宽度，应用不同的样式。

```css
@media screen and (min-width: 768px) {
  /* Styles for screens at least 768px wide */
}
```

- **all Media Type**: This is suitable for all devices. This is the default if no media type is specified.
  **所有媒体类型** ：适用于所有设备。如果没有指定媒体类型，这就是默认设置。
- **print Media Types**: This is intended for paged material and documents viewed on a screen in print preview mode.
  **印刷媒体类型** ：**适用于在印刷预览模式下通过屏幕查看的分页材料和文档**。
- **screen Media Types**: This is intended primarily for screens.
  **屏幕媒体类型** ：**主要面向屏幕**。
- **aspect-ratio**: This describes the ratio between the width and height of the viewport.
  **aspect-ratio**：**描述视口宽度与高度的比值**。

```css
@media screen and (aspect-ratio: 16/9) {
  /* Styles for screens with a 16:9 aspect ratio */
}
```

- **orientation**: This is used to indicate whether the device is in landscape or portrait orientation.
  **方向 **：用于表示设备是横向还是竖向。

```css
@media screen and (orientation: landscape) {
  /* Styles for landscape orientation */
}
```

- **resolution**: This is used to describe the resolution of the output device in dots per inch (dpi) or dots per centimeter (dpcm).
  **分辨率 **：用来描述输出设备的分辨率，单位为每英寸点数（dpi）或点数每厘米（DPCM）。

```css
@media screen and (min-resolution: 300dpi) {
  /* Styles for high-resolution screens */
}
```

- **hover**: This is used to test whether the primary input mechanism can hover over elements.
  **悬停 **：用于测试主输入机制是否能悬停在元素上方。

```css
@media (hover: hover) {
  /* Styles for devices that support hover */
}
```

- **prefers-color-scheme**: This is used to detect if the user has requested a light or dark color theme.
  **偏好色彩方案 **：用于检测用户请求的浅色或深色主题。
- **Media Queries and Logical Operators**: The and operator is used to combine multiple media features, while not and only can be used to negate or isolate media queries.
  **媒体查询与逻辑运算符** ： 与运算符用于组合多个媒体特征 ，而仅可用于否定或隔离媒体查询。

```css
@media screen and (min-width: 768px) and (orientation: landscape) {
  /* Styles for landscape screens at least 768px wide */
}
```

### 3、Common Media Breakpoints 常见媒体断点

- **Definition**: Media breakpoints are specific points in a website's design where the layout and content adjust to accommodate different screen sizes. There are some general breakpoints that you can use to target phones, tablets and desktop screens. But it is not wise to try to chase down every single possible screen size for different devices.
  **定义** ：媒体断点是网站设计中特定点，布局和内容会根据不同屏幕尺寸进行调整。有一些通用断点可以用来针对手机、平板和桌面屏幕。但试图为不同设备追逐所有可能的屏幕尺寸并不明智。

```css
/* Styles for screens wider than 768px */
@media screen and (min-width: 768px) {
  body {
    font-size: 1.125rem;
  }
}
```

- **Small Devices (smartphones)**: up to 640px
  **小型设备（智能手机）：** 最高 640 像素
- **Medium Devices (tablets)**: 641px to 1024px
  **中等设备（平板）：**641px 至 1024px
- **Large Devices (desktops)**: 1025px and larger
  **大型设备（台式机）：**1025px 及以上

### 4、Mobile first approach 移动优先方法

- **Definition**: The mobile-first approach is a design philosophy and development strategy in responsive web design that prioritizes creating websites for mobile devices before designing for larger screens.
  **定义** ：移动优先方法是一种响应式网页设计中的一种设计理念和发展策略，优先为移动设备创建网站，然后再设计大屏幕。

```css
/* Base styles for mobile */
.container {
  width: 100%;
  padding: 10px;
}

/* Styles for larger screens */
@media screen and (min-width: 768px) {
  .container {
    width: 750px;
    margin: 0 auto;
    padding: 20px;
  }
}

@media screen and (min-width: 1024px) {
  .container {
    width: 960px;
  }
}
```

## 二、Test

### 1、Responsive Web Design Quiz 响应式网页设计测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What are breakpoints in responsive web design?
  响应式网页设计中的断点是什么？

  Specific points in a design where the layout and content adjust to accommodate different screen sizes.
  设计中的具体点，布局和内容会根据不同屏幕尺寸进行调整。

  Correct! 正确！

  Specific points used to set the columns and rows for a grid or flex layout.
  具体点用于设置网格或弹性布局的列行。

  Specific points in a design where floats overlap with other elements on the page.
  设计中浮点与页面其他元素重叠的特定点。

  Specific points used to determine how a tabular layout will behave on the page.
  具体点用于确定表格版面在页面上的表现。

- 2.

  Which of the following is NOT a breakpoint used for smaller devices?
  以下哪一个不是用于小型设备的断点？

  320px

  480px

  600px

  960px

  Correct! 正确！

- 3.

  What is the main purpose of using media queries in responsive web design?
  在响应式网页设计中使用媒体查询的主要目的是什么？

  To apply different styles based on the screen size or device type.
  根据屏幕大小或设备类型应用不同样式。

  Correct! 正确！

  To change the color scheme of the page for Safari browsers.
  更改 Safari 浏览器页面的配色方案。

  To adjust margins and padding for layouts using CSS flexbox.
  用 CSS Flexbox 调整布局的边距和填充。

  To create animations for table layouts.
  为表格布局制作动画。

- 4.

  Which media feature in a media query checks the width of the browser window?
  媒体查询中哪个媒体功能会检查浏览器窗口的宽度？

  min-width

  Correct! 正确！

  set-width

  allow-width

  accept-width

- 5.

  What will the following code do?
  以下代码将起什么作用？

  ```css
  @media screen and (min-width: 768px) {
    /* Styles go here */
  }
  ```

  This will ignore styles for screens that are 768px wide.
  这样可以忽略 768px 宽屏幕的样式。

  This will apply styles for screens that are smaller than 768px.
  这会为小于 768px 的屏幕应用样式。

  This will apply styles for screens that are only 768px wide.
  这会为仅 768px 宽的屏幕应用样式。

  This will apply styles for screens that are 768px and wider.
  这会为 768px 及以上的屏幕应用样式。

  Correct! 正确！

- 6.

  What does mobile-first design emphasize?
  移动优先设计强调什么？

  Designing for smaller devices only and ignoring the others.
  只为小型设备设计，忽视其他设备。

  Designing for mobile devices built by Apple only.
  专为苹果制造的移动设备设计。

  Designing for smaller screens first and scaling up for larger devices.
  先为小屏幕设计，再为更大设备扩展。

  Correct! 正确！

  Designing for smaller Android screens first and ignoring Apple devices.
  首先设计的是更小的安卓屏幕，忽视苹果设备。

- 7.

  Which media query will apply styles when the device's width is between 600px and 1200px?
  当设备宽度在 600px 到 1200px 之间时，哪个媒体查询会应用样式？

  @media screen and (max-width: 1200px)

  @media screen and (min-width: 600px) and (max-width: 1200px)

  Correct! 正确！

  @media screen and (width: 800px)

  @media screen and (min-width: 600px)

- 8.

  Which of the following is NOT a valid media type?
  以下哪一种不是有效的媒体类型？

  all

  print

  poster

  Correct! 正确！

  screen

- 9.

  Which of the following media types is intended for paged material and documents viewed on a screen in print preview mode?
  以下哪种媒体类型适合在印刷预览模式下的页面材料和文档？

  print

  Correct! 正确！

  screen

  flex

  aspect-ratio

- 10.

  What does the aspect-ratio do in media queries?
  在媒体查询中， 长片比的作用是什么？

  It describes the ratio between flex properties in a flex layout.
  它描述了在弹性布局中弯曲属性的比例。

  It describes the ratio between rows and columns for table layouts.
  它描述了表格布局中行与列的比例。

  It describes the ratio between the x and y axis for grid containers.
  它描述了网格容器中 x 轴和 y 轴的比例。

  It describes the ratio between the width and height of the viewport.
  它描述了视口宽度与高度的比例。

  Correct! 正确！

- 11.

  Which of the following is used to indicate whether the device is in landscape or portrait orientation?
  以下哪一项用于指示设备是横向还是竖向？

  apply-orientation

  set-orientation

  orientation

  Correct! 正确！

  oriente

- 12.

  Which of the following is commonly used to target desktop screens and larger?
  以下哪种通常用于桌面及更大屏幕？

  

  @media screen and (min-width: 1400px) {  /* Styles go here */ } 

  Correct! 正确！

  

  @media screen and (min-width: 14000px) {  /* Styles go here */ } 

  

  @media screen and (min-width: 140000px) {  /* Styles go here */ } 

  

  @media screen and (min-width: 140px) {  /* Styles go here */ } 

- 13.

  Which of the following is used to detect if the user has requested a light or dark color theme?
  以下哪一项用于检测用户请求的浅色或深色主题？

  prefers-color-scheme

  Correct! 正确！

  allow-colors-scheme

  apply-color-scheme

  set-colors-scheme

- 14.

  Which of the following is used to test whether the primary input mechanism can hover over elements?
  以下哪一项用于测试主输入机制是否能悬停在元素上方？

  

  @media (set: hover) {  /* Styles for devices that support hover */ } 

  

  @media (apply: hover) {  /* Styles for devices that support hover */ } 

  

  @media (hover: apply) {  /* Styles for devices that support hover */ } 

  

  @media (hover: hover) {  /* Styles for devices that support hover */ } 

  Correct! 正确！

- 15.

  Which of the following is NOT a type of logical operator you can use with media queries?
  以下哪一种不是你不能在媒体查询中使用的逻辑运算符？

  and

  not

  only

  accept

  Correct! 正确！

- 16.

  Which of the following breakpoints is commonly used for tablets in responsive web design?
  在响应式网页设计中，平板常用的断点有哪些？

  1920px

  768px

  Correct! 正确！

  480px

  2560px

- 17.

  Which of the following is the correct way to apply the aspect-ratio in a media query?
  以下哪种方式是媒体查询中正确应用切面比率的方法？

  

  @media screen and (aspect-ratio: 16/9) {  /* Styles for screens with a 16:9 aspect ratio */ } 

  Correct! 正确！

  

  @media screen and (aspect-ratio: 16=9) {  /* Styles for screens with a 16:9 aspect ratio */ } 

  

  @media screen and (aspect-ratio: 16:9) {  /* Styles for screens with a 16:9 aspect ratio */ } 

  

  @media screen and (aspect-ratio: 16-9) {  /* Styles for screens with a 16:9 aspect ratio */ } 

- 18.

  **Which CSS property is used to create a layout that adjusts based on screen size without media queries?**
  **用哪种 CSS 属性来创建一个根据屏幕大小调整布局而不使用媒体查询？**

  **float**

  **width: 100%;**

  **Incorrect. 不對。**

  **flex**

  **Correct! 正确！**

  **display: block;**

- 19.

  Which of the following can be used to target landscape screens 768px and larger?
  以下哪种可以用来定位横屏，768px 及以上？

  

  @media screen and (min-width: 768px) and (orientation: landscape) {  /* Styles go here */ } 

  Correct! 正确！

  

  @media screen and (min-width: 768px) and (landscape: orientation) {  /* Styles go here */ } 

  

  @media screen and (min-width: 768px) and (landscape: set) {  /* Styles go here */ } 

  

  @media screen and (max-width: 768px) and (orientation: landscape) {  /* Styles go here */ } 

- 20.

  What is the default media type if no media type is specified?
  如果没有指定媒体类型，默认的媒体类型是什么？

  all

  Correct! 正确！

  print

  screen

  mobile

You have 19 out of 20 questions correct.
你20题中有19题答对了。

## 三、认证项目

### 1、Build a Technical Documentation Page建立技术文档页面

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Technical Documentation Page</title>
    <link href="styles.css"rel="stylesheet">
  </head>

  <body>
    <header>
    <h1>JavaScript_and_Java技术文档主题的文本</h1>
    </header>
    
    <main id="main-doc">
      <section class="main-section" id="JavaScript_and_Java">
        <header>JavaScript and Java</header>
        <nav id="navbar">
          <header>目录：</header>
        <ol type="I">
          <li><a class="nav-link" href="#JavaScript_and_Java">JavaScript and Java</a></li>
          <li><a class="nav-link" href="#JavaScript_and_Java2">JavaScript and Java2</a></li>
          <li><a class="nav-link" href="#JavaScript_and_Java3">JavaScript and Java3</a></li>
          <li><a class="nav-link" href="#JavaScript_and_Java4">JavaScript and Java4</a></li>
          <li><a class="nav-link" href="#JavaScript_and_Java5">JavaScript and Java5</a></li>
        <ol>
        </nav>
        <p>p1<p>
        <p>p2<p>
        <code>code 1{}</code>
      </section>

      <section class="main-section" id="JavaScript_and_Java2">
        <header >JavaScript and Java2</header>
        <p>p3<p>
        <p>p4<p>
        <code>code 2{}</code>
      </section>

      <section class="main-section" id="JavaScript_and_Java3">
        <header>JavaScript and Java3</header>
        <p>p5<p>
        <p>p6<p>
        <code>code 3{}</code>
      </section>

      <section class="main-section" id="JavaScript_and_Java4">
        <header >JavaScript and Java4</header>
        <p>p7<p>
        <p>p8<p>
        <code>code 4{}</code>
      </section>

      <section class="main-section" id="JavaScript_and_Java5">
        <header >JavaScript and Java5</header>
        <p>p9<p>
        <p>p0<p>
        <code>code 5{}</code>
      </section>
    </main>
  </body>
</html>
```

#### （2）CSS

```CSS
@media screen and (min-width:768px){
  *{
  font-size:1.2rem;
  }
}
```

