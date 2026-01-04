# HTML-freecodecamp

HyperText Markup Language

## 一、基础HTML

### （一）理解基本属性HTML Attributes

#### 1、What Role Does HTML Play on the Web? 

HTML stands for HyperText Markup Language. It's the code that defines the structure and content of a webpage. This is your code editor, where you'll write HTML.
HTML 代表超文本标记语言（HyperText Markup Language）。它是定义网页结构和内容的代码。这是你的代码编辑器，你会在这里写 HTML。

HTML 由元素组成。你首先会用到的是 `h1` 元素：



```
<h1>Welcome to freeCodeCamp</h1>
```

Full Stack Curriculum 全栈课程

An `h1` element is the main heading of a webpage and you should only use one per page. `h2` elements represent subheadings. You can have multiple per page and they look like this:
`h1` 元素是网页的主要标题，每页只应该用一个。`h2` 元素代表子标题。你可以在每页设置多个，它们看起来像这样：

```HTML
<h1>Welcome to freeCodeCamp</h1>
<h2>Full Stack Curriculum</h2>
```



When you need to add a paragraph to a webpage, you can use the `p` element like this:
当你需要在网页上添加段落时，你可以像这样使用 `p` 元素：//<p>This is a paragraph element.</p>

```html
<h1>Welcome to freeCodeCamp</h1>
<h2>Full Stack Curriculum</h2>
<p>Learn the skills to become a full stack developer</p>
```



There are six heading elements in HTML: `h1` through `h6`. They're used to show the importance of sections on your webpage, with `h1` being the most important and `h6` the least.
HTML 中有六个标题元素：`h1` 到 `h6`。它们用来展示网页中各个部分的重要性，`h1` 是最重要的，`h6` 是最少的。

```HTML
<h1>Welcome to freeCodeCamp</h1>
<h2>Full Stack Curriculum</h2>
<p>Learn the skills to become a full stack developer</p>
<h3> Introduction to HTML </h3>
```



Notice that each heading looks a little different in the preview. Same with the paragraph.
注意预览中每个标题看起来都有些不同。段落也是一样。

```html
<h1>Welcome to freeCodeCamp</h1>
<h2>Full Stack Curriculum</h2>
<p>Learn the skills to become a full stack developer</p>
<h3>Introduction to HTML</h3>
<p> HTML represents the content and structure of a webpage</p>
```

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251130155605621.png" alt="image-20251130155605621" style="zoom:50%;" />

Finally, JavaScript makes your webpage interactive — it lets you tell the page what to do when someone clicks a button, submits a form, or many other things.
最后，JavaScript 让你的网页变得互动——它让你告诉页面在有人点击按钮、提交表单或做许多其他事情时该做什么。

For the last step of the workshop, add another `h3` and `p` element to the page describing JavaScript.
在工作坊的最后一步，在描述 JavaScript 的页面中添加另一个 `h3` 和 `p` 元素。

First, add an `h3` element with the text:
首先，添加一个带有文本的 `h3` 元素：

```html
<h1>Welcome to freeCodeCamp</h1>
<h2>Full Stack Curriculum</h2>
<p>Learn the skills to become a full stack developer</p>

<h3>Introduction to HTML</h3>
<p>HTML represents the content and structure of a webpage</p>

<h3>Introduction to CSS</h3>
<p>CSS is used to style a webpage</p>

<h3>Introduction to JavaScript</h3>
<p>JavaScript adds interactivity to a webpage</p>
```

What distinguishes an opening tag from a closing tag is the forward slash (`/`) placed immediately after the left angle bracket in a closing tag. Some HTML elements do not have a closing tag. These are known as void elements.
区分开局标签和闭合标签的是闭尾标签中左角括号后紧接的前斜杠（`/`）。有些 HTML 元素没有结尾标签。这些称为虚空元素。

Here is an example of an image element which is a void element:
这里是一个空元素的像元素示例：<img>

Notice that this image element does not have the closing tag and it does not have any content. Void elements cannot have any content and only have a start tag.
注意这个图片元素没有结尾标签，也没有任何内容。虚空元素不能有任何内容，只能有起始标签。

Sometimes you will see void elements that use a `/` before the `>` like this:
有时你会看到虚空元素在 `>` 之前用 `/`，比如这样：<img />

While many code formatters like Prettier, will choose to include the `/` in void elements, the HTML spec states that the presence of the `/` "does not mark the start tag as self-closing but instead is unnecessary and has no effect of any kind".
虽然许多代码格式化器如 Prettier，会选择在空洞元素中包含 `/`，但 HTML 规范指出，/ 的`存在“并`不会将 start 标签标记为自闭，而是非必要且无任何影响”。

In real world development, you will see both forms so it is important to be familiar with both.
在现实世界的发展中，你会看到这两种形式，所以熟悉它们非常重要。

If you wanted to display an image, you will need to include a couple of attributes inside your image element. An attribute is a special value used to adjust the behavior for an HTML element.
如果你想展示一张图片，你需要在图片元素中包含几个属性。属性是一个特殊值，用于调整 HTML 元素的行为。

Here is an example of an image element with a `src` attribute. Update the value of the `src` attribute to `"https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"` and you will see the image change to two cats peacefully sleeping.
这里是一个带有 `src` 属性的图像元素示例。将 `src` 属性的值更新为 ， `"https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"` 你会看到图片变成两只猫安静地睡觉。

```html
<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg" />
<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" />
```

![image-20251130161126562](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251130161126562.png)

The `src` attribute is used to specify the location for that image. For image elements, it's good practice to include another attribute called the `alt` attribute. The `alt` attribute is used to provide short, descriptive text for the images.
**`src` 属性用于指定该图像的位置。对于图片元素，最好包含另一个属性，称为 `alt` 属性。`alt` 属性用于为图片提供简短的描述性文本。**

Here's an example of an image element with the `src` and `alt` attributes. Try breaking the image by updating the `src` value to `"https://.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"`. You will see the image disappear and only the `alt` text show.
这里有一个带有 `src` 和 `alt` 属性的图像元素示例。试着通过更新 `src` 值来 `"https://.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"` 破坏图像。你会看到图片消失，只显示`替代`文本。

```html
<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch." />
<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats被破坏.jpg" alt="Two tabby kittens sleeping together on a couch." />
```

![image-20251130161404764](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251130161404764.png)

So, you might be wondering if HTML by itself is enough to build a website. Well, the answer is: it depends. If you're building a small practice project that only displays text and images, HTML alone might be sufficient. However, if you're creating a modern professional website, you will need to have HTML, CSS, and JavaScript.
**所以，你可能会想，仅靠 HTML 是否足以构建一个网站。答案是：这要看情况。如果你做的是一个只显示文本和图片的小型练习项目，单靠 HTML 可能就足够了。然而，如果你要创建一个现代专业网站，你需要具备 HTML、CSS 和 JavaScript。**

**HTML is for the content and structure. CSS is for styling. JavaScript is for adding interactivity to your web pages. A good analogy for this is to compare HTML, CSS, and JavaScript with a complete building.**
**HTML 是内容和结构的。CSS 是用来做样式的。JavaScript 是用来为你的网页添加交互性。一个很好的类比是将 HTML、CSS 和 JavaScript 与一个完整的建筑进行比较。**

**HTML represents the blocks, concrete, and irons that make up the walls. It's the foundation that makes the building strong. CSS represents the interior and exterior design that makes the house look beautiful. JavaScript represents the electrical and water system that ensures uninterrupted access to water and electricity.**
**HTML 表示构成墙体的方块、混凝土和铁块。正是地基让建筑坚固。CSS 代表了让房屋看起来美丽的内外设计。JavaScript 代表确保水电畅通的电力和供水系统。**

#### 2、What Are Attributes, and How Do They Work?

n attribute is a value placed inside the opening tag of an HTML element. Attributes provide additional information about the element or specify how the element should behave. Here is the basic syntax for an attribute:
属性是放置在 HTML 元素开头标签内的一个值。属性提供关于元素的额外信息，或指定元素应如何行为。以下是属性的基本语法：

```html
<element attribute="value"></element>
```

The attribute name is followed by an equal sign (`=`) and a value in quotes. The value can be a string or a number, depending on the attribute.
属性名称后跟一个等号（`=`）和引号中的值。该值可以是字符串或数字，具体取决于属性。

This first example uses the `href` and `target` attributes. The `href` attribute specifies the URL of a link and the `target` attribute specifies where to open the link.
第一个例子使用`了 href` **（规定链接指向的页面的 URL）**和 `target` 属性。`href` 属性指定链接的 URL，` target`属性指定链接的打开位置。

Enable the interactive editor and change the `href="https://www.freecodecamp.org/news/"` to `href="https://www.freecodecamp.org"`. Now when you click on the link in the interactive editor, you will see the freeCodeCamp homepage in a new browser tab.
启用交互式编辑器并更改 `href="https://www.freecodecamp.org/news/"` 。 `href="https://www.freecodecamp.org"` 现在，当你点击交互式编辑器中的链接时，你会在一个新的浏览器标签页中看到 freeCodeCamp 主页。

```html
<a href="https://www.freecodecamp.org" target="_blank">Visit freeCodeCamp</a>
<a href="https://www.freecodecamp.org/news/" target="_blank">Visit freeCodeCamp</a>这里会生成不同的链接进入不同的页面
```

Without the `href` attribute, the link would not work because there would be no destination URL. So you must include this `href` attribute to make the link functional. The `target="_blank"` enables the link to open in a new browser tab. You will learn more about the `target` attribute in future lessons.
没有 `href` 属性，链接无法使用，因为没有目标 **URL（统一资源定位符（Uniform Resource Locator））**。所以你必须包含这个 `href` 属性，才能让链接正常使用。**`target=“_blank”使`该链接能够在新的浏览器标签页中打开。**你将在未来的课程中学到更多关于`目标`属性的信息。

Other common attributes are the `src`, and `alt`, or alternative, attribute - which is used to specify the source of an image and provide alternative descriptive text for the image, respectively.
其他常见属性包括 `src`**（source 指向外部资源的位置）** 和 `alt`（替代属性），分别用于指定图片来源并提供图片的替代描述文本。

Similar to the `href` attribute, the `src` attribute is required because it specifies the image file to be displayed. The `alt` attribute is not required, but it is recommended for accessibility purposes. Accessibility means making sure that everyone, including those with disabilities, can use and understand things like websites, apps, and physical spaces. You will learn more about accessibility in the upcoming lessons.
与 `href` 属性类似，**`src` 属性是必需的，因为它指定了要显示的图像文件。alt`` 属性不是必须的，但出于无障碍考虑推荐。无障碍意味着确保每个人，包括残障人士，都能使用和理解网站、应用程序和实体空间等内容。**你将在接下来的课程中学到更多关于无障碍的内容。

Some attributes are a little unique with their syntax like the `checked` attribute.
有些属性在语法上有点独特，比如`被检查`属性。

In the following example, we have an `input` element with the `type` attribute set to `checkbox`. Inputs are used to collect data from users, and the `type` attribute specifies the type of input. In this case, this input is a checkbox. You will learn more about how inputs work in the upcoming lessons.
在下面的例子中，我们有一个`输入元素，`` 类型属性设置为``复选框 `。输入用于收集用户数据，` 类型`属性指定输入类型。在这种情况下，这个输入是一个复选框。你将在接下来的课程中学到更多关于输入工作原理的知识。

```html
<input type="checkbox"  /> 未勾选
<input type="checkbox" checked />勾选 有checked 
```

There are several common boolean attributes you will encounter in HTML, such as **`disabled`, `readonly`, and `required`.** These attributes are used to specify the state of an element, such as whether it is disabled, read-only, or required.
HTML 中常见的布尔属性有几种，**如`禁用 `、` 可读`和`必需 `。**这些属性用于指定元素的状态，例如它是禁用的、只读的还是必需的。

```html
<input type="text" disabled> 文本框被禁用
<input type="text" > 文本框可以输入
```

HTML has many attributes that can be used to customize the behavior and appearance of elements on a webpage. Understanding how to use attributes is essential for creating interactive and accessible web content. Over the next few lessons, you will learn about more HTML attributes and how to use them effectively in your web development projects.
HTML 拥有许多属性，可用于自定义网页上元素的行为和外观。了解如何使用属性对于创建互动性和可访问的网页内容至关重要。接下来的几节课中，你将学习更多 HTML 属性以及如何在网页开发项目中有效使用它们。

![image-20251130165139819](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251130165139819.png)

### （二）理解HTML样板 HTML Boilerplate

#### 1、What Is the Role of the Link Element in HTML, and How Can It Be Used to Link to External Stylesheets? 

**链接元素在 HTML 中的作用是什么？它如何用来链接到外部样式表？**

The `link` element is used to link to external resources like stylesheets and site icons. Here is the basic syntax for using the `link` element for an external CSS file:
**`link`元素用于链接到外部资源，如样式表和网站图标。**以下是使用`外部 ` CSS 文件链接元素的基本语法：

```html
<link rel="stylesheet" href="./styles.css" />
```

The `rel` attribute is used to specify the relationship between the linked resource and the HTML document. In this situation, we need to specify that this linked resource is a `stylesheet`.
**`rel` 属性用于指定链接资源与 HTML 文档之间的关系。**在这种情况下，我们需要指定这个链接资源是一个`stylesheet `。

It is considered best practice to separate your HTML and CSS in different files. Developers will use the `link` element for their external CSS file instead of writing everything in the HTML document.
最佳实践是将 HTML 和 CSS 分开在不同的文件中。开发者会将`link元素用于`外部 CSS 文件，而不是在 HTML 文档中写入所有内容。

The `href` attribute is used to specify the location of the URL for the external resource.
**`href` 属性用于指定外部资源 URL 的位置。**

The `dot` followed by a forward slash in the example tells the computer to look in the current folder, or directory, for the `styles.css` file.
示例中的`点`后加斜杠指示**计算机在当前文件夹或目录中查找 `styles.css` 文件。**

The `link` element should be placed inside the `head` element as seen in the following example:
`link`元素应放置在`头`部元素内部，如下示例所示：

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Examples of the link element</title>
  <link rel="stylesheet" href="./styles.css" />
</head>
```

Often times you will see multiple `link` elements inside a professional codebase that link to different stylesheets, fonts, and icons. Here is an example of using the `link` element to link to an external Google Font called *Playwright Cuba*:
你经常会在专业代码库中看到多个`link`元素，链接到不同的样式表、字体和图标。这里是一个使用`link`元素链接到外部 Google 字体 *Playwright Cuba* 的示例：

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Playwrite+CU:wght@100..400&display=swap"
  rel="stylesheet"
/>
```

Google Fonts are a set of free and open source custom fonts that you can use inside any project. You can choose which fonts you would like to use and Google will provide you with the necessary HTML and CSS code. In this example, the `preconnect` value for the `rel` attribute tells the browser to create an early connection to the value specified in the `href` attribute. This is done to speed up loading times for these external resources.
Google 字体是一套免费且开源的自定义字体，你可以在任何项目中使用。你可以选择想使用的字体，谷歌会为你提供必要的 HTML 和 CSS 代码。在这个例子中，`rel` 属性的`预连接`值preconnect告诉浏览器创建与 `href` 属性中指定的值的早期连接。这样做是为了加快这些外部资源的加载速度。

Another common use case for the `link` element is to link to icons. Here is an example of linking to a favicon:
link`元素的另一个常见用例是链接到图标。这里有一个链接到 favicon 的示例：

```html
<link rel="icon" href="favicon.ico" />
```

A favicon, which is short for favorite icon, is a small icon typically displayed in the browser tab next to the site title. A lot of websites will use a favicon to display their brand icon.
favicon（favorione）是 favorinicon 的缩写，通常显示在网站标题旁的浏览器标签页中。很多网站会用收藏夹来展示他们的品牌图标。

#### 2、What Is an HTML Boilerplate, and Why Is It Important?

**什么是 HTML 样板，为什么重要？**

What is the HTML boilerplate, you ask? It's like a ready-made template for your webpages. Think of it as the foundation of a house. A boilerplate includes the basic structure and essential elements every HTML document needs. It saves you time and helps ensure your pages are set up properly. Here is an example:
**你问什么是 HTML 样板？它就像你网页的现成模板。**可以把它看作是房屋的基础。样板包含每个 HTML 文档的基本结构和基本元素。它节省时间，帮助确保页面正确设置。这里有一个例子：

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
       name="viewport"
       content="width=device-width, initial-scale=1.0" />
    <title>freeCodeCamp</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
  </body>
</html>
```

Let's break down the key parts of this boilerplate. First, there is the `DOCTYPE` declaration:
让我们拆解这个模板的关键部分。首先，是 `DOCTYPE` 声明：

```html
<!DOCTYPE html>
```

It tells browsers which version of HTML you're using. Next, comes the `html` tag:
它会告诉浏览器你使用的是哪个版本的 HTML。接下来是 `html` 标签：

```html
<!DOCTYPE html>
<html lang="en">
  <!--All other elements go inside here-->
</html>
```

This wraps around all your content, and can specify the language of your page. Inside the `html` tag, you'll find two main sections - a `head`, and a `body`:
html**它包裹了你所有的内容，并可以指定页面的语言。**在 `html` 标签内，你会发现两个主要部分——` head`和`body `：

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!--Important metadata goes here-->
  </head>
  <body>
    <!--Headings, paragraphs, images, etc. go inside here-->
  </body>
</html>
```

The `head` section contains important behind-the-scenes information:
**head包含重要的幕后信息：**

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Document Title Goes Here</title>
  <link rel="stylesheet" href="./styles.css" />
</head>
```

Your site's metadata, contained in `meta` elements, has details about things like character encoding, and how websites like Twitter should preview your page's link. Your site's title, found in the `title` element, determines the text that appears in the browser tab or window. Finally, you'll typically link your page's external stylesheets in the `head` section using `link` elements.
**你网站的元数据包含在`meta`元素中，包含字符编码等细节**，以及像 Twitter 这样的网站如何预览你页面的链接。你网站的标题title（标题元素中）决定了浏览器标签页或窗口中出现的文本。`` 最后，你通常会在`head`部分使用`link`元素链接页面的外部样式表。

The `body` section is where all your content goes:
`正文`部分是你所有内容的存放点：

```html
<body>
  <h1>I am a main title</h1>
  <p>Example paragraph text</p>
</body>
```

Now, why is a boilerplate important? It ensures your pages are structured correctly and work well across different browsers. Using a boilerplate helps you avoid common mistakes and follow best practices. It's a great starting point for any web project. Remember, you can customize your own boilerplate to fit your needs. As you gain experience, you might add your own preferred elements or `meta` tags. As you continue to improve your personal boilerplate, you'll find that it saves you time when starting new projects.
那么，**为什么样板很重要？它确保你的页面结构正确，并且在不同浏览器上都能正常使用。**使用样板可以帮助你**避免常见错误，遵循最佳实践。**它是任何网页项目的绝佳起点。记住，你可以根据自己的需求定制样板。**随着经验的积累，你可能会添加自己喜欢的元素或`元`标签。随着你不断完善个人样板，你会发现它能帮你节省新项目的时间。**

Next time you start a new HTML file, consider using a boilerplate. It will definitely give you a solid foundation to build on.
下次你开始新建 HTML 文件时，考虑使用样板模板。这肯定会为你打下坚实的基础。

#### 3、What Is UTF-8 Character Encoding, and Why Is It Needed?

**什么是 UTF-8 字符编码，为什么需要它？**

UTF-8, or UCS Transformation Format 8, is a standardized character encoding widely used on the web. Character encoding is the method computers use to store characters as data. Essentially, all text on a web page is a sequence of characters stored as one or more bytes. In computing, a byte is a unit of data consisting of 8 bits, or binary digits. UTF-8 supports every character in the Unicode character set - and this includes characters and symbols from all writing systems, languages, and technical symbols. Here is an example of using the `meta` element with the `charset` attribute to set the character encoding to `UTF-8`:
UTF-8，或称 UCS 转换格式 8，**是一种在网络上广泛使用的标准化字符编码。**字符编码是计算机用来将字符存储为数据的方法。本质上，网页上的所有文本都是一串以一个或多个字节存储的字符序列。在计算机领域，字节是一种由 8 位或二进制数字组成的数据单位。UTF-8 支持 Unicode 字符集中的每一个字符——这包括所有书写系统、语言和技术符号的字符和符号。这里是一个使用带有`charset`属性的`meta`元素将字符编码设置为 `UTF-8` 的示例：

```html
<meta charset="UTF-8" />
```

By setting the character encoding to UTF-8, it will ensure that the accented `"e"` character (`é`) is displayed correctly on the page. Here is an extended code example of using the UTF-8 character encoding:
通过将字符编码设置为 UTF-8，可以确保带重音的 `“e”` 字符（`é`）在页面上正确显示。以下是使用 UTF-8 字符编码的扩展代码示例：

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Examples of the UTF-8 encoding</title>
  </head>
  <body>
    <p>Café</p>
  </body>
</html>
```

For each new project you create, you should include this `meta` element with the `charset` attribute set to `UTF-8`.
对于你创建的每个新项目，你都应该包含这个`meta元素，` 字符`集`属性设置为 `UTF-8`。

### （三）※Build a Cat Photo App※

Commenting allows you to leave messages without affecting the browser display. It also allows you to make code inactive. A comment in HTML starts with `<!--`, contains any number of lines of text, and ends with `-->`.

评论功能允许你在不影响浏览器显示的情况下留言。它还允许你让代码处于非活跃状态。HTML 中的注释以 `<--` 开头，包含任意行文本，结尾为 `-->`。注释功能

```html
<!-- TODO: Remove h1 --> <!--TODO: sagasda-->
```

HTML5 has some elements that identify different content areas. These elements make your HTML easier to read and help with Search Engine Optimization (SEO) and accessibility.
HTML5 有一些元素可以识别不同的内容领域。这些元素使 HTML 更易阅读，有助于搜索引擎优化（SEO）和无障碍性。

The `main` element is used to represent the main content of the body of an HTML document. Content inside the `main` element should be unique to the document and should not be repeated in other parts of the document.
`main`元素用于表示 HTML 文档正文的主要内容。` main`元素内的内容应为文档独有，不应在文档其他部分重复。

```html
<main>
  <h1>Most important content of the document</h1>
  <p>Some more important content...</p>
</main>
```

Identify the main section of this page by adding a `<main>` opening tag before the `h1` element, and a `</main>` closing tag after the `p` element.
通过在 `h1` 元素前添加 `<main>` 开局标签，在 `p` 元素后添加 `</main>` 闭门标签来识别本页的主板块。

In the previous step, you put the `h1`, `h2`, comment, and `p` elements inside the `main` element. This is called *nesting*. Nested elements should be placed two spaces further to the right of the element they are nested in. This spacing is called indentation and it is used to make HTML easier to read.
在前一步，你把 `h1`、`h2`、comment 和 `p` 元素放进`主`元素里。这被称为***筑巢*** 。**嵌套元素应放置在其嵌套元素右侧两个位置。这种间距称为缩进，用于使 HTML 更易阅读。**

Here is an example of nesting and indentation:
这里有一个嵌套和凹陷的例子：

```html
<main>
  <h1>Most important content of the document</h1>
  <p>Some more important content...</p>
</main>
```

You can add images to your website by using the `img` element. `img` elements have an opening tag without a closing tag. An element without a closing tag is known as a void element.
你可以用 `img` 元素为你的网站添加图片。`IMG` 元素有一个开头标签，但没有关闭标签。没有闭合标签的元素称为空元素*void element* 。

Add an `img` element below the `p` element. At this point, no image will show up in the browser.
在 `p` 元素下方添加`一个 img` 元素。此时，浏览器中不会显示任何图片。<>img

HTML attributes are special words used inside the opening tag of an element to control the element's behavior. The `src` attribute in an `img` element specifies the image's URL (where the image is located).
HTML 属性是元素开头标签内用于控制该元素行为的特殊词汇。`img` 元素中的 `src` 属性指定图片的 URL（图片所在位置）。

Here is an example of an `img` element with a `src` attribute pointing to the freeCodeCamp logo:
这里有一个带有 `src` 属性的 `img` 元素，指向 freeCodeCamp 标志的例子：

```html
<img src="https://cdn.freecodecamp.org/platform/universal/fcc_secondary.svg">
```

All `img` elements should have an `alt` attribute. The `alt` attribute's text is used for screen readers to improve accessibility and is displayed if the image fails to load.
所有 `img` 元素都应该有一个`alt`属性。`alt` 属性的文本用于屏幕阅读器，以提升无障碍性，若图片加载失败，则显示。

Here is an example of an `img` element with an `alt` attribute:
这里是一个带有 `alt` 属性的 `img` 元素示例：

```html
<img src="cat.jpg" alt="A cat">
```

You can link to another page with the anchor (`a`) element.
你可以用锚点（`a`）元素链接到另一个页面。

Here is an example linking to `https://www.freecodecamp.org`:
这里有一个链接到 `https://www.freecodecamp.org` 的示例：

```html
<a href="https://www.freecodecamp.org"></a>
<a href = "https://freecatphotoapp.com"></a>
```

A link's text must be placed between the opening and closing tags of an anchor (`a`) element.
链接的文本必须置于锚点（`a`）元素的开闭标签之间。

Here is an example of a link with the text `click here to go to freeCodeCamp.org`:
这里有一个带有文本 `click here to go to freeCodeCamp.org` 的链接示例：

```html
<a href="https://www.freecodecamp.org">click here to go to freeCodeCamp.org</a>
```

Add the anchor text `cat photos` to the anchor element. This will become the link's text.
把锚文本猫`的照片`添加到锚元素中。这将成为链接的文本。

```html
<a href="https://freecatphotoapp.com"><img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/relaxing-cat.jpg" alt="A cute orange cat lying on its back."></a>
```

![image-20251201030456013](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201030456013.png)

To open links in a new tab, you can use the `target` attribute on the anchor (`a`) element.
要在新标签页中打开链接，你可以使用锚点（`a`）元素上的`目标`属性。

The `target` attribute specifies where to open the linked document. `target="_blank"` opens the linked document in a new tab or window.
`目标`属性指定在哪里打开链接文档。`target=“_blank”` 会在新标签页或窗口中打开链接文档。

Here is the basic syntax for an `a` element with a `target` attribute:
以下是带有`目标`属性`的元素`的基本语法：

```html
<a href="https://www.freecodecamp.org" target="_blank">freeCodeCamp</a>
```

In previous steps, you used an anchor element to turn text into a link. Other types of content can also be turned into a link by wrapping it in anchor tags.
在之前的步骤中，你用锚元素将文本转换成链接。其他类型的内容也可以通过用锚标签包裹成链接。

Here is an example of turning an image into a link:
这里有一个将图片转换为链接的示例：

```html
<a href="example-link">
  <img src="image-link.jpg" alt="A photo of a cat.">
</a>
```

Turn the image into a link by surrounding it with necessary element tags. Use `https://freecatphotoapp.com` as the anchor's `href` attribute value.
通过用必要的元素标签包围图片，将图片变成链接。用 `https://freecatphotoapp.com` 作为锚点的 `href` 属性值。

```html
<p>Everyone loves <a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a> online!</p>
      <p>See more <a target="_blank" 
```

The `section` element is used to define sections in a document, such as chapters, headers, footers, or any other sections of the document. It is a semantic element that helps with SEO and accessibility.
**`section`元素用于定义文档中的章节**，**如章节、页眉、页脚或文档中的任何其他章节。**这是一种语义因素，有助于 SEO 和可访问性。

```html
<section>
  <h2>Section Title</h2>
  <p>Section content...</p>
</section>
```

```html
<html>
  <body>
    <main>
      <h1>CatPhotoApp</h1>
      <section>
        <h2>Cat Photos</h2>
        <p>Everyone loves <a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a> online!</p>
        <p>See more <a target="_blank" href="https://freecatphotoapp.com">cat photos</a> in our gallery.</p>
        <a href="https://freecatphotoapp.com"><img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/relaxing-cat.jpg" alt="A cute orange cat lying on its back."></a>
       	<section>
        
      	</section>
  </body>
</html>
```



要创建无序的项目列表，可以使用 `ul` 元素。

The `li` element is used to create a list item in an ordered or unordered list.
**`li` 元素用于创建有序或无序列表中的列表项。**

Here is an example of list items in an unordered list:
以下是无序列表中列表项的示例：

```html
<ul>
  <li>milk</li>
  <li>cheese</li>
</ul>
```

Within the `ul` element nest three list items to display three things cats love:
在 `ul` 元素中，套出三个清单，展示猫咪喜爱的三样东西：

catnip
laser pointers
lasagna

```html
		<ul>
          <li>catnip</li>
          <li>laser pointers</li>
          <li>lasagna</li>
        </ul>
```

The `figure` element represents self-contained content and will allow you to associate an image with a caption.
`figure`元素代表自成一体的内容，允许你将图片与说明关联起来。

Nest the image you just added within a `figure` element.
把刚添加的图片嵌套在`一个 figure` 元素里。

A figure caption (`figcaption`) element is used to add a caption to describe the image contained within the `figure` element.
图形说明（`figcaption`）元素用于添加描述`图形元素中`图像的说明。

Here is an example of a `figcaption` element with the caption of `A cute cat`:
这里是一个带有“` 可爱猫`咪”标题的`figcaption`图形说明元素示例：

```html
<figure>
  <img src="image.jpg" alt="A description of the image">
  <figcaption>A cute cat</figcaption>
    <figcaption>Cats love lasagna.</figcaption>
</figure>
```

To place emphasis on a specific word or phrase, you can use the `em` element.
为了强调某个特定的词或短语，可以使用 `em` 元素。

Emphasize the word `love` in the `figcaption` element by wrapping it in an emphasis `em` element.
用强调元素来强调“`love`”这个词 ``。

![image-20251201033525080](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201033525080.png)

The code for an ordered list (`ol`) is similar to an unordered list, but list items in an ordered list are numbered when displayed.
有序列表（`ol`）的代码类似于无序列表，但有序列表中的列表项在显示时会编号。

Below the `h3` element, add an ordered list with these three list items:
在 `h3` 元素下方，添加一个包含以下三个列表项的有序列表：

The `strong` element is used to indicate that some text is of strong importance or urgent.
strong元素`用于表示某文本具有重要性或紧急性。

The `footer` element is used to define a footer for a document or section. A footer typically contains information about the author of the document, copyright data, links to terms of use, contact information, and more.
`页脚`元素用于定义文档或章节的页脚。页脚通常包含文档作者信息、版权信息、使用条款链接、联系方式等内容。

After the `main` element, add a `footer` element.
在`主`元素之后，添加`一个页脚`元素。

```html
<footer>
      <p>
        No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a>
      </p>
</footer>
```

Turn the existing `freeCodeCamp.org` text into a link by enclosing it in an anchor (`a`) element. The `href` attribute should be set to `https://www.freecodecamp.org`.
通过用锚点（`a`）元素包裹现有 `freeCodeCamp.org` 文本，将其转化为链接。`href` 属性应该设置为 `https://www.freecodecamp.org`。

**Notice that everything you've added to the page so far is inside the `body` element. All page content elements that should be rendered to the page go inside the `body` element. However, other important information goes inside the `head` element.**
**注意你目前添加到页面的所有内容都在body元素里。所有应该渲染到页面上的内容元素都放在body元素里。然而，其他重要信息则包含在head元素内部。**

**The `head` element is used to contain metadata about the document, such as its title, links to stylesheets, and scripts. Metadata is information about the page that isn't displayed directly on the page.**
**`head` 元素用于包含文档的元数据，如标题、样式表链接和脚本。元数据是指页面上没有直接显示的信息。**

Add a `head` element above the `body` element.
在`身体`元素上方加一个`头`部元素。

The `title` element determines what browsers show in the title bar or tab for the page.
`标题`元素决定浏览器在页面标题栏或标签页中显示哪些内容。

Add a `title` element within the `head` element using the text below:
请使用下方文本在`标题`元素中添加`标题`元素：

**Notice that the entire contents of the page are nested within an `html` element. The `html` element is the root element of an HTML page and wraps all content on the page.**
**注意页面的全部内容都嵌套在`一个 HTML` 元素中。`HTML` 元素是 HTML 页面的根元素，包裹页面上的所有内容。**

**You can also specify the language of your page by adding the `lang` attribute to the `html` element.**
**你也可以通过在 `HTML` 元素中添加 `lang` 属性来指定页面的语言。**

**Add the `lang` attribute with the value `en` to the opening `html` tag to specify that the language of the page is English.**
**在开头`的 html` 标签中添加`带有 en 的 ``lang` 属性，以指定页面的语言为英语。**

<html lang="en">

**All pages should begin with `<!DOCTYPE html>`. This special string is known as a declaration and ensures the browser tries to meet industry-wide specifications.**
**所有页面都应该以 `< 开头！DOCTYPE html>`.这个特殊字符串称为声明 ，确保浏览器尝试满足行业范围内的规范。**

**`<!DOCTYPE html>` tells browsers that the document is an HTML5 document which is the latest version of HTML.**
**`<！DOCTYPE html>` 告诉浏览器该文档是 HTML5 文档，即最新版本的 HTML 版本。**

Add this declaration as the first line of the code.
将这个声明添加为代码的第一行。

```html
<!DOCTYPE html>
```

**Inside the `head` element, nest a `meta` element with a `charset` attribute set to the value of `utf-8`. This tells the browser how to encode characters for the page.**
**在 `head` 元素内部，嵌`套一个meta`元素，charset字符`集`属性设置为 `utf-8`。这会告诉浏览器如何为页面编码字符。**

**Note that the `meta` element is a void element.**
**注意`元元素`是空元素。**

With that last change, you have completed the Cat Photo App workshop. Congratulations!
有了最后的改动，你已经完成了猫咪照片应用的工作坊。祝贺！

#####  ※完整代码※

```html
<!DOCTYPE html>

<html lang="en">
    <head>
    <title>CatPhotoApp</title>
  	</head>
     	<main>
      <h1>CatPhotoApp</h1>
      <section>
        <h2>Cat Photos</h2>
        <p>Everyone loves <a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a> online!</p>
        <p>See more <a target="_blank" href="https://freecatphotoapp.com">cat photos</a> in our gallery.</p>
        <a href="https://freecatphotoapp.com"><img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/relaxing-cat.jpg" alt="A cute orange cat lying on its back."></a>
      </section>
      <section>
        <h2>Cat Lists</h2>
        <h3>Things cats love:</h3>
        <ul> unordered list
          <li>catnip</li>
          <li>laser pointers</li>
          <li>lasagna</li>
        </ul>
        <figure>
          <img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/lasagna.jpg" alt="A slice of lasagna on a plate.">
          <figcaption>Cats <em>love</em> lasagna.</figcaption>  
        </figure>
        <h3>Top 3 things cats hate:</h3>
        <ol>
          <li>flea treatment</li>
          <li>thunder</li>
          <li>other cats</li>
        </ol>
        <figure>
          <img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch.">
          <figcaption>Cats <strong>hate</strong> other cats.</figcaption>  
        </figure>
      </section>
    </main>
    <footer>
      <p>
        No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a>
      </p>
    </footer>
  </body>
</html>
```

##### ※Build a Recipe Page※

```
<!DOCTYPE html>

<html lang = "en">
  <head>
    <title>SECRET RECIPE</title>
    <meta charset = "UTF-8">
  </head>
  <body>
    <h1>CHANG'S SECRET RECIPE</h1>
    <p>introduces 秘制小汉堡</p>
    <h2>Ingredients</h2>
    <ul>
      <li>大蒜 50g</li>
      <li>葱 200g</li>
      <li>辣椒 10g</li>
      <li>汉堡胚</li>
      <li>腐乳</li>
    <ul>

    <h2>Instructions</h2>
    <ol>
      <li>“一日三餐没烦恼，今天就吃老八秘制小汉堡！”</li>
      <li>“臭豆腐，俘虏，加柠檬！你看这汉堡做得行不行！”</li>
      <li>“兄弟们，不吃好的，不吃贵的，咱今天整点儿嘎嘣Tree的”</li>
      <li>“奥利给！干了兄弟们！”</li>
    </ol>

    <img src = "https://cdn.freecodecamp.org/curriculum/labs/recipe.jpg" alt = "ganlexiongdimen">
  </body>
</html>
```

### （四）HTML Fundamentals HTML基础

#### 1、What are (Div) Elements and When Should You Use Them?(Div) 

The `div` element is used as a container to group other elements.
**`div` 元素用作容器，用于分组其他元素。**

Here is an example of a `div` element. Add another paragraph element inside of the `div` element and see the changes in the preview window. To see the previews, you will need to enable the interactive editor.
这里有一个 `div 元素的`例子。**在 `div` 元素内添加一个段落元素，然后在预览窗口中看到变化。要查看预览，你需要启用交互式编辑器。**

```html
<div>
  <p>Example paragraph element.</p>
</div>
```

You will mainly use the `div` element when you want to group HTML elements that will share a set of CSS styles. You will learn more about CSS in future lessons and workshops.
**你主要会用 `div` 元素来组合共享 CSS 样式的 HTML 元素。**你将在未来的课程和研讨会中学到更多关于 CSS 的内容。

ven though the `div` element is commonly used in real world codebases, you should be careful not to overuse it. There are times when another element would be more appropriate.
**尽管 `div` 元素在现实代码库中很常见，但你也要小心不要过度使用。有时候，换个元素会更合适。**

For example, if you wanted to divide up your content into sections, then the `section` element would be more appropriate than a `div` element.
**例如，如果你想把内容划分成多个部分，那么 `section` 元素会比 `div` 元素更合适。**

Add another `section` element below the first one. Then inside of the `section` element, a `h2` and `p` elements. You can use whatever text you like and you will see the changes in the preview window. To interact with the example, you will need to enable the interactive editor.
在第一个部分下方添加另一个`section章节分段`元素。然后在`section`元素内部，包含 `h2` 和 `p` 元素。你可以使用任何你喜欢的文本，并且你会在预览窗口中看到变化。要与示例交互，你需要启用交互式编辑器。

```html
<section>
  <h2>Mammals</h2>
  <p>
    Mammals are warm-blooded animals with fur or hair. Most give birth to live
    young.
  </p>
  <ul>
    <li>Lion</li>
    <li>Elephant</li>
    <li>Dolphin</li>
  </ul>
</section>
```

The `section` element has semantic meaning over the `div` element which is not semantic. Semantics are the meaning of words or phrases in a language. In HTML, which is a language, elements have their own semantic meaning too. So, this means if you use a `section` element, the browser will pick up its semantic meaning and understand to treat this as a section - on desktops, mobiles, you name it.

**Section元素在div元素上具有语义意义，div元素本身并非语义，语义是语言中词语或短语的含义。**在 HTML 中，作为一种语言，元素也有它们自己的语义含义。这意味着如果你使用`某个节`元素，浏览器会识别其语义含义，并理解将其视为节section——无论是在桌面、移动端，还是其他平台。

#### 2、What Are (IDs) and (Classes), and When Should You Use Them?(ID) (Classes)

The `id` attribute adds a unique identifier to an HTML element.
**`id` 属性为 HTML 元素添加唯一标识符。**

Here is an example of an `h1` element with an `id` of `title`.
这里有一个带有 `title` `id` 的 `h1` 元素示例。

Below the `h1` element, add an `h2` element with an `id` set to `"subtitle"`. You can write whatever text you like for the `h2` and you will see the changes in the preview window. To interact with the example, you will need to enable the interactive editor.
在 `h1` 元素下方，添加一个 `h2` 元素 ，id 设置为subtitle。你可以为 `h2` 写任何你喜欢的文本，预览窗口里会看到变化。要与示例交互，你需要启用交互式编辑器。

You can reference the `id` name of `title` within your JavaScript or CSS. Here's a CSS example referencing the `id` of `title` to change the text `color` to `red`.
你可以在 JavaScript 或 CSS 中引用`title`的 `id` 名称。这里有一个 CSS 示例，引用`标题`的 `ID` 来将文本`color`改为`red`。

**NOTE**: Some CSS has been provided for you in this interactive example. Don't worry about trying to understand the CSS code because you will learn more about that in future lessons. But if you want to see the text color change to blue, enable the interactive editor, click on the `styles.css` tab and change the `color: red;` to `color: blue;`.
**注意** ：本互动示例中已为你提供了部分 CSS。别担心去理解 CSS 代码，因为你以后课程会学到更多。但如果你想看到文本颜色变成蓝色，可以启用交互式编辑器，点击 `styles.css` 标签，color: red;`  `color: blue;

```html
index.html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
       name="viewport"
       content="width=device-width, initial-scale=1.0" />
    <title>Review page Example</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <h1 id="title">Movie Review Page</h1> //这里将h1的id设为title
  </body>
</html>

styles.css
#title { 下面根据id设置颜色属性
  color: red;
}
#title {
  color: blue;
}
```

![image-20251201140012177](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201140012177.png)

The hash symbol (`#`) in front of `title`, tells the computer you want to target an `id` with that value. `id` names should not be used more than once, and they should always be unique. Another thing to note about `id` values, is that they cannot have spaces in them. Here is an example of applying the words `main` and `heading` to an `id` attribute value:
标题前面的哈希符号（`#``）告诉`计算机你想针对该值的 `ID`。`ID` 名称不应重复使用，且应始终保持唯一。关于 `id` 值，另一个需要注意的是，它们不能包含空格。这里是一个将单词 `main` 和 `heading` 应用于 `id` 属性值的示例：

```
<h1 id="main heading">Main heading</h1>
```

Browsers will see this space as part of the `id` which will lead to unwanted issues when it comes to styling and scripting. `id` attribute values should only contain letters, digits, underscores, and dashes.
浏览器会把这个空间视为 `ID` 的一部分，这会导致样式和脚本时出现不必要的问题。`id` 属性值应仅包含字母、数字、下划线和划线。

In contrast to the `id` attribute, the `class` attribute value does not need to be unique and can contain spaces.
与 `id` 属性不同，` class`属性的值不必唯一，可以包含空格。

Here is an example of applying a class called `box` to a `div` element.
这里是一个将名为 `box` 的类应用到 `div` 元素上的例子。

```html
<div class="box"></div>
```

If you wanted to add multiple class names to an element, you can do so by separating the names by a space. Here is an updated example applying multiple classes to a `div` element.
如果你想给一个元素添加多个类名，可以通过用空格分隔两个类来实现。这里有一个更新的示例，将多个类应用到`一个 div` 元素上。

```html
<div class="box red-box"></div>
```

```html



<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
       name="viewport"
       content="width=device-width, initial-scale=1.0" />
    <title>Colored boxes example</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <div class="box red-box"></div>
    <div class="box blue-box"></div>
    <div class="box red-box"></div>
    <div class="box blue-box"></div>
  </body>
</html>
```

```css
.box {
  width: 100px;
  height: 100px;
}

.red-box {
  background-color: red;//=>black
}

.blue-box {
  background-color: blue;
}
```

![image-20251201140711603](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201140711603.png)

So, to recap, when should you use an `id` versus a `class`? Classes are best used when you want to apply a set of styles to many elements. If you want to target a specific element, it is best to use `id` because those values need to be unique.
总结一下，什么时候应该用 `ID`，什么时候用`class`？**当你想对多个元素应用一套样式时，类最有效。如果你想针对某个特定元素，最好用 `id`，因为这些值需要唯一。**

#### 3、What Are HTML Entities, and What Are Some Common Examples?(HTML Entities&&&&;;;);

**什么是 HTML 实体，有哪些常见的例子？**

**命名字符引用named character references.**  &al；
**十进制数字引用the decimal numeric reference** &#154；

**十六进制数字引用the hexadecimal numeric reference.**&#x03A9 ；



An HTML entity, or character reference, is a set of characters used to represent a reserved character in HTML.
HTML 实体，或字符引用，是一组用于表示 HTML 中保留字符的字符。

Let's say you wanted to display the text `This is an <img/> element` on the screen. If you use the code currently in the editor, it won't display the desired result. Even if you added `src` and `alt` attributes to the example, it would show an image in the middle of the paragraph. Not the desired result. To interact with the example, you will need to enable the interactive editor.
假设你想在屏幕上显示文字**：` This is an <img/> element `。**如果你用编辑器里当前的代码，它不会显示想要的结果。即使你给示例添加了 `src` 和 `alt` 属性，段落中间也会显示一张图片。这不是我想要的结果。要与示例交互，你需要启用交互式编辑器。

When the HTML parser sees the less than (`<`) symbol followed by an HTML tag name, it interprets that as an HTML element. That is why you are not getting the desired result of `This is an <img/> element` on the screen.
**当 HTML 解析器看到小于 （`<`） 的符号后面跟着 HTML 标签名称时，它将其解释为 HTML 元素。**这就是为什么你无法获得预期效果——` This is an <img/> element`。

To fix this issue, you can use HTML entities. Here is an updated example using the correct HTML entities for the less (`<`) than and greater than (`>`) symbols. Now you should see `This is an <img/> element` on the screen.
**要解决这个问题，你可以使用 HTML 实体。**这里有一个更新后的示例，使用了正确的 HTML 实体，适用于小于（`<`）和大于（`>`）符号。现在你应该看到屏幕上出现`了 <img/> 元素 `。

Enable the interactive editor and try adding a `<p>learning is fun</p>` below the paragraph element. You should see `<p>learning is fun</p>` on the screen.

```html
<p>This is an &lt;img /&gt; element</p>
&lt;p&gt;learning is fun&lt;/p&gt;

This is an <img /> element
<p>learning is fun</p>
```

These types of character references are known as named character references. Named references start with an ampersand sign (`&`) and end with a semicolon (`;`). By using a named character reference, the HTML parser will not confuse this with an actual HTML element.
**这类字符引用被称为命名字符引用。命名引用以和号（`&`）开头，以分号（`;`）结尾。**通过使用命名字符引用，HTML 解析器不会将其与实际的 HTML 元素混淆。

Another type of character reference would be the decimal numeric reference. This character reference starts with an ampersand sign and hash symbol (`#`), followed by one or more decimal digits, followed by a semicolon.
另一种字符引用是十进制数字引用。**该字符引用以一个&符号和哈希符号（`#`）开头**，后面是一个或多个十进制数字，再接一个分号。

Here is an example of using the decimal numeric reference for the less than symbol.
这里是一个使用小于符号的十进制数值参考的例子。

Enable the interactive editor and change the code to see different symbols. You can use `©` for the copyright symbol and `®` for the trademark symbol.
启用交互式编辑器，并更改代码以显示不同的符号。你可以用 `#169;` 表示版权符号，用& # 174；表示商标符号。©®

The last type of character reference would be the hexadecimal numeric reference. This character reference starts with an ampersand sign, hash symbol, and the letter `x`. Then it is followed by one or more ASCII hex digits and ends with a semicolon.

最后一种字符引用是十六进制数字引用。**该字符引用以一个&符号、哈希符号和字母 `x` 开头。**然后跟一个或多个 ASCII 十六进制数字，最后以分号结束。

Here is an example of using the hexadecimal numeric reference for the less than symbol.
这里有一个使用十六进制数字参考表示小于符号的例子。

Enable the interactive editor and change the code to see different symbols. You can use `€` for the euro symbol and `Ω` for the Greek capital letter Omega symbol.
启用交互式编辑器并更改代码以显示不同符号。你可以用&#x20A C;表示欧元符号 `€`，用&#x03A9 ； 表示希腊大写字母 Omega 符号 `Ω`。



#### 4、What Is the Role of the (Script) Element in HTML, and How Can It Be Used to (Link) to External JavaScript Files?(Script)(Link)

**脚本元素在 HTML 中的作用是什么？它如何用来链接外部 JavaScript 文件？**

The `script` element is used to embed executable code. Most developers will use this to execute JavaScript code. JavaScript is used to add interactivity to your web pages. Common examples of using JavaScript include interactive games, image sliders, and dynamic forms that validate user input in real-time.
script元素用于嵌入可执行代码。大多数开发者会用它来执行 JavaScript 代码。JavaScript 用于为你的网页添加交互性。JavaScript 的常见例子包括交互式游戏、图像滑块以及实时验证用户输入的动态表单。

Here is an example of using the `script` element in an HTML document. Remove the `//` from in front of the `alert("Welcome to freeCodeCamp");` and you should see an alert pop up. To see the previews, you will need to enable the interactive editor.
这里是一个在 HTML 文档中使用script元素的示例。把/，/，移除 `alert("Welcome to freeCodeCamp");` ，你应该会看到弹出警报。要查看预览，你需要启用交互式编辑器。

![image-20251201143350876](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201143350876.png)

While you can technically write all of your JavaScript code inside the `script` tags, it is considered best practice to link to an external JavaScript file instead. Here is an example of using the `script` element to link to an external JavaScript file:
**虽然理论上你可以把所有 JavaScript 代码都写在`脚本`标签里，但最佳做法是链接到外部 JavaScript 文件。**这里是一个使用script元素链接到外部 JavaScript 文件的示例：

```html
<script src="path-to-javascript-file.js"></script>
```

The `src` attribute is used here to specify the location for that external JavaScript file. `src` stands for "source". The reason why it is not encouraged to place all of your JavaScript inside the HTML document is because of separation of concerns. **Separation of concerns is a design principle where you separate your programs into distinct sections and have each section address a separate concern.** In this case, we want to separate our JavaScript code from our HTML code.
这里使用 `src` 属性来指定该外部 JavaScript 文件的位置。`SRC` 代表“Source”（源头）。不建议将所有 JavaScript 都放在 HTML 文档中，原因是考虑了关注点的分离separation of concerns. 。关注点分离是一种设计原则，你将程序划分为不同的部分，每个部分分别处理一个独立的问题。在这种情况下，我们希望将 JavaScript 代码与 HTML 代码分开。

#### 5、BookStore案例

The `class` attribute is used to identify one or more elements for styling. Unlike the `id` attribute, class names do not need to be unique: multiple elements can share the same class.
`类`属性用于标识一个或多个样式元素。与 `id` 属性不同，类名不必唯一：多个元素可以共享同一类。

```
<p class="example">example paragraph</p>
```

```html
<h1>XYZ Bookstore</h1>
<p>Browse our collection of amazing books!</p>
<div class="card-container">
  <div class="card" id="sally-adventure-book">
    <h2>Sally's SciFi Adventure</h2>
    <p>This is an epic story of Sally and her dog Rex as they navigate through other worlds.</p>
    <button class="btn">Buy Now</button>
  </div>
  <div class="card" id="dave-cooking-book">
    <h2>Dave's Cooking Adventure</h2>
    <p>This is the story of Dave as he learns to cook everything from pancakes to pasta, one recipe at a time.</p>
    <button class="btn">Buy Now</button>
  </div>
</div>
<p>Review your selections and continue to checkout.</p>
<div class="btn-container">
  <button id = "view-cart-btn" class = "btn">View Cart</button>
  <button id = "checkout-btn" class = "btn">Checkout</button>
</div>
```

![image-20251201151739473](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251201151739473.png)

### （五）Understanding How HTML Affects SEO

理解HTML如何影响SEO问题

#### 1、What Is the Role of the (Meta) Description, and How Does It Affect SEO? (Meta) 

**元描述的作用是什么？它如何影响 SEO？**

SEO, or Search Engine Optimization, is a practice that optimizes web pages so they become more visible and rank higher on search engines. One way to improve your site's SEO, is to provide a short description for the web page using the `meta` element. Here is an example of using the meta element to set a page description for a gardening site:
**SEO，也就是搜索引擎优化，是一种优化网页，使其在搜索引擎中更具可见度并获得更高排名的做法。**提升**网站 SEO 的一种方法是利用`meta`元素为网页提供简短描述。**这里是一个使用元元素设置园艺网站页面描述的示例：

```html
<meta
  name="description"
  content="Discover expert tips and techniques for gardening in small spaces, choosing the right plants, and maintaining a thriving garden."
/>
```

By setting the `name` attribute to `description`, it ensures that browsers, search engines, and other web tools correctly interpret this metadata. The `content` attribute is where you will place your description. It is recommended that you keep your descriptions short and concise. This is because search engines will often truncate the description based on the results page layout.
**通过将`name`属性设置为`description `，它确保浏览器、搜索引擎及其他网络工具正确解读这些元数据。` content`属性是你将描述放入的地方。**建议你保持描述简短简洁。这是因为搜索引擎经常会根据结果页面布局截断描述。

Similar to other types of `meta` elements, the `meta` description will not be visible on the web page itself. One place where the page description can be found is in the **search engine results page snippet.** Here are some examples of page result snippets for freeCodeCamp's subreddit and GitHub repositories:
**与其他类型的`meta`元素类似，` meta`描述不会在网页上显示。**页面描述的一个地方是**搜索引擎结果页面摘要。**以下是 freeCodeCamp 子版块和 GitHub 仓库的一些页面结果摘要示例：

```html
r\FreeCodeCamp: This is the official subreddit for the freeCodeCamp.org community. Learn to
code for free together with millions of other people...
Our full-stack web development and machine learning curriculum is completely free and self-
paced. We have thousands of interactive coding challenges to help you...
```

In the examples, each of the page descriptions are located just beneath the site links. Within a couple of seconds, users can get a general sense of what the page is about and decide to click on the links for more information.
**在示例中，每个页面描述都位于网站链接下方。用户只需几秒钟，就能大致了解页面内容，并决定点击链接获取更多信息。**

Even though `meta` descriptions won't directly affect a site's ranking on search engine, having a strong description could result in more traffic to your website.
**虽然`元meta描述不会直接影响网站在搜索引擎上的排名，但拥有强有力的描述可能会带来更多流量。**

#### 2、※What Is the Role of (Open Graph OG)Tags, and How Do They Affect SEO?※(OG OG)

**开放图标签的作用是什么？它们如何影响 SEO？**

**The open graph protocol enables you to control how your website's content appears across various social media platforms,** such as Facebook, LinkedIn, and many more. By setting these open graph properties, you can entice users to want to click and engage with your content. You can set these properties through a collection of `meta` elements inside your HTML `head` section.
**开放图协议允许您控制网站内容在 Facebook、LinkedIn 等多个社交媒体平台上的呈现方式。**通过设置这些**开放的图表属性，你可以吸引用户点击并参与你的内容。**你可以**通过 HTMLhead内的`一组meta`元素来设置这些属性。**

The first important OG property to include would be the `title`. Here is an example of setting the OG `title` for the freeCodeCamp homepage:89
首先重要的原创财产是`title `。这里是一个为 freeCodeCamp 主页设置原始`title`的示例：

```html
<meta content="freeCodeCamp.org" property="og:title" />
```

For the `property` attribute, you will need to specify that it is `og:title`. **The `content` attribute is where you will write the title you want displayed for social media sites.**
对于`property`属性，你需要指定它是 `og：title`。**` content`属性是你将写出你希望在社交媒体网站上展示的标题**。

The next important OG property would be the `type`. Here is an example of using the OG `type` for the freeCodeCamp homepage:
下一个重要的原始属性是`type `。以下是使用原始`type`用于 freeCodeCamp 主页的一个示例：

```html
<meta property="og:type" content="website" />
```

The `type` property is used to represent **the type of content being shared on social media.** Examples of this content include articles, websites, videos, or music.
**`type`属性用于表示社交媒体上分享的内容类型。**此类内容的例子包括**文章、网站、视频或音乐。**

The third important OG property would be the `image`. Here is an example of setting the OG `image` for the freeCodeCamp homepage:
第三个重要的原始属性是`image `。以下是为 freeCodeCamp 主页设置原始`image`的一个示例：

```html
<meta
  content="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"
  property="og:image"
/>
```

In this example, the open graph image is pointing to the freeCodeCamp logo. All of these images should be high quality with good dimensions and ratios. Most social media platforms will include criteria for image requirements to help you ensure that your content displays well on their site. For example, the developers.facebook.com documentation page states:
在这个例子中，打开的图图像指向了 freeCodeCamp 的标志。所有这些图片都应高质量，尺寸和比例都良好。大多数社交媒体平台都会列出图片要求标准，帮助你确保内容在他们网站上的展示效果良好。例如，developers.facebook.com 文档页面写道：

"use images that are at least 1200 by 630 pixels for the best display on high resolution devices. At the minimum, you should use images that are 600 by 315 pixels to display link page posts with larger images."
“使用至少1200×630像素的图像，以获得高分辨率设备的最佳显示效果。至少，你应该使用600×315像素的图片来展示带有更大图片的链接页帖子。”

The fourth important OG property would be the `url`. Here is an example of setting the OG `url` for the freeCodeCamp homepage:
第四个重要的原始属性是`url `。以下是为 freeCodeCamp 主页设置原始`网址`的一个示例：

```html
<meta property="og:url" content="https://www.freecodecamp.org" />
```

There are many more OG properties that you can set, like `description`, `audio`, `video` and `locale`. However, the open graph `url`, `image`, `type`, and `title` are the most important ones to include.
还有很多原始属性可以设置，比如`description`, `audio`, `video` and `locale`描述 `、` 音频 `、` 视频`和`地点 。然而，开放图url`, `image`, `type`, and `title`的网址 `、` 图片 `、` 类型`和`标题`是最重要的。

So how do these open graph properties affect Search Engine Optimization? When your content is shared on social media, well-crafted OG properties can enhance the appearance for your content in users' feeds. This can lead to higher click-through rates which could signal to search engines that your content is relevant and engaging.
那么，这些开放图属性如何影响搜索引擎优化呢？**当你的内容在社交媒体上分享时，精心设计的原创网站可以提升你内容在用户信息流中的形象。这能带来更高的点击率，从而向搜索引擎传递内容的相关性和吸引力。**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Travel Agency WUDI</title>
    <meta property="og:title" content="Travel Agency Page">
    <meta name="description" content="Travel Agency Page ABC - Your gateway to amazing travel experiences">
</head>
<body>
    <h1>Travel to ABandC</h1>
    <p>jieshao yixia travel to abandc</p>

    <h2>Packages</h2>
    <p>introduction gezhong bao</p>

    <ul>
        <li><a target="_blank" href="https://www.freecodecamp.org/learn">Group Travels</a></li>
        <li><a target="_blank" href="https://www.freecodecamp.org/learn">Private Tours</a></li>
    </ul>

    <h2>Top Itineraries</h2>
    <p>Top Itineraries balabala</p>

    <figure>
        <a target="_blank" href="https://www.freecodecamp.org/learn">
            <img src="https://cdn.freecodecamp.org/curriculum/labs/colosseo.jpg" alt="colosseo">
        </a>
        <figcaption>colosseo</figcaption>
    </figure>

    <figure>
        <a target="_blank" href="https://www.freecodecamp.org/learn">
            <img src="https://cdn.freecodecamp.org/curriculum/labs/alps.jpg" alt="alp">
        </a>
        <figcaption>alp</figcaption>
    </figure>

    <figure>
        <a target="_blank" href="https://www.freecodecamp.org/learn">
            <img src="https://cdn.freecodecamp.org/curriculum/labs/sea.jpg" alt="sea">
        </a>
        <figcaption>sea</figcaption>
    </figure>
</body>
</html>
```

### （六）Working with Audio and Video Elements

音频和视频元素的工作

#### 1、What Are the Roles of the HTML Audio and Video Elements, and How Do They Work?(Audio)(Video)

HTML 音频和视频元素的作用是什么？它们是如何工作的？

The `audio` and `video` elements allow you to add sound and video content to your HTML documents. The `audio` element supports popular audio formats like mp3, wav, and ogg. The `video` element supports mp4, ogg, and webm formats.
`音频audio`和`视频`video元素允许你为 HTML 文档添加声音和视频内容。` 音频`audio元素支持流行的音频格式，如 mp3、wav 和 ogg。` 视频`元素支持 mp4、ogg 和 webm 格式。

To include audio content on your web page, you can use the `audio` element with the `src` attribute pointing to the location of your audio file.
要在网页上包含音频内容，您可以使用带有 `src` 属性的`音频`audio元素，指向音频文件的位置。

As you can see in the preview window, nothing shows up on the page. To see the previews, you will need to enable the interactive editor.
正如预览窗口所见，页面上没有任何显示。要查看预览，你需要启用交互式编辑器。

```html
<audio src="https://cdn.freecodecamp.org/curriculum/js-music-player/cruising-for-a-musing.mp3"></audio>
```

​	If you want to see the audio player on the page, then you can add the **`audio` element with the `controls` attribute.**
如果你想在页面上看到音频播放器，可以添加带有`控制`control属性的`音频`audio元素。

​	Press play in the preview window to hear one of Quincy Larson's songs. To hear a different song, change the `src` value to `"https://cdn.freecodecamp.org/curriculum/js-music-player/never-not-favored.mp3"`. To see the previews, you will need to enable the interactive editor.
在预览窗口按下播放键，收听昆西·拉尔森的一首歌曲。要听另一首歌，将 `src` 值改为 `"https://cdn.freecodecamp.org/curriculum/js-music-player/never-not-favored.mp3"` 。要查看预览，你需要启用交互式编辑器。

```
<audio src="https://cdn.freecodecamp.org/curriculum/js-music-player/cruising-for-a-musing.mp3" control s></audio>
```


<audio src="https://cdn.freecodecamp.org/curriculum/js-music-player/cruising-for-a-musing.mp3" controls></audio>

The `controls` attribute enables users to manage audio playback, including adjusting volume, and pausing, or resuming playback. The `controls` attribute is a boolean attribute that can be added to an element to enable built-in playback controls. If omitted, no controls will be shown.
**`控制`control属性允许用户管理音频播放，包括调节音量、暂停或继续播放。**` 控制`control属性是一个**布尔属性，可以添加到元素中以启用内置的回放控制**。若未填写，则不显示任何控制。

Apart from the `src` and `controls` attributes, there are several other attributes that enhance the functionality of the `audio` element. The `loop` attribute is a boolean attribute that makes the audio replay continuously.
除了 `src` 和`控制control`属性外，还有其他几个属性可以增强`音频audio`元素的功能。` 循环loop`属性是一个布尔属性，使音频连续回放。

```html
<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
></audio>
```

<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
></audio>

Here's an example of using the `loop` attribute to play one of Quincy Larson's songs titled "Can't stay down". To see the looping in action, enable the interactive editor, scrub the play head close the end of the song and it will restart again once it is finished.
这里有一个用`循环`loop属性播放 Quincy Larson 歌曲《Can't stay down》的例子。要查看循环的效果，启用交互式编辑器，擦洗播放头并关闭歌曲结尾，播放结束后它会重新开始。

Another attribute you can use is the `muted` attribute. When present in the `audio` element, this boolean attribute will start the audio in a muted state. Here's an example of using the `muted` attribute.
另一个属性是`静音 muted`属性。当`音频元素中`存在时，这个布尔属性会使音频以静音状态开始。这里有一个使用`静音` `muted`属性的例子。

To hear the music, enable the interactive editor and click on the volume icon in the audio player.
要听音乐，请启用交互编辑器，点击音频播放器中的音量图标。

```html
<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
  muted
></audio>
```

<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
  muted
></audio>

When it comes to audio file types, there are differences in which browsers support which type. To accommodate this, you can use `source` elements inside the `audio` element and the browser will select the first source that it understands. Here's an example of using multiple `source` elements for an `audio` element:
在音频文件类型方面，**不同浏览器支持哪种类型存在差异。**为了适应这一点，你可以在`音频`audio元素中使用`源`source元素，**浏览器会选择它理解的第一个来源。这里有一个使用多`源`元素作为`音频`元素的示例：**

```html
<audio controls>
  <source src="audio.ogg" type="audio/ogg" />
  <source src="audio.wav" type="audio/wav" />
  <source src="audio.mp3" type="audio/mpeg" />
</audio>
```

The browser will first start with the ogg type, and if it can't play the audio, then it'll move down to the next type in the list.
浏览器会先从 ogg 类型开始，如果无法播放音频，就会往下跳到列表中的下一个类型。

All the attributes we have learned so far are also supported in the `video` element. Here's an example of using a `video` element with the `loop`, `controls`, and `muted` attributes.
我们迄今为止学到的所有属性也都**被`视频元素支持 `。**这里有一个使用**带有`循环 `、` 控制`和`静音`属性的`视频`元素的示例。**

Add the `autoplay` attribute to the opening `video` tag so the video plays automatically. To interact with the example, you will need to enable the interactive editor.
在开场`视频`标签中添加`自动播放`autoplay属性，这样视频就会自动播放。要与示例交互，你需要启用交互式编辑器。

**NOTE**: The `width` attribute is being used here to make the video smaller and fit better in the preview window. You will learn more about the `width` attribute in future lessons.
**注意** ：这里使用`宽度`属性是为了让视频更小，更好地出现在预览窗口中。你将在未来的课程中学到更多关于`宽度`属性的内容。

```html
<video
  src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
  loop
  controls
  muted
  width="400"
></video>
```



<video
  src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
  loop
  controls
  muted
  poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"
  width="300"
></video>

For the `src`, or source attribute, we are using a video called "Big Buck Bunny" from archive.org. If you wanted to display an image while the video is downloading, you can use the `poster` attribute. This attribute is not available for `audio` elements and is unique to the `video` element. Here's an example of using the `poster` attribute with content provided by peach.blender.org.
关于 `src`，即源属性，我们使用的是 archive.org 的视频，叫做“Big Buck Bunny”。如果你想在视频下载时显示图片，可以使用 `poster` 属性。该属性不适用于`音频`audio元素，且仅适用于`视频`video元素。这里有一个使用`海报poster`属性并提供内容的peach.blender.org.示例

```html
<video
  src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
  loop
  controls
  muted
  poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"
  width="400"
></video>
```

#### 2、Build an HTML Audio and Video Player※

构建一个 HTML 音频和视频播放器

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>HTML Audio and Video Lab</title>
</head>
<body>
  <h1>HTML Audio and Video Player</h1>
  <section>
    <h2>what-is-the-map-method-and-how-does-it-work</h2>
    <video 
    src = "https://cdn.freecodecamp.org/curriculum/labs/what-is-the-map-method-and-how-does-it-work.mp4"
    controls
    width = "640">
    <source src = "video.mp4" type = "video/mp4"/>
    </video>
  </section>

  <section>
    <h2>sailing-away</h2>
    <audio src = "https://cdn.freecodecamp.org/curriculum/js-music-player/sailing-away.mp3" 
    controls 
    loop
    >
    <source src="audio.ogg" type="audio/ogg" />
    <source src="audio.wav" type="audio/wav" />
    <source src="audio.mp3" type="audio/mpeg" />
    </audio>
  </section>
</body>
</html>
```

### （七）Working with images and SVGs图像和SVG

#### 1、What Are Common Ways to Optimize Media Assets?

有哪些常见的媒体资源优化方法？

There are three tools to consider when using media, such as **images**, on your web pages: **the size, the format, and the compression.**
在网页中使用媒体（如图片）时，有三种工具需要考虑：**尺寸、格式和压缩。**

Let's talk about the size of your images first. When you are building a website, you'll often style images to display in a specific size. For example, you might have an image display at a 640x480 resolution. 640 represents the width while 480 represents the height in pixels. When preparing your image you want to scale it to a 640x480 size to match that styling. If you serve an image that is 1920x1080 but you are styling it to be much smaller, you're requiring your users to download unnecessary data. A smaller resolution results in a smaller file size.
我们先谈谈你图片的大小。在构建网站时，你通常会为图片设计以特定尺寸展示。例如，你可能有一个 640x480 分辨率的图像显示。640 代表宽度，480 代表像素高度。准备图片时，你想把它缩放到 640x480 大小，以匹配那个样式。如果你提供一张 1920x1080 的图片，但你把它做得更小，那你就要求用户下载不必要的数据。分辨率越小，文件大小越小。

The next thing to consider is your file format. Two of the most common file formats are PNG and JPG, but these are no longer the most ideal formats for serving images. Unless you need support for older browsers, you should consider using a more optimized format, like WEBP or AVIF.
接下来要考虑的是你的文件格式。两种最常见的文件格式是 PNG 和 JPG，但它们已不再是提供图片的最佳格式。除非你需要支持老版浏览器，否则你应该考虑使用更优化的格式，比如 **WEBP 或 AVIF。**

Finally, you can run compression algorithms on your images. A compression algorithm is used to reduce the size for files or data. There are options like pngcrush to compress your images locally, or you can use online compression tools. However, it's worth noting that specific file formats, such as JPG, are not lossless. Lossless means that the original data can be perfectly reconstructed from the compressed data. If you try to compress a JPG image, it will result in a degraded quality. You should keep all these things in mind when selecting images for your web pages.
最后，你可以对图片运行压缩算法。**压缩算法用于缩小文件或数据的大小。**有 **pngcrush 这样的选项可以本地压缩图片**，**或者使用在线压缩工具。**不过需要注意的是，**某些文件格式，比如 JPG，并非无损的。**无损意味着原始数据可以从压缩数据中完美重建。**如果你试图压缩 JPG 图片，会导致画质下降。**在为你的网页选择图片时，你应该把这些都牢记在心。

#### 2、What Are the Different Types of Image Licenses, and How Do They Work?

 Image Licenses有哪些不同类型，它们是如何运作的？

Images are considered intellectual property, this means that they are protected by copyright regulations, most often belonging to the creator. **By default, images are released as all rights reserved. The creator, or publisher sometimes, holds all copyright for the image.**
图片被视为知识产权，这意味着它们受版权法规保护，通常属于创作者。默认情况下，图片以保留所有权利发布。创作者或出版商有时拥有图片的所有版权。

This means that you cannot use them in your web page unless you do one of three things: 1**obtain written permission from the copyright holder**, 2**purchase a license from the copyright holder**, or 3**incorporate the image in a way that falls under fair use**.
这意味着除非你通过以下三种方式之一：**获得版权持有人的书面许可、购买版权持有人的许可，或以符合合理使用的方式将图片融入，否则你无法在网页中使用这些图片。**

That third point is a bit tricky. Fair use requires that your use of the image is both limited and transformative. Some examples of fair use would be to comment on or **review the art or create a parody of the image**.
第三点有点棘手。合理使用要求你对图片的使用既有限又具有变革性。合理使用的例子包括**对艺术作品进行评论、评论，或制作图像恶搞。**

Some images might be released under a permissive license, like a Creative Commons license, or the BSD license that freeCodeCamp uses. These images are available for use in your website, but you'll need to read the license to understand the rules you need to follow when using these images. For example, **you might be required to make your website open source**, **or you may not be permitted to modify the image in any way**.
**有些图片可能以宽松许可发布，比如知识共享许可，或 freeCodeCamp 使用的 BSD 许可。这些图片可用于您的网站，但您需要阅读许可条款，了解使用这些图片时需要遵守的规则。例如，你可能需要将网站开源，或者你可能被禁止以任何方式修改图片。**

Finally, some images may be released to the public domain. **An image under the public domain has no copyright attached to it and is free to be used without any restrictions.** Images licensed specifically **under the Creative Commons 0 license are considered public domain.**
最后，**部分图片可能会被公开发布**。**属于公有领域的图片没有版权，可以自由使用，没有任何限制。根据知识共享0许可协议授权的图片被视为公有领域。**

Most search engines will allow you to filter image results by a license. There are also sites like Pixabay and Unsplash, which offer free-to-use images. Always be mindful of the copyright and licensing when you use an image in your website.
**大多数搜索引擎允许你通过许可筛选图片结果。**还有像 **Pixabay 和 Unsplash 这样的网站，提供免费图片。**在使用图片时，务必注意版权和许可问题。

#### 3、What Are SVGs, and When Should You Use Them?(SVG)

什么是 SVG，什么时候应该使用它们？

First, you need to understand how images work. Common image formats like PNG and JPG are classified as raster formats. This essentially means that they are pixel-based, with the data tracking the color value in each pixel.
首先，你需要了解图像是如何运作的。**常见的图像格式如 PNG 和 JPG 被归类为栅格格式。**这本质上意味着它们是基于像素的，数据追踪每个像素的颜色值。

A large downside of raster based images is that they do not upscale well. If you've ever tried to make a PNG larger, you may have seen that it becomes pixelated, or blurry.
基于光栅的图像的一个主要缺点是它们的放大效果不佳。如果你尝试过把 PNG 放大，可能发现它会变得像素化或模糊。

An SVG is a different kind of image. SVG stands for a scalable vector graphic. A vector graphic tracks data based on paths and equations to plot points, lines, and curves. What this really means is that a vector graphic, like an SVG, can be scaled to any size without impacting the quality.
SVG 是另一种图像。**SVG 代表可缩放矢量图。**矢量图**基于路径和方程跟踪数据，绘制点、线和曲线。**这实际上意味着矢量图形，比如 SVG，可以缩放到任何尺寸而不影响画质。

SVGs specifically have the added benefit of storing data in XML. This means you can use them directly in your code as raw HTML with the `svg` element. It also means you can programmatically change the color of the image.
**SVG 特别具有一个额外优势，就是将数据存储为 XML 格式。**这意味着**你可以直接在代码中用 `svg` 元素作为原始 HTML。**这也意味着你可以在程序中更改图像的颜色。

To change the smiley face to red, enable the interactive editor and change the `fill="yellow"` to `fill="red"`.
要将笑脸改为红色，请启用交互式编辑器，并将 `fill=“yellow”` 改为 `fill=“red”`。

```html
<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="45" stroke="black" stroke-width="4" fill="yellow" />
  <circle cx="35" cy="40" r="5" fill="black" />
  <circle cx="65" cy="40" r="5" fill="black" />
  <path d="M35 65 Q50 80 65 65" stroke="black" stroke-width="4" fill="transparent" />
</svg>
```

<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50" cy="50" r="45" stroke="black" stroke-width="4" fill="yellow" />
  <circle cx="35" cy="40" r="5" fill="black" />
  <circle cx="65" cy="40" r="5" fill="black" />
  <path d="M35 65 Q50 80 65 65" stroke="black" stroke-width="4" fill="transparent" />
</svg>

Here are the basic elements for the example:
以下是示例的基本要素：

- The `svg` element is the container for the whole drawing. It sets up the space where all the shapes appear. Everything you want to draw with SVG, such as circles, lines, or paths, goes inside the `svg` element.
  `SVG` 元素是整个图纸的容器。它为所有形状创造了空间。你想用 SVG 绘制的所有内容，比如圆圈、线条或路径，都放在 `SVG` 元素里。
- The `circle` element is used to make the face and the eyes. One large circle forms the yellow face, and two smaller circles make the eyes.
  圆形circle`元素用于`制作面部和眼睛。一个大圆圈构成黄色脸部，两个较小的圆圈构成眼睛。
- The `path` element is used to draw the smile. It creates a curved line for the mouth.
  path`路径`元素用于绘制微笑。它会为嘴部形成一条弯曲的线条。
- Each SVG element has attributes that control its appearance and position within the drawing area.
  每个 SVG 元素都有属性，控制其在绘图区域内的外观和位置。

Here are a few more examples. To change the color for any of the examples, update the value for the `fill` attribute to any named color like `red`, `green`, `blue`, `yellow`, etc.
这里还有几个例子。要更改任何示例的颜色，将`fill填充`属性的值更新为任何命名颜色，如`红色 `、` 绿色 `、` 蓝色 `、` 黄色`等。

```html
<!-- Star Icon -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="gold" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 2L14.9 8.6L22 9.3L17 14.1L18.3 21.2L12 17.8L5.7 21.2L7 14.1L2 9.3L9.1 8.6L12 2Z"/>
</svg>

<!-- Heart Icon -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="crimson" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 21.35L10.55 20.03C5.4 15.36 2 12.28 2 8.5C2 6 4 4 6.5 4C8 4 9.5 4.8 10.5 6.09C11.5 4.8 13 4 14.5 4C17 4 19 6 19 8.5C19 12.28 15.6 15.36 10.45 20.04L12 21.35Z"/>
</svg>

<!-- Checkmark Icon -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="green" xmlns="http://www.w3.org/2000/svg">
  <path d="M20.29 5.71L9 17L3.71 11.71L5.12 10.29L9 14.17L18.88 4.29L20.29 5.71Z"/>
</svg>
```

<!-- Star Icon -->

<svg width="50" height="50" viewBox="0 0 24 24" fill="gold" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 2L14.9 8.6L22 9.3L17 14.1L18.3 21.2L12 17.8L5.7 21.2L7 14.1L2 9.3L9.1 8.6L12 2Z"/>
</svg>

<!-- Heart Icon -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="crimson" xmlns="http://www.w3.org/2000/svg">
  <path d="M12 21.35L10.55 20.03C5.4 15.36 2 12.28 2 8.5C2 6 4 4 6.5 4C8 4 9.5 4.8 10.5 6.09C11.5 4.8 13 4 14.5 4C17 4 19 6 19 8.5C19 12.28 15.6 15.36 10.45 20.04L12 21.35Z"/>
</svg>

<!-- Checkmark Icon -->
<svg width="50" height="50" viewBox="0 0 24 24" fill="green" xmlns="http://www.w3.org/2000/svg">
  <path d="M20.29 5.71L9 17L3.71 11.71L5.12 10.29L9 14.17L18.88 4.29L20.29 5.71Z"/>
</svg>

So when would you want to use an SVG? A great use case is for icons. If you want to create custom bullet points, or add icons to your links to represent social media platforms, using SVGs is the best approach. One of the most popular icon libraries, Font Awesome, uses SVG images for their icons. SVGs are also great for webpage logos, because they scale perfectly. They allow you to adapt your layout to any responsive design you need. Next time you have an SVG locally, try opening it with a text editor and playing with the code.
那么你什么时候想用 SVG？一个很好的用例是图标。如果你想创建自定义项目符号，或者在链接中添加图标以代表社交媒体平台，使用 SVG 是最佳方式。**最受欢迎的图标库之一 Font Awesome 使用 SVG 图像作为图标。**SVG 也很适合做**网页标志**，因为它们缩放得非常完美。它们允许你根据任何响应式设计调整布局。下次你本地有 SVG 时，试着用文本编辑器打开它，玩玩代码。

#### 4、爱心练习

You are getting closer, now look at this example:
你越来越接近了，现在看看这个例子：

<details class="code-details" open="" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-weight: 700; margin-bottom: 0.6rem; color: rgb(0, 0, 0); font-family: Lato, sans-serif; font-size: 18px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(245, 246, 247); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary class="code-details-summary" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; display: list-item; cursor: pointer;">Example Code<font class="notranslate immersive-translate-target-wrapper" lang="zh-CN" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; word-break: break-word; user-select: text;"><font class="notranslate" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important;">&nbsp;&nbsp;</font><font class="notranslate immersive-translate-target-translation-theme-none immersive-translate-target-translation-inline-wrapper-theme-none immersive-translate-target-translation-inline-wrapper" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important;"><font class="notranslate immersive-translate-target-inner immersive-translate-target-translation-theme-none-inner" data-immersive-translate-translation-element-mark="1" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-family: inherit;">示例代码</font></font></font></summary><pre class="language-html" tabindex="0" role="region" aria-label="HTML code example" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: none; box-sizing: border-box; text-shadow: none !important; font-feature-settings: normal; font-family: Consolas, Monaco, &quot;Andale Mono&quot;, &quot;Ubuntu Mono&quot;, monospace; font-size: 1em; font-variation-settings: normal; margin: 0.5em 0px; border-radius: 0px; color: rgb(0, 0, 0); overflow-wrap: normal; background: rgb(245, 242, 240); display: block; line-height: 1.5; padding: 1em; word-break: normal; hyphens: none; tab-size: 4; text-align: left; white-space: pre; word-spacing: normal; overflow: auto;"><code class="language-html" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; font-feature-settings: normal; font-family: Consolas, Monaco, &quot;Andale Mono&quot;, &quot;Ubuntu Mono&quot;, monospace; font-size: 1em; font-variation-settings: normal; background: none; color: rgb(0, 0, 0); border-radius: 0px; overflow-wrap: normal; padding: 0px; white-space: pre; hyphens: none; line-height: 1.5; tab-size: 4; text-align: left; word-break: normal; word-spacing: normal;"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;</span>svg</span> <span class="token attr-name" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(0, 128, 64);">viewBox</span><span class="token attr-value" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(37, 116, 169);"><span class="token punctuation attr-equals" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">=</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">"</span>0 0 50 50<span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">"</span></span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>
<span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token tag" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(224, 0, 0);"><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&lt;/</span>svg</span><span class="token punctuation" style="--tw-border-spacing-x: 0; --tw-border-spacing-y: 0; --tw-translate-x: 0; --tw-translate-y: 0; --tw-rotate: 0; --tw-skew-x: 0; --tw-skew-y: 0; --tw-scale-x: 1; --tw-scale-y: 1; --tw-pan-x: ; --tw-pan-y: ; --tw-pinch-zoom: ; --tw-scroll-snap-strictness: proximity; --tw-gradient-from-position: ; --tw-gradient-via-position: ; --tw-gradient-to-position: ; --tw-ordinal: ; --tw-slashed-zero: ; --tw-numeric-figure: ; --tw-numeric-spacing: ; --tw-numeric-fraction: ; --tw-ring-inset: ; --tw-ring-offset-width: 0px; --tw-ring-offset-color: #fff; --tw-ring-color: rgba(147,197,253,.5); --tw-ring-offset-shadow: 0 0 #0000; --tw-ring-shadow: 0 0 #0000; --tw-shadow: 0 0 #0000; --tw-shadow-colored: 0 0 #0000; --tw-blur: ; --tw-brightness: ; --tw-contrast: ; --tw-grayscale: ; --tw-hue-rotate: ; --tw-invert: ; --tw-saturate: ; --tw-sepia: ; --tw-drop-shadow: ; --tw-backdrop-blur: ; --tw-backdrop-brightness: ; --tw-backdrop-contrast: ; --tw-backdrop-grayscale: ; --tw-backdrop-hue-rotate: ; --tw-backdrop-invert: ; --tw-backdrop-opacity: ; --tw-backdrop-saturate: ; --tw-backdrop-sepia: ; --tw-contain-size: ; --tw-contain-layout: ; --tw-contain-paint: ; --tw-contain-style: ; border: 0px solid rgb(229, 231, 235); box-sizing: border-box; text-shadow: none !important; color: rgb(56, 66, 92);">&gt;</span></span>
</code></pre></details>

The `viewBox` attribute controls what part of the image is visible inside the SVG.
`viewBox` 属性控制图像在 SVG 中可见的部分。

- The first two numbers (`0 0`) set the starting position of the `viewBox` — the top-left corner (x and y).
  前两个数字（`0 0`）确定`了 viewBox` 的起始位置——左上角（x 和 y）。
- The next two numbers (`50 50`) define the `viewBox`'s width and height.
  接下来的两个数字（`50 50`）定义`了 viewBox` 的宽度和高度。

Set the `viewBox` attribute to `0 0 24 24`.
将 `viewBox` 属性设置为 `0 0 24 24`。

**The `path` element needs its shape defined. That is where the `d` attribute comes in. It is used to create a series of command letters and numbers that draw a shape.**
`路径`path元素需要定义其形状。这就是 `d` 属性的作用。它用于创建一系列命令字母和数字，绘制一个形状。

**These letters represent commands like move to, draw line, and close, while the numbers represent coordinates.**
**这些字母代表移动、画线和关闭等命令，数字代表坐标。**

Set the heart shape's `d` attribute to `M12 21s-6-4.35-9.33-8.22C-.5 7.39 3.24 1 8.4 4.28 10.08 5.32 12 7.5 12 7.5s1.92-2.18 3.6-3.22C20.76 1 24.5 7.39 21.33 12.78 18 16.65 12 21 12 21z`.
将心形的 `d` 属性设置为 `M12 21s-6-4.35-9.33-8.22C-.5 7.39 3.24 1 8.4 4.28 10.08 5.32 12 7.5 12 7.5s1.92-2.18 3.6-3.22C20.76 1 24.5 7.39 21.33 12.78 18 16.65 12 21 12 21z` 。

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Heart Icon</title>
  </head>
  <body>
    <svg width="24" height="24" viewBox="0 0 24 24" fill = "red">
      <path
        d="M12 21s-6-4.35-9.33-8.22C-.5 7.39 3.24 1 8.4 4.28 10.08 5.32 12 7.5 12 7.5s1.92-2.18 3.6-3.22C20.76 1 24.5 7.39 21.33 12.78 18 16.65 12 21 12 21z"
      ></path>
    </svg>
  </body>
</html>

### （八）Wroking with the iframe Element

#### 1、What Are Replaced Elements, and What Are Some Examples?(Replaced Elements:iframe)

什么是被替换的元素，有哪些例子？

A replaced element is an element whose content is determined by an external resource rather than by CSS itself. CSS, or cascading stylesheets, is used to add styles to a web page. Common examples of replaced elements include the image, iframe, and video elements.
被替换元素是指其内容由外部资源而非 CSS 本身决定的元素。CSS，**或称级联样式表，用于为网页添加样式。**被**替换元素的常见例子包括图像、iframe 和视频元素。**

With replaced elements, you can control the position, or layout of an element. But your CSS cannot directly modify the content of that element. This might be easier to explain with some examples. Consider the image element, which embeds an image on your web page:
通过替换元素，**你可以控制元素的位置或布局。**但你的 **CSS 不能直接修改该元素的内容。**用一些例子来说明，可能会更容易理解。**考虑图片元素，它会在你的网页上嵌入图片：**

```html
<img src="example-img-url" alt="Descriptive text goes here">
```

The element itself is replaced with the external object: the image. Your CSS can control things like the positioning of the image, or apply a filter to it, but you cannot actually modify the image itself. A more robust example might be the `iframe` element, which embeds an external site on your web page.
元素本身被外部对象取代：图像。**你的 CSS 可以控制图像的位置，或者给图片应用滤镜，但你实际上无法修改图片本身。**一个更全面的例子是 `iframe` 元素，它会在你的网页上嵌入一个外部网站。

Here is an example of using the `iframe` element for a popular YouTube video on the freeCodeCamp channel. If you want to see different videos in the preview window, change the value of the `src` attribute to a video of your choosing. To see the previews, you will need to enable the interactive editor.
这里有一个在 freeCodeCamp 频道上使用 `iframe` 元素的例子，用于一个热门 YouTube 视频。如果你想在预览窗口看到不同的视频，可以把 `src` 属性的值改成你选择的视频。要查看预览，你需要启用交互式编辑器。

**NOTE**: Don't worry about the extra attributes mentioned in the interactive example like `referrerpolicy` and `allowfullscreen`. You will learn more about working with `iframe` elements in a future workshop.
**注意** ：不用担心交互示例中提到的额外属性，比如 `REFERRERPOLICY` 和 `ALLOWFULLSCREEN`。你将在未来的工作坊中学到更多关于使用 `iFrame` 元素的方法。

```html
<iframe width="400" height="200" src="https://www.youtube.com/embed/u43gJJrVa1I?si=BoDW_puFsy8OEr_Z" title="Professional Cloud Architect Certification Course – Pass the Exam! (YouTube video)" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```



<iframe width="400" height="200" src="https://www.youtube.com/embed/u43gJJrVa1I?si=BoDW_puFsy8OEr_Z" title="Professional Cloud Architect Certification Course – Pass the Exam! (YouTube video)" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Other common examples of using the `iframe` element would be to embed maps onto the page. Here is an example of an embedded map.
使用 `iframe` 元素的其他常见例子是将映射嵌入页面。这里有一个嵌入映射的示例。

Enable the interactive editor and try playing around with the map itself by zooming in/out.
启用交互编辑器，试着通过放大/缩小来玩弄地图本身。

```html
<iframe
  title="Map of the Royal Observatory, Greenwich, London"
  width="300"
  height="200"
  src="https://www.openstreetmap.org/export/embed.html?bbox=-0.004017949104309083%2C51.47612752641776%2C0.00030577182769775396%2C51.478569861898606&amp;layer=mapnik">
</iframe>
```

The element itself is replaced with the external object: the site. Your CSS can change the positioning of the embedded site, but you cannot modify the site's contents. To dive a bit further, if the embedded site has an `h1` element, your CSS would not be able to style that `h1` element. You cannot change the size, font color, and so on.
元素本身被外部对象取代：场地。你的 CSS 可以改变嵌入网站的位置，但你不能修改网站内容。进一步深入一点，如果嵌入网站有 `h1` 元素，你的 CSS 就无法为那个 `h1` 元素做样式。你不能更改字体大小、字体颜色等。

There are some other replaced elements, such as `video`, and `embed`. And some elements behave as replaced elements under specific circumstances. Here's an example of an `input` element with the `type` attribute set to `image`:
还有一些被替换的元素，比如`视频`video和`嵌入embed `。而且有些元素在特定情况下表现为被替换的元素。这里有一个`input输入元素的`示例，` type类型属性设置为 ``image`：

```html
<input type="image" alt="Descriptive text goes here" src="example-img-url">
```

This type of `input` is considered to be a replaced element, but other `input` types like `text`, or `email` are not replaced elements.
这种`input类型的输入`被视为被替换元素，但其他`输入`input类型如`文本`text或`电子邮件`email不被视为替代元素。

#### 2、inline frame（内联框架）

1. **`<iframe>`** 代表 **inline frame（内联框架）**，用于在HTML页面中**直接嵌入其他HTML内容**（如视频、地图、其他网页或HTML代码）。

2. **关键属性**：

   - **`src`**：指定要嵌入内容的**URL地址**（如YouTube视频链接、地图页面）。
   - **`width` / `height`**：设置iframe的宽度和高度。
   - **`title`**：为iframe添加描述性标题，对**无障碍访问**非常重要。
   - **`allow`**：定义允许iframe执行的功能列表（例如 `clipboard-write` 允许写入剪贴板），功能之间可用分号或空格分隔。
   - **`allowfullscreen`**：允许iframe**全屏显示**。
   - **`srcdoc`**：如果要**直接嵌入HTML代码**（而非外部URL），则使用此属性**代替`src`**。

3. **示例用途**：

   - 嵌入YouTube/Vimeo等视频

   - 嵌入在线地图（如OpenStreetMap）

   - 嵌入其他完整网页

   - ```html
     <h1>A Map from Openstreetmap.org Embedded with the iframe Element</h1>
     
     <iframe
       width="425"
       height="350"
       src="https://www.openstreetmap.org/export/embed.html?bbox=3.006134033203125%2C6.150112578753815%2C3.6357879638671875%2C6.749850810550778&amp;layer=mapnik"
       title="Map of Lagos area, Nigeria"
       style="border: 1px solid black"
     >
     </iframe>
     <br />
     <small>
       <a href="https://www.openstreetmap.org/#map=11/6.4501/3.3210">
         View Larger Map
       </a>
     </small>
     ```

     <h1>A Map from Openstreetmap.org Embedded with the iframe Element</h1>

     <iframe
       width="200"
       height="200"
       src="https://www.openstreetmap.org/export/embed.html?bbox=3.006134033203125%2C6.150112578753815%2C3.6357879638671875%2C6.749850810550778&amp;layer=mapnik"
       title="Map of Lagos area, Nigeria"
       style="border: 1px solid black"
     >
     </iframe>

     <br />
     <small>
       <a href="https://www.openstreetmap.org/#map=11/6.4501/3.3210">
         View Larger Map
       </a>
     </small>

   - ```html
     <iframe
       width="400"
       height="400"
       src="https://www.youtube.com/embed/PkZNo7MFNFg?si=-UBVIUNM3csdeiWF"
       title="Learn JavaScript - Full Course for Beginners (YouTube video)"
       allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
       referrerpolicy="strict-origin-when-cross-origin"
       allowfullscreen
     ></iframe>
     ```

     <iframe
       width="200"
       height="200"
       src="https://www.youtube.com/embed/PkZNo7MFNFg?si=-UBVIUNM3csdeiWF"
       title="Learn JavaScript - Full Course for Beginners (YouTube video)"
       allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
       referrerpolicy="strict-origin-when-cross-origin"
       allowfullscreen
     ></iframe>

------

问题与答案

**1. What does iframe mean?**

- ✅ **Inline frame.**
  （内联框架）

**2. Which attribute of the iframe element specifies the location of what you want to embed?**

- ✅ **src**
  （`src`属性指定要嵌入内容的URL位置）

**3. Which attribute of the iframe element do you use instead of src if you want to embed direct HTML?**

- ✅ **srcdoc**
  （如果要直接嵌入HTML代码，使用`srcdoc`属性代替`src`）

#### 3、※Build a Video Complation Page※

```html
<iframe
  allow="accelerometer autoplay clipboard-write encrypted-media gyroscope picture-in-picture web-share"
></iframe>
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Display Videos in an iframe</title>
  </head>
  <body>
    <h1>iframe Video Display</h1>
    <iframe
      width="560"
      height="315"
      src="https://www.youtube.com/embed/I0_951_MPE0"
      allow="accelerometer autoplay clipboard-write encrypted-media gyroscope web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen
    >

    </iframe>
  </body>
</html>
```

#### 4、※Bulid a Video Compilation Page※

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Video Compilation Page</title>
</head>

<body>
    <main>
        <h1>h1 element</h1>
        <p>p introduction</p>
        <section>
            <h2>h2 element</h2>
            <p>introduction</p>
            <iframe 
            width = "500" 
            height = "400"
            src = "https://www.bilibili.com/video/BV17iSxBtEZy/?spm_id_from=333.1365.list.card_archive.click"
            title = "xiaokuaidi"
            ></iframe>
        </section>

        <section>
            <h2>h2 element</h2>
            <p>introduction</p>
            <iframe 
            width = "500" 
            height = "400"
            src = "https://www.bilibili.com/video/BV17iSxBtEZy/?spm_id_from=333.1365.list.card_archive.click"
            title = "xiaokuaidi"
            ></iframe>
        </section>

        <section>
            <h2>h2 element</h2>
            <p>introduction</p>
            <iframe 
            width = "500" 
            height = "400"
            src = "https://www.bilibili.com/video/BV17iSxBtEZy/?spm_id_from=333.1365.list.card_archive.click"
            title = "xiaokuaidi"
            ></iframe>
        </section>
    </main>
</body>

</html>
```

### （九）Working with Links and Links Working 

#### 1、target 绝对路径 相对路径

**核心知识点总结：**

1. **`target`属性的作用**：
   用于指定**链接（`<a>`标签）的URL在何处打开**。
2. **四种主要的属性值**（均以下划线开头）：
   - **`_self`**：**默认值**。在**当前浏览上下文**（通常是当前标签页或窗口）中打开链接。
   - **`_blank`**：在**新的浏览上下文**中打开链接（通常为新标签页，但取决于浏览器设置）。
   - **`_parent`**：在**当前上下文的父级**中打开链接。例如，在iframe中使用该值会在**父级页面**的标签页中打开，而非在iframe内。
   - **`_top`**：在**最顶层的浏览上下文**中打开链接（即跳出所有嵌套的框架，在完整的浏览器窗口/标签页中打开）。
3. **额外说明**：
   存在第五个实验性值`_unfencedTop`（用于FencedFrame API），但**目前一般不使用**。
4. **重点理解**：
   - 正确选择`target`值对**控制用户跳转行为**至关重要，尤其在涉及iframe或多窗口场景时。
   - **默认行为**是`_self`（当前标签页打开）。
   - `_blank`常用于**打开外部链接**，避免用户离开当前页面。

```
<a href="https://design-style-guide.freecodecamp.org/img/fcc_secondary_small.svg">
  View fCC Logo
</a>
In this example, the protocol is https, the domain name is design-style-guide.freecodecamp.org, and the filename is fcc_secondary_small.svg.
在这个例子中，协议是 https，域名是 design-style-guide.freecodecamp.org ，文件名是 fcc_secondary_small.svg。
```

```html
<p>
  Read more on the
  <a
    href="/Users/user/Desktop/fCC/script-code/absolute-vs-relative-paths/pages/about.html"
    >About Page</a
    >
</p>
```

核心概念梳理：

1. **什么是路径？**

路径是指定文件或目录在文件系统中位置的字符串。在网页开发中，用于链接资源（图片、样式表、脚本、其他网页）。

2. **两种路径类型**

**绝对路径**

- **定义**：**完整的链接**，从根目录开始，包含所有目录层级，最终到文件名
- **包含内容**：
  - 协议（http、https、file）
  - 域名（如果是网络资源）
  - 完整的目录结构
  - 文件名和扩展名
- **示例**：
  - 网络资源：`https://design-style-guide.freecodecamp.org/img/fcc_secondary_small.svg`
  - 本地文件：`file:///Users/user/Desktop/fCC/script-code/absolute-vs-relative-paths/pages/about.html`

**相对路径**

- **定义**：**相对于当前文件所在目录**的路径
- **特点**：
  - 不包含协议和域名
  - 更短、更灵活
  - 主要用于同一网站内部链接
- **示例**：如果`contact.html`和`about.html`在同一文件夹，只需写`about.html`

3. **使用场景对比**

| 使用场景                         | 建议使用     | 原因               |
| :------------------------------- | :----------- | :----------------- |
| 链接到外部网站资源               | **绝对路径** | 需要完整的URL      |
| 链接要在网站任何位置都能一致工作 | **绝对路径** | 不受当前位置影响   |
| 链接到同一网站内的资源           | **相对路径** | 更简洁，易于维护   |
| 保持代码清晰、易于维护           | **相对路径** | 减少重复，修改方便 |
| 本地测试（无网络）               | **相对路径** | 不依赖网络连接     |

------

问题与答案

**1. What are the two types of paths?**

- ✅ **Absolute and relative paths.**
  （绝对路径和相对路径）

**2. How do you link to a resource available only on the internet?**

- ✅ **Absolute path.**
  （必须使用绝对路径，因为它需要完整的URL包含协议和域名）

**3. Which protocol is used for an absolute path on a local machine?**

- ✅ **file://**
  （本地文件的协议是file://）

------

**重点总结：**

1. **绝对路径** = 完整地址（从根开始，包含协议和域名）
2. **相对路径** = 相对地址（相对于当前文件位置）
3. **选择原则**：外部资源用绝对，内部资源用相对
4. **本地文件协议**：`file://`

**记忆技巧**：

- **绝对路径**像**邮寄地址**（需要完整信息才能找到）
- **相对路径**像**指路**（"往前走，左转"）

#### 2、What Is the Difference Between Slashes, a Single Dot, and Double Dot in Path Syntax?

核心知识点总结：

1. **三种路径语法符号**

**斜杠（/ 或 \）**

- **作用**：路径分隔符
- **功能**：分隔文件夹或文件名，表示层级关系
- **示例**：`folder/file` 表示`folder`目录下的`file`文件
- **注意**：Windows用反斜杠（\），Unix/Linux/macOS用正斜杠（/），网页中通常用正斜杠

**单点（.）**

- **作用**：表示当前目录
- **功能**：明确指定当前工作目录，常用于强调相对路径
- **示例**：`./file` 表示当前目录下的`file`文件

**双点（..）**

- **作用**：表示父目录（上一级目录）
- **功能**：向上导航到父目录
- **示例**：`../file` 表示父目录中的`file`文件

2. **实际应用示例**

假设文件结构：

text

```
my-app/
├─ public/
│  ├─ favicon.ico
│  ├─ index.html
├─ src/
│  ├─ index.css
│  ├─ index.js
```



**场景1**：从`public/index.html`引用同目录的`favicon.ico`

- 路径：`./favicon.ico` 或 `favicon.ico`
- 解释：单点表示当前`public`目录

**场景2**：从`public/index.html`引用`src/index.css`

- 路径：`../src/index.css`
- 解释：`..`先向上到`my-app`，再进入`src`目录

3. **绝对路径 vs 相对路径识别**

- **绝对路径**：以协议（`http://`、`https://`、`file://`）或根斜杠（`/`）开头
- **相对路径**：以文件名、`./`或`../`开头

------

问题与答案

**1. Which option is an absolute path?**

- ✅ **[https://freecodecamp.org](https://freecodecamp.org/)**
  （包含协议和域名的完整URL是绝对路径）

**2. Which option is a relative path to the current directory?**

- ✅ **./script.js**
  （以`./`开头表示当前目录下的相对路径）

**3. Which option is a relative path to the parent directory?**

- ✅ **../src/nav.html**
  （以`../`开头表示指向父目录的相对路径）

------

**记忆要点：**

1. **斜杠** = "里面的"（分隔层级）
2. **单点（.）** = "这里"（当前目录）
3. **双点（..）** = "上一级"（父目录）
4. **相对路径**：灵活，适合内部引用
5. **绝对路径**：完整，适合外部引用

**实际应用技巧**：

- 网站内部资源链接尽量用相对路径（更简洁，易于维护）
- 跨域或外部资源必须用绝对路径
- 使用`./`明确表示相对路径可提高代码可读性

#### 3、What Are the Different Link States, and Why Are They Important?(连接的五种状态)

核心知识点总结：

1. **五种链接状态及其含义**

| 状态           | 伪类       | 触发时机                     | 默认表现             | 重要性                                |
| :------------- | :--------- | :--------------------------- | :------------------- | :------------------------------------ |
| **默认状态**   | `:link`    | 链接未被访问、点击或交互     | 蓝色文字             | 提供所有链接的基础样式                |
| **已访问状态** | `:visited` | 用户已访问过目标页面         | 紫色文字             | 帮助用户区分已读/未读内容，建立信任感 |
| **悬停状态**   | `:hover`   | 鼠标光标悬停在链接上         | 无默认变化           | 提供视觉反馈，确认用户意图            |
| **焦点状态**   | `:focus`   | 链接获得焦点（如Tab键导航）  | 轮廓线（浏览器依赖） | **可访问性关键**，方便键盘用户导航    |
| **活动状态**   | `:active`  | 用户正在激活链接（点击瞬间） | 短暂颜色变化         | 提供即时交互反馈                      |

2. **为什么这些状态重要？**

- **用户体验**：清晰的视觉反馈让用户了解链接状态
- **导航辅助**：`:visited`状态帮助用户跟踪浏览历史
- **可访问性**：`:focus`状态对键盘用户至关重要
- **交互确认**：`:hover`和`:active`确认用户操作意图
- **信任建立**：已访问链接的视觉提示增加用户对网站的熟悉感

3. **CSS样式顺序规则**

**必须遵循的LVHFA顺序**：

1. **L**ink（默认状态）
2. **V**isited（已访问）
3. **H**over（悬停）
4. **F**ocus（焦点）
5. **A**ctive（激活）

**记忆口诀**：**"LoVe Hate For Always"** 或简单记 **"LVHFA"**

**为什么需要这个顺序？**
由于CSS的层叠特性，后面的规则会覆盖前面的。正确顺序确保每种状态都能正常工作，避免样式冲突。

4. **实际应用示例**

css

```
/* 正确顺序示例 */
a:link {
    color: blue;          /* 未访问 - 蓝色 */
}

a:visited {
    color: purple;        /* 已访问 - 紫色 */
}

a:hover {
    color: red;           /* 悬停 - 红色 */
    text-decoration: underline;
}

a:focus {
    color: green;         /* 焦点 - 绿色 */
    outline: 2px solid green;
}

a:active {
    color: black;         /* 激活 - 黑色 */
}
```



------

问题与答案

**1. What is the default state of a link?**

- ✅ **:link**
  （链接的默认状态是`:link`，表示用户尚未访问）

**2. Which state applies while a user is clicking the link?**

- ✅ **:active**
  （用户点击链接的瞬间应用`:active`状态）

**3. In what order should you style your links?**

- ✅ **link, visited, hover, active.**
  （正确顺序是：`:link` → `:visited` → `:hover` → `:active`）
  *注意：问题选项中省略了`:focus`，但完整顺序应为`link, visited, hover, focus, active`*

------

**重点回顾：**

1. **五种状态**：未访、已访、悬停、焦点、激活
2. **顺序至关重要**：记住"LVHFA"口诀
3. **可访问性优先**：务必设置清晰的`:focus`样式
4. **用户反馈**：通过不同状态提供明确的交互反馈

**最佳实践**：

- 为每种状态设计有区分度的样式
- 始终遵循LVHFA顺序编写CSS
- 特别注意`:focus`状态的无障碍设计
- 保持样式一致，提升用户体验

本回答由 AI 生成，内容仅供参考，请仔细甄别。
