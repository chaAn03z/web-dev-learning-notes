# 测试15 CSS Variables Review

## 一、Review

### 1、CSS Custom Properties (CSS Variables) CSS 自定义属性（CSS 变量）

- **Definition**: CSS custom properties, also known as CSS variables, are entities defined by CSS authors that contain specific values to be reused throughout a document. They are a powerful feature that allows for more efficient, maintainable, and flexible stylesheets. Custom properties are particularly useful in creating themeable designs. You can define a set of properties for different themes:
  **定义** ：CSS 自定义属性，也称为 CSS 变量，是由 CSS 作者定义的实体，包含可在文档中重复使用的具体值。它们是一个强大的功能，使样式表更高效、更易维护且更灵活。自定义属性在创建主题设计方面尤其有用。你可以为不同主题定义一组属性：

```css
:root {
  --bg-color: white;
  --text-color: black;
}

.dark-theme {
  --bg-color: #333;
  --text-color: white;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
}
```

### 2、The @property Rule @property 规则

- **Definition**: The @property rule is a powerful CSS feature that allows developers to define custom properties with greater control over their behavior, including how they animate and their initial values.
  **定义** ：@property 规则是一项强大的 CSS 功能，允许开发者定义自定义属性，并对其行为有更大控制权，包括它们的动画方式和初始值。

```css
@property --property-name {
  syntax: '<type>';
  inherits: true | false;
  initial-value: <value>;
}
```

- **--property-name**: This is the name of the custom property you're defining. Like all custom properties, it must start with two dashes. --property-name can be things like <color>, <length>, <number>, <percentage>, or more complex types.
  **--property-name**：这是你定义的自定义属性名称。像所有自定义属性一样，它必须以两个破折号开头。--property-name 可以是 <color>、<length>、<number>、<percentage>，或者更复杂的类型。
- **syntax**: This defines the type of the property.
  **语法 **：定义属性的类型。
- **inherits**: This specifies whether the property should inherit its value from its parent element.
  **继承：** 这指定了该属性是否应继承其父元素的值。
- **initial-value**: This sets the default value of the property.
  **初始值 **：设定属性的默认值。
- **Gradient Example Using the @property Rule**: This example creates a gradient that smoothly animates when the element is hovered over.
  **使用 @property 规则的渐变示例** ：这个例子创建了一个当元素悬停在上方时平滑动画的渐变。

```html
<div class="gradient-box"></div>
```

```css
@property --gradient-angle {
  syntax: "<angle>";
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

- **Fallbacks**: When using the custom property, you can provide a fallback value using the var() function, just as you would with standard custom properties:
  **备份** ：使用自定义属性时，你可以像使用标准自定义属性一样，使用 var（） 函数提供备份值：

```css
.button {
  background-color: var(--main-color, #3498db);
}
```

## 二、Test

### 1、CSS Variables Quiz CSS 变量测验

**What is the main benefit of using custom properties in combination with `@property`?**
**将自定义属性与 `@property` 结合使用的主要好处是什么？**

**They allow property animation.**
**它们允许属性动画。**


To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  Which of the following is a correct way to declare a CSS custom property?
  以下哪种方式是声明 CSS 自定义属性的正确方式？

  `--my-color: blue;`

  Correct! 正确！

  `define --my-color: blue;`

  `custom-property: blue;`

  `background-color: var(--blue);`

- 2.

  What selector is typically used to define global CSS custom properties?
  定义全局 CSS 自定义属性通常使用什么选择器？

  `:root {}`

  Correct! 正确！

  `* {}`

  `.global {}`

  `body {}`

- 3.

  When using `var()`, why is it recommended to include a fallback value?
  使用 `var（）` 时，为什么建议包含备用值？

  It prevents browser reflow.
  它防止浏览器重流。

  It ensures the variable will animate correctly.
  它确保变量能正确地动画。

  It avoids loading external stylesheets.
  它避免加载外部样式表。

  It guarantees a valid value if the custom property is undefined.
  如果自定义属性未定义，它保证值有效。

  Correct! 正确！

- 4.

  What is the correct syntax to apply a custom property as a background color?
  将自定义属性作为背景色应用的正确语法是什么？

  `background: css(--main-bg);`

  `background: var(--main-bg);`

  Correct! 正确！

  `background: get(--main-bg);`

  `background: --main-bg;`

- 5.

  Which CSS rule allows developers to define custom properties with greater control over their behavior?
  哪条 CSS 规则允许开发者以更大控制的方式定义自定义属性？

  `@keyframes`

  `@property`

  Correct! 正确！

  `@supports`

  `@media`

- 6.

  What does the `inherits` field in an `@property` definition control?
  继`承`场在 `@property` 定义控制中是什么？

  Whether the property can contain functions.
  该属性是否可以包含函数。

  Whether the property will trigger repaints.
  房产是否会触发重新喷漆。

  Whether the property's value is passed to child elements.
  属性的价值是否传递给子元素。

  Correct! 正确！

  Whether the property is used in JavaScript.
  该属性是否在 JavaScript 中使用。

- 7.

  When defining an animated gradient angle using `@property`, which syntax should be used?
  在用 `@property` 定义动画渐变角度时，应该用哪种语法？

  `"<angle>"`

  Correct! 正确！

  `"<string>"`

  `"<number>"`

  `"<color>"`

- 8.

  What distinguishes a CSS custom property from a standard CSS property in terms of how it's defined?
  CSS 自定义属性与标准 CSS 属性在定义方式上有什么区别？

  Standard CSS properties are defined with a single dash, while custom properties use two dashes.
  标准 CSS 属性用单一破折号定义，而自定义属性则用两个破折号。

  Custom properties must start with two dashes (`--`), while standard CSS properties do not.
  自定义属性必须以两个破折号（`--）` 开头，而标准 CSS 属性则不需要。

  Correct! 正确！

  Standard CSS properties are defined using the `@property` rule, while custom properties are not.
  标准 CSS 属性是用 `@property` 规则定义的，而自定义属性则不是。

  Standard CSS properties use `var()` for definition, while custom properties do not.
  标准 CSS 属性使用 `var（）` 来定义，而自定义属性则不使用。

- 9.

  Which of these is a benefit of using CSS custom properties?
  使用 CSS 自定义属性有哪些好处？

  They reduce the need for CSS comments.
  它们减少了对 CSS 注释的需求。

  They automatically optimize images.
  它们会自动优化图像。

  They allow styles to be reused and centrally maintained.
  它们允许样式被重复使用并集中维护。

  Correct! 正确！

  They make JavaScript variables obsolete.
  它们让 JavaScript 变量变得过时。

- 10.

  Which CSS property can change dynamically based on media queries using custom properties?
  哪些 CSS 属性可以根据使用自定义属性的媒体查询动态变化？

  Only `z-index` 只有 `z 指标`

  Only `font-family`
  仅`字体族`

  Any property that accepts a value.
  任何接受某个值的属性。

  Correct! 正确！

  Only `background-color`
  仅`有背景色`

- 11.

  In the context of CSS variables, what is the role of `initial-value` in an `@property` rule?
  在 CSS 变量的语境中，` 初始值`在 `@property` 规则中扮演什么角色？

  It sets the minimum value of the property.
  它设定了房产的最低价值。

  It changes the selector priority.
  它改变了选择器的优先级。

  It assigns a default value for the property if none is set.
  如果没有设置默认值，它会为该属性分配一个默认值。

  Correct! 正确！

  It defines the maximum value for animations.
  它定义了动画的最大值。

- 12.

  In the following CSS, how does the custom property `--bg-color` behave?
  在以下 CSS 中，自定义属性 `--bg-color` 是如何表现的？

  ```css
  :root {
    --bg-color: white;
  }
  
  .dark-theme {
    --bg-color: #333;
  }
  ```

  Applies to all elements by default.
  默认适用于所有元素。

  Overrides the root value globally.
  覆盖全局根值。

  Only applies within `.dark-theme` scope.
  只适用于 `.dark-theme` 范围内。

  Correct! 正确！

  Is inherited automatically by all children.
  所有子女自动继承。

  Incorrect. 不對。

- 13.

  In the following CSS, what happens if a user tries to assign an invalid value to `--padding` (for example, a color instead of a length)?
  在以下 CSS 中，如果用户尝试为 `--填充`分配一个无效值（例如用颜色代替长度）会发生什么？

  ```css
  @property --padding {
    syntax: "<length>";
    initial-value: 0px;
    inherits: false;
  }
  ```

  The browser accepts the value but ignores it during layout.
  浏览器接受该值，但在布局时忽略它。

  The browser throws a runtime error.
  浏览器会抛出运行时错误。

  The browser converts the value to a valid length automatically.
  浏览器会自动将该值转换为有效长度。

  The browser falls back to the property's initial value.
  浏览器会回退到房产的初始价值。

  Correct! 正确！

- 14.

  What is the purpose of the `--gradient-angle` custom property in this example?
  在这个例子中，-`-gradient-angle` 自定义属性的目的是什么？

  ```css
  @property --gradient-angle {
    syntax: "<angle>";
    inherits: false;
    initial-value: 0deg;
  }
  
  .gradient {
    width: 100px;
    height: 100px;
    background: linear-gradient(var(--gradient-angle), red, blue);
    transition: --gradient-angle 0.5s;
  }
  
  .gradient:hover {
    --gradient-angle: 90deg;
  }
  ```

  It controls the direction of the gradient.
  它控制渐变的方向。

  Correct! 正确！

  It specifies the size of the gradient.
  它指定了梯度的大小。

  It sets the color blending mode.
  它设置了颜色混合模式。

  It defines the speed of the gradient transition.
  它定义了梯度转变的速度。

- 15.

  Which scenario best shows the advantage of using custom properties for themes?
  哪种情景最能体现使用自定义属性来做主题的优势？

  Restricting them to one CSS class.
  限制它们只能用一个 CSS 类。

  Changing values via class.
  通过阶级改变价值观。

  Correct! 正确！

  Using them just for font sizes.
  只是为了字体大小。

  Applying them only on `:hover`.
  只在 `：hover` 上应用它们。

- 16.

  Why might developers prefer using `:root` for defining CSS variables?
  为什么开发者更喜欢用 `：root` 来定义 CSS 变量？

  Because `:root` is required for JavaScript.
  因为 JavaScript 需要 `：root`。

  Because `:root` improves page load speed.
  因为 `：root` 能提升页面加载速度。

  Because `:root` disables specificity.
  因为 `：root` 会禁用特异性。

  Because `:root` allows the properties to be globally scoped.
  因为 `：root` 允许属性进行全局范围。

  Correct! 正确！

- 17.

  What would the following CSS do if `--secondary-color` is undefined?
  如果次`要色`未定义，以下 CSS 会做什么？

  ```css
  h1 {
    color: var(--secondary-color, orange);
  }
  ```

  It will ignore the `color` property.
  它会忽略`颜色`属性。

  It will apply `black`.
  它会涂`黑色 `。

  It will apply `orange`.
  它会涂`上橙色 `。

  Correct! 正确！

  It will apply `--secondary-color`.
  它会应用 `——次级颜色 `。

- 18.

  What type of values does `<color>` represent in an `@property` syntax field?
  `<color>` 在 `@property` 语法字段中代表什么类型的值？

  Angles like `90deg`.
  角度像 `90 度 `。

  Color values like `#ff0000` or `red`.
  颜色值比如 `#ff0000` 或`红色 `。

  Correct! 正确！

  Lengths like `10px`.
  长度比如 `10 像素 `。

  Percentages like `50%`.
  比如 `50%。`

- 19.

  What is the main benefit of using custom properties in combination with `@property`?
  将自定义属性与 `@property` 结合使用的主要好处是什么？

  They force static layout.
  它们强制固定布局。

  They reduce the need for classes.
  它们减少了上课的需求。

  They prevent needing fallback values.
  它们避免了需要备用值的必要性。

  They allow property animation.
  它们允许属性动画。

  Correct! 正确！

- 20.

  What does `var(--undefined-property, fallback)` do when the custom property is not defined?
  当定制财产未被定义时，他们 `var(--undefined-property, fallback)` 该怎么办？

  Ignores the entire CSS rule.
  完全无视了整个 CSS 规则。

  Applies the variable name as is.
  直接应用变量名。

  Throws an error and stops applying styles.
  会出错并停止套用样式。

  Applies the fallback value instead.
  而是应用备用值。

  Correct! 正确！

You have 19 out of 20 questions correct.
你20题中有19题答对了。