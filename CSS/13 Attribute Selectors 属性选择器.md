# 13 Attribute Selectors 属性选择器

## 一、使用属性选择器Attribute Selectors

### 1、什么是属性选择器？它如何用来针对带有 href 和 title 属性的链接？

The attribute selector in CSS is a powerful tool that allows you to target HTML elements based on their attributes. This means you can apply styles to elements that have specific attributes or even certain values for those attributes.
**CSS 中的属性选择器是一个强大的工具，可以让你根据属性定位 HTML 元素**。

这意味着**你可以对拥有特定属性甚至某些属性值的元素应用样式**。

It's particularly useful when you want to style elements dynamically or when class names alone don't provide enough specificity.
**当你想动态地样式化元素，或者单靠类名无法提供足够具体性时，它尤其有用**。

For example, you can use the attribute selector to target all links that have an href attribute. This is especially handy when you want to apply a uniform style to all links on a page.
**例如，你可以使用属性选择器来针对所有带有 href 属性的链接。当你想为页面上的所有链接应用统一样式时，这尤其方便**。

Here's how you can use the attribute selector to target links with the href attribute:
以下是你如何使用属性选择器来针对带有 href 属性的链接的方法：

```CSS
a {
  display: block;
}

a[href] {
  color: blue;
  text-decoration: underline;
}
```

This CSS rule will apply a blue color and an underline to any link that includes an href attribute, ensuring that all clickable links are styled consistently.
该 CSS 规则会对包含 href 属性的链接应用蓝色和下划线，确保所有可点击链接样式一致。

But attribute selectors can be more specific. Suppose you want to target only the links that have a title attribute. The title attribute often provides additional information about the link, and you might want to style these links differently to indicate that they have extra information available. Here's how you can do it:
**但属性选择器可以更具体。假设你只想针对带有标题属性的链接。 标题属性通常会提供关于链接的更多信息，你可能需要对这些链接进行不同的样式，以表明它们有更多可用信息**。以下是你可以这样做的方法：

```CSS
<link rel="stylesheet" href="styles.css">
<a href="https://example.com" title="Example link with a title attribute">Example link with a title attribute</a>
<a>Example link without a title or href attribute</a>

a {
  display: block;
}

a[title] {
  font-weight: bold;
  text-decoration: none;
}
```

This rule applies bold text and removes the underline from any link with a title attribute. It's a great way to visually differentiate these links from others on the page.
**该规则应用加粗文字，并移除带有标题属性的链接下的下划线**。

这是视觉上区分这些链接与页面上其他链接的好方法。

You can also combine attribute selectors to get even more precise. For example, if you want to style links that have both href and title attributes, you can do this:
你还可以组合属性选择器，以获得更精准的效果。例如，如果你想为同时具有 href 和 title 属性的链接做样式，可以这样做：

![image-20251224165125214](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224165125214.png)

```CSS
<link rel="stylesheet" href="styles.css">
<a href="https://example.com" title="Example link with a title attribute">Example link with a title attribute</a>
<a>Example link without a title or href attribute</a>

a {
  display: block;
}

a[href][title] {
  display:block;
  color: green;
}
```

In this case, only links that contain both href and title attributes will be styled with green text. This level of control is what makes attribute selectors so powerful in CSS.
**此时**，**只有包含 href 和 title 属性的链接才会用绿色文字样式**。**这种控制层次正是属性选择器在 CSS 中如此强大的原因**。

Another example for an attribute selector is to match a single value within a space-separated list of values in an attribute.
另一个属性选择器的例子是**匹配属性中空格分隔的值列表中的单个值**。

Here is an example of an anchor element with multiple classes:
这里是一个具有多类的锚元素示例：

```html
<a href="https://example.com" class="btn primary large">Visit Example Site</a>
```

To target this specific anchor element, you can use the following selector:
要针对这个特定的锚点元素，您可以使用以下选择器：

![image-20251224165353118](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224165353118.png)

```CSS
a[class~="primary"] {
  color: red;
  font-weight: bold;
}
```

The [attr~=value] syntax is used here to target all anchor elements where the class attribute contains the word "primary".
**这里使用 [attr~=value] 语法来定位所有类class属性中包含 “primary” 字的锚元素。**

If you need to target an element where the attribute value is prefixed by a specific value, then you can use the [attr^=value] syntax. Here is an example:
如果你需要针对一个属性值前缀特定值的元素，可以使用 [attr^=value] 语法。这里有一个例子：

```CSS
<link rel="stylesheet" href="styles.css">
<a href="https://example.com" class="btn primary large">Visit Example Site</a>
a[href^="https://"] {
  color: green;
  text-decoration: underline;
}
```

![image-20251224165431519](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224165431519.png)

In this example, the a[href^="https://"] selector will target all anchor elements where the href attribute value starts with "https://".
**在这个例子中，a[href^=“”https://“] 选择器会针对所有 href 属性值以 ”https://“ 开头的锚点元素。**

To target elements where the attribute value ends with a specific value, you can use the [attr$=value] syntax. Here is an example:
要针对属性值以特定值结尾的元素，可以使用 [attr$=value] 语法。这里有一个例子：

```CSS
<link rel="stylesheet" href="styles.css">
<a href="https://example.com">Visit Example Site</a>
a[href$=".com"] {
  color: darkgreen;
  text-decoration: underline dotted;
}
```

![image-20251224165515687](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224165515687.png)

In this example, the a[href$=".com"] selector will target all anchor elements where the href attribute value ends with .com.
在此示例中，a[href$=“”.com“] 选择器将针对所有 href 属性值以 .com 结尾的锚点元素。

Using attribute selectors not only enhances the styling of your webpage but also improves accessibility by making interactive elements like links more distinguishable based on their attributes.
使用属性选择器不仅提升网页的样式，还能通过使链接等互动元素根据属性更易区分，从而提升可访问性。

### 2、如何使用属性选择器来针对带有 lang 和 data-lang 属性的元素？

When building multilingual websites or handling custom data attributes, you often need to style elements based on the language they contain or specific data values.
**在构建多语言网站或处理自定义数据属性时，通常需要根据元素所包含的语言或特定数据值来设计样式**。

The lang and data-lang attributes are commonly used for these purposes, and the attribute selector in CSS allows you to apply styles based on these attributes effectively.
**lang 和 data-lang 属性通常用于这些目的**，**CSS 中的属性选择器允许你有效地基于这些属性应用样式**。

The lang attribute is used in HTML to specify the language of the content within an element. You might want to style elements differently based on the language they are written in, especially on a multilingual website.
**lang 属性用于 HTML 中指定元素内内容的语言。你可能需要根据元素的语言来设计不同的样式，尤其是在多语言网站上**。

Here's an example of how you can use the attribute selector to target elements with a specific lang attribute:
这里有一个示例，说明你可以如何使用属性选择器来针对具有特定 lang 属性的元素：

```CSS
<link rel="stylesheet" href="styles.css">
<p lang="en">This is an English paragraph.</p>
<p lang="fr">Ceci est un paragraphe en français.</p>

p[lang="en"] {
  font-style: italic;
}
```

This CSS rule applies italic styling to any paragraph element where the lang attribute is set to English (en). This could be useful for emphasizing English text in a document that includes multiple languages.
**该 CSS 规则对任何将 lang 属性设置为 English （en） 的段落元素应用斜体样式**。

**这有助于在包含多种语言的文档中强调英文文本**。

Similarly, you can use the attribute selector to target elements with a data-lang attribute.
**同样，你也可以用属性选择器来定位带有 data-lang 属性的元素**。

Custom data attributes like data-lang are commonly used to store additional information in elements, such as specifying the language used within a specific section of text.
自定义数据属性如 **data-lang 常用于存储元素中的额外信息**，**例如指定文本特定部分中使用的语言**。

```CSS
<link rel="stylesheet" href="styles.css">
<p data-lang="fr">Ceci est un paragraphe en français.</p>
<p data-lang="en">This is a paragraph in English.</p>
p[data-lang="fr"] {
  color: blue;
}
```

In this case, any p element with a data-lang attribute set to French (fr) will have its text color changed to blue. This allows you to quickly identify and style sections of content based on the language information stored in the data-lang attribute.
在这种情况下，任何将 data-lang 属性设置为法语（fr）的 p 元素，其文本颜色将被更改为蓝色。**这允许你快速根据 data-lang 属性中存储的语言信息识别和样式化内容部分**。

Attribute selectors like these provide a powerful way to apply conditional styling based on the metadata embedded within your HTML, making your web pages more dynamic and context-aware.
**像这样的属性选择器为基于 HTML 中嵌入的元数据应用条件样式提供了强大的方式，使网页更加动态且具备上下文感知**。

### 3、如何使用属性选择器来针对带有属性类型的有序列表元素？

When working with ordered lists in HTML, the type attribute allows you to specify the style of numbering used, such as numerical, alphabetical, or Roman numerals.
**在 HTML 中处理有序列表时， 类型属性允许你指定使用的编号样式，如数字、字母或罗马数字**。

The type attribute can be set on an ol (ordered list) element to control the numbering format:
类型属性可以设置为 ol（有序列表）元素以控制编号格式：

- 1 for numerical lists (such as 1, 2, 3, ...),
  对于数值列表（如 1、2、3、......）为 1，
- A for uppercase alphabetical lists (such as A, B, C, ...),
  A 表示大写字母列表（如 A、B、C、等），
- a for lowercase alphabetical lists (such as a, b, c, ...),
  对于小写字母列表（如 a、b、c 等），
- I for uppercase Roman numerals (such as I, II, III, ...),
  I 表示大写罗马数字（如 I、II、III、...），
- i for lowercase Roman numerals (such as i, ii, iii, ...).
  小写罗马数字（如 i、ii、iii、......）使用 i。

Here's how you can use the attribute selector to target an ordered list with a specific type attribute:
以下是如何使用属性选择器来针对具有特定类型属性的有序列表的方法：

```CSS
<link rel="stylesheet" href="styles.css">
<ol type="A">
  <li>Item 1</li>
  <li>Item 2</li>
</ol>
ol[type="A"] {
  color: purple;
  font-weight: bold;
}
```

![image-20251224171158895](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224171158895.png)

In this example, the CSS rule will apply purple text and bold font weight to any ordered list that uses uppercase alphabetical numbering, which is specified by type="A".
在这个例子中，**CSS 规则会对任何使用大写字母编号的有序列表应用紫色文本和加粗字体粗细**，**该列表由类型=“A” 来指定**。

Similarly, you can target ordered lists that use lowercase Roman numerals by selecting those with type="i":
同样，你可以通过选择类型 =“i” 的有序列表来针对使用小写罗马数字的列表：

```CSS
<link rel="stylesheet" href="styles.css">
<ol type="i">
  <li>Item 1</li>
  <li>Item 2</li>
</ol>
ol[type="i"] {
  color: green;
}
```

![image-20251224171207992](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224171207992.png)

This rule will change the text color to green for any ordered list that uses lowercase Roman numerals.
该规则会将任何使用小写罗马数字的有序列表的文本颜色变为绿色。

The ability to style ordered lists based on their type attribute gives you greater control over the appearance of lists in your document, allowing for customization based on how content is structured.
根据类型属性对有序列表进行样式，可以让你更好地控制文档中列表的外观，从而根据内容结构进行定制。

## 二、实践

### 1、Build a Balance Sheet 构建资产负债表



## ![image-20251224171400115](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224171400115.png)

You want this particular element to be hidden from screen readers, so give it the aria-hidden attribute set to true.你希望这个特定元素对屏幕阅读器隐藏，所以把它设置成 aria hidden 属性为 true。

aria-hidden="true"

```
<table>
    <caption>Assets</caption>
    <thead>
    	<tr>
            <td></td>data cell
            <th></th>header cell
            <th></th>
        	<th></th>
     	</tr>
    </thead>
    <tbody></tbody>
</table>
```

The td element indicates a data cell, while the th element indicates a header cell.
td 元素表示数据单元，th 元素表示头单元格。

![image-20251224173329949](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224173329949.png)

The CSS clip property is used to define the visible portions of an element. Set the span[class~="sr-only"] selector to have a clip property of rect(1px, 1px, 1px, 1px).
CSS clip 属性用于定义元素的可见部分。将 span[class~=“sr-only”] 选择器设置为 rect（1px， 1px， 1px， 1px）的剪辑属性。

The clip-path property determines the shape the clip property should take. Set the clip-path property to the value of inset(50%), forming the clip-path into a rectangle within the element.
**剪辑路径属性决定剪辑属性应呈现的形状**。**将剪辑路径属性设置为嵌入（50%） 值，将剪辑路径形成元素内的矩形**。

```CSS
<h1>
          <span class="flex">
            <span>AcmeWidgetCorp</span>这个是:first-of-type
            <span>Balance Sheet</span>
          </span>
        </h1>

h1 .flex span:first-of-type{
  font-size:0.7em;
}
```

The :not() pseudo-selector is used to target all elements that do not match the selector - in this case, any of your span elements that do not have the sr-only class. This ensures that your earlier rules for the span[class~="sr-only"] selector are not overwritten.
：not（） 伪选择器用于针对所有不匹配该选择器的元素——在这里指任何没有仅 sr-only 类的 span 元素。这确保了你之前对 span[class~=“sr-only”]选择器的规则不会被覆盖。

```CSS
span:not(.sr-only){
  font-weight:normal;
}
/*Now that you have added the !important keyword, you can remove the :not(.sr-only) from your span selector.
现在你添加了 ！important 关键字，可以从你的 span 选择器中移除 ：not（.sr-only）。*/
span{
  font-weight: normal;
}
```

The key difference between tr[class="total"] and tr.total is that the first will select tr elements where the only class is total. The second will select tr elements where the class includes total.
**tr[class=“total”] 和 tr.total 的关键区别在于，前者会选择只有 total 类的 tr 元素**。第二个选择包含总和的 tr 元素。

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Balance Sheet</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <main>
      <section>
        <h1>
          <span class="flex">
            <span>AcmeWidgetCorp</span>
            <span>Balance Sheet</span>
          </span>
        </h1>
        <div id="years" aria-hidden="true">
          <span class="year">2019</span>
          <span class="year">2020</span>
          <span class="year">2021</span>
        </div>
        <div class="table-wrap">
          <table>
            <caption>
              Assets
            </caption>
            <thead>
              <tr>
                <td></td>
                <th><span class="sr-only year">2019</span></th>
                <th><span class="sr-only year">2020</span></th>
                <th class="current"><span class="sr-only year">2021</span></th>
              </tr>
            </thead>
            <tbody>
              <tr class="data">
                <th>Cash <span class="description">This is the cash we currently have on hand.</span></th>
                <td>$25</td>
                <td>$30</td>
                <td class="current">$28</td>
              </tr>
              <tr class="data">
                <th>Checking <span class="description">Our primary transactional account.</span></th>
                <td>$54</td>
                <td>$56</td>
                <td class="current">$53</td>
              </tr>
              <tr class="data">
                <th>Savings <span class="description">Funds set aside for emergencies.</span></th>
                <td>$500</td>
                <td>$650</td>
                <td class="current">$728</td>
              </tr>
              <tr class="total">
                <th>Total <span class="sr-only">Assets</span></th>
                <td>$579</td>
                <td>$736</td>
                <td class="current">$809</td>
              </tr>
            </tbody>
          </table>
          <table>
            <caption>
              Liabilities
            </caption>
            <thead>
              <tr>
                <td></td>
                <th><span class="sr-only">2019</span></th>
                <th><span class="sr-only">2020</span></th>
                <th><span class="sr-only">2021</span></th>
              </tr>
            </thead>
            <tbody>
              <tr class="data">
                <th>Loans <span class="description">The outstanding balance on our startup loan.</span></th>
                <td>$500</td>
                <td>$250</td>
                <td class="current">$0</td>
              </tr>
              <tr class="data">
                <th>Expenses <span class="description">Annual anticipated expenses, such as payroll.</span></th>
                <td>$200</td>
                <td>$300</td>
                <td class="current">$400</td>
              </tr>
              <tr class="data">
                <th>Credit <span class="description">The outstanding balance on our credit card.</span></th>
                <td>$50</td>
                <td>$50</td>
                <td class="current">$75</td>
              </tr>
              <tr class="total">
                <th>Total <span class="sr-only">Liabilities</span></th>
                <td>$750</td>
                <td>$600</td>
                <td class="current">$475</td>
              </tr>
            </tbody>
          </table>
          <table>
            <caption>
              Net Worth
            </caption>
            <thead>
              <tr>
                <td></td>
                <th><span class="sr-only">2019</span></th>
                <th><span class="sr-only">2020</span></th>
                <th><span class="sr-only">2021</span></th>
              </tr>
            </thead>
            <tbody>
              <tr class="total">
                <th>Total <span class="sr-only">Net Worth</span></th>
                <td>$-171</td>
                <td>$136</td>
                <td class="current">$334</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </main>
  </body>
</html>
```



#### （2）CSS

```CSS
span[class~="sr-only"] {
  border: 0 !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  clip-path: inset(50%) !important;
  height: 1px !important;
  width: 1px !important;
  position: absolute !important;
  overflow: hidden !important;
  white-space: nowrap !important;
  padding: 0 !important;
  margin: -1px !important;
}

html {
  box-sizing: border-box;
}

body {
  font-family: sans-serif;
  color: #0a0a23;
}

h1 {
  max-width: 37.25rem;
  margin: 0 auto;
  padding: 1.5rem 1.25rem;
}

h1 .flex {
  display: flex;
  flex-direction: column-reverse;
  gap: 1rem;
}

h1 .flex span:first-of-type {
  font-size: 0.7em;
}

h1 .flex span:last-of-type {
  font-size: 1.2em;
}

section {
  max-width: 40rem;
  margin: 0 auto;
  border: 2px solid #d0d0d5;
}

#years {
  display: flex;
  justify-content: flex-end;
  position: sticky;
  z-index: 999;
  top: 0;
  background: #0a0a23;
  color: #fff;
  padding: 0.5rem calc(1.25rem + 2px) 0.5rem 0;
  margin: 0 -2px;
}

#years span[class] {
  font-weight: bold;
  width: 4.5rem;
  text-align: right;
}

.table-wrap {
  padding: 0 0.75rem 1.5rem 0.75rem;
}

table {
  border-collapse: collapse;
  border: 0;
  width: 100%;
  position: relative;
  margin-top: 3rem;
}

table caption {
  color: #356eaf;
  font-size: 1.3em;
  font-weight: normal;
  position: absolute;
  top: -2.25rem;
  left: 0.5rem;
}

tbody td {
  width: 100vw;
  min-width: 4rem;
  max-width: 4rem;
}

tbody th {
  width: calc(100% - 12rem);
}

tr[class="total"] {
  border-bottom: 4px double #0a0a23;
  font-weight: bold;
}

tr[class="total"] th {
  text-align: left;
  padding: 0.5rem 0 0.25rem 0.5rem;
}

tr.total td {
  text-align: right;
  padding: 0 0.25rem;
}

tr.total td:nth-of-type(3) {
  padding-right: 0.5rem;
}

tr.total:hover {
  background-color: #99c9ff;
}

td.current {
  font-style: italic;
}

tr.data {
  background-image: linear-gradient(to bottom, #dfdfe2 1.845rem, white 1.845rem);
}

tr.data th {
  text-align: left;
  padding-top: 0.3rem;
  padding-left: 0.5rem;
}

tr.data th .description {
  display: block;
  font-weight: normal;
  font-style: italic;
  padding: 1rem 0 0.75rem;
  margin-right: -13.5rem;
}

tr.data td {
  vertical-align: top;
  padding: 0.3rem 0.25rem 0;
  text-align: right;
}

tr.data td:last-of-type{
  padding-right:0.5rem;
}
```

![image-20251224212352680](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251224212352680.png)



