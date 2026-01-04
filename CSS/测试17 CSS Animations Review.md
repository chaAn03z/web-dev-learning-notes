# 测试17 CSS Animations Review

## 一、Review

### 1、CSS Animation Basics CSS 动画基础

- **Definition**: CSS animations allow you to create dynamic, visually engaging effects on web pages without the need for JavaScript or complex programming. They provide a way to smoothly transition elements between different styles over a specified duration.
  **定义** ：CSS 动画允许你在网页上创建动态且视觉吸引人的效果，无需 JavaScript 或复杂的编程。它们提供了一种在指定时间内平滑过渡不同风格元素的方法。
- **The @keyframes Rule**: This rule defines the stages and styles of the animation. It specifies what styles the element should have at various points during the animation.
  **@keyframes 规则** ：该规则定义动画的阶段和风格。它规定了元素在动画过程中不同阶段应拥有的样式。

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

- **animation Property**: This is the shorthand property used to apply animations.
  **animation 属性** ：这是用来应用动画的简写属性。
- **animation-name**: This specifies the name for the @keyframes rule to use.
  **animation-name**：指定了 @keyframes 规则的名称。
- **animation-duration**: This sets how long the animation should take to complete.
  **animation-duration**：这决定了动画完成所需的时间。
- **animation-timing-function**: This defines how the animation progresses over time (such as ease, linear, ease-in-out).
  **animation-timing-function**：定义动画随时间的进展（如缓进、线性、缓进出）。
- **animation-delay**: This specifies a delay before the animation starts.
  **animation-delay**：这表示动画开始前的延迟。
- **animation-iteration-count**: This sets how many times the animation should repeat.
  **animation-iteration-count**：这用来决定动画应该重复多少次。
- **animation-direction**: This determines whether the animation should play forwards, backwards, or alternate.
  **动画方向 **：决定动画应正向、倒退还是交替播放。
- **animation-fill-mode**: This specifies how the element should be styled before and after the animation.
  **animation-fill-mode**：指定元素在动画前后应如何样式。
- **animation-play-state**: This allows you to pause and resume the animation.
  **animation-play-state**：允许暂停和继续动画。

### 2、Accessibility and the prefers-reduced-motion Media Query 可访问性与偏好减少运动的媒体查询

- **The prefers-reduced-motion Media Query**: One of the primary accessibility concerns with animations is that they can cause discomfort or even physical harm to some users. People with vestibular disorders or motion sensitivity may experience dizziness, nausea, or headaches when exposed to certain types of movement on screen. The prefers-reduced-motion media query allows web developers to detect if the user has requested minimal animations or motion effects at the system level.
  **偏好低动作媒体查询** ：动画的主要可访问性问题之一是它们可能对部分用户造成不适甚至身体伤害。患有前庭疾病或运动敏感的人在接触屏幕上某些类型的运动时，可能会感到头晕、恶心或头痛。 偏好减少运动媒体查询允许网页开发者检测用户在系统层面是否请求了最小动画或运动效果。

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

# 二、Test

### 1、CSS Animations Quiz CSS 动画测验

To pass the quiz, you must correctly answer at least 18 of the 20 questions below.
要通过测验，你必须正确回答以下20个问题中的至少18个。

- 1.

  What is the purpose of the `transform` property in CSS?
  CSS 中变`换`属性的目的是什么？

  To apply a visual effect to text.
  给文字应用视觉效果。

  To modify the position, size, and shape of an element.
  用来修改元素的位置、大小和形状。

  Correct! 正确！

  To change the visibility of an element.
  改变元素的可见性。

  To set the dimensions of an element.
  用来设定元素的尺寸。

- 2.

  How does the CSS `animation-direction` property affect an animation?
  CSS `animation-direction` 属性如何影响动画？

  It sets the duration of the animation.
  它决定了动画的持续时间。

  It defines the speed of the animation.
  它决定了动画的速度。

  It defines how an animation should play.
  它定义了动画应该如何播放。

  Correct! 正确！

  It specifies if an animation should be repeated.
  它规定了是否应该重复某个动画。

- 3.

  Which CSS property makes an animation run 3 times?
  哪个 CSS 属性会让动画运行三次？

  `animation-delay: 3`

  `animation-repeat: 3`

  `animation-iteration-count: 3`

  Correct! 正确！

  `animation-loop: 3`

- 4.

  Which CSS timing function makes an animation run at a consistent speed from start to end?
  哪个 CSS 定时函数能让动画从头到尾以稳定的速度运行？

  `ease`

  `linear`

  Correct! 正确！

  `ease-in-out`

  `ease-in`

- 5.

  What does the `@keyframes` at-rule define in CSS?
  `@keyframes` at-rule 在 CSS 中定义了什么？

  The stages of a CSS animation.
  CSS 动画的各个阶段。

  Correct! 正确！

  The colors of a CSS gradient.
  CSS 渐变的颜色。

  The dimensions of an element.
  元素的尺寸。

  The angles of a CSS rotation.
  CSS 旋转的角度。

- 6.

  What is the purpose of the `translateX()` function in CSS?
  `translateX（）` 函数在 CSS 中的目的是什么？

  It rotates the element. 它会旋转元件。

  It changes the opacity of the element.
  它改变了元素的不透明度。

  It repositions the element horizontally.
  它将元素水平重新定位。

  Correct! 正确！

  It repositions the element vertically.
  它会将元件垂直重新定位。

- 7.

  Which of the following is NOT a potential concern with CSS animations?
  以下哪一项在 CSS 动画中不是潜在的担忧？

  They may cause discomfort or physical harm to certain users.
  它们可能会对某些使用者造成不适或身体伤害。

  They can enhance user experience.
  它们可以提升用户体验。

  Correct! 正确！

  Overuse can lead to poor performance.
  过度使用会导致表现不佳。

  Users may find them distracting.
  用户可能会觉得这些内容分散注意力。

- 8.

  Where is the `@keyframes` at-rule defined?
  `@keyframes` 规则在哪里定义？

  Within a CSS class definition.
  在 CSS 类定义中。

  At the top level, outside of any CSS selectors.
  在顶层，除了任何 CSS 选择器之外。

  Correct! 正确！

  Within the `body` element of an HTML file.
  在 HTML 文件的`正文`元素中。

  Within the `head` element of an HTML file.
  在 HTML 文件的`头`元素中。

- 9.

  Which CSS property allows you to pause and resume an animation?
  哪个 CSS 属性允许暂停和恢复动画？

  `animation-timing-function`

  `animation-delay`

  `animation-play-state`

  Correct! 正确！

  `animation-direction`

- 10.

  What value should be assigned to the `animation-name` property in CSS?
  在 CSS 中，` 动画名称`属性应该赋予什么值？

  The duration of the animation in seconds.
  动画持续时间以秒计。

  The delay before the animation starts in seconds.
  动画开始前的延迟需要几秒钟。

  The name of the animation defined by the `@keyframes`.
  由 `@keyframes` 定义的动画名称。

  Correct! 正确！

  The timing function used for the animation.
  动画中使用的时序功能。

- 11.

  What does this `@keyframe` at-rule do to the animated element?
  这 `@keyframe` 规则对动画元素有什么影响？

  ```css
  @keyframes animation {
    0% {
      transform: translateX(-50px);
    }
    100% {
      transform: translateX(100px);
    }
  }
  ```

  It scales the element to 50% of its initial size and then to 100% of its initial size.
  它会将元素缩放到初始大小的50%，然后再缩放到初始大小的100%。

  It changes the color of the element to blue.
  它会将元素的颜色变为蓝色。

  It moves the element horizontally from -50px to 100px, relative to its starting point.
  它将元素相对于起始点水平移动，从-50px 移动到 100px。

  Correct! 正确！

  It rotates the element 90 degrees clockwise.
  它使元件顺时针旋转90度。

- 12.

  Which CSS property defines how an animation progresses over time?
  哪个 CSS 属性定义了动画随时间的进展？

  `animation-iteration-count`

  `animation-delay`

  `animation-fill-mode`

  `animation-timing-function`

  Correct! 正确！

- 13.

  Which CSS property is used to specify that an animation should take 5 seconds to complete?
  用哪个 CSS 属性来指定动画完成时间为 5 秒？

  

  `animation-delay: 5s; `

  

  `animation-name: 5s; `

  

  `animation-duration: 5s; `

  Correct! 正确！

  

  `animation-timing-function: 5s; `

- 14.

  What does `50%` represent in the following CSS `@keyframe` at-rule?
  `50%` 在以下 CSS` 规则@keyframe` 中代表什么？

  ```css
  @keyframes animation {
    0% {
      transform: translateX(-50px);
    }
    50% {
      transform: translateX(25px);
    }
    100% {
      transform: translateX(100px);
    }
  }
  ```

  The ending point of the animation.
  动画的结尾。

  The speed of the animation.
  动画速度。

  The halfway point of the animation.
  动画的中点。

  Correct! 正确！

  The starting point of the animation.
  动画的起点。

- 15.

  What will happen when the property `transform: translateX(200px);` is applied?
  当应用属性`变换：translateX（200px;）` 时会发生什么？

  The element will move 200px to the right.
  元素会向右移动200像素。

  Correct! 正确！

  The element will move 200px to the bottom.
  元素会向底部移动200像素。

  The element will rotate 200 degrees clockwise.
  元件顺时针旋转200度。

  The element will move 200px to the left.
  元素会向左移动200像素。

- 16.

  How will the animation behave if `animation-iteration-count` is set to `infinite`?
  如果动画迭`代次数`设置为`无限 `，动画会如何表现？

  It will stop after three iterations.
  它会在三次迭代后停止。

  It will repeat indefinitely.
  它会无限期重复。

  Correct! 正确！

  It will pause after the first iteration.
  它会在第一次迭代后暂停。

  It will run once and stop.
  它会运行一次然后停止。

- 17.

  Which `@keyframes` selector specifies the starting point of an animation?
  哪个 `@keyframes` 选择器指定动画的起始点？

  `50%`

  `0%`

  Correct! 正确！

  `25%`

  `100%`

- 18.

  What properties can be specified using the `animation` shorthand CSS property?
  可以使用`动画`简写 CSS 属性来指定哪些属性？

  The name and duration of the animation.
  动画的名称和时长。

  Only the name of the animation.
  只有动画的名字。

  The name, duration, and delay of the animation.
  动画的名称、时长和延迟。

  All animation properties.
  所有动画属性。

  Correct! 正确！

- 19.

  Which CSS property is used to apply an animation defined by an `@keyframes` at-rule?
  用哪个 CSS 属性来应用由 `@keyframes` at-rule 定义的动画？

  `apply`

  `animation`

  Correct! 正确！

  `animation-duration`

  `translate`

- 20.

  Which CSS property allows you to set a time before the animation begins?
  哪个 CSS 属性允许你在动画开始前设置时间？

  `animation-delay`

  Correct! 正确！

  `animation-fill-mode`

  `animation-iteration-count`

  `animation-timing-function`

You have 20 out of 20 questions correct.
你答对了20道题中的20道。