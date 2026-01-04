# HTML Tables and Forms Review HTML 表格与表单评测

## HTML Form Elements and Attributes HTML 表单元素与属性

- **`form` element**: used to create an HTML form for user input.
  **`表单`元素** ：用于创建供用户输入的 HTML 表单。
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
- **`type` attribute**: used to specify the type of input field. Ex**. `text`, `email`, `number`, `radio`, `checkbox`, etc.**
  **`类型`属性** ：用于指定输入字段的类型。例如`短信、`` 电子邮件 `、` 号码 `、` 无线电 `、` 复选框`等。
- **`placeholder` attribute**: used to **show a hint to the user** to show them what to enter in the input field.
  **`占位符`属性** ：用于向用户展示提示，提示他们在输入字段中输入的内容。
- **`value` attribute**: used to specify the value of the input. If the input has a `button` type, the `value` attribute can be used to set the button text.
  **`value` 属性** ：用于指定输入值。如果输入有`按钮`类型`button` type，可以使用 `value` 属性来设置按钮文本。
- **`name` attribute**: used to assign a name to an input field, which serves as the key when form data is submitted. For radio buttons, giving them the same `name` groups them together, so only one option in the group can be selected at a time.
  **`name` 属性** ：用于为**输入字段分配名称**，**作为表单数据提交时的键**。**对于单选按钮，给它们一个`名字`可以将它们归为一组**，这样每次只能选择一个选项。
- **`size` attribute**: used to define the number of characters that should be visible as the user types into the input.
  **`size` 属性** ：用于定义用户输入**输入时应可见的字符数。**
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
  **`label` 元素** ：**用于为输入字段创建标签。**
- **`for` attribute**: used to specify which input field the label is for.
  **`属性前：`** 用于**指定标签所属的输入字段。**
- **Implicit form association**: inputs can be associated with labels by wrapping the input field inside the `label` element.
  **隐式形式关联** ：**输入可以通过将输入字段包裹在`标签`元素中来关联标签。**

```html
<form action="">
  <label>
    Full Name:
    <input type="text" />
  </label>
</form>
```

- **Explicit form association**: inputs can be associated with labels by using the `for` attribute on the `label` element.
  **显式形式关联** ：**输入可以通过在`标签`元素中使用 `for` 属性来关联标签。**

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
  **`fieldset` element**：**用于将相关输入分组。**
- **`legend` element**: used to add a caption to describe the group of inputs.
  **`图例`元素** ：**用于添加描述输入组的说明。**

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

## Working with HTML Tools 使用 HTML 工具

- **HTML validator**: a tool that checks the syntax of HTML code to ensure it is valid.
  **HTML 验证器** ：一种检查 HTML 代码语法以确保其有效性的工具。
- **DOM inspector**: a tool that allows you to inspect and modify the HTML structure of a web page.
  **DOM 检查器** ：一个允许你检查和修改网页 HTML 结构的工具。
- **Devtools**: a set of web developer tools built directly into the browser that helps you debug, profile, and analyze web pages.
  **Devtools**：一套直接内置在浏览器中的网页开发工具，帮助你调试、分析和分析网页。

# HTML Tables and Forms Quiz HTML 表格与表单测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  Which of the following attributes is used to specify the URL where the form data should be sent?
  以下哪项属性用于指定表单数据应发送的 URL？

  `accept`

  `lang`

  `action`

  Correct! 正确！

  `capture`

- 2.

  Which two elements are used to specify a row and a row header in a table?
  在表格中，哪两个元素用于指定行和行头？

  The `tr` element is used for rows and the `th` element is used for the header.
  `tr` 元素用于行，`th` 元素用于标题。

  Correct! 正确！

  The `tr` element is used for rows and the `head` element is used for the header.
  `tr` 元素用于行，`head` 元素用于头部。

  The `row` element is used for rows and the `th` element is used for the header.
  `行`元素用于行，`th` 元素用于头部。

  The `r` element is used for rows and the `thead` element is used for the header.
  `r` 元素用于行，`thead` 元素用于标题。

- 3.

  What is the `td` element used for?
  `TD` 元素是用来做什么的？

  It is used to merge two rows.
  它用于合并两行。

  It is used to merge two columns.
  它用于合并两列。

  It is used to define a table data type.
  它用于定义表数据类型。

  It is used to define a table cell.
  它用于定义一个表单元格。

  Correct! 正确！

- 4.

  What is the function of the `colspan` attribute?
  `Colspan` 属性的功能是什么？

  It defines the length of a column in a table.
  它定义了表格中一列的长度。

  It's used to define the number of columns.
  它用来定义列的数量。

  It defines the number of columns a table cell should span.
  它定义了一个表单元应跨越的列数。

  Correct! 正确！

  It removes the breakline between text in a column.
  它移除了列中文本之间的断点线。

- 5.

  What is the role of the `placeholder` attribute?
  `占位符`属性的作用是什么？

  It's used to provide a hint for an input field.
  它用来为输入场提供提示。

  Correct! 正确！

  It's used to send data to the server when the form is submitted.
  它用于在表格提交时向服务器发送数据。

  It's used to specify that an input field is read-only to the user.
  它用于指定输入字段对用户只读。

  It's used to associate a `label` element with an `input` element.
  它用于关联`标签`元素和`输入`元素。

- 6.

  What is the purpose of the `thead` element?
  `thead` 元素的目的是什么？

  It's used to group the description of an HTML table.
  它用于对 HTML 表的描述进行分组。

  It's used to group the footer content in an HTML table.
  它用于将页脚内容分组到 HTML 表格中。

  It's used to group the header content in an HTML table.
  它用于将 HTML 表中的头部内容分组。

  Correct! 正确！

  It's used to group the body content in an HTML table.
  它用于将正文内容分组到 HTML 表格中。

- 7.

  Which of the following is an example of explicit form association between labels and inputs?
  以下哪一个是标签与输入之间显式形式关联的例子？

  

  `<label associate="age">Age:</label> <input type="number" id="age" name="age"> `

  

  `<label explicit="age">Age:</label> <input type="number" id="age" name="age"> `

  

  `<label for="age">Age:</label> <input type="number" id="age" name="age"> `

  Correct! 正确！

  

  `<label connect="age">Age:</label> <input type="number" id="age" name="age"> `

- 8.

  What is an HTML validator used for?
  HTML 验证器是用来做什么的？

  A validator is a tool that applies styles to your HTML.
  验证器是一种为你的 HTML 应用样式的工具。

  A validator is a tool that makes your HTML code run faster.
  验证器是一种让你的 HTML 代码运行更快的工具。

  A validator is a tool that checks the syntax of HTML code to ensure it is valid.
  验证器是一种检查 HTML 代码语法以确保其有效性的工具。

  Correct! 正确！

  A validator is a tool that automatically formats your HTML code.
  验证器是一种自动格式化 HTML 代码的工具。

- 9.

  Which element is used to define a cell in a table?
  表格中用哪个元素定义单元格？

  `tcol`

  `td`

  Correct! 正确！

  `tc`

  `th`

- 10.

  Which of the following is a tool that allows you to inspect and modify the HTML structure of a web page?
  以下哪一个工具可以让你检查和修改网页的 HTML 结构？

  DOM removal. DOM 切除。

  DOM validation. DOM 验证。

  DOM tester. DOM 测试仪。

  DOM inspector. DOM 检查员。

  Correct! 正确！

- 11.

  Which of the following is the correct way to group related input fields?
  以下哪种方式是将相关输入字段分组的正确方式？

  

  `<form>  <span>    <p>User information</p>     <label for="name">Name: </label>    <input type="text" id="name" />     <label for="email">Email: </label>    <input type="email" id="email" />  </span> </form> `

  

  `<form>  <fieldset>    <legend>User information</legend>     <label for="name">Name: </label>    <input type="text" id="name" />     <label for="email">Email: </label>    <input type="email" id="email" />  </fieldset> </form> `

  Correct! 正确！

  

  `<form>  <fieldset>    <caption>User information</caption>     <label for="name">Name: </label>    <input type="text" id="name" />     <label for="email">Email: </label>    <input type="email" id="email" />  </fieldset> </form> `

  

  `<form>  <fieldset>    <title>User information</title>     <label for="name">Name: </label>    <input type="text" id="name" />     <label for="email">Email: </label>    <input type="email" id="email" />  </fieldset> </form> `

- 12.

  Which of the following is used to specify that an input field is read-only?
  以下哪一项用于指定输入字段为只读？

  `read-only`

  `only-read`

  `readonly`

  Correct! 正确！

  `readInputOnly`

- 13.

  Which attribute specifies that an input must be filled out before submitting the form?
  哪个属性规定必须在提交表格前填写输入？

  `necessary`

  `obligatory`

  `required`

  Correct! 正确！

  `essential`

- 14.

  What are Devtools used for?
  开发工具是用来做什么的？

  These tools are built directly into the browser and they are used to spot any linting issues in your code.
  这些工具直接内置在浏览器中，用来发现代码中的线条问题。

  These tools are built directly into the browser and are used to help you debug, profile, and analyze web pages.
  这些工具直接内置于浏览器中，用于帮助你调试、分析和分析网页。

  Correct! 正确！

  These tools are built directly into the browser and are used to automatically format your code.
  这些工具直接内置在浏览器中，用于自动格式化你的代码。

  These tools are built directly into the browser and are used to help you ensure 100% test coverage for your code.
  这些工具直接内置于浏览器中，帮助你确保代码的测试覆盖率达到100%。

- 15.

  Which of the following is the correct way to disable an input?
  以下哪种方法是禁用输入的正确方法？

  

  `<input type="checkbox" disabling /> `

  

  `<input type="checkbox" inputDisabled /> `

  

  `<input type="checkbox" disabledInput /> `

  

  `<input type="checkbox" disabled /> `

  Correct! 正确！

- 16.

  Which of the following is a valid value for the `type` attribute?
  以下哪一个是`类型属性的`有效值？

  

  `<input type="capture" /> `

  

  `<input type="time" /> `

  

  `<input type="action" /> `

  

  `<input type="email" /> `

  Correct! 正确！

- 17.

  Which of the following is the correct use of the `size` attribute?
  以下哪种情况才是正确使用 `“大小 `”属性的？

  

  `<input id="fullName" type="text" size="10" /> `

  Correct! 正确！

  

  `<input id="fullName" type="text" size="10vh" /> `

  

  `<input id="fullName" type="text" size=".001" /> `

  

  `<input id="fullName" type="text" size="large" /> `

- 18.

  Which of the following attributes are used to specify the minimum and maximum number of characters required in an input field?
  以下哪些属性用于指定输入字段中所需的最小和最大字符数？

  `minimumLen` and `maximumLen`
  `minimumLen` 和 `maximumLen`

  `minlen` and `maxlen`
  `明伦`和`马克斯伦`

  `minlength` and `maxlength`
  `最小长度`与`最大长度`

  Correct! 正确！

  `min` and `max`
  `最小`值和`最大`值

- 19.

  Which of the following button examples does **NOT** use a correct value for the `type` attribute?
  以下哪个按钮示例**没有**为`类型`属性使用正确的值？

  

  `<button type="btn">Example Btn</button> `

  Correct! 正确！

  

  `<button type="button">Example Button</button> `

  

  `<button type="submit">Submit</button> `

  

  `<button type="reset">Reset</button> `

- 20.

  Which of the following attributes is used to specify the value for a button?
  以下哪项属性用于指定按钮的值？

  `value`

  Correct! 正确！

  `buttonValue`

  `val`

  `btnVal`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。

![image-20251206091454259](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206091454259.png)

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Survey Form</title>
  </head>

  <body>
    <header>
      <h1 id="title">Survey Form</h1>
      <p id="description">description abcdefg</p>
    </header>
    <main>
      <form method="POST" action="https://hotel-feedback.freecodecamp.org" id="survey-form">
        <fieldset>
          <legend>基本信息</legend>
          <label for="name" id="name-label">Name(required):</label>
          <input required type="text" id="name" name="name" placeholder=" John Doe" size="20">
          
          <label for="email" id="email-label">email(required):</label>
          <input required type="email" id="email" name="email" placeholder="example@email.com" size="20">
          
          <label for="number" id="number-label">number:</label>
          <input required type="number" id="number" name="number" placeholder="0-100" min="0" max="100">
          
          <label for="dropdown">Food:</label>
          <select name="food" id="dropdown">
            <option value="poor">Poor</option>
            <option value="satisfactory">Satisfactory</option>
            <option value="good">Good</option>
            <option value="very-good">Very Good</option>
            <option selected value="excellent">Excellent</option>
          </select>
          
          <label for="environment">Environment:</label>
          <select name="environment" id="environment">
            <option value="poor">Poor</option>
            <option value="satisfactory">Satisfactory</option>
            <option value="good">Good</option>
            <option value="very-good">Very Good</option>
            <option selected value="excellent">Excellent</option>
          </select>
          
          <!-- 修改：使用相同的name属性 -->
          <legend>Why did you choose</legend>
          <input id="c-option" type="radio" name="why-choose" value="c">
          <label for="c-option">C</label>
          <input id="d-option" type="radio" name="why-choose" value="d">
          <label for="d-option">D</label>
        </fieldset>

        <fieldset>
          <!-- 修改：使用相同的name属性 -->
          <legend>What's your most ..</legend>
          <input id="a-option" type="radio" name="most" value="a">
          <label for="a-option">A</label>
          <input id="b-option" type="radio" name="most" value="b">
          <label for="b-option">B</label>   
          <input id="aaa" type="radio" name="most" value="aaa">
          <label for="aaa">aaa</label>
        </fieldset>

        <!-- 复选框部分不需要修改，因为复选框不需要相同的name -->
        <fieldset>
          <legend>Why did you choose</legend>
          <input id="e-option" type="checkbox" name="e" value="e">
          <label for="e-option">E</label>
          <input id="f-option" type="checkbox" name="f" value="f">
          <label for="f-option">F</label>
        </fieldset>
        
        <fieldset>
          <legend>Why did you choose</legend>
          <input id="g-option" type="checkbox" name="g" value="g">
          <label for="g-option">G</label>
          <input id="h-option" type="checkbox" name="h" value="h">
          <label for="h-option">H</label>
        </fieldset>

        <label for="comments">Comments:</label>
        <textarea cols="20" rows="5" id="comments" name="comments"></textarea>

        <button type="submit" id="submit">submit</button>
      </form>
    </main>
  </body>
</html>
```

