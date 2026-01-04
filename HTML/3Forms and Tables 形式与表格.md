# Forms and Tables 形式与表格

## 一、使用表格Forms

### 1、表单、标签和输入 在 HTML 中是如何工作的？（Form，Label，Input）

The `form` element in HTML is used to gather user information, such as names and email addresses. Here is an example of a `form` element:
HTML 中的`表单Form`元素**用于收集用户信息，如姓名和电子邮件地址**。这里是一个`表单`Form元素的例子：

```html
<form action="url-goes-here">
  <!-- input elements go here -->
</form>
```

The `action` attribute specifies where the form data will be sent upon submission. To collect specific information, like names and email addresses, you would use the `input` element. Here is an example of using an `input` element.
`动作`**action属性指定表单数据提交时将发送到哪里。**要**收集具体信息，比如姓名和电子邮件地址**，你会**使用`输入`Input元素。这里有一个使用`输入`元素的例子。**

Enable the interactive editor and interact with the `input` element in the preview window by typing in your name in the field.
启用交互式编辑器，并在预览窗口中输入你的名字与`输入`Input元素互动。

```html
<form action="">
  <input type="text" />
</form>
```

<form action="">
  <input type="text" />
</form>

`input` elements are void elements and do not have closing tags. The `type` attribute defines the data type expected from the user. In this case, the data would be plaintext. To add a label for the input, you would use a `label` element. Here is an example of using a `label` element with the text of `Full Name:`.
**`输入`Input元素是空元素，没有关闭标签</>。**` 类型`**type属性定义了用户期望的数据类型text/email/...**。在这种情况下，数据将是明文。**要为输入添加标签，你需要使用`标签lable`元素。**这里是一个使用`标签元素与全名fullname文本的示例。

Click on the text `Full Name:` in the preview window and you will see the input go into focus. To interact with the example, you will need to enable the interactive editor.
点击预览窗口中的“全名”文本，你会看到输入进入对焦状态。要与示例交互，你需要启用交互式编辑器。

```html
<form action="">
  <label>
    Full Name:
    <input type="text" />
  </label>
</form>
```

<form action="">
  <label>
    Full Name:
    <input type="text" />
  </label>
</form>

By nesting an `input` inside a `label` element, you create an implicit association between the `label` and the `input` field. The term "implicit" refers to something that is understood or inferred without needing to be explicitly stated or defined with additional attributes or elements. To explicitly associate a `label` with an `input`, you can use the `for` attribute. Here is an example of using the `for` attribute for an email address label.
通过**将`输入`Input嵌套在`标签`lable元素中**，你可以**在`标签`lable和`输入input`字段之间建立隐式关联**。“隐式”一词指的是**无需明确陈述或附加属性或元素即可理解或推断的事物**。要**显式地将`标签`与`输入`关联，可以使用 `for` 属性**。这里有一个使用 `for` 属性作为电子邮件地址标签的示例。

Interact with the `input` element in the preview window by typing in a fake email address like `jane@example.com`. To interact with the example, you will need to enable the interactive editor.
在预览窗口中输入``虚假邮箱地址，比如 `jane@example.com`。要与示例交互，你需要启用交互式编辑器。

```html
<form action="">
  <label for="email"> Email Address: </label>
  <input type="email" id="email" />
</form>
```

<form action="">
  <label for="email"> Email Address: </label>
  <input type="email" id="email" />
</form>

When using an explicit association, the values for the `for` attribute and `id` need to be the same. In this case, the values are both set to `email`. The `email` type in the input provides basic validation for correctly formatted email addresses. If you want to show additional hints to the users about the expected input, you can use the `placeholder` attribute. Here is an example using the `placeholder` attribute inside the email input.
**使用显式关联时，`for` 属性和 `id` 的值必须相同。**在这种情况下，这两个值都设置为`电子邮件email `。**输入中的`电子邮件`类型为电子邮件地址格式提供了基本验证。**如果你想向用户展示更多关于预期输入的提示，可以使用`占位`placeholder符属性。这里有一个使用`占位`placeholder符属性在邮件输入中的示例。

Enable the interactive editor, click on the email input and start typing in an email and you will see the placeholder text go away.
启用交互式编辑器，点击邮件输入，开始输入邮件，你会看到占位文字消失。

```
<form action="">
  <label for="email"> Email Address: </label>
  <input type="email" id="email" placeholder="example@email.com" />
</form>
```

<form action="">
  <label for="email"> Email Address: </label>
  <input type="email" id="email" placeholder="example@email.com" />
</form>

For the placeholder text, you want to provide helpful short text to show the format and type of data you expect from your users. In this case, the placeholder text, `example@email.com`, shows the user that they must enter a correctly formatted email address.
对于占位文本，你需要提供有用的简短文本，展示你期望用户提供的数据格式和类型。在这种情况下，占位文本 `example@email.com` 显示用户必须输入格式正确的电子邮件地址。

### 2、有哪些不同类型的按钮，什么时候应该使用？（Buttons）

The `button` element is used to perform a particular action when it is activated. Here is an example of a `button` element with the button text of `Start Game`.
按钮button`元素被`激活时用于执行特定动作。这里是一个带有 “开始游戏start game”按钮文本的`按钮`元素示例。

```html
<button>Start Game</button>
```

Other examples of using the `button` element include **submitting a form, showing a modal,** or t**oggling a side menu open and closed.** The `button` element has a `type` attribute which controls the behavior of the button when it is activated. The first possible value for the `type` attribute would be the `button` type. Here is an example of using the `button` element with the `button` type and a text of `Show Alert`:
使用`按钮`button元素的其他例子包括**提交表单、显示模态**，或**切换侧边菜单的开合**。` 按钮`元素有一个`类型`**type属性，用于控制按钮被激活时的行为**。**` 类型`属性的第一个可能值是`按钮`类型**。这里是一个使用`按钮`元素、**` 按钮button类型和显示提醒`show alert文本的示例：**

```html
<button type="button">Show Alert</button>
```

By default, the button will not do anything when activated. However, you can add some JavaScript code to make the button interactive, such as showing an alert in this case.
默认情况下，这个按钮在激活时不会有任何反应。不过，你可以添加一些 **JavaScript 代码**，**使按钮具有交互作用，比如在这种情况下显示警报。**

Click on the `Show Alert` button to see an alert pop up on the screen. To interact with the example, you will need to enable the interactive editor.
**点击 `“显示警报show alert `”按钮，屏幕上弹出警报。**要与示例交互，你需要启用交互式编辑器。

**NOTE**: This interactive example is using JavaScript but you don't need to worry about understanding the JavaScript code. You will learn about JavaScript in future modules.
**注意** ：这个交互式示例使用了 JavaScript，但你无需担心理解 JavaScript 代码。你将在未来的模块中学习 JavaScript。

```
html
<button type="button">Show Alert</button>
<script src="index.js"></script>
javascript
const btn = document.querySelector("button");
btn.addEventListener("click", () => alert("You clicked on the alert button"));
```

Another possible value for the `type` attribute is the `submit` value. Here is an example of using a `button` element with the `submit` type.
**类型`属性的`另一个可能值是`提交submit`值。**这里有一个使用`按钮元素与``提交`类型配合的示例。

```html
<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="submit">Submit form</button>
</form>
```



<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="submit">Submit form</button>
</form>

Inside this `form` element, there is a `label` and `input` element for the user's email address. When the user clicks on the submit button, their data will be sent to the server and will be processed. The third possible value for the `type` attribute is the `reset` value. Here is an example of a `form` element with reset and submit buttons.
在这个`表单form`元素中，有用户电子邮件地址的`lable标签`和`input输入`元素。**当用户点击提交按钮时，他们的数据将被发送到服务器并进行处理。**` 类型type`属性的第**三个可能值是`重置reset`值。**这里有一个带有重置和提交按钮的`表单`元素示例。

Enable the interactive editor and interact with the email input in the preview window by providing a fake email address. Then click on the reset button to see your email disappear from the field.
启用交互式编辑器，并通过提供假邮箱地址与预览窗口中的邮件输入互动。然后点击重置按钮，你的邮件会从栏中消失。

```html
<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="reset">Reset form</button>
  <button type="submit">Submit form</button>
</form>
```

<form action="">
  <label for="email">Email address:</label>
  <input type="email" id="email" name="email" />
  <button type="reset">Reset form</button>
  <button type="submit">Submit form</button>
</form>

In this modified example, a `label` and `input` element are used to collect the user's email address. **When the user clicks on the reset button, then it will clear out all of their input data.** It is important to note that reset buttons are usually not the best idea because they could lead to users accidentally resetting their data. Also, multiple buttons in your form could clutter up the user interface.
在这个修改后的例子中，使用`标签`lable和`输入`input元素来收集用户的电子邮件地址。**当用户点击重置按钮时，系统会清除所有输入数据。**需要注意的是，**重置按钮通常不是最好的选择，因为它们可能导致用户意外重置数据。**另外，**表单里有多个按钮可能会让用户界面显得杂乱。**

Another way to create buttons in HTML is to use the `input` element. The `input` element also has a `type` attribute with the possible values of `submit`, `reset`, and `button`. Here is an example of using the `input` element with the `type` set to `button`:
**在 HTML 中创建按钮的另一种方法是使用`输入`input元素。**` 输入`input元素还有一个`类型`type属性，可能包含`提交submit `、` 重置`reset和`按钮`button等值。以下是使用`输入元素并将``类型`type设置为`按钮`button的示例：

```
html
<input class="start-btn" type="button" value="Start Game" />
<script src="index.js"></script>

javascript
document.addEventListener("DOMContentLoaded", () => {
  const btn = document.querySelector(".start-btn");
  btn.addEventListener("click", () => {
    const paraEl = document.createElement("p");
    const bodyEl = document.querySelector("body");

    bodyEl.appendChild(paraEl);
    paraEl.textContent = "The game has started!!!";
  });
});
```

The `value` attribute is used to show the button text. So, what is the difference between using the `input` and `button` elements? `input` elements are void elements, which means they cannot have child nodes, such as text, and can only have a start tag. On the other hand, the `button` element offers more flexibility because you can nest text, images, and icons inside it.
`value` 属性用于显示按钮文本。**那么，使用`输入`input元素和`按钮`button元素有什么区别？` 输入`input元素是void element空元素，意味着它们不能有子节点，比如文本，只能有起始标签。**另**一方面，` 按钮`button元素则更具灵活性，因为你可以在其中嵌套文字、图片和图标。**

### 3、什么是 HTML 表单中的客户端表单验证 Client-Side Form Validation，有哪些例子？

When a user fills out a form on your website, it is important that they fill out all of the necessary information in the correct format. HTML form controls, like inputs, have a lot of built-in validation that you can use to check for invalid data. This will help ensure that the user fixes these mistakes before the information is submitted and processed by the server.
当用户在你的网站上填写表格时，务必以正确的格式填写所有必要信息。**HTML 表单控件和输入一样，内置了很多验证功能，可以用来检查无效数据。**这将**帮助用户在信息提交和处理前及时修正这些错误。**

The term "client-side" refers to everything that happens on the user's computer or device, like the part of a website or app you interact with directly. This includes the layout, design, and any interactive features.
**“客户端” "client-side"** 一词**指的是用户电脑或设备上发生的所有事情**，比如**你直接交互的网站或应用部分。这包括布局、设计和任何互动功能。**

The term "server-side" refers to everything that happens on the server, the computer, or system, that hosts the website or app. This includes processing data, running applications, and handling requests that come from the user's device.
**“服务器端”"server-side"**一词**指的是托管网站或应用的服务器、计算机或系统上发生的所有事情。**这包括**处理数据、运行应用程序以及处理来自用户设备请求的请求。**

While client-side validation is important, you also need server-side validation for added security. Malicious users can bypass client-side checks, so robust server-side measures are essential. You'll learn more about this in a later module. For now, let's take a look at some examples of client-side form validation.
**虽然客户端验证很重要，但你还需要服务器端验证以增强安全性**。**恶意用户可以绕过客户端检查，因此强大的服务器端措施至关重要。**你将在**后续的模块中了解更多。现在，让我们来看一些客户端表单验证的例子。**

One common example of built-in form validation is to use the `required` attribute in inputs. The `required` attribute specifies that the user needs to fill out that portion of the form before it gets submitted. Here is an example of using the `required` attribute in an email input.
**内置表单验证的一个常见例子是在输入中使用`所需的` `required`属性**。`required` 属性**指定用户需要填写表格的那部分**，**才能提交**。这里是一个在邮件输入中使用`所需`required属性的示例。

Click on the `Submit Form` button without providing an email address and you will see a message pop up telling you to fill out the field.
点击提交`表单`按钮，但不提供电子邮件地址，您将弹出一条提示，提示填写该栏。

```html
<form action="">
  <label for="email">Email Address (Required field):</label>
  <input required type="email" name="email" id="email" />
  <button type="submit">Submit Form</button>
</form>
```

<form action="">
  <label for="email">Email Address (Required field):</label>
  <input required type="email" name="email" id="email" />
  <button type="submit">Submit Form</button>
</form>

弹出请填写此字段对话框

Each browser will have its own set of styles for showing this alert message.
**每个浏览器都有自己一套显示提醒信息的样式。**

Another advantage of using the email input is that email inputs have some basic validation to ensure correctly formatted email addresses. For example, if you type in random words and click submit, then the browser will show an alert that an `@` sign is missing.
**使用电子邮件输入的另一个优点是**，**邮件输入带有基本的验证，以确保电子邮件地址格式正确。**例**如，如果你输入随机单词并点击提交，浏览器会提示缺少`一个@` 符号**。

Type `abc` into the email field and click on the submit button. You should see a message pop up because it is not a valid email address.
在邮件栏输入 `abc`，点击提交按钮。你应该会看到弹出一条消息，因为那不是有效的邮箱地址。

```html
<form action="">
  <label for="email">Email Address (Required field):</label>
  <input required type="email" name="email" id="email" />
  <button type="submit">Submit Form</button>
</form>
```

It is important to note that browsers only check for basic validation for standard email addresses. It is up to you to add additional layers of validation, which you will learn about in later modules.
**需要注意的是，浏览器只检查标准邮箱地址的基本验证**。**你需要增加额外的验证层，这些你将在后续模块中学习**。

Other forms of validation for email inputs are to use the `minlength` and `maxlength` attributes. Here is an example using the extra validation.
其他验证邮件输入的方式是**使用minlength`最小长度`和maxlength`最大长度`属性。**这里有一个使用额外验证的例子。

Type `b@m` in the field and click on the submit button. You will see a message pop up because it doesn't meet the minimum required length.
在栏中输入 `b@m`，然后点击提交按钮。你会看到一条消息弹出，因为它未达到最低要求长度。

```html
<form action="">
  <label for="email">Email Address (Required field):</label>
  <input
    required
    type="email"
    name="email"
    id="email"
    minlength="4"
    maxlength="64"
  />
  <button type="submit">Submit Form</button>
</form>
```

<form action="">
  <label for="email">Email Address (Required field):</label>
  <input
    required
    type="email"
    name="email"
    id="email"
    minlength="4"
    maxlength="64"
  />
  <button type="submit">Submit Form</button>
</form>

The `minlength` and `maxlength` attributes are used to set the minimum and maximum length in characters for the email input. If you don't include the minimum length or exceed the max length of characters, the browser will show an alert message.
`minimum最小长度`和maximum`最大长度`属性用于设置电子邮件输入的最小和最大字符长度。如果你没有包含最小长度或超过最大字符长度，浏览器会显示警报信息。

### 4、不同的form状态有哪些，为什么它们重要？Different Form States（focused readonly disabled）

In HTML, form controls, like inputs, can be in different stages or conditions like a `focused` state, `readonly` state, or `disabled` state.
在 HTML 中，表单控件和输入一样，可以处于不同阶段或状态，如`聚焦`focused状态、` 只读`readonly状态或`禁用`disabled状态。

The first state would be considered the `default` state. The default state of an email address input is a blank input. That is what the email input looks like when it is first rendered on the page.
第一种状态将被视为`默认`default状态。电子邮件地址输入的默认状态是空白输入。这就是邮件输入在页面上首次渲染时的样子。

```html
<input type="email" name="email" id="email" />
```

When the user clicks on a form control or selects it with the keyboard's tab key, then that means it is in the `focused` state. When an input is in the `focused` state, most browsers will show a blue highlighted border around the input. But you can choose to add additional styles in CSS.
**当用户点击表单控件或用键盘的 Tab 键选择时，说明它处于`焦点`状态。**当输入处于`聚焦`状态时，**大多数浏览器会在输入周围显示蓝色高亮边框。但你可以选择在 CSS 中添加额外的样式。**

Click on any part of the whitespace in the preview window and then press the `tab` key to see the focus state. To see the previews, you will need to enable the interactive editor.
**点击预览窗口中空白的任意部分，然后按 `Tab` 键查看焦点状态。**要查看预览，你需要启用交互式编辑器。

Another form state is the `disabled` state. This state shows users that an input cannot be focused or activated.
**另一种形式状态是`禁用`disabled状态。这种状态向用户表明输入无法被聚焦或激活。**

Enable the interactive editor and try clicking on the email input and you will notice that it will not focus anymore.
启用交互式编辑器，**尝试点击邮件输入，你会发现它不再聚焦。**

```html
<input disabled type="email" name="email" id="email" />
```

<input disabled type="email" name="email" id="email" />

Similar to the `focused` state, you can choose to add additional styles for the `disabled` state using CSS.
类似于`焦点`状态，**你可以选择使用 CSS 为`禁用`状态添加额外的样式。**

Another type of form state is the `readonly` state. This is when a form control, like an input, is not editable by the user. Here is an example of setting an email input to read-only. The `value` attribute is used to set the value shown inside the input field.
**另一种形式状态是`值读`readonly状态。这时表单控件，比如输入，用户无法编辑。**这里有一个将邮件输入设置为只读的示例。`value` 属性用于设置输入字段内显示的值。

Enable the interactive editor and try editing the current value of `example@email.com` in the preview window, and you will notice that is not possible.
启用交互式编辑器，尝试在预览窗口中编辑当前的 `example@email.com` 值，你会发现这是不可能的。

```html
<input
  readonly
  type="email"
  name="email"
  id="email"
  value="example@email.com"
/>
```

A key difference between the `disabled` state and `readonly` state is that `readonly` can be focused while the `disabled` state cannot.
`禁用`状态和`只读`状态的一个关键区别是，` 可读`可以被聚焦，而`禁用`状态则不能。

Understanding the different form states is important because they ensure a smooth user experience by providing clear feedback and guidance while handling errors.
理解不同的表单状态很重要，因为它们通过提供清晰的反馈和指导，确保用户体验流畅，同时处理错误。

## 二、案例※Build a Hotel Feedback Form※

### 1、※Build a Hotel Feedback Form※

The `action` attribute is used to specify where the form data should be sent when the form is submitted.
**`action` 属性用于指定表单提交时应发送到哪里。**

The `method` attribute is used to specify the HTTP method to use when sending the form data. The most common methods are `GET` and `POST`.
**`方法`method属性用于指定发送表单数据时使用的 HTTP 方法。**最**常见的方法是 `GET` 和 `POST`。你将在后续模块中学习 HTTP 方法的工作原理。**You will learn about how HTTP methods work in later modules.

```html
<label for="name">Name:</label>
<input type="text" id="name" name="name">
```

**The `for` attribute on the `label` element should match the `id` attribute on the `input` element.** This is known as an explicit association.这被称为显式关联。

```
<label for="city">Choose a City: </label>
<select id="city" name="city">
  <option value="new-york">New York</option>
  <option value="los-angeles">Los Angeles</option>
  <option value="chicago">Chicago</option>
  <option value="miami">Miami</option>
</select>
```

![image-20251205122332807](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251205122332807.png)代码如下

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Hotel Feedback Form</title>
  </head>
  <body>
    <header>
      <h1>Hotel Feedback Form</h1>
      <p>
        Thank you for staying with us. Please provide feedback on your recent
        stay.
      </p>
    </header>
    <main>
      <form method="POST" action="https://hotel-feedback.freecodecamp.org">
        <fieldset>
          <legend>Personal Information</legend>
          <label for="full-name">Name (required):</label>
          <input type="text" id="full-name" name="name" placeholder="e.g., John Doe" required size="20">

          <label for="email">Email address (required):</label>
          <input
            placeholder="example@email.com"
            required
            id="email"
            type="email"
            name="email"
            size="20"
          />
          <label for="age">Age (optional):</label>
          <input type="number" name="age" id="age" min="3" max="100" />
        </fieldset>

        <fieldset>
          <legend>Was this your first time at our hotel?</legend>
          <input id="yes-option" type="radio" name="hotel-stay" />
          <label for="yes-option">Yes</label>
          <input id="no-option" type="radio" name="hotel-stay" />
          <label for="no-option">No</label>
        </fieldset>

        <fieldset>
          <legend>
            Why did you choose to stay at our hotel? (Check all that apply)
          </legend>

          <input type="checkbox" id="ads" name="ads" value="ads" />
          <label for="ads">Social Media Ads</label>

          <input
            type="checkbox"
            id="recommendation"
            name="recommendation"
            value="recommendation"
          />
          <label for="recommendation">Personal Recommendation</label>
          
          <input type="checkbox" id="location" name="location" value="location" />
          <label for="location">Location</label>

          <input
            checked
            type="checkbox"
            id="reputation"
            name="reputation"
            value="reputation"
          />
          <label for="reputation">Reputation</label>
          
          <input type="checkbox" id="price" name="price" value="price" />
          <label for="price">Price</label>
        </fieldset>

        <fieldset>
          <legend>Ratings</legend>

          <label for="service">How was the service?</label>

          <select name="service" id="service">
            <option value="poor">Poor</option>
            <option value="satisfactory">Satisfactory</option>
            <option value="good">Good</option>
            <option value="very-good">Very Good</option>
            <option selected value="excellent">Excellent</option>
          </select>

          <label for="food">How was the food?</label>

          <select name="food" id="food">
            <option value="poor">Poor</option>
            <option value="satisfactory">Satisfactory</option>
            <option value="good">Good</option>
            <option value="very-good">Very Good</option>
            <option selected value="excellent">Excellent</option>
          </select>
        </fieldset>

        <label for="comments">Other Comments?</label>
        <textarea cols="30" rows="10" name="comments" id="comments"></textarea>

        <button type="submit">Submit</button>
      </form>
    </main>
  </body>
</html>
```

## 三、Working with Tabels表格工作原理

### 1、HTML 表格是用来做什么的，又不应该用在哪些方面？

HTML tables aren't used as much these days as they used to be. But, as a frontend developer, you should still be familiar with them. Tables are one of the earliest ways devs had for displaying data in a browser way back in the 1990s.
HTML 表格现在的使用频率不如以前。但作为前端开发者，你仍然应该熟悉它们。表格是开发者在 1990 年代浏览器中显示数据的最早方式之一。

Here's an example of code used to generate a table from the U.S. Bureau of Labor Statistics:
以下是美国劳工统计局用于生成表格的代码示例：

<table id="quickfacts">
  <thead>
    <tr>
      <th colspan="2">Quick Facts: Software Developers, Quality Assurance Analysts, and Testers</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2023 Median Pay</th>
      <td>
        $130,160 per year
        <br>$62.58 per hour
      </td>
    </tr>
    <tr>
      <th>Typical Entry-Level Education</th>
      <td>Bachelor's degree</td>
    </tr>
    <tr>
      <th>Work Experience in a Related Occupation</th>
      <td>None</td>
    </tr>
    <tr>
      <th>On-the-job Training</th>
      <td>None</td>
    </tr>
    <tr>
      <th>Number of Jobs, 2022</th>
      <td>1,795,300</td>
    </tr>
    <tr>
      <th>Job Outlook, 2022-32</th>
      <td>25% (Much faster than average)</td>
    </tr>
    <tr>
      <th>Employment Change, 2022-32</th>
      <td>451,200</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>If this table had a footer it would be here.</th>
    </tr>
  </tfoot>
</table>

```
<table id="quickfacts">
  <thead>
    <tr>
      <th colspan="2">Quick Facts: Software Developers, Quality Assurance Analysts, and Testers</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2023 Median Pay</th>
      <td>
        $130,160 per year
        <br>$62.58 per hour
      </td>
    </tr>
    <tr>
      <th>Typical Entry-Level Education</th>
      <td>Bachelor's degree</td>
    </tr>
    <tr>
      <th>Work Experience in a Related Occupation</th>
      <td>None</td>
    </tr>
    <tr>
      <th>On-the-job Training</th>
      <td>None</td>
    </tr>
    <tr>
      <th>Number of Jobs, 2022</th>
      <td>1,795,300</td>
    </tr>
    <tr>
      <th>Job Outlook, 2022-32</th>
      <td>25% (Much faster than average)</td>
    </tr>
    <tr>
      <th>Employment Change, 2022-32</th>
      <td>451,200</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>If this table had a footer it would be here.</th>
    </tr>
  </tfoot>
</table>
```

As you can see, there's a main `table` element with an `id` set to `quickfacts`. Inside it, the table has a table head element, `thead`, table body element, `tbody`, and a table foot element, `tfoot`.
如你所见，` 有一个主``表`元素，ID 设置为快速`事实 `。在它内部，桌子有桌面元素、`thead`、桌子主体元素、`tbody`，以及桌脚元素 `tfoot`。

The table head, body, and foot elements can each contain some number of table rows, `tr`. And each table row can contain a table header `th` which labels the data in that row. It can also contain some number of individual data cells, called table data, `td`.
桌面、主体和脚部元素各自可以包含若干条表格行，`tr`。每个表行可以包含表头 `th`，标记该行的数据。它也可以包含若干个独立的数据单元格，称为表数据，`td`。

Now, that's a lot of HTML elements. But don't be intimidated – these follow a simple hierarchy.
这可是大量的 HTML 元素。但不要害怕——这些组织遵循简单的等级制度。

<table>
  <thead>
    <tr>
      <th>The title of this table</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>First Row</th>
      <td>
        First Data Cell
      </td>
    </tr>
    <tr>
      <th>Second Row</th>
      <td>
        Second Data Cell
      </td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>The footer of this table, which might contain date of publication, author credits, or other meta information.</th>
    </tr>
  </tfoot>
</table>

```html
<table>
  <thead>
    <tr>
      <th>The title of this table</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>First Row</th>
      <td>
        First Data Cell
      </td>
    </tr>
    <tr>
      <th>Second Row</th>
      <td>
        Second Data Cell
      </td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th>The footer of this table, which might contain date of publication, author credits, or other meta information.</th>
    </tr>
  </tfoot>
</table>
```

So as you can see, the data itself is always within a `tr` – and within that `tr` element is a `th` element with a header, and a `td` element with data.
所以你可以看到，**数据本身总是在`一个 tr` 里——而在 `tr` 元素里有一个带头部的 `th` 元素，还有一个带数据的 `td` 元素。**

Some websites will choose to use `div`s to build their own tables instead of using the more appropriate `table` element.
有些网站会选择用 `div`s 来构建自己的表，而不是使用更合适的`表`table元素。

While it is possible to display tabular data using generic `div` elements, it is still better to use the `table` element instead.
**虽然可以使用通用`的 div` 元素显示表格数据，但最好还是使用`表格`table元素。**

Many years ago, developers might have used a `table` to position non-data elements on a webpage. This was never considered a best practice. But you may encounter some codebases where tables are still used like this.
多年前，**开发者可能会用`表格`来在网页上放置非数据元素。这从未被认为是最佳实践。**但你可能会遇到一些代码库仍然这样使用表。

Nowadays, developers use CSS flexbox and grid to layout their designs. freeCodeCamp will cover these tools in depth later.
**如今，开发者使用 CSS flexbox 和 grid 来布局设计。freeCodeCamp 稍后会深入介绍这些工具。**

For now, just use HTML tables for their original intended purpose: displaying tabular data.
**目前，先用 HTML 表格来实现它们最初的用途：显示表格数据。**

table 

thead/tbody/tfoot  

tr  

th/td

### 2、※Calculus Final Exam Grades※

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Calculus Final Exams Table</title>
    <meta charset="UTF-8" />
  </head>
  <body>
    <table>
      <caption>
        Calculus Final Exam Grades
      </caption>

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

        <tr>
          <td>Thompson</td>
          <td>Jane</td>
          <td>77</td>
        </tr>

        <tr>
          <td>Williams</td>
          <td>Natalie</td>
          <td>83</td>
        </tr>
      </tbody>

      <tfoot>
        <tr>
          <td colspan="2">Average Grade</td>
          <td>78.8</td>
        </tr>
      </tfoot>
    </table>
  </body>
</html>
```

### 3、※Build a Book Catalog Table※

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Catalog</title>
</head>

<body>
  <table>
    <thead>
      <tr>
        <th>Title</th>
        <th>Author</th>
        <th>Genre</th>
        <th>Publication Year</th>
      </tr>
    </thead>
    <tbody>

      <tr>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      </tr>

      <tr>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      </tr>

      <tr>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      </tr>
      
      <tr>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      </tr>

      <tr>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      <td>A</td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <td colspan="4">
          Total Books: 5
        </td>
      </tr>
    </tfoot>
  </table>
</body>

</html>
```

## 四、Working with HTML Tools /Debug

### 1、什么是 HTML 验证器Validator，它如何帮助你调试Debug代码？

HTML is a very forgiving language – elements still render even when you make mistakes, like forgetting to include a closing tag.
HTML 是一种非常宽容的语言——即使你犯错，比如忘记加结尾标签，元素依然会被渲染。

Let's say you have an `h2` element without a closing tag:
假设你有一个没有闭合标签的 `h2` 元素：

```html
<h1>Article Topic</h1>
<h2>Subheading 1 </h2>
<h2>Subheading 2 </h2>

<!-- This h2 does not have a closing tag -->
<h2>Subheading 3
```

The `h2` without a closing tag will still render fine. This happens because browsers use a parsing algorithm that handles common errors and tries to render HTML as closely as possible to the author's intention.
**没有关闭标签的 `h2` 依然能正常渲染。**这是**因为浏览器使用解析算法处理常见错误，并尽量渲染 HTML 与作者的意图一致。**

But this could backfire sometimes. Let's add a few paragraphs under the existing heading 2 tags in the code:
但这**有时会适得其反。**我们在代码中现有的标题下加几段，两个标签：

```html
<h1>Article Topic</h1>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Maiores, nisi.</p>

<h2>Subheading 1 </h2>
<p>Lorem, ipsum dolor sit amet consectetur adipisicing elit. At, doloremque.</p>

<h2>Subheading 2 </h2>
<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Unde, placeat.</p>

<!-- This h2 does not have a closing tag -->
<h2>Subheading 3
<p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Tempore, illum.</p>
```

As a result, the paragraph element under the `h2` without a closing `h2` tag renders as heading 2. This is why you need an HTML validator.
**因此，`h2` 下方没有关闭 `h2` 标签的段落元素会被渲染为标题 2。这就是为什么你需要一个 HTML 验证器。**

An HTML validator is a tool that checks the validity of your HTML code against the standard HTML specifications. It helps you identify errors and warnings in your HTML code, ensuring your web pages are correctly structured and compliant with web standards.
**HTML 验证器 validator是一种工具，用于检查你的 HTML 代码是否符合标准 HTML 规范的有效性。**它**帮助您识别 HTML 代码中的错误和警告，确保网页结构正确并符合网页标准。**

Using an HTML validator benefits not only you and your future code reviews, but also anybody else going through your code, such as your teammates and open-source contributors.
**使用 HTML 验证器不仅有利于你和你未来的代码审查，也惠及所有正在审查你代码的人，比如你的团队成员和开源贡献者。**

There are several HTML validators out there you can use. The most widely accepted one is the `w3.org` markup validation service.
市面上有好几个 HTML 验证器可以用。**最广泛接受的是 `w3.org` 标记验证服务。**

When you visit the site [`validator.w3.org`](https://validator.w3.org/), you can click on the `Validate by Direct Input` button and paste in your HTML code.
访问网站 [`validator.w3.org`](https://validator.w3.org/) 时，你可以点击“` 通过直接输入验证 `”按钮，粘贴你的 HTML 代码。

When you click on the `Check` button, then a list of results will display with the errors that need to be fixed.
点击 `“检查 `”按钮后，会显示需要修正的错误列表。

Another HTML validator that you can use is [`jsonformatter.org`](https://jsonformatter.org/).
另一个你可以使用的 HTML 验证器是 [`jsonformatter.org`](https://jsonformatter.org/)。

You can copy and paste your HTML code inside the first editor, and when you click on the `Validate` button, it will show you any errors you have in your code.
你可以在第一个编辑器里复制粘贴你的 HTML 代码，点击“` 验证 `”按钮时，它会显示你代码中存在的任何错误。

### 2、如何使用 DOM 检查器 Inspector和开发工具来调试和构建你的项目

When you are building out your projects, you will frequently run into issues where your programs are not working as expected.
在**构建项目时，你经常会遇到程序无法按预期运行的问题。**

Programmers often refer to issues as bugs. The process of finding and fixing these bugs is known as debugging.
**程序员通常将问题称为漏洞**。**发现和修复这些漏洞的过程称为调试。**

To debug your code, you will need to use some tools provided by your browser.
**调试代码时，你需要使用浏览器提供的一些工具。**

Two important tools to use would be the **DOM inspector and developer tools.**
两个重要的工具是 **DOM 检测器和开发者工具。**

The DOM inspector allows you to inspect the HTML structure of the page you are on.
**DOM 检查器允许你检查当前页面的 HTML 结构。**

The DOM stands for Document Object Model. It is a tree-like structure that represents the elements on a page. You will learn more about the DOM in later modules.
**DOM 代表文档对象模型（Document Object Model）。它是一种树状结构，表示页面上的元素。**你将在后续模块中学到更多关于 DOM 的内容。

The developer tools allow you to inspect the HTML, CSS, and JavaScript of the page you are on.
**开发者工具允许你检查当前页面的 HTML、CSS 和 JavaScript。**

Let's take a look at an HTML example that contains a small bug in the anchor element:
**让我们来看一个包含锚点元素小漏洞的 HTML 示例：**

```html
<a href="https://www.freecodecamp.org/larn/">freeCodeCamp curriculum</a>
```

When you click on the link, it will lead to a 404 page. A 404 page is an error page that appears when a user tries to access a webpage that doesn't exist on the server.
点击链接后，**会跳转到404页面。404页面是用户尝试访问服务器上不存在的网页时出现的错误页面。**

The intent is for the link to lead to the freeCodeCamp curriculum.
目的是让链接指向 freeCodeCamp 课程。

To see what the issue might be, you can use the developer tools.
**要看看问题出在哪里，你可以用开发者工具。**

To open the developer tools in your browser, you can right-click on the page and select `Inspect`.
要在浏览器中打开开发者工具developer tools，你可以**右键点击页面并选择 `“检查Inspect `”。**

You can also use `Control Shift I` on your PC keyboard or `Command Option I` on your Mac.
你也可以在 **PC 键盘上使用 `Control Shift I`**，在 **Mac 上使用 `Command Option I`。**

When you open developer tools in Google Chrome, you'll see a number of tabs. The first tab is called the `Elements` tab. This tab shows you the HTML structure of the page you are on.
**当你在 Google Chrome 打开开发者工具时，会看到多个标签页。第一个标签页叫做`元素`elements标签。**这个标签页显示你所在页面的 HTML 结构。

The second tab is called the `Console` tab. This tab shows you any errors that might be occurring on the page.
第二个标签叫做`控制台`Console` tab`标签。**这个标签页会显示页面上可能出现的任何错误。**

In the situation where you have a broken link, you can check the console to see the error messages for that broken link. The common message that continues to display for the broken link is the 404 error. The 404 error indicates that the page is not found.
**在链接断裂的情况下，你可以查看控制台查看该链接的错误信息。**该**链接断裂时常见的提示是404错误。404错误表示页面未找到。**

This lets us know that the issue is with the URL in the anchor element. When you inspect the `href` value you will see there is a typo.
**这让我们知道问题出在锚点元素的 URL 上。当你检查 `href` 值时，会发现有个拼写错误。**

Right now the console message shows `/larn` against a 404, but the correct URL should be `/learn`. When the link is corrected, then it will work as expected.
目前控制台消息显示 `/larn` 对应 404，但正确的 URL 应该是 `/learn`。当链接修正后，它就会正常工作。

You will learn more about working with the developer tools throughout the certification, but this is just a short example on how it can help you debug your code.
你会在认证过程中学到更多关于使用开发工具的知识，但这只是一个简短的例子，说明它如何帮助你调试代码。