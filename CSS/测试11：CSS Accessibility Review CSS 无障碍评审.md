# 测试11：CSS Accessibility Review CSS 无障碍评审

## 一、Review：

### 1、Color Contrast Tools 色彩对比工具

- **WebAIM's Color Contrast Checker**: This online tool allows you to input the foreground and background colors of your design and instantly see if they meet the Web Content Accessibility Guidelines (WCAG) standards.
  **WebAIM 的色彩对比检查器** ：**这款在线工具允许您输入设计的前景和背景色，并即时查看它们是否符合网页内容无障碍指南（WCAG）标准**。
- **TPGi Colour Contrast Analyzer**: This is a free color contrast checker that allows you to check if your websites and apps meet the Web Content Accessibility Guidelines (WCAG) standards. This tool also comes with a Color Blindness Simulator feature which allows you to see what your website or app looks like for people with color vision issues.
  **TPGi 色彩对比分析仪** ：**这是一款免费的色彩对比度检测工具，允许您检查网站和应用是否符合网页内容无障碍指南（WCAG）标准。该工具还配备了色盲模拟器功能，可以让你看到有色觉问题的人的网站或应用的界面**。

### 2、Accessibility Tree 无障碍树

Accessibility tree is a structure used by assistive technologies, such as screen readers, to interpret and interact with the content on a webpage.
**无障碍树是一种辅助技术（如屏幕阅读器）用于解释interpret 和交互interact网页内容的结构**。

### 3、max() Function max（） 功能 

The max() function returns the largest of a set of comma-separated values:
max（） 函数返回逗号分隔值集合中最大的一个：

```css
img {
  width: max(250px, 25vw);
}
```

In the above example, the width of the image will be 250px if the viewport width is less than 1000 pixels. If the viewport width is greater than 1000 pixels, the width of the image will be 25vw. This is because 25vw is equal to 25% of the viewport width.
在上述例子中，如果视口宽度小于 1000 像素，图像宽度将为 250 像素。如果视口宽度大于 1000 像素，图像宽度为 25vw。这是因为 25vw 等于视口宽度的 25%。

### 4、Best Practices with CSS and Accessibility CSS 与无障碍的最佳实践

- **display: none;**: Using display: none; means that screen readers and other assistive technologies won't be able to access this content, as it is not included in the accessibility tree. Therefore, it is important to use this method only when you want to completely remove content from both visual presentation and accessibility.
  **display： none;**： 使用 display： none; 意味着屏幕阅读器和其他辅助技术无法访问该内容，因为它未包含在无障碍树中。因此，只有在你想完全去除内容的视觉呈现和可访问性时，才使用这种方法非常重要。
- **visibility: hidden;**: This property and value hides the content visually but keeps it in the document flow, meaning it still occupies space on the page. These elements will also no longer be read by screen readers because they will have been removed from the accessibility tree.
  **可见性：隐藏;**： 这个属性和值在视觉上隐藏内容，但保持在文档流中，意味着内容仍占用页面空间。这些元素也将不再被屏幕阅读器阅读，因为它们已被从无障碍树中移除。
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

### 5、Hiding Content with HTML Attributes 用 HTML 属性隐藏内容

- **aria-hidden attribute**: Used to hide an element from people using assistive technology such as screen readers. For example, this can be used to hide decorative images that do not provide any meaningful content.
  **ARIA 隐藏属性** ：用于隐藏元素，防止使用屏幕阅读器等辅助技术的人使用。例如，这可以用来隐藏那些没有任何有意义内容的装饰性图片。
- **hidden attribute**: This attribute is supported by most modern browsers and hides content both visually and from the accessibility tree. It can be easily toggled with JavaScript.
  **隐藏属性** ：该属性被大多数现代浏览器支持，既能隐藏视觉上的内容，也能隐藏无障碍树中的内容。它可以通过 JavaScript 轻松切换。

```html
<p aria-hidden>This paragraph is visible for sighted users, but is hidden from assistive technology.</p>
<p hidden>This paragraph is hidden from both sighted users and assistive technology.</p>
```

### 6、Accessibility Issue of the placeholder Attribute 占位符属性的可访问性问题

Using placeholder text is not great for accessibility. Too often, users confuse the placeholder text with an actual input value - they think there is already a value in the input.
使用占位符文本对无障碍帮助不大。用户常常将占位符文本与实际输入值混淆——他们认为输入中已有值。

## 二、Test

### CSS Accessibility Quiz CSS 无障碍测验

To pass the quiz, you must correctly answer at least 9 of the 10 questions below.
要通过测验，你必须正确回答以下10个问题中的至少9个。

- 1.

  Why do you need to have good color contrast on your webpage?
  为什么你需要网页上的色彩对比度良好？

  To make the page content accessible and readable.
  使页面内容易于访问和可读。

  Correct! 正确！

  To make the page more vibrant.
  让页面更生动。

  To make important elements of the page stand out.
  让页面的重要元素脱颖而出。

  To meet requirements for search engine optimization (SEO).
  以满足搜索引擎优化（SEO）的要求。

- 2.

  Which of the following tools allows you to enter background and foreground colors and check their contrast ratio?
  以下哪款工具允许你输入背景和前景颜色并检查对比度？

  WebAIM's Color Contrast Checker
  WebAIM 的色彩对比检查器

  Correct! 正确！

  Figma 菲格玛

  Canva

  TPGi Colour Contrast Analyzer
  TPGi 色彩对比分析仪

- 3.

  Which of the following tools allows you to pick background and foreground colors from a live webpage and check for their contrast ratio?
  以下哪些工具可以让你从直播网页中选择背景和前景颜色并检查对比度？

  WebAIM's Color Contrast Checker
  WebAIM 的色彩对比检查器

  TPGi Colour Contrast Analyzer
  TPGi 色彩对比分析仪

  Correct! 正确！

  Figma 菲格玛

  Canva

- 4.

  Why should you NOT use `display: none` and `visibility: hidden` to visually hide content?
  为什么你不应该用 `display：none` 和 `visibility： hidden` 来视觉上隐藏内容？

  These methods make it so that the content is only hidden until users move their mouse over the content.
  这些方法使得内容只有在用户将鼠标移到内容上时才会被隐藏。

  These methods remove the content from the accessibility tree, making it impossible for screen readers to access the hidden content.
  这些方法会将内容从无障碍树中移除，使屏幕阅读器无法访问隐藏内容。

  Correct! 正确！

  These methods do not work with some browsers.
  这些方法在某些浏览器上不适用。

  These methods make it so that only assistive technologies like screen readers can access the hidden content.
  这些方法使得只有屏幕阅读器等辅助技术才能访问隐藏内容。

- 5.

  What is an accessibility tree?
  什么是无障碍树？

  A structure used by screen readers to read the text content of a webpage.
  屏幕阅读器用于阅读网页文本内容的结构。

  A copy of the DOM tree.
  DOM 树的副本。

  A structure used by screen readers to interpret and interact with the content on a webpage.
  屏幕阅读器用来解释和交互网页内容的结构。

  Correct! 正确！

  A visual representation of the layout of a webpage.
  网页布局的可视化表示。

- 6.

  Which of the following ensures that an image has a minimum width of `400px`, but becomes wider when the viewport width is greater than `1000px`?
  以下哪种方式确保图像的最小宽度为 `400px`，但当视口宽度大于 `1000px` 时宽度会变宽？

  

  `img {  width: max(400px, 30vw); } `

  

  `img {  width: max(400px, 20vw); } `

  

  `img {  width: max(400px, 10vw); } `

  

  `img {  width: max(400px, 40vw); } `

  Correct! 正确！

- 7.

  Which of the following `scroll-behavior` value allows a smooth scrolling behavior?
  以下哪一个滚动`行为`值允许平滑滚动行为？

  `revert`

  `smooth`

  Correct! 正确！

  `inherit`

  `auto`

- 8.

  Which of the following features is used to detect the user's animation preference?
  以下哪些功能用于检测用户的动画偏好？

  `prefers-reduce-motion`

  Correct! 正确！

  `animation`

  `display-mode`

  `prefers-contrast`

- 9.

  Which of the following is an accessibility issue of the `placeholder` attribute in an `input` element?
  以下哪一项是`输入`元素中占`位符`属性的无障碍问题？

  Placeholder text prevents screen readers from reading the input value.
  占位符文本阻止屏幕阅读器读取输入值。

  Placeholder text prevents screen readers from reading the input label text.
  占位文本阻止屏幕阅读器读取输入标签文本。

  Placeholder text can be confused with an actual input value.
  占位符文本容易与实际输入值混淆。

  Correct! 正确！

  Placeholder text is too small to be readable.
  占位文字太小，无法阅读。

- 10.

  What does the `hidden` attribute do?
  `隐藏`属性是做什么的？

  It hides content visually, but the content is available in the accessibility tree.
  它会在视觉上隐藏内容，但内容可以在无障碍树中查看。

  Incorrect. 不對。

  It hides content and reveals on hover.
  它隐藏内容并在悬停时显示。

  It hides content only from the accessibility tree.
  它只隐藏无障碍树中的内容。

  It hides content both visually and from the accessibility tree.
  它既能在视觉上隐藏内容，也能在无障碍树中隐藏内容。

  Correct! 正确！

You have 9 out of 10 questions correct.
你10题中有9题答对。