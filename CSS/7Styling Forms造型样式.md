# 7Styling Forms造型样式

## 一、Best Practices for Styling Formms样式设计的最佳实践

### 1、有哪些文本输入样式的最佳实践？

As with all text elements you need to ensure the styles you apply to the text input are accessible. This means the font needs to be adequately sized and the color needs to have sufficient contrast with the background.
**和所有文本元素一样，你需要确保应用到文本输入的样式是可访问的**。

**这意味着字体需要有足够的大小，颜色也要与背景有足够的对比度**。

![image-20251215150809241](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251215150809241.png)

```CSS
<link rel="stylesheet" href="styles.css">

<form class="accessible-form">
  <label for="username">Username</label>
  <input type="text" id="username" name="username" placeholder="Enter your username">
  <button type="submit">Submit</button>
</form>
CSS
body {
  background-color: #f9fafb;
  color: #222;
  padding: 2rem;
}

.accessible-form {
  max-width: 320px;
  margin: 0 auto;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

input[type="text"] {
  width: 100%;
  padding: 0.6rem 0.8rem;
  font-size: 1rem;
  border: 2px solid #555;
  border-radius: 4px;
  background-color: #fff;
  color: #111;
}

input[type="text"]:focus {
  outline: 3px solid #1e90ff;
  border-color: #1e90ff;
}

button {
  margin-top: 1rem;
  padding: 0.6rem 1rem;
  font-size: 1rem;
  background-color: #1e90ff;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover,
button:focus {
  background-color: #187bcd;
}
```

The placeholder, however, is often forgotten. It's important to remember that this is also text and you will likely need to change the styling to ensure it's readable.
**不过占位符placeholder常常被遗忘**。

**重要的是要记住，这也是文本，你可能需要更改样式以确保可读性**。

```HTML
<link rel="stylesheet" href="styles.css">

<form class="accessible-form">
  <label for="email">Email address</label>
  <input type="email" id="email" name="email" placeholder="you@example.com">
  <button type="submit">Submit</button>
</form>

```

Another thing to keep in mind is that you should allow the user to modify the input. For example, if it's a text area you should not remove the ability to resize it. The input should also scale accordingly when the user zooms the page.
**还有一点要注意，你应该允许用户修改输入**。

**例如，如果是文本区域，你不应该取消调整大小的功能**。

**当用户缩放页面时，输入也应该相应缩放**。

Input elements are also focusable. When you are editing your styles you should take care that you preserve a noticeable indicator when the element has focus such as a bold border.
**输入元素也是可聚焦的focusable**。

**编辑样式时，应注意保留一个明显的焦点标记，比如粗体边框**。

![image-20251215151000776](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251215151000776.png)

Additionally there is the error state to consider. When the user's text does not pass the input validation there is a visual indicator that shows there is something wrong.
**此外，还需要考虑错误状态**。

**当用户的文本未通过输入验证时，会有一个视觉指示显示存在问题**。

To have the error message dynamically update, you would need to use JavaScript, which you will learn about in future lessons.
**要让错误信息动态更新，你需要使用 JavaScript，这部分你将在未来的课程中学习**。

As you give your element your personal flair, you want to be sure that the error state is still noticeable and that it does not look similar to the focus indicator. With all this in mind you can now create captivating user forms.
**当你赋予元素个人标识时，你要确保错误状态依然明显，且看起来不像焦点指示器**。

考虑到这些，你现在可以创建吸引人的用户表单。

### 2、什么时候应该使用外观：无来处理样式、搜索输入和复选框的问题？

Let's learn when to use `appearance: none` to address styling issues for search input, checkboxes and radio buttons.
**让我们学习何时使用appearance: none，**

**以解决搜索输入、复选框和单选按钮的样式问题**。

Browsers apply default styling to a lot of elements. In the case of input elements your ability to style them with CSS can feel rather restricted. So, you may want to use appearance: none to hide aspects of the default element and build your own instead. For example, this would hide the default checkboxes for a checkbox input allowing you to use custom indicators like a green tick and a red X to show the state. For a search input, WebKit based browsers will show a default search icon and a cancel button. Hiding these allows you to create your own indicators that would appear on all browsers.
**浏览器会给很多元素应用默认样式。对于输入元素来说，用 CSS 来做样式可能会显得受限。**

**所以，你可以用appearance: none属性来隐藏默认元素的某些方面，自己构建**。

**例如，这样可以隐藏默认的复选框输入，允许你使用自定义指示器，比如绿色勾和红色 X 来显示状态**。

**对于搜索输入，基于 WebKit 的浏览器会显示默认的搜索图标和取消按钮**。

**隐藏这些功能可以让你创建自己的指示，这些指示器会在所有浏览器中出现**。

Here is an example of a custom checkbox:
这里有一个自定义复选框的示例：

NOTE: Some of the CSS in this example uses properties that haven't been covered yet. This is just to give you an idea of how to create a custom checkbox. You will learn how all of this works in future lessons and workshops.
注意：本例中的一些 CSS 使用了尚未涵盖的属性。这只是为了让你了解如何创建自定义复选框。你将在未来的课程和工作坊中学习这些工作原理。

```CSS
<link rel="stylesheet" href="styles.css" />
<form>
  <label>
    <input class="checkbox" type="checkbox" /> Agree
  </label>
</form>

.checkbox {
  appearance: none;///////////////////先去除appearance: none//////////////////
  width: 18px;
  height: 18px;
  border: 2px solid #ccc;
  border-radius: 4px;
  display: inline-block;
  position: relative;
  cursor: pointer;
  transition: all 0.25s ease;
  vertical-align: middle; 
}

.checkbox:hover {
  border-color: #888;
}

.checkbox:checked {
  background-color: #4caf50;
  border-color: #4caf50;
}

.checkbox:checked::after {
  content: "";
  position: absolute;
  left: 4px;
  top: 0px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.checkbox:focus {
  outline: 2px solid #90caf9;
  outline-offset: 2px;
}
```

WebKit is a software engine that helps web browsers display websites. Browsers like Safari use WebKit to make sure web pages look and work correctly. This appearance: none CSS property gives you complete control over the styling, but it does come with some things to look out for. The default interactive components of input elements include features such as focus and error indicators which you will need to ensure aren't lost.
**WebKit 是一款帮助网页浏览器显示网站的软件引擎**。

**像 Safari 这样的浏览器使用 WebKit 确保网页的外观和功能正常**。

外观 ：**没有任何 CSS 属性能让你完全控制样式，但它确实有一些需要注意的地方**。

**输入元素的默认交互组件包括焦点和误差指示器等功能，你需要确保这些功能不会丢失**。

Creating consistent cross-platform styling is a great reason to use this property. You can also use it to ensure that tap targets on a mobile device are large enough or that the colors of a checkbox have enough contrast.
**打造一致的跨平台风格是使用该平台的绝佳理由**。

**你还可以用它来确保移动设备上的点击目标足够大，或者复选框的颜色对比度足够**。

### 3、在为特殊输入元素设计时，常见的问题Issues有哪些？Special Input Elements

Let's learn about some of the common issues when trying to style special input elements like the datetime-local and color inputs.
让我们了解一下在尝试为**特殊输入元素（如 datetime-local 和 color）设计时常见的问题**。

These special types of inputs rely on complex pseudo-elements to create things like the date and color pickers. This presents a significant challenge for styling these inputs. 

One challenge is that, **because the default styling depends entirely on the browser**, CSS that makes the picker look right in one browser may produce a very different result in another.
**这些特殊输入依赖于复杂的伪元素来创建日期和颜色选择器等功能**。

**这给这些输入的样式设计带来了重大挑战**。

**一个挑战是，由于默认样式完全依赖浏览器，使选择器在一个浏览器中看起来合适的 CSS 在另一个浏览器中可能产生截然不同的结果**。

Here is an example of a color input:
这里是一个颜色输入的例子：

```CSS
<link rel="stylesheet" href="styles.css">

<form>
  <label for="favorite-color">Pick your favorite color:</label>
  <input type="color" id="favorite-color" name="favorite-color">
</form>

input {
  padding: 8px 12px;
  margin: 8px 0;
  border-radius: 6px;
  border: 1px solid #ccc;
}

input[type="color"] {
  width: 60px;
  height: 40px;
  padding: 0;
  border: 2px solid #555;
  border-radius: 4px;
  cursor: pointer;
}

```

Another may be the complexity of the pseudo-element. Consider the date selector; there are a lot of moving parts here and the complex structure of the pseudo-element might pose a significant challenge in applying styling to the right areas.
**另一个可能是伪元素的复杂性**。

考虑日期选择器;这里有很多环节，**伪元素的复杂结构可能会给设计到合适的区域带来重大挑战**。

Here is an example of a date input:
这里有一个日期输入的例子：

```CSS
input {
  padding: 8px 12px;
  margin: 8px 0;
  border-radius: 6px;
  border: 1px solid #ccc;
}

input[type="date"] {
  padding: 6px 10px;
  border: 2px solid #555;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
}

input[type="date"]::-webkit-calendar-picker-indicator {
  background-color: #4CAF50;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

```

Of course, with these complex elements, you also run the risk of accidentally losing important functionality when you manually style them. Not only could you lose important indicators like the focus state or selected item but you could potentially break the selector entirely.
**当然，面对这些复杂的元素，手动样式时也有可能意外丢失重要功能**。

**你不仅可能丢失焦点状态或选中物品等重要指示，甚至可能完全损坏选择器**。

For these reasons many developers rely on JavaScript libraries or custom components entirely instead of using the browser's built-in components.
**因此，许多开发者完全依赖 JavaScript 库或自定义组件，而非浏览器内置组件**。

## 二、案例

### 1、※Design a Registration Form 设计注册表格※

​	![image-20251216215545611](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251216215545611.png)

To style the submit button, you can use an attribute selector, which selects an element based on the given attribute value. Here is an example:
要为提交按钮做样式，可以使用属性选择器，根据给定的属性值选择元素。这里有一个例子：

Example Code  示例代码

```CSS
input[name="password"]
```

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Registration Form</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <h1>Registration Form</h1>
    <p>Please fill out this form with the required information</p>
    <form method="post" action='https://register-demo.freecodecamp.org'>
      <fieldset>
        <label for="first-name">Enter Your First Name: <input id="first-name" name="first-name" type="text" required /></label>
        <label for="last-name">Enter Your Last Name: <input id="last-name" name="last-name" type="text" required /></label>
        <label for="email">Enter Your Email: <input id="email" name="email" type="email" required /></label>
        <label for="new-password">Create a New Password: <input id="new-password" name="new-password" type="password" pattern="[a-z0-5]{8,}" required /></label>
      </fieldset>
      <fieldset>
        <legend>Account type (required)</legend>
        <label for="personal-account"><input id="personal-account" type="radio" name="account-type" value="personal" class="inline" checked /> Personal</label>
        <label for="business-account"><input id="business-account" type="radio" name="account-type" value="business" class="inline" /> Business</label>
      </fieldset>
      <fieldset>
        <label for="profile-picture">Upload a profile picture: <input id="profile-picture" type="file" name="file" /></label>
        <label for="age">Input your age (years): <input id="age" type="number" name="age" min="13" max="120" /></label>
        <label for="referrer">How did you hear about us?
          <select id="referrer" name="referrer">
            <option value="">(select one)</option>
            <option value="1">freeCodeCamp News</option>
            <option value="2">freeCodeCamp YouTube Channel</option>
            <option value="3">freeCodeCamp Forum</option>
            <option value="4">Other</option>
          </select>
        </label>
        <label for="bio">Provide a bio:
          <textarea id="bio" name="bio" rows="3" cols="30" placeholder="I like coding on the beach..."></textarea>
        </label>
      </fieldset>
      <a href="https://www.freecodecamp.org/news/terms-of-service">Read our terms and conditions</a>
      <label for="terms-and-conditions">
        <input class="inline" name="terms" id="terms-and-conditions" type="checkbox" required />
        I accept the terms and conditions
      </label>
      <input type="submit" value="Submit" />
    </form>
  </body>
</html>
```



#### （2）CSS

```CSS
body {
  width: 100%;
  height: 100vh;
  margin: 0;
  background-color: #1b1b32;
  color: #f5f6f7;
  font-family: Tahoma;
  font-size: 16px;
}

h1, p {
  margin: 1em auto;
  text-align: center;
}

form {
  width: 60vw;
  max-width: 500px;
  min-width: 300px;
  margin: 0 auto;
  padding-bottom: 2em;
}

fieldset {
  border: none;
  padding: 2rem 0;
  border-bottom: 3px solid #3b3b4f;
}

fieldset:last-of-type {
  border-bottom: none;
}

label {
  display: block;
  margin: 0.5rem 0;
}

input,
textarea,
select {
  margin: 10px 0 0 0;
  width: 100%;
  min-height: 2em;
}

input, textarea {
  background-color: #0a0a23;
  border: 1px solid #0a0a23;
  color: #ffffff;
}

.inline {
  width: unset;
  margin: 0 0.5em 0 0;
  vertical-align: middle;
}

input[type="submit"] {
  display: block;
  width: 60%;
  margin: 1em auto;
  height: 2em;
  font-size: 1.1rem;
  background-color: #3b3b4f;
  border-color: white;
  min-width: 300px;
}

input[type="file"] {
  padding: 1px 2px;
}

a{
  color:#dfdfe2;
}

```

### 2、※Design a Contact Form联系表单※

![image-20251217141537720](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251217141537720.png)

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Contact Form</title>
    <link href="styles.css" rel="stylesheet">
</head>

<body>
    <div class="form-container">
        <form>
            <h2>Contact Form</h2>
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            <label for="message">Message:</label>
            <textarea id="message" name="message" required> </textarea>
            <button type="submit">Submit</button>
        </form>
    </div>
</body>

</html>
```



#### （2）CSS

```CSS
.form-container{
  border-radius:15px;
  background-color:pink;
  padding:20px 20px;
  width:60vw;
  margin:0 auto;
}

label{
  display:block;
  margin:0px;
  color:#3f3f3f;
}

input{
  width:80%;
  max-width:500px;
  min-width:200px;
  padding:5px;
  margin:20px 0 20px 0;
  height:1.5rem;
}

textarea{
  width:80%;
  max-width:500px;
  min-width:200px;
  padding:1.1em;
  margin:0 0 10px 0;
}

button{
  background-color:green;
  font-size:16px;
  color:pink;
  display:block;
}

button:hover{
  background-color:yellow;
}
```

### 3、Build a Game Settings Panel游戏设置面板

![image-20251217143917919](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251217143917919.png)

Finally, set the cursor property to pointer on the label elements. This will change the cursor to a hand icon when a user hovers over a label, signaling that the element is clickable and improving the overall user experience.
最后，将光标属性设置为标签元素上的指针 。当用户鼠标悬停在标签上时，光标会变成手型图标，表示元素可点击，提升整体用户体验。

transition: all 0.3s;

```CSS
input[type='checkbox']:checked {
  background-color: #f1be32;
  border-color: #e2a60d;
}
input[type="checkbox"]:checked::after{
  content:"✓"
}
```



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Game Settings Panel</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div class="settings-card">
      <h1>Game Settings</h1>
      <label> <input type="checkbox" />Sound Effects</label>
      <label> <input type="checkbox" />Background Music</label>
      <label> <input type="checkbox" />Hard Mode</label>
      <label> <input type="checkbox" />Haptic feedback</label>
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
body {
  height: 100vh;
  background-color: #f0f0f0;
  text-align: center;
}

.settings-card {
  max-width: 250px;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  margin: auto;
  text-align: left;
}

h1 {
  text-align: center;
}

label {
  display: block;
  cursor: pointer;
  margin: 8px auto;
}

input[type='checkbox'] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  appearance: none;
  border: 2px solid #f1be32;
  border-radius: 4px;
  background-color: white;
  transition: all 0.3s;
  vertical-align: middle;
  margin-right: 15px;
}

input[type='checkbox']:checked {
  background-color: #f1be32;
  border-color: #e2a60d;
}

input[type="checkbox"]:checked::after {
  content: "✓";
  display: block;
  text-align: center;
  font-weight:bold;
  color:white;
  line-height:20px;
}
```

### 4、Design a Feature Selection Page 设计功能选择页面

#### （1）HTML

```HTML
html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Selection Feature Page</title>
    <link href="styles.css" rel="stylesheet">
</head>
<body>
    <h1>Feature Selection</h1>
    <div class="feature-card-container">
        <label class="feature-card">
            feature-type1 <input type="checkbox">
        </label>
        <label class="feature-card">
            feature-type2 <input type="checkbox">
        </label>
    </div>
</body>
</html>
```



#### （2）CSS

```CSS
input[type="checkbox"]{
  appearance:none;
  width:20px;
  height:20px;
  border-radius: 4px;
  border:2px solid #a0a0a0;
  vertical-align: middle;
  background-color:#d0d0d0;
  cursor:pointer;
}
input[type="checkbox"]:checked{
  background-color:pink;
  border:2px solid green;
}

input[type="checkbox"]:checked::after{
  content: "✓";
  display: block;
  text-align: center;
  font-weight:bold;
  color:green;
  line-height:20px;
}
```

