# 18 CSS Review

Review the concepts below to prepare for the upcoming exam.
请复习以下概念，为即将到来的考试做准备。

## 1、CSS Basics CSS 基础

- **What is CSS?**: Cascading Style Sheets (CSS) is a markup language used to apply styles to HTML elements. CSS is used for colors, background images, layouts, and more.
  **什么是 CSS？**：层叠样式表（CSS）是一种用于为 HTML 元素应用样式的标记语言。CSS 用于颜色、背景图像、布局等。
- **Basic Anatomy of a CSS Rule**: A CSS rule is made up of two main parts: a selector and a declaration block. A selector is a pattern used in CSS to identify and target specific HTML elements for styling. A declaration block applies a set of styles for a given selector, or selectors.
  **CSS 规则的基本结构** ：CSS 规则由两个主要部分组成：选择器和声明块。选择器是 CSS 中用于识别和定位特定 HTML 元素以进行样式设计的模式。声明块为给定的选择器或选择器应用一组样式。
- **meta name="viewport" Element**: This meta element gives the browser instructions on how to control the page's dimensions and scaling on different devices, particularly on mobile phones and tablets.
  **meta name=“viewport” 元素** ：该元元素向浏览器提供了如何在不同设备上控制页面尺寸和缩放的指令，特别是在手机和平板上。
- **Default Browser Styles**: Each HTML element will have default browser styles applied to them. This usually includes items like default margins and paddings.
  **默认浏览器样式** ：每个 HTML 元素都会被应用默认浏览器样式。这通常包括默认边距和填充等项目。

## 2、Inline, Internal, and External CSS 内联、内部和外部 CSS

- **Inline CSS**: These styles are written directly within an HTML element using the style attribute. Most of the time you will not be using inline CSS due to separation of concerns.
  **内联 CSS**：这些样式直接通过 style 属性在 HTML 元素中编写。大多数情况下，由于关注点分离，你不会使用内联 CSS。
- **Internal CSS**: These styles are written within the <style> tags inside the head section of an HTML document. This can be useful for creating short code examples, but usually, you will not use internal CSS.
  **内部 CSS**：这些样式写在 HTML 文档标题部分的 <style> 标签中。这对于创建短代码示例很有用，但通常你不会使用内部 CSS。
- **External CSS**: These styles are written in a separate CSS file and linked to the HTML document using the link element in the head section. For most projects, you will use an external CSS file over internal or inline CSS.
  **外部 CSS**：这些样式写入独立的 CSS 文件，并通过头部的链接元素与 HTML 文档链接。对于大多数项目，你会使用外部 CSS 文件，而不是内部或内联 CSS。

## 3、Working With the width and height Properties 处理宽度和高度属性

- **width Property**: This property specifies the width of an element. If you do not specify a width, then the default is set to auto. This lets the browser determine the element's width based on its content, parent, and display type.
  **宽度性质** ：该性质指定元素的宽度。如果你没有指定宽度，那么默认设置为自动 。这使得浏览器可以根据元素内容、父元素和显示类型来确定元素的宽度。
- **min-width Property**: This property specifies the minimum width for an element.
  **最小宽度性质** ：该性质指定元素的最小宽度。
- **max-width Property**: This property specifies the maximum width for an element.
  **最大宽度性质** ：该性质指定元素的最大宽度。
- **height Property**: This property specifies the height of an element. Similarly, the height is auto by default, which means it will adjust to the content inside.
  **height 属性** ：该属性指定元素的高度。同样，高度默认是自动的，这意味着它会根据内部内容调整。
- **min-height Property**: This property specifies the minimum height for an element.
  **最小高度性质** ：该性质指定元素的最小高度。
- **max-height Property**: This property specifies the maximum height for an element.
  **最大高度性质** ：该性质指定元素的最大高度。

## 4、Different Types of CSS Combinators 不同类型的 CSS 组合器

- **Descendant Combinator ( ) \*a single space between selectors**: This combinator is used to target elements that are descendants of a specified parent element.
  **后裔组合子（ ） \*选择器之间的单一空格** ：该组合器用于定位指定父元素的后代元素。
- **Child Combinator (>)**: This combinator is used to select elements that are direct children of a specified parent element.
  **子组合器（>）：** 该组合器用于选择指定父元素的直接子元素。
- **Next-sibling Combinator (+)**: This combinator selects an element that immediately follows a specified sibling element.
  **下一个兄弟组合子（+）：** 该组合子选择紧接指定兄弟元素之后的元素。
- **Subsequent-sibling Combinator (~)**: This combinator selects all siblings of a specified element that come after it.
  **后续兄弟组合子（~）：** 该组合子选择指定元素之后的所有兄弟姐妹。

## 5、Inline, Block, and Inline-Block Level Elements 直联、区间和内联区间电平元素

- **Inline Level Elements**: Inline elements only take up as much width as they need and do not start on a new line. These elements flow within the content, allowing text and other inline elements to appear alongside them. Common inline elements are span, anchor, and img elements.
  **内联关卡元素** ：内联元素只占用所需的宽度，且不会从新线开始。这些元素在内容中流动，使文本和其他内联元素能够与之并存。常见的内联元素有跨度 、 锚点和中矩单元。
- **Block Level Elements**: Block-level elements take up the full width available to them by default, stretching across the width of their container. Some common block-level elements are div, p, and section elements.
  **方块级元素** ：方块级元素默认占据其可用的全部宽度，横跨其容器宽度。一些常见的块级元素包括 div、p 和 section 元素。
- **Inline-Block Level Elements**: You can set an element to inline-block by using the display property. These elements behave like inline elements but can have a width and height set like block-level elements.
  **内联块层级元素** ：你可以使用显示属性将元素设置为内联块 。这些元素的行为类似于内联元素，但宽度和高度可以像块级元素一样设置。

## 6、Margin and Padding 边距与填充

- **margin Property**: This property is used to apply space outside the element, between the element's border and the surrounding elements.
  **边距属性** ：该属性用于在元素边界与周围元素之间应用空间。
- **margin Shorthand**: You can specify 1–4 values to set the margin sides. One value applies to all four sides; two values set top and bottom, then right and left; three values set top, horizontal (right and left), then bottom; four values set top, right, bottom, left.
  **边距速记** ：你可以指定 1 到 4 个值来设置边距。四个面都有一个数值;两个值分别设置在上下 ，然后是左右 ; 三个值分别设置在顶部 、水平（ 左右 ）和底部 ;四个值分别设置在上 、 右 、 下 、 左 。
- **padding Property**: This property is used to apply space inside the element, between the content and its border.
  **填充属性** ：该属性用于在元素内部，内容与边界之间应用空间。
- **padding Shorthand**: You can specify 1–4 values to set the padding sides. One value applies to all four sides; two values set top and bottom, then right and left; three values set top, horizontal (right and left), then bottom; four values set top, right, bottom, left.
  **填充简写** ：你可以指定 1 到 4 个值来设置填充边。四个面都有一个数值;两个值分别设置在上下 ，然后是左右 ; 三个值分别设置在顶部 、水平（ 左右 ）和底部 ;四个值分别设置在上 、 右 、 下 、 左 。

## 7、CSS Specificity CSS 特异性

- **Inline CSS Specificity**: Inline CSS has the highest specificity because it is applied directly to the element. It overrides any internal or external CSS. The specificity value for inline styles is (1, 0, 0, 0).
  **内联 CSS 专一**性：内联 CSS 具有最高的专一性，因为它直接应用于元素。它覆盖任何内部或外部的 CSS。内联样式的特殊性值为 （1， 0， 0， 0）。
- **Internal CSS Specificity**: Internal CSS is defined within a style element in the head section of the HTML document. It has lower specificity than inline styles but can override external styles.
  **内部 CSS 专一**性：内部 CSS 定义在 HTML 文档的标题部分的样式元素中。它的特异性低于内联样式，但可以覆盖外部样式。
- **External CSS Specificity**: External CSS is linked via a link element in the head section and is written in separate .css files. It has the lowest specificity but provides the best maintainability for larger projects.
  **外部 CSS 专一**性：外部 CSS 通过标题部分的链接元素链接，并写入独立的 .css 文件。它专一性最低，但为大型项目提供了最佳的可维护性。
- **Universal Selector (\*)**: This is a special type of CSS selector that matches any element in the document. It is often used to apply a style to all elements on the page, which can be useful for resetting or normalizing styles across different browsers. The universal selector has the lowest specificity value of any selector. It contributes 0 to all parts of the specificity value (0, 0, 0, 0).
  **通用选择器（\*）：** 这是一种特殊类型的 CSS 选择器，可以匹配文档中的任何元素。它通常用于对页面上的所有元素应用样式，这对于在不同浏览器间重置或规范化样式非常有用。通用选择器具有所有选择器中最低的特异性值。它对特异性值的所有部分（0， 0， 0， 0）贡献为 0。
- **Type Selectors**: These selectors target elements based on their tag name. Type selectors have a relatively low specificity compared to other selectors. The specificity value for a type selector is (0, 0, 0, 1).
  **类型选择器** ：这些选择器根据标签名称定位元素。类型选择器的特异性相对较低。类型选择器的特异性值为 （0， 0， 0， 1）。
- **Class Selectors**: These selectors are defined by a period (.) followed by the class name. The specificity value for a class selector is (0, 0, 1, 0). This means that class selectors can override type selectors, but they can be overridden by ID selectors and inline styles.
  **类别选择器** ：这些选择器由句号（.）和类别名称定义。类选择器的特异性值为 （0， 0， 1， 0）。这意味着类别选择器可以覆盖类型选择器，但它们也可以被 ID 选择器和内联样式覆盖。
- **ID Selectors**: ID selectors are defined by a hash symbol (#) followed by the ID name. ID selectors have a very high specificity, higher than type selectors and class selectors, but lower than inline styles. The specificity value for an ID selector is (0, 1, 0, 0).
  **ID 选择器** ：ID 选择器由哈希符号（#）和 ID 名称定义。ID 选择器的特异性非常高，高于类型选择器和类别选择器，但低于内联样式。ID 选择器的特异性值为 （0， 1， 0， 0）。
- **!important keyword**: used to give a style rule the highest priority, allowing it to override any other declarations for a property. When used, it forces the browser to apply the specified style, regardless of the specificity of other selectors. You should be cautious when using !important because it can make your CSS harder to maintain and debug.
  **！重要关键词** ：用于赋予样式规则最高优先级，使其能够覆盖属性的其他声明。使用时，它会强制浏览器应用指定的样式，无论其他选择器的具体性如何。使用 ！important 时要小心，因为它会让你的 CSS 维护和调试变得更难。
- **Cascade Algorithm**: An algorithm used to decide which CSS rules to apply when there are multiple styles targeting the same element. It ensures that the most appropriate styles are used, based on a set of well-defined rules.
  **级联算法** ：用于决定在针对同一元素的多个样式时应用哪些 CSS 规则的算法。它确保使用最合适的风格，基于一套明确定义的规则。
- **CSS Inheritance**: The process by which styles are passed down from parent elements to their children. Inheritance allows you to define styles at a higher level in the document tree and have them apply to multiple elements without explicitly specifying them for each element.
  **CSS 继承** ：样式从父元素传递给子元素的过程。继承允许你在文档树更高级层面定义样式，并让样式应用到多个元素，而无需为每个元素具体指定样式。

## 8、Design Terminology 设计术语

- **Layout**: This is how visual elements are arranged on a page or screen to communicate a message. These elements may include text, images, and white space.
  **布局** ：这是视觉元素在页面或屏幕上的排列方式，以传达信息。这些元素可能包括文字、图片和空白。
- **Alignment**: This is how the elements are placed in relation to one another. Using alignment correctly is helpful for making the design look clean and organized.
  **对齐** ：元素之间的相对位置。正确使用对齐有助于让设计看起来干净有序。
- **Composition**: This is the act of arranging elements to create a harmonious design. It determines how elements like images, text, and shapes relate to each other and contribute to the design in an artistic way.
  **构图** ：这是将元素排列以创造和谐设计的行为。它决定了图像、文字和形状等元素之间的关系，并以艺术的方式促进设计。
- **Balance**: This is how visual weight is distributed within a composition. Designers aim to create an equilibrium through symmetrical or asymmetrical arrangements.
  **平衡** ：这是画面中视觉重量的分布方式。设计者通过对称或非对称排列来实现平衡。
- **Scale**: This refers to comparing the dimensions or size of one element to that of another.
  **比例** ：指比较一个元素的尺寸或大小。
- **Hierarchy**: This establishes the order of importance of the elements in a design. It's about making sure that the most important information is noticed first.
  **层级** ：确定设计中元素的重要性顺序。关键是确保最重要的信息首先被注意到。
- **Contrast**: This is the process of creating clear distinctions between the elements. You can do this through variations in color, size, shape, texture, or any other visual characteristic. Strong contrast is also helpful for improving readability.
  **对比** ：这是在元素之间创造清晰区分的过程。你可以通过颜色、大小、形状、质地或其他任何视觉特征的变化来实现这一点。强烈的对比度也有助于提升可读性。
- **White Space (Negative Space)**: This is the empty space in a design. It's the area surrounding the elements.
  **空白空间（负空间）：** 这是设计中的空白区域。它是环绕元素的区域。
- **UI (User Interface)**: UI includes the visual and interactive elements that users can see on their screens, like icons, images, text, menus, links, and buttons.
  **用户界面（UI）：** 用户界面包含用户在屏幕上可见的视觉和交互元素，如图标、图片、文本、菜单、链接和按钮。
- **UX (User Experience)**: UX is about how users feel when using a product or service. An application with a well-designed user experience is intuitive, easy to use, efficient, accessible, and enjoyable.
  用户**体验（UX）：** 用户体验是用户使用产品或服务时的感受。一个设计良好的用户体验的应用直观、易用、高效、易用且令人愉快。
- **Design Brief**: This is a document that outlines the objectives, goals, and requirements of a project. It is a roadmap that guides the design process and ensures that the final product meets the needs of the client.
  **设计简报** ：这是一份概述项目目标、目标和需求的文档。它是指导设计流程的路线图，确保最终产品满足客户需求。
- **Vector Based Design**: This involves creating digital art using mathematical formulas to define lines, shapes, and colors.
  **矢量设计** ：利用数学公式来定义线条、形状和颜色，创作数字艺术。
- **Prototyping**: This refers to the process of creating an interactive model of a product or user interface.
  **原型制作** ：指创建产品或用户界面的交互式模型的过程。

## 9、UI Design Fundamentals 界面设计基础

- **Good Contrast for Background and Foreground Colors**: It is important to ensure that the background and foreground colors have good contrast to make the text readable. The Web Content Accessibility Guidelines (WCAG) recommend a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text.
  背景**和前景色的良好对比**度：确保背景和前景色对比度良好，使文本易于阅读非常重要。网页内容无障碍指南（WCAG）建议普通文本的最低对比度为 4.5：1，大文字为 3：1。
- **Good Visual Hierarchy in Design**: A strong visual hierarchy can provide a clear path for the eye to follow, ensuring that the information you convey is consumed in the order that you intend.
  **设计中的良好视觉层级** ：强有力的视觉层级可以为眼睛提供清晰的路径，确保你传达的信息按预期顺序被理解。
- **Responsive Images**: Responsive images are images that scale to fit the size of the screen they are being viewed on. This is important because it ensures that your images look good on all devices, from desktops to mobile phones.
  **响应式图像** ：响应式图像是根据观看屏幕大小进行放大的图像。这很重要，因为它确保你的图片在所有设备上都表现良好，从桌面电脑到手机。
- **Progressive Enhancement**: This is a design approach that ensures all users, regardless of browser or device, can access the essential content and functionality of an application.
  **渐进增强** ：这是一种设计方法，确保所有用户，无论浏览器或设备如何，都能访问应用的核心内容和功能。
- **User-centered Design**: This is an approach that prioritizes the end user, from their needs to their preferences and limitations. The goal of user-centered design is to craft a web page that is intuitive, efficient to use, and pleasing for your users to interact with.
  **以用户为中心的设计** ：这是一种优先考虑终端用户的方法，从他们的需求到偏好和限制。以用户为中心设计的目标是打造一个直观、高效且用户互动愉快的网页。
- **User Research**: This is the systematic study of the people who use your product. The goal is to measure user needs, behaviors, and pain points.
  **用户研究** ：这是对使用你产品的人群进行系统性研究。目标是衡量用户的需求、行为和痛点。
- **User Testing**: This refers to the practice of capturing data from users as they interface with your application.
  **用户测试** ：指在用户与您的应用界面时收集数据的做法。
- **A/B Testing**: This is the process of shipping a new feature to a randomly selected subset of your user base. You can then leverage analytics data to determine if the feature is beneficial.
  **A/B 测试** ：这是将新功能发布给随机选出的用户群体的过程。然后你可以利用分析数据判断该功能是否有益。
- **User Requirements**: This refers to the stories or rubric that your application needs to follow. User requirements might be defined by user research, or industry standards. They can even be defined by stakeholder input.
  **用户需求** ：指您的应用需要遵循的故事或评分标准。用户需求可能由用户研究或行业标准定义。甚至可以通过利益相关者的反馈来定义。
- **Progressive Disclosure**: This is a design pattern used to only show users relevant content based on their current activity and hide the rest. This is done to reduce cognitive load and make the user experience more intuitive.
  **渐进披露** ：这是一种设计模式，仅根据用户当前活动显示相关内容，其余内容隐藏。这样做是为了减轻认知负担，使用户体验更直观。
- **Deferred/Lazy Registration**: This is a UI design pattern that allows users to browse and interact with your application without having to register.
  **延迟/懒惰注册** ：这是一种界面设计模式，允许用户无需注册即可浏览和交互应用。

## 10、Design Best Practices 设计最佳实践

- **Dark Mode**: This is a special feature on web applications where you can change the default light color scheme to a dark color scheme. You should use desaturated colors in dark mode. Desaturated colors are colors that are less intense and have a lower saturation level.
  **暗黑模式** ：这是网页应用中的一个特殊功能，可以将默认的浅色方案改为深色。你应该在暗模式下使用去饱和的颜色。去饱和色是指颜色强度较低且饱和度较低的颜色。
- **Breadcrumbs**: This is a navigation aid that shows the user where they are in the site's hierarchy. It is best to place breadcrumbs at the top of the page so users can easily find it. Also, you want to make sure the breadcrumbs are large enough to be easily read, but not so large that they take up too much space on the page.
  **面包屑** ：这是一个导航辅助工具，显示用户在网站层级中的位置。最好在页面顶部放置线索，方便用户查找。另外，你要确保面包屑足够大，方便阅读，但又不能太大，以免占用页面太多空间。
- **Card Component**: Your card component should be simple in design, not visually cluttered or display too much information. For media, make sure to choose high-quality images and videos to enhance the user experience.
  **卡片组件** ：你的卡片组件设计应简洁，视觉上不要杂乱或显示过多信息。对于媒体来说，务必选择高质量的图片和视频，以提升用户体验。
- **Infinite Scroll**: This is a design pattern that loads more content as the user scrolls down the page. You should consider using a load more button because it gives a user control over when they want to see more content. You can also add a back button so users have the ability to go back to the previous page without having to scroll all the way back up.
  **无限滚动** ：这是一种设计模式，随着用户向下滚动页面加载更多内容。你可以考虑使用“加载更多”按钮，因为它让用户可以控制何时想看更多内容。你还可以添加返回按钮，让用户无需一直往上滚动，就能回到上一页。
- **Modal Dialog**: This is a type of pop-up that will display on top of existing page content. Usually the background content will have a dim color overlay in order to help the user better focus on the modal content. Also, it is always a good idea to allow the user to click outside of the modal to close it. When you use the HTML dialog element, you will get a lot of the functionality and accessibility benefits built in.
  **模态对话框** ：这是一种弹出窗口，会显示在现有页面内容之上。通常背景内容会有暗色覆盖，帮助用户更好地专注于模态内容。另外，允许用户点击模态外关闭模式总是个好主意。使用 HTML 对话框元素时，你会获得许多内置功能和无障碍优势。
- **Progress Indication for Form Registration**: This is a way to show users how far they are in a process. It can be used in forms, registration, and setup processes. Your design should be simple, easy to find, and make it possible to go back to previous steps.
  **表单注册进展指示** ：这是向用户展示流程进展度的方式。它可以用于表单、注册和设置流程。你的设计应简洁易寻，并允许你回到之前的步骤。
- **Shopping Cart**: Carts are a place for user to see what item they have already selected on an e-commerce platform. Your carts should always be visible to the user, use a common icon like a cart, bag or basket, and have a clear call-to-action button for users to proceed to checkout.
  **购物车** ：购物车是用户查看已在电商平台上选择商品的地方。购物车应始终对用户可见，使用常见的图标，如购物车、购物袋或篮子，并设有清晰的行动按钮，方便用户结账。

## 11、Common Design Tools 常见设计工具

- **Figma**: This cloud-based tool specializes in User Interface and User Experience (UI / UX) design. It enables design and development teams to collaborate from anywhere, offering built-in features including Vector-based design, automatic layout, a commenting and feedback system and more.
  **Figma**：这款基于云的工具专注于用户界面和用户体验（UI / UX）设计。它使设计和开发团队能够随时随地协作，提供包括矢量设计、自动布局、评论和反馈系统等内置功能。
- **Sketch**: This is a popular design tool used for its intuitive interface and simplicity, making it ideal for developers who want to quickly create prototypes. It's also widely used by designers for tasks like creating UIs, icons, and web layouts.
  **Sketch**：这是一个受欢迎的设计工具，因其直观的界面和简洁性而被广泛使用，非常适合想要快速创建原型的开发者。设计师们也广泛使用它来完成界面、图标和网页布局等任务。
- **Adobe XD**: This is a vector-based design and prototyping tool for UI/UX design, known for its seamless integration with other Adobe apps like Photoshop, Illustrator, and After Effects.
  **Adobe XD**：这是一款基于矢量的设计和原型工具，用于 UI/UX 设计，以其与 Photoshop、Illustrator 和 After Effects 等 Adobe 应用无缝集成而闻名。
- **Canva**: This tool allows you to create a wide range of visual content, including posters, cover photos, presentations, short videos, and more. Its user-friendly and simple design makes it ideal for beginners.
  **Canva**：该工具允许您创建各种视觉内容，包括海报、封面照片、演示文稿、短视频等。其用户友好且设计简洁，非常适合初学者。

## 12、Absolute Units 绝对单位

- **px (Pixels)**: This absolute unit is a fixed-size unit of measurement in CSS, providing precise control over dimensions. This means that 1px is always equal to 1/96th of an inch.
  **px（像素）：** 此绝对单位是 CSS 中的固定尺寸单位，提供对尺寸的精确控制。这意味着 1px 始终等于 1/96 英寸。
- **in (Inch)**: This absolute unit is equal to 96px.
  **在 （英寸）** 中：这个绝对单位等于 96px。
- **cm (Centimeters)**: This absolute unit is equal to 25.2/64 of an inch.
  **厘米 （厘米）：** 这个绝对单位等于 25.2/64 英寸。
- **mm (Millimeters)**: This absolute unit is equal to 1/10th of a centimeter.
  **毫米 （毫米）：** 该绝对单位等于 1/10 厘米。
- **q (Quarter-Millimeters)**: This absolute unit is equal to 1/40th of a centimeter.
  **q（四分之一毫米）：** 该绝对单位等于 1/40 厘米。
- **pc (Picas)**: This absolute unit is equal to 1/6th of an inch.
  **PC（皮卡斯）：** 这个绝对单位等于 1/6 英寸。
- **pt (Points)**: This absolute unit is equal to 1/72th of an inch.
  **点数（pt）：** 这个绝对单位等于 1/72 英寸。

## 13、Relative Units 相对单位

- **Percentages**: These relative units allow you to define sizes, dimensions, and other properties as a proportion of their parent element. For example, if you set width: 50%; on an element, it will occupy half the width of its parent container.
  **百分比** ：这些相对单位允许你定义尺寸、尺寸及其他属性，作为其父元素的比例。例如，如果你在一个元素上设置宽度：50%， 它会占据父容器宽度的一半。
- **em Unit**: These units are relative to the font size of the element. If you are using ems for the font-size property, the size of the text will be relative to the font size of the parent element.
  **em Unit**：这些单位相对于元素的字体大小表示。如果你用 ems 来实现字体大小属性，文本大小会相对于父元素的字体大小。
- **rem Unit**: These units are relative to the font size of the root element, which is the html element.
  **rem 单元** ：这些单位相对于根元素的字体大小（ 即 html 元素）表示。
- **vh Unit**: vh stands for "viewport height" and 1vh is equal to 1% of the viewport's height.
  **VH 单元** ：vh 代表 “视窗高度”，1vh 等于视窗高度的 1%。
- **vw Unit**: vw stands for "viewport width" and 1vw is equal to 1% of the viewport's width.
  **大众单元** ：vw 代表 “视口宽度”，1vw 等于视窗宽度的 1%。

## 14、calc Function 微积分功能

- **calc() Function**: With the calc() function, you can perform calculations directly within your stylesheets to determine property values dynamically. This means that you can create flexible and responsive user interfaces by calculating dimensions based on the viewport size or other elements.
  **calc（） 函数** ：使用 calc（） 函数，你可以直接在样式表中进行计算，动态确定属性值。这意味着你可以根据视口大小或其他元素计算尺寸，创建灵活且响应式的用户界面。

## 15、User Action Pseudo-classes 用户动作伪类

- **Pseudo-classes Definition**: These are special CSS keywords that allow you to select an element based on its specific state or position.
  **伪类定义** ：这些是特殊的 CSS 关键词，允许您根据元素的特定状态或位置选择。
- **User Action Pseudo-classes**: These are special keywords that allow you to change the appearance of elements based on user interactions, improving the overall user experience.
  **用户动作伪类** ：这些是特殊关键词，允许你根据用户互动改变元素的外观，从而提升整体用户体验。
- **:active Pseudo-class**: This pseudo-class lets you select the active state of an element, like clicking on a button.
  **：active 伪类** ：这个伪类允许你选择元素的激活状态，就像点击按钮一样。
- **:hover Pseudo-class**: This pseudo-class defines the hover state of an element.
  **：hover 伪类** ：该伪类定义元素的悬停状态。
- **:focus Pseudo-class**: This pseudo-class applies styles when an element gains focus, typically through keyboard navigation or when a user clicks into a form input.
  **：focus 伪类** ：该伪类在元素获得焦点时应用样式，通常通过键盘导航或用户点击表单输入。
- **:focus-within Pseudo-class**: This pseudo-class is used to apply styles to an element when it or any of its descendants have focus.
  **：focus-within Pseudo-class**：该伪类用于在元素或其后代拥有焦点时，对元素应用样式。

## 16、Input Pseudo-classes 输入伪类

- **Input Pseudo-classes**: These pseudo-classes are used to target HTML input elements based on the state they are in before and after user interaction.
  **输入伪类** ：这些伪类用于针对 HTML 输入元素，基于用户交互前后的状态。
- **:enabled Pseudo-class**: This pseudo-class is used to target form buttons or other elements that are currently enabled.
  **：enabled 伪类** ：该伪类用于针对当前启用的表单按钮或其他元素。
- **:disabled Pseudo-class**: This pseudo-class lets you style an interactive element in disabled mode.
  **:d 可变伪类** ：这个伪类允许你在禁用模式下为交互元素进行样式化。
- **:checked Pseudo-class**: This pseudo-class is used to indicate to the user that it is checked.
  **：检查伪类** ：该伪类用于向用户表明它已被检查。
- **:valid Pseudo-class**: This pseudo-class targets the input fields that meet the validation criteria.
  **：有效伪类** ：该伪类针对符合验证标准的输入字段。
- **:invalid Pseudo-class**: This pseudo-class targets the input fields that do not meet the validation criteria.
  **：无效伪类** ：该伪类针对不符合验证标准的输入字段。
- **:in-range and :out-of-range Pseudo-classes**: These pseudo-classes apply styles to elements based on whether their values are within or outside specified range constraints.
  **：在范围内和 ：范围外的伪类** ：这些伪类根据元素的值是否在指定范围约束内或外，对元素应用样式。
- **:required Pseudo-class**: This pseudo-class targets input elements that have the required attribute. It signals to the user that they must fill out the field to submit the form.
  **：必要伪类** ：该伪类针对具有所需属性的输入元素。它向用户提示必须填写该字段以提交表格。
- **:optional Pseudo-class**: This pseudo-class applies styles to input elements that are not required and can be left empty.
  **：可选伪类** ：该伪类对输入元素应用不必需且可留空的样式。
- **:autofill Pseudo-class**: This pseudo-class applies styles to input fields that the browser automatically fills with saved data.
  **：自动填充伪类** ：该伪类对输入字段应用样式，浏览器会自动填充保存数据。

## 17、Location Pseudo-classes 位置伪类

- **Location Pseudo-classes**: These pseudo-classes are used for styling links and elements that are targeted within the current document.
  **位置伪类** ：这些伪类用于当前文档中针对的链接和元素的样式。
- **:any-link Pseudo-class**: This pseudo-class is a combination of the :link and :visited pseudo-classes. So, it matches any anchor element with an href attribute, regardless of whether it's visited or not.
  **：任意链接伪类** ：该伪类是：link 和 ：visited 伪类的组合。所以，它匹配任何带有 href 属性的锚元素，无论是否被访问。
- **:link Pseudo-class**: This pseudo-class allows you to target all unvisited links on a webpage. You can use it to style links differently before the user clicks on them.
  **：link 伪类** ：这个伪类允许你针对网页上所有未访问的链接进行定位。你可以用它在用户点击链接前进行不同的样式。
- **:local-link Pseudo-class**: This pseudo-class targets links that point to the same document. It can be useful when you want to differentiate internal links from external ones.
  **：local-link 伪类** ：该伪类针对指向同一文档的链接。当你想区分内部链接和外部链接时，它非常有用。
- **:visited Pseudo-class**: This pseudo-class targets a link the user has visited.
  **：visited 伪类** ：该伪类针对用户访问的链接。
- **:target Pseudo-class**: This pseudo-class is used to apply styles to an element that is the target of a URL fragment.
  **：target 伪类** ：该伪类用于对 URL 片段目标元素应用样式。

## 18、Tree-structural Pseudo-classes 树结构伪类

- **Tree-structural Pseudo-classes**: These pseudo-classes allow you to target and style elements based on their position within the document tree.
  **树结构伪类** ：这些伪类允许你根据元素在文档树中的位置定位和样式。
- **:root Pseudo-class**: This pseudo-class is usually the root html element. It helps you target the highest level in the document so you can apply a common style to the entire document. 
  **：root 伪类** ：这个伪类通常是根 html 元素。它帮助你针对文档的最高层级，从而对整个文档应用通用样式。 
- **:empty Pseudo-class**: Empty elements, that is, elements with no children other than white space, are also included in the document tree. That's why there's an :empty pseudo-class to target empty elements.
  **：empty 伪类** ：空元素，即除了空白外没有子元素的元素，也包含在文档树中。这就是为什么有一个 ：empty 伪类来针对空元素。
- **:nth-child(n) Pseudo-class**: This pseudo-class allows you to select elements based on their position within a parent.
  **：nth-child（n） 伪类** ：这个伪类允许你根据元素在父元素中的位置选择它们。
- **:nth-last-child(n) Pseudo-class**: This pseudo-class enables you to select elements by counting from the end.
  **：nth-last-child（n） 伪类** ：这个伪类允许你从末尾开始计数来选择元素。
- **:first-child Pseudo-class**: This pseudo-class selects the first element in a parent element or the document.
  **：first-child 伪类** ：该伪类选择父元素或文档中的第一个元素。
- **:last-child Pseudo-class**: This pseudo-class selects the last element in a parent element or the document.
  **：last-child 伪类** ：该伪类选择父元素或文档中的最后一个元素。
- **:only-child Pseudo-class**: This pseudo-class selects the only element in a parent element or the document.
  **：only-child 伪类** ：该伪类选择父元素或文档中唯一的元素。
- **:first-of-type Pseudo-class**: This pseudo-class selects the first occurrence of a specific element type within its parent.
  **：型先伪类** ：该伪类选择其父元素类型中特定元素类型的首次出现。
- **:last-of-type Pseudo-class**: This pseudo-class selects the last occurrence of a specific element type within its parent.
  **：类型最后一类伪类** ：该伪类选择某一特定元素类型在其父元素类型中最后出现的一次。
- **:nth-of-type(n) Pseudo-class**: This pseudo-class allows you to select a specific element within its parent based on its position among siblings of the same type.
  **：nth-of-type（n） 伪类** ：该伪类允许你根据其在同类型兄弟单元中的位置选择父元素中的特定元素。
- **:only-of-type Pseudo-class**: This pseudo-class selects an element if it's the only one of its type within its parent.
  **：仅类型伪类** ：该伪类选择该元素，前提是该元素在其父类中唯一属于该类型的元素。

## 19、Functional Pseudo-classes 函数伪类

- **Functional Pseudo-classes**: Functional pseudo-classes allow you to select elements based on more complex conditions or relationships. Unlike regular pseudo-classes which target elements based on a state (for example, :hover, :focus), functional pseudo-classes accept arguments.
  **函数伪类** ：函数伪类允许你基于更复杂的条件或关系选择元素。与基于状态（例如 ：hover、：focus）的常规伪类不同，函数伪类接受参数。
- **:is() Pseudo-class**: This pseudo-class takes a list of selectors (ex. ol, ul) and selects an element that matches one of the selectors in the list.
  **：is（） 伪类** ：该伪类将选择子列表（例如 ol、ul）选取与列表中某个选择子匹配的元素。
- **:where() Pseudo-class**: This pseudo-class takes a list of selectors (ex. ol, ul) and selects an element that matches one of the selectors in the list. The difference between :is and :where is that the latter will have a specificity of 0.
  **：where（） 伪类** ：该伪类取一组选择子（例如 ol、ul）并选择列表中与某个选择子匹配的元素。：is 和 ： 其中 的区别在于后者的特异性为 0。
- **:has() Pseudo-class**: This pseudo-class is often dubbed the "parent" selector because it allows you to style elements who contain child elements specified in the selector list.
  **：has（） 伪类** ：这个伪类通常被称为 “父 ”选择器，因为它允许你为包含选择器列表中指定子元素的元素进行样式。

## 20、Pseudo-elements 伪元素

- **::before Pseudo-element**: This pseudo-element uses the content property to insert cosmetic content like icons just before the element.
  **：：在伪元素之前** ：这个伪元素利用内容属性在元素前插入装饰性内容，比如图标。
- **::after Pseudo-element**: This pseudo-element uses the content property to insert cosmetic content like icons just after the element.
  **：：在伪元素之后** ：这个伪元素利用内容属性插入装饰性内容，比如图标。
- **::first-letter Pseudo-element**: This pseudo-element targets the first letter of an element's content, allowing you to style it.
  **：：首字母伪元素** ：该伪元素针对元素内容的首字母，允许你对其进行样式。
- **::marker Pseudo-element**: This pseudo-element lets you select the marker (bullet or numbering) of list items for styling.
  **：：标记伪元素** ：这个伪元素允许你选择列表项的标记（项目符号或编号）进行样式化。

## 21、Color Theory 色彩理论

- **Color Theory Definition**: This is the study of how colors interact with each other and how they affect our perception. It covers color relationships, color harmony, and the psychological impact of color.
  **色彩理论定义** ：研究颜色之间如何相互作用及其如何影响我们的感知。涵盖颜色关系、色彩和谐以及颜色的心理影响。
- **Primary Colors**: These colors which are yellow, blue, and red, are the fundamental hues from which all other colors are derived.
  **原色** ：这些颜色包括黄色、蓝色和红色，是所有其他颜色的基础色调。
- **Secondary Colors**: These colors result from mixing equal amounts of two primary colors. Green, orange, and purple are examples of secondary colors.
  **次要色** ：这些颜色是两种原色混合等量的颜色。绿色、橙色和紫色是次要色的例子。
- **Tertiary Colors**: These colors result from combining a primary color with a neighboring secondary color. Yellow-Green, Blue-Green, and Blue-Violet, are examples of tertiary colors.
  **三级色** ：这些颜色是将原色与邻近的次要色结合而成。黄绿色、蓝绿色和蓝紫色是三色的例子。
- **Warm Colors**: These colors which include reds, oranges, and yellows, evoke feelings of comfort, warmth, and coziness.
  **暖色调** ：这些颜色包括红色、橙色和黄色，能带来舒适、温暖和温馨的感觉。
- **Cool Colors**: These colors which include blues, green, and purples, evoke feelings of calmness, serenity, and professionalism.
  **冷色调** ：这些颜色包括蓝色、绿色和紫色，唤起平静、安详和专业的感觉。
- **Color Wheel**: The color wheel is a circular diagram that shows how colors relate to each other. It's an essential tool for designers because it helps them to select color combinations.
  **色轮** ：色轮是一个圆形图，用来展示颜色之间的关系。它是设计师必备的工具，因为它帮助他们选择颜色组合。
- **Analogous Color Schemes**: These color schemes create cohesive and soothing experiences. They have analogous colors, which are adjacent to each other in the color wheel.
  **类比色彩方案** ：这些色彩方案营造出连贯且舒缓的体验。它们拥有相邻的对应色彩，在色轮中相邻。
- **Complementary Color Schemes**: These color schemes create high contrast and visual impact. Their colors are located on the opposite ends of the color wheel, relative to each other.
  **互补色方案** ：这些色彩方案能产生高对比度和视觉冲击力。它们的颜色位于色轮的相对两端。
- **Triadic Color Scheme**: This color scheme has vibrant colors. They are made from colors that are approximately equidistant from each other. If they are connected, they form an equilateral triangle on the color wheel.
  **三元配色方案** ：这种配色方案具有鲜艳的色彩。它们由彼此间距大致等距的颜色组成。如果它们相连，则在色轮上形成一个等边三角形。
- **Monochromatic Color Scheme**: For this color scheme, all the colors are derived from the same base color by adjusting its lightness, darkness, and saturation. This evokes a feeling of unity and harmony while still creating contrast.
  **单色配色方案** ：在这种配色方案中，所有颜色都通过调整明暗和饱和度，源自同一底色。这唤起了统一与和谐的感觉，同时又能产生对比。

## 22、Different Ways to Work with Colors in CSS CSS 中处理颜色的不同方法

- **Named Colors**: These colors are predefined color names recognized by browsers. Examples include blue, darkred, lightgreen.
  **命名颜色** ：这些颜色是浏览器识别的预定义颜色名称。例如蓝色 、 深红色 、 浅绿色 。
- **rgb() Function**: RGB stands for Red, Green, and Blue — the primary colors of light. These three colors are combined in different intensities to create a wide range of colors. The rgb() function allows you to define colors using the RGB color model.
  **rgb（） 函数** ：RGB 代表红、绿、蓝——光的原色。这三种颜色以不同强度组合，形成广泛的颜色。rgb（） 函数允许你使用 RGB 颜色模型定义颜色。
- **rgba() Function**: This function adds a fourth value —alpha— that controls the transparency of the color.
  **rgba（） 函数** ：该函数增加了第四个值 α，用于控制颜色的透明度。
- **hsl() Function**: HSL stands for Hue, Saturation, and Lightness — three key components that define a color.
  **hsl（） 功能** ：HSL 代表色相、饱和度和明度——三个定义颜色的关键组成部分。
- **hsla() Function**: This function adds a fourth value — alpha — that controls the opacity of the color.
  **hsla（） 函数** ：该函数增加了第四个值——alpha，用于控制颜色的不透明度。
- **Hexadecimal**: A hex code (short for hexadecimal code) is a six-character string used to represent colors in the RGB color model. The "hex" refers to the base-16 numbering system, which uses digits 0 to 9 and letters A to F.
  **十六进制** ：十六进制代码（十六进制代码的缩写）是 RGB 色彩模型中用于表示颜色的六个字符字符串。“十六进制”指的是 16 进制的数字系统，使用数字 0 到 9，字母 A 到 F。

## 23、Linear and Radial Gradients 线性梯度与径向梯度

- **Linear Gradients**: These gradients create a gradual blend between colors along a straight line. You can control the direction of this line and the colors used.
  **线性渐变** ：这些渐变沿直线逐渐融合颜色。你可以控制线条的方向和使用的颜色。
- **Radial Gradients**: These gradients create circular or elliptical gradients that radiate from a central point.
  **径向梯度** ：这些梯度形成从中心点辐射出的圆形或椭圆形梯度。

## 24、Best Practices for Styling Inputs 样式输入的最佳实践

- **Styling Inputs**: As with all text elements, you need to ensure the styles you apply to text inputs are accessible. This means the font needs to be adequately sized, and the color needs to have sufficient contrast with the background. Input elements are also focusable. When you are editing your styles, you should take care that you preserve a noticeable indicator when the element has focus, such as a bold border.
  **样式输入** ：和所有文本元素一样，你需要确保应用到文本输入的样式是可访问的。这意味着字体大小需要足够，颜色与背景有足够的对比度。输入元素也可以对焦。在编辑样式时，你应注意保留一个明显的标识，比如加粗边框。

## 25、Using appearance: none for Inputs 使用外貌：输入中无

- **appearance: none**: Browsers apply default styling to a lot of elements. The appearance: none CSS property gives you complete control over the styling, but comes with some caveats. When building custom styles for input elements, you will need to make sure focus and error indicators are still present.
  **外观：无 **：浏览器对许多元素应用默认样式。 外观：无  CSS 属性赋予你对样式的完全控制，但有一些限制。在为输入元素构建自定义样式时，你需要确保焦点和错误指示器依然存在。

## 26、Common Issues Styling datetime-local and color Properties 常见问题 样式  日期时间-局部  和  颜色属性

- **Common Issues**: These special types of inputs rely on complex pseudo-elements to create things like the date and color pickers. This presents a significant challenge for styling these inputs. One challenge is that the default styling is entirely browser-dependent, so the CSS you write to make the picker look the way you intend may be entirely different on another browser.
  **常见问题** ：这些特殊类型的输入依赖于复杂的伪元素来创建日期和颜色选择器等功能。这给这些输入的样式设计带来了重大挑战。一个挑战是默认样式完全依赖浏览器，所以你写的 CSS 让选择器看起来符合你想要的样子，在其他浏览器上可能完全不同。

## 27、CSS Overflow Property CSS 溢出属性

- **Definition**: Overflow refers to the way elements handle content that exceeds, or "overflows", the size of the containing element. Overflow is two-dimensional.
  **定义** ：溢出指的是元素处理超过或“溢出”的内容，这些内容的大小超出了包含元素的大小。溢出是二维的。
- **overflow-x**: The x-axis determines horizontal overflow.
  **溢出-x**：x 轴决定水平溢出。
- **overflow-y**: The y-axis determines vertical overflow.
  **溢出 Y** 轴：纵轴决定垂直溢出。

## 28、CSS Transform Property CSS 变换属性

- **Definition**: This property enables you to apply various transformations to elements, such as rotating, scaling, skewing, or translating (moving) them in 2D or 3D space.
  **定义** ：该特性使你能够对元素应用各种变换，如旋转、缩放、倾斜，或在二维或三维空间中平移（移动）。
- **translate() Function**: This function is used to move an element from its current position.
  **translation（） 函数** ：该函数用于将元素从当前位置移动。
- **scale() Function**: This function allows you to change the size of an element.
  **scale（） 函数** ：该函数允许你更改元素的大小。
- **Transforms and Accessibility**: If you're using transform to hide or reveal content, make sure that the content is still accessible to screen readers and keyboard navigation. Hidden content should be truly hidden, such as by using display: none or visibility: hidden, rather than simply being visually moved off-screen.
  **变换与可访问**性：如果你用变换来隐藏或揭示内容，请确保内容仍对屏幕阅读器和键盘导航可访问。隐藏内容应真正隐藏，比如使用显示：无或可见性：隐藏 ，而不仅仅是视觉上移到屏幕外。

## 29、The Box Model 盒子模型

- **Definition**: In the CSS box model, every element is surrounded by a box. This box consists of four components: the content area, padding, border, margin.
  **定义：** 在 CSS 盒子模型中，每个元素都被一个盒子包围。该盒子由四个组成部分组成：内容区域、 填充 、 边界 、 边距 。
- **Content Area**: The content area is the innermost part of the box. It's the space that contains the actual content of an element, like text or images.
  **内容区域** ：内容区域是盒子最内侧的部分。它是包含元素实际内容的空间，比如文本或图片。
- **padding**: The padding is the area immediately after the content area. It's the space between the content area and the border of an element.
  **填充 **：填充是指内容区域紧接其后的区域。它是内容区域与元素边界之间的空间。
- **border**: The border is the outer edge or outline of an element in the CSS box model. It's the visual boundary of the element.
  **边框 **：边框是 CSS 盒子模型中元素的外缘或轮廓。它是元素的视觉边界。
- **margin**: The margin is the space outside the border of an element. It determines the distance between an element and other elements around it.
  **边距 **：边距是元素边界外的空间。它决定了元素与周围其他元素之间的距离。

## 30、Margin Collapse 利润崩溃

- **Definition**: This behavior occurs when the vertical margins of adjacent elements overlap, resulting in a single margin equal to the larger of the two. This behavior applies only to vertical margins (top and bottom), not horizontal margins (left and right).
  **定义** ：当相邻元素的垂直边距重叠，导致一个边距相等于较大边距时，就会发生这种行为。这种行为仅适用于垂直边距（上下边距），不适用于水平边距（左右边距）。

## 31、The content-box and border-box Property Values 内容框和边框框属性值

- **box-sizing Property**: This property is used to determine how the final width and height are calculated for an HTML element.
  **框大小属性** ：该属性用于确定 HTML 元素的最终宽度和高度的计算方式。
- **content-box Value**: In the content-box model, the width and height that you set for an element determine the dimensions of the content area but they don't include the padding, border, or margin.
  **content-box 值** ：在 content-box 模型中，你为元素设置的宽度和高度决定了内容区域的尺寸，但不包括填充 、 边框或边距 。
- **border-box Value**: With border-box, the width and height of an element include the content area, the padding, and the border, but they don't include the margin.
  **border-box 值** ：在 border-box 中，元素的宽度和高度包含内容区域、 填充和边界 ，但不包含边距 。

## 32、CSS Reset CSS 重置

- **Definition**: A CSS reset is a stylesheet that removes all or some of the default formatting that web browsers apply to HTML elements. Third party options for CSS resets include sanitize.css and normalize.css.
  **定义** ：CSS 重置是一种样式表，去除浏览器对 HTML 元素应用的全部或部分默认格式。第三方 CSS 重置选项包括 sanitize.css 和 normalize.css。

## 33、CSS Filter Property CSS 滤波器属性

- **Definition**: This property can be used to create various effects such as blurring, color shifting, and contrast adjustment.
  **定义** ：该特性可用于制造各种效果，如模糊、色移和对比度调整。
- **blur() Function**: This function applies a Gaussian blur to the element. The amount is defined in pixels and represents the radius of the blur.
  **模糊（） 函数** ：该函数对元素应用高斯模糊。模糊量以像素为单位，表示模糊的半径。
- **brightness() Function**: This function adjusts the brightness of the element. A value of 0% will make the element completely black, while values over 100% will increase the brightness.
  **brightness（） 函数** ：该函数调节元素的亮度。值为 0% 时元素完全变黑，值超过 100% 则会增加亮度。
- **grayscale() Function**: This function converts the element to grayscale. The amount is defined as a percentage, where 100% is completely grayscale and 0% leaves the image unchanged.
  **灰度（） 函数** ：该函数将元素转换为灰度。该比例定义为百分比，其中 100%完全为灰阶，0%保持图像不变。
- **sepia() Function**: This function applies a sepia tone to the element. Like grayscale, it uses a percentage value.
  **sepia（） 函数** ：该函数为元素应用棕褐色调。与灰度类似，使用百分比值。
- **hue-rotate() Function**: This function applies a hue rotation to the element. The value is defined in degrees and represents a rotation around the color circle.
  **hue-rotate（） 函数** ：该函数对元素应用色相旋转。该值以度数定义，表示绕颜色圆圈的旋转。

## 34、Introduction to CSS Flexbox and Flex Model CSS Flexbox 与 Flex 模型介绍

- **Definition**: CSS flexbox is a one-dimensional layout model that allows you to arrange elements in rows and columns within a container.
  **定义** ：CSS flexbox 是一种一维布局模型，允许你在容器内将元素排列成行和列。
- **Flex Model**: This model defines how flex items are arranged within a flex container. Every flex container has two axes: the main axis and the cross axis.
  **Flex 模型** ：该模型定义了 Flex 容器中 Flex 物品的排列方式。每个 Flex 容器有两个轴：主轴和横轴。

## 35、The flex-direction Property 灵活方向性质

- **Definition**: This property sets the direction of the main axis. The default value of flex-direction is row, which places all the flex items on the same row, in the direction of your browser's default language (left to right or right to left).
  **定义** ：该属性设定主轴的方向。flex-direction 的默认值是 row，将所有 flex 项放在同一行，方向与浏览器默认语言（从左到右或从右到左）。
- **flex-direction: row-reverse;**: This reverses the items in the row.
  **flex-direction： row-reverse;**： 这会反转该行中的物品。
- **flex-direction: column;**: This will align the flex items vertically instead of horizontally.
  **flex-direction： column;**： 这将使 flex 项目垂直对齐，而非水平对齐。
- **flex-direction: column-reverse;**: This reverses the order of the flex items vertically.
  **flex-direction: column-reverse;** ：这会将弹性物品的垂直顺序反转。

## 36、The flex-wrap Property 弹性包裹性质

- **Definition**: This property determines how flex items are wrapped within a flex container to fit the available space. flex-wrap can take three possible values: nowrap, wrap, and wrap-reverse.
  **定义** ：该属性决定了弹性物品如何在灵活容器内包裹以适应可用空间。Flex-wrap 可以有三种可能的值： 无包裹 、 包裹和反向包裹。
- **flex-wrap: nowrap;**: This is the default value. Flex items won't be wrapped onto a new line, even if their width exceed the container's width.
  **flex-wrap： nowrap;**： 这是默认值。Flex 物品即使宽度超过容器宽度，也不会被包裹到新行上。
- **flex-wrap: wrap;**: This property will wrap the items when they exceed the width of their container.
  **flex-wrap： wrap;**： 当物品超过容器宽度时，该属性会对物品进行包裹。
- **flex-wrap: wrap-reverse;**: This property will wrap flex items in reverse order.
  **flex-wrap： wrap-reverse;**： 该属性将使 flex 项目以反向顺序包裹。
- **flex-flow Property**: This property is a shorthand property for flex-direction and flex-wrap.
  **flex-flow 性质** ：该性质是 flex-direction 和 flex-wrap 的简写性质。

## 37、The justify-content Property 对齐内容性质

- **Definition**: This property aligns the child elements along the main axis of the flex container.
  **定义** ：该性质将子元素沿柔性容器的主轴对齐。
- **justify-content: flex-start;**: In this case, the flex items will be aligned to the start of the main axis. This could be horizontal or vertical.
  **justify-content： flex-start;**： 在这种情况下，flex 项目将对齐到主轴的起点。这可以是水平方向或垂直方向。
- **justify-content: flex-end;**: In this case, the flex items are aligned to the end of the main axis, horizontally or vertically.
  **justify-content： flex-end;**： 此时，flex 项与主轴末端水平或垂直对齐。
- **justify-content: center;**: This centers the flex items along the main axis.
  **justify-content： center;**： 此功能将弹性项沿主轴居中。
- **justify-content: space-between;**: This will distribute the elements evenly along the main axis.
  **justify-content: space-between;** 这样可以均匀分布元素沿主轴。
- **justify-content: space-around;**: This will distribute flex items evenly within the main axis, adding a space before the first item and after the last item.
  **justify-content: space-around;** ：这将使弹性物品在主轴上均匀分布，在第一个物品前后各增加一个空格。
- **justify-content: space-evenly;**: This distributes the items evenly along the main axis.
  **justify-content: space-evenly;** ：这使各项沿主轴均匀分布。

## 38、The align-items Property 对齐项属性

- **Definition**: This property is used to distribute items along the cross axis. Remember that the cross axis is perpendicular to the main axis.
  **定义** ：该性质用于沿横轴分布物品。请记住，横轴垂直于主轴。
- **align-items: center;**: This is used to center the items along the cross axis.
  **align-items： center;**： 用于沿横轴置中。
- **align-items: flex-start;**: This aligns the items to the start of the cross axis.
  **align-items： flex-start;**： 将物品对齐到横轴的起点。
- **align-items: stretch;**: This is used to stretch the flex items along the cross axis.
  **对齐项：拉伸;**： 用于沿横轴拉伸弹性项。

## 39、Introduction to Typography 排版导论

- **Definition**: Typography is the art of choosing the right fonts and format to make text visually appealing and easy to read. "Type" refers to how the individual characters are designed and arranged.
  **定义** ：排版是选择合适的字体和格式，使文本视觉上吸引人且易于阅读的艺术。“字体”指的是单个字符的设计和排列方式。
- **Typeface Definition**: A typeface is the overall design and style of a set of characters, numbers, and symbols. It's like a blueprint for a family of fonts.
  **字体定义** ：字体是一组字符、数字和符号的整体设计和风格。它就像一系列字体的蓝图。
- **Font Definition**: A font is a specific variation of a typeface with specific characteristics, such as size, weight, style, and width.
  **字体定义** ：字体是具有特定特征的字体变体，如大小、粗细、风格和宽度。
- **Serif Typeface**: This typeface has a classical style with small lines at the end of characters. Serif typefaces are commonly used for printed materials, like books.
  **衬线字体** ：这种字体具有古典风格，字符末尾有细线条。衬线字体常用于印刷材料，如书籍。
- **Sans Serif Typeface**: This typeface has a more modern look, without the small lines at the end of characters. Sans Serif typefaces are commonly used in digital design because they are easy to read on screen. Some examples include Helvetica, Arial, and Roboto.
  **无衬线字体** ：这种字体外观更现代，没有字符末尾的小线条。无衬线字体常用于数字设计，因为它们在屏幕上易于阅读。一些例子包括 Helvetica、Arial 和 Roboto。
- **Font Weight**: This is the thickness of the characters, including light, regular, bold, and black.
  **字体粗细** ：指字符的厚度，包括轻色、常规色、粗体和黑色。
- **Font Style**: This is the slant and orientation of the characters, like italic and oblique.
  **字体样式** ：指字符的倾斜和方向，如斜体和斜体。
- **Font Width**: This is the horizontal space occupied by characters, like condensed and expanded.
  **字体宽度** ：这是字符所占据的横向空间，如压缩和扩展。
- **Baseline**: This is the imaginary line on which most characters rest.
  **基线** ：这是大多数角色所依赖的假想线。
- **Cap Height**: This is the height of uppercase letters, measured from the baseline to the top.
  **大写字母高度** ：这是大写字母的高度，从基线到顶部测量。
- **X-height**: This is the average height of lowercase letters, excluding ascenders and descenders.
  **X-高度** ：这是小写字母的平均高度，不包括升和降。
- **Ascenders**: These are the parts of lowercase letters that extend above the x-height, such as the tops of the letters 'h', 'b', 'd', and 'f'.
  **上升部分** ：这些是小写字母中超出 x 高度的部分，如字母'h'、'b'、'd'和'f'的顶部。
- **Descenders**: These are the parts of lowercase letters that extend below the baseline, such as the tails of 'y', 'g', 'p', and 'q'.
  **降行部分** ：这些是小写字母中延伸到基线以下的部分，如“y”、“g”、“p”和“q”的尾部。
- **Kerning**: This is how space is adjusted between specific pairs of characters to improve their readability and aesthetics. For example, reducing the space between the letters A and V.
  **字距调整** ：这是通过调整特定字符对之间的间距，以提升其可读性和美观性。例如，减少字母 A 和 V 之间的间距。
- **Tracking**: This is how space is adjusted between all characters in a block of text. It's essentially the distance between the characters. It affects how dense and open the text will be.
  **追踪** ：这是在文本块中所有字符之间调整空间的方式。本质上就是字符之间的距离。它影响文本的密度和开放程度。
- **Leading**: This is the vertical space between lines of text. It's measured from the baseline of one line to the baseline of the next line.
  **引出** ：这是文本行之间的垂直间距。它是从一行的基线到下一行的基线测量的。
- **Best Practices with Typography**: You should choose clear and simple fonts to make your designs easy to understand. This is particularly important for the main text of your website. Users are more likely to engage with your content if the font is easy to read. You should use two or three fonts at most to create a visual consistency. Using too many fonts can make the text more difficult to read and weaken your brand's identity. This can also impact the user experience by increasing the load time of the website. You can use font size to create a visual hierarchy for headings, subheadings, paragraphs, and other elements. For example, the main heading on a webpage should have a larger font, followed by subheadings with smaller font sizes. This will give every element in the hierarchy a specific font size that helps users navigate through the structure visually.
  排**版最佳实践** ：应选择清晰简洁的字体，使设计易于理解。这对网站主文尤为重要。如果字体易于阅读，用户更可能参与内容。最多应使用两到三种字体以营造视觉一致性。使用过多字体会使文本更难辨认，削弱品牌身份。这也会增加网站加载时间，影响用户体验。你可以利用字体大小为标题、副标题、段落及其他元素创建视觉层级。例如，网页的主标题应使用较大字体，其次是小字体的副标题。这样可以为层级中的每个元素提供特定的字体大小，帮助用户直观地浏览结构。

## 40、CSS font-family Property CSS  字体族属性

- **Definition**: A font family is a group of fonts that share a common design. All the fonts that belong to the same family are based on the same core typeface but they also have variations in their style, weight, and width. You can specify multiple font families in order of priority, from highest to lowest, by separating them with commas. These alternative fonts will act as fallback options. You should always include a generic font family at the end of the font-family list.
  **定义** ：字体家族是一组拥有共同设计的字体。同一家族的所有字体基于相同的核心字体，但在样式、粗细和宽度上也有差异。您可以通过逗号分隔，按优先级顺序指定多个字体家族。这些替代字体作为备用选项。你应始终在字体家族列表末尾包含一个通用字体家族。
- **Common Font Families**: Here are some common font families used in CSS: serif, sans-serif, monospace, cursive, fantasy
  **常见字体家族** ：以下是 CSS 中常用的一些字体家族：衬线字体、无衬线字体、单宽字体、草写体、奇幻字体

## 41、Web Safe Fonts 网络安全字体

- **Definition**: These fonts are a subset of fonts that are very likely to be installed on a computer or device. When the browser has to render a font, it tries to find the font file on the user's system. But if the font is not found, it will usually fall back to a default system font.
  **定义** ：这些字体是很可能会安装在电脑或设备上的字体子集。当浏览器需要渲染字体时，会尝试在用户系统中找到字体文件。但如果找不到字体，通常会退回到默认的系统字体。
- **Web Safe Fonts**: **网页安全字体** ：
  - Sans-serif fonts are commonly used for web development because they don't have small "feet" or lines at the end of the characters, so they're easy to read on screen. Some examples of web-safe sans-serif fonts are: Arial, Verdana, and Trebuchet MS.
    无衬线字体常用于网页开发，因为它们没有字符末尾的小“脚”或线条，屏幕上易于阅读。一些安全的无衬线字体示例有：Arial、Verdana 和 Trebuchet MS。
  - In contrast, serif fonts do have small "feet" at the end of the characters, so they're commonly used for traditional print. Web safe serif fonts include: Times New Roman and Georgia.
    相比之下，衬线字体在字符末尾有小“脚”，因此通常用于传统印刷。网络安全的衬线字体包括：Times New Roman 和 Georgia。

## 42、At-rules and the @font-face At-rule At-rules 和 @font 面  At-rule

- **Definition**: At-rules are statements that provide instructions to the browser. You can use them to define various aspects of the stylesheet, such as media queries, keyframes, font faces, and more.
  **定义** ：At-rules 是向浏览器提供指令的语句。你可以用它们来定义样式表的各个方面，比如媒体查询、关键帧、字体等。
- **@font-face**: This allows you to define a custom font by specifying the font file, format, and other important properties, like weight and style. For the @font-face at-rule to be valid, you also need to specify the src property. This property contains references to the font resources.
  **@font 字 **：这允许你通过指定字体文件、格式以及其他重要属性（如粗细和样式）来定义自定义字体。为了使 @font 字  at-rule 有效，你还需要指定 src 属性。该属性包含对字体资源的引用。
- **Font Formats**: For each font resource, you can also specify the format. This is optional. It's a hint for the browser on the font format. If the format is omitted, the resource will be downloaded and the format will be detected after it's downloaded. If the format is invalid, the resource will not be downloaded. Possible font formats include collection, embedded-opentype, opentype, svg, truetype, woff, and woff2.
  **字体格式** ：对于每个字体资源，你也可以指定格式。这是可选的。这是给浏览器字体格式的提示。如果省略了格式，资源会被下载，格式会被检测到。如果格式无效，资源不会被下载。可能的字体格式包括 collection、embedded-opentype、opentype、svg、truetype、woff 和 woff2。
- **woff and woff2**: woff stands for "Web Open Font Format." It's a widely used font format developed by Mozilla in collaboration with Type Supply, LettError, and other organizations. The difference between woff and woff2 is the algorithm used to compress the data.
  **woff 和 woff2**：woff 代表“Web Open Font Format”。这是一种由 Mozilla 与 Type Supply、LettError 及其他组织合作开发的广泛使用的字体格式。woff 和 woff2 的区别在于压缩数据的算法。
- **OpenType**: This is a format for scalable computer fonts developed by Microsoft and Adobe that allows users to access additional features in a font. It's widely used across major operating systems.
  **OpenType**：这是一种由 Microsoft 和 Adobe 开发的可缩放计算机字体格式，允许用户访问字体中的额外功能。它在主要作系统中广泛使用。
- **tech()**: This is used to specify the technology of the font resource. This is optional.
  **tech（）**：用于指定字体资源的技术。这是可选的。

## 43、Working With External Fonts 使用外部字体

- **Definition**: An external font is a font file that is not included directly within your project files. They're usually hosted on a separate server. To include these external fonts inside your project, you can use a link element or @import statement inside your CSS.
  **定义** ：外部字体是指不直接包含在项目文件中的字体文件。它们通常托管在独立服务器上。要将这些外部字体包含在项目中，你可以在 CSS 中使用链接元素或 @import 语句。
- **Google Fonts**: This is a Google service that offers a collection of fonts, many of which are designed specifically for web development.
  **Google 字体** ：这是一个提供一系列字体的 Google 服务，其中许多专为网页开发设计。
- **Font Squirrel**: This is another popular resource that you can use for adding custom external fonts to your projects.
  **Font Squirrel**：这是另一个很受欢迎的资源，可以用来为你的项目添加自定义外部字体。

## 44、text-shadow Property 文本阴影属性

- **Definition**: This property is used to apply shadows to text. You need to specify the X and Y offset, which represent the horizontal and vertical distance of the shadow from the text, respectively. These values are required. Positive values of the X offset and Y offset will move the shadow right and down, respectively, while negative values will move the shadow left and up.
  **定义** ：该属性用于给文本应用阴影。你需要指定 X 和 Y 偏移，分别代表阴影与文本的水平和垂直距离。这些值是必需的。X 偏移和 Y 偏移的正值分别会使阴影向右和向下移动，负值则使阴影向左和向上移动。
- **Shadow Color**: You can also customize the color of the shadow by specifying this value before or after the offset. If the color is not specified, the browser will determine the color automatically, so it's usually best to set it explicitly.
  **阴影颜色** ：你也可以通过在偏移前后指定阴影颜色来自定义。如果没有指定颜色，浏览器会自动确定颜色，所以通常最好明确设置。
- **Blur Radius**: The blur radius is optional but will make the shadow look a lot smoother and more subtle. The default value of the radius blur is zero. The higher the value, the bigger the blur, which means that the shadow becomes lighter.
  **模糊半径** ：模糊半径是可选的，但会让阴影看起来更平滑、更细腻。半径模糊的默认值是零。数值越大，模糊越大，意味着阴影变浅。
- **Applying Multiple Text Shadows**: The text can have more than one shadow. The shadows will be applied in layers, from front to back, with the first shadow at the top.
  **应用多重文字阴影** ：文本可以有多个阴影。阴影将分层从前到后叠加，第一个阴影位于顶部。

## 45、Color Contrast Tools 色彩对比工具

- **WebAIM's Color Contrast Checker**: This online tool allows you to input the foreground and background colors of your design and instantly see if they meet the Web Content Accessibility Guidelines (WCAG) standards.
  **WebAIM 的色彩对比检查器** ：这款在线工具允许您输入设计的前景和背景色，并即时查看它们是否符合网页内容无障碍指南（WCAG）标准。
- **TPGi Colour Contrast Analyzer**: This is a free color contrast checker that allows you to check if your websites and apps meet the Web Content Accessibility Guidelines (WCAG) standards. This tool also comes with a Color Blindness Simulator feature which allows you to see what your website or app looks like for people with color vision issues.
  **TPGi 色彩对比分析仪** ：这是一个免费的色彩对比度检查器，允许您检查网站和应用是否符合《网页内容无障碍指南》（WCAG）标准。该工具还带有色盲模拟器功能，可以帮助您查看有色觉障碍者的网站或应用的外观。

## 46、Accessibility Tree 无障碍树

Accessibility tree is a structure used by assistive technologies, such as screen readers, to interpret and interact with the content on a webpage.
无障碍树是一种辅助技术（如屏幕阅读器）用于解释和交互网页内容的结构。

## 47、max() Function max（） 函数

The max() function returns the largest of a set of comma-separated values:
max（） 函数返回逗号分隔值集合中最大的一个：

```css
img {
  width: max(250px, 25vw);
}
```

In the above example, the width of the image will be 250px if the viewport width is less than 1000 pixels (since 250px is greater than 25% of that viewport width). If the viewport width is greater than 1000 pixels, the width of the image will be 25vw. This is because 25vw is equal to 25% of the viewport width.
在上述例子中，如果视口宽度小于 1000 像素（因为 250 像素大于该视口宽度的 25%），图像宽度为 250px。如果视口宽度大于 1000 像素，图像宽度为 25vw。这是因为 25vw 等于视口宽度的 25%。

## 48、Best Practices with CSS and Accessibility CSS 与无障碍的最佳实践

- **display: none;**: Using display: none; means that screen readers and other assistive technologies won't be able to access this content, as it is not included in the accessibility tree. Therefore, it is important to use this method only when you want to completely remove content from both visual presentation and accessibility.
  **display： none;**： 使用 display： none; 意味着屏幕阅读器和其他辅助技术无法访问该内容，因为它不包含在无障碍树中。因此，只有在你想完全去除视觉呈现和无障碍内容时，才应使用此方法。
- **visibility: hidden;**: This property and value hides the content visually but keeps it in the document flow, meaning it still occupies space on the page. These elements will also no longer be read by screen readers because they will have been removed from the accessibility tree.
  **可见性：隐藏;**：该属性和值在视觉上隐藏内容，但保持其在文档流中，意味着内容仍占用页面空间。这些元素也将不再被屏幕阅读器读取，因为它们已被从无障碍树中移除。
- **.sr-only CSS class**: This is a common technique used to visually hide content while keeping it accessible to screen readers.
  **.sr-only CSS 类** ：这是一种常用的技术，用于视觉上隐藏内容，同时保持屏幕阅读器可访问。

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

- **scroll-behavior: smooth;**: This property and value enables a smooth scrolling behavior.
  **滚动行为：smooth;**： 该属性和值使得平滑滚动行为成为可能。
- **prefers-reduced-motion feature**: This is a media feature that can be used to detect the user's animation preference.
  **偏好减少动作功能** ：这是一种媒体功能，可用于检测用户的动画偏好。

```css
@media (prefers-reduced-motion: no-preference) {
  * {
    scroll-behavior: smooth;
  }
}
```

In the above example, smooth scrolling is enabled if the user doesn't have animation preference set on their device.
在上述例子中，如果用户的设备没有设置动画偏好，则会启用平滑滚动。

## 49、Hiding Content with HTML Attributes 用 HTML 属性隐藏内容

- **aria-hidden attribute**: Used to hide an element from people using assistive technology such as screen readers. For example, this can be used to hide decorative images that do not provide any meaningful content.
  **ARIA-隐藏属性** ：用于隐藏某个元素，防止使用辅助技术（如屏幕阅读器）的人使用。例如，这可以用来隐藏那些没有提供任何有意义内容的装饰性图像。
- **hidden attribute**: This attribute is supported by most modern browsers and hides content both visually and from the accessibility tree. It can be easily toggled with JavaScript.
  **隐藏属性** ：该属性被大多数现代浏览器支持，既能隐藏视觉上的内容，也能隐藏无障碍树中的内容。它可以通过 JavaScript 轻松切换。

<details class="code-details" open="" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-weight: 700; margin-bottom: 0.6rem; color: rgb(27, 27, 50); font-family: Lato, sans-serif; font-size: 18px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(245, 246, 247); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary class="code-details-summary" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; display: list-item; cursor: pointer;">Example Code<font class="notranslate immersive-translate-target-wrapper" lang="zh-CN" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; word-break: break-word; user-select: text;"><font class="notranslate" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important;">&nbsp;&nbsp;</font><font class="notranslate immersive-translate-target-translation-theme-none immersive-translate-target-translation-inline-wrapper-theme-none immersive-translate-target-translation-inline-wrapper" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important;"><font class="notranslate immersive-translate-target-inner immersive-translate-target-translation-theme-none-inner" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-family: inherit;">示例代码</font></font></font></summary><pre class="language-html" tabindex="0" role="region" aria-label="HTML code example" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: none; box-sizing: border-box; text-shadow: none !important; font-feature-settings: normal; font-family: Consolas, Monaco, &quot;Andale Mono&quot;, &quot;Ubuntu Mono&quot;, monospace; font-size: 1em; font-variation-settings: normal; margin: 0.5em 0px; border-radius: 0px; color: rgb(0, 0, 0); overflow-wrap: normal; background: rgb(245, 242, 240); display: block; line-height: 1.5; padding: 1em; word-break: normal; hyphens: none; tab-size: 4; text-align: left; white-space: pre; word-spacing: normal; overflow: auto;"><code class="language-html" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-feature-settings: normal; font-family: Consolas, Monaco, &quot;Andale Mono&quot;, &quot;Ubuntu Mono&quot;, monospace; font-size: 1em; font-variation-settings: normal; background: none; color: rgb(0, 0, 0); padding: 0px; border-radius: 0px; overflow-wrap: normal; white-space: pre; hyphens: none; line-height: 1.5; tab-size: 4; text-align: left; word-break: normal; word-spacing: normal;"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;</span>p</span> <span class="token attr-name" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(0, 128, 64);">aria-hidden</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>This paragraph is visible for sighted users, but is hidden from assistive technology.<span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;/</span>p</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>
<span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;</span>p</span> <span class="token attr-name" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(0, 128, 64);">hidden</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>This paragraph is hidden from both sighted users and assistive technology.<span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;/</span>p</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>
</code></pre></details>

## 50、Accessibility Issue of the placeholder Attribute 占位符属性的可访问性问题

Using placeholder text is not great for accessibility. Too often, users confuse the placeholder text with an actual input value - they think there is already a value in the input.
使用占位符文本对无障碍帮助不大。用户常常将占位符文本与实际输入值混淆——他们认为输入中已有值。

## 51、Working with Different Attribute Selectors and Links 使用不同的属性选择器和链接

- **Definition**: The attribute selector allows you to target HTML elements based on their attributes like the href or title attributes.
  **定义** ： 属性选择器允许你根据 HTML 元素的属性（如 href 或标题属性）来定位 HTML 元素。
- **title Attribute**: This attribute provides additional information about an element.
  **title 属性** ：该属性提供关于元素的额外信息。

## 52、Targeting Elements with the lang and data-lang Attribute 带有 lang 和 data-lang 属性的目标元素

- **lang Attribute**: This attribute is used in HTML to specify the language of the content within an element. You might want to style elements differently based on the language they are written in, especially on a multilingual website.
  **lang 属性** ：这个属性用于 HTML 中指定元素内内容的语言。你可能需要根据元素的编写语言来不同的样式，尤其是在多语言网站上。
- **data-lang Attribute**: Custom data attributes like the data-lang attribute are commonly used to store additional information in elements, such as specifying the language used within a specific section of text.
  **data-lang 属性** ：自定义数据属性如 data-lang 属性常用于存储元素中的额外信息，例如指定文本特定部分中使用的语言。

## 53、Working with the Attribute Selector, Ordered List Elements and the type Attribute 使用属性选择器、有序列表元素和类型属性

- **type Attribute**: When working with ordered lists in HTML, the type attribute allows you to specify the style of numbering used, such as numerical, alphabetical, or Roman numerals.
  **类型属性** ：在处理 HTML 中的有序列表时， 类型属性允许你指定使用的编号样式，如数字、字母或罗马数字。

## 54、Working With Floats 与花车合作

- **Definition**: Floats are used to remove an element from its normal flow on the page and position it either on the left or right side of its container. When this happens, text will wrap around that floated content.
  **定义：**float 用于将元素从页面上的正常流中移除，并将其放置在容器的左侧或右侧。当这种情况发生时，文本会环绕该浮动内容。
- **Clearing Floats**: The clear property is used to determine if an element needs to be moved below the floated content. When you have multiple floated elements stacked next to each other, there could be issues with overlap and collapsing in the layouts. So a clearfix hack was created to fix this issue.
  **清除浮点** ： 清除属性用于判断元素是否需要移动到浮点内容下方。当多个浮点元素并排叠放时，可能会出现布局重叠和折叠的问题。因此，开发了一个 clearfix 的技巧来修复这个问题。

## 55、Static, Relative and Absolute Positioning 静态、相对与绝对定位

- **Static Positioning**: This is the normal flow for the document. Elements are positioned from top to bottom, and left to right one after another.
  **静态定位** ：这是文档的正常流程。元素从上到下，从左到右依次排列。
- **Relative Positioning**: This allows you to use the top, left, right and bottom properties to position the element within the normal document flow. You can also use relative positioning to make elements overlap with other elements on the page.
  **相对位置** ：这允许你使用顶部 、 左边、 右边和底部属性来将元素置于正常文档流程中。你还可以使用相对位置让元素与页面上的其他元素重叠。
- **Absolute Positioning**: This allows you to take an element out of the normal document flow, making it behave independently from other elements.
  **绝对定位** ：这允许你将某个元素从正常的文档流程中移除，使其独立于其他元素表现。

## 56、Fixed and Sticky Positioning 固定与粘性定位

- **Fixed Positioning**: When an element is positioned with position: fixed, it is removed from the normal document flow and placed relative to the viewport, meaning it stays in the same position even when the user scrolls. This is often used for elements like headers or navigation bars that need to remain visible at all times.
  **固定位置** ：当元素被定位为 position： fixed 时，它会从正常文档流程中移除，相对于视口放置，这意味着即使用户滚动，它仍保持不变。这通常用于需要始终可见的元素，如标题或导航栏。
- **Sticky Positioning**: This type of positioning will act as a hybrid between relative and fixed positioning. Initially, the element behaves as though it's positioned relatively, staying within the flow of the document. However, once the user scrolls the element past a certain point, it "sticks" to the viewport (usually the top) and behaves as though it is fixed. This is great for creating elements like sticky navigation bars, which only become fixed once the user scrolls to a certain position.
  **粘性定位** ：这种定位方式介于相对和固定位置之间。最初，元素表现得像是相对定位，保持在文档流程中。然而，一旦用户将元素滚动到某个点，它就会“粘附”在视口（通常是顶部），表现得像是固定的。这非常适合创建像粘贴导航栏这样的元素，因为只有用户滚动到某个位置才会固定。

## 57、Working With the z-index Property 运用 z 指数性质

- **Definition**: The z-index property in CSS is used to control the vertical stacking order of positioned elements that overlap on the page.
  **定义：**CSS 中的 z 索引属性用于控制页面上重叠元素的垂直堆叠顺序。

## 58、Responsive Web Design 响应式网页设计

- **Definition**: The core principle of responsive design is adaptability – the ability of a website to adjust its layout and content based on the screen size and capabilities of the device it's being viewed on.
  **定义** ：响应式设计的核心原则是适应性——网站能够根据所观看设备的屏幕大小和功能调整布局和内容。
- **Fluid grids**: These use relative units like percentages instead of fixed units like pixels, allowing content to resize and reflow based on screen size.
  **流动网格** ：这些网格使用相对单位，如百分比，而非固定单位如像素，允许内容根据屏幕大小调整大小和重排。
- **Flexible images**: These are set to resize within their containing elements, ensuring they don't overflow their containers on smaller screens.
  **灵活图片** ：这些图片会在其包含的元素内调整大小，确保在较小屏幕上不会溢出容器。

## 59、Media Queries 媒体查询

- **Definition**: This allows developers to apply different styles based on the characteristics of the device, primarily the viewport width.
  **定义** ：这允许开发者根据设备的特性，主要是视口宽度，应用不同的样式。
- **all Media Type**: This is suitable for all devices. This is the default if no media type is specified.
  **所有媒体类型** ：适用于所有设备。如果未指定媒体类型，则默认为此类型。
- **print Media Types**: This is intended for paged material and documents viewed on a screen in print preview mode.
  **印刷媒体类型** ：适用于在印刷预览模式下通过屏幕查看的分页材料和文档。
- **screen Media Types**: This is intended primarily for screens.
  **屏幕媒体类型** ：主要面向屏幕。
- **aspect-ratio**: This describes the ratio between the width and height of the viewport.
  **aspect-ratio**：描述视口宽度与高度的比值。
- **orientation**: This is used to indicate whether the device is in landscape or portrait orientation.
  **方向 **：用于表示设备是横向还是竖向。
- **resolution**: This is used to describe the resolution of the output device in dots per inch (dpi) or dots per centimeter (dpcm).
  **分辨率 **：用来描述输出设备的分辨率，单位为每英寸点数（dpi）或点数每厘米（DPCM）。
- **hover**: This is used to test whether the primary input mechanism can hover over elements.
  **悬停 **：用于测试主输入机制是否能悬停在元素上方。
- **prefers-color-scheme**: This is used to detect if the user has requested a light or dark color theme.
  **偏好色彩方案 **：用于检测用户请求的浅色或深色主题。
- **Media Queries and Logical Operators**: The and operator is used to combine multiple media features, while not and only can be used to negate or isolate media queries.
  **媒体查询与逻辑运算符** ： 与运算符用于组合多个媒体特征 ，而仅可用于否定或隔离媒体查询。

## 60、Common Media Breakpoints 常见媒体断点

- **Definition**: Media breakpoints are specific points in a website's design where the layout and content adjust to accommodate different screen sizes. There are some general breakpoints that you can use to target phones, tablets and desktop screens. But it is not wise to try to chase down every single possible screen size for different devices.
  **定义** ：媒体断点是网站设计中特定点，布局和内容会根据不同屏幕尺寸进行调整。有一些通用断点可以用来针对手机、平板和桌面屏幕。但试图追踪不同设备所有可能的屏幕尺寸并不明智。
- **Small Devices (smartphones)**: up to 640px
  **小型设备（智能手机）：** 最高 640 像素
- **Medium Devices (tablets)**: 641px to 1024px
  **中等设备（平板）：**641px 至 1024px
- **Large Devices (desktops)**: 1025px and larger
  **大型设备（台式机）：**1025px 及以上

## 61、Mobile first approach 移动优先方法

- **Definition**: The mobile-first approach is a design philosophy and development strategy in responsive web design that prioritizes creating websites for mobile devices before designing for larger screens.
  **定义** ：移动优先方法是一种响应式网页设计中的一种设计理念和发展策略，优先为移动设备创建网站，然后再设计大屏幕。

## 62、CSS Custom Properties (CSS Variables) CSS 自定义属性（CSS 变量）

- **Definition**: CSS custom properties, also known as CSS variables, are entities defined by CSS authors that contain specific values to be reused throughout a document. They are a powerful feature that allows for more efficient, maintainable, and flexible stylesheets. Custom properties are particularly useful in creating themeable designs. You can define a set of properties for different themes.
  **定义** ：CSS 自定义属性，也称为 CSS 变量，是由 CSS 作者定义的实体，包含可在文档中重复使用的具体值。它们是一个强大的功能，使样式表更高效、更易维护且更灵活。自定义属性在创建可主题设计时尤其有用。你可以为不同的主题定义一组属性。

## 63、The @property Rule @property 规则

- **Definition**: The @property rule is a powerful CSS feature that allows developers to define custom properties with greater control over their behavior, including how they animate and their initial values.
  **定义** ：@property 规则是一项强大的 CSS 功能，允许开发者定义自定义属性，并对其行为有更大控制权，包括它们的动画方式和初始值。

```css
@property --property-name {
  syntax: '<type>';
  inherits: true | false;
  initial-value: <value>;
}
```

- **--property-name**: This is the name of the custom property you're defining. Like all custom properties, it must start with two dashes. --property-name can be things like <color>, <length>, <number>, <percentage>, or more complex types.
  **--property-name**：这是你定义的自定义属性名称。像所有自定义属性一样，它必须以两个破折号开头。--property-name 可以是诸如 <color>、<length>、<number>、<percentage>，或更复杂的类型。
- **syntax**: This defines the type of the property.
  **语法 **：定义属性的类型。
- **inherits**: This specifies whether the property should inherit its value from its parent element.
  **继承：** 这指定了该属性是否应继承其父元素的值。
- **initial-value**: This sets the default value of the property.
  **初始值 **：设定属性的默认值。
- **Fallbacks**: When using the custom property, you can provide a fallback value using the var() function, just as you would with standard custom properties.
  **备份** ：使用自定义属性时，你可以像使用标准自定义属性一样，使用 var（） 函数提供备份值。

## 64、CSS Grid Basics CSS 网格基础

- **Definition**: CSS Grid is a two-dimensional layout system used to create complex layouts in web pages. Grids will have rows and columns with gaps between them. To define a grid layout, you would set the display property to grid.
  **定义** ：CSS 网格是一种用于创建复杂网页布局的二维布局系统。网格之间有行和列，中间有空隙。要定义网格布局，你需要将显示属性设置为网格 。
- **The fr (Fractional) Unit**: This unit represents a fraction of the space within the grid container. You can use the fr unit to create flexible grids.
  **fr（分数）单元** ：该单元代表网格容器内空间的一部分。你可以用 fr 单位来创建灵活的网格。
- **Creating Gaps Between Tracks**: There are three ways to create gaps between tracks in CSS grid. You can use the column-gap property to create gaps between columns. You can use the row-gap property to create gaps between rows. Or you can use the gap shorthand property to create gaps between both rows and columns.
  **在轨道之间创建空隙** ：在 CSS 网格中，有三种方法可以创建轨迹间的空隙。你可以使用列间隙属性来创建列之间的间隙。你可以使用行间隙属性来创建行之间的间隙。或者你可以使用间隙速记属性来在行和列之间创建间隙。
- **repeat() Function**: This function is used to repeat sections in the track listing. Instead of writing grid-template-columns: 1fr 1fr 1fr; you can use the repeat() function instead.
  **repeat（） 函数** ：该函数用于重复曲目列表中的某些段落。你可以不用写作 grid-template-columns: 1fr 1fr 1fr; ，而是使用 repeat（） 函数。
- **Explicit Grid**: You can specify the number of lines or tracks using the grid-template-columns or grid-template-rows properties.
  **显式网格** ：您可以使用 grid-template-columns 或 grid-template-rows 属性来指定线路或轨道的数量。
- **Implicit Grid**: When items are placed outside of the grid, then rows and columns are automatically created for those outside elements.
  **隐式网格** ：当物品放置在网格外时，自动为这些外部元素创建行和列。
- **minmax() Function**: This function is used to set the minimum and maximum sizes for a track.
  **minmax（） 函数** ：该函数用于设置轨道的最小和最大大小。
- **Grid Auto-Placement**: The browser automatically places items using the auto-placement algorithm. The grid-auto-flow property controls this behavior, using values like row, column, or dense to influence the placement direction and whether empty gaps are backfilled.
  **网格自动放置** ：浏览器使用自动放置算法自动放置物品。 网格自动流特性控制此行为，使用行 、 列或密集等数值影响放置方向及是否填补空隙。
- **Line-based Placement**: All grids have lines. To specify where the item begins on a line, you can use the grid-column-start and grid-row-start properties. To specify where the item ends on the line, you can use the grid-column-end and grid-row-end properties. You can also choose to use the grid-column or grid-row shorthand properties instead.
  **基于行的布局** ：所有网格都有线。要指定物品在行中的起点，可以使用网格-列-起始和网格-行-起始属性。要指定物品在行中的终点，可以使用网格-列-端和网格-行-端属性。你也可以选择使用网格-列或网格-行的简写属性。
- **grid-template-areas**: This property is used to provide a name for the items you are going to position on the grid.
  **grid-template-areas**：该属性用于为你将在网格上放置的物品命名。
- **Alignment:** Use justify-items and align-items to control how items are aligned within their grid areas. Use justify-self and align-self on individual grid items to override the alignment set on the container.
  **对齐：** 使用 justify-items 和 align-items 来控制 item 在网格区域内的对齐方式。对单个网格项目使用 justify-self 和 align-self 来覆盖容器上的对齐集。

## 65、CSS Animation Basics CSS 动画基础

- **Definition**: CSS animations allow you to create dynamic, visually engaging effects on web pages without the need for JavaScript or complex programming. They provide a way to smoothly transition elements between different styles over a specified duration.
  **定义** ：CSS 动画允许你在网页上创建动态且视觉吸引人的效果，无需 JavaScript 或复杂的编程。它们提供了一种在指定时间内平滑过渡不同风格元素的方法。
- **The @keyframes Rule**: This rule defines the stages and styles of the animation. It specifies what styles the element should have at various points during the animation.
  **@keyframes 规则** ：该规则定义了动画的阶段和风格。它规定了元素在动画过程中不同阶段应拥有的样式。
- **animation Property**: This is the shorthand property used to apply animations.
  **animation 属性** ：这是用来应用动画的简写属性。
- **animation-name**: This specifies the name for the @keyframes rule to use.
  **animation-name**：指定了 @keyframes 规则的名称。
- **animation-duration**: This sets how long the animation should take to complete.
  **animation-duration**：这决定了动画完成所需的时间。
- **animation-timing-function**: This defines how the animation progresses over time (such as ease, linear, ease-in-out).
  **animation-timing-function**：定义动画随时间的进展（如缓进、线性、缓进出）。
- **animation-delay**: This specifies a delay before the animation starts.
  **animation-delay**：这表示动画开始前的延迟。
- **animation-iteration-count**: This sets how many times the animation should repeat.
  **animation-iteration-count**：这用来决定动画应该重复多少次。
- **animation-direction**: This determines whether the animation should play forwards, backwards, or alternate.
  **动画方向 **：决定动画应正向、倒退还是交替播放。
- **animation-fill-mode**: This specifies how the element should be styled before and after the animation.
  **animation-fill-mode**：指定元素在动画前后应如何样式。
- **animation-play-state**: This allows you to pause and resume the animation.
  **animation-play-state**：允许暂停和继续动画。

## 66、Accessibility and the prefers-reduced-motion Media Query 可访问性与偏好减少运动的媒体查询

- **The prefers-reduced-motion Media Query**: One of the primary accessibility concerns with animations is that they can cause discomfort or even physical harm to some users. People with vestibular disorders or motion sensitivity may experience dizziness, nausea, or headaches when exposed to certain types of movement on screen. The prefers-reduced-motion media query allows web developers to detect if the user has requested minimal animations or motion effects at the system level.
  **偏好减少运动的媒体查询** ：动画的主要可访问性问题之一是它们可能对部分用户造成不适甚至身体伤害。患有前庭疾病或运动敏感的人群在接触某些类型的屏幕上运动时可能会感到头晕、恶心或头痛。 偏好减少运动的媒体查询允许网页开发者检测用户在系统层面是否请求了最少的动画或运动效果。