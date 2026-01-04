# 11Accessibility 无障碍

## 一、CSS无障碍最佳实践

### 1、有哪些工具可以检测网站上的色彩对比度良好？Tools

When designing websites, ensuring good color contrast is crucial for accessibility and readability. Several tools are available to help developers and designers check and maintain appropriate color contrast ratios on their sites. One popular tool is WebAIM's Color Contrast Checker.
在设计网站时，**确保良好的色彩对比度对于可访问性和可读性至关重要**。

**有多种工具可以帮助开发者和设计师检查并维护网站上的适当色彩对比度**。

**其中一个流行的工具是 WebAIM 的色彩对比度检查器**。

This online tool allows you to input the foreground and background colors of your design and instantly see if they meet the Web Content Accessibility Guidelines (WCAG) standards. It's user-friendly and provides immediate feedback on whether your color choices pass or fail the contrast requirements.
**该在线工具允许您输入设计的前景和背景色，并即时查看它们是否符合网页内容无障碍指南（WCAG）标准**。它用户友好，能立即反馈你的颜色是否符合对比度要求。

To use WebAIM's Color Contrast Checker, simply visit their website and enter the hexadecimal codes for your foreground and background colors. The tool will then calculate the contrast ratio and indicate whether it meets the WCAG 2.0 level AA or AAA standards. Here's an example of how you might use color values in your CSS:
**要使用 WebAIM 的色彩对比检查器，只需访问他们的网站，输入前景和背景色的十六进制代码即可**。

工具随后计算对比度，并指示是否符合 WCAG 2.0 级 AA 或 AAA 标准。这里有一个你可以在 CSS 中使用颜色值的示例：

![image-20251221151238335](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251221151238335.png)

```
body {
  background-color: #FFFFFF;
  color: #333333;
}
```

In this example, we've set a white background (#FFFFFF) and dark gray text (#333333). You can input these color codes into the WebAIM tool to check their contrast ratio.
在这个例子中，我们设置了白色背景（#FFFFFF）和深灰色文字（#333333）。你可以将这些颜色代码输入 WebAIM 工具以检查对比度。

Another valuable tool is the TPGi Colour Contrast Analyzer. This desktop application offers more advanced features compared to online tools. It allows you to analyze entire web pages, not just individual color pairs. You can use its color picker to select colors directly from your screen, making it easier to check contrast ratios for existing designs.
**另一个有价值的工具是 TPGi 色彩对比分析仪**。

**相比在线工具，这款桌面应用提供了更先进的功能**。**它允许你分析整个网页，而不仅仅是单个颜色对**。

**你可以使用它的色彩选择器直接从屏幕上选择颜色，方便检查现有设计的对比度**。

The TPGi Colour Contrast Analyzer also provides simulations for different types of color vision deficiencies, helping you ensure your design is accessible to users with various forms of color blindness.
**TPGi 色彩对比分析仪还提供针对不同类型色觉缺陷的模拟**，**帮助您确保设计对各种色盲用户来说易于理解**。

To use the TPGi Colour Contrast Analyzer, download and install the application on your computer. Once installed, you can use its eyedropper tool to select colors from your screen and instantly see the contrast ratio. This is particularly useful when working with complex designs or checking contrast on live websites.
要使用 TPGi 色彩对比分析仪，请在电脑上下载并安装该应用。**安装后，你可以使用吸管工具从屏幕上选择颜色，立即查看对比度**。**这在处理复杂设计或在直播网站上检查对比度时尤其有用**。

Both these tools are invaluable for creating accessible and readable websites. They help ensure that your text is legible against its background, which is essential for all users but particularly important for those with visual impairments. Remember, while these tools are extremely helpful, they should be used in conjunction with manual testing and user feedback. Different contexts and user needs may require adjustments beyond what automated tools can suggest.
**这两种工具对于创建无障碍且易读的网站都非常宝贵。它们帮助确保你的文字在背景中清晰可读，这对所有用户来说至关重要，但对视障人士尤其重要**。请记住，虽然这些工具非常有用，但应与手动测试和用户反馈结合使用。不同的情境和用户需求可能需要超出自动化工具建议的调整。

By regularly using tools like WebAIM's Color Contrast Checker and the TPGi Colour Contrast Analyzer, you can create designs that are not only visually appealing but also inclusive and accessible to a wider audience. This attention to detail in color contrast can significantly improve the user experience of your website for all visitors.
**通过定期使用 WebAIM 的色彩对比度检查器和 TPGi 色彩对比分析仪等工具，你可以打造不仅视觉上吸引人，还能包容且更广泛受众易于理解的设计**。这种对色彩对比细节的关注能显著提升所有访客对网站的用户体验。

### 2、隐藏内容Hiding Content的最佳实践有哪些，以避免内容变得无法访问Inaccessible？

Hiding content on a webpage is a common practice in web development, but it's crucial to do it in a way that doesn't compromise accessibility. Different hiding techniques can have varying impacts on how assistive technologies interpret and present the content to users. Let's explore some best practices for hiding content while maintaining accessibility. One common method to hide content is using display: none. Here's an example:
**在网页上隐藏内容是网页开发中的常见做法，但必须确保不影响可访问性**。

**不同的隐藏技术会对辅助技术向用户解释和呈现内容产生不同影响**。

让我们来探讨一些在保持无障碍的同时隐藏内容的最佳实践。隐藏内容的**一个常见方法是使用 display: none;显示：无** 。举个例子：

```CSS
.hidden {
  display: none;
}
```

While this effectively hides the content visually, it also removes it from the accessibility tree. The accessibility tree is a structure used by assistive technologies, such as screen readers, to interpret and interact with the content on a web page. It represents the content and its semantic meaning in a way that assistive technology can understand and present to the user.
**虽然这有效地在视觉上隐藏了内容，但也将其从无障碍树中移除**。

**无障碍树是一种辅助技术（如屏幕阅读器）用于解释和交互网页内容的结构**。

它以辅助技术能够理解和呈现给用户的方式来表示内容及其语义意义。

Using display: none means that screen readers and other assistive technologies won’t be able to access this content, as it is not included in the accessibility tree. Therefore, it is important to use this method only when you want to completely remove content from both visual presentation and accessibility.
**使用display：无显示意味着屏幕阅读器和其他辅助技术无法访问这些内容，因为它不包含在无障碍树中**。**因此，只有在你想完全去除内容的视觉呈现和可访问性时，才使用这种方法非常重要**。

Another approach to hiding content is using visibility: hidden:
**另一种隐藏内容的方法是使用可见性：隐藏 visibility: hidden** ：

visibility:hidden;

```CSS
.hidden {
  visibility: hidden;
}
```

visibility: hidden hides the content visually but keeps it in the document flow, meaning it still occupies space on the page. Like display: none, visibility: hidden also removes content from the accessibility tree. This means that assistive technologies, like screen readers, will not be able to access the hidden content. Only use visibility: hidden when you want to hide content from everyone, including people who use assistive technology.
**visibility: hidden功能在视觉上隐藏内容，但保持在文档流中，意味着内容仍占用页面空间**。像显示：无， 可见性 ：隐藏也会从无障碍树中移除内容。这意味着辅助技术，如屏幕阅读器，将无法访问隐藏内容。**只使用visibility： 当你想隐藏内容，包括使用辅助技术的人时**。

For content that should be hidden visually but remain accessible to screen readers, you can use a technique often referred to as "visually hidden" or "screen reader only". Here is an example using the .sr-only CSS class which is a common technique used to visually hide content while keeping it accessible to screen readers:
**对于那些视觉上应隐藏但屏幕阅读器仍可访问的内容，可以使用一种通常称为“视觉隐藏”或"screen reader only".“仅屏幕阅读器”的技术**。

这里有一个使用 .sr-only CSS 类的例子，这是一种常见的技术，用于视觉上隐藏内容，同时保持屏幕阅读器可访问：

```CSS
<link rel="stylesheet" href="styles.css">
<p class="sr-only">Hidden text</p>
<p>Visible text</p>
CSS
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

In this example, we are using properties like position, clip, and white-space, which you will learn about in future lessons. For now, just know that this CSS rule effectively hides the content visually while keeping it accessible to screen readers. It's useful for providing additional context to screen reader users without affecting the visual layout.
**在这个例子中，我们使用了位置 、 剪辑和空白空间等属性，这些属性你将在后续课程中学习**。

目前，**只需知道这个 CSS 规则实际上在视觉上隐藏了内容，同时保持屏幕阅读器可访问**。

它有助于为屏幕阅读器用户提供额外的上下文，同时不影响视觉布局。

For toggling content visibility, consider using the hidden attribute:
切换内容可见性时，请考虑使用隐藏hidden属性：

```HTML
<p hidden>This content is hidden</p>
<p>This content is visible</p>
```

The hidden attribute is supported by most modern browsers and hides content both visually and from the accessibility tree. It can be easily toggled with JavaScript. Lastly, be cautious about hiding important content. If information is crucial for understanding or using the website, it should be visible and accessible to all users. Only hide content when doing so genuinely enhances the user experience. By following these best practices, you can ensure that your content remains accessible to all users, regardless of how they interact with your website.
**隐藏属性被大多数现代浏览器支持，既能隐藏视觉上的内容，也能隐藏无障碍树中的内容**。

**它可以通过 JavaScript 轻松切换**。

**最后，要小心隐藏重要内容。如果信息对理解或使用网站至关重要，那么应当对所有用户可见且可访问**。

**只有当隐藏内容真正提升了用户体验时才会隐藏**。遵循这些最佳实践，您可以确保内容对所有用户保持可访问性，无论他们如何与您的网站互动。

## 二、实践

### 1、Build a Quiz Webpage测验页面

![image-20251221173954545](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251221173954545.png)



![image-20251221174031743](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251221174031743.png)



```HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="styles.css" />
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="description" content="freeCodeCamp Accessibility Quiz practice project" />
    <title>Accessibility Quiz</title>
  </head>
</html>
```

Currently, the img is assuming its default size, which is too large. CSS has a max function which returns the largest of a set of comma-separated values. For example:
目前，IMG 采用了默认大小，但这个尺寸过大了。**CSS 有一个 max 函数，返回逗号分隔值集合中最大的一个**。例如：

```CSS
img {
  width: max(250px, 25vw);
}
```

To increase the page accessibility, the role attribute can be used to indicate the purpose behind an element on the page to assistive technologies. The role attribute is a part of the Web Accessibility Initiative (WAI), and accepts preset values.
**为了提高页面的可访问性，可以使用角色role属性来指示页面中某个元素对辅助技术的用途**。

 角色属性是网络无障碍倡议 （WAI）的一部分，接受预设值。

```CSS
<form method="post" action="https://freecodecamp.org/practice-project/accessibility-quiz">action 决定"送到哪"，method 决定"怎么送"。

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

Within the address element, add the following:
在地址元素中，添加以下内容：

```html
freeCodeCamp<br />
San Francisco<br />
California<br />
USA
```

The br tags will allow each part of the address to be on its own line and are useful for presenting address elements properly.
br 标签允许地址的每个部分单独显示，有助于正确展示地址元素。

The @media at-rule has a media feature called prefers-reduced-motion to set CSS based on the user's animation preferences. It can take one of the following values:
@media at-rule 有一个名为 prefers-reduced-motion 的媒体功能，可以根据用户的动画偏好设置 CSS。它可以取以下数值之一：

- reduce
- no-preference

```css
@media (feature: value) {
  selector {
    styles
  }
}
```

You will learn more about this feature in a future lesson. For now, wrap the style rule that sets scroll-behavior: smooth within a @media at-rule with the media feature prefers-reduced-motion having no-preference set as the value.
你将在未来的课程中学到更多关于这个功能的内容。目前，将设置滚动行为：平滑的样式规则包裹在 @media 的 at-rule 内，而媒体功能偏好减少**运动的值prefers-reduced-motion**则设置为**无偏好no-preference** 。

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="freeCodeCamp Accessibility Quiz practice project" />
    <title>Accessibility Quiz</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header>
      <img id="logo" alt="freeCodeCamp" src="https://cdn.freecodecamp.org/platform/universal/fcc_primary.svg">
      <h1>HTML/CSS Quiz</h1>
      <nav>
        <ul>
          <li><a href="#student-info">INFO</a></li>
          <li><a href="#html-questions">HTML</a></li>
          <li><a href="#css-questions">CSS</a></li>
        </ul>
      </nav>
    </header>
    <main>
      <form method="post" action="https://freecodecamp.org/practice-project/accessibility-quiz">
        <section role="region" aria-labelledby="student-info">
          <h2 id="student-info">Student Info</h2>
          <div class="info">
            <label for="student-name">Name:</label>
            <input type="text" name="student-name" id="student-name" />
          </div>
          <div class="info">
            <label for="student-email">Email:</label>
            <input type="email" name="student-email" id="student-email" />
          </div>
          <div class="info">
            <label for="birth-date">Date of Birth:</label>
            <input type="date" name="birth-date" id="birth-date" />
          </div>
        </section>
        <section role="region" aria-labelledby="html-questions">
          <h2 id="html-questions">HTML</h2>
          <div class="question-block">
            <h3><span class="sr-only">Question</span>1</h3>
            <fieldset class="question" name="html-question-one">
              <legend>
                The legend element represents a caption for the content of its
                parent fieldset element
              </legend>
              <ul class="answers-list">
                <li>
                  <label for="q1-a1">
                    <input type="radio" id="q1-a1" name="q1" value="true" />
                    True
                  </label>
                </li>
                <li>
                  <label for="q1-a2">
                    <input type="radio" id="q1-a2" name="q1" value="false" />
                    False
                  </label>
                </li>
              </ul>
            </fieldset>
          </div>
          <div class="question-block">
            <h3><span class="sr-only">Question</span>2</h3>
            <fieldset class="question" name="html-question-two">
              <legend>
                A label element nesting an input element is required to have a
                for attribute with the same value as the input's id
              </legend>
              <ul class="answers-list">
                <li>
                  <label for="q2-a1">
                    <input type="radio" id="q2-a1" name="q2" value="true" />
                    True
                  </label>
                </li>
                <li>
                  <label for="q2-a2">
                    <input type="radio" id="q2-a2" name="q2" value="false" />
                    False
                  </label>
                </li>
              </ul>
            </fieldset>
          </div>
        </section>
        <section role="region" aria-labelledby="css-questions">
          <h2 id="css-questions">CSS</h2>
          <div class="formrow">
            <div class="question-block">
              <label for="selector">Can the CSS margin property accept negative values?</label>
            </div>
            <div class="answer">
              <select name="selector" id="selector" required>
                <option value="">Select an option</option>
                <option value="yes">Yes</option>
                <option value="no">No</option>
              </select>
            </div>
            <div class="question-block">
              <label for="css-textarea">Do you have any questions:</label>
            </div>
            <div class="answer">
              <textarea id="css-textarea" name="css-questions" rows="5" cols="24"></textarea>
            </div>
          </div>
        </section>
        <button type="submit">Send</button>
      </form>
    </main>
    <footer>
      <address>
        <a href="https://freecodecamp.org">freeCodeCamp</a><br />
        San Francisco<br />
        California<br />
        USA
      </address>
    </footer>
  </body>
</html>

```



#### （2）CSS

```CSS

@media(prefers-reduced-motion:no-preference){
  * {
     scroll-behavior: smooth;
  }
}
  


body {
  background: #f5f6f7;
  color: #1b1b32;
  font-family: Helvetica;
  margin: 0;
}

header {
  width: 100%;
  height: 50px;
  background-color: #1b1b32;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

#logo {
  width: max(10rem, 18vw);
  background-color: #0a0a23;
  aspect-ratio: 35 / 4;
  padding: 0.4rem;
}

h1 {
  color: #f1be32;
  font-size: min(5vw, 1.2em);
  text-align: center;
}

nav {
  width: 50%;
  max-width: 300px;
  height: 50px;
}

nav > ul {
  display: flex;
  justify-content: space-evenly;
  flex-wrap: wrap;
  align-items: center;
  padding-inline-start: 0;
  margin-block: 0;
  height: 100%;
}

nav > ul > li {
  color: #dfdfe2;
  margin: 0 0.2rem;
  padding: 0.2rem;
  display: block;
}

nav > ul > li:hover {
  background-color: #dfdfe2;
  color: #1b1b32;
  cursor: pointer;
}

li > a {
  color: inherit;
  text-decoration: none;
}

main {
  padding-top: 50px;
}

section {
  width: 80%;
  margin: 0 auto 10px auto;
  max-width: 600px;
}

h1,
h2 {
  font-family: Verdana, Tahoma;
}

h2 {
  border-bottom: 4px solid #dfdfe2;
  margin-top: 0px;
  padding-top: 60px;
}

.info {
  padding: 10px 0 0 5px;
}

.formrow {
  margin-top: 30px;
  padding: 0px 15px;
}

input {
  font-size: 1rem;
}

.info label, .info input {
  display: inline-block;
}

.info input {
  width: 50%;
  text-align: left;
}

.info label {
  width: 10%;
  min-width: 55px;
  text-align: right;
}

.question-block {
  text-align: left;
  display: block;
  width: 100%;
  margin-top: 20px;
  padding-top: 5px;
}

h3 {
  margin-top: 5px;
  padding-left: 15px;
  font-size: 1.375rem;
}

h3::before {
  content: "Question #";
}

.question {
  border: none;
  padding-bottom: 0;
}

.answers-list {
  list-style: none;
  padding: 0;
}

button {
  display: block;
  margin: 40px auto;
  width: 40%;
  padding: 15px;
  font-size: 1.438rem;
  background: #d0d0d5;
  border: 3px solid #3b3b4f;
}

footer {
  background-color: #2a2a40;
  display: flex;
  justify-content: center;
}

footer,
footer a {
  color: #dfdfe2;
}

address {
  text-align: center;
  padding: 0.3em;
}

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

### 2、Build a Tribute Page 建立致敬页面



#### （1）HTML

```

```



#### （2）CSS

```

```

