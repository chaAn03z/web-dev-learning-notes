# 15 Variables 变量

## 一、Working with CSS Variables

### 1、什么是 CSS 自定义属性，它们是如何工作的？

CSS custom properties, also known as CSS variables, are entities defined by CSS authors that contain specific values to be reused throughout a document. They are a powerful feature that allows for more efficient, maintainable, and flexible stylesheets.
**CSS 自定义属性custom properties，也称为 CSS 变量**，

**是由 CSS 作者定义的实体，包含可在文档中重复使用的具体值**。它们是一个强大的功能，使样式表更高效、更易维护且更灵活。

The syntax for declaring a custom property is straightforward. It begins with two dashes (--) followed by the property name:
声明custom property自定义属性的语法很简单。**它以两个破折号（--）开头，后跟属性名称**：

```css
:root {
  --main-color: #3498db;
}
```

In this example, we're declaring a custom property named --main-color with a value of #3498db. The :root pseudo-class is commonly used to declare global custom properties, as it represents the highest-level parent in the DOM tree.
在这个例子中，我们声明了一个名为 --main-color 的自定义属性，取值为 #3498db。

**：root 伪类常用于声明全局自定义属性，因为它代表 DOM 树中的最高层父**。

To use a custom property, you employ the var() function:
**要使用自定义属性，你需要使用 var（） 函数**：var ()函数调用

```CSS
<link rel="stylesheet" href="styles.css">
<button class="button">Click Me</button>

:root {
  --main-color: #3498db;
}

.button {
  background-color: var(--main-color);
}
```

This sets the background color of elements with the class button to the value stored in --main-color.
**它将带有类按钮的元素背景颜色设置为存储在 --main-color 中的值**。

One of the key features of custom properties is that they follow the CSS cascade. This means that you can redefine them for specific elements or contexts:
**自定义属性的一个关键特征是它们遵循 CSS 级联**。

**这意味着你可以针对特定元素或上下文重新定义它们**：

```CSS
<link rel="stylesheet" href="styles.css">
<div class="alert">This is an alert message.</div>

.alert {
  --main-color: #e74c3c;
  background-color: var(--main-color);
}
```

In this case, elements with the class alert will use a different --main-color value, overriding the global definition.
**在这种情况下，带有类警报的元素将使用不同的 --main-color 值，覆盖全局定义**。

Custom properties also support fallback values. If a custom property is not defined or is invalid, you can provide a fallback value:
自定义属性也支持后备值。如果自定义属性未定义或无效，你可以提供一个备用值：**color: var(--text-color, green);**

```CSS
<link rel="stylesheet" href="styles.css">
<div class="text">This is some text.</div>

:root {
  --text-color: green;
}

.text {
  color: var(--text-color, green);
}

```

Here, if --text-color is not defined, the color will default to green.
**这里，如果没有定义 --text-color， 颜色默认为绿色** 。

![image-20251226030639203](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226030639203.png)

Custom properties are particularly useful in creating themeable designs. You can define a set of properties for different themes:
自定义属性在创建主题设计方面尤其有用。你可以为不同主题定义一组属性：

```CSS
:root {
  --bg-color: black;
}

body {
  background-color: var(--bg-color);
}

.light-theme {
  --bg-color: white;
  --text-color: black;
  background-color: var(--bg-color);
  color: var(--text-color);
  padding: 10px;
}

```

![image-20251226030907987](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226030907987.png)

Switching themes becomes as simple as adding or removing a class from the body element.
**切换主题变得简单，只需添加或移除一个职业从主体元素中**。

Custom properties can also be used with media queries to create responsive designs:
自定义属性也可以配合媒体查询创建响应式设计：

```CSS
:root {
  --card-width: 90%;
  --card-bg: #f0f0f0;
  --card-padding: 1rem;
  --text-color: #333;
}

/* Tablet screens and up */
@media (min-width: 600px) {
  :root {
    --card-width: 70%;
    --card-bg: #e8f5e9;
    --card-padding: 1.5rem;
  }
}

/* Desktop screens and up */
@media (min-width: 1024px) {
  :root {
    --card-width: 50%;
    --card-bg: #d0f0ff;
    --card-padding: 2rem;
  }
}

body {
  font-family: system-ui, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #fafafa;
}

.card {
  width: var(--card-width);
  background-color: var(--card-bg);
  padding: var(--card-padding);
  color: var(--text-color);
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  text-align: center;
  transition: all 0.3s ease;
}

```

![image-20251226031036570](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226031036570.png)

This approach allows for more maintainable responsive layouts, as you can change values in one place rather than throughout your stylesheet. This can significantly reduce repetition in your stylesheets, especially for frequently used, complex values.
**这种方式使得响应式布局更易维护，因为你可以在一个地方更改数值，而不是在整个样式表中更改**。

**这可以显著减少样式表中的重复，尤其是对于频繁使用的复杂数值**。

Custom properties can also reference other custom properties:
自定义属性也可以引用其他自定义属性：

```CSS
:root {
  --primary-color: #3498db;
  --button-bg: var(--primary-color);
}

button {
  background-color: var(--button-bg);
}

```

This allows for creating relationships between different style aspects, making it easier to maintain consistent themes across your site.
**这有助于在不同风格方面之间建立联系，使得在整个网站上保持主题一致变得更容易**。

While custom properties offer many advantages, it's important to be aware of their browser support. They are well-supported in modern browsers, but older browsers may not recognize them. Always have a fallback plan when using cutting-edge features.
虽然custom properties有许多优势，但了解其浏览器支持情况也很重要。它们在现代浏览器中得到了良好支持，但**旧浏览器可能无法识别它们**。**使用尖端功能时，一定要有备选方案**。

In conclusion, CSS custom properties provide a powerful way to create more dynamic, flexible, and maintainable stylesheets. They allow for the creation of themeable designs, simplify responsive layouts, and enable runtime manipulation of styles.
**总之，CSS 自定义属性为创建更动态、更灵活且易于维护的样式表提供了强大的方式**。

**它们允许创建可主题设计，简化响应式布局，并支持样式的运行时作**。

As web development continues to evolve, custom properties are becoming an increasingly important tool in a developer's toolkit, offering new possibilities for creating adaptable and efficient CSS.
**随着网页开发的不断发展，定制属性正成为开发者工具箱中越来越重要的工具，为创建适应性和高效的 CSS 提供了新的可能性**。

### 2、什么是@property 规则？它如何与备份系统合作？

The @property rule is a powerful CSS feature that allows developers to define custom properties with greater control over their behavior, including how they animate and their initial values.
**@property 规则是一个强大的 CSS 功能，允许开发者定义自定义属性，并对其行为（包括动画和初始值）有更高的控制**。

This rule provides a way to enhance the functionality of CSS custom properties and offers more flexibility in their application.
**该规则为增强 CSS 自定义属性custom properties的功能提供了一种方式，并使其应用更具灵活性**。

The basic syntax of the @property rule is as follows:
@property 规则的基本语法如下：

```css
@property --property-name {
  syntax: '<type>';
  inherits: true | false;
  initial-value: <value>;
}
```

The --property-name is the name of the custom property you're defining. Like all custom properties, it must start with two dashes. --property-name can be things like <color>, <length>, <number>, <percentage>, or more complex types.
**①--property-name 是你定义的自定义属性的名称。**像所有自定义属性一样，它必须以两个破折号开头。--property-name 可以是 <color>、<length>、<number>、<percentage>，或者更复杂的类型。

syntax defines the type of the property.
**②syntax语法定义了属性的类型。**

inherits specifies whether the property should inherit its value from its parent element.
**③inherits继承 指定该属性是否应继承其父元素的价值**。

initial-value sets the default value of the property.
**④initial-value 设定属性的默认值**。

Here's a practical example of using the @property rule:
这里有一个实际使用 @property 规则的例子：

```CSS
@property --main-color {
  syntax: '<color>';
  inherits: false;
  initial-value: #3498db;
}

.button {
  background-color: var(--main-color);
}
```

In this example, we're defining a custom property --main-color as a color value, setting it to not inherit, and giving it an initial value of #3498db.
在这个例子中，

**我们定义了一个自定义属性 ——main-color 作为颜色值**，

**设置为不继承，**

**并赋予其初始值 #3498db**。

One of the key benefits of the @property rule is that it allows for animation of custom properties, which wasn't possible before:
**@property 规则的一个主要好处是它允许对自定义属性进行动画**，这是以前无法实现的：

```CSS
<link rel="stylesheet" href="styles.css">
<div class="gradient-box"></div>

@property --gradient-angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

.gradient-box {
  width: 100px;
  height: 100px;
  background: linear-gradient(var(--gradient-angle), red, blue);
  transition: --gradient-angle 0.5s;
}

.gradient-box:hover {
  --gradient-angle: 90deg;
}
```

![image-20251226032252485](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226032252485.png)

--gradient-angle 是一个 CSS自定义属性

通过 @property 声明了它的类型是 <angle>

浏览器知道如何从一个角度值过渡到另一个角度值

在动画过程中，浏览器会重新计算 linear-gradient() 函数

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226032728474.png" alt="image-20251226032728474" style="zoom: 50%;" />

其实意思是上面一种写法是生成了一种background图片，浏览器没有能实现进行图片缓慢变动的逻辑及功能。 而下面那种我们的transition能够明确的了解他是变换的--gradient-angle这个@property而且这个自定义的属性就是angle角度，浏览器自然知道又0deg到90deg的转换过程，然后其实就是在0.5s内渲染了这张图片，实现了动画化

The code above creates a gradient that smoothly animates when the element is hovered over, something that wasn't achievable with standard custom properties.
**上面的代码创建了一个渐变，当元素悬停在上方时会平滑地动画，这是标准自定义属性无法实现的**。

Now, let's discuss how the @property rule works with fallbacks.
**现在，让我们讨论一下@property 规则如何利用备选方案**。

Fallbacks are crucial in CSS to ensure that styles degrade gracefully in browsers that don't support certain features. With the `@property`, fallbacks work on two levels: for the rule itself and for the use of the custom property.
**在 CSS 中，Fallbacks备份至关重要**，**以确保样式在不支持某些功能的浏览器中优雅地degrade降级退化**。

**对于 `@property`，后备措施在两个层面上起作用：rule itself 规则本身和对the use of the custom property定制属性的使用**。

For browsers that don't support the @property rule, you can provide a fallback by declaring the custom property in the traditional way:
对于不支持 @property 规则的浏览器，**您可以通过传统方式声明自定义属性来提供一个备选**：

```CSS
:root {
  --main-color: #3498db;备选--main-color
}

@property --main-color {<--假如这个--main-color用不了也可以用上面备选
  syntax: '<color>';
  inherits: false;
  initial-value: #3498db;
}

body {
  background-color: var(--main-color);
}
```

In this case, browsers that support @property will use the more strictly defined version, while others will fall back to the standard custom property declaration.
在这种情况下，**支持 @property 的浏览器会使用定义更严格的版本**，**而其他浏览器则会退回到标准的自定义属性声明**。

When using the custom property, you can provide a fallback value using the var() function, just as you would with standard custom properties:
**使用自定义属性时，你可以像使用标准自定义属性一样，使用 var（） 函数提供一个备用值**：

```CSS
.button {
  background-color: var(--main-color, #3498db);/*备选一个#3498db*/
}
```

This ensures that even if the --main-color property is not defined or is invalid, the button will still have a background color.
这确保即使 --main-color 属性未定义或无效，按钮仍会保留背景色。

The @property rule also allows for more complex fallback scenarios. For instance, you can use it to provide type-safe fallbacks:
**@property 规则还允许更复杂的后备方案。例如，你可以用它来提供类型安全的备援**：

```CSS
@property --padding {
  syntax: '<length>';
  inherits: false;
  initial-value: 10px;
}

.box {
  width: 100px;
  height: 100px;
  background-color: darkred;
  color: white;
  padding: var(--padding);
}
```

In this case, if someone tries to set `--padding` to an invalid value, like a color, the browser will fall back to the initial value of `10px`, maintaining type safety.
**在这种情况下，如果有人尝试将 `--padding` 设置为无效值，比如颜色，浏览器会退回到初始值 `10px`，保持类型安全**。

The CSS @property rule is considered widely available across all major modern browser engines (like Chrome, Edge, Opera, Firefox, and Safari) since early-2024. If you want to support earlier browsers you need to provide fallback CSS as explained above.
自 2024 年初以来，CSS @property 规则被广泛应用于所有主流现代浏览器引擎（如 Chrome、Edge、Opera、Firefox 和 Safari）。如果你想支持早期浏览器，就需要提供如上所述的备用 CSS。

![image-20251226035911912](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226035911912.png)

​	**其实就是我已经定义了-- padding这个自定义属性的类型为length，当我后面的.box .box2 .box3 要么直接运用，那么是肯定可以的，如果它需要改变--padding的值从10px改到30px，那么在用var调用是可以的，但是如果是原来定义的10px转换为red颜色，这是类型错误了，这段--padding:red;就验证不通过，然后即使调用var（--padding）它也会调用最原始的initial-value: 10px;**

The CSS @property rule is considered widely available across all major modern browser engines (like Chrome, Edge, Opera, Firefox, and Safari) since early-2024. If you want to support earlier browsers you need to provide fallback CSS as explained above.
自 2024 年初以来，**CSS @property 规则被广泛应用于所有主流现代浏览器引擎（如 Chrome、Edge、Opera、Firefox 和 Safari）。如果你想支持早期浏览器，就需要提供如上所述的备用 CSS**。

In conclusion, the @property rule represents a significant advancement in how we work with custom properties in CSS. It provides more control and enables new possibilities like animation of custom properties. However, it's important to use it judiciously and always provide appropriate fallbacks to ensure a good experience across all browsers. As with any cutting-edge web technology, the key is to enhance the experience for browsers that support it while ensuring basic functionality for those that don't.
**总之，@property 规则代表了我们在 CSS 中处理自定义属性方式上的重大进步。它提供了更多控制，并带来了诸如自定义属性动画等新可能性**。

不过，**重要的是要谨慎使用，并始终提供合适的后备方案，以确保所有浏览器都能获得良好的体验**。

**和任何尖端网络技术一样，关键在于提升支持该功能的浏览器体验，同时确保不支持浏览器的基本功能**。

## 二、实践

### 1、Build a City Skeyline 打造城市天际线

![image-20251226040838418](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226040838418.png)

In CSS, you can target everything with an asterisk. Add a border to everything by using the * selector, and giving it a border of 1px solid black. This is a trick that helps visualize where elements are and their size. You will remove this later.
**在 CSS 中，你可以用星号锁定所有内容**。用 * 选择器给所有东西加边框，并用 1px 的纯黑色边框 。

**这是一个帮助可视化元素位置和大小的技巧。你之后会把它移除**。

```css
*{/*通过这个方法来定位*/
  border:1px solid black;
}
```

You can see the body (it's the inner-most box on your page); the box around it is the html element. Make your body fill the whole viewport by giving it a height of 100vh. Remove the default margin from the body by setting the margin to 0. Finally, set the overflow property to hidden to hide any scroll bars that appear when something extends past the viewport.
你可以看到主体 （它是你页面最内侧的框）;它周围的框是 HTML 元素。让你的主体填满整个视口，给其高度定为 100vh。通过将主体的边缘设为 0 来移除默认的边距 。最后， 将溢出属性设置为隐藏 ，以隐藏当视口延伸时出现的滚动条。

```CSS
body{
  height:100vh;
  margin:0;
  overflow:hidden;
}
```

![image-20251226043003353](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226043003353.png)

```css
.background-buildings {
  display:flex;/*flexbox排列*/
  align-items:flex-end;/*flex-end让默认垂直次方向的下端*/
  justify-content:space-evenly;/*justify-content：表示主方向内容的排列规则space-evenly均匀分布*/
  width: 100%;
  height: 100%;
}
```

但这没用，因为你在 .bb1 中声明的变量不会级联到 .bb2 和 .bb3 的兄弟元素。这就是 CSS 的工作原理。**因此**，**变量通常在 ：root 选择器中声明**。**这是 CSS 中最高级别的选择器**;**把变量放进去会让它们在任何地方都能用**。**把 ：root 选择器加到样式表顶部，把所有变量声明移到那里**。

```CSS
.bb1 {
  width: 10%;
  height: 70%;
  display: flex;
  flex-direction: column;
  align-items: center;
  --building-color1: #aa80ff;
  --building-color2: #66cc99;
  --building-color3: #cc6699;
}
.bb2 {
  width: 10%;
  height: 50%;
  background-color: var(--building-color2, green);/*--building-color2并不会运用，因为你在 .bb1 中声明的变量不会级联到 .bb2 和 .bb3 的兄弟元素*/
}

.bb3 {
  width: 10%;
  height: 55%;
  background-color: var(--building-color3, pink);
}
```

解决方法

```CSS
:root{/*这是 CSS 中最高级别的选择器;把变量放进去会让它们在任何地方都能用*/
  --building-color1: #aa80ff;
  --building-color2: #66cc99;
  --building-color3: #cc6699;
}
/*所有其他代码*/
```



```CSS
  background:linear-gradient(var(--building-color1),var(--window-color1))
}/*嵌套*/
```

```
repeating-linear-gradient/**/可以使得渐变内容重复
```

**repeating-linear-gradient**

You can add multiple gradients to an element by separating them with a comma (,) like this:
**//你可以通过用逗号（，）分隔元素，给元素添加多个渐变，就像这样：**

```CSS
gradient1(
  colors
),
gradient2(
  colors
);
```

```CSS
.fb1c {
  width: 100%;
  height: 80%;
  background: repeating-linear-gradient(
      90deg,
      var(--building-color4),
      var(--building-color4) 10%,
      transparent 10%,
      transparent 15%
    ),
    repeating-linear-gradient(
      var(--building-color4)0%,
      var(--building-color4)10%,
      var(--window-color4)10%,
      var(--window-color4)90%
    )
}
```

![image-20251226214157901](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251226214157901.png)

#### （1）HML

```HTML
<!DOCTYPE html>
<html lang="en">    
  <head>
    <meta charset="UTF-8">
    <title>City Skyline</title>
    <link href="styles.css" rel="stylesheet" />   
  </head>

  <body>
    <div class="background-buildings sky">
      <div></div>
      <div></div>
      <div class="bb1 building-wrap">
        <div class="bb1a bb1-window"></div>
        <div class="bb1b bb1-window"></div>
        <div class="bb1c bb1-window"></div>
        <div class="bb1d"></div>
      </div>
      <div class="bb2">
        <div class="bb2a"></div>
        <div class="bb2b"></div>
      </div>
      <div class="bb3"></div>
      <div></div>
      <div class="bb4 building-wrap">
        <div class="bb4a"></div>
        <div class="bb4b"></div>
        <div class="bb4c window-wrap">
          <div class="bb4-window"></div>
          <div class="bb4-window"></div>
          <div class="bb4-window"></div>
          <div class="bb4-window"></div>
        </div>
      </div>
      <div></div>
      <div></div>
    </div>

    <div class="foreground-buildings">
      <div></div>
      <div></div>
      <div class="fb1 building-wrap">
        <div class="fb1a"></div>
        <div class="fb1b"></div>
        <div class="fb1c"></div>
      </div>
      <div class="fb2">
        <div class="fb2a"></div>
        <div class="fb2b window-wrap">
          <div class="fb2-window"></div>
          <div class="fb2-window"></div>
          <div class="fb2-window"></div>
        </div>
      </div>
      <div></div>
      <div class="fb3 building-wrap">
        <div class="fb3a window-wrap">
          <div class="fb3-window"></div>
          <div class="fb3-window"></div>
          <div class="fb3-window"></div>
        </div>
        <div class="fb3b"></div>
        <div class="fb3a"></div>
        <div class="fb3b"></div>
      </div>
      <div class="fb4">
        <div class="fb4a"></div>
        <div class="fb4b">
          <div class="fb4-window"></div>
          <div class="fb4-window"></div>
          <div class="fb4-window"></div>
          <div class="fb4-window"></div>
          <div class="fb4-window"></div>
          <div class="fb4-window"></div>
        </div>
      </div>
      <div class="fb5"></div>
      <div class="fb6"></div>
      <div></div>
      <div></div>
    </div>
  </body>
</html>
```

#### （2）CSS

```CSS
:root {
  --building-color1: #aa80ff;
  --building-color2: #66cc99;
  --building-color3: #cc6699;
  --building-color4: #538cc6;
  --window-color1: #bb99ff;
  --window-color2: #8cd9b3;
  --window-color3: #d98cb3;
  --window-color4: #8cb3d9;
}

* {
  box-sizing: border-box;
}

body {
  height: 100vh;
  margin: 0;
  overflow: hidden;
}

.background-buildings, .foreground-buildings {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: flex-end;
  justify-content: space-evenly;
  position: absolute;
  top: 0;
}

.building-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.window-wrap {
  display: flex;
  align-items: center;
  justify-content: space-evenly;
}

.sky {
  background: radial-gradient(
      closest-corner circle at 15% 15%,
      #ffcf33,
      #ffcf33 20%,
      #ffff66 21%,
      #bbeeff 100%
    );
}

/* BACKGROUND BUILDINGS - "bb" stands for "background building" */
.bb1 {
  width: 10%;
  height: 70%;
}

.bb1a {
  width: 70%;
}
  
.bb1b {
  width: 80%;
}
  
.bb1c {
  width: 90%;
}

.bb1d {
  width: 100%;
  height: 70%;
  background: linear-gradient(
      var(--building-color1) 50%,
      var(--window-color1)
    );
}

.bb1-window {
  height: 10%;
  background: linear-gradient(
      var(--building-color1),
      var(--window-color1)
    );
}

.bb2 {
  width: 10%;
  height: 50%;
}

.bb2a {
  border-bottom: 5vh solid var(--building-color2);
  border-left: 5vw solid transparent;
  border-right: 5vw solid transparent;
}

.bb2b {
  width: 100%;
  height: 100%;
  background: repeating-linear-gradient(
      var(--building-color2),
      var(--building-color2) 6%,
      var(--window-color2) 6%,
      var(--window-color2) 9%
    );
}

.bb3 {
  width: 10%;
  height: 55%;
  background: repeating-linear-gradient(
      90deg,
      var(--building-color3),
      var(--building-color3),
      var(--window-color3) 15%
    );
}

.bb4 {
  width: 11%;
  height: 58%;
}

.bb4a {
  width: 3%;
  height: 10%;
  background-color: var(--building-color4);
}

.bb4b {
  width: 80%;
  height: 5%;
  background-color: var(--building-color4);
}
  
.bb4c {
  width: 100%;
  height: 85%;
  background-color: var(--building-color4);
}

.bb4-window {
  width: 18%;
  height: 90%;
  background-color: var(--window-color4);
}

/* FOREGROUND BUILDINGS - "fb" stands for "foreground building" */
.fb1 {
  width: 10%;
  height: 60%;
}

.fb1a {
  border-bottom: 7vh solid var(--building-color4);
  border-left: 2vw solid transparent;
  border-right: 2vw solid transparent;
}

.fb1b {
  width: 60%;
  height: 10%;
  background-color: var(--building-color4);
}
  
.fb1c {
  width: 100%;
  height: 80%;
  background: repeating-linear-gradient(
      90deg,
      var(--building-color4),
      var(--building-color4) 10%,
      transparent 10%,
      transparent 15%
    ),
    repeating-linear-gradient(
      var(--building-color4),
      var(--building-color4) 10%,
      var(--window-color4) 10%,
      var(--window-color4) 90%
    );
}

.fb2 {
  width: 10%;
  height: 40%;
}

.fb2a {
  width: 100%;
  border-bottom: 10vh solid var(--building-color3);
  border-left: 1vw solid transparent;
  border-right: 1vw solid transparent;
}

.fb2b {
  width: 100%;
  height: 75%;
  background-color: var(--building-color3);
}

.fb2-window {
  width: 22%;
  height: 100%;
  background-color: var(--window-color3);
}

.fb3 {
  width: 10%;
  height: 35%;
}
  
.fb3a {
  width: 80%;
  height: 15%;
  background-color: var(--building-color1);
}
  
.fb3b {
  width: 100%;
  height: 35%;
  background-color: var(--building-color1);
}

.fb3-window {
  width: 25%;
  height: 80%;
  background-color: var(--window-color1);
}

.fb4 {
  width: 8%;
  height: 45%;
  position: relative;
  left: 10%;
}

.fb4a {
  border-top: 5vh solid transparent;
  border-left: 8vw solid var(--building-color1);
}

.fb4b {
  width: 100%;
  height: 89%;
  background-color: var(--building-color1);
  display: flex;
  flex-wrap: wrap;
}

.fb4-window {
  width: 30%;
  height: 10%;
  border-radius: 50%;
  background-color: var(--window-color1);
  margin: 10%;
}

.fb5 {
  width: 10%;
  height: 33%;
  position: relative;
  right: 10%;
  background: repeating-linear-gradient(
      var(--building-color2),
      var(--building-color2) 5%,
      transparent 5%,
      transparent 10%
    ),
    repeating-linear-gradient(
      90deg,
      var(--building-color2),
      var(--building-color2) 12%,
      var(--window-color2) 12%,
      var(--window-color2) 44%
    );
}

.fb6 {
  width: 9%;
  height: 38%;
  background: repeating-linear-gradient(
      90deg,
      var(--building-color3),
      var(--building-color3) 10%,
      transparent 10%,
      transparent 30%
    ),
    repeating-linear-gradient(
      var(--building-color3),
      var(--building-color3) 10%,
      var(--window-color3) 10%,
      var(--window-color3) 30%
    );
}

@media (max-width: 1000px) {
  :root {
    --building-color1: #000;
    --building-color2: #000;
    --building-color3: #000;
    --building-color4: #000;
    --window-color1: #777;
    --window-color2: #777;
    --window-color3: #777;
    --window-color4: #777;
  }
  .sky {
    background: radial-gradient(
        closest-corner circle at 15% 15%,
        #ccc,
        #ccc 20%,
        #445 21%,
        #223 100%
      );
  }
}
    
```

### 2、Build an Availability Table 构建可用性表

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Availability Table</title>
    <link href="styles.css" rel="stylesheet">
</head>
<body>
    <!-- 图例放在表格外面 -->
    <div id="legend">
        <span>Availability</span>
        <div id="legend-gradient"></div>
    </div>
    
    <table>
        <caption></caption>
        <thead>
            <tr>
                <th></th> <!-- 左上角空白 -->
                <th>Monday</th>   <!-- 星期几 -->
                <th>Tuesday</th>  <!-- 星期几 -->
                <th>Wednesday</th> <!-- 星期几 - 保证至少3列 -->
            </tr>
        </thead>
        <tbody>
            <!-- 第1行 -->
            <tr class="sharp">
                <th class="time">08:00 AM</th>
                <td class="available-2">2</td>
                <td class="available-3">3</td>
                <td class="available-1">1</td> <!-- 额外列 -->
            </tr>
            <!-- 第2行 -->
            <tr class="half">
                <th class="time">09:00 AM</th>
                <td class="available-5">5</td>
                <td class="available-1">1</td>
                <td class="available-4">4</td> <!-- 额外列 -->
            </tr>
            <!-- 第3行 -->
            <tr class="sharp">
                <th class="time">10:00 AM</th>
                <td class="available-2">2</td>
                <td class="available-5">5</td>
                <td class="available-3">3</td> <!-- 额外列 -->
            </tr>
            <!-- 第4行 -->
            <tr class="half">
                <th class="time">11:00 AM</th>
                <td class="available-3">3</td>
                <td class="available-4">4</td>
                <td class="available-0">0</td> <!-- 额外列 -->
            </tr>
            <!-- 第5行 -->
            <tr class="sharp">
                <th class="time">12:00 PM</th>
                <td class="available-1">1</td>
                <td class="available-2">2</td>
                <td class="available-5">5</td> <!-- 额外列 -->
            </tr>
        </tbody>
    </table>
</body>
</html>
```



#### （2）CSS

```CSS
/* :root中定义变量 */
:root {
  /* 6个颜色变量 */
  --color0: #003f5c;
  --color1: #2f4b7c;
  --color2: #665191;
  --color3: #a05195;
  --color4: #d45087;
  --color5: #f95d6a;
  
  /* 边框变量 */
  --solid-border: 2px solid #333;
  --dashed-border: 2px dashed #666;
}

/* 表格基本样式 */
table {
  border-collapse: collapse;
  width: 100%;
  margin-top: 20px;
}

th, td {
  padding: 10px;
  text-align: center;
  border: 1px solid #ccc;
}

/* 时间列样式 */
.time {
  font-weight: bold;
  background-color: #f5f5f5;
}

/* available类样式 */
.available-0 { background-color: var(--color0); color: white; }
.available-1 { background-color: var(--color1); color: white; }
.available-2 { background-color: var(--color2); color: white; }
.available-3 { background-color: var(--color3); color: white; }
.available-4 { background-color: var(--color4); color: white; }
.available-5 { background-color: var(--color5); color: white; }

/* 行边框样式 */
.sharp td {
  border-bottom: var(--solid-border);
}

.half td {
  border-bottom: var(--dashed-border);
}

/* 图例样式 */
#legend {
  margin: 20px 0;
  padding: 10px;
  background-color: #f9f9f9;
  border: 1px solid #ddd;
}

#legend span {
  font-weight: bold;
  display: block;
  margin-bottom: 8px;
}

#legend-gradient {
  display: block;
  width: 100%;
  height: 25px;
  margin-top: 5px;  background-image:linear-gradient(
    to right,
    var(--color0) 0% 16%,
    var(--color1) 16% 33%,
    var(--color2) 33% 50%,
    var(--color3) 50% 66%,
    var(--color4) 66% 83%,
    var(--color5) 83% 100%
  );
  border: 1px solid #000;
}
```

```
body {
  background: linear-gradient(
    to right,
    red 20%,
    orange 20% 40%,
    yellow 40% 60%,
    green 60% 80%,
    blue 80%
  );
}
```

