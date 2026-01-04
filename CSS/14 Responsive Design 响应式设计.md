# 14 Responsive Design 响应式设计

## 一、响应式设计的最佳实践Responsive Web Design

### 1、什么是响应式网页设计？它与 CSS Grid 和 Flexbox 等工具有什么关系？

Responsive web design is an approach to web development that aims to create websites that provide an optimal viewing and interaction experience across a wide range of devices, from desktop computers to mobile phones.
响应式网页设计是一种网页开发方法，旨在创建能够在**从台式机到手机等多种设备上提供最佳浏览和交互体验**的网站。

The core principle of responsive design is adaptability – the ability of a website to adjust its layout and content based on the screen size and capabilities of the device it's being viewed on.
响应式设计的核心原则是适应性——**网站能够根据屏幕大小和所观看设备的功能调整布局和内容**。

Responsive design typically relies on three main components - fluid grids, flexible images, and media queries:
响应式设计通常依赖三个主要组成部分——**流体网格、灵活图像、媒体查询**：

- Fluid grids use relative units like percentages instead of fixed units like pixels, allowing content to resize and reflow based on screen size.
  **Fluid grids流体网格**使用**相对单位**，如百分比，而非固定单位如像素，**允许内容根据屏幕大小调整大小和重新流排**。
- Flexible images are set to resize within their containing elements, ensuring they don't overflow their containers on smaller screens.
  **Flexible images灵活图像**会在其包含元素内调整大小，确保在较小屏幕上不会溢出容器。
- And, media queries allow developers to apply different styles based on the characteristics of the device, primarily the viewport width. You will learn more about media queries in future lessons.
  此外，**media queries媒体查询**允许**开发者根据设备特性**，**主要是视口宽度，应用不同的样式**。你将在未来的课程中学到更多关于媒体查询的信息。

The relationship between responsive web design and tools like CSS Grid and Flexbox is symbiotic. While responsive design is a concept or approach, CSS Grid and Flexbox are practical tools that make implementing responsive designs much easier and more efficient.
**响应式网页设计与 CSS Grid 和 Flexbox 等工具之间的关系是共生的**。

虽然响应式设计是一种概念或方法，但 CSS 网格和 Flexbox 是实用的工具，使响应式设计的实施更加简单高效。

In previous lessons you learned how to work with Flexbox and in future lessons you will learn how to work with CSS Grid. But for now, here is a brief introduction into CSS Grid.
**之前的课程你已经学会了如何使用 Flexbox，未来的课程中你将学习如何使用 CSS Grid。但现在，先简单介绍一下 CSS Grid**。

CSS Grid, is a two-dimensional layout system that allows for more complex arrangements. It's excellent for creating overall page layouts as well as smaller component layouts.
**CSS Grid网格是一种二维布局系统，允许更复杂的布局**。它非常适合创建整体页面布局以及较小的组件布局。

Here's an example of how CSS Grid can be used responsively:
以下是 CSS 网格响应式使用的示例：

```CSS
.grid-container {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .grid-container {
    grid-template-columns: 1fr 1fr;
  }
}

@media (min-width: 1024px) {
  .grid-container {
    grid-template-columns: 1fr 1fr 1fr;
  }
}
```

![image-20251225225828589](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251225225828589.png)

In this example, the grid starts with a single column on small screens, switches to two columns on medium-sized screens, and then to three columns on larger screens. This demonstrates how Grid can create responsive layouts that adapt to different screen sizes.
**在这个例子中，网格在小屏幕上从单一列开始，在中等大小屏幕上切换为两列，再在大屏幕上变成三列**。

**这展示了 Grid 如何创建响应式布局，适应不同屏幕尺寸**。

Both Flexbox and Grid offer significant advantages over older layout methods like **floats or table-based** layouts. They provide more flexibility and control, require less code, and are designed with responsiveness in mind. They allow developers to create complex, responsive layouts with relative ease, making them invaluable tools in implementing responsive web design.
**Flexbox 和 Grid 相比旧式布局方法如浮数点或基于表格的布局，都具有显著优势**。

**它们提供更多的灵活性和控制，所需的代码更少，并且设计时注重响应性**。

**它们使开发者能够相对轻松地创建复杂且响应式的布局，是实现响应式网页设计时不可或缺的工具**。

It's worth noting that Flexbox and Grid are often used together in responsive designs. Flexbox is typically used for components and one-dimensional layouts, while Grid is used for overall page structure and two-dimensional layouts. The choice between them often depends on the specific layout needs of the design.
**值得注意的是，Flexbox 和 Grid 经常在响应式设计中一起使用**。

**Flexbox 通常用于组件和一维布局，而 Grid 则用于整体页面结构和二维布局**。

**选择它们通常取决于设计的具体布局需求**。

In addition to Flexbox and Grid, other CSS features play important roles in responsive design.
除了 Flexbox 和 Grid，其他 CSS 功能在响应式设计中也发挥着重要作用。

The calc() function, for instance, allows for mixing units and performing calculations, which can be very useful in creating flexible layouts.
例如，**calc（） 函数允许混合单位和执行计算，这在创建灵活布局时非常有用**。

Responsive images are another crucial aspect of responsive web design. The srcset attribute and picture element in HTML5 allow for serving different image files based on device capabilities, ensuring that users don't download unnecessarily large image files on devices with smaller screens or lower resolution.
**响应式图片Responsive images是响应式网页设计的另一个关键方面**。

HTML5 中的 **srcset 属性**和**图片元素允许根据设备能力提供不同的图片文件**，**确保用户不会在屏幕较小或分辨率较低的设备上下载不必要的大图像文件**。

In conclusion, responsive web design is an approach that aims to create websites that work well on any device.
总之，响应式网页设计是一种旨在创建在任何设备上都能良好运行的网站的方法。

While it's a design philosophy rather than a specific technology, it relies heavily on CSS features like media queries, and is greatly facilitated by modern layout tools like Flexbox and Grid. These tools provide the flexibility and control needed to create truly responsive designs, allowing websites to adapt seamlessly to the ever-growing variety of devices used to access the web.
虽然这是一种设计理念而非具体技术，但它高度依赖 CSS 功能，如媒体查询，并且现代布局工具如 Flexbox 和 Grid 大大促进了这一点。这些工具提供了创造真正响应式设计所需的灵活性和控制力，使网站能够无缝适应日益多样化的访问网络设备。

### 2、Media Queries媒体查询是如何运作的？有哪些常见的媒体类型和功能Media Types and Features？

Media queries are a fundamental component of responsive web design, allowing developers to apply different styles based on the characteristics of the user's device or browser. They provide a way to tailor the presentation of content to a variety of devices without changing the content itself.
**媒体查询是响应式网页设计的基本组成部分，允许开发者根据用户设备或浏览器的特性应用不同的样式**。

**它们提供了一种方式，可以在不改变内容本身的情况下，针对多种设备定制内容呈现方式**。

At its core, a media query consists of a media type and one or more expressions that check for specific conditions. If these conditions are true, the corresponding styles are applied. This mechanism allows for the creation of responsive designs that adapt to different screen sizes, resolutions, and device capabilities.
**媒体查询的核心由一个媒体类型和一个或多个用于检查特定条件的表达式组成**。

**如果满足这些条件，则应用相应的样式**。

**这种机制使得能够创建响应式设计，适应不同的屏幕尺寸、分辨率和设备能力**。

The basic syntax of a media query in CSS looks like this:
CSS 中媒体查询的基本语法如下：

```CSS
@media mediatype and (feature: value) {
  /* CSS rules go here */
}
```

In this structure, mediatype specifies the type of media the query applies to, and the feature: value pair defines the condition that must be met for the styles to be applied.
在此结构中，**mediatype 指定查询应用的媒体类型**，**feature： value 部分定义了应用样式必须满足的条件**。

Media types describe the general category of a device. Let's talk about the most commonly used media types:
**媒体类型描述设备的一般类别**。**让我们来谈谈最常用的媒体类型**：

- all is suitable for all devices. This is the default if no media type is specified.
  **all所有设备都适用**。**如果没有指定媒体类型，这就是默认设置**。
- print is intended for paged material and documents viewed on a screen in print preview mode.
  **print打印适用于在打印预览模式下通过屏幕查看的分页材料和文档**。
- screen is intended primarily for screens.
  **screen屏幕主要面向屏幕。**

In the past, there were more media types. like handheld and tv, but most of these have been deprecated in favor of using features to more precisely target devices.
**过去，媒体类型更多。比如手持设备handheld和电视tv ，但大多数已经被淘汰，转而利用功能更精准地针对设备**。

Media features describe specific characteristics of the user agent, output device, or environment. Let's talk about some of the most commonly used media features. The width and height refers to the viewport width and height, and are often used with min- or max- prefixes for range queries. Here is an example:
媒体特征描述用户代理、输出设备或环境的具体特征。让我们来谈谈一些最常用的媒体功能。 

**width宽度和height高度指的是视口的宽度和高度**，**通常与min- or max-最小或最大前缀一起使用用于距离查询**。这里有一个例子：

```css
@media screen and (min-width: 768px) {
  /* Styles for screens at least 768px wide */
}
```

aspect-ratio describes the ratio between the width and height of the viewport. Here is an example:
**aspect-ratio横比描述了视口宽度与高度的比例**。这里有一个例子：

```css
@media screen and (aspect-ratio: 16/9) {
  /* Styles for screens with a 16:9 aspect ratio */
}
```

The orientation feature indicates whether the device is in landscape or portrait orientation. Here is an example:
**orientation方向功能显示设备是横向还是竖向**。这里有一个例子：

```css
@media screen and (orientation: landscape) {
  /* Styles for landscape orientation */
}
```

The resolution feature describes the resolution of the output device in dots per inch (dpi) or dots per centimeter (dpcm). Here is an example:
**resolution分辨率功能描述输出设备的分辨率，单位为每英寸点数（dpi）或点数每厘米（DPCM）**。这里有一个例子：

```css
@media screen and (min-resolution: 300dpi) {
  /* Styles for high-resolution screens */
}
```

The hover feature tests whether the primary input mechanism can hover over elements. Here is an example:
**hover悬浮功能测试主要输入机制是否能悬停在元素上方**。这里有一个例子：

```css
@media (hover: hover) {
  /* Styles for devices that support hover */
}
```

The prefers-color-scheme feature detects if the user has requested a light or dark color theme. Here is an example:
**prefers-color-scheme偏好配色方案功能检测用户请求的浅色或深色主题**。这里有一个例子：

```css
@media (prefers-color-scheme: dark) {
  /* Styles for dark mode */
}
```

Media queries can also combine multiple conditions using logical operators. The and operator is used to combine multiple media features, while not and only can be used to negate or isolate media queries. Here's an example that combines multiple features:
媒体查询还可以使用**逻辑运算符组合多种条件**。 **and与作符用于组合多个媒体特征 ，而not不能且只能用于否定或隔离媒体查询**。这里有一个结合多种功能的例子：

```css
@media screen and (min-width: 768px) and (orientation: landscape) {
  /* Styles for landscape screens at least 768px wide */
}
```

It's also possible to target multiple queries in a comma-separated list, which functions like an "or" operator:
也可以在**逗号分隔列表中针对多个查询，这类似于“或or”运算符**：

```css
@media screen and (min-width: 768px), print {
  /* Styles for screens at least 768px wide OR for print */
}
```

When working with media queries, it's important to consider the cascade. Media queries don't increase specificity – they just group conditional rules. The normal rules of the CSS cascade still apply within each media query.
**处理媒体查询时，重要的是要考虑层级联cascade反应**。

**媒体查询并不会增加具体性specificity**——**它们只是将条件规则分组起来**。

**CSS 级联的常规规则仍然适用于每个媒体查询**。

In practice, media queries are often used to create responsive layouts. A common pattern is to define a base style for mobile devices and then use media queries to enhance the layout for larger screens:
实际上，媒体查询常用于创建响应式布局。

一个常见的模式是**为移动设备定义一个基础样式，然后通过媒体查询来增强大屏幕的布局**：

```CSS
/* Base styles for mobile */
.container {
  width: 100%;
  padding: 15px;
}

/* Styles for tablets */
@media screen and (min-width: 768px) {
  .container {
    width: 750px;
    margin: 0 auto;
  }
}

/* Styles for desktops */
@media screen and (min-width: 1024px) {
  .container {
    width: 960px;
  }
}
```

This approach, known as "mobile-first" responsive design, ensures that the base styles are suitable for mobile devices, with enhancements added for larger screens.
**这种被称为“mobile-first移动优先”响应式设计的方法，确保基础样式适合移动设备，同时为更大屏幕提供增强功能**。

In conclusion, media queries are a powerful tool in CSS that allow for the creation of responsive, adaptable web designs. By understanding how to use different media types and features, developers can create websites that provide optimal user experiences across a wide range of devices and preferences. As web technologies continue to evolve, staying updated with new media features can help in creating more nuanced and user-friendly responsive designs.
**总之，媒体查询是 CSS 中的强大工具，能够创建响应式且可适应的网页设计**。

**通过理解如何使用不同媒体类型和功能，开发者可以创建能够在各种设备和偏好中提供最佳用户体验的网站**。

随着网络技术的不断发展，**保持对新媒体功能的更新有助于打造更细腻、用户友好的响应式设计**。

### 3、什么是媒体断点Media Breakpoints，现代设计中常见的断点又有哪些？

Media breakpoints are specific points in a website's design where the layout and content adjust to accommodate different screen sizes. These breakpoints are crucial in responsive web design, allowing developers to create websites that look and function well across various devices, from mobile phones to large desktop monitors.
**Media breakpoints媒体断点**

**是网站设计中特定位置，布局和内容会根据不同屏幕尺寸进行调整**。

这些断点在响应式网页设计中至关重要，使开发者能够创建在各种设备上（从手机到大型桌面显示器）上都表现良好且功能良好的网站。

In CSS, media breakpoints are implemented using media queries. These queries allow you to apply different styles based on the characteristics of the device, most commonly the viewport width. For example, you might set a breakpoint at 768 pixels to differentiate between mobile and tablet layouts.
**在 CSS 中，媒体断点是通过媒体查询实现的**。

**这些查询允许你根据设备的特性应用不同的样式，最常见的是视口宽度**。

**例如，你可以将断点设在 768 像素，以区分移动端和平板的布局**。

Here's a simple example of how a media query with a breakpoint might look in CSS:
**这里有一个带有断点的媒体查询在 CSS 中可能的简单示例**：

```CSS
/* Styles for screens wider than 768px */
@media screen and (min-width: 768px) {
  body {
    font-size: 1.125rem;
  }
}
```

When the screen width is 768 pixels or larger, the font size increases to 1.125rem which is 18 pixels. This demonstrates how breakpoints can be used to adjust the design for different screen sizes.
**当屏幕宽度达到 768 像素或更大时，字体大小会增加到 1.125rem，即 18 像素**。

**这展示了断点如何用来调整不同屏幕尺寸的设计**。

When it comes to choosing breakpoints, there's no one-size-fits-all solution. The appropriate breakpoints for your website will depend on your specific design and content. However, there are some common breakpoints that many designers use as starting points in modern web design.
**在选择断点时，没有放之四海而皆准的解决方案**。

**你网站的适当断点取决于你的具体设计和内容**。

**然而，许多设计师在现代网页设计中都常用一些常见的断点作为起点**。

A popular set of breakpoints corresponds to common device categories:
**一组常见的断点对应于常见的设备类别**：

- Small devices (smartphones): up to 640px.
  小型设备（智能手机）：最高640像素。
- Medium devices (tablets): 641px to 1024px.
  中等设备（平板）：641px 到 1024px。
- Large devices (desktops): 1025px and larger.
  大型设备（台式机）：1025px 及以上。

Some designers prefer a more granular approach, using breakpoints like:
一些设计师更喜欢更细致的方法，使用以下断点：

- Extra small devices: up to 576px.
  超小型设备：最高可达576像素。
- Small devices: 577px to 768px.
  小型设备：577px 到 768px。
- Medium devices: 769px to 992px.
  中等分辨率：769px 到 992px。
- Large devices: 993px to 1200px.
  大型设备：993px 到 1200px。
- Extra large devices: 1201px and larger.
  超大设备：1201像素及以上。

It's important to note that these are not strict rules, but rather common practices.
需要注意的是，这些并非严格的规则，而是常见的做法。

The trend in modern responsive design is moving towards a more fluid approach, where designs adapt smoothly across a wide range of screen sizes, rather than making dramatic changes at set breakpoints.
**现代响应式设计的趋势正朝着更流畅的方式发展，设计能够在各种屏幕尺寸上平滑适应，而不是在设定的断点处做出剧烈变化**。

Here are some other common examples for breakpoints:
以下是一些常见的断点示例：

- Extra small device: under 576px.
  **超小设备：低于576像素。**
- Small device: more than or equal to 576px.
  **小型设备：大于或等于576像素。**
- Medium device: more than or equal to 768px.
  **中等尺寸：大于或等于768像素。**
- Large device: more than or equal to 992px.
  **大型设备：大于或等于992像素。**
- Extra large device: more than or equal to 1200px.
  **超大设备：大于或等于1200像素。**
- Extra extra large device: more than or equal to 1400px.
  **超大号设备：大于或等于1400像素。**

These breakpoints are widely used and can serve as a good starting point for many projects. However, it's crucial to remember that the best breakpoints for your project should be determined by your content and design, not by arbitrary numbers or device sizes.
这些断点被广泛使用，可以作为许多项目的良好起点。然而，必须记住，项目的最佳断点应由内容和设计决定，而非任意数字或设备大小。

### 4、响应式网页设计中的移动优先方法是什么？

The mobile-first approach is a design philosophy and development strategy in responsive web design that prioritizes creating websites for mobile devices before designing for larger screens. This approach has gained significant traction in recent years, becoming a cornerstone of modern web development practices.
**移动优先方法是一种响应式网页设计中的设计理念和发展策略，优先为移动设备创建网站，然后再设计大屏幕**。

**近年来，这种方法获得了显著关注，成为现代网页开发实践的基石**。

At its core, the mobile-first approach involves designing and developing the mobile version of a website as the primary step. This version serves as the foundation, which is then progressively enhanced for larger screens and devices with more capabilities. This methodology stands in contrast to the traditional approach, where websites were initially designed for desktop computers and subsequently scaled down or modified to fit smaller screens.
**mobile-first 移动优先方法的核心是将网站的移动版本设计和开发作为第一步**。

**该版本作为基础，随后逐步增强以支持更大屏幕和功能更强的设备**。

这种方法与传统方法形成对比，**传统做法最初是为桌面电脑设计，随后缩小或修改以适应更小的屏幕**。

The principle behind mobile-first design is to ensure that the most essential content and functionality are available and optimized for the smallest screens first. This forces designers and developers to focus on the core content and features, leading to a more streamlined and efficient user experience across all devices.
**移动优先设计的原则是确保最关键的内容和功能能够优先获得并优化于最小的屏幕**。

**这迫使设计师和开发者专注于核心内容和功能，从而在所有设备上实现更流畅高效的用户体验**。

One of the primary drivers behind the adoption of the mobile-first approach is the dramatic shift in internet usage patterns. With mobile devices now accounting for over half of global web traffic, designing for mobile first ensures that websites cater to a large and growing user base.
**采用移动优先方法的主要驱动力之一是互联网使用模式的剧烈转变**。

**如今移动设备占全球网络流量的一半以上，以移动为先的设计确保网站能够满足庞大且不断增长的用户群**。

This approach aligns with the current digital landscape where many users primarily access the internet through their smartphones.
**这种做法与当前数字环境相契合，许多用户主要通过智能手机上网**。

Performance optimization is another crucial aspect of the mobile-first approach. Mobile devices often have less processing power and may be connected to slower networks compared to desktop computers.
**Performance optimization性能优化是移动优先策略mobile-first approach的另一个关键方面。**

**移动设备通常处理能力较弱，且连接的网络速度可能比台式机慢**。

By designing for mobile first, developers are encouraged to optimize performance from the outset. This focus on efficiency benefits not only mobile users but also translates to improved performance across all devices. The limited screen space on mobile devices necessitates careful content prioritization.
**通过以移动优先设计，开发者从一开始就被鼓励优化性能**。

**这种对效率的关注不仅惠及移动用户，也带来了所有设备性能的提升**。

**移动设备有限的屏幕空间需要谨慎地优先排序内容**。

Designers must make critical decisions about what content is absolutely essential and how to present it effectively on a small screen. This constraint often results in a more focused and user-friendly experience, which can then be expanded upon for larger screens without losing the core essence of the content.
**设计师必须做出关键决策，决定哪些内容绝对必要，以及如何在小屏幕上有效呈现**。

**这种限制通常带来更专注且用户友好的体验，从而可以扩展到更大屏幕，而不失内容的核心本质**。

Implementing a mobile-first approach typically involves using CSS media queries to progressively enhance the design for larger screens. Here's an example of how this might look in practice:
**实施移动优先方法通常涉及使用 CSS 媒体查询，逐步增强大屏幕设计**。以下是实际作中的示例：

```CSS
/* Base styles for mobile */
.container {
  width: 100%;
  padding: 10px;
}

/* Styles for larger screens */
@media screen and (min-width: 768px) {
  body {
    font-size: 1.2rem;
  }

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

In this example, we start with base styles suitable for mobile devices. We then use media queries with min-width to add or modify styles for larger screens. This exemplifies the essence of mobile-first design in CSS: beginning with styles for the smallest screens and then progressively enhancing for larger ones.
**在这个例子中，我们从适合移动设备的基础样式开始**。

**然后我们使用最小宽度的媒体查询，为更大屏幕添加或修改样式**。

**这体现了 CSS 中移动优先设计的本质：从最小屏幕的样式开始，逐步增强大屏样式**。

The mobile-first approach also aligns well with search engine optimization (SEO) strategies. Google, for instance, uses mobile-first indexing, meaning it predominantly uses the mobile version of the content for indexing and ranking.
**移动优先的做法也与搜索引擎优化（SEO）策略高度契合**。

**例如，谷歌采用移动优先索引，主要使用移动版本的内容进行索引和排名**。

By prioritizing the mobile experience, websites can potentially improve their search engine rankings and visibility. While the mobile-first approach offers numerous benefits, it's not without challenges. Designing for mobile first can sometimes constrain creativity for larger screens, and it may be difficult to conceptualize complex features on mobile devices initially.
**通过优先考虑移动体验，网站有望提升搜索引擎排名和可见度**。

**虽然移动优先方式带来了诸多好处，但也面临挑战**。

**以移动优先设计有时会限制大屏幕的创造力，且在移动设备上构思复杂功能时可能较为困难**。

Additionally, convincing stakeholders to prioritize mobile design can be challenging, especially if they're accustomed to seeing desktop designs first.
**此外，说服利益相关者优先考虑移动设计也具有挑战性，尤其是当他们习惯于先看到桌面设计时**。

Despite these challenges, the mobile-first approach remains a powerful strategy in responsive web design. It encourages efficiency, focuses on core content and functionality, and aligns with current user behavior.
**尽管面临这些挑战，移动优先策略依然是响应式网页设计中的有力策略**。**它鼓励效率，专注于核心内容和功能，并符合当前用户行为**。

As mobile internet usage continues to grow, the mobile-first approach is likely to remain a fundamental principle in creating effective, user-friendly websites that perform well across all devices.
**随着移动互联网的持续增长，移动优先策略很可能继续成为打造高效、用户友好且在所有设备上表现良好的网站的基本原则**。

## 二、实践

### 1、Desgin a Piano设计一架钢琴

The @media at-rule, also known as a media query, is used to conditionally apply CSS. Media queries are commonly used to apply CSS based on the viewport width using the max-width and min-width properties.
**@media at-rule，也称为媒体查询，用于有条件地应用 CSS。媒体查询通常用于基于视口宽度的 CSS 应用，使用最大宽度和最小宽度属性**。

In the below example the padding is applied to the .card class when the viewport is 960px wide and below.
**在下面的示例中，当视口宽度为 960px 且低于.card 类时，填充会被应用到 .card 类上**。

Example Code  示例代码

```css
@media (max-width: 960px) {
  .card {
    padding: 2rem;
  }
}
```

Add a media query that will be applied when the viewport is 768px wide and below.
添加一个媒体查询，当视口宽度达到 768px 且低于时会被应用。



Logical operators can be used to construct more complex media queries. The and logical operator is used to query two media conditions.
逻辑运算符可用于构建更复杂的媒体查询。 和逻辑算子用于查询两种介质条件。

For example, a media query that targets a display width between 500px and 1000px would be:
例如，针对显示宽度在 500px 到 1000px 之间的媒体查询为：

Example Code  示例代码

```CSS
@media (min-width: 500px) and (max-width: 1000px){

}
```

Add another @media rule to apply if the browser window is wider than 769px but smaller than 1199px.
如果浏览器窗口宽于 769 像素但小于 1199 像素，再加一条 @media 规则。

![image-20251226001542562](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226001542562.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Piano</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="./styles.css">
  </head>
  <body>
    <div id="piano">
      <img class="logo" src="https://cdn.freecodecamp.org/platform/universal/fcc_primary.svg" alt="freeCodeCamp Logo" />
      <div class="keys">
        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>

        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>

        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
        <div class="key black--key"></div>
      </div>
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
html {
  box-sizing: border-box;
}

*, *::before, *::after {
  box-sizing: inherit;
}

#piano {
  background-color: #00471b;
  width: 992px;
  height: 290px;
  margin: 80px auto;
  padding: 90px 20px 0 20px;
  position: relative;
  border-radius: 10px;
}

.keys {
  background-color: #040404;
  width: 949px;
  height: 180px;
  padding-left: 2px;
  overflow: hidden;
}

.key {
  background-color: #ffffff;
  position: relative;
  width: 41px;
  height: 175px;
  margin: 2px;
  float: left;
  border-radius: 0 0 3px 3px;
}

.key.black--key::after {
  background-color: #1d1e22;
  content: "";
  position: absolute;
  left: -18px;
  width: 32px;
  height: 100px;
  border-radius: 0 0 3px 3px;
}

.logo {
  width: 200px;
  position: absolute;
  top: 23px;
}

@media (max-width: 768px) {
  #piano {
    width: 358px;
  }

  .keys {
    width: 318px;
  }

  .logo {
    width: 150px;
  }
}

@media (max-width: 1199px) and (min-width: 769px) {
  #piano{
    width:675px;
  }

  .keys{
    width:633px;
  }
}
```

