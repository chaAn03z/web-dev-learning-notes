# Semantic HTML  2

## 一、语义HTML的重要性Semantic HTML

### 1、为什么你应该关心语义Semantic HTML？

Semantics are the meaning of words, or phrases, in a language. In HTML, which is a language, elements have their own semantic meaning too. In fact, you can think of your HTML document like you would a text document. And much like a text document, you might have headings, images, bold text, and other formatting.
语义学是指语言中词语或短语的含义。在 HTML 中，作为一种语言，元素也有它们自己的语义含义。事实上，你可以把你的 HTML 文档当作文本文档来看待。就像文本文档一样，你可能会有标题、图片、加粗文字和其他格式。

The semantic meaning of an element refers to what special information that element conveys. The semantic meaning of a `p` element, for example, is a paragraph of text:
元素的语义意义指的是该元素传达的特殊信息。例如，`p` 元素的语义含义是一段文本：

```html
<p>
  Let me tell you about my fantastic holiday in Paris.
  I saw the impressive Eiffel Tower up close!
</p>
```

Most elements have semantic meaning. The `div` element is one of the very few that does not. But why is this important?
大多数元素具有语义意义。`div` 元素是极少数不支持的元素之一。但这为什么重要？

First and foremost, using proper semantic HTML will ensure the best experience for users with assistive technology like screen readers. But also, semantic HTML can improve your search rankings. This is referred to as search engine optimization, or SEO.
首先，使用正确的语义 HTML 将确保使用屏幕阅读器等辅助技术的用户获得最佳体验。但语义 HTML 也能提升你的搜索排名。这被称为搜索引擎优化（SEO）。

Finally, using correct semantic elements can improve your development experience. Rather than having to sift through a bunch of developments to find your navigation bar, you can edit the `nav` element directly and know what you're changing. Throughout this section, you will learn more about these topics, how to use semantic elements, and why semantic HTML is so important.
最后，使用正确的语义元素可以提升你的开发体验。你不必在一堆开发中筛选导航栏，而是直接编辑`导航`nav元素，知道你要改什么。在本节中，您将深入了解这些主题、如何使用语义元素，以及为什么语义 HTML 如此重要。

### 2、为什么良好结构层级Structural Hierarchy很重要？

The most important aspect of creating a structural hierarchy is the proper use of heading elements. Heading elements are numbered as `h1`, `h2`, `h3`, and so on. These numbers represent the heading level for that element.
创建结构层级最重要的方面是正确使用标题元素。标题元素编号为 `h1`、`h2`、`h3` 等。这些数字代表该元素的航向水平。

Much like a text document, you do not want to use heading levels in the incorrect order. Your `h1` element is your top-level heading. You will rarely have more than one of these on a page, and it should typically come before all of your content.
就像文本文档一样，你不希望标题等级顺序错误。你的 `h1` 元素是你的最高层级方向。你很少会在一个页面上出现超过一个，通常应该放在所有内容之前。

Your `h2` element is your subheading. It should always come after your `h1` and might come after some introductory text. Unlike an `h1` element, you can have multiple `h2` elements on your page. You'll often do this to delineate different sections of content.
你的 `h2` 元素就是你的副标题。它应该总是放在`你的 H1` 表格之后，有时会在一些介绍文字之后。与 `h1` 元素不同，你的页面上可以有多个 `h2` 元素。你通常会这样做来划分内容的不同部分。

Following the pattern, your `h3` element should always come after an `h2` element. That is, you should never skip directly from `h1` to `h3`. You can, however, have multiple heading elements at the same level. For example, this code is correct:
按照这个规律，` 你的 h3` 元素应该总是在 `h2` 元素之后。也就是说，你绝不应该直接从 `h1` 跳到 `h3`。不过，你可以在同一层级同时拥有多个标题元素。例如，这段代码是正确的：

```html
<section>
  <h1>freeCodeCamp</h1>
  <h2>Learn Front-End Development</h2>
  <h2>Learn Back-End Development</h2>
</section>
```

But this code would not be correct, because `h3` comes before `h2`.
但这个代码不正确，因为 `h3` 在 `h2` 之前。

It may be tempting to use a specific heading element because of its styling, such as `h1` for large text:
由于样式设计，可能会诱人使用特定的标题元素，例如大字用 `h1`：

```
<article>
  <p>
    Here is some
    <h1>Large Text</h1>
  </p>
</article>
```

<article>
  <p>
    Here is some
    <h1>Large Text</h1>
  </p>
</article>

**Instead, you should choose the appropriate element for your document structure and use CSS to achieve the styling you'd like.**
**相反，你应该为文档结构选择合适的元素，并用 CSS 实现你想要的样式。**

Using the right hierarchy is important for accessibility. Assistive technologies, like screen readers, rely on the structure of a web page to determine how to parse and announce that web page to the user. Using an `h3` element after an `h1` might cause a screen reader user to believe they have accidentally skipped over important content, due to the lack of an `h2` element.
使用正确的层级结构对于无障碍非常重要。辅助技术，如屏幕阅读器，依赖网页的结构来决定如何解析并向用户宣布该网页。在 `h1` 后使用 `h3` 元素可能会让屏幕阅读器用户误以为自己跳过了重要内容，因为缺少 `h2` 元素。

Proper structure is also important for SEO. Search engines use automation to parse the content of your web page and determine when and where it should show up in results. If your structure is malformed, search engines may not be able to rank you very well in the relevant search results.
合理的结构对 SEO 也很重要。搜索引擎利用自动化解析网页内容，并决定何时何地显示在结果中。如果你的结构不完整，搜索引擎可能无法在相关搜索结果中很好地排到你。

Finally, depending on how incorrect your structure is, your HTML may not even be technically valid. When this happens, the web browser has to effectively guess what you meant to do. And what it guesses might not even be what you want at all.
最后，根据你的结构有多不准确，你的 HTML 甚至可能在技术上都不成立。当这种情况发生时，网页浏览器必须有效地猜测你的意图。而且它猜测的可能根本不是你想要的。

As you have learned today, there are many reasons to use the proper structural hierarchy for your page. Keep this in mind as you build new projects.
正如你今天所学，使用正确的页面结构层级有很多原因。在你构建新项目时，请记住这一点。

### 3、演示Presentational HTML 和语义Semantic HTML（big/font..）有什么区别？

Presentational HTML focuses on the appearance and style of the content. In the early days of HTML, developers would use elements like the `center`, `big`, and `font` elements. But in modern web development you shouldn't use these types of elements, because of their limitations and negative impact on accessibility and maintainability.
**展示性 HTML 关注内容的外观和风格。在 HTML 的早期，开发者会使用center`中心元素、`` big大字`体元素和font`字体`元素。但在现代网页开发中，你不应该使用这类元素，因为它们的局限性以及对可访问性和可维护性的负面影响。**

Many presentational HTML elements are deprecated, which means that they are outdated and no longer recommended. There are better ways to get the same results. However, it is helpful to know that they exist, so we'll take a look at some examples.
**许多展示性 HTML 元素已被弃用，这意味着它们已经过时，不再推荐使用。**有更好的方法可以达到同样的结果。不过，了解它们的存在会很有帮助，所以我们将来看一些例子。

The `font` element is a deprecated element used to set the font size and color of the text. Here's an example of a `font` element.
`字体`font元素是一个已弃用的元素，用于设置文本的字体大小和颜色。这里有一个字`体`元素的例子。

Enable the interactive editor and change the size from 5 to 7 to see the font increase.
启用交互式编辑器，并将字体大小从5改为7，可以看到字体大小增加。

<font size="7" color="blue">This text is blue and large.</font>

This example sets the color of the text to `blue` and the size to a value of `5`. The range for the `size` attribute is from `1` to `7`, with `1` being the smallest and `7` being the largest. The default value is `3`, if you don't set the value explicitly.
本示例将文本颜色设置为`蓝色 `，大小为 `5`。` 体型`size属性的范围是 `1` 到 `7,1` 是`最小，7` 是``最大。默认值是 `3`，如果你没有明确设置这个值。

While this element still works, you should not use it because the font size and color should always be set in CSS, not in HTML.
**虽然这个元素仍然有效，但你不应该使用它，因为字体大小和颜色应该始终在 CSS 中设置，而不是 HTML 中。**

The `center` element is another deprecated element that is used to center the content horizontally within its container. Here's an example of the `center` element that contains text and a paragraph element.
`中心`center元素是另一个被弃用的元素，用于将内容水平置中于容器内。这里有一个包含文本和段落元素的`中心`元素示例。

Enable the interactive editor and add `center` tags around the `<p>Another example text.</p>` to see it centered on the page.
启用交互式编辑器，并在 `<p>Another example text.</p>示例文字周围添加中心标签。</p>` 以显示页面居中。

```
<center>
  This text is centered.
  <p>HTML is awesome.</p>
</center>

<p>Another example text.</p>
```



<center>
  This text is centered.
  <p>HTML is awesome.</p>
</center>

<p>Another example text.</p>

And next, we have the `big` element. This is another deprecated presentational HTML element that makes the enclosed text one level bigger than its surrounding text. Here we have an example that defines a paragraph with two parts.
接下来是`大`big元素。这是另一个已废弃的展示性 HTML 元素，使随附文本比周围文本大一级。这里有一个例子，定义了一段由两部分组成的段落。

Enable the interactive editor and add `big` tags around the `Some other text` and see the changes in the preview window.
启用交互式编辑器，并在`其他文本`周围添加`大`标签，在预览窗口中查看变化。

```
<p>
  This text has a normal font size.
  <big>This text is larger.</big>
  Some other text.
</p>
```

<p>
  This text has a normal font size.
  <big>This text is larger.</big>
  Some other text.
</p>

Remember that font size should always be set with CSS, so you should not use this element in modern HTML.
请记住，字体大小应始终用 CSS 设置，因此现代 HTML 中不应使用该元素。

These were examples of presentational HTML elements. But all of them are deprecated and no longer recommended. So what should you use instead? Let's see.
这些都是展示 HTML 元素的例子。但这些都已被弃用，不再推荐。那么你应该用什么代替呢？我看看。

Semantic HTML is now the recommended practice. It describes the content of the elements, so it's much easier to read, understand, and maintain.
**语义 HTML 现已成为推荐的实践。**它描述了元素的内容，因此更容易阅读、理解和维护。

Search engines can easily understand your website when you use semantic HTML. It's also helpful for accessibility purposes, because screen readers need semantic information to describe what's on the web page.
当你使用语义 HTML 时，搜索引擎可以轻松理解你的网站。这对无障碍也很有帮助，因为屏幕阅读器需要语义信息来描述网页内容。

Examples of semantic HTML elements include:
语义 HTML 元素的例子包括：

- The `header` element for defining the header of the document, or section.
  用于定义文档或章节头部的head元素。
- The navigation section element, `nav`, for sections with navigation links.
  导航部分`元素，nav导航 `，用于带有导航链接的部分。
- The `section` element for grouping related information.
  用于分组相关信息的`部分`section元素。
- The `figure` element for illustrations and diagrams.
  图`示figure元素用于`插图和示意图。

This is an example of a `header` element that contains a navigation section element.
这是一个包含导航节元素的`头`部元素示例。

Enable the interactive editor and add a `<a href="#">Products</a>` inside of the `nav` and see the changes in the preview window.
启用交互式编辑器，并在`导航nav`内添加 `<a href=“#”>Products</a>`，预览窗口中查看更改。

```
<header>
  <nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <!--Add the products link here-->
    <a href=“#”>Products</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

The semantic elements clearly show their purpose within the HTML structure. There are many different semantic HTML elements. You will definitely find one that fits the needs of your project.
语义元素在 HTML 结构中明确展示了它们的用途。HTML 有许多不同的语义元素。你一定会找到适合你项目需求的。

Great work. Now you know the difference between presentational and semantic HTML: semantic HTML describes the content, while presentational HTML focuses on the appearance.
干得好。现在你知道了演示 HTML 和语义 HTML 的区别：语义 HTML 描述内容，而演示 HTML 关注外观。

## 二、理解细致语义元素Nuanced Semantic Elements

### 1、何时用强调元素Emphasis Element（em）而不是惯用文本元素 Idiomatic Text Element（i）？

When Should You Use the Emphasis Element Over the Idiomatic Text Element?

These elements are very closely related to the concepts of presentational and semantic HTML. The idiomatic text element, `i`, was originally used for presentational purposes to display the text in italics. But now, it is frequently used for highlighting alternative voice or mood, idiomatic terms from another language, technical terms, and thoughts.
这些元素与呈现 HTML 和语义 HTML 的概念密切相关。**惯用文本元素 `i` 最初用于展示，**用斜体显示文本。但现在，**它经常用来突出替代语态或语气、来自其他语言的习语、专业术语和思想。**

Here is an example from the official HTML spec, using the `i` element to show an idiomatic phrase in French.
这里有一个官方 HTML 规范中的例子，使用 `i` 元素来展示法语的惯用短语。

```
<p>There is a certain <i lang="fr">je ne sais quoi</i> in the air.</p>
```

<p>There is a certain <i lang="fr">je ne sais quoi</i> in the air.</p>

The `lang` attribute inside the open `<i>` tag is used to specify the language of the content. In this case, the language would be French. The `i` element does not indicate if the text is important or not, it only shows that it's somehow different from the surrounding text.
**open 的 `<i>` 标签中的 `lang` 属性用于指定内容的语言。在这种情况下，语言将是法语。`i` 元素并不表示文本是否重要，它只是显示它与周围文本有所不同。**

If you do need to emphasize the importance of the text, you can use a similar semantic element called the emphasis element, `em`. This is usually recommended if you need to provide more context. You should use this element for parts of the text that require a special emphasis compared to surrounding text. It's usually limited to only a few words, because it can alter the meaning of the sentence.
**如果你确实需要强调文本的重要性，**可以使用类似的语义元素，**称为强调元素，`em`。**如果你需要提供更多背景，通常建议这样做。你应该在需要特别强调的文本部分使用这个元素。通常只能用几个词，因为这可能会改变句子的含义。

This is an example of the emphasis element within a paragraph.
这是段落中强调元素的一个例子。

```
<p>
  Never give up on <em>your</em> dreams.
</p>
```

<p>
  Never give up on <em>your</em> dreams.
</p>

You can see the sentence `Never give up on your dreams`. Notice that the word `your` will be emphasized, because it's inside this element. In the browser you would see the word `your` is italicized to tell readers that this is an important word in the sentence.
你可以看到那句话：Never give up on your dreams。注意“`your`”这个词会被强调，因为它位于该元素内。在浏览器中，你会看到“`your`”一词被斜体表示，以告知读者这是句子中的重要词。

Even if it looks the same when the text was inside the idiomatic text element, the semantic emphasis element conveys its meaning and importance behind the scenes.
**即使文本在成语元素中看起来相同，语义强调元素在幕后传达其意义和重要性。**

It's important to know that these elements should not be used for presentational purposes only. **If you need to display the text in italics, but the text doesn't have a special purpose, style, or meaning in the paragraph, you should use CSS instead.**
**需要知道的是，这些元素不应仅仅用于展示目的。如果你需要用斜体显示文本，但段落中没有特殊用途、风格或含义，你应该用 CSS。**

### 2、什么时候应该使用强元素 Strong Element (strong)而非引起注意元素Bring Attention To Element（b）？

The "bring attention to" element, `b`, is commonly used to highlight keywords in summaries, or product names in reviews. Usually, browsers display this text in boldface. Here's an example using the `b` element to highlight product names in this review:
“引起关注”` 元素 b，` **通常用于总结中突出关键词或评论中的产品名称。**通常，**浏览器会以加粗显示这些文本。**这里有一个用 `b` 元素突出产品名称的示例：

```
<p>
  We tested several products, including the <b>SuperSound 3000</b> for audio
  quality, the <b>QuickCharge Pro</b> for fast charging, and the
  <b>EcoClean Vacuum</b> for cleaning. The first two performed well, but the
  <b>EcoClean Vacuum</b> did not meet expectations.
</p>
```

<p>
  We tested several products, including the <b>SuperSound 3000</b> for audio
  quality, the <b>QuickCharge Pro</b> for fast charging, and the
  <b>EcoClean Vacuum</b> for cleaning. The first two performed well, but the
  <b>EcoClean Vacuum</b> did not meet expectations.
</p>
The browser renders these parts of the text as bold text. This visual emphasis will draw readers attention to the product names.
浏览器会将这些部分的文本渲染为加粗文字。**这种视觉重点会吸引读者注意产品名称。**

If you need to emphasize the importance of the text, you should use the `strong` element instead of the `b` element.
如果你需要**强调文本的重要性**，应该**用`强元素`而不是 `b` 元素。**

`strong` is a semantic HTML element that emphasizes text that is crucial, or urgent. This is an example where the `strong` element is used to label a very important warning about the potential allergic reactions that customers may have to a product:
`强（strong`）是一种强调关键或紧急文本的语义 HTML 元素。这是一个用`强元素`标记非常重要警告的例子，提醒客户可能对产品产生过敏反应：

```
<p>
  <strong>Warning:</strong> This product may cause allergic reactions.
</p>
```

<p>
  <strong>Warning:</strong> This product may cause allergic reactions.
</p>

The `strong` element communicates that sense of urgency.
`强烈`的元素传达了紧迫感。

Visually both are very similar, because they are both rendered as bold by default. But their meanings are quite different. While the "bring attention to" element only draws attention to the text, without indicating the higher level of importance, the `strong` element does more than that. It conveys a sense of importance, or urgency. This is their main difference.
视觉上两者非常相似，因为它们默认都是加粗的。但它们的含义却截然不同。**虽然“引起注意”元素只是吸引注意力，而非表明其重要性更高，而`强元素`则远不止于此。它传达出重要性或紧迫感。这是它们的主要区别。**

To choose between them, **consider the purpose of the text and its importance within the surrounding content.**
在选择时，请考虑文本的目的及其在周围内容中的重要性。

### 3、什么是描述列表Description Lists(dl,dt/dd)，什么时候应该使用它们？

Description lists are perfect for presenting terms and definitions in an organized and easy-to-read format, like in a glossary, or real dictionary, where you can find words with their corresponding definitions.
**描述列表非常适合以有序且易读的形式呈现术语和定义，比如词汇表或真正的词典，在那里你可以找到带有对应定义的单词。**

This is an example of a description list in HTML with two terms and their corresponding details.
这是一个 HTML 描述列表的示例，包含两个术语及其对应细节。

Enable the interactive editor and try uncommenting the code to see the new detail item show up in the preview window.
启用交互式编辑器，尝试取消注释代码，这样预览窗口中会显示新的详细内容。

```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
  <!-- <dt>JS</dt>
  <dd>JavaScript</dd> -->
</dl>
```

<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
   <dt>JS</dt>
  <dd>JavaScript</dd> 
</dl>

In this case the terms are the acronyms HTML and CSS, and the **details** are their expansions. The details could also be **definitions**, or **other information related to the terms.**
在这里，术语是 HTML 和 CSS 这两个缩写，细节是它们的扩展。这些细节也可以是定义，或者与这些术语相关的其他信息。

You will need three HTML elements to define a description list. First, the description list element, `dl`, which is the container for the entire list. You can see it wraps around all the other elements of the description list in the example.
你需要三个 HTML 元素来定义描述列表。**首先是描述列表元素 `dl`，它是整个列表的容器。**你可以看到它包裹了描述列表中的所有其他元素。

Then, one description term element, `dt`, for each term. In this case the description list has **two terms,** HTML and CSS, so it has two of these elements.
然后，**每个术语都有一个描述项元素 `dt`   term。**在这种情况下，描述列表包含两个术语，HTML 和 CSS，因此包含这两个元素。

And finally, after each term you will find a description details element, `dd`, for the description, or details associated with that term. In this example, they are Hypertext Markup Language and Cascading Style Sheets.
最后，**每个词后你会看到描述细节`元素 dd detail，` 代表描述或与该词相关的细节。**在这个例子中，它们分别是超文本标记语言和层叠样式表。

In the browser, you would see each term followed by its corresponding description. By default, the descriptions are slightly more indented towards the right to distinguish them visually.
在浏览器中，你会看到每个术语后面跟着对应的描述。默认情况下，描述会稍微缩进向右侧，以便视觉上区分。

But description lists are not limited to only terms and definitions. They are much more versatile than that. Here we have a recipe with two ingredients.
但描述列表不仅限于术语和定义。它们比这更灵活。这里有一个包含两种食材的食谱。

```
<dl>
  <dt>Flour</dt>
  <dd>2 cups</dd>
  <dt>Sugar</dt>
  <dd>1/2 cup</dd>
  <!-- <dt>Vegetable Oil</dt>
  <dd>2 tablespoons</dd> -->
</dl>
```

<dl>
  <dt>Flour</dt>
  <dd>2 cups</dd>
  <dt>Sugar</dt>
  <dd>1/2 cup</dd>
   <dt>Vegetable Oil</dt>
  <dd>2 tablespoons</dd> 
</dl>

he entire description list is within a description list element. The first ingredient, `Flour`, is within a description term element. Then, you can see how much of this ingredient you will need: `2 cups`. This is within a description details element directly after its corresponding ingredients.
整个描述列表都包含在描述列表元素中。第一个成分面`粉`位于描述词元素中。然后，你可以看看需要多少这种成分：`2 杯 `。这位于描述详情元素中，紧接着对应的成分。

And the same structure is repeated for `Sugar`. In this case, the recipe has only two ingredients, but if there were more the same structure could be repeated throughout the description list.
同样的结构也适用于 `《糖》`。在这种情况下，食谱只有两种成分，但如果有更多，同样的结构可以在描述列表中重复使用。

In the browser, you would see the ingredients aligned to the left, and the measurements indented to separate them visually.
在浏览器中，你会看到成分排列在左侧，尺寸也以缩进方式区分。

Other use cases for description lists include product specifications, frequently asked questions, contact information, and metadata. Essentially, when you have two related pieces of information in a key-value pair format, where one acts as a label, the key, and the other acts as additional related information, the value, you can use a description list.
**描述列表的其他用例包括产品规格、常见问题、联系方式和元数据。**本质上，**当你有两个相关的信息，以键值对的形式出现，其中一个作为标签键，另一个作为附加相关信息值时，你可以使用描述列表。**

```html
<!DOCTYPE html> 
<html lang="en"> 
    <head> 
        <meta charset="UTF-8"> 
        <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
        <title>List of Browsers and Descriptions</title> 
    </head> 
    <body> 
        <h1>List of Major Web Browsers</h1> 
        <dl>
            <dt>Google Chrome</dt>
            <dd>This is a free web browser developed by Google and first released in 2008.</dd>

            <dt>Firefox</dt>
            <dd>This is a free web browser developed by the Mozilla Corporation and first created in 2004.</dd>

            <dt>Safari</dt>
            <dd>This browser was developed by Apple and is the default browser for iPhone, iPad and Mac devices.</dd>

            <dt>Brave</dt>
            <dd>This is a free web browser first released in 2016 that is based on the Chromium web browser.</dd>

            <dt>Arc</dt>
            <dd>This is a free Chromium based web browser first released in 2023 by The Browser Company.</dd>
        </dl>
    </body> 
</html>
```

## 三、与文本Text和时间语义元素TimeSemanticElements的工作

### 1、HTML 中的块状Block引号和 Inline 内联Quotes引号是如何工作的？(blockquote /q)

In HTML, quoted elements are used to distinguish quoted text from the surrounding content. This gives the quoted text a format that is easy to identify.
在 HTML 中，**引用元素用于区分引用文本与周围内容。**这使得**引用文本具有易于识别的格式**。

You should use the block quotation element for representing a section quoted from another source. It's mainly used for extended quotations. If the source of the quote has an address, you can cite it with the `cite` attribute. The value of this attribute should be a valid URL. This is an example of a quote within a block quotation element:
你应该用**块引文元素来表示引用自其他来源的部分。**它**主要用于长篇引用。**如果**引用来源有地址，你可以用cite`引用`属性引用**。该**属性的值应为有效的 URL**。这是一个块引号元素中的引用示例：

```html
<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
  "Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"
</blockquote>
```

<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
  "Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"
</blockquote>

This element has a `cite` attribute. The value of the `cite` attribute is the URL of the source. While this attribute doesn't change the presentation of the block quote, it's very helpful for giving screen readers and search engines more information about the quote. In the browser, you'll see that the text is slightly indented.
该元素具有`引用`属性。**`cite` 属性的值是源代码的 URL。虽然这个属性不会改变引用的呈现方式，但它对屏幕阅读器和搜索引擎提供更多关于引用的信息非常有用。**在浏览器中，你会看到文字略有缩进。

If you want to start and end the block quote with quotation marks, you may need to write them explicitly within the text. You can write the text directly within the block quotation element, like I just did, or wrap it within one or more paragraph elements. This is helpful when the text has multiple paragraphs, but you want to keep them within the same block quote. Here's an example with four paragraphs:
如果你想用引号开头和结尾，可能需要在正文中明确写出引号。你可以像我刚才那样，直接把文本写在引号块元素里，或者用一个或多个段落元素包裹。当文本有多段，但你希望它们保持在同一段引号内时，这很有帮助。这里有一个有四个段落的例子：

```html
<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
  <p>Build your projects. Show them to your friends. Build projects for your friends.</p>
  <p>Build your network. Help the people you meet along the way. What goes around comes around. You'll get what's coming to you.</p>   
  <p>It is not too late. Life is long.</p>
  <p>You will look back on this moment years from now and be glad you made a move.</p>
</blockquote>
```

<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
  <p>Build your projects. Show them to your friends. Build projects for your friends.</p>
  <p>Build your network. Help the people you meet along the way. What goes around comes around. You'll get what's coming to you.</p>   
  <p>It is not too late. Life is long.</p>
  <p>You will look back on this moment years from now and be glad you made a move.</p>
</blockquote>

All the paragraphs are contained within the same block quotation element, so they are part of the same quotation. You can see that the element has a `cite` attribute with the URL of the source. In the browser, you'll see that the four paragraphs are aligned relative to each other, but they are indented relative to their container.
所有段落都包含在同一个引号单元内，因此它们属于同一个引文。你可以看到该元素带有源代码的 `cite` 属性。在浏览器中，你会看到这四个段落彼此对齐，**但相对于容器是缩进的。**

So far I've been using the `cite` attribute to attribute the source of the quotation, but the attribute doesn't really show the source to the user. It only works behind the scenes.
到目前为止，我一直用 `cite` 属性来给引用的来源加注，但这个属性并没有真正显示出用户的来源。这只能在幕后运作。

If you want to attribute the source visually, you can add **a citation element, `cite`, outside of the block quotation element.** This is different from the **`cite` attribute**. The **citation element is an HTML element that you can use to mark up the title of a referenced creative work like a book article, song, film, website, or research paper. Here's an example:**
**如果你想视觉化地注明来源，可以在引用元素外添加引用元素 `cite`。**这与`引用`属性不同。**引用cite元素是一个 HTML 元素，可以用来标记引用的创意作品标题，比如书籍文章、歌曲、电影、网站或研究论文。**举个例子：（cite充当element元素和attribute属性是有区别的）

```html
<div>
  <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?
  </blockquote>
  <p>—Quincy Larson, <cite>How to Learn to Code and Get a Developer Job [Full Book].</cite></p>
</div>
```

<div>
  <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?
  </blockquote>
  <p>—Quincy Larson, <cite>How to Learn to Code and Get a Developer Job [Full Book].</cite></p>
</div>

The block quotation element contains quoted text. Below the element you can see a paragraph element with the name of the author, followed by a citation element. The citation element contains the title of the book where the quotation came from.
块引号元素包含引号文本。在元素下方，你可以看到一个段落元素，上面写着作者的名字，后面跟着一个引用元素。引用元素包含引用来源书籍的书名。

If you go to the browser, now the source will be clearly visible and see that the quote comes from a book written by Quincy Larson. The title of this book is `How to Learn to Code and Get a Developer Job`.
如果你打开浏览器，现在会清楚地看到来源，并看到引用来自昆西·拉尔森写的一本书。本书名为 `How to Learn to Code and Get a Developer Job` 。

​		You should use block quotes like these for long quotations from other sources. But sometimes you will only need to quote a few words within a larger paragraph.
​		**对于来自其他来源的长引文，你应该使用这样的块状引号。但有时你只需要在较长的段落中引用几个词。**

That's exactly what the inline quotation element is for. It's for short inline quotations from other sources. Most modern browsers will add quotation marks around the inline quote automatically when you use this element. This is an example:
**这正是内联引号元素的作用。它是针对其他来源的简短内联引用。**大多数现代浏览器在使用该元素时会**自动在内嵌引号周围添加引号。**举个例子：

```html
<p>
  As Quincy Larson said,
  <q cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Momentum is everything.
  </q>
</p>
```

<p>
  As Quincy Larson said,
  <q cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Momentum is everything.
  </q>
</p>

You can see a paragraph element that contains text. Part of the text is an inline quote, because it's within the inline quotation element. You can also add a `cite` attribute to attribute the source.
你可以看到包含文本的段落元素。文本中有部分是内联引号，因为它位于内联引号元素中。你也可以添加`引用`cite属性来注明来源。

This works exactly the same as it did with the block quotation element. There won't be any visual changes, but it will give screen readers and search engines more information about the quote.
这和块引号元素的原理完全一样。不会有视觉上的更改，但会让屏幕阅读器和搜索引擎获得更多关于这句话的信息。

In the browser, you'll see that the quoted text is part of the paragraph and it's surrounded by quotation marks. Most modern browsers will add these quotation marks automatically.
在浏览器中，你会看到引号文本是段落的一部分，并且被引号包围。大多数现代浏览器会自动添加这些引号。

What's the difference between block quotes and inline quotes? You should use block quotes for extended quotations from other sources and inline quotes for short quotations from other sources that should be part of existing paragraphs.
块状引号和内联引号有什么区别？**你应该用块引号表示来自其他来源的扩展引用，对于其他来源的短引文，这些引用应包含在现有段落中。**

### 2、你如何在 HTML 中显示缩写Display Abbreviations？(abbr)

An abbreviation is a shortened form of a word or phrase. For example, "Dr" followed by a period, is an abbreviation for the word "doctor".
缩写是单词或短语的缩写。例如，“Dr”后跟句号，是“doctor”一词的缩写。

There are two common forms of abbreviations: **acronyms and initialisms.**
常见的缩写有两种形式：**首字母缩略词和缩写。**

An **acronym** is a word formed from the initial letters of a phrase, with each letter representing the first letter of a word in that phrase.
**缩略词**是由短语的首字母组成的词，每个字母代表该短语中单词的首字母。

GUI is an example of an **acronym.** It stands for Graphical User Interface. By taking the **first letters** of each word G, U, and I, you get the acronym GUI.
**GUI** 是一个缩写的acronym例子。它代表**图形用户界面（Graphical User Interface）**。通过取每个单词的首字母 G、U 和 I 来获得缩写 **GUI**。读作：美[ˌdʒi ju ˈaɪ]

An **initialism** is formed from the initial letters of a phrase, **with each letter representing the first letter of a word in that phrase.**
缩写由短语的首字母组成，每个字母代表该短语中单词的首字母。

For example, HTML is an initialism; it stands for HyperText Markup Language and is pronounced by spelling out each letter H, T, M, L.
例如，HTML 是一个 initialism缩写;它代表超文本标记语言（HyperText Markup Language），**发音方式是拼写每个字母 H、T、M、L。**读作：H\T\M\L

Both acronyms and initialisms are types of abbreviations. The distinction is acronyms are pronounced as words and initialisms are pronounced as individual letters.
缩略词acronyms和缩写 initialisms都是缩写的类型。区别在于**缩略词发音为单词**，**缩写发音为单个字母**。

They are very helpful for writing more concise text, especially when they are well-known and easy to understand in a given context.
它们对于写出更简洁的文本非常有帮助，尤其是在特定语境下既知名又易于理解时。

If you need to display abbreviations such as acronyms or initialisms in HTML, the abbreviation element is exactly what you're looking for. You should always explain their full meaning when you use them for the first time. Then you can use the abbreviation element to highlight them and provide more details.
如果你需要在 HTML 中显示缩写，比如acronyms or initialisms ，缩写元素正是你要找的。你第一次使用它们时，应该始终解释它们的完整含义。然后你可以用缩写元素突出显示，提供更多细节。

Here's an example where you can see a paragraph with the sentence `HTML is the foundation of the web`:
这里有一个例子，你可以看到一段带有以下句子 `HTML is the foundation of the web` 的段落：

```html
<p><abbr>HTML</abbr> is the foundation of the web.</p>
```

<p><abbr>HTML</abbr> is the foundation of the web.</p>

The initialism HTML is within an abbreviation element. In the browser, you'll see that nothing has really changed. It still looks like normal text. The abbreviation element is providing helpful context behind the scenes, but users will still see the initialism as normal text.
**缩写 HTML 包含缩写元素。在浏览器里，你会看到其实什么都没变。看起来还是普通文字。缩写元素提供了幕后有用的背景信息，但用户仍会将缩写视为普通文本。**

If you want to help users understand what this initialism means, you can show its full form with the `title` attribute.
**如果你想帮助用户理解这个缩写的含义，可以用`标题`title属性显示其完整形式。**

The `title` attribute is optional, but if you decide to include it, it must be a human readable description of the abbreviation, acronym, or initialism.
**`标题title`属性是可选的，但如果你决定包含它，必须是对缩写、缩略语或缩写的人类易读描述。**

Let's take the same example as before, but add the `title` attribute. It will be `HyperText Markup Language`, the expanded form of the initialism:
我们用之前的例子，但加上`标题`属性。它将是`超文本标记语言 `，即缩写的扩展形式：

```html
<p><abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.</p>
```

<p><abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.</p>

当鼠标移上去就会显示

Usually, the style of the abbreviation element will change when you add this attribute. The specific style will depend on the browser. Some browsers may display a dotted underline, while others may convert the contents to small caps, or even assign certain default styles, such as a dotted underline. When the user hovers over the abbreviation with the mouse, the full form is displayed as a tooltip.
**通常，添加该属性时缩写元素的样式会发生变化。具体的风格取决于浏览器。**有些浏览器可能会显示**虚线下划线**，而有些则可能将内容转换为**小写字母**，甚至赋予某些**默认样式**，如虚线下划线。**当用户用鼠标悬停在缩写上时，完整表格会以提示显示。**

While you don't necessarily need to use the abbreviation element for every abbreviation on your web page, it's recommended for those that might be unclear and those that might need additional context.
虽然你不必为网页上的每个缩写都使用缩写元素，但**对于那些可能不清楚或需要额外背景的人，建议使用缩写元素。**

You should use your best judgment to find the right balance between information and presentation to avoid cluttering the text while being clear and concise.
你**应当用最佳判断力在信息与呈现之间找到恰当的平衡**，**避免文字显得杂乱，同时保持清晰简洁。**

### 3、你如何在 HTML 中显示地址Display Addresses ？(address)

The contact address element is used to represent contact information for a section on a web page. The `address` element is versatile and can be used for business pages, author pages, personal sites, and more.
**联系地址元素用于表示网页上某一部分的联系信息**。**` 地址`元素非常灵活，可用于商业页面、作者页面、个人网站等。**

When it comes to building out your website's contact sections, you should use the semantic `address` element over a generic element like a `div`.
在构建网站的联系人部分时，你应该使用**语义address`地址`元素**element，而不是像 `div` 这样的通用元素。

Here is an example of using the `address` element for a company contact page:
以下是公司联系页面使用`地址`元素的一个示例：

```html
<address>
  <h2>Company Name</h2>
  <p>
    1234 Elm Street<br />
    Springfield, IL 62701<br />
    United States
  </p>
  <p>Phone: <a href="tel:+15555555555">+1 (555) 555-5555</a></p>
  <p>Email: <a href="mailto:contact@company.com">contact@company.com</a></p>
</address>
```

<address>
  <h2>Company Name</h2>
  <p>
    1234 Elm Street<br />
    Springfield, IL 62701<br />
    United States
  </p>
  <p>Phone: <a href="tel:+15555555555">+1 (555) 555-5555</a></p>
  <p>Email: <a href="mailto:contact@company.com">contact@company.com</a></p>
</address>

In this example, there is the company name, physical address, phone, and email information. For the physical address, the line break element, `br`, is used to show the division between the street name, city, and country.
在这个例子中，有公司名称、物理地址、电话和电子邮件信息。对于物理地址，**换行元素 br** 用于显示街道``名称、城市和国家之间的划分。

For the phone number, we have an anchor element with the `href` value set for telephone numbers. The `tel:+` value inside the `href` attribute creates a clickable link to initiate a phone call on certain devices that support that.
**对于电话号码，我们有一个锚元素，`href` 值设置为电话号码**。`href` **属性中的 `tel：+` 值会创建一个可点击的链接，在支持该接口的设备上发起电话。**

For the email address, another anchor element is used with the `href` value set to a `mailto` link. `mailto` links are used in HTML documents to allow users to open a new email within their preferred email client.
**对于电子邮件地址，使用另一个锚元素，`href` 值设置为 `mailto` 链接**。`Mailto` **链接用于 HTML 文档中，允许用户在其偏好的邮件客户端中打开新邮件。**

One of the downsides of using a `mailto` link is that users often perceive it as spam. Unfortunately, a lot of spammers will use this option to send emails to users. So just keep that in mind when you're using it.
**使用`邮件链接`的一个缺点是用户常常将其视为垃圾邮件。不幸的是，很多垃圾邮件发送者会用这个选项给用户发送邮件。所以使用时请记住这一点。**

### 4、你如何在 HTML 中显示时间和日期Display Times and Dates ？(time)

The **`time` element** is used to represent a specific moment in time.
**`时间time`元素用于表示某个特定的时间时刻。**

Here is an example using the `time` element to represent twenty hundred hours, or eight PM in the evening.
这里有一个用`时间`元素表示二十点，也就是晚上八点的例子。

```html
<p>The reservations are for <time datetime="20:00">20:00 </time></p>
```

<p>The reservations are for <time datetime="20:00">20:00 </time></p>

The **`datetime` attribute** is used to translate dates and times into a machine-readable format.
**`datetime` 属性**用于**将日期和时间转换为机器可读格式。**

This is important, because it helps with search engine results and helps the browser process date and time information more effectively.
**这很重要，因为它有助于搜索引擎结果，并帮助浏览器更有效地处理日期和时间信息。**

The value for the `datetime` attribute must be either a valid year, valid month, valid time, local date, global date, or valid duration string.
`datetime` 属性的值必须是有效的年份、有效月份、有效时间、本地日期、全局日期或有效持续时间字符串。

Here is another example of using the time element to represent a particular date:
这里还有另一个用时间元素表示特定日期的例子：

```html
<p>
  The graduation will be on <time datetime="2024-06-15T15:00">June 15</time>
</p>
```

<p>
  The graduation will be on <time datetime="2024-06-15T15:00">June 15</time>
</p>

The value for the `datetime` attribute is in the ISO 8601 format. ISO 8601 is an international standard to represent dates and times.
**`datetime` 属性的值采用 ISO 8601 格式。**ISO 8601 是**一个用于表示日期和时间的国际标准。**YYYY-MM-DDTHH:MM:SS

The first part of that value is the year, month and day. The capital T in the value is a separator between the date and time.
该数值的第一部分是**年份、月份和日期。**值中的大写 **T 是日期和时间之间的分隔符。**

The fifteen hundred hours would be three PM in the afternoon.
15点是 threePM。

Whenever you need to represent events, publication dates, or appointments, it is best to use the `time` element.
**无论何时需要代表事件、出版日期或约会，最好利用`时间`time元素。**

#### **※Build Quincy's Job Tips Page※工作Tip页面

> <img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251204072832234.png" alt="image-20251204072832234" style="zoom: 33%;" />

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Quincy's Tips for Getting a Developer Job</title>
  </head>
  <body>
    <h1>Quincy's Tips for Getting a Developer Job</h1>
    <p>
      Learning to code is hard, but as Quincy Larson says,
      <q cite="https://www.freecodecamp.org/news/learn-to-code-book/">You can become a developer.</q>
    </p>

    <main>
      <section>
        <h2>Envisioning Success</h2>
        <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
          Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?
        </blockquote>
        <p cite="https://www.freecodecamp.org/news/learn-to-code-book/">
          —Quincy Larson, <cite>How to Learn to Code and Get a Developer Job [Full Book]</cite>
        </p>
      </section>
      <section>
        <h2>Importance of Networking</h2>
        <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
          <p>So much of getting a job is who you know.</p>
          <p>It's OK to be an introvert, but you do need to push your boundaries.</p>
          <p>Create GitHub, Twitter, LinkedIn, and Discord accounts.</p>
          <p>Go to tech meetups and conferences. Travel if you have to.</p>
        </blockquote>
      </section>
      <section>
        <h2>Importance of Building a Reputation</h2>
        <blockquote cite = "https://www.freecodecamp.org/news/learn-to-code-book/">
        <p>Share short video demos of your projects.</p>
        <p>Keep applying to speak at bigger and bigger conferences.</p>
        <p>Hang out at hackerspaces and help people who are even newer to coding than you.</p>
        </blockquote>
      </section>
    </main>
  </body>
</html>
```

## 四、处理专业语义元素Specialized Semantic Elements

### 1、如何在 HTML 中显示数学方程和化学式？ Mathematical Equations/Chemical Formulas   (sup sub)

The **superscript element** is used to display a piece of text as a superscript. A superscript is a symbol or letter printed above the normal line of text.
上标superscript（sup）元素用于**将文本显示为上标**。**上标是印在正常文本行上方的符号或字母。**

Here is an example using the superscript element to illustrate exponents (to see the previews, enable the interactive editor):
这里有一个**使用上标元素来展示指数的示例**（要查看预览，请启用交互式编辑器）：

```html
<p>2<sup>2</sup> (2 squared) is 4.</p>
```

<p>2<sup>2</sup> (2 squared) is 4.</p>

In this example, the number 2 is wrapped in `sup` tags to represent the superscript inside the paragraph. In the preview window, you will see that the second number 2 is smaller and slightly higher than the first number 2.
在这个例子中，数字 2 被包裹在 `sup` 标签中，以表示段落内的上标。在预览窗口中，你会看到第二个数字 2 比第一个数字 2 小且略高。

Common use cases for the superscript element would include exponents, superior lettering, and ordinal numbers. Here is an example using the superscript element for superior lettering (to see the previews, enable the interactive editor):
上标元素的常见用例包括**指数、高级字母和序数。**这里有一个使用上标元素进行高级字母的示例（要查看预览，请启用交互式编辑器）：

```html
<p>
  Monseigneur is often written as <strong>M<sup>gr</sup></strong>.
</p>
```

<p>
  Monseigneur is often written as <strong>M<sup>gr</sup></strong>.
</p>

Superior lettering refers to letters written in superscript, usually to indicate abbreviations. The letters `g` and `r` are wrapped inside superscript tags to illustrate the abbreviation in this example.
**上字母指的是用上标书写的字母，通常用来表示缩写。**字母 `g` 和 `r` 被包裹在上标标签中，以说明本例中的缩写。

It is important to note that the superscript element should only be used for typographical reasons. If you want to style a piece of text with a raised baseline, then you should use CSS instead of the superscript element.
需要注意的是，上标元素应仅用于排版原因。**如果你想用凸起的基线来为文本做样式，那么你应该用 CSS 代替上标元素。**

To represent chemical equations inside HTML, you would use the subscript element. This element uses a subscript which displays a lowered baseline using smaller text.
**要在 HTML 中表示化学方程，使用下标元素sub<sub>。**该元素使用下标，显示降低的基线，使用较小的文本。

Here is an example of using the subscript element to show the chemical representation for carbon dioxide (to see the previews, enable the interactive editor):
以下是使用下标元素展示二氧化碳化学表示的示例（欲查看预览，请启用交互式编辑器）：

```html
<p>CO<sub>2</sub></p>
```

<p>CO<sub>2</sub></p>

The number two is wrapped inside `sub` tags to illustrate that the character should be a subscript.
数字 2 被包裹在`子`标签内，以说明该字符应为下标。

Common use cases for the subscript element include chemical formulas, footnotes, and variable subscripts.
下标元素的常见用例包括化学式、脚注和变量下标。

### 2、你如何用 HTML 表示计算机代码 Computer Code？(code)

The inline code element is used to represent short snippets of code inside text. Common use cases for the code element would be for technical articles and documentation pages.
**内联代码元素用于表示文本中的短代码片段**。代码元素的**常见用例是技术文章和文档页面**。

Here is an example of using the `code` element to show a CSS code snippet:
这里是一个使用`代码`元素展示 CSS 代码片段的示例：

```html
<p>
  To set the text color to blue in CSS, use the following code:
  <code>color: blue;</code>
</p>
```

In this example, the CSS `color` property is used to set the text color to `blue`. By wrapping this code snippet inside `<code>` tags, it communicates to the browser that the text is a piece of inline code.
在这个例子中，**CSS `颜色`属性被用来将文本颜色设置为`蓝色 `**。**通过将该代码片段包裹在 `<code>` 标签中**，它**向浏览器传达文本是一段内嵌代码**。

The browser will apply default styles for content inside of the `code` element. The default styling is a monospaced font.
**浏览器会为`代码`元素内的内容应用默认样式**。**默认样式是等宽字体**。

The `code` element is meant to represent a single line of code. If you want to represent multiple lines of code, you will need to place a `code` element inside a preformatted text element.
`代码`**code元素**旨在**表示一行代码**。如果你想表示多行代码，**你需要在预格式化的文本元素中放入一个`代码`code元素**。<pre>

**The preformatted text element is used to represent preformatted text.** Here is an example of using the preformatted text element to show a CSS declaration:
**预格式化文本元素用于表示预格式化文本。**这里是一个使用预格式化文本元素来展示 CSS 声明的示例：

```html
<pre>
  <code>
    body {
      color: red;
    }
  </code>
</pre>
```

<pre>
  <code>
    body {
      color: red;
    }
  </code>
</pre>

When using the `pre` element, you will need to be mindful of spacing because it will display exactly as written inside the HTML document.
**使用`<pre>`前置元素时，你需要注意间距，因为它会完全按照 HTML 文档中写的字面显示。**

In the browser, you will see that the code is indented several spaces to the right. If you were to change the indentation in the code example, then you will see a difference in indentation on the screen.
在浏览器中，你会看到**代码在右侧缩进了好几个空格。**如果**你在代码示例中更改缩进，屏幕上会看到缩进的差异。**

When it comes to including code examples inside your HTML document, you should use the `code` element for short inline examples.
在 HTML 文档中包含代码示例时，你应该用`代码`元素来做简短的内联示例。

If you need to display longer code snippets, then you will need to use the `pre` and `code` elements.
**如果你需要显示较长的代码片段，就需要使用`前置`pre和`代码`code元素。**

### 3、U、S 和 Ruby 元素具体用于什么，它们是如何工作的？（u/s/Ruby）

The unarticulated annotation element, or `u` element for short, is used to represent inline text that has non-textual annotation applied.
**未表达注释元素，简称 `u` 元素，用于表示应用了非文本注释的内联文本。**

Here is an example of using the `u` element to highlight various spelling errors:
以下是使用 `u` 元素突出各种拼写错误的示例：

```html
<p>
  You can use the unarticulated annotation element to highlight
  <u>inccccort</u> <u>spling</u> <u>issses</u>.
</p>
```

<p>
  You can use the unarticulated annotation element to highlight
  <u>inccccort</u> <u>spling</u> <u>issses</u>.
</p>

In the example, the words `incorrect`, `spelling`, and `issues` are misspelled. The default styling for the `u` element is a black underline underneath the text.
**在示例中，` 错误（incorrect`）、` 拼写（spelling`）和`问题（issues`）等词被拼写错误。**U**` 元素U的`默认样式是文字下方有黑色底线。**

In HTML4, the `u` element was used for styling purposes. But in HTML5, the `u` element should only be used to indicate that text has non-textual annotation applied.
**在 HTML4 中，`u` 元素用于样式设计。**但在 **HTML5 中，`u` 元素仅用于表示文本应用了非文本注释。**

If you want to style a piece of text with an underline, you should use CSS instead of HTML.
**如果你想用下划线来样式一条文本，应该用 CSS 代替 HTML。**

The strikethrough element, or `s` element for short, should be used to represent when text is no longer accurate or relevant. Here is an example of using the `s` element to show the cancellation of an activity:
**划线元素，简称 `s` 元素，应用于表示文本不再准确或相关。**以下**是使用 `s` 元素表示活动取消的示例**：

```HTML
<p><s>Tomorrow's hike will be meeting at noon.</s></p>

<p>Due to unforeseen weather conditions, the hike has been canceled.</p>
```

<p><s>Tomorrow's hike will be meeting at noon.</s></p>

<p>Due to unforeseen weather conditions, the hike has been canceled.</p>

In this example, the first sentence is crossed out because the hike was canceled due to weather reasons.
在这个例子中，第一句话被划掉了，因为徒步因天气原因被取消了。

The `s` element should never be used to just to show changes to a document. More appropriate elements in that case would be the deleted text element and the inserted text element.
**`s` 元素绝不应仅仅用来显示文档的变更。**在**这种情况下，更合适的元素是删除文本元素和插入文本元素。**

The `ruby` element represents small text shown above or below the main text. It is typically used to show the pronunciation of East Asian characters. Here is the `ruby` element example from the MDN web docs page:
**`红宝石`ruby元素**代表**显示在主文本上方或下方的小文字**。它**通常用于显示东亚字符的发音**。这是 **MDN 网页文档页面上的 `Ruby` 元素示例：**

```html
<ruby> 明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp> </ruby>
```

<ruby> 明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp> </ruby>

The `rp` element, or ruby fallback parenthesis element, is used as a fallback for browsers lacking support for displaying ruby annotations.
**`rp` 元素，或称 ruby 备用括号元素，用于不支持显示 ruby 注释的浏览器。**

The `rt` element, or ruby text element, is used to indicate text for the ruby annotation. This text is usually used for pronunciation, or translation details in East Asian typography.
**`rt` 元素，或称 Ruby 文本元素，用于表示 Ruby 注释的文本**。这段**文字通常用于东亚排版中的发音或翻译细节**。

While the `ruby` element can be used for other types of annotations, the most common use case is for East Asian typography.
**虽然`红宝石`ruby元素可用于其他类型的注释，但最常见的用例是东亚排版。**

### 4、练习

#### ※Build a Cat Blog Page 猫咪博客

 navigation导航

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Mr. Whiskers' Blog</title>
    <meta charset="UTF-8" />
  </head>
  <body>
    <header>
      <h1>Welcome to Mr. Whiskers' Blog Page!</h1>
      <figure>
        <img
          src="https://cdn.freecodecamp.org/curriculum/css-photo-gallery/1.jpg"
          alt="a cat in the garden"
        />
        <figcaption>Mr. Whiskers in the Garden</figcaption>
      </figure>
      <nav>
        <ul>
          <li><a href="#about">About</a></li>
          <li><a href="#posts">Posts</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </header>
    <main>
      <section id="about">
        <h2>About</h2>
        <p>
          Hi there! I'm Jane Doe, a passionate writer who finds endless inspiration in the antics of my beloved cat, Mr. Whiskers.
        </p>
        <p>
          His playful nature and boundless energy keeps me on my toes. I love him so much.
        </p>
      </section>
      <section id="posts">
        <h2>Posts</h2>

        <article>
          <h3>Mr. Whiskers' First Day Home</h3>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
        </article>
        <article>
          <h3>Mr. Whiskers' First Bath</h3>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
        </article>
        <article>
          <h3>Mr. Whiskers' First Birthday Party</h3>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
          <p>
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas. Quisquam quod, voluptates, quae, quos
            quibusdam dolorum quia nemo repudiandae quidem voluptatum quas.
          </p>
        </article>
      </section>
    </main>
    <footer>
        <section id="contact">
            <h2>Contact</h2>
            <address>
                <p>Phone: <a href="tel:5555555555">555-555-5555</a></p>
                <p>Email: <a href = "mailto:fake@email.com">fake@email.com</a></p>
            </address>
        </section>
    </footer>
  </body>
</html>
```

#### ※Build a Event Hub活动中心

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Event Hub</title>
</head>

<body>
    <header>
        <h1>Event Hub</h1>
        <nav>
            <ul>
                <li><a href = "#upcoming-events">Upcoming Events</a></li>
                <li><a href = "#past-events">Past Events</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <section id = "upcoming-events">
            <h2>Upcoming Events</h2>
            <article>
                <h3>Upc 1 Event</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas.</p>
            </article>
            <article>
                <h3>Upc 2 Event</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas.</p>
            </article>
        </section>
        <section id = "past-events">
            <h2>Past Events</h2>
            <article>
                <h3>event</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas.</p>
                <img src = "https://cdn.freecodecamp.org/curriculum/labs/past-event1.jpg" alt= "past-event1">
            </article>
            <article>
                <h3>event</h3>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quisquam
            quod, voluptates, quae, quos quibusdam dolorum quia nemo repudiandae
            quidem voluptatum quas.</p>
                <img src = "https://cdn.freecodecamp.org/curriculum/labs/past-event2.jpg" alt = "past-event2">
            </article>
        </section>
    </main>
</body>

</html>
```

