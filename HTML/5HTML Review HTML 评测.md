# 5HTML Review HTML 评测

Review the concepts below to prepare for the upcoming prep exam.
请复习以下概念，为即将到来的备考做准备。

## 一、HTML Basics HTML 基础知识

- **Role of HTML**: HTML (Hypertext Markup Language) is the foundation of web structure, defining the elements of a webpage.
  **HTML 的作用** ：HTML（超文本标记语言）是网页结构的基础，定义了网页的各个元素。
- **HTML Elements**: Used to represent content on the page. Most of them are made by an opening and a closing tag (e.g., `<h1></h1>`, `<p></p>`).
  **HTML 元素** ：用于表示页面内容。大多数通过开口和闭合标签构成（例如，`<h1></h1>`，`<p></p>`）。
- **HTML Structure**: HTML consists of a `head` and `body`, where metadata, styles, and content are structured.
  **HTML 结构** ：HTML 由`一个头`部和`正文`组成，其中结构化元数据、样式和内容。
- **Common HTML Elements**: Headings (`<h1>` - `<h6>`), paragraphs (`<p>`), and div containers (`<div>`).
  **常见的 HTML 元素** ：标题（`<h1>` - `<h6>`）、段落（`<p>`）和 div 容器（`<div>`）。
- **`div` elements**: The `div` element is a generic HTML element that does not hold any semantic meaning. It is used as a generic container to hold other HTML elements.
  **`div` 元素** ：`div` 元素是一个通用的 HTML 元素，没有任何语义意义。它被用作通用容器，用于存储其他 HTML 元素。
- **Void Elements**: Do not have a closing tag (e.g., `<img>`).
  **虚空元素** ：没有关闭标签（例如，`<img>`）。
- **Attributes**: Adding metadata and behavior to elements.
  **属性** ：向元素添加元数据和行为。

## 二、Identifiers and Grouping 标识符与分组

- **IDs**: Unique element identifiers.
  **ID：** 唯一元素标识符。
- **Classes**: Grouping elements for styling and behavior.
  **类** ：用于样式和行为的元素分组。

## 三、Special Characters and Linking 特殊角色与链接

- **HTML entities**: Using special characters like `&` and `<`.
  **HTML 实体** ：使用特殊字符如 `&` 和 `<`。
- **`link` element**: Linking to external stylesheets.
  **`链接`元素** ：链接到外部样式表。
- **`script` element**: Embedding external JavaScript files.
  **`脚本`元素** ：嵌入外部 JavaScript 文件。

## 四、Boilerplate and Encoding 样板与编码

- **HTML boilerplate**: Basic structure of a webpage, which includes the `DOCTYPE`, `html`, `head`, and `body` elements. It should be used as the starting point for an HTML document.
  **HTML 样板** ：网页的基本结构，包括 `DOCTYPE`、`html`、` 头部`和`正文`元素。它应该作为 HTML 文档的起点。
- **UTF-8 character encoding**: Ensuring universal character display.
  **UTF-8 字符编码** ：确保字符显示的通用性。

## 五、SEO and Social Sharing SEO 与社交分享

- **Meta tags (`description`)**: Providing a short description for the web page and impacting SEO.
  **元标签（` 描述 `）：** 提供网页简短描述并影响 SEO。
- **Open Graph tags**: Enhancing social media sharing.
  **Open Graph 标签** ：增强社交媒体分享。

## 六、Media Elements and Optimization 媒体元素与优化

- **Replaced elements**: Embedded content (e.g., images, iframes).
  **被替换的元素** ：嵌入内容（例如，图片、iframes）。
- **Optimizing media**: Techniques to improve media performance.
  **优化媒体** ：提升媒体表现的技巧。
- **Image formats and licenses**: Understanding usage rights and types.
  **图片格式与许可** ：理解使用权和类型。
- **SVGs**: Scalable vector graphics for sharp visuals.
  **SVG**：可扩展矢量图形，带来锐利视觉效果。

## 七、Multimedia Integration 多媒体集成

- **HTML audio and video elements**: Embedding multimedia.
  **HTML 音频和视频元素** ：嵌入多媒体。
- **Embedding with `<iframe>`**: Integrating external video content.
  **用 `<iframe>` 嵌入** ：集成外部视频内容。

## 八、Paths and Link Behavior 路径与链接行为

- **Target attribute types**: Controlling link behavior.
  **目标属性类型** ：控制链接行为。
- **Absolute vs. relative paths**: Navigating directories.
  **绝对路径与相对路径** ：目录导航。
- **Path syntax**: Understanding `/`, `./`, `../` for file navigation.
  **路径语法** ：理解 `/`， `./`， `../` 用于文件导航。
- **Link states**: Managing different link interactions (hover, active).
  **链接状态** ：管理不同的链接交互（悬停，激活）。
- **Internal links**: Linking to another section of the page by using `href="#id"` on an `a` element and giving the destination element the same `id`.
  **内部链接** ：通过在 `a` 元素上使用 `href=“#id”`，并赋予目标元素相同的 `ID`，链接到页面的另一个部分。

## 九、Importance of Semantic HTML 语义 HTML 的重要性

- **Structural hierarchy for heading elements**: It is important to use the correct heading element to maintain the structural hierarchy of the content. The `h1` element is the highest level of heading and the `h6` element is the lowest level of heading.
  **标题元素的结构层级** ：使用正确的标题元素以维持内容的结构层级非常重要。`h1` 元素是标题的最高层级，`h6` 元素是最低级别的标题。

- **Presentational HTML elements**: Elements that define the appearance of content. Ex. the deprecated `center`, `big`, and `font` elements.
  **展示性 HTML 元素** ：定义内容外观的元素。例如，已弃用的`中心`元素、` 大字`体和`字体`元素。

- Semantic HTML elements

  : These elements provide meaning to the structure of the content. Examples include:

  
  语**义 HTML 元素** ：这些元素为内容结构提供了意义。示例包括：

  - `<header>`: Represents introductory content.
    `<header>`：代表入门内容。
  - `<nav>`: Contains navigation links.
    `<nav>`：包含导航链接。
  - `<article>`: Represents self-contained content.
    `<article>`：代表自成一体的内容。
  - `<aside>`: Used for sidebars or related content.
    `<aside>`：用于侧边栏或相关内容。
  - `<section>`: Groups related content within a document.
    `<section>`：文档中相关内容的分组。
  - `<footer>`: Defines the footer for a section or document.
    `<footer>`：定义某个章节或文档的页脚。

## 十、Semantic HTML Elements 语义 HTML 元素

- **Emphasis (`em`) element**: Marks text that has stress emphasis.
  **重音``**元素：标记带有重音重音的文本。
- **Idiomatic Text (`i`) element**: Used for highlighting alternative voice or mood, idiomatic terms from another language, technical terms, and thoughts.
  **习语文本（`i`）元素** ：用于突出替代语态或语气、来自其他语言的习语、专业术语和思想。
- **Strong Importance (`strong`) element**: Marks text that has strong importance.
  **强重要性（` 强 `）元素** ：标记具有强烈重要性的文本。
- **Bring Attention To (`b`) element**: Used to bring attention to text that is not important for the meaning of the content.
  **引起注意 （`b`） 元素** ：用于引起对内容意义不重要的文本。
- **Description List (`dl`) element**: Used to represent a list of term-description groupings.
  **描述列表（`dl`）元素** ：用于表示术语描述分组的列表。
- **Description Term (`dt`) element**: Used to represent the term being defined.
  **描述术语（`dt`）元素** ：用于表示被定义的术语。
- **Description Details (`dd`) element**: Used to represent the description of the term.
  **描述详情（`dd`）元素** ：用于表示术语的描述。
- **Block Quotation (`blockquote`) element**: Used to represent a section that is quoted from another source.
  **块引文（` 块引`文）元素** ：用于表示引用自其他来源的段落。
- **Inline Quotation (`q`) element**: Used to represent a short inline quotation.
  **内联引号（`q`）元素** ：用于表示短的内联引号。
- **Abbreviation (`abbr`) element**: Used to represent an abbreviation or acronym.
  **缩写（`abbr`）元素** ：用于表示缩写或缩略词。
- **Contact Address (`address`) element**: Used to represent the contact information.
  **联系地址（` 地址 `）元素** ：用于表示联系信息。
- **(Date) Time (`time`) element**: Used to represent a date and/or time.
  **（日期） 时间（` 时间 `）元素** ：用于表示日期和/或时间。
- **Superscript (`sup`) element**: Used to represent superscript text.
  **上标（`sup`）元素** ：用于表示上标文本。
- **Subscript (`sub`) element**: Used to represent subscript text.
  **下标（`sub`）元素** ：用于表示下标文本。
- **Inline Code (`code`) element**: Used to represent a fragment of computer code.
  **内联代码（` 代码 `）元素** ：用于表示计算机代码的片段。
- **Unarticulated Annotation (`u`) element**: Used to represent a span of inline text which should be rendered in a way that indicates that it has a non-textual annotation.
  **未表达注释（`u`）元素** ：用于表示一段内联文本，应以表示非文本注释的方式表示。
- **Ruby Annotation (`ruby`) element**: Used to represent the text of a ruby annotation.
  **红宝石注释（` 红宝石 `）元素** ：用于表示红宝石注释的文本。
- **Strikethrough (`s`) element**: Used to represent content that is no longer accurate or relevant.
  **删除线元素 ``**：用于表示内容不再准确或相关。

## 十一、HTML Form Elements and Attributes HTML 表单元素与属性

### Forms 形式

- **`form` element**: Used to create an HTML form for user input.
  **`form` 元素** ：用于创建供用户输入的 HTML 表单。

- **`action` attribute**: Defines where to send form data.
  **`action` 属性** ：定义表单数据的发送地点。

- **`method` attribute**: Determines how form data is sent (`GET` or `POST`).
  **`方法`属性** ：决定表单数据的发送方式（`GET` 或 `POST`）。

- Common Input Types

  :

  
  **常见输入类型** ：

  - `text`, `email`, `password`, `radio`, `checkbox`, `number`, `date`.
    `短信 `、` 电子邮件 `、` 密码 `、` 无线电 `、` 复选框 `、` 号码 `、` 日期 `。

- **`action` attribute**: used to specify the URL where the form data should be sent.
  **`action` 属性** ：用于指定表单数据应发送的 URL。

- **`method` attribute**: used to specify the HTTP method to use when sending the form data. The most common methods are `GET` and `POST`.
  **`method` 属性** ：用于指定发送表单数据时使用的 HTTP 方法。最常见的方法是 `GET` 和 `POST`。

```html
<form method="value-goes-here" action="url-goes-here">
  <!-- inputs go inside here -->
</form>
```

- **`input` element**: used to create an input field for user input.
  **`输入`元素** ：用于创建用户输入字段。
- **`type` attribute**: used to specify the type of input field. Ex. `text`, `email`, `number`, `radio`, `checkbox`, etc.
  **`类型`属性** ：用于指定输入字段的类型。例如`短信、`` 电子邮件 `、` 号码 `、` 无线电 `、` 复选框`等。
- **`placeholder` attribute**: used to show a hint to the user to show them what to enter in the input field.
  **`占位符`属性** ：用于向用户展示提示，提示他们在输入字段中输入的内容。
- **`value` attribute**: used to specify the value of the input. If the input has a `button` type, the `value` attribute can be used to set the button text.
  **`value` 属性** ：用于指定输入值。如果输入有`按钮`类型，可以使用 `value` 属性来设置按钮文本。
- **`name` attribute**: used to assign a name to an input field, which serves as the key when form data is submitted. For radio buttons, giving them the same `name` groups them together, so only one option in the group can be selected at a time.
  **`name` 属性** ：用于为输入字段分配名称，作为表单数据提交时的键。对于单选按钮，给它们一个`名字`可以将它们归为一组，这样每次只能选择一个选项。
- **`size` attribute**: used to define the number of characters that should be visible as the user types into the input.
  **`size` 属性** ：用于定义用户输入输入时应可见的字符数。
- **`min` attribute**: can be used with input types such as `number` to specify the minimum value allowed in the input field.
  **`最小`属性** ：可与`数字`等输入类型配合使用，指定输入字段中允许的最小值。
- **`max` attribute**: can be used with input types such as `number` to specify the maximum value allowed in the input field.
  **`max`** 属性：可与输入类型如`数字`配合使用，指定输入字段中允许的最大值。
- **`minlength` attribute**: used to specify the minimum number of characters required in an input field.
  **`minlength` 属性** ：用于指定输入字段中所需的最小字符数。
- **`maxlength` attribute**: used to specify the maximum number of characters allowed in an input field.
  **`maxlength` 属性** ：用于指定输入字段中允许的最大字符数。
- **`required` attribute**: used to specify that an input field must be filled out before submitting the form.
  **`必要`属性** ：用于指定提交表单前必须填写输入字段。
- **`disabled` attribute**: used to specify that an input field should be disabled.
  **`Disabled` 属性** ：用于指定应禁用输入字段。
- **`readonly` attribute**: used to specify that an input field is read-only.
  **`只读`属性** ：用于指定输入字段为只读。

```html
<!-- Text input -->
<input 
  type="text"
  id="name"
  name="name"
  placeholder="e.g. Quincy Larson"
  size="20"
  minlength="5"
  maxlength="30"
  required
/>

<!-- Number input -->
<input 
  type="number"
  id="quantity"
  name="quantity"
  min="2"
  max="10"
  disabled
/>

<!-- Button -->
<input type="button" value="Show Alert" />
```

- **`label` element**: used to create a label for an input field.
  **`label` 元素** ：用于为输入字段创建标签。
- **`for` attribute**: used to specify which input field the label is for.
  **`属性前：`** 用于指定标签所属的输入字段。
- **Implicit form association**: inputs can be associated with labels by wrapping the input field inside the `label` element.
  **隐式形式关联** ：输入可以通过将输入字段包裹在`标签`元素中来关联标签。

```html
<form action="">
  <label>
    Full Name:
    <input type="text" />
  </label>
</form>
```

- **Explicit form association**: inputs can be associated with labels by using the `for` attribute on the `label` element.
  **显式形式关联** ：输入可以通过在`标签`元素中使用 `for` 属性来关联标签。

```html
<form action="">
  <label for="email">Email Address: </label>
  <input type="email" id="email" />
</form>
```

- **`button` element**: used to create a clickable button. A button can also have a `type` attribute, which is used to control the behavior of the button when it is activated. Ex. `submit`, `reset`, `button`.
  **`按钮`元素** ：用于创建可点击按钮。按钮还可以有`类型`属性，用于控制按钮被激活时的行为。例如：` 提交 `、` 重置 `、` 按键 `。

```html
<button type="button">Show Form</button>
<button type="submit">Submit Form</button>
<button type="reset">Reset Form</button>
```

- **`fieldset` element**: used to group related inputs together.
  **`fieldset` element**：用于将相关输入分组。
- **`legend` element**: used to add a caption to describe the group of inputs.
  **`图例`元素** ：用于添加描述输入组的说明。

```html
<!-- Radio group -->
<fieldset>
  <legend>Was this your first time at our hotel?</legend>

  <label for="yes-option">Yes</label>
  <input id="yes-option" type="radio" name="hotel-stay" value="yes" />

  <label for="no-option">No</label>
  <input id="no-option" type="radio" name="hotel-stay" value="no" />
</fieldset>

<!-- Checkbox group -->
<fieldset>
  <legend>
    Why did you choose to stay at our hotel? (Check all that apply)
  </legend>

  <label for="location">Location</label>
  <input type="checkbox" id="location" name="location" value="location" />

  <label for="price">Price</label>
  <input type="checkbox" id="price" name="price" value="price" />
</fieldset>
```

- **Focused state**: this is the state of an input field when it is selected by the user.
  **聚焦状态** ：指用户选择输入字段时的状态。

## Working with HTML Table Elements and Attributes 处理 HTML 表元素和属性

- **Table element**: used to create an HTML table.
  **表元素** ：用于创建 HTML 表。
- **Table Head (`thead`) element**: used to group the header content in an HTML table.
  **表头（`thead`）元素** ：用于将 HTML 表中的头部内容分组。
- **Table Row (`tr`) element**: used to create a row in an HTML table.
  **表格行（`tr`）元素** ：用于在 HTML 表格中创建行。
- **Table Header (`th`) element**: used to create a header cell in an HTML table.
  **表头（`th`）元素** ：用于在 HTML 表中创建头部单元。
- **Table body (`tbody`) element**: used to group the body content in an HTML table.
  **表正文（`tbody`）元素** ：用于将 HTML 表格中的正文内容分组。
- **Table Data Cell (`td`) element**: used to create a data cell in an HTML table.
  **表数据单元格（`td`）元素** ：用于在 HTML 表格中创建数据单元格。
- **Table Foot (`tfoot`) element**: used to group the footer content in an HTML table.
  **表格脚（`tfoot`）元素** ：用于将 HTML 表格中的页脚内容分组。
- **`caption` element**: used to add a title of an HTML table.
  **`说明`元素** ：用于添加 HTML 表格标题。
- **`colspan` attribute**: used to specify the number of columns a table cell should span.
  **`Colspan` 属性** ：用于指定表单元应跨越的列数。

```html
<table>
  <caption>Exam Grades</caption>

  <thead>
    <tr>
      <th>Last Name</th>
      <th>First Name</th>
      <th>Grade</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Davis</td>
      <td>Alex</td>
      <td>54</td>
    </tr>

    <tr>
      <td>Doe</td>
      <td>Samantha</td>
      <td>92</td>
    </tr>

    <tr>
      <td>Rodriguez</td>
      <td>Marcus</td>
      <td>88</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <td colspan="2">Average Grade</td>
      <td>78</td>
    </tr>
  </tfoot>
</table>
```

## HTML Tools HTML 工具

- **HTML validator**: A tool that checks the syntax of HTML code to ensure it is valid.
  **HTML 验证器** ：一个检查 HTML 代码语法以确保其有效性的工具。
- **DOM inspector**: A tool that allows you to inspect and modify the HTML structure of a web page.
  **DOM 检查器** ：一个允许你检查和修改网页 HTML 结构的工具。
- **Devtools**: A set of web developer tools built directly into the browser that helps you debug, profile, and analyze web pages.
  **Devtools**：一套直接内置于浏览器中的网页开发工具，帮助你调试、分析和分析网页。

## Introduction to Accessibility 无障碍介绍

- **Web Content Accessibility Guidelines**: The Web Content Accessibility Guidelines (WCAG) are a set of guidelines for making web content more accessible to people with disabilities. The four principles of WCAG are POUR which stands for Perceivable, Operable, Understandable, and Robust.
  **网页内容无障碍指南** ：网络内容无障碍指南（WCAG）是一套旨在让网络内容对残障人士更易接近的指南。WCAG 的四个原则是 POUR，代表可感知（Perceivable）、可作（Operable）、可理解（Understandable）和鲁健（Rorobust Rostrong）。

## Assistive Technology for Accessibility 辅助技术促进无障碍

- **Screen readers**: Software programs that read the content of a computer screen out loud. They are used by people who are blind or visually impaired to access the web.
  **屏幕阅读器** ：能够大声朗读电脑屏幕内容的软件程序。盲人或视力障碍者通过这些工具访问网络。
- **Large text or braille keyboards**: Used by people with visual impairments to access the web.
  **大文字或盲文键盘** ：视障人士用于访问网络。
- **Screen magnifiers**: Software programs that enlarge the content of a computer screen. They are used by people with low vision to access the web.
  **屏幕放大镜** ：用于放大计算机屏幕内容的软件程序。低视力人士用它们访问网络。
- **Alternative pointing devices**: Used by people with mobility impairments to access the web. This includes devices such as joysticks, trackballs, and touchpads.
  **替代指点设备** ：供行动不便者使用以访问网络。这包括纵杆、轨迹球和触摸板等设备。
- **Voice recognition**: Used by people with mobility impairments to access the web. It allows users to control a computer using their voice.
  **语音识别** ：供行动不便者访问网络。它允许用户用语音控制电脑。

## Accessibility Auditing Tools 无障碍审计工具

- **Common Accessibility Tools**: Google Lighthouse, Wave, IBM Equal Accessibility Checker, and axe DevTools are some of the common accessibility tools used to audit the accessibility of a website.
  **常见的无障碍工具** ：Google Lighthouse、Wave、IBM Equal Accessibility Checker 和 axe DevTools 是用于审计网站无障碍的一些常用无障碍工具。

## Accessibility Best Practices 无障碍最佳实践

- **Proper heading level structure**: You should use proper heading levels to create a logical structure for your content. This helps assistive technologies understand the content of your website.
  **合适的标题层级结构** ：你应使用合适的标题层级来为你的内容创建一个逻辑结构。这有助于辅助技术理解你网站的内容。
- **Accessibility and Tables**: When using tables, you should use the `th` element to define header cells and the `td` element to define data cells. This helps assistive technologies understand the structure of the table.
  **可访问性和表** ：使用表时，你应该用 `th` 元素定义头部单元格，用 `td` 元素定义数据单元格。这有助于辅助技术理解桌子的结构。
- **Importance for inputs to have an associated label**: You should use the `label` element to associate labels with form inputs. This helps assistive technologies understand the purpose of the input.
  **输入必须关联标签的重要性** ：你应该用 `label` 元素来关联标签和表单输入。这有助于辅助技术理解输入的目的。
- **Importance of good `alt` text**: You should use the `alt` attribute to provide a text alternative for images. This helps assistive technologies understand the content of the image.
  **优质`替代`文本的重要性** ：你应该使用 `alt` 属性来为图片提供文本替代。这有助于辅助技术理解图像内容。
- **Importance of good link text**: You should use descriptive link text to help users understand the purpose of the link. This helps assistive technologies understand the purpose of the link.
  **良好链接文本的重要性** ：应使用描述性链接文本，帮助用户理解链接的目的。这有助于辅助技术理解链接的目的。
- **Best practices for making audio and video content accessible**: You should provide captions and transcripts for audio and video content to make it accessible to people with hearing impairments. You should also provide audio descriptions for video content to make it accessible to people with visual impairments.
  **让音频和视频内容无障碍的最佳实践** ：你应为音频和视频内容提供字幕和文字稿，以便听力障碍者也能访问。你还应为视频内容提供音频描述，以便视障人士也能理解。
- **`tabindex` attribute**: Used to make elements focusable and define the relative order in which they should be navigated using the keyboard. It is important to never use the `tabindex` attribute with a value greater than 0. Instead, you should either use a value of 0 or -1.
  **`tabindex` 属性** ：用于使元素可聚焦并定义使用键盘导航的相对顺序。重要的是切勿使用值大于 0 的 `tabindex` 属性。相反，你应该使用 0 或-1 的值。
- **`accesskey` attribute**: Used to define a keyboard shortcut for an element. This can help users with mobility impairments navigate the website more easily.
  **`AccessKey` 属性** ：用于定义元素的快捷键。这有助于行动不便的用户更轻松地浏览网站。

## WAI-ARIA, Roles, and Attributes WAI-ARIA、角色与属性

- **WAI-ARIA**: It stands for Web Accessibility Initiative - Accessible Rich Internet Applications. It is a set of attributes that can be added to HTML elements to improve accessibility. It provides additional information to assistive technologies about the purpose and structure of the content.
  **WAI-ARIA**：它代表 Web Accessibility Initiative——Accessible Rich Internet Applications。它是一组属性，可以添加到 HTML 元素中以提升无障碍性。它为辅助技术提供了关于内容目的和结构的额外信息。
- **ARIA roles**: A set of predefined roles that can be added to HTML elements to define their purpose. This helps assistive technologies understand the content of the website. Examples include `role="tab"`, `role="menu"`, and `role="alert"`.
  **ARIA 角色** ：一组预定义的角色，可以添加到 HTML 元素中以定义其目的。这有助于辅助技术理解网站内容。例如，`role=“tab”`、`role=“menu”` 和 `role=“alert”`。
- **`aria-label` and `aria-labelledby` attributes**: These attributes are used to give an element a programmatic (or accessible) name, which helps assistive technology (such as screen readers) understand the purpose of the element. They are often used when the visual label for an element is an image or symbol rather than text. `aria-label` allows you to define the name directly in the attribute while `aria-labelledby` allows you to reference existing text on the page.
  **`ARIA 标签`和 `ARIA 标签性属性 `**：这些属性用于赋予元素一个程序化（或可访问）名称，帮助辅助技术（如屏幕阅读器）理解元素的用途。当元素的视觉标签是图像或符号而非文本时，通常会使用它们。`ARIA-label` 允许你直接在属性中定义名称，而 `aria-labelledby` 则允许你引用页面上的现有文本。
- **`aria-hidden` attribute**: Used to hide an element from assistive technologies such as screen readers. For example, this can be used to hide decorative images that do not provide any meaningful content.
  **`ARIA-隐藏`属性** ：用于隐藏某一元素，防止屏幕阅读器等辅助技术使用。例如，这可以用来隐藏那些没有任何有意义内容的装饰性图片。
- **`aria-describedby` attribute**: Used to provide additional information about an element by associating it with another element that contains the information. This helps assistive technologies understand the purpose of the element.
  **`ARIA-Describedby` 属性** ：用于通过将某个元素与包含该信息的另一个元素关联来提供关于该元素的额外信息。这有助于辅助技术理解元素的用途。