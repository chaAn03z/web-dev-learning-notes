# Semantic HTML Review 语义 HTML 评测

## Importance of Semantic HTML 语义 HTML 的重要性

- **Structural hierarchy for heading elements**: It is important to use the correct heading element to maintain the structural hierarchy of the content. The `h1` element is the highest level of heading and the `h6` element is the lowest level of heading.
  **标题元素的结构层级** ：使用正确的标题元素以维持内容的结构层级非常重要。`h1` 元素是标题的最高层级，`h6` 元素是最低级别的标题。
- **Presentational HTML elements**: Elements that define the appearance of content. Ex. the deprecated `center`, `big` and `font` elements.
  **展示性 HTML 元素** ：定义内容外观的元素。例如，已废弃的`中心`元素、` 大字``体和字体`元素。
- **Semantic HTML elements**: Elements that hold meaning and structure. Ex. `header`, `nav`, `figure`.
  语**义 HTML 元素** ：具有意义和结构的元素。例如`标题 `、` 导航 `、` 图表 `。

## Semantic HTML Elements 语义 HTML 元素

- **Header element**: used to define the header of a document or section.
  **头部元素** ：用于定义文档或章节的头部。

  ```html
  <header>
    <h1>CatPhotoApp</h1>
    <p>Welcome to our cat gallery.</p>
  </header>
  ```

- **Main element**: used to contain the main content of the web page.
  **主要内容** ：曾包含网页的主要内容。

  ```html
  <main>
    <section>
      <h2>Cat Photos</h2>
      <p>Browse adorable cat pictures.</p>
    </section>
  </main>
  ```

- **Section element**: used to divide up content into smaller sections.
  **章节元素** ：用于将内容划分为更小的部分。

  ```html
  <section>
    <h2>About Me</h2>
    <p>Hi, I am Jane Doe and I am a web developer.</p>
  </section>
  ```

- **Navigation Section (`nav`) element**: represents a section with navigation links.
  **导航区（`nav`）元素** ：表示带有导航链接的区段。

  ```html
  <nav>
    <ul>
      <li><a href="#photos">Photos</a></li>
      <li><a href="#videos">Videos</a></li>
    </ul>
  </nav>
  ```

- **Figure element**: used to contain illustrations and diagrams.
  **图元素** ：用于包含插图和示意图。

  ```html
  <figure>
    <img
      src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"
      alt="Two tabby kittens sleeping together on a couch."
    />
    <figcaption>Cats <strong>hate</strong> other cats.</figcaption>
  </figure>
  ```

- **Emphasis (`em`) element**: marks text that has stress emphasis.
  **强调（`em`）元素** ：标记具有重音强调的文本。

  ```html
  <p>
    Never give up on <em>your</em> dreams.
  </p>
  ```

- **Idiomatic Text (`i`) element**: used for highlighting alternative voice or mood, idiomatic terms from another language, technical terms, and thoughts.
  **习语文本（`i`）元素** ：用于突出替代语态或语气、来自其他语言的习语、专业术语和思想。

  ```html
  <p>
    There is a certain <i lang="fr">je ne sais quoi</i> in the air.
  </p>
  ```

The `lang` attribute inside the open `i` tag is used to specify the language of the content. In this case, the language would be French. The `i` element does not indicate if the text is important or not, it only shows that it's somehow different from the surrounding text.
open `i` 标签中的 `lang` 属性用于指定内容的语言。在这种情况下，语言将是法语。`i` 元素并不表示文本是否重要，它只是显示它与周围文本有所不同。

- **Strong Importance (`strong`) element**: marks text that has strong importance.
  **强烈重要性（` 强烈 `）元素** ：标记具有强烈重要性的文本。

  ```html
  <p>
    <strong>Warning:</strong> This product may cause allergic reactions.
  </p>
  ```

- **Bring Attention To (`b`) element**: used to bring attention to text that is not important for the meaning of the content. It's commonly used to highlight keywords in summaries or product names in reviews.
  **引起注意（`b`）元素** ：用于关注对内容意义不重要的文本。它通常用于在摘要中突出关键词，或在评论中突出产品名称。

  ```html
  <p>
    We tested several products, including the <b>SuperSound 3000</b> for audio quality, the <b>QuickCharge Pro</b> for fast charging, and the <b>Ecoclean Vacuum</b> for cleaning. The first two performed well, but the <b>Ecoclean Vacuum</b> did not meet expectations.
  </p>
  ```

- **Description List (`dl`) element**: used to represent a list of term-description groupings.
  **描述列表（`dl`）元素** ：用于表示术语描述分组的列表。

- **Description Term (`dt`) element**: used to represent the term being defined.
  **描述术语（`dt`）元素** ：用于表示被定义的术语。

- **Description Details (`dd`) element**: used to represent the description of the term.
  **描述详情（`dd`）元素** ：用于表示术语的描述。

  ```html
  <dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
  </dl>
  ```

- **Block Quotation (`blockquote`) element**: used to represent a section that is quoted from another source. This element has a `cite` attribute. The value of the `cite` attribute is the URL of the source.
  **引用``**块元素：用于表示引用自其他来源的段落。该元素具有`引用`属性。`cite` 属性的值是源代码的 URL。

  ```html
  <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    "Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"
  </blockquote>
  ```

- **Citation (`cite`) element**: used to attribute the source of the referenced work visually. Marks up the title of the reference.
  **引用（`citation`）元素** ：用于可视化地标明所引用作品的来源。标记参考文献标题。

  ```html
  <div>
    <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
      "Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"
    </blockquote>
    <p>
      -Quincy Larson, <cite>How to learn to Code and Get a Developer Job [Full Book].</cite>
    </p>
  </div>
  ```

- **Inline Quotation (`q`) element**: used to represent a short inline quotation.
  **内联引号（`q`）元素** ：用于表示短的内联引号。

  ```html
  <p>
    As Quincy Larson said,
    <q cite="https://www.freecodecamp.org/news/learn-to-code-book/">
      Momentum is everything.
    </q>
  </p>
  ```

- **Abbreviation (`abbr`) element**: used to represent an abbreviation or acronym. To help users understand what the abbreviation or acronym is, you can show its full form, a human readable description, with the `title` attribute.
  **缩写（`abbr`）元素** ：用于表示缩写或缩略词。为了帮助用户理解缩写或缩写，你可以展示其完整形式——一个人类可读的描述，并带有`标题`属性。

  ```html
  <p>
    <abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.
  </p>
  ```

- **Contact Address (`address`) element**: used to represent the contact information.
  **联系地址（` 地址 `）元素** ：用于表示联系信息。

- **(Date) Time (`time`) element**: used to represent a date and/or time. The `datetime` attribute is used to translate dates and times into a machine-readable format.
  **（日期） 时间（` 时间 `） 元素** ：用于表示日期和/或时间。`datetime` 属性用于将日期和时间转换为机器可读格式。

  ```html
  <p>
    The reservations are for the <time datetime="20:00">20:00 </time>
  </p>
  ```

- **ISO 8601 Date (`datetime`) attribute**: used to represent dates and times in a machine-readable format. The standard format is `YYYY-MM-DDThh:mm:ss`, with the capital `T` being a separator between the date and time.
  **ISO 8601 日期（`datetime`）属性** ：用于表示机器可读格式的日期和时间。标准格式为 `YYYY-MM-DDThh：mm：ss`，大写 `T` 作为日期和时间的分隔符。

- **Superscript (`sup`) element**: used to represent superscript text. Common use cases for the `sup` element would include exponents, superior lettering and ordinal numbers.
  **上标（`sup`）元素** ：用于表示上标文本。`sup` 元素的常见用例包括指数、高级字母和序数。

  ```html
  <p>
    2<sup>2</sup> (2 squared) is 4.
  </p>
  ```

- **Subscript (`sub`) element**: used to represent subscript text. Common use cases for the subscript element include chemical formulas, footnotes, and variable subscripts.
  **下标（`sub`）元素** ：用于表示下标文本。下标元素的常见用例包括化学式、脚注和变量下标。

  ```html
  <p>
    CO<sub>2</sub>
  </p>
  ```

- **Inline Code (`code`) element**: used to represent a fragment of computer code.
  **内联代码（` 代码 `）元素** ：用于表示计算机代码的片段。

- **Preformatted Text (`pre`) element**: represents preformatted text
  **预格式化文本（`pre`）元素** ：表示预格式化文本

  ```html
  <pre>
    <code>
      body {
        color: red;
      }
    </code>
  </pre>
  ```

- **Unarticulated Annotation (`u`) element**: used to represent a span of inline text which should be rendered in a way that indicates that it has a non-textual annotation.
  **未表达注释（`u`）元素** ：用于表示一段内联文本，应以表示其非文本注释的方式表示。

  ```html
  <p>
    You can use the unarticulated annotation element to highlight
    <u>inccccort</u> <u>spling</u> <u>issses</u>.
  </p>
  ```

- **Ruby Annotation (`ruby`) element**: used for annotating text with pronunciation or meaning explanations. An example usage is for East Asian typography.
  **红宝石注释（`ruby`）元素** ：用于注释文本并附有发音或含义解释。一个例子是东亚排版。

- **Ruby fallback parenthesis (`rp`) element**: used as a fallback for browsers lacking support for displaying ruby annotations.
  **Ruby 备用括号（`rp`）元素** ：用于不支持显示 Ruby 注释的浏览器的备选。

- **Ruby text (`rt`) element**: used to indicate text for the ruby annotation. Usually used for pronunciation, or translation details in East Asian typography.
  **Ruby Text （`rt`） 元素** ：用于表示 Ruby 注释的文本。通常用于发音或东亚排版中的翻译细节。

  ```html
  <ruby>
    明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp>
  </ruby>
  ```

- **Strikethrough (`s`) element**: used to represent content that is no longer accurate or relevant.
  **删除线元素 ``**：用于表示内容不再准确或相关。

  ```html
  <p>
    <s>Tomorrow's hike will be meeting at noon.</s>
  </p>
  <p>
    Due to unforeseen weather conditions, the hike has been canceled.
  </p>
  ```

- **Internal links**: used to link to another section of the page by using `href="#id"` on an `a` element and giving the destination element the same `id`. This is commonly used for skip links, table of contents, or long pages with multiple sections.
  **内部链接** ：用于通过在 `a` 元素上使用 `href=“#id”`，并赋予目标元素相同的 `ID` 来链接到页面的另一部分。这通常用于跳过链接、目录或包含多个部分的长页面。

```html
<a href="#about-section">Go to About Section</a>

<section id="about-section">
  <h2>About</h2>
  <p>This is the about section of the page.</p>
</section>
```

# Semantic HTML Quiz 语义 HTML 测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What is presentational HTML?
  什么是演示性 HTML？

  Presentational HTML is used for embedding multimedia content.
  演示 HTML 用于嵌入多媒体内容。

  Presentational HTML determines the website's overall layout and navigation structure.
  展示性 HTML 决定了网站的整体布局和导航结构。

  Presentational HTML controls how data is stored on the server.
  演示性 HTML 控制数据如何存储在服务器上。

  Presentational HTML uses elements to control the appearance of content, rather than its meaning or structure.
  展示性 HTML 使用元素来控制内容的外观，而非其意义或结构。

  Correct! 正确！

- 2.

  What is the role of the `pre` element?
  `前`元素的作用是什么？

  It is used to represent a placeholder inside a web component.
  它用于表示网页组件中的占位符。

  It is used to represent preformatted text.
  它用于表示预格式化的文本。

  Correct! 正确！

  It is used to convey seriousness or strong importance.
  它用来传达严肃性或强烈的重要性。

  It is used to display an indicator showing the completion progress of a task.
  它用于显示任务完成进度的指示器。

- 3.

  What is the role of the `h1` element?
  `H1` 元素的作用是什么？

  It is used to group multiple heading elements on the page.
  它用于将页面上的多个标题元素分组。

  It serves as a container for the meta data in the HTML document.
  它作为 HTML 文档中元数据的容器。

  It represents the root or top level element for the HTML document.
  它代表 HTML 文档的根元素或顶层元素。

  It defines the main heading of a webpage, indicating its primary topic.
  它定义了网页的主要标题，表明其主要主题。

  Correct! 正确！

- 4.

  What is the role of the `address` element?
  `地址`元素的作用是什么？

  It formats text as superscript.
  它将文本格式化为上标。

  It creates a navigation menu for the website.
  它为网站创建导航菜单。

  It specifies the font size for the main content.
  它指定了主要内容的字体大小。

  It is used to represent contact information for a section on a web page.
  它用于表示网页上某一部分的联系方式。

  Correct! 正确！

- 5.

  Which of the following elements holds no semantic meaning?
  以下哪些元素没有语义意义？

  `article`

  `main`

  `div`

  Correct! 正确！

  `footer`

- 6.

  Which of the following elements is used to represent a specific moment in time?
  以下哪些元素用于代表某个特定时间点？

  `div`

  `time`

  Correct! 正确！

  `output`

  `ins`

- 7.

  What is a typical use case of the `ruby` element?
  `Ruby` 元素的典型使用场景是什么？

  It specifies the document's character encoding.
  它指定了文档的字符编码。

  It inserts a table for displaying tabular data.
  它插入一个表格用于显示表格数据。

  It is used to show the pronunciation of East Asian characters.
  它用于显示东亚字符的发音。

  Correct! 正确！

  It embeds a video or audio player in the document.
  它在文档中嵌入视频或音频播放器。

- 8.

  Which element is used to highlight keywords in summaries or product names in reviews?
  在总结中用哪个元素突出关键词，或在评论中突出产品名称？

  `template`

  `b`

  Correct! 正确！

  `table`

  `ruby`

- 9.

  What is the role of the `u` element?
  `U` 元素的作用是什么？

  It styles text with custom fonts.
  它用自定义字体来样式文本。

  It is used to represent inline text that has non-textual annotation applied.
  它用于表示带有非文本注释的内联文本。

  Correct! 正确！

  It specifies the document's character encoding.
  它指定了文档的字符编码。

  It creates a dropdown menu for selecting options.
  它会创建一个下拉菜单用于选择选项。

- 10.

  Which of the following elements is used to represent an extended quotation?
  以下哪些元素用于表示扩展引文？

  `blockquote`

  Correct! 正确！

  `textarea`

  `article`

  `sup`

- 11.

  Which of the following elements is used to provide a description, or definition for the term inside a description list?
  以下哪一项元素用于描述或描述列表中该术语的定义？

  `dt`

  `dd`

  Correct! 正确！

  `dl`

  `div`

- 12.

  Which of the following elements is typically used with the `code` element?
  以下哪些元素通常用于`代码`元素？

  `pre`

  Correct! 正确！

  `div`

  `ins`

  `summary`

- 13.

  Which of the following attributes is used to translate dates and times into a machine-readable format?
  以下哪些属性用于将日期和时间转换为机器可读格式？

  `alt`

  `datetime`

  Correct! 正确！

  `accept`

  `rel`

- 14.

  Why is it important to not skip heading levels?
  为什么不跳过航向高度很重要？

  Skipping heading levels improves website design aesthetics.
  跳过标题层级可以提升网站设计美观。

  Skipping heading levels enhances page loading speed.
  跳过标题等级可以提升页面加载速度。

  Skipping heading levels can confuse screen readers and hinder content accessibility by disrupting the logical content hierarchy.
  跳过标题级别会让屏幕阅读器感到困惑，并通过破坏逻辑内容层级而阻碍内容的可访问性。

  Correct! 正确！

  Skipping heading levels makes text appear in different colors.
  跳过标题层级会使文本呈现不同颜色。

- 15.

  Which of the following is a deprecated presentational HTML element?
  以下哪一个是已被弃用的演示 HTML 元素？

  `font`

  Correct! 正确！

  `div`

  `footer`

  `article`

- 16.

  Which of the following elements is used to represent navigation links?
  以下哪一个元素用于表示导航链接？

  `nav`

  Correct! 正确！

  `figure`

  `div`

  `section`

- 17.

  Which of the following elements represents a description term inside a description list?
  以下哪些元素代表描述列表中的描述词？

  `dd`

  `dt`

  Correct! 正确！

  `del`

  `dfn`

- 18.

  What is the role of the `i` element?
  `i` 元素的作用是什么？

  It is used to format numerical data and sort it from smallest to largest.
  它用于格式化数值数据，并从小到大进行排序。

  It is used to represent idiomatic text, technical terms, and taxonomical designations.
  它用于表示习语文本、技术术语和分类学名称。

  Correct! 正确！

  It is used to represent text that has been marked for reference purposes.
  它用于表示已标记为参考目的的文本。

  It is used to provide a caption or legend for disclosure boxes.
  它用于为披露框提供说明或说明。

- 19.

  Which of the following elements is used to emphasize text?
  以下哪些元素用于强调文本？

  `em`

  Correct! 正确！

  `anchor`

  `div`

  `optgroup`

- 20.

  Which of the following attributes is used to specify the source or reference of the quoted content for a blockquote?
  以下哪项属性用于指定块状引用内容的来源或参考？

  `cite`

  Correct! 正确！

  `class`

  `alt`

  `lang`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。