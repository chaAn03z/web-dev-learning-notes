# 测试7Styling Forms

## 一、Review

### 1、Best Practices for Styling Inputs 样式输入的最佳实践

- **Styling Inputs**: As with all text elements, you need to ensure the styles you apply to text inputs are accessible. This means the font needs to be adequately sized, and the color needs to have sufficient contrast with the background. Input elements are also focusable. When you are editing your styles, you should take care that you preserve a noticeable indicator when the element has focus, such as a bold border.
  **样式输入** ：**和所有文本元素一样，你需要确保应用到文本输入的样式是可访问的**。

  **这意味着字体需要足够大，颜色与背景有足够的对比度**。

  **输入元素也是可聚焦的**。

  在编辑样式时，你应注意保留一个明显的标记，比如粗体边框。

### 2、Using appearance: none for Inputs 使用外貌：输入中无

- **appearance: none**: Browsers apply default styling to a lot of elements. The appearance: none CSS property gives you complete control over the styling, but comes with some caveats. When building custom styles for input elements, you will need to make sure focus and error indicators are still present.
  **外观：无appearance: none **：浏览器会为很多元素应用默认样式。 
  外观：没有任何 CSS 属性能让你完全控制样式，但有一些限制。
  在为输入元素构建自定义样式时，你需要确保焦点和错误指示器依然存在。

### 3、Commons Issues Styling datetime-local and color Properties Commons Issues 样式 datetime-local 和 color 属性

- **Common Issues**: These special types of inputs rely on complex pseudo-elements to create things like date and color pickers. This presents a significant challenge for styling these inputs. One challenge is that the default styling is entirely browser-dependent, so the CSS you write to make the picker look the way you intend may be entirely different on another browser.
  **常见问题** ：**这些特殊类型的输入依赖于复杂的伪元素来创建日期和颜色选择器等功能**。
  这给这些输入的样式设计带来了重大挑战。
  **一个挑战是默认样式完全依赖浏览器，所以你写的 CSS 让拣选器看起来符合你想要的样子，可能在其他浏览器上完全不同**。

## 二、Test

Styling Forms Quiz 样式形式测验

To pass the quiz, you must correctly answer at least 9 of the 10 questions below.
要通过测验，你必须正确回答以下10个问题中的至少9个。

- 1.

  What is a common issue for styling the `datetime-local` input type?
  在为 `datetime-local` 输入类型样式设计时，常见的问题是什么？

  It does not work with the `float` property.
  它不适用于`浮动`属性。

  It is impossible to make it responsive.
  根本不可能让它响应。

  It does not work with `rem` units.
  它不适用于`快速眼动`监测仪。

  The input format is different across browsers.
  不同浏览器的输入格式不同。

  Correct! 正确！

- 2.

  Which of the following is considered best practice for styling text inputs?
  以下哪种方式被认为是对文本输入样式设计的最佳实践？

  Text input font sizes need to be set with `em` units and colors should be a light gray.
  文本输入的字体大小需要用 `em` 单位设置，颜色应为浅灰色。

  Text input sizes should only use dark green borders on focus and the text color should be dark gray.
  文本输入大小应仅使用深绿色边框对焦，文本颜色应为深灰色。

  Text input font colors need to be light colors and the size should only be set using the `px` unit.
  文本输入的字体颜色需要是浅色，大小只能用 `px` 单元来设置。

  Text input fonts need to be adequately sized, and the color needs to have sufficient contrast with the background.
  文本输入字体需要大小适中，颜色与背景有足够的对比度。

  Correct! 正确！

- 3.

  How should the error state styling relate to the focus state styling?
  错误状态样式应该如何与焦点状态样式相关联？

  The error state should be less visible to avoid alarming users.
  错误状态应降低可见度，以避免惊扰用户。

  They should be identical for consistency.
  为了保持一致，它们应该完全相同。

  The error state should be animated while the focus state should be static.
  错误状态应为动画，而焦点状态应为静态。

  The error state should be distinct from the focus state.
  错误状态应与焦点状态区分开来。

  Correct! 正确！

- 4.

  What is a best practice for styling inputs in a focused state?
  在专注状态下样式输入的最佳实践是什么？

  It is important to remove any noticeable indicator.
  重要的是要去除任何明显的迹象。

  It is important to preserve a noticeable indicator.
  保持明显的指示非常重要。

  Correct! 正确！

  It is important to only use dark red borders for focused inputs.
  重点输入时只使用深红色边框。

  It is important to use only light gray borders for focused inputs.
  重点输入时应仅使用浅灰色边框。

- 5.

  What is a best practice for styling inputs in an error state?
  在错误状态下样式输入的最佳实践是什么？

  Set the input to be disabled so users can no longer interact with it.
  将输入设置为禁用，这样用户就无法再与输入互动。

  Provide a visual indicator with a message so users know that something is incorrect and needs to be fixed.
  提供带有信息的视觉指示，让用户知道某些地方存在错误并需要修正。

  Correct! 正确！

  Set the input to `display: none;` so it is removed from the page.
  将输入设置为`显示：无;` 因此从页面中移除。

  Increase the font size for the input text to `3rem`.
  将输入文本的字体大小调大到 `3rem`。

- 6.

  Why is it important to use descriptive placeholder text in form inputs?
  为什么在表单输入中使用描述性占位文本很重要？

  It provides users with guidance on the expected input format.
  它为用户提供了关于预期输入格式的指导。

  Correct! 正确！

  It helps to pre-fill the form for the user.
  提前填写表格会很有帮助。

  It automatically validates the input as the user types.
  用户输入时会自动验证输入。

  It hides the input label, reducing visual clutter.
  它隐藏了输入标签，减少了视觉上的杂乱。

- 7.

  What is WebKit? 什么是 WebKit？

  It is a browser engine that ensures that there are no validation errors in your CSS.
  它是一个浏览器引擎，确保你的 CSS 中没有验证错误。

  It is a special CSS property used in CSS flexbox.
  它是 CSS flexbox 中使用的一个特殊 CSS 属性。

  It is a browser engine that displays webpages.
  它是一个显示网页的浏览器引擎。

  Correct! 正确！

  It is a special CSS property used in CSS Grid.
  它是 CSS 网格中一个特殊的 CSS 属性。

- 8.

  When is it appropriate to use `appearance: none;` for form elements?
  何时适合使用`外观：无;` 用于形态元素？

  To remove only default colors that are applied to the form elements and use your own.
  只移除套用在形态元素上的默认颜色，然后使用你自己的颜色。

  To hide form elements from those who use assistive technologies like screen readers.
  为了隐藏形态元素，防止使用屏幕阅读器等辅助技术的人看到。

  To remove form elements completely from the DOM and page.
  完全移除 DOM 和页面中的表单元素。

  To remove some of the default styles that are applied to the form elements.
  移除一些应用到表单元素上的默认样式。

  Correct! 正确！

- 9.

  What are some considerations when working with `appearance: none;` on form elements?
  在处理外观时，有哪些考虑因素 `：没有 `;关于形态元素？

  It is important to only use `appearance: none;` when you want to apply different styles for the Safari browser.
  重要的是只使用 `“外观”：无;` 当你想为 Safari 浏览器应用不同样式时。

  It is important to use `appearance: none;` when you need to completely remove a form element from the page.
  使用外观：无;当你需要完全移除页面中的表单元素时，使用“` 无”非常重要 `。

  It is important to preserve focus and error indicators on interactive elements.
  保持对交互元素的聚焦和误差指标非常重要。

  Correct! 正确！

  It is important to preserve hovered and submit indicators on interactive elements.
  保持悬停状态并提交交互元素的指示非常重要。

- 10.

  Which type of form elements are commonly styled using `appearance: none;` to remove their default look?
  哪些类型的形态元素常用外观样式：` 无 `;以去除默认外观？

  `label` elements. `标签`元素。

  `span` elements. `跨度`元素。

  `div` elements. `div` 元素。

  `input` elements. `输入`元素。

  Correct! 正确！

You have 10 out of 10 questions correct.
你10题满分10题答对。