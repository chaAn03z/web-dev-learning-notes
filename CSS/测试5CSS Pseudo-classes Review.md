# 测试5CSS Pseudo-classes Review

## 一、Review

### 1、User Action Pseudo-classes 用户动作伪类

- **Pseudo-classes Definition**: These are special CSS keywords that allow you to select an element based on its specific state or position.
  **伪类定义** ：**这些是特殊的 CSS 关键词，允许您根据元素的特定状态或位置选择**。
- **User Action Pseudo-classes**: These are special keywords that allow you to change the appearance of elements based on user interactions, improving the overall user experience.
  **用户动作伪类User Action Pseudo-classes** ：**这些是特殊关键词，允许你根据用户互动改变元素的外观，从而提升整体用户体验**。
- **:active Pseudo-class**: This pseudo-class lets you select the active state of an element, like clicking on a button.
  **：active 伪类** ：这个伪类允许你选择元素的激活状态，就像点击按钮一样。
- **:hover Pseudo-class**: This pseudo-class defines the hover state of an element.
  **：hover 伪类** ：该伪类定义元素的悬停状态。
- **:focus Pseudo-class**: This pseudo-class applies styles when an element gains focus, typically through keyboard navigation or when a user clicks into a form input.
  **：focus 伪类** ：该伪类在元素获得焦点时应用样式，通常通过键盘导航或用户点击表单输入。
- **:focus-within Pseudo-class**: This pseudo-class is used to apply styles to an element when it or any of its descendants have focus.
  **：focus-within Pseudo-class**：该伪类用于在元素或其后代拥有焦点时，对元素应用样式。

### 2、Input Pseudo-classes 输入伪类

- **Input Pseudo-classes**: These pseudo-classes are used to target HTML input elements based on the state they are in before and after user interaction.
  **输入伪类** ：**这些伪类用于针对 HTML 输入input元素**，基于用户交互前后的状态。
- **:enabled Pseudo-class**: This pseudo-class is used to target form buttons or other elements that are currently enabled.
  **：enabled 伪类** ：**该伪类用于针对当前启用的表单按钮或其他元素**。
- **:disabled Pseudo-class**: This pseudo-class lets you style an interactive element in disabled mode.
  **:disabled Pseudo-class伪类** ：**这个伪类允许你在禁用模式下为交互元素进行样式化**。
- **:checked Pseudo-class**: This pseudo-class is used to indicate to the user that it is checked.
  **：检查伪类** ：**该伪类用于向用户表明它已被检查**。
- **:valid Pseudo-class**: This pseudo-class targets the input fields that meet the validation criteria.
  **：有效伪类** ：该伪类针对符合验证标准的输入字段。
- **:invalid Pseudo-class**: This pseudo-class targets the input fields that do not meet the validation criteria.
  **：无效伪类** ：该伪类针对不符合验证标准的输入字段。
- **:in-range and :out-of-range Pseudo-classes**: These pseudo-classes apply styles to elements based on whether their values are within or outside specified range constraints.
  **：在范围内和 ：范围外的伪类** ：**这些伪类根据元素的值是否在指定范围约束内或外，对元素应用样式**。
- **:required Pseudo-class**: This pseudo-class targets input elements that have the required attribute. It signals to the user that they must fill out the field to submit the form.
  **：必要伪类** ：该伪类针对具有所需属性的输入元素。它向用户提示必须填写该字段以提交表格。
- **:optional Pseudo-class**: This pseudo-class applies styles to input elements that are not required and can be left empty.
  **：可选伪类** ：该伪类对输入元素应用不必需且可留空的样式。
- **:autofill Pseudo-class**: This pseudo-class applies styles to input fields that the browser automatically fills with saved data.
  **：自动填充伪类** ：该伪类对输入字段应用样式，浏览器会自动填充保存数据。

### 3、Location Pseudo-classes 位置伪类

- **Location Pseudo-classes**: These pseudo-classes are used for styling links and elements that are targeted within the current document.
  **位置伪类** ：这些伪类用于当前文档中针对的链接和元素的样式。
- **:any-link Pseudo-class**: This pseudo-class is a combination of the :link and :visited pseudo-classes. So, it matches any anchor element with an href attribute, regardless of whether it's visited or not.
  **：any-link伪类** ：**该伪类是：link 和 ：visited 伪类的组合**。所以，**它匹配任何带有 href 属性的锚元素，无论是否被访问**。
- **:link Pseudo-class**: This pseudo-class allows you to target all unvisited links on a webpage. You can use it to style links differently before the user clicks on them.
  **：link 伪类** ：**该伪类允许你针对网页上所有未访问的链接进行定位**。你可以用它在用户点击链接前进行不同的样式。
- **:local-link Pseudo-class**: This pseudo-class targets links that point to the same document. It can be useful when you want to differentiate internal links from external ones.
  **：local-link 伪类** ：**该伪类针对指向同一文档的链接**。**当你想区分内部链接和外部链接时，它非常有用**。
- **:visited Pseudo-class**: This pseudo-class targets a link the user has visited.
  **：visited 伪类** ：**该伪类针对用户访问的链接**。
- **:target Pseudo-class**: This pseudo-class is used to apply styles to an element that is the target of a URL fragment.
  **：target 伪类** ：该伪类用于对 URL 片段目标元素应用样式。

### 4、Tree-structural Pseudo-classes 树结构伪类

- **Tree-structural Pseudo-classes**: These pseudo-classes allow you to target and style elements based on their position within the document tree.
  **树结构伪类** ：**这些伪类允许你根据元素在文档树中的位置定位和样式**。
- **:root Pseudo-class**: This pseudo-class is usually the root html element. It helps you target the highest level in the document so you can apply a common style to the entire document. 
  **：root根伪类** ：这个伪类通常是根 html 元素。**它帮助你针对文档中最高层级的目标，从而在整个文档中应用统一的风格**。 
- **:empty Pseudo-class**: Empty elements, that is, elements with no children other than white space, are also included in the document tree. That's why there's an :empty pseudo-class to target empty elements.
  **：empty 伪类** ：空元素，即除了留白外没有子元素，也包含在文档树中。这就是为什么有一个 ：empty 伪类来针对空元素。
- **:nth-child(n) Pseudo-class**: This pseudo-class allows you to select elements based on their position within a parent.
  **：nth-child（n） 伪类** ：这个伪类允许你**根据元素在父元素中的位置选择它们**。
- **:nth-last-child(n) Pseudo-class**: This pseudo-class enables you to select elements by counting from the end.
  **：nth-last-child（n） 伪类** ：这个伪类允许你从末尾开始计数来选择元素。
- **:first-child Pseudo-class**: This pseudo-class selects the first element in a parent element or the document.
  **：first-child 伪类** ：该伪类选择父元素或文档中的第一个元素。
- **:last-child Pseudo-class**: This pseudo-class selects the last element in a parent element or the document.
  **：last-child 伪类** ：该伪类选择父元素或文档中的最后一个元素。
- **:only-child Pseudo-class**: This pseudo-class selects the only element in a parent element or the document.
  **：only-child 伪类** ：**该伪类选择父元素或文档中唯一的元素**。
- **:first-of-type Pseudo-class**: This pseudo-class selects the first occurrence of a specific element type within its parent.
  **：first-of-type 型先伪类** ：**该伪类选择其父元素类型中特定元素类型的首次出现**。
- **:last-of-type Pseudo-class**: This pseudo-class selects the last occurrence of a specific element type within its parent.
  **：类型最后一类伪类** ：**该伪类选择某一特定元素类型在其父元素类型中最后出现的一次**。
- **:nth-of-type(n) Pseudo-class**: This pseudo-class allows you to select a specific element within its parent based on its position among siblings of the same type.
  **：nth-of-type（n） 伪类** ：**该伪类允许你根据其在同类型兄弟单元中的位置选择父元素中的特定元素**。
- **:only-of-type Pseudo-class**: This pseudo-class selects an element if it's the only one of its type within its parent.
  **：仅类型伪类** ：该伪类选择该元素，前提是该元素在其父类中唯一属于该类型的元素。

### 5、Functional Pseudo-classes 函数伪类

- **Functional Pseudo-classes**: Functional pseudo-classes allow you to select elements based on more complex conditions or relationships. Unlike regular pseudo-classes which target elements based on a state (for example, :hover, :focus), functional pseudo-classes accept arguments.
  **函数伪类** ：函数伪类允许你基于更复杂的条件或关系选择元素。与基于状态（例如 ：hover、：focus）的常规伪类不同，函数式伪类接受参数。
- **:is() Pseudo-class**: This pseudo-class takes a list of selectors (ex. ol, ul) and selects an element that matches one of the selectors in the list.
  **：is（） 伪类** ：该伪类将选择子列表（例如 ol、ul）选取与列表中某个选择子匹配的元素。

```html
<p class="example">This text will change color.</p>
<p>This text will not change color.</p>
<p>This text will not change color.</p>
<p class="this-works-too">This text will change color.</p>
p:is(.example, .this-works-too) {
    color: red;
}
```

- **:where() Pseudo-class**: This pseudo-class takes a list of selectors (ex. ol, ul) and selects an element that matches one of the selectors in the list. The difference between :is and :where is that the latter will have a specificity of 0.
  **：where（） 伪类** ：该伪类取一组选择子（例如 ol、ul）并选择列表中与某个选择子匹配的元素。：is 和 ： 的区别在于后者的特异性为 0。

```css
:where(h1, h2, h3) {
    margin: 0;
    padding: 0;
}
```

- **:has() Pseudo-class**: This pseudo-class is often dubbed the "parent" selector because it allows you to style elements that contain child elements specified in the selector list.
  **：has（） 伪类** ：**这个伪类常被称为 “父 ”选择器，因为它允许你样式包含选择器列表中指定的子元素**。

```css
article:has(h2) {
    border: 2px solid hotpink;
}
```

- **:not() Pseudo-class**: This pseudo-class is used to select elements that do not match the provided selector.
  **：not（） 伪类** ：该伪类用于选择与所提供选择器不匹配的元素。

```css
p:not(.example) {
  color: blue;
}
```

### 6、Pseudo-elements 伪元素

- **::before Pseudo-element**: This pseudo-element uses the content property to insert cosmetic content like icons just before the element.
  **：：before Pseudo-element** ：这个伪元素利用内容属性在元素前插入装饰性内容，比如图标。
- **::after Pseudo-element**: This pseudo-element uses the content property to insert cosmetic content like icons just after the element.
  **：：after Pseudo-element** ：这个伪元素利用内容属性插入装饰性内容，比如图标。
- **::first-letter Pseudo-element**: This pseudo-element targets the first letter of an element's content, allowing you to style it.
  **：：首字母伪元素** ：该伪元素针对元素内容的首字母，允许你对其进行样式。
- **::marker Pseudo-element**: This pseudo-element lets you select the marker (bullet or numbering) of list items for styling.
  **：：标记伪元素** ：**这个伪元素允许你选择列表项的标记（项目符号或编号）进行样式化**。

## 二、测试

# CSS Pseudo-classes Quiz CSS 伪类测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What are pseudo-classes? 什么是伪职业？

  They are CSS rules that create additional content within an element when needed.
  它们是 CSS 规则，在需要时在元素内创建额外内容。

  They are keywords added to a selector that style an element based on its state.
  它们是添加到选择器中的关键词，根据元素的状态来为元素进行样式化。

  Correct! 正确！

  They are selectors used to add movement effects to an element during interactions.
  它们是用于在互动过程中为元素添加移动效果的选择器。

  They are properties that adjust an element's size or layout on the page.
  它们是调整页面中元素大小或布局的属性。

- 2.

  Which pseudo-class applies when a pointing device is being positioned over an element?
  当指向装置被定位在元素上时，适用哪种伪类？

  `:checked`

  `:hover`

  Correct! 正确！

  `:focus`

  `:active`

- 3.

  Which pseudo-element allows you to style the first letter of a paragraph?
  哪个伪元素允许你为段落的首字母进行样式化？

  `::first-letter`

  Correct! 正确！

  `:first-letter`

  `:first-child`

  `:last-of-type`

- 4.

  Which pseudo-class changes the style of an element while it is being clicked?
  哪个伪类会在点击元素时改变其样式？

  `:focus`

  `:checked`

  `:active`

  Correct! 正确！

  `:hover`

- 5.

  Which pseudo-class is used to style an element when it is ready to receive user input, such as a text field being clicked or tabbed into?
  当元素准备好接收用户输入时，比如点击或用 Tab 键进入的文本字段，使用哪种伪类来做样式？

  `:focus`

  Correct! 正确！

  `::focus`

  `:active`

  `:visited`

- 6.

  Which of the following CSS rules correctly adds the text `Note:` in front of each paragraph element with a class of `note`?
  以下哪条 CSS 规则正确地在每个带有 `note` 类的段落元素前添加文本 `Note：` ？

  

  `p::before {  content: "Note:"; } `

  

  `.note::before {  content: "Note:"; } `

  Incorrect. 不對。

  

  `p.note::before {  content: "Note:"; } `

  Correct! 正确！

  

  `p.note::after {  content: "Note:"; } `

- 7.

  Which pseudo-class applies to an input field when it is selected or toggled on?
  当输入字段被选择或开启时，哪个伪类适用于该字段？

  `:disabled`

  `:required`

  `:checked`

  Correct! 正确！

  `:optional`

- 8.

  Which of the following is the correct syntax to style the last child of a list?
  以下哪种语法是为列表最后一个子节点进行样式的正确？

  

  `.li:last-child() {  color: blue; } `

  

  `#li:last-child {  color: blue; } `

  

  `li:last-child {  color: blue; } `

  Correct! 正确！

  

  `li:nth-child(last) {  color: blue; } `

  Incorrect. 不對。

- 9.

  Which pseudo-class targets input fields that are not required to fill out?
  哪些伪类针对不需要填写的输入字段？

  `::optional`

  `:enabled`

  `:optional`

  Correct! 正确！

  `:required`

- 10.

  What does the `:disabled` pseudo-class do?
  `:d 可变`伪类是做什么的？

  It selects elements that do not match a given selector.
  它选择与某一选择器不匹配的元素。

  It styles elements that are not available for user interaction.
  它会为用户无法作的元素进行样式。

  Correct! 正确！

  It styles elements being hovered over.
  它能在某些元素上方进行造型。

  It styles checked inputs.
  它会对已检查的输入进行样式化。

- 11.

  Which pseudo-class applies when a form input meets its validation criteria?
  当表单输入满足其验证标准时，适用哪种伪类？

  `:disabled`

  `:checked`

  `:required`

  `:valid`

  Correct! 正确！

- 12.

  Which one of these is not a location pseudo-class?
  这些中哪一个不是地点伪类？

  `:visited`

  `:current`

  Correct! 正确！

  `:any-link`

  `:link`

- 13.

  Which of the following selects the third list item?
  以下哪一项选择了第三项列表？

  

  `li:nth-child(3) {  color: red; } `

  Correct! 正确！

  

  `li:nth-child(three) {  color: red; } `

  

  `li:child(3) {  color: red; } `

  

  `li:last-child(3) {  color: red; } `

- 14.

  Which elements will have a `color` of `blue` with the following CSS?
  以下 CSS 中哪些元素``会是`蓝色 `？

  ```css
  p:is(.blue, .highlight) {
    color: blue;
  }
  ```

  

  `<p class="blue">Paragraph 1</p> <p class="highlight">Paragraph 2</p> `

  Correct! 正确！

  

  `<p>Paragraph 1</p> <span class="highlight">Paragraph 2</span> `

  

  `<div class="blue">Paragraph 1</div> <div class="highlight">Paragraph 2</div> `

  

  `<p class="class">Paragraph 1</p> <p class="highlight">Paragraph 2</p> `

- 15.

  What does the `:not()` pseudo-class do?
  `：not（）` 伪类是做什么的？

  It selects elements that match a given selector.
  它选择与某个选择器匹配的元素。

  It adds styles to all elements.
  它为所有元素添加风格。

  It selects all child elements of a parent.
  它选择父元素的所有子元素。

  It selects elements that do not match a given selector.
  它选择与某一选择器不匹配的元素。

  Correct! 正确！

- 16.

  What does the following CSS rule do?
  以下 CSS 规则的作用是什么？

  ```css
  p:first-of-type {
    font-style: italic;
  }
  ```

  It selects all `p` elements in the document.
  它选择文档中的所有 `p` 元素。

  It selects the first child of every `p` element.
  它选择每个 `p` 元素的第一个子节点。

  It selects the first `p` element within a parent container.
  它选择父容器中的第一个 `p` 元素。

  Correct! 正确！

  It selects the first `p` element in the document.
  它选择文档中的第一个 `p` 元素。

- 17.

  What does the `:last-of-type` pseudo class do?
  `：last-of-type` 伪类是做什么的？

  It selects the middle child element of a specific type within its parent.
  它选择父节点中特定类型的中间子元素。

  It selects the last child element of a specific type within its parent.
  它选择父节点中特定类型的最后一个子元素。

  Correct! 正确！

  It selects every child element of a specific type within its parent.
  它会在其父元素中选择特定类型的每个子元素。

  It selects the first child element of a specific type within its parent.
  它选择父节点中特定类型的第一个子元素。

- 18.

  Which pseudo-class is used to select the second item in a list?
  选择列表中第二个项目的伪类是用哪个？

  `:first-child`

  `:nth-child(2)`

  Correct! 正确！

  `:is()`

  `:required`

- 19.

  Which one of these is a functional pseudo-class?
  这些中哪个是功能性伪类？

  `:first-child`

  `:match()`

  `:checked`

  `:is()`

  Correct! 正确！

- 20.

  Which one of these is not a functional pseudo-class?
  这些中哪个不是功能性伪类？

  `:not()`

  `:where()`

  `:contains()`

  Correct! 正确！

  `:has()`

You have 18 out of 20 questions correct.
你20题中有18题答对。