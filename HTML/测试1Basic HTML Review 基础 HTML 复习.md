复习

# Basic HTML Review 基础 HTML 复习

## HTML Basics HTML 基础知识

- **Role of HTML**: HTML represents the content and structure of the web page.
  **HTML 的作用** ：HTML 代表网页的内容和结构。
- **HTML Elements**: Elements are the building blocks for an HTML document. They represent headings, paragraphs, links, images and more. Most HTML elements consist of an opening tag (`<elementName>`) and a closing tag (`</elementName>`).
  **HTML 元素** ：元素是 HTML 文档的构建模块。它们代表标题、段落、链接、图片等。大多数 HTML 元素由开头标签（`<elementName>`）和结束标签（`</elementName>`）组成。

Here is the basic syntax:
以下是基本语法：

```html
<elementName>Content goes here</elementName>
```

- **Void Elements**: Void elements cannot have any content and only have a start tag. Examples include `img` and `meta` elements.
  **虚空元素** ：虚空元素不能有任何内容，只能有起始标签。例如 `IMG` 和 `meta` 元素。

```html
<img>
<meta>
```

It is common to see some codebases that include a forward slash `/` inside the void element. Both of these are acceptable:
常见一些代码库包含前斜杠 `/` 在虚空元素内。这两种情况都是可以接受的：

```html
<img>
<img/>
```

- **Attributes**: An attribute is a value placed inside the opening tag of an HTML element. Attributes provide additional information about the element or specify how the element should behave. Here is the basic syntax for an attribute:
  **属性** ：属性是放置在 HTML 元素开头标签内的值。属性提供关于元素的额外信息，或指定元素应如何行为。以下是属性的基本语法：

```html
<element attribute="value"></element>
```

**A boolean attribute is an attribute that can either be present or absent in an HTML tag. If present, the value is true otherwise it is false. Examples of boolean attributes include `disabled`, `readonly`, and `required`.**
**布尔属性是指 HTML 标签中可以存在或缺失的属性。如果存在，则该值为真，否则为假。布尔属性的例子包括`禁用 `、` 可读`和`必需 `。**

- **Comments**: Comments are used in programming to leave notes for yourself and other developers in your code. Here is the syntax for a comment in HTML:
  **注释** ：注释用于编程，在代码中为自己和其他开发者留下笔记。以下是 HTML 注释的语法：

```html
<!--This is an HTML comment.-->
```

## Common HTML elements 常见的 HTML 元素

- **Heading Elements**: There are six heading elements in HTML. The `h1` through `h6` heading elements are used to signify the importance of content below them. The lower the number, the higher the importance, so `h2` elements have less importance than `h1` elements.
  **标题元素** ：HTML 有六个标题元素。`h1` 到 `h6` 标题元素用于表示其下方内容的重要性。数字越小，重要性越高，因此 `h2` 元素的重要性低于 `h1` 元素。

```html
<h1>most important heading element</h1>
<h2>second most important heading element</h2>
<h3>third most important heading element</h3>
<h4>fourth most important heading element</h4>
<h5>fifth most important heading element</h5>
<h6>least important heading element</h6>
```

- **Paragraph Elements**: This is used for paragraphs on a web page.
  **段落元素** ：用于网页上的段落。

```html
<p>This is a paragraph element.</p>
```

- **`img` Elements**: The `img` element is used to add images to the web page. The `src` attribute is used to specify the location for that image. For image elements, it's good practice to include another attribute called the `alt` attribute. Here's an example of an `img` element with the `src` and `alt` attributes:
  **`img` 元素** ：`img` 元素用于向网页添加图片。`src` 属性用于指定该图像的位置。对于图片元素，最好包含另一个属性，称为 `alt` 属性。这里有一个带有 `src` 和 `alt` 属性的 `img` 元素示例：

```html
<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/lasagna.jpg" alt="A slice of lasagna on a plate.">
```

- **`body` Element**: This element is used to represent the content for the HTML document.
  **`body` 元素** ：该元素用于表示 HTML 文档的内容。

```html
<body>
  <h1>CatPhotoApp</h1>
  <p>This is a paragraph element.</p>
</body>    
```

- **`section` Elements**: This element is used to divide up content into smaller sections.
  **`章节`元素** ：该元素用于将内容划分为更小的部分。

```html
<section>
  <h2>About Me</h2>
  <p>Hi, I am Jane Doe and I am a web developer.</p>
</section>
```

- **`div` Elements**: This element is a generic HTML element that does not hold any semantic meaning. It is used as a generic container to hold other HTML elements.
  **`div` 元素** ：该元素是一个通用的 HTML 元素，没有任何语义意义。它被用作通用容器，用于存储其他 HTML 元素。

```html
<div>
  <h1>I am a heading</h1>
  <p>I am a paragraph</p>
</div>
```

- **Anchor (`a`) Elements**: These elements are used to apply links to a web page. The `href` attribute is used to specify where the link should go when the user clicks on it.
  **锚点（`a`）元素** ：这些元素用于应用到网页的链接。`href` 属性用于指定用户点击链接时应指向的位置。

```html
<a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a>
```

- **Unordered (`ul`) and Ordered (`ol`) List Elements**: To create a bulleted list of items you should use the `ul` element with one or more `li` elements nested inside like this:
  **无序（`ul`）和有序（`ol`）列表元素** ：要创建项目符号列表，应使用 `ul 元素，` 其中嵌套一个或多个 `li` 元素，如下：

```html
<ul>
  <li>catnip</li>
  <li>laser pointers</li>
  <li>lasagna</li>
</ul>
```

To create an ordered list of items you should use the `ol` element:
要创建有序的物品列表，应使用 `ol` 元素：

```html
<ol>
  <li>flea treatment</li>
  <li>thunder</li>
  <li>other cats</li>
</ol>
```

- **Emphasis (`em`) Element**: This is used to place emphasis on a piece of text.
  **强调元素 ``**：用于强调一段文本。

```html
<p>Cats <em>love</em> lasagna.</p>  
```

- **Strong Importance (`strong`) Element**: This element is used to place strong emphasis on text to indicate a sense of urgency and seriousness.
  **强烈重要性（` 强烈 `）元素** ：该元素用于强调文本，以表达紧迫感和严肃性。

```html
<p>
  <strong>Important:</strong> Before proceeding, make sure to wear your safety goggles. 
</p>
```

- **`figure` and `figcaption` Elements**: The `figure` element is used to group content like images and diagrams. The `figcaption` element is used to represent a caption for that content inside the `figure` element.
  **`图形`与`图形说明`元素** ：` 图形`元素用于分组图像和图表等内容。` 图形说明`元素用于表示`图形元素内`该内容的说明。

```html
<figure>
  <img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch.">
  <figcaption>Cats <strong>hate</strong> other cats.</figcaption>  
</figure>
```

- **`main` Element**: This element is used to represent the main content for a web page.
  **`主要`元素** ：该元素用于表示网页的主要内容。
- **`footer` Element**: This element is placed at the bottom of the HTML document and usually contains copyright information and other important page links.
  **`页脚`元素** ：该元素位于 HTML 文档底部，通常包含版权信息及其他重要页面链接。

```html
<footer>
  <p>
    No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a>
  </p>
</footer>
```

## Identifiers and Grouping 标识符与分组

- **IDs**: Unique element identifiers for HTML elements. ID names should only be used once per HTML document.
  **ID：**HTML 元素的唯一元素标识符。每个 HTML 文档的 ID 名称应只使用一次。

```html
<h1 id="title">Movie Review Page</h1>
```

ID names cannot have spaces. If your ID name contains multiple words then you can use dashes between the words like this:
身份证名称不能有空格。如果你的 ID 名称包含多个词，你可以在词语之间用破折号，比如这样：

```html
<div id="red-box"></div>
```

- **Classes**: Classes are used to group elements for styling and behavior.
  **类** ：类用于将元素分组以进行样式和行为。

```html
<div class="box"></div>
```

Unlike IDs, you can reuse the same class name throughout the HTML document. The `class` value can also have spaces like this:
与 ID 不同，你可以在 HTML 文档中重复使用相同的类名。` 类`值也可以有如下空格：

```html
<div class="box red-box"></div>
<div class="box blue-box"></div>
```

## Special Characters and Linking 特殊角色与链接

- **HTML entities**: An HTML entity, or character reference, is a set of characters used to represent a reserved character in HTML. Examples include the ampersand (`&`) symbol and the less than symbol (`<`).
  **HTML 实体** ：HTML 实体或字符引用是一组用于表示 HTML 中保留字符的字符。例如，符号包括&符号（`&）` 和小于符号（`<）。`

```html
<p>This is an &lt;img /&gt; element</p>
```

- **`link` Element**: This element is used to link to external resources like stylesheets and site icons. Here is the basic syntax for using the `link` element for an external CSS file:
  **`链接`元素** ：该元素用于链接外部资源，如样式表和网站图标。以下是使用`外部 ` CSS 文件链接元素的基本语法：

```html
<link rel="stylesheet" href="./styles.css" />
```

The `rel` attribute is used to specify the relationship between the linked resource and the HTML document. The `href` attribute is used to specify the location of the URL for the external resource.
`rel` 属性用于指定链接资源与 HTML 文档之间的关系。`href` 属性用于指定外部资源 URL 的位置。

- **`script` Element**: This element is used to embed executable code.
  **`脚本`元素** ：用于嵌入可执行代码。

```html
<body>
  <script>
    alert("Welcome to freeCodeCamp");
  </script>
</body>
```

While you can technically write all of your JavaScript code inside the `script` tags, it is considered best practice to link to an external JavaScript file instead. Here is an example of using the `script` element to link to an external JavaScript file:
虽然理论上你可以把所有 JavaScript 代码都写在`脚本`标签里，但最佳做法是链接到外部 JavaScript 文件。这里是一个使用`脚本`元素链接到外部 JavaScript 文件的示例：

```html
<script src="path-to-javascript-file.js"></script>
```

The `src` attribute is used here to specify the location for that external JavaScript file.
这里使用 `src` 属性来指定该外部 JavaScript 文件的位置。

## Boilerplate and Encoding 样板与编码

- **HTML boilerplate**: This is a boilerplate that includes the basic structure and essential elements every HTML document needs.
  **HTML 样板** ：这是一个包含每个 HTML 文档基本结构和基本元素的样板。

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>freeCodeCamp</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <!--Headings, paragraphs, images, etc. go inside here-->
  </body>
</html>
```

- **`DOCTYPE`**: This is used to tell browsers which version of HTML you're using.
  **`文档类型 `**：用来告诉浏览器你使用的是哪个版本的 HTML。
- **`html` Element**: This represents the top level element or the root of an HTML document. To specify the language for the document, you should use the `lang` attribute.
  **`html` 元素** ：表示 HTML 文档的顶层元素或根节点。要指定文档的语言，你应该使用 `lang` 属性。
- **`head` Element**: The `head` section contains important meta data which is behind-the-scenes information needed for browsers and search engines.
  **`头`元素** ：` 头`部分包含重要的元数据，是浏览器和搜索引擎所需的幕后信息。
- **`meta` Elements**: These elements represent your site's metadata. These element have details about things like character encoding, and how websites like Twitter should preview your page's link and more.
  **`元`元素** ：这些元素代表您网站的元数据。这些元素包含了诸如字符编码、Twitter 等网站如何预览你页面链接等细节。
- **`title` Element**: This element is used to set the text that appears in the browser tab or window.
  **`title` 元素** ：该元素用于设置浏览器标签页或窗口中出现的文本。
- **UTF-8 character encoding**: UTF-8, or UCS Transformation Format 8, is a standardized character encoding widely used on the web. Character encoding is the method computers use to store characters as data. The `charset` attribute is used inside of a `meta` element to set the character encoding to UTF-8.
  **UTF-8 字符编码** ：UTF-8，或称 UCS 转换格式 8，是一种广泛应用于网络的标准化字符编码。字符编码是计算机用来将字符存储为数据的方法。` 字符集`属性用于`元元素内 `，将字符编码设置为 UTF-8。

## SEO and Social Sharing SEO 与社交分享

- **SEO**: Search Engine Optimization is a practice that optimizes web pages so they become more visible and rank higher on search engines.
  **SEO**：搜索引擎优化是一种优化网页，使其在搜索引擎中更具可见度和排名的做法。
- **Meta (`description`) Element**: This is used to provide a short description for the web page and impacting SEO.
  **Meta（` 描述 `）元素** ：用于提供网页的简短描述，并影响 SEO。

```html
<meta
  name="description"
  content="Discover expert tips and techniques for gardening in small spaces, choosing the right plants, and maintaining a thriving garden."
/>
```

- **Open Graph tags**: The open graph protocol enables you to control how your website's content appears across various social media platforms, such as Facebook, LinkedIn, and many more.
  **开放图标签** ：开放图协议允许您控制网站内容在 Facebook、LinkedIn 等多个社交媒体平台上的展示方式。

By setting these open graph properties, you can entice users to want to click and engage with your content. You can set these properties through a collection of `meta` elements inside your HTML `head` section.
通过设置这些开放的图表属性，你可以吸引用户点击并参与你的内容。你可以通过 HTML` 头`部内的`一组元`元素来设置这些属性。

- **`og:title` Property**: This is used to set the title that displays for social media posts.
  **`og：title` 属性** ：用于设置社交媒体帖子显示的标题。

```html
<meta content="freeCodeCamp.org" property="og:title" />
```

- **`og:type` Property**: The `type` property is used to represent the type of content being shared on social media. Examples of this content include articles, websites, videos, or music.
  **`og：type` 属性** ：` 类型`属性用于表示在社交媒体上分享的内容类型。此类内容的例子包括文章、网站、视频或音乐。

```html
<meta property="og:type" content="website" />
```

- **`og:image` Property**: This is used to set the image shown for social media posts.
  **`og：image` 属性** ：用于设置社交媒体帖子中显示的图片。

```html
<meta
  content="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"
  property="og:image"
/>
```

- **`og:url` Property**: This is used to set the URL that users will click on for the social media posts.
  **`og：url` 属性** ：用于设置用户点击的社交媒体帖子 URL。

```html
<meta property="og:url" content="https://www.freecodecamp.org" />
```

## Media Elements and Optimization 媒体元素与优化

- **Replaced elements**: A replaced element is an element whose content is determined by an external resource rather than by CSS itself. An example would be an `iframe` element. `iframe` stands for inline frame. It's an inline element used to embed other HTML content directly within the HTML page.
  **被替换元素** ：被替换元素是指其内容由外部资源而非 CSS 本身决定的元素。一个例子是 `iframe` 元素。`iFrame` 代表 Inline Frame。它是一个内联元素，用于直接嵌入 HTML 页面中的其他 HTML 内容。

```html
<iframe src="https://www.example.com" title="Example Site"></iframe>
```

You can include the `allowfullscreen` attribute which allows the user to display the iframe in full screen mode.
你可以包含 `allowfullscreen` 属性，允许用户以全屏模式显示 iframe。

```html
<iframe
  src="video-url"
  width="width-value"
  height="height-value"
  allowfullscreen
></iframe>
```

To embed a video within an `iframe` you can copy it directly from popular video services like YouTube and Vimeo, or define it yourself with the `src` attribute pointing to the URL of that video. Here's an example of embedding a popular freeCodeCamp course from YouTube:
要将视频嵌入 `iframe` 中，你可以直接从 YouTube 和 Vimeo 等热门视频服务复制，或者自己定义，使用指向该视频 URL 的 `src` 属性。这里有一个嵌入 YouTube 上热门 freeCodeCamp 课程的示例：

```html
<h1>A freeCodeCamp YouTube Video Embedded with the iframe Element</h1>

<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/PkZNo7MFNFg?si=-UBVIUNM3csdeiWF"
  title="YouTube video player"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>
```

There are some other replaced elements, such as `video`, and `embed`. And some elements behave as replaced elements under specific circumstances. Here's an example of an `input` element with the `type` attribute set to `image`:
还有一些被替换的元素，比如`视频`和`嵌入 `。而且有些元素在特定情况下表现为被替换的元素。这里有一个`输入元素的`示例，` 类型属性设置为 ` `image`：

```html
<input type="image" alt="Descriptive text goes here" src="example-img-url">
```

- **Optimizing media**: There are three tools to consider when using media, such as images, on your web pages: the size, the format, and the compression. A compression algorithm is used to reduce the size for files or data.
  **优化媒体** ：在网页中使用图像等媒体时，有三种工具需要考虑：尺寸、格式和压缩。压缩算法用于缩小文件或数据的大小。
- **Image formats**: Two of the most common file formats are PNG and JPG, but these are no longer the most ideal formats for serving images. Unless you need support for older browsers, you should consider using a more optimized format, like WEBP or AVIF.
  **图片格式** ：最常见的两种文件格式是 PNG 和 JPG，但它们已不再是提供图片的最佳格式。除非你需要支持老版浏览器，否则你应该考虑使用更优化的格式，比如 WEBP 或 AVIF。
- **Image licenses**: An image under the public domain has no copyright attached to it and is free to be used without any restrictions. Images licensed specifically under the Creative Commons 0 license are considered public domain. Some images might be released under a permissive license, like a Creative Commons license, or the BSD license that freeCodeCamp uses.
  **图片许可** ：公有领域的图片没有版权，可以自由使用，没有任何限制。根据知识共享 0 许可协议授权的图片被视为公有领域。有些图片可能以宽松许可发布，比如知识共享许可，或 freeCodeCamp 使用的 BSD 许可。
- **SVGs**: Scalable Vector Graphics track data based on paths and equations to plot points, lines, and curves. What this really means is that a vector graphic, like an SVG, can be scaled to any size without impacting the quality.
  **SVG：** 可缩放矢量图形基于路径和方程跟踪数据，绘制点、线和曲线。这实际上意味着矢量图形，比如 SVG，可以缩放到任何尺寸而不影响画质。

## Multimedia Integration 多媒体集成

- **`audio` and `video` Elements**: The `audio` and `video` elements allow you to add sound and video content to your HTML documents. The `audio` element supports popular audio formats like mp3, wav, and ogg. The `video` element supports mp4, ogg, and webm formats.
  **`音频`和`视频`元素** ：` 音频`和`视频`元素允许您向 HTML 文档添加声音和视频内容。` 音频`元素支持流行的音频格式，如 mp3、wav 和 ogg。` 视频`元素支持 mp4、ogg 和 webm 格式。

```html
<audio src="CrystalizeThatInnerChild.mp3"></audio>
```

If you want to see the audio player on the page, then you can add the `audio` element with the `controls` attribute:
如果你想在页面上看到音频播放器，可以添加带有`控制`属性的`音频`元素：

```html
<audio src="CrystalizeThatInnerChild.mp3" controls></audio>
```

The `controls` attribute enables users to manage audio playback, including adjusting volume, and pausing, or resuming playback. The `controls` attribute is a boolean attribute that can be added to an element to enable built-in playback controls. If omitted, no controls will be shown.
`控制`属性允许用户管理音频播放，包括调节音量、暂停或继续播放。` 控制`属性是一个布尔属性，可以添加到元素中以启用内置的回放控制。若未填写，则不显示任何控制。

- **`loop` Attribute**: The `loop` attribute is a boolean attribute that makes the audio replay continuously.
  **`循环`属性** ：` 循环`属性是一个布尔属性，使音频连续回放。

```html
<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
></audio>
```

- **`muted` Attribute**: When present in the `audio` element, the `muted` boolean attribute will start the audio in a muted state.
  **`静音`属性** ：当`音频元素中`存在时，` 静音`布尔属性会使音频从静音状态开始。

```html
<audio
  src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"
  loop
  controls
  muted
></audio>
```

- **`source` Element**: When it comes to audio file types, there are differences in which browsers support which type. To accommodate this, you can use `source` elements inside the `audio` element and the browser will select the first source that it understands. Here's an example of using multiple `source` elements for an `audio` element:
  **`来源 ` Element**：在音频文件类型方面，不同浏览器支持哪种类型存在差异。为了适应这一点，你可以在`音频`元素中使用`源`元素，浏览器会选择它理解的第一个来源。这里有一个使用多`源`元素作为`音频`元素的示例：

```html
<audio controls>
  <source src="audio.ogg" type="audio/ogg" />
  <source src="audio.wav" type="audio/wav" />
  <source src="audio.mp3" type="audio/mpeg" />
</audio>
```

All the attributes we have learned so far are also supported in the `video` element. Here's an example of using a `video` element with the `loop`, `controls`, and `muted` attributes:
我们迄今为止学到的所有属性也都被`视频元素支持 `。这里有一个使用带有`循环 `、` 控制`和`静音`属性的`视频`元素示例：

```html
<video
  src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
  loop
  controls
  muted
></video>
```

- **`poster` Attribute**: If you wanted to display an image while the video is downloading, you can use the `poster` attribute. This attribute is not available for `audio` elements and is unique to the `video` element.
  **`海报`属性** ：如果你想在视频下载时显示图片，可以使用`海报`属性。该属性不适用于`音频`元素，且仅适用于`视频`元素。

```html
<video
  src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
  loop
  controls
  muted
  poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"
  width="620"
></video>
```

## Target attribute types 目标属性类型

- **`target` Attribute**: This attribute tells the browser where to open the URL for the anchor element. There are four important possible values for this attribute: `_self`, `_blank`, `_parent` and `_top`. There is a fifth value, called `_unfencedTop`, which is currently used for the experimental `FencedFrame` API. You probably won't have a reason to use this one yet.
  **`target` 属性** ：该属性告诉浏览器在哪里打开锚元素的 URL。该属性有四个重要的可能值：`_self`、`_blank`、`_parent` 和 `_top`。还有第五个值，称为 `_unfencedTop`，目前用于实验性 `FencedFrame` API。你可能还没有理由用这个。
- **`_self` Value**: This is the default value for the `target` attribute. This opens the link in the current browsing context. In most cases, this will be the current tab or window.
  **`_self` 值** ：这是`目标`属性的默认值。这会在当前浏览上下文中打开链接。在大多数情况下，这会是当前的标签页或窗口。

```html
<a href="https://freecodecamp.org" target="_self">Visit freeCodeCamp</a>
```

- **`_blank` Value**: This opens the link in a new browsing context. Typically, this will open in a new tab. But some users might configure their browsers to open a new window instead.
  **`_blank` 价值** ：这会在新的浏览语境中打开链接。通常，这个标签页会在新标签页中打开。但有些用户可能会设置浏览器打开新窗口。

```html
<a href="https://freecodecamp.org" target="_blank">Visit freeCodeCamp</a>
```

- **`_parent` Value**: This opens the link in the parent of the current context. For example, if your website has an iframe, a `_parent` value in that iframe would open in your website's tab/window, not in the embedded frame.
  **`_parent` 值** ：这会在当前上下文的父上下文中打开链接。例如，如果你的网站有 iframe，`_parent` 值会在网站的标签页/窗口打开，而不是在嵌入的框架中。

```html
<a href="https://freecodecamp.org" target="_parent">Visit freeCodeCamp</a>
```

- **`_top` Value**: This opens the link in the top-most browsing context - think "the parent of the parent". This is similar to `_parent`, but the link will always open in the full browser tab/window, even for nested embedded frames.
  **`_top` 价值** ：这会在最顶层的浏览上下文中打开链接——可以想象成“父的父”。这和 `_parent` 类似，但链接总是会在完整的浏览器标签页/窗口中打开，即使是嵌套的嵌入帧。

```html
<a href="https://freecodecamp.org" target="_top">Visit freeCodeCamp</a>
```

## Absolute vs. Relative Paths 绝对路径与相对路径

- **Path definition**: A path is a string that specifies the location of a file or directory in a file system. In web development, paths let developers link to resources like images, stylesheets, scripts, and other web pages.
  **路径定义** ：路径是指定文件或目录在文件系统中位置的字符串。在网页开发中，路径允许开发者链接到图片、样式表、脚本及其他网页等资源。
- **Path Syntax**: There are three key syntaxes to know. First is the slash, which can be a backslash (`\`) or forward slash (`/`) depending on your operating system. The second is the single dot (`.`). And finally, we have the double dot (`..`). The slash is known as the "path separator". It is used to indicate a break in the text between folder or file names. A single dot points to the current directory, and two dots point to the parent directory.
  **路径语法** ：有三个关键语法需要了解。第一种是斜杠，根据作系统的不同，它可以是反斜杠（`\`）或前斜杠（`/`）。第二个是单点（`.`）。最后是双点（`..`）。斜杠被称为“路径分离器”。它用于表示文件夹或文件名之间的文本中断。一个点指向当前目录，两个点指向父目录。

```md
public/index.html
./favicon.ico
../src/index.css
```

- **Absolute Path**: An absolute path is a complete link to a resource. It starts from the root directory, includes every other directory, and finally the filename and extension. The "root directory" refers to the top-level directory or folder in a hierarchy. An absolute path also includes the protocol - which could be `http`, `https`, and `file` and the domain name if the resource is on the web. Here's an example of an absolute path that links to the freeCodeCamp logo:
  **绝对路径** ：绝对路径是指向资源的完整链接。它从根目录开始，包含所有其他目录，最后是文件名和扩展名。“根目录”指的是层级结构中的顶层目录或文件夹。绝对路径还包括协议——可以是 `http`、`https`、`file`，如果资源在网络上，则还包括域名。这里有一个链接到 freeCodeCamp 标志的绝对路径示例：

```html
<a href="https://design-style-guide.freecodecamp.org/img/fcc_secondary_small.svg">
  View fCC Logo
</a>
```

- **Relative Path**: A relative path specifies the location of a file relative to the directory of the current file. It does not include the protocol or the domain name, making it shorter and more flexible for internal links within the same website. Here's an example of linking to the `about.html` page from the `contact.html` page, both of which are in the same folder:
  **相对路径** ：相对路径指定文件相对于当前文件目录的位置。它不包含协议或域名，使得同一网站内部链接更简短且更灵活。这里有一个从 `contact.html` 页面链接到 `about.html` 页面的示例，这两个页面都在同一文件夹里：

```html
<p>
  Read more on the
  <a href="about.html">About Page</a>
</p>
```

## Link states 链接状态

- **`:link`**: This is the default state. This state represents a link which the user has not visited, clicked, or interacted with yet. You can think of this state as providing the base styles for all links on your page. The other states build on top of it.
  **`：链接 `**：这是默认状态。该状态表示用户尚未访问、点击或互动的链接。你可以把这个状态看作是为你页面上所有链接提供基础样式。其他州则在此基础上建设。
- **`:visited`**: This applies when a user has already visited the page being linked to. By default, this turns the link purple - but you can leverage CSS to provide a different visual indication to the user.
  **`：访问：`** 当用户已经访问过被链接页面时，这适用于该规定。默认情况下，链接会变成紫色——但你可以利用 CSS 向用户提供不同的视觉提示。
- **`:hover`**: This state applies when a user is hovering their cursor over a link. This state is helpful for providing extra attention to a link, to ensure a user actually intends to click it.
  **`：hover`**：当用户将光标悬停在链接上时，此状态适用。这种状态有助于对链接给予额外关注，确保用户真正有意点击。
- **`:focus`**: This state applies when we focus on a link.
  **`：focus`**：当我们专注于一个链接时，这种状态适用。
- **`:active`**: This state applies to links that are being activated by the user. This typically means clicking on the link with the primary mouse button by left clicking, in most cases.
  **`：active`**：此状态适用于用户激活的链接。这通常意味着在大多数情况下，通过左键点击主鼠标按钮的链接。

1. HTML基础：元素、标签、属性、注释
2. 常见HTML元素：标题、段落、图片、链接、列表、强调、重要、图形、主内容、页脚等
3. 标识符和分组：ID和类
4. 特殊字符和链接：HTML实体、链接元素、脚本元素
5. 样板和编码：HTML样板、DOCTYPE、html元素、head元素、meta元素、title元素、UTF-8编码
6. SEO和社交分享：meta描述、开放图谱标签
7. 媒体元素和优化：替换元素（iframe、video、embed）、优化媒体（大小、格式、压缩）、图片许可、SVG
8. 多媒体集成：audio和video元素及其属性（controls、loop、muted、poster）和source元素
9. 目标属性类型：target属性的值（_self、_blank、_parent、_top）
10. 绝对路径和相对路径：路径定义、语法、绝对路径和相对路径的区别
11. 链接状态：:link、:visited、:hover、:focus、:active&copy;

