# 17 Animations 动画

## 一、Animations and Accessibility动画与无障碍

### 1、什么是 CSS 动画，它们是如何工作的？

CSS animations allow you to create dynamic, visually engaging effects on web pages without the need for JavaScript or complex programming. They provide a way to smoothly transition elements between different styles over a specified duration.
**CSS 动画让你无需 JavaScript 或复杂编程，就能在网页上创造动态、视觉吸引人的效果**。

它们提供了一种在指定时间内平滑过渡不同风格元素的方法。

At its core, a CSS animation consists of two main components: the @keyframes rule and the animation property.
**CSS 动画的核心由两个主要组成部分组成：**

**@keyframes 规则rule和**

**animation property动画属性**。

The @keyframes rule defines the stages and styles of the animation. It specifies what styles the element should have at various points during the animation.
**@keyframes 规则定义了动画的阶段和风格**。**它规定了元素在动画过程中不同阶段应拥有的样式**。

Here's an example: 举个例子：

```css
@keyframes slide-in {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(0);
  }
}
```

This @keyframes rule, named slide-in, defines an animation that moves an element from left to right. The percentages represent the progress of the animation, with 0% being the start and 100% being the end.
**这个 @keyframes 规则named slide-in称为滑入 ，定义了将元素从左向右移动的动画。**

**百分比代表动画的进度，0% 代表开始，100% 代表结束。**

The translateX function in your @keyframes animation is controlling the horizontal position of an element as it animates into view.
你 @keyframes **动画中的 translateX 功能是控制元素在动画进入视野时的水平位置**。

To apply this animation to an element, you use the animation property. This example also repeats the animation infinitely so you can see it in action (you will need to enable the interactive editor to see previews):
**要将这个动画应用到元素上，你需要使用 animation 属性**。

这个示例还无限重复动画，方便你看到它的实际作（你需要启用交互式编辑器才能看到预览）：

```CSS
<link rel="stylesheet" href="styles.css">
<div class="sliding-element">Hello, I slide in!</div>

@keyframes slide-in {/*名称slide-in*/
  0% {
    transform: translateX(-100%);左边-100%开始
  }
  100% {
    transform: translateX(0);到0的位置
  }
}

.sliding-element {
  animation: slide-in 2s ease-out infinite;/*调用slide-in 在2s ease-out放松时机功能 infinite无限重复调用*/
}
```

This applies the slide-in animation to the element with a duration of 2 seconds and an ease-out timing function.
该动作将滑入动画应用于元素，持续时间为 2 秒，并带有放松时机功能。

The animation property is actually a shorthand for several individual properties:
**animation property动画属性实际上是对若干独立属性的简写**：

- animation-name which specifies the @keyframes rule to use.
  **animation-name**，指定了要使用的 @keyframes 规则。
- animation-duration which sets how long the animation should take to complete.
  **animation-duration**，决定动画完成所需的时间。
- animation-timing-function which defines how the animation progresses over time - such as ease, linear, ease-in-out.
  **animation-timing-function**，定义动画随时间的进展方式——如缓行 、 线性 、 缓进出 。
- animation-delay which specifies a delay before the animation starts.
  **animation-delay** 指定动画开始前的延迟。
- animation-iteration-count which sets how many times the animation should repeat.
  **animation-iteration-count**，它决定了动画应重复多少次。
- animation-direction which determines whether the animation should play forwards, backwards, or alternate.
- **animation-direction**动画方向决定动画应向前、后向还是交替播放。
- animation-fill-mode which specifies how the element should be styled before and after the animation.
  **animation-fill-mode** 指定元素在动画前后应如何样式。
- animation-play-state which allows you to pause and resume the animation.
  **animation-play-state**，允许你暂停和继续动画。

You can use these properties individually for more precise control:
你可以单独使用这些属性，以获得更精准的控制：

```CSS
.complex-animation {
  animation-name: color-change;
  animation-duration: 3s;/*duration一共3s*/
  animation-timing-function: linear;/*timing-function选择线性*/
  animation-delay: 1s;/*delay1s播出*/
  animation-iteration-count: infinite;/*iteration-count重复infinite无限次*/
  animation-direction: alternate;/*播放方向alternate*/
}

@keyframes color-change {
  0% {
    background-color: red;
  }
  50% {
    background-color: blue;
  }
  100% {
    background-color: green;
  }
}
```

This creates an animation that continuously transitions an element's background color between red, blue, and green.
这会创建一个动画，使元素的背景色在红色、蓝色和绿色之间不断切换。

CSS animations can be triggered by various events, such as hovering over an element:
CSS 动画可以通过各种事件触发，比如悬停在元素上：

```CSS
.button {
  background-color: blue;
  transition: background-color 0.3s;
}

.button:hover {
  background-color: red;
}
```

While this example uses the transition property, which is simpler for basic effects, it demonstrates how CSS can create interactive, animated elements.
**虽然这个例子使用了过渡属性，对基础效果更简单**，**但它展示了 CSS 如何创建交互式的动画元素**。

It's important to note that while CSS animations are powerful, they should be used in moderation. Overuse of animations can lead to poor performance and may be distracting or problematic for users with certain accessibility needs. Always consider providing options to reduce or disable animations for users who prefer less motion.
需要注意的是，虽然 CSS 动画很强大，但应适度使用。

过度使用动画可能导致性能下降，并可能对某些无障碍需求的用户造成分心或问题。

始终考虑为喜欢减少动作的用户提供减少或禁用动画的选项。

CSS animations offer a way to create engaging, interactive web experiences without relying on JavaScript. By understanding the principles of @keyframes and animation properties, you can bring your web designs to life in a performant and accessible manner.
**CSS 动画提供了一种无需依赖 JavaScript 即可创建引人入胜、互动的网页体验的方法**。

**通过理解 @keyframes 和动画属性的原理，你可以以高效且易懂的方式实现你的网页设计**。

### 2、使用动画时有哪些无障碍问题？偏好减少动作能如何帮助？

Animations can greatly enhance the visual appeal and user experience of a website. However, they can also pose significant accessibility challenges for certain users. It's crucial to understand these concerns and implement solutions to ensure your website remains accessible to all users.
**动画可以极大提升网站的视觉吸引力和用户体验。**

**然而，它们也可能对某些用户带来显著的无障碍挑战**。

理解这些问题并实施解决方案以确保网站对所有用户保持可访问性至关重要。

One of the primary accessibility concerns with animations is that they can cause discomfort or even physical harm to some users. People with vestibular disorders or motion sensitivity may experience dizziness, nausea, or headaches when exposed to certain types of movement on screen.
**动画的主要可访问性问题之一是它们可能对部分用户造成不适甚至身体伤害**。

**患有前庭疾病或运动敏感的人在接触某些类型的屏幕动作时可能会感到头晕、恶心或头痛**。

Additionally, animations can be distracting for users with cognitive disabilities or attention disorders. Rapid flashing or strobing effects are particularly problematic. They can trigger seizures in people with photosensitive epilepsy. As a general rule, avoid any content that flashes more than three times per second.
**此外，动画对认知障碍或注意力障碍用户可能造成干扰**。

**快速闪烁或频闪效果尤其严重**。

**它们可能引发光敏感性癫痫患者的癫痫发作**。

**一般规则是避免任何每秒闪烁超过三次的内容**。

Another issue is that animations can make it difficult for some users to focus on or read content. This is especially true for users with low vision or reading difficulties who may struggle to track moving text or shifting layouts.
**另一个问题是动画会让部分用户难以集中注意力或阅读内容**。

**这对视力低下或阅读困难的用户尤其明显，他们可能难以追踪移动的文字或不断变化的布局**。

To address these concerns, CSS provides the prefers-reduced-motion media query. This feature allows web developers to detect if the user has requested minimal animations or motion effects at the system level.
**为解决这些问题，CSS 提供了 “prefers-reduced-motion偏好减少运动 ”媒体查询**。

**该功能使网页开发者能够检测用户在系统层面是否请求了最小动画或运动效果**。

Here's how you can use prefers-reduced-motion:
以下是如何使用偏好减少运动的方法：

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

This CSS code snippet effectively disables most animations and transitions for users who have indicated a preference for reduced motion. Let's break it down:
**这个 CSS 代码片段实际上禁用了大多数动画和转场，供那些表示偏好减少动作的用户使用。让我们来详细分析一下**：

The `@media` query rule checks if the user prefers reduced motion. If true, it applies the enclosed styles.
**`@media` 查询规则检查用户是否偏好减少运动**。

**如果为真，则应用内含样式**。

Inside the media query, we're targeting all elements (*) and overriding animation and transition properties.
在媒体查询中，我们针对所有元素（※）并覆盖动画和过渡属性。

We set animation-duration and transition-duration to an extremely small value (0.01ms). This essentially turns off the animations while still allowing them to complete, which can be important for certain functionality.
我们把 animation-duration 和 transition-duration **设置为极小的值（0.01ms）**。**这实际上关闭了动画，但仍允许它们完成，这对某些功能很重要**。

animation-iteration-count: 1 ensures that any looping animations only play once.
**animation-iteration-count： 1 确保任何循环动画只播放一次**。

scroll-behavior: auto disables smooth scrolling effects.
**scroll-behavior: auto滚动行为：自动禁用平滑滚动效果**。

The !important declaration is used to ensure these rules take precedence over other animation styles.
**!important的声明用于确保这些规则优先于其他动画风格**。

It's important to note that while this method effectively reduces motion, it's a blanket approach. For more precise control, you might want to define specific reduced-motion alternatives for your animations.
**需要注意的是，虽然这种方法有效减少了运动，但它是一种通用的方法。**

**为了更精准的控制，你可能需要为动画定义具体的减速动作替代方案**。

Here's an example of a more targeted approach:
这里有一个更有针对性的做法示例：

```css
.animated-element {
  transition: transform 0.3s ease-in-out;
}

@media (prefers-reduced-motion: reduce) {
  .animated-element {
    transition: none;
  }
}
```

In this case, we're only disabling the transition for a specific element when reduced motion is preferred. This allows you to provide alternative, less motion-intensive experiences for users who need them.
**在这种情况下，我们只在偏好减少运动时禁用特定元素的过渡** 。

**这让你能够为需要用户提供更少运动的替代体验**。

Remember, the goal is not to completely remove all motion from your site, but to provide options that allow all users to comfortably interact with your content. Some motion can still be beneficial for usability and feedback, even for users who prefer reduced motion.
**请记住，目标不是完全移除网站中的所有动态，而是提供选项，让所有用户都能舒适地与你的内容互动**。**即使对喜欢减少动态的用户，部分动态仍然有助于可用性和反馈**。

When implementing animations, consider using them thoughtfully rather than just for decoration. Avoid large, unexpected movements and provide controls to pause, stop, or hide animations when possible. Importantly, use the prefers-reduced-motion query to offer a low-motion alternative, ensuring your content remains accessible and comfortable for all users, including those sensitive to motion.
**在实现动画时，考虑考虑深思熟虑地使用，而不仅仅是装饰**。

**避免大幅且突如其来的移动，并在可能的情况下提供暂停、停止或隐藏动画的控制**。

**重要的是，使用 “偏好减少动作 ”查询，提供低动态的替代方案，确保内容对所有用户（包括对运动敏感者）都能轻松访问和舒适**。

By being mindful of these accessibility concerns and utilizing tools like prefers-reduced-motion, you can create engaging, animated experiences that are inclusive and accessible to all users.
**通过关注这些无障碍问题并利用像偏好减少动作（prefers-reduced-motion） 这样的工具，你可以创造出包容且所有用户都能轻松接触的有趣动画体验**。

## 二、实践

### 1、Ferris Wheel制作动画摩天轮

![image-20251230081222615](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251230081222615.png)

The transform-origin property is used to set the point around which a CSS transformation is applied. For example, when you apply a rotate transformation (as you'll do later in this project), the transform-origin determines around which point the element is rotated.
**变换-原点transform-origin性质用于设定 CSS 变换应用的点**。

**例如，当你应用旋转变换（正如本项目后面会做的那样）， 变换原点决定了元素旋转的中心点**。

Set the .cabin to have a transform-origin property of 50% 0%. This will set the origin point to be offset 50% from the left and 0% from the top, placing it in the middle of the top edge of the element.
将 .cabin 设置为变换起点属性为 50% 0%。 这样原点就偏离左边 50%， 偏离顶部 0%， 位于元素上缘的中间。

```
first-of-type
nth-of-type(#)
```

You now need to define how your animation should start. To do this, create a 0% rule within your @keyframes wheel rule. The properties you set in this nested selector will apply at the beginning of your animation.
你现在需要定义动画应该如何开始。为此，在 @keyframes 轮规则中创建一个 0% 规则。你在这个嵌套选择器中设置的属性会在动画开始时应用。

As an example, this would be a 12% rule:
举个例子，这是一条 12% 的规则：

Example Code  示例代码

```css
@keyframes freecodecamp {
  12% {
    color: green;
  }
}
```

#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Ferris Wheel</title>
    <link rel="stylesheet" href="./styles.css">
  </head>
  <body>
    <div class="wheel">
      <span class="line"></span>
      <span class="line"></span>
      <span class="line"></span>
      <span class="line"></span>
      <span class="line"></span>
      <span class="line"></span>

      <div class="cabin"></div>
      <div class="cabin"></div>
      <div class="cabin"></div>
      <div class="cabin"></div>
      <div class="cabin"></div>
      <div class="cabin"></div>
    </div>
  </body>
</html>
```



#### （2）CSS

```CSS
.wheel {
  border: 2px solid black;
  border-radius: 50%;
  margin-left: 50px;
  position: absolute;
  height: 55vw;
  width: 55vw;
  max-width: 500px;
  max-height: 500px;
  animation-name: wheel;
  animation-duration: 10s;
  animation-iteration-count: infinite;
  animation-timing-function: linear;
}

.line {
  background-color: black;
  width: 50%;
  height: 2px;
  position: absolute;
  top: 50%;
  left: 50%;
  transform-origin: 0% 0%;
}

.line:nth-of-type(2) {
  transform: rotate(60deg);
}
.line:nth-of-type(3) {
  transform: rotate(120deg);
}
.line:nth-of-type(4) {
  transform: rotate(180deg);
}
.line:nth-of-type(5) {
  transform: rotate(240deg);
}
.line:nth-of-type(6) {
  transform: rotate(300deg);
}

.cabin {
  background-color: red;
  width: 20%;
  height: 20%;
  position: absolute;
  border: 2px solid;
  transform-origin: 50% 0%;
  animation: cabins 10s ease-in-out infinite;
}

.cabin:nth-of-type(1) {
  right: -8.5%;
  top: 50%;
}
.cabin:nth-of-type(2) {
  right: 17%;
  top: 93.5%;
}
.cabin:nth-of-type(3) {
  right: 67%;
  top: 93.5%;
}
.cabin:nth-of-type(4) {
  left: -8.5%;
  top: 50%;
}
.cabin:nth-of-type(5) {
  left: 17%;
  top: 7%;
}
.cabin:nth-of-type(6) {
  right: 17%;
  top: 7%;
}

@keyframes wheel {
   0% {
     transform: rotate(0deg);
   }
   100% {
     transform: rotate(360deg);
   }
}

@keyframes cabins {
  0% {
    transform: rotate(0deg);
  }
  25% {
    background-color: yellow;
  }
  50% {
    background-color: purple;
  }
  75%{
    background-color:yellow;
  }
  100% {
    transform: rotate(-360deg);
  }
}
```

### 2、Build a Moon Orbit 构建月球轨道

![image-20251231060448578](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251231060448578.png)

### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Moon Orbit</title>
    <link href="styles.css" rel="stylesheet">
</head>

<body>
    <div class="space">
        <div class="earth"></div>
        <div class="orbit"><div class="moon"></div>
    </div></div>
        
</body>

</html>
```



### （2）CSS

```CSS
body{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;

}
.space{
  width:200px;
  height:200px;
  position:relative;
  background-color:#303060;
  transform: translate(-50%, -50%);
}
.earth{
  height:100px;
  width:100px;
  position:absolute;
  top:50%;
  left:50%;
  background-color:#ffaf60;
  transform: translate(-50%, -50%);
  border-radius:50%;
}
.orbit{
  width:200px;
  height:200px;
  position:absolute;
  transform: translate(-50%, -50%);
  animation:orbit 5s linear infinite;
}
.moon{
  width:30px;
  height:30px;
  position:absolute;
  background-color:#cfcfcf;
  top:0;
  left:50%;
  transform:translate(-50%);
  border-radius:50%;
}

@keyframes orbit{
  0%{
    transform:rotate(0deg) translate(-50%, -50%);
  }
  100%{
    transform:rotate(360deg) translate(-50%,-50%);
  }
}
```

### 3、Build a Flappy Penguin飞翼企3鹅

![image-20251231060510810](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251231060510810.png)

Remove both the horizontal and vertical scrollbars, using only one property.移除横向和纵向滚动条，只使用一个属性。

```CSS
overflow:hidden;
/* 等价于分别设置 */
.element {
  overflow-x: hidden;  /* 隐藏横向滚动条 */
  overflow-y: hidden;  /* 隐藏纵向滚动条 */
}
```

To make the mountain look more like a mountain, you can use the skew transform function, which takes two arguments. The first being an angle to shear the x-axis by, and the second being an angle to shear the y-axis by.
**为了让山看起来更像一座山，可以使用skew斜变换函数，它需要两个参数。第一个是剪切 x 轴的角度，第二个是剪切 y 轴的角度。**

Use the transform property to skew the mountain by 0deg in the x-axis and 44deg in the y-axis.
利用变换特性，将山体在横轴上倾斜 0 度 ，在纵轴上倾斜 44 度 

```CSS
transform:skew(0deg,44deg);
```

```CSS
border-radius: 70% 70% 65% 65%; 可以设置左上，右上，右下，左下的radius
```

Increase the pseudo-element's transparency by 30%.
将伪元素的透明度提高 30%。

```CSS

.penguin-body::before {
  content: "";
  position: absolute;
  width: 50%;
  height: 45%;
  background-color: gray;
  top: 10%;
  left: 25%;
  border-radius: 0% 0% 100% 100%;
  opacity:70%;opacity
}
```

```CSS
<div class="face left"></div>
.face.left {/*双类选择器，选择同时拥有的*//*而.face,.left这会选择所有 .face 元素和所有 .left 元素*/
  left: 5%;
}
```

Within the .arm.left selector, alter the origin of the transform function to be the top left corner of its parent.
在 .arm.left 选择器中，将变换函数的原点改为其父函数的左上角。

```CSS
transform-origin:0% 0%;
transform-origin:top left；
transform: rotate(130deg) scaleX(-1);scaleX(-1)

```

Target the .penguin element when it is active, and increase its size by 50% in both dimensions.
当 .penguin 元素处于激活状态时，将其大小两个维度都增加 50%。

```CSS
.penguin:active{
  transform:scale(1.5);
    cursor:not-allowed;/*看起来好像可以拖动它。这不是真的。*/
}
```



#### （1）HTML

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="./styles.css" />
    <title>Penguin</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  </head>

  <body>
    <div class="left-mountain"></div>
    <div class="back-mountain"></div>
    <div class="sun"></div>
    <div class="penguin">
      <div class="penguin-head">
        <div class="face left"></div>
        <div class="face right"></div>
        <div class="chin"></div>
        <div class="eye left">
          <div class="eye-lid"></div>
        </div>
        <div class="eye right">
          <div class="eye-lid"></div>
        </div>
        <div class="blush left"></div>
        <div class="blush right"></div>
        <div class="beak top"></div>
        <div class="beak bottom"></div>
      </div>
      <div class="shirt">
        <div>💜</div>
        <p>I CSS</p>
      </div> 
      <div class="penguin-body">
        <div class="arm left"></div>
        <div class="arm right"></div>
        <div class="foot left"></div>
        <div class="foot right"></div>
      </div>
    </div>

    <div class="ground"></div>
  </body>
</html>
```



#### （2）CSS

```CSS
:root {
  --penguin-face: white;
  --penguin-picorna: orange;
  --penguin-skin: gray;
}

body {
  background: linear-gradient(45deg, rgb(118, 201, 255), rgb(247, 255, 222));
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.left-mountain {
  width: 300px;
  height: 300px;
  background: linear-gradient(rgb(203, 241, 228), rgb(80, 183, 255));
  position: absolute;
  transform: skew(0deg, 44deg);
  z-index: 2;
  margin-top: 100px;
}

.back-mountain {
  width: 300px;
  height: 300px;
  background: linear-gradient(rgb(203, 241, 228), rgb(47, 170, 255));
  position: absolute;
  z-index: 1;
  transform: rotate(45deg);
  left: 110px;
  top: 225px;
}

.sun {
  width: 200px;
  height: 200px;
  background-color: yellow;
  position: absolute;
  border-radius: 50%;
  top: -75px;
  right: -75px;
}

.penguin {
  width: 300px;
  height: 300px;
  margin: auto;
  margin-top: 75px;
  z-index: 4;
  position: relative;
  transition: transform 1s ease-in-out 0ms;
}

.penguin * {
  position: absolute;
}

.penguin:active {
  transform: scale(1.5);
  cursor: not-allowed;
}

.penguin-head {
  width: 50%;
  height: 45%;
  background: linear-gradient(
    45deg,
    var(--penguin-skin),
    rgb(239, 240, 228)
  );
  border-radius: 70% 70% 65% 65%;
  top: 10%;
  left: 25%;
  z-index: 1;
}

.face {
  width: 60%;
  height: 70%;
  background-color: var(--penguin-face);
  border-radius: 70% 70% 60% 60%;
  top: 15%;
}

.face.left {
  left: 5%;
}

.face.right {
  right: 5%;
}

.chin {
  width: 90%;
  height: 70%;
  background-color: var(--penguin-face);
  top: 25%;
  left: 5%;
  border-radius: 70% 70% 100% 100%;
}

.eye {
  width: 15%;
  height: 17%;
  background-color: black;
  top: 45%;
  border-radius: 50%;
}

.eye.left {
  left: 25%;
}

.eye.right {
  right: 25%;
}

.eye-lid {
  width: 150%;
  height: 100%;
  background-color: var(--penguin-face);
  top: 25%;
  left: -23%;
  border-radius: 50%;
}

.blush {
  width: 15%;
  height: 10%;
  background-color: pink;
  top: 65%;
  border-radius: 50%;
}

.blush.left {
  left: 15%;
}

.blush.right {
  right: 15%;
}

.beak {
  height: 10%;
  background-color: var(--penguin-picorna);
  border-radius: 50%;
}

.beak.top {
  width: 20%;
  top: 60%;
  left: 40%;
}

.beak.bottom {
  width: 16%;
  top: 65%;
  left: 42%;
}

.shirt {
  font: bold 25px Helvetica, sans-serif;
  top: 165px;
  left: 127.5px;
  z-index: 1;
  color: #6a6969;
}

.shirt div {
  font-weight:  initial;
  top: 22.5px;
  left: 12px;
}

.penguin-body {
  width: 53%;
  height: 45%;
  background: linear-gradient(
    45deg,
    rgb(134, 133, 133) 0%,
    rgb(234, 231, 231) 25%,
    white 67%
  );
  border-radius: 80% 80% 100% 100%;
  top: 40%;
  left: 23.5%;
}

.penguin-body::before {
  content: "";
  position: absolute;
  width: 50%;
  height: 45%;
  background-color: var(--penguin-skin);
  top: 10%;
  left: 25%;
  border-radius: 0% 0% 100% 100%;
  opacity: 70%;
}

.arm {
  width: 30%;
  height: 60%;
  background: linear-gradient(
    90deg,
    var(--penguin-skin),
    rgb(209, 210, 199)
  );
  border-radius: 30% 30% 30% 120%;
  z-index: -1;
}

.arm.left {
  top: 35%;
  left: 5%;
  transform-origin: top left; 
  transform: rotate(130deg) scaleX(-1);
  animation: 3s linear infinite wave;
}

.arm.right {
  top: 0%;
  right: -5%;
  transform: rotate(-45deg);
}

@keyframes wave {
  10% {
    transform: rotate(110deg) scaleX(-1);
  }
  20% {
    transform: rotate(130deg) scaleX(-1);
  }
  30% {
    transform: rotate(110deg) scaleX(-1);
  }
  40% {
    transform: rotate(130deg) scaleX(-1);
  }
}

.foot {
  width:  15%;
  height: 30%;
  background-color: var(--penguin-picorna);
  top: 85%;
  border-radius: 50%;
  z-index: -1;
}

.foot.left {
  left: 25%;
  transform: rotate(80deg);
}

.foot.right {
  right: 25%;
  transform: rotate(-80deg);
}

.ground {
  width: 100vw;
  height: 400px;
  background: linear-gradient(90deg, rgb(88, 175, 236), rgb(182, 255, 255));
  z-index: 3;
  position: absolute;
  margin-top: -58px;
  height:calc(100vh - 300px);
}
```

![image-20251231073305221](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251231073305221.png)

### 4、Build a Personal Portfolio 建立个人作品集

#### （1）HTML

```HTML
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>个人作品集 | Personal Portfolio</title>
    <link href="styles.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  </head>
  <body>
    <!-- 导航栏 -->
    <nav id="navbar">
      <div class="nav-container">
        <div class="nav-logo">
          <i class="fas fa-code"></i>
          <span>作品集</span>
        </div>
        <div class="nav-links">
          <a class="tiaomu" href="#welcome-section">首页</a>
          <a href="#A" class="tiaomu">项目A</a>
          <a href="#B" class="tiaomu">项目B</a>
          <a href="#C" class="tiaomu">项目C</a>
          <a href="#D" class="tiaomu">项目D</a>
          <a href="http://" id="profile-link" target="_blank" class="profile-btn">
            <i class="fas fa-external-link-alt"></i> 个人主页
          </a>
        </div>
      </div>
    </nav>

    <!-- 欢迎区域 -->
    <section id="welcome-section">
      <div class="welcome-overlay">
        <div class="welcome-content">
          <h1 class="welcome-title">
            <span class="welcome-hello">Hello, I'm</span>
            <span class="welcome-name">开发者</span>
          </h1>
          <p class="welcome-subtitle">前端开发者 & UI/UX 设计师</p>
          <div class="welcome-social">
            <a href="#"><i class="fab fa-github"></i></a>
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
            <a href="#"><i class="fas fa-envelope"></i></a>
          </div>
          <a href="#project-section" class="welcome-scroll">
            <i class="fas fa-chevron-down"></i>
            <span>查看作品</span>
          </a>
        </div>
      </div>
    </section>

    <!-- 项目区域 -->
    <section id="project-section">
      <div class="project-header">
        <h2 class="section-title">我的项目</h2>
        <p class="section-subtitle">探索我的创意与实现</p>
      </div>

      <div class="projects-grid">
        <!-- 项目A -->
        <div class="project-tile" id="project-A">
          <div class="project-image">
            <div class="image-placeholder">
              <i class="fas fa-project-diagram"></i>
            </div>
            <span class="project-tag">Web应用</span>
          </div>
          <div class="project-content">
            <h3 class="project-title" id="A">AAA项目</h3>
            <p class="project-description">一个开放而沉静的心，尽情地去您那无限广博的文化宇宙中遨游吧。您不仅在继承脉络，更在参与编织它的未来。这是一场无比美妙、永无止境的探险。</p>
            <div class="project-tech">
              <span>HTML5</span>
              <span>CSS3</span>
              <span>JavaScript</span>
            </div>
            <a href="#" class="project-link">
              <i class="fas fa-external-link-alt"></i>
              查看项目
            </a>
          </div>
        </div>

        <!-- 项目B -->
        <div class="project-tile" id="project-B">
          <div class="project-image">
            <div class="image-placeholder">
              <i class="fas fa-book-reader"></i>
            </div>
            <span class="project-tag">阅读应用</span>
          </div>
          <div class="project-content">
            <h3 class="project-title" id="B">BBB项目</h3>
            <p class="project-description">双线阅读系统，让您在阅读中体验双重思维的魅力。结合现代技术与传统阅读方式，创造全新的阅读体验。</p>
            <div class="project-tech">
              <span>React</span>
              <span>Node.js</span>
              <span>MongoDB</span>
            </div>
            <a href="#" class="project-link">
              <i class="fas fa-external-link-alt"></i>
              查看项目
            </a>
          </div>
        </div>

        <!-- 项目C -->
        <div class="project-tile" id="project-C">
          <div class="project-image">
            <div class="image-placeholder">
              <i class="fas fa-brain"></i>
            </div>
            <span class="project-tag">思维工具</span>
          </div>
          <div class="project-content">
            <h3 class="project-title" id="C">CCC项目</h3>
            <p class="project-description">想象您拥有一个无限大的精神博物馆和工作室，这里汇集了各种创意工具和思维框架，帮助您更好地组织和表达思想。</p>
            <div class="project-tech">
              <span>Vue.js</span>
              <span>Python</span>
              <span>D3.js</span>
            </div>
            <a href="#" class="project-link">
              <i class="fas fa-external-link-alt"></i>
              查看项目
            </a>
          </div>
        </div>

        <!-- 项目D -->
        <div class="project-tile" id="project-D">
          <div class="project-image">
            <div class="image-placeholder">
              <i class="fas fa-lightbulb"></i>
            </div>
            <span class="project-tag">创新平台</span>
          </div>
          <div class="project-content">
            <h3 class="project-title" id="D">DDD项目</h3>
            <p class="project-description">立体内化：成一家之言。最终目标不是成为"移动的书架"，而是让知识在您心中生根发芽，长成属于您自己的思想体系。</p>
            <div class="project-tech">
              <span>TypeScript</span>
              <span>Next.js</span>
              <span>GraphQL</span>
            </div>
            <a href="#" class="project-link">
              <i class="fas fa-external-link-alt"></i>
              查看项目
            </a>
          </div>
        </div>
      </div>

      <!-- 联系区域 -->
      <div class="contact-section">
        <h2 class="section-title">保持联系</h2>
        <p class="section-subtitle">有兴趣合作或想了解更多？</p>
        <div class="contact-info">
          <div class="contact-item">
            <i class="fas fa-envelope"></i>
            <h3>电子邮件</h3>
            <p>contact@example.com</p>
          </div>
          <div class="contact-item">
            <i class="fas fa-phone"></i>
            <h3>电话</h3>
            <p>+86 138 0000 0000</p>
          </div>
          <div class="contact-item">
            <i class="fas fa-map-marker-alt"></i>
            <h3>地址</h3>
            <p>中国，上海</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 页脚 -->
    <footer class="footer">
      <div class="footer-content">
        <div class="footer-logo">
          <i class="fas fa-code"></i>
          <span>作品集</span>
        </div>
        <p class="footer-copyright">© 2024 个人作品集. 保留所有权利.</p>
        <div class="footer-social">
          <a href="#"><i class="fab fa-github"></i></a>
          <a href="#"><i class="fab fa-linkedin"></i></a>
          <a href="#"><i class="fab fa-twitter"></i></a>
          <a href="#"><i class="fab fa-codepen"></i></a>
        </div>
      </div>
    </footer>
  </body>
</html>
```



#### （2）CSS

```CSS
/* CSS样式 - styles.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  max-width: 1200px;
  margin: auto;
  font-family: 'Segoe UI', 'Microsoft YaHei', sans-serif;
  line-height: 1.6;
  color: #333;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
}

/* 导航栏样式 */
#navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  z-index: 1000;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 70px;
}

.nav-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.5rem;
  font-weight: bold;
  color: #2c3e50;
}

.nav-logo i {
  color: #3498db;
  font-size: 1.8rem;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 15px;
}

.tiaomu {
  text-decoration: none;
  color: #2c3e50;
  font-weight: 500;
  padding: 8px 16px;
  border-radius: 25px;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.tiaomu:hover {
  background: #3498db;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(52, 152, 219, 0.3);
}

.profile-btn {
  background: linear-gradient(45deg, #3498db, #2ecc71);
  color: white !important;
  padding: 10px 20px;
  border-radius: 25px;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 8px;
}

.profile-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(52, 152, 219, 0.4);
}

/* 欢迎区域样式 */
#welcome-section {
  height: 100vh;
  background: linear-gradient(rgba(44, 62, 80, 0.8), rgba(52, 152, 219, 0.8)),
              url('https://images.unsplash.com/photo-1517077304055-6e89abbf09b0?ixlib=rb-1.2.1&auto=format&fit=crop&w=1920&q=80') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  position: relative;
  overflow: hidden;
}

.welcome-content {
  max-width: 800px;
  padding: 40px;
  z-index: 2;
}

.welcome-title {
  font-size: 4rem;
  margin-bottom: 20px;
  animation: fadeInUp 1s ease;
}

.welcome-hello {
  display: block;
  font-size: 2rem;
  color: #e0e0e0;
  margin-bottom: 10px;
}

.welcome-name {
  display: block;
  font-size: 5rem;
  background: linear-gradient(45deg, #3498db, #2ecc71);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: bold;
}

.welcome-subtitle {
  font-size: 1.5rem;
  margin-bottom: 30px;
  opacity: 0.9;
}

.welcome-social {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 40px;
}

.welcome-social a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  color: white;
  font-size: 1.5rem;
  transition: all 0.3s ease;
}

.welcome-social a:hover {
  background: white;
  color: #3498db;
  transform: translateY(-5px);
}

.welcome-scroll {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: white;
  text-decoration: none;
  font-size: 1.2rem;
  padding: 15px 30px;
  border: 2px solid white;
  border-radius: 50px;
  transition: all 0.3s ease;
}

.welcome-scroll:hover {
  background: white;
  color: #2c3e50;
  transform: translateY(-5px);
}

/* 项目区域样式 */
#project-section {
  padding: 100px 20px;
  background: white;
  border-radius: 30px 30px 0 0;
  margin-top: -50px;
  position: relative;
  z-index: 1;
}

.section-title {
  text-align: center;
  font-size: 3rem;
  color: #2c3e50;
  margin-bottom: 20px;
  position: relative;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 4px;
  background: linear-gradient(45deg, #3498db, #2ecc71);
  border-radius: 2px;
}

.section-subtitle {
  text-align: center;
  color: #7f8c8d;
  font-size: 1.2rem;
  margin-bottom: 60px;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 40px;
  margin-bottom: 80px;
}

.project-tile {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid #e0e0e0;
}

.project-tile:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.project-image {
  height: 200px;
  background: linear-gradient(45deg, #3498db, #2ecc71);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-placeholder {
  width: 100px;
  height: 100px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-placeholder i {
  font-size: 3rem;
  color: white;
}

.project-tag {
  position: absolute;
  top: 20px;
  right: 20px;
  background: white;
  color: #3498db;
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
}

.project-content {
  padding: 30px;
}

.project-title {
  font-size: 1.8rem;
  color: #2c3e50;
  margin-bottom: 15px;
}

.project-description {
  color: #666;
  margin-bottom: 20px;
  line-height: 1.8;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 25px;
}

.project-tech span {
  background: #f8f9fa;
  color: #3498db;
  padding: 5px 15px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
  border: 1px solid #e0e0e0;
}

.project-link {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: #3498db;
  text-decoration: none;
  font-weight: 600;
  padding: 10px 20px;
  border: 2px solid #3498db;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.project-link:hover {
  background: #3498db;
  color: white;
  transform: translateX(5px);
}

/* 联系区域样式 */
.contact-section {
  text-align: center;
  padding: 80px 20px;
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border-radius: 30px;
  margin-bottom: 40px;
}

.contact-info {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  margin-top: 60px;
}

.contact-item {
  background: white;
  padding: 40px 30px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.contact-item:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.12);
}

.contact-item i {
  font-size: 3rem;
  color: #3498db;
  margin-bottom: 20px;
}

.contact-item h3 {
  color: #2c3e50;
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.contact-item p {
  color: #7f8c8d;
}

/* 页脚样式 */
.footer {
  background: #2c3e50;
  color: white;
  padding: 60px 20px;
  border-radius: 30px 30px 0 0;
}

.footer-content {
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
}

.footer-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  font-size: 2rem;
  font-weight: bold;
  margin-bottom: 20px;
}

.footer-copyright {
  color: #bdc3c7;
  margin-bottom: 30px;
}

.footer-social {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.footer-social a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  color: white;
  font-size: 1.5rem;
  transition: all 0.3s ease;
}

.footer-social a:hover {
  background: white;
  color: #2c3e50;
  transform: translateY(-5px);
}

/* 动画 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式设计 */
@media only screen and (max-width: 768px) {
  .nav-links {
    display: none;
  }
  
  .welcome-title {
    font-size: 2.5rem;
  }
  
  .welcome-name {
    font-size: 3rem;
  }
  
  .section-title {
    font-size: 2.5rem;
  }
  
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .contact-info {
    grid-template-columns: 1fr;
  }
}

@media only screen and (min-width: 768px) {
  * {
    font-size: 1.1rem;
  }
}

/* 平滑滚动 */
html {
  scroll-behavior: smooth;
}

/* 滚动条美化 */
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(45deg, #3498db, #2ecc71);
  border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(45deg, #2980b9, #27ae60);
}
```

![image-20251231075316680](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251231075316680.png)

![image-20251231075509163](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251231075509163.png)