# 3Design

## 一、User Interface Design Fundamentals UI用户界面设计基础

### 1、有哪些常见的设计术语可以帮助你与设计师沟通？ Design Terms

NOTE: Some of the interactive examples might use CSS that you haven't learned yet. Don't worry about trying to understand all of the code. The goal of the examples is to show you previews for these design concepts so you better understand how things work.
注意 ：一些互动示例可能会用到你还没学过的 CSS。别担心试图理解所有代码。这些示例的目的是展示这些设计概念的预览，让你更好地理解工作原理。

As a developer, you may need to work closely with designers. If you understand basic design terminology, you'll have a shared vocabulary and you'll be able to participate in the design process more actively. This can make your workflow more efficient and result in a better user experience.
作为开发者，你可能需要与设计师紧密合作。如果**你理解基本的设计术语 design terminology，你们会有共同的词汇，也能更积极地参与设计过程**。这能提高工作流程效率，带来更好的用户体验。

So let's dive in. We'll start with the term layout. Layout is how the visual elements are arranged on a page or screen to communicate a message. These elements may include text, images, and white space. The layout is like the blueprint of a design. Designers must consider the placement, size, and hierarchy of each element.
那么，让我们深入探讨吧。**我们先从“布局layout”这个术语说起。**布局是**指视觉元素在页面或屏幕上的排列方式，以传达信息**。这些**元素可能包括文字、图片和空白**。**布局就像设计的蓝图**。**设计师必须考虑每个元素的位置、大小和层级**。

![image-20251211123132731](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211123132731.png)

```HTML
<link rel="stylesheet" href="styles.css" />

<header>
  <div class="container">
    <h1>ShopMate</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Shop</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Cart (2)</a></li>
      </ul>
    </nav>
  </div>
</header>

<main>
  <section class="hero">
    <h2>Fall Collection 2025</h2>
    <p>Discover the latest trends</p>
    <a href="#" class="btn">Shop Now</a>
  </section>

  <section class="products container">
    <h3>Featured Products</h3>
    <div class="product-grid">
      <div class="product-card">
        <img src="https://placehold.co/300x200" alt="Product 1" />
        <h4>Product 1</h4>
        <p>$49.99</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <img src="https://placehold.co/300x200" alt="Product 2" />
        <h4>Product 2</h4>
        <p>$59.99</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <img src="https://placehold.co/300x200" alt="Product 3" />
        <h4>Product 3</h4>
        <p>$39.99</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <img src="https://placehold.co/300x200" alt="Product 4" />
        <h4>Product 4</h4>
        <p>$29.99</p>
        <button>Add to Cart</button>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="container">
    <p>&copy; 2025 ShopMate. All rights reserved.</p>
  </div>
</footer>
```



```CSS
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  background: #f9f9f9;
  color: #333;
}

.container{
  width: 90%;
  max-width: 1200px;
  margin: auto;
}

header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header {
  background: #fff;
  border-bottom: 1px solid #ddd;
  padding: 1rem 0;
}

header h1 {
  color: #2c3e50;
}

nav ul {
  list-style: none;
  display: flex;
  gap: 1.5rem;
  justify-content: flex-end;
}

nav a {
  text-decoration: none;
  color: #2c3e50;
  font-weight: 500;
}

.hero {
  background-color: lightgrey;
  text-align: center;
  padding: 4rem 1rem;
  margin-bottom: 2rem;
}

.hero h2 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.hero .btn {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.75rem 1.5rem;
  background: #2c3e50;
  color: white;
  text-decoration: none;
  border-radius: 4px;
}

.products h3 {
  margin-bottom: 1rem;
  font-size: 1.8rem;
  color: #2c3e50;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 2rem;
}

.product-card {
  background: white;
  padding: 1rem;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.product-card img {
  max-width: 100%;
  border-radius: 6px;
  margin-bottom: 1rem;
}

.product-card h4 {
  margin: 0.5rem 0;
}

.product-card button {
  background: #27ae60;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  cursor: pointer;
  border-radius: 4px;
}

.product-card button:hover {
  background: #219150;
}

footer {
  background: #2c3e50;
  color: white;
  text-align: center;
  padding: 1rem 0;
  margin-top: 2rem;
}
```

The term that is closely related to layout is alignment. Alignment is how the elements are placed in relation to one another. Using alignment correctly is helpful for making the design look clean and organized. Designers create visual order by aligning elements along imaginary lines, edges, or a central point.
**与布局密切相关的术语是对齐alignment**。**对齐是指元素之间的相对位置**。**正确使用对齐有助于让设计看起来干净有序**。**设计师通过将元素沿想象中的线条、边缘或中心点排列来创造视觉秩序**。

![image-20251211123032463](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211123032463.png)

```CSS
<link rel="stylesheet" href="styles.css" />

<div class="container">
  <section class="alignment left">
    <h2>Left-Aligned</h2>
    <p>This content is aligned to the left. Left alignment is most common for body text because it follows natural reading flow in left-to-right languages.</p>
  </section>

  <section class="alignment center">
    <h2>Center-Aligned</h2>
    <p>This content is centered. Center alignment is useful for titles, headings, and content that needs to be the focal point.</p>
  </section>

  <section class="alignment right">
    <h2>Right-Aligned</h2>
    <p>This content is aligned to the right. Right alignment can be used for stylistic emphasis or when aligning content against the right edge of a container.</p>
  </section>
</div>

CSS
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  background: #f4f4f4;
  color: #333;
  padding: 2rem;
}

.container {
  max-width: 800px;
  margin: 0 auto;
}

.alignment {
  background: #fff;
  border-left: 4px solid #3498db;
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.alignment:hover {
  transform: scale(1.02);
}

.alignment h2 {
  margin-bottom: 0.5rem;
  color: #3498db;
}

.left {
  text-align: left;
}

.center {
  text-align: center;
}

.right {
  text-align: right;
}
```

Great. Now let's talk about composition. Composition is the art of arranging elements to create a harmonious design. It determines how elements like images, text, and shapes relate to each other and contribute to the design in an artistic way. While layout mostly focuses on the placement of the elements, composition also considers the artistic impact that this placement will have in the overall design.
great。**现在我们来谈谈构图composition**。**构图是将元素排列以创造和谐设计的艺术**。它决定了**图像、文字和形状等元素之间的关系**，并以**艺术的方式促进设计**。**布局主要关注元素的摆放，但构图也考虑这种布局对整体设计的艺术影响**。

Composition is closely related to concepts of balance. Balance is how the visual weight is distributed within a composition. Designers aim to create an equilibrium through symmetrical or asymmetrical arrangements. A balanced design feels harmonious.
Composition与balance平衡的概念密切相关。**平衡Balance是视觉重量在构图中分布的方式**。**设计者通过对称或非对称排列来实现平衡。平衡的设计感觉和谐**。

![image-20251211123324077](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211123324077.png)

```CSS
<link rel="stylesheet" href="styles.css">

<h1>Composition &amp; Balance</h1>

<div class="section symmetrical">
  <div class="box-container">
    <div class="box">A</div>
    <div class="box">B</div>
    <div class="box">A</div>
  </div>
  <div class="description">Symmetrical Balance – Equal weight on both sides.</div>
</div>

<div class="section asymmetrical">
  <div class="box-container">
    <div class="box">A</div>
    <div class="box">C</div>
    <div class="box">B</div>
  </div>
  <div class="description">Asymmetrical Balance – Unequal but still harmonious.</div>
</div>

CSS
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 40px;
  background: #f4f4f4;
}

h1 {
  text-align: center;
  margin-bottom: 40px;
}

.section {
  margin-bottom: 60px;
}

.box-container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}

.box {
  width: 100px;
  height: 100px;
  background: #3498db;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-weight: bold;
  font-size: 18px;
  border-radius: 8px;
}

.asymmetrical .box:nth-child(2) {
  transform: scale(1.5);
  background: #e74c3c;
}

.description {
  text-align: center;
  margin-top: 50px;
  font-style: italic;
  color: #333;
}
```

Hierarchy is another important concept that you should know. Hierarchy establishes the order of importance of the elements in a design. It's about making sure the most important information is noticed first. You can implement a visual hierarchy with size, color, contrast, alignment, white space, and even typography.
**Hierarchy层级是你应该了解的另一个重要概念**。Hierarchy**层级确定了设计中元素的重要性顺序**。**关键是确保最重要的信息首先被注意到**。你可以**实现包含大小、颜色、对比度、对齐、留白，甚至排版的视觉层级**。

![image-20251211123416839](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211123416839.png)

```CSS
<link rel="stylesheet" href="styles.css">

<div class="card">
  <div class="headline">Upgrade to Pro</div>
  <div class="subheadline">Get more features and storage</div>
  <div class="body-text">
    The Pro plan offers advanced tools, priority support, and 10x more storage. Perfect for professionals and teams looking to scale their productivity.
  </div>
  <a href="#" class="call-to-action">Start Free Trial</a>
</div>
CSS
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #fefefe;
  margin: 40px;
  line-height: 1.6;
  color: #333;
}

.card {
  max-width: 600px;
  margin: 0 auto;
  background: #ffffff;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

.headline {
  font-size: 32px;
  color: #2c3e50;
  font-weight: bold;
  margin-bottom: 10px;
}

.subheadline {
  font-size: 20px;
  color: #555;
  margin-bottom: 20px;
}

.body-text {
  font-size: 16px;
  color: #666;
  margin-bottom: 20px;
}

.call-to-action {
  display: inline-block;
  background-color: #3498db;
  color: white;
  text-decoration: none;
  padding: 12px 24px;
  border-radius: 5px;
  font-weight: bold;
  transition: background 0.3s ease;
}

.call-to-action:hover {
  background-color: #2980b9;
}
```

To create clear distinctions between the elements, you can use contrast. Contrast is helpful for guiding user attention to what you want to emphasize. You can do this through variations in color, size, shape, texture, or any other visual characteristic. Strong contrast is also helpful for improving readability.
为了**让元素之间有明显的区别**，可以**使用对比度contrast**。**对比有助于引导用户注意你想强调的内容**。你**可以通过颜色、大小、形状、质地或其他任何视觉特征的变化来实现这一点**。**强烈的对比度也有助于提升可读性**。

![image-20251211123518375](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211123518375.png)

```CSS
<link rel="stylesheet" href="styles.css">

<div class="container">
  <h1>Contrast in Design</h1>
  <p>
    Contrast helps draw attention to important elements. It also makes content easier to read and visually engaging.
  </p>

  <div class="highlight-box">
    This box stands out because of strong color contrast.
  </div>

  <button class="high-contrast-button">Example button</button>

  <p class="low-contrast-text">
    This text is harder to read due to low contrast with the background.
  </p>
</div>
CSS
body {
  font-family: Arial, sans-serif;
  background-color: #f6f6f6;
  margin: 40px;
  color: #333;
}

.container {
  max-width: 700px;
  margin: 0 auto;
  padding: 30px;
  background-color: #ffffff;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

h1 {
  font-size: 36px;
  margin-bottom: 10px;
  color: #111;
}

p {
  font-size: 18px;
  line-height: 1.6;
  margin-bottom: 25px;
}

.highlight-box {
  background-color: #222;
  color: #ffffff;
  padding: 20px;
  border-radius: 8px;
  font-size: 20px;
  font-weight: bold;
  text-align: center;
}

.low-contrast-text {
  color: #999999;
  font-size: 16px;
  margin-top: 30px;
}

.high-contrast-button {
  background-color: #e74c3c;
  color: white;
  border: none;
  padding: 12px 24px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 20px;
  transition: background 0.3s ease;
}

.high-contrast-button:hover {
  background-color: #c0392b;
}

```

Another helpful term is white space. White Space, also known as "negative space", is the empty space in a design. It's the area surrounding the elements. You might be surprised to know that white space is not necessarily white. Actually, it can be space in any color or texture. Its purpose is to improve the readability and enhance the visual hierarchy of a design.
**另一个有用的术语是 white space空白**。**白色空间**，**也称为negative space“负空间”**，**是设计中的空白区域。而是围绕元素的区域。你可能会惊讶地发现，空白空间不一定是白色的**。**实际上，它可以是任何颜色或质地的空间**。**其目的是提升设计的可读性和视觉层次结构**。

```CSS
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f0f0f0;
}

.container {
  max-width: 800px;
  margin: 60px auto;
  background-color: #ffffff;
  padding: 60px;
  border-radius: 10px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

h1 {
  font-size: 36px;
  margin-bottom: 20px;
  color: #2c3e50;
}

p {
  font-size: 18px;
  line-height: 1.8;
  color: #555;
  margin-bottom: 30px;
}

.button {
  display: inline-block;
  padding: 14px 28px;
  background-color: #27ae60;
  color: white;
  font-size: 16px;
  font-weight: bold;
  border: none;
  border-radius: 5px;
  text-decoration: none;
  transition: background 0.3s ease;
}

.button:hover {
  background-color: #219150;
}

.no-whitespace {
  background-color: #ffffff;
  padding: 10px;
  margin: 60px auto;
  width: 800px;
  box-shadow: 0 0 0 1px #ccc;
  font-size: 16px;
  color: #222;
}
```

These are general design concepts that you will find very often, but you may also find design terms that are more closely related to software development.
**这些是你经常会遇到的通用设计概念，但你也可能发现与软件开发更相关的设计术语**。

The user interface, also known as UI, is how humans interact with computers. A user interface includes the visual and interactive elements that users can see on their screens, like icons, images, text, menus, links, and buttons.
**用户界面user interface，也称为界面UI**，**是人类与计算机交互的方式**。**用户界面包含用户在屏幕上可以看到的视觉和交互元素，如图标、图片、文本、菜单、链接和按钮**。

The user experience, also known as UX, is about how users feel when using a product or service. An application with a well-designed user experience is intuitive, easy to use, efficient, accessible, and enjoyable. The user interface plays a key role in making the user experience as easy and enjoyable as possible, so they are very closely related.
**用户体验user experience**，**也称为用户体验UX**，**关乎用户在使用产品或服务时的感受**。**一个设计良好的用户体验的应用直观、易用、高效、易用且令人愉快**。**用户界面在让用户体验尽可能简单愉快方面起着关键作用，因此两者关系密切**。

These are some of the common terms that you should know to communicate with designers. With this knowledge, now you can take a more active role in the design process.
**这些是你与设计师沟通时应了解的一些常用术语**。有了这些知识，你现在可以在设计过程中扮演更积极的角色。

### 2、你如何在设计中创造良好的背景和前景对比？Good Background and Foreground Contrast

First, you may need to familiarize yourself with contrast. Contrast is the difference between two colors - or how easy it is to tell them apart.
首先，**你可能需要熟悉对比度**。**对比是两种颜色之间的区别——或者说区分它们有多容易**。

Colors with a higher contrast will be more visually distinct, whereas colors with a lower contrast will be more visually similar. For example, black and white have a very high contrast ratio. Whereas light blue and light purple have less of a contrast.
**对比度较高的颜色在视觉上会更为明显**，**而对比度较低的颜色则在视觉上更为相似**。**例如，黑白的对比度非常高**。**而浅蓝色和浅紫色的对比度较小**。

![image-20251211124651540](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211124651540.png)

```HTML
<style>
  .example {
    padding: 20px;
    margin-bottom: 20px;
    font-size: 18px;
    font-family: sans-serif;
  }

  .high-contrast {
    background-color: black;
    color: white;
  }

  .low-contrast {
    background-color: #add8e6; 
    color: #dda0dd; 
  }

  .label {
    font-weight: bold;
    margin-bottom: 5px;
  }
</style>

<div class="example high-contrast">
  <div class="label">High Contrast</div>
  This text has high contrast (black background and white text).
</div>

<div class="example low-contrast">
  <div class="label">Low Contrast</div>
  This text has low contrast (light blue background and light purple text).
</div>
```

Of course, in these examples the distinction might be made clearer because of the layout. But what about applying these colors to text? You can have the high contrast black text on a white background. And the low contrast purple text on a blue background.
当然，在这些例子中，**由于布局的不同，区分可能更为清晰**。但如果把这些**颜色应用到文字上呢？你可以在白色背景上放置高对比度的黑字**。还有**低对比度的紫色文字配蓝色背景**。

But how do you determine what is a "good enough" contrast? You can't base it solely on how the text looks to you, as every user will have a different experience. Thankfully, the Web Content Accessibility Guidelines, or WCAG, provide a standard for this.
但你如何判断什么是“足够好”的对比呢？**你不能仅仅根据文本的呈现方式来判断，因为每个用户的体验都不同**。幸运的是，**《网络内容无障碍指南》（WCAG）为此提供了标准**。

Text with a contrast ratio of 4.5:1 is considered the AA standard, which is the bare minimum you should follow to be accessible to most users. Text with a contrast ratio of 7:1 is considered the AAA standard, and ensures the best level of accessibility.
**对比度为 4.5：1 的文本被视为 AA 标准**，**这是大多数用户应遵守的最低标准**，以便大多数用户能够访问。**对比度为 7：1 的文本被视为 AAA 标准，确保了最佳的可访问水平**。

![image-20251211124827643](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211124827643.png)

```HTML
<style>
  .contrast-example {
    padding: 15px;
    margin-bottom: 20px;
    font-size: 18px;
    font-family: sans-serif;
  }

  .aa-contrast {
    background-color: #ffffff; 
    color: #4b4b4b; 
  }

  .aaa-contrast {
    background-color: #ffffff; 
    color: #1a1a1a; 
  }

  .label {
    font-weight: bold;
    margin-bottom: 8px;
    display: block;
  }
</style>

<div class="contrast-example aa-contrast">
  <span class="label">AA Standard (Contrast Ratio ~4.5:1)</span>
  This text meets the minimum accessibility standard for contrast.
</div>

<div class="contrast-example aaa-contrast">
  <span class="label">AAA Standard (Contrast Ratio ~7:1)</span>
  This text meets the highest accessibility standard for contrast.
</div>
```

There are a number of websites that can check the contrast ratio between two colors, but most browsers will allow you to do this directly in the developer tools on your website.
**有许多网站可以检查两种颜色之间的对比度**，但**大多数浏览器允许你直接在网站的开发者工具中进行**。

Let's take a look at a few more examples of contrast ratio to better understand the concept.
**让我们再看看几个对比度的例子，以更好地理解这个概念**。

Here is an example of black text on a white background which has a contrast ratio of 21:1.
这里有一个**白底黑字的例子，对比度为21：1**。

![image-20251211124931333](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211124931333.png)

```HTML
<style>
  .contrast-21 {
    background-color: white;
    color: black;
    padding: 15px;
    font-family: sans-serif;
    font-size: 18px;
    margin-bottom: 20px;
  }

  .label {
    font-weight: bold;
    margin-bottom: 8px;
    display: block;
  }
</style>

<div class="contrast-21">
  <span class="label">Contrast Ratio 21:1</span>
  This is black text on a white background, which has the highest contrast ratio of 21:1.
</div>
```

This example more than meets the AAA standard. Now, let's take a look at purple text on a blue background.
这个例子完全符合 AAA 标准。现在，让我们看看蓝色背景上的紫色文字。

![image-20251211124954263](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211124954263.png)

```HTML
<style>
  .contrast-21 {
    background-color: white;
    color: black;
    padding: 15px;
    font-family: sans-serif;
    font-size: 18px;
    margin-bottom: 20px;
  }

  .label {
    font-weight: bold;
    margin-bottom: 8px;
    display: block;
  }

  .purple-on-blue {
    background-color: #0000cc;
    color: #800080; 
    padding: 15px;
    font-family: sans-serif;
    font-size: 18px;
    margin-bottom: 20px;
  }
</style>

<div class="contrast-21">
  <span class="label">Contrast Ratio 21:1</span>
  This example more than meets the AAA standard with black text on white background.
</div>

<div class="purple-on-blue">
  <span class="label">Purple on Blue (Lower Contrast)</span>
  This doesn't meet the AA standard.
</div>
```

This example has a contrast ratio of 1.48:1 which does not even meet the AA standard.
该示例的对比度为1.48：1，甚至未达到AA标准。

How can you fix this? Well, there are three aspects that impact the contrast ratio.
**你该怎么解决这个问题？其实有三个方面会影响对比度**。

The first is the hue, which represents the general color type, like red, blue, orange. Let's shift to a hue that is further away from blue. In this case, let's use red.
第一种是**色调hue**，代表一般的颜色类型，比如红色、蓝色、橙色。我们换一个远离蓝色的色调。在这种情况下，我们用红色。

![image-20251211125106337](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125106337.png)

Unfortunately, this change only brought the contrast ratio to 1.49:1, which means you need to change the saturation, or the "amount" of color present. Let's increase the amount of red in the text. That brings us much closer to the goal, with a 3.54:1 contrast ratio.
**不幸的是，这个改动只把对比度提升到1.49：1，这意味着你需要调整饱和度saturation，也就是“颜色的量”**。**我们增加文本中的红色。这让我们更接近目标，对比度为3.54：1**。

![image-20251211125216195](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125216195.png)

However, you can potentially get even closer by changing the last value, which is lightness. Lightness represents how much white is present in the color.
不过，你可以通过改变最后一个数值，也就是**明度lightness**，甚至更接近。**明度表示颜色中白色的存在量。**

Let's decrease the lightness of the red. Now there is a much darker red against the light blue background, which brings the contrast ratio to 10.34:1.
**我们把红色的明度降低一点。现在，在浅蓝色背景上出现了更深的红色，使对比度提升到10.34：1。**

![image-20251211125348160](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125348160.png)

You could continue to adjust the colors to find the balance between the visual effect you want and an accessible contrast ratio. But it is important to remember that accessibility should always take precedence.
你可以继续调整颜色，找到视觉效果和可接受的对比度之间的平衡。但重要的是要记住，无障碍应始终优先。

### 3、良好的视觉层级在设计中的重要性是什么？Visual Hierarchy

Visual hierarchy refers to the way you layout and display the content of your page to guide the viewer's attention.
视觉层级指的**是你如何布局和展示页面内容，以引导观众的注意力**。

A strong hierarchy can provide a clear path for the eye to follow, ensuring that the information you convey is consumed in the order that you intended.
强有力的层级结构可以**为观众提供清晰的追踪路径**，**确保你传达的信息按预期顺序被消化**。

Let's consider a basic page layout in which the HTML for the page is semantically correct, but the styling applied does not create a strong visual hierarchy.
**让我们考虑一个基本的页面布局**，**其中页面的 HTML 语义正确**，**但所应用的样式并未形成强烈的视觉层级**。

![image-20251211125657210](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125657210.png)

If the font size isn't distinct, there is no visible indication of the document flow, although things are separated by headings.
**如果字体大小不明显，文档流畅就看不出来，虽然用标题分隔**。

To create a visual hierarchy, you should apply different font sizes to the heading tiers. You could also use something like a "callout box" to highlight a specific section.
**要创建视觉层级，你应该为标题层级应用不同的字体大小**。**你也可以用类似“注解框callout box”之类的工具来突出显示某个特定章节**。

![image-20251211125746984](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125746984.png)

Visual hierarchy can also help **increase your user conversion**. For example, **you can take advantage of the callout box to further draw attention to a Call to Action (CTA) button**.
视觉层级**也能帮助提升用户转化率**。例如，**你可以利用呼喊框callout box进一步吸引人们对行动号召（CTA）按钮的注意。**

![image-20251211125851863](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211125851863.png)

```HTML
<style>
  body {
    font-family: sans-serif;
    padding: 20px;
    background-color: #f4f4f4;
    color: #333;
  }

  h2 {
    font-size: 24px;
    margin-bottom: 10px;
  }

  p {
    font-size: 16px;
    margin-bottom: 15px;
  }

  .callout {
    background-color: #e0f7fa;
    border-left: 5px solid #00acc1;
    padding: 20px;
    margin-top: 20px;
    text-align: center;
  }

  .cta-button {
    display: inline-block;
    background-color: #00acc1;
    color: white;
    padding: 12px 20px;
    font-size: 16px;
    text-decoration: none;
    border-radius: 4px;
    margin-top: 10px;
  }

  .cta-button:hover {
    background-color: #008b9a;
  }
</style>

<h2>Ready to Boost Your Productivity?</h2>
<p>Join thousands of users who are getting more done with our simple and effective tools.</p>

<div class="callout">
  <strong>Don’t wait!</strong> Start your free trial today and see the difference.
  <br>
  <a href="#" class="cta-button">Start Free Trial</a>
</div>
```

Finally, your visual hierarchy can be important for **conveying other components**, like a **navigation** bar or a **footer**.
最后，**你的视觉层级 visual hierarchy对于传达其他组件（如导航栏或页脚）也很重要**。

This makes it easier for your users to find the essential information that they may be looking for.
**这使用户更容易找到他们可能想要的关键信息**。

### 4、设计中的规模是如何运作的？Scale

The "scale" of something refers to its size.
“缩放”指的是它的大小。

When you're looking at scaling in your web design, you're looking at the size relationships between different elements, and how these elements might adapt to different screen sizes.
**当你在网页设计中考虑缩放scaling时，你会关注不同元素之间的尺寸关系，以及这些元素如何适应不同的屏幕尺寸**。

Using the correct scale for your elements plays an important role in visual hierarchy. Larger elements will draw more attention, which can guide your users through the content in the way that you want.
**为你的元素使用正确的比例尺在视觉层级中起着重要作用**。**更大的元素会吸引更多关注，从而引导用户按照你想要的方式浏览内容**。

For example, the visual separation between a heading and a paragraph draws your reader’s attention, but the scale should be appropriate to get an eye-catching text that pulls your reader to that section.
例如，**标题与段落之间的视觉分隔能吸引读者的注意**，**但比例应当合适，以获得吸引读者的文字，吸引读者进入该部分**。

![image-20251211130426008](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211130426008.png)

Scale doesn't apply just to text, though. It's also important for images. And while the scale of a banner image might make sense for a desktop layout, **it might be too large on a mobile layout**.
**不过比例不只适用于文本。这对图像也很重要**。虽然**横幅图片的比例对桌面版面来说可能合理，但在移动端版面上可能太大**。

By scaling an image down to a more appropriate ratio, **you can keep the visual impact while ensuring the information on the site is visible**.
**通过将图片缩小到更合适的比例，你可以保持视觉冲击力，同时确保网站上的信息清晰可见**。

![image-20251211130717889](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211130717889.png)

Scale is also important for interactivity, and the ability to actually use your website. If the text in a navigation bar is not at an appropriate scale, mobile phone users will have a hard time tapping on the links.
**缩放对于interactivity互动性以及实际使用网站的能力也很重要**。**如果导航栏中的文字比例不合适，手机用户会很难点击链接**。

And if you scale it appropriately, you end up with links that are not only easier to read, but easier to click on for your mobile users.
**如果适当调整，链接不仅更易阅读，也更容易点击，方便移动用户使用**。

![image-20251211130831193](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211130831193.png)

There are many ways that scale is important in your designs. We've covered the basics, so you should now have a fundamental understanding of its importance.
scale在设计中有很多方面都很重要。我们已经讲了基础知识，现在你应该对它的重要性有了基本的理解。

### 5、设计中的对齐是如何运作的？Alignment

When you are designing web pages, it is important to create cohesive and visually appealing designs. One way to achieve this is through the use of alignment.
在设计网页时，**创建统一cohesive且visually appealing designs视觉吸引的设计非常重要**。实现这一点的一种方法是**使用对齐alignmen**t。

Alignment is the process of arranging text and images in a way that creates a **visual connection** between elements.
**对齐是指以某种方式arranging text and images排列文本和图像**，**从而在元素之间建立视觉连接的过程**。

It helps to create a sense of order and organization on the page, making it easier for users to navigate and understand the content.
它**有助于在页面上营造秩序和组织感，使用户更容易导航和理解内容**。

There are several types of alignment you can use, but the basic ones are:
你可以使用几种类型的对齐方式，但基本的有：

- left alignment 左翼阵营
- center alignment 中心排列
- right alignment 右向
- justified alignment 正义对齐
- vertical alignment 垂直对齐

Left, right, and center alignments are all subtypes of horizontal alignment, while vertical alignment is used to align elements along a vertical axis.
**左、右、中对齐都是水平对齐的子类型**，**而垂直对齐用于沿垂直轴对齐元素**。

Let's take a closer look at each type of alignment and how you can use them in your designs.
让我们仔细看看每种类型的对齐方式，以及你如何在设计中运用它们。

Left alignment is commonly used with text where each element is aligned to the left margin. Aligning all of the headings and paragraphs on a web page to the left margin makes it easier for the user to read and follow the content.
**左对齐通常用于文本中每个元素对齐到左边距。将网页上的所有标题和段落对齐到左边框，使用户更容易阅读和跟随内容**。

![image-20251211131346102](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211131346102.png)

```CSS
  h1, h2, h3, p {
    text-align: left;
    margin: 10px 0;
  }
  h1, h2, h3, p {
    text-align: right;
    margin: 10px 0;
  }
  h1, h2, h3, p {
    text-align: center;
    margin: 10px 0;
  }
```

The opposite of left alignment is right alignment, where each element is aligned to the right margin. This is often used on websites to display additional content like promotional banners or advertisements.
左对齐的反义词是右对齐，每个元素都对齐到右边界。这通常用于网站展示额外内容，如**促销横幅或广告**。

For example, an ad that is aligned to the right margin makes it stand out from the rest of the content on the page but doesn't distract the user from the main content.
例如，**一个对齐在右边距的广告能使其从页面其他内容中脱颖而出**，**但不会分散用户对主内容的注意力**。

Center alignment is where elements are centered on the page. This is often used for headings, logos, and other important elements that you want to draw attention to.
**中心对齐是指元素置中于页面的中心**。这通常用于标题、标志以及其他你想引起注意的重要元素。

Justified alignment is when text is aligned to both the left and right margins. This is typically used for descriptive passages or articles, and creates a clean and professional look.
**Justified alignment对齐**是指**文本同时对齐在左右边距**。这通常用于描述性段落或文章，营造干净且专业的视觉效果。

![image-20251211131532071](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211131532071.png)

```CSS
  h1 {
    text-align: center;
    margin-bottom: 20px;
  }

  p {
    text-align: justify;
    line-height: 1.7;
    margin-bottom: 20px;
  }
```

The last type of alignment is vertical alignment, which is used to align elements along a vertical axis.
最后一种对齐类型是垂直对齐，用于沿垂直轴对齐元素。

Vertical alignment can be used, for example, for a contact form on a website. Aligning all of the form inputs like the name, email, **and message fields along a vertical axis makes it easier for the user to fill out the form.**
**Vertical alignment垂直对齐可以用在例如网站上的联系表单。将所有表格输入（如姓名、邮件和消息字段）沿纵轴排列，使用户填写表单更方便**。

![image-20251211131631933](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211131631933.png)

```CSS
<style>
  body {
    font-family: Arial, sans-serif;
    padding: 20px;
    background-color: #fff;
    color: #222;
    max-width: 400px;
    margin: 0 auto;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 15px;
  }

  label {
    font-weight: bold;
    margin-bottom: 5px;
  }

  input, textarea {
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    width: 100%;
    box-sizing: border-box;
  }

  button {
    padding: 10px;
    background-color: #007bff;
    border: none;
    border-radius: 4px;
    color: white;
    cursor: pointer;
  }

  button:hover {
    background-color: #0056b3;
  }
</style>

<form>
  <label for="name">Name</label>
  <input type="text" id="name" name="name" placeholder="e.g., Jane Doe">

  <label for="email">Email</label>
  <input type="email" id="email" name="email" placeholder="janedoe@example.com">

  <label for="message">Message</label>
  <textarea id="message" name="message" rows="4" placeholder="Write your message here"></textarea>

  <button type="submit">Submit</button>
</form>
```

By using different types of alignment, you can create a sense of order and organization on the page that makes it easier for users to navigate and understand the content.
通过使用不同类型的对齐方式，你可以在页面上营造出秩序和组织感，使用户更容易导航和理解内容。

### 6、设计中空白空间的重要性是什么？Whitespace

White space refers to any type of space around elements like images, text, and buttons. White space is important in design because it helps to create a balance between the elements on the page.
**空白空间指的是围绕图像、文本和按钮等元素的任何类型的空间**。留白在设计中很重要，因为它有助于在页面上各元素之间创造平衡。

Let's take a look at some examples of how white space can be used effectively in design.
让我们看看一些白色空间如何在设计中被有效利用的例子。

For example, let's consider a call-to-action (CTA) button. CTAs are used to encourage users to take a specific action like signing up for a newsletter or making a purchase.
例如，**我们来考虑一个行动号召call-to-action（CTA）按钮。行动号召（CTA）用于鼓励用户采取特定行动**，**比如订阅新闻通讯或进行购买**。

On the freeCodeCamp homepage, the CTA button is visually separated from other elements. The image below shows this button, with a certain amount of space around it.
在 freeCodeCamp 主页上，**CTA 按钮在视觉上与其他元素分开。下面的图片展示了这个按钮，周围有一定的空隙**。

![Call-to-action button on the freeCodeCamp homepage with yellow background and black text reading: Get started (it's free). The button is centered on its own line with ample white space above and below.](https://cdn.freecodecamp.org/curriculum/lecture-transcripts/what-is-the-importance-of-whitespace-in-design-1.png)

By using white space effectively, we can help to make a CTA button more prominent and encourage users to click on it.
通过有效利用空白，**我们可以帮助让 CTA 按钮更显眼，并鼓励用户点击它**。call-to-action

Now let's take a closer look at the different types of white space.
现在让我们仔细看看不同类型的空白空间。

This first example uses both macro and active white space. **Macro white space** is the space between larger elements like images, text blocks, and buttons.
**第一个例子同时使用宏和主动空白**。

**宏白空间是指图像、文本块和按钮等较大元素之间的空间**。Macro white space

**Active white space** is the space that is intentionally created to help guide the user's eye and draw attention to certain elements on the page.
**主动留白是有意为引导用户视线并吸引对页面某些元素的注意而创造的空间**。Active white space

In contrast to active white space, there is also passive white space. Passive white space is the space that is left over after all the elements on a page have been placed.
**与主动白空间相对，还有被动白空间passive white space**。**被动留白是指页面上所有元素放置后剩下的空白**。

Another type of whitespace would be **micro white space**. This is the space between individual characters in a line of text.
另一种空白是**微空白**。这**指的是文本行中单个字符之间的空格**。

The image below shows the Frequently Asked Questions section on the freeCodeCamp homepage, where this spacing allows you to read each question and answer easily.
下图显示了 freeCodeCamp 主页的常见问题部分，这个间距让你可以轻松阅读每个问题和答案。

![The Frequently Asked Questions section on the freeCodeCamp homepage, with text spaced sufficiently between each letter.](https://cdn.freecodecamp.org/curriculum/lecture-transcripts/what-is-the-importance-of-whitespace-in-design-2.png)

Micro white space is important because it helps to improve readability and legibility, making it easier for users to scan and understand the content.
**Micro white微留白很重要，因为它有助于提高可读性和可读性**，使用户更容易扫描和理解内容。

When designing your web pages, you always want to be mindful of the law of proximity. This law states that elements that are close together are perceived as being related, while elements that are far apart are perceived as being unrelated.
**在设计网页时，你总是要注意接近法则**。该定律指出，相距较近的元素被视为相关，而相距较远的元素则被视为无关。

You can use white space to help group related elements together and help navigate users through the content on your page.
**你可以利用空白空间帮助相关元素组合，帮助用户在页面上浏览内容**。

### 7、在设计中使用图像的最佳实践是什么？ Images

Adding images to your websites is a great way to engage your users and increase the visual appeal of your site. But there are a few things to consider when working with images in your designs.
在**网站上添加图片是吸引用户并提升网站视觉吸引力的好方法**。但**在设计中使用图片时，有几点需要考虑**。

The first thing to consider is creating responsive images. Responsive images are images that scale to fit the size of the screen they are being viewed on. This is important because it ensures that your images look good on all devices, from desktops to mobile phones.
首先要考虑的是**创建响应式图片responsive images**。**responsive images响应式图片**是指**根据观看屏幕大小进行放大的图片**。**这很重要，因为它确保你的图片在所有设备上都表现良好，从桌面到手机**。

![image-20251211132501531](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211132501531.png)

```CSS
  img {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
  }
```

Another thing to consider is the resolution for images. Higher quality images with better resolution have more pixels per inch. Pixels are small squares that make up an image.
另一个需要考虑的是**图像的分辨率**。**质量越高、分辨率越高的图像每英寸像素数越多**。**像素是组成图像的小方块**。

Pixels per inch, or PPI, is the number of pixels in one inch of an image. The higher the PPI, the better the image quality.
**Pixels per inch每英寸像素数（PPI）**是**图像一英寸内的像素数**。**PPI 越高，图像质量越好**。

You want to make sure that your images are high quality and look good on all devices. This means that you should use high resolution images that are optimized for the web.
你**要确保图片质量高，在所有设备上都看起来不错。这意味着你应该使用针对网络优化的高分辨率图片**。

Another thing to consider is the size of your images and how they fit within the spaces in the layout. You want to make sure that your images are the right size and are not too large or too small.
另一个需要考虑的**是图片的大小以及它们在布局空间中的定位**。你需要**确保图片大小合适，且不大也不小**。

Using large images that are meant to fit in smaller spaces in the design can slow down your website and make it harder for users to load your site. You want to make sure that your images are the right size and are optimized for the web.
使用设计中**为了容纳较小空间而设计的大图片，可能会拖慢网站速度，让用户更难加载**。你**需要确保图片大小合适，并且针对网页进行了优化**。

When it comes to image placement, you want to think about balance, hierarchy, and alignment to help ensure your images are optimized for the web.
在图片放置时，你需要**考虑balance, hierarchy, and alignment 平衡、层级和对齐，以确保你的图片为网络优化**。

Balance is the distribution of visual weight in a design. You want to make sure there is a good balance between text and images on the site so it creates a harmonious design.
**Balance平衡是设计中视觉重量的分布**。你要**确保网站上文字和图片之间有良好的平衡**，这样设计才能和谐。harmonious design

![image-20251211132916833](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211132916833.png)

Hierarchy is the order in which elements are viewed on a page. You want to make sure that images that align with important content are placed higher than images that are less important.
**层级是页面上元素被查看的顺序**。你**需要确保与重要内容对齐的图片排在前面**，**而不是那些不那么重要的图片**。

Alignment is the placement of elements in relation to each other. You want to make sure that your images are aligned with the text and other elements on your site so that it creates a cohesive design.
对齐是指元素之间的关系。你需要确保图片与网站的文字及其他元素保持一致，从而打造统一的设计。



The last thing to consider is accessibility for images. You want to make sure that your images are accessible to all users, including those with visual impairments. This means that you should use alt text for your images so that screen readers can read the text to users who are visually impaired.
最后要考虑的是图片的可访问性。你要确保你的图片对所有用户都开放，包括视障人士。这意味着你应该为图片使用替代文本，这样屏幕阅读器就能为视障用户朗读文本。

### 8、什么是渐进式增强？Progressive Enhancement

Progressive enhancement is a design approach that ensures all users, regardless of browser or device, can access the essential content and functionality of an application.
**渐进增强是一种设计方法**，**确保所有用户，无论浏览器或设备如何，都能访问应用的核心内容和功能**。Progressive Enhancement

It focuses on delivering a core experience that works for everyone, while offering extra features and improvements to users with more advanced browsers or better internet connections.
它专注于提供**适合所有人的核心体验**，**同时为拥有更高级浏览器或更好网络连接的用户提供额外功能和改进**。

The progressive enhancement approach lives by these core principles:
渐进式提升方法遵循以下核心原则：

- All core content and basic functionality should be accessible on all browsers
  **所有核心内容和基本功能都应在所有浏览器上访问**
- All advanced layouts should be provided through external CSS stylesheets
  **所有高级布局应通过外部 CSS 样式表提供**
- All advanced functionality should be provided through external JavaScript files
  **所有高级功能应通过外部 JavaScript 文件提供**
- A user's browser preferences should be respected
  **应尊重用户的浏览器偏好**

Using a progressive enhancement approach makes your applications more accessible because all core content and functionality should not be blocked in unsupported environments.
**采用渐进式增强方法可以让你的应用更易访问，因为所有核心内容和功能不应在不支持的环境中被屏蔽**。

In terms of speed, a progressive enhancement approach can also help improve the performance of your applications.
在**速度方面，渐进式增强方法也能帮助提升应用的性能**。

Those users that are working with slower internet connection speeds will still be able to access the content because the browser will download the necessary resources first.
**那些使用较慢网速的用户仍然能够访问内容**，**因为浏览器会先下载必要的资源**。

When it comes to SEO, progressive enhancement can also help improve the visibility of your applications.
**在 SEO 方面，渐进式增强还能提升应用的可见度**。

Search engines will be able to crawl the content of your applications because the core content is available in the initial HTML response.
**搜索引擎能够爬取你应用的内容**，**因为核心内容已在初始 HTML 响应中**。

While some have criticized this approach deeming that it is not always realistic for applications that rely heavily on JavaScript for their functionality, it is still a good practice to follow when building applications.
**虽然有人批评这种做法，认为对于高度依赖 JavaScript 的应用来说并不总是现实，但在构建应用时仍是一个值得遵循的良好做法**。

## 二、User-Centered Design 用户中心设计UCD

### 1、什么是以用户为中心的设计？User-Centered Design

User-centered design is a web development approach that prioritizes the end user, from their needs to their preferences and limitations. The goal of user-centered design is to craft a web page that is intuitive, efficient to use, and pleasing for your users to interact with.
**以用户为中心的设计是一种网页开发方法**，**优先考虑终端用户的需求、偏好和限制**。**以用户为中心设计的目标是打造一个直观、高效且用户互动愉快的网页**。

One of the first aspects of user-centered design is considering your target demographics. For example, if your intended user-base is younger, you might leverage more flashy eye-catching designs that grab their attention immediately. For an older audience, you might focus more on clear and streamlined designs without distractions.
以用户为中心设计的首要环节之一是考虑你的**target demographics目标受众**。**例如，如果你的目标用户群体较年轻，你可以利用更炫目、吸引眼球的设计，立即吸引他们的注意**。**对于年长的观众，你可能会更注重清晰且简洁的设计，避免干扰**。

Another aspect to consider is the goal of your end users. For example, if you're building an e-commerce page for your products, you probably don't want to advertise someone else's products on your page. But if you're building a personal blog, you might include advertisement elements to generate revenue from passive readers.
另一个需要考虑的方面是**the goal of your end users终端用户的目标**。**例如，如果你正在为你的产品构建一个电子商务页面，你可能不想在自己的页面上宣传别人的产品**。**但如果你在建立个人博客，可以加入广告元素，以从被动读者那里获得收入**。

User behavior is an important factor as well. You'll want to leverage an analytics tool, like Google Analytics, to measure how your users engage with your pages. This can reveal areas where users might be getting "stuck" and leaving your page, or opportunities to improve the overall interaction flow.
**用户行为User behavior**也是一个重要因素。你**需要利用分析工具，比如 Google Analytics**，**来衡量用户与你页面的互动情况**。这**可以揭示用户可能“卡住”并离开页面的领域，或者改善整体互动流的机会**。

A key to user-centered design is to actually involve your users. Providing a feedback channel where they can share their experiences and pain points with your site allows you to capture vital information and iterate further to improve. Ultimately, user-centered design means you need to put the user at the forefront of your decision making, whether that's through research or direct feedback.
**以用户为中心设计的关键是真正让用户参与进来**。**提供反馈渠道，让他们分享与网站的经验和痛点，可以让你捕捉关键信息并不断迭代改进**。**归根结底，以用户为中心的设计意味着你需要把用户放在决策的前沿，无论是通过研究还是直接反馈**。

### 2、用户需求、用户调研和测试是什么？

User research is the systematic study of the people who use your product. The goal is to measure user needs, behaviors, and pain points.
**用户研究是对使用你产品的人群进行系统性研究。目标是衡量用户需求、行为和痛点**。

User research comes in many forms. Perhaps one of the most common is the Net Promoter Score, or NPS. The NPS measures how likely your users are to recommend your product to a friend. NPS is measured through a survey offered at key milestones along the user's journey, such as after 7 days, 30 days, and 90 days. NPS is measured on a scale of 0 to 10, with 9 and 10 indicating an active promoter of your site.
用户调研形式多样。其中最常见的之一是**净推荐值Net Promoter Score（NPS）**。**NPS 衡量用户推荐你的产品给朋友的可能性**。**NPS 通过在用户旅程的关键里程碑进行调查，如 7 天、30 天和 90 天后进行**。**NPS 的评分范围为 0 到 10,9 和 10 表示你网站的积极推广者**。

Another research vector is an exit interview. This is a survey you show to your users when they cancel a subscription or delete an account. Data from this survey can give you insight into the factors causing user churn, so you can address them.
另一个研究方向是exit interview退出面谈。**这是用户取消订阅或删除账户时展示的调查**。**调查数据能帮助你洞察导致用户流失的因素，从而加以应对**。

User testing, on the other hand, refers to the practice of capturing data from users as they interface with your application. For example, a video game going through beta testing is a form of user testing. One you might run into as a web developer is A/B testing. A/B testing involves shipping a new feature to a randomly selected subset of your user base. You can then leverage analytics data to determine if the feature is beneficial.
**User testing而用户测试则指的是用户在与你的应用界面时收集数据的做法**。例如，**一款正在进行测试的视频游戏就是一种用户测试**。**作为网页开发者，你可能会遇到 A/B 测试。A/B 测试是指将新功能发布给随机选出的用户群体。然后你可以利用分析数据判断该功能是否有益**。

Finally, user requirements refer to the stories or rubric that your application needs to follow. This can inform the development process. User requirements might be defined by user research, or industry standards. They can even be defined by stakeholder input.
最后，**user requirements用户需求指的是你的应用需要遵循的故事或评分标准**。这可以指导开发流程。**用户需求可能由用户研究或行业标准定义**。**甚至可以通过利益相关者的反馈来定义**。

**These requirements may be functional, meaning they dictate how your application should work**, **or non-functional, meaning they define how your application should behave**. User requirements are not static, either. The information from both user testing and user research can impact the requirements, and they will change as your user base changes.
**这些需求可能是功能性的，也可能是决定应用应如何工作**，**也可以是非功能性的，定义应用应如何行为。用户需求也不是静态的**。**用户测试和用户研究中的信息会影响需求，并且随着用户基数的变化而变化**。

Understanding the difference is essential for collecting the most accurate data so you can deliver the best experience for your end users.
了解这些差异对于收集最准确的数据至关重要，从而为终端用户提供最佳体验。

### 3、设计深色模式功能的最佳实践是什么？Dark Mode

Dark mode is a special feature on web applications where you can change the default light color scheme to a dark color scheme. This helps reduce eye strain and improve readability in low-light conditions. When designing your dark mode features, it is important to understand best practices to ensure that your dark mode feature is effective and user-friendly.
暗黑模式是网页应用中的一个特殊功能，**你可以将默认的浅色方案改为深色**。这有助于减轻眼睛疲劳，提高低光环境下的阅读能力。在设计暗黑模式功能时，了解最佳实践非常重要，以确保暗黑模式功能有效且用户友好。

Enable the interactive editor and click on the Toggle Dark Mode button in the example below to see how dark mode works.
启用交互式编辑器，点击下方示例中的切换暗黑模式按钮，查看暗黑模式的工作原理。

![image-20251211154533484](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211154533484.png)

```
<link rel="stylesheet" href="styles.css">

<button id="theme-toggle">Toggle Dark Mode</button>

<div class="content">
  <p>This is a simple dark mode example.</p>
</div>

<script src="index.js"></script>

CSS
```

body {
  background: #f5f5f5;
  color: #222;
  font-family: sans-serif;
  transition: background 0.3s, color 0.3s;
}

button {
  margin: 1rem;
  padding: 0.5rem 1rem;
  cursor: pointer;
}

body.dark {
  background: #121212;
  color: #e0e0e0;
}

JS

document.getElementById('theme-toggle').addEventListener('click', () => {
  document.body.classList.toggle('dark');
});

The first consideration is the avoidance of saturated colors in dark mode. Saturated colors are colors that are bright and intense. For example, a bright magenta button against a dark gray background can be too intense and cause eye strain. Instead, you should use desaturated colors in dark mode. Desaturated colors are colors that are less intense, have a lower saturation level, and more comfortable to look at in dark mode. To see the previews, you will need to enable the interactive editor.
**首先要考虑的是避免暗模式下的饱和色彩**。**饱和色是指明亮且强烈的颜色**。例如，**一个亮的品红色按钮配在深灰色背景上，可能会过于强烈，导致眼睛疲劳**。**相反，你应该在暗模式下使用去饱和的颜色**。**去饱和色是指强度较低、饱和度较低、在暗模式下更舒适的颜色**。要查看预览，你需要启用交互式编辑器。

![image-20251211154737784](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211154737784.png)

```
<link rel="stylesheet" href="styles.css">

<button id="theme-toggle">Toggle Dark Mode</button>

<div class="content">
  <h1>Color Saturation in Dark Mode</h1>
  <p>Compare the two buttons below. The first uses a saturated color, the second is desaturated for better accessibility in dark mode.</p>

  <div class="buttons">
    <button class="saturated">Saturated Button</button>
    <button class="desaturated">Desaturated Button</button>
  </div>
</div>

<script src="index.js"></script>
CSS

body {
  background-color: #f0f0f0;
  color: #111;
  font-family: sans-serif;
  transition: background 0.3s, color 0.3s;
  padding: 1rem;
}

button {
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  margin-right: 1rem;
  transition: background 0.3s, color 0.3s;
}

.buttons button {
  border: none;
}

.saturated {
  background-color: #ff00ff; 
  color: white;
}

.desaturated {
  background-color: #c472b5; 
  color: white;
}

body.dark {
  background-color: #121212;
  color: #e0e0e0;
}

body.dark .saturated {
  background-color: #ff00ff; 
  color: black;
}

body.dark .desaturated {
  background-color: #925f88; 
  color: white;
}
JS
document.getElementById('theme-toggle').addEventListener('click', () => {
  document.body.classList.toggle('dark');
});
```

Another consideration with dark mode is the use of pure black backgrounds with white text. While this high contrast can be effective, it can also be too harsh on the eyes. Instead, consider using a dark gray background with light gray text for a softer contrast. Text will be easier on the eyes and more comfortable to read in dark mode. To see the previews, you will need to enable the interactive editor.
**暗黑模式的另一个考虑是使用纯黑背景配白文字**。**虽然这种高对比度效果不错，但也可能对眼睛过于刺激**。**相反，建议使用深灰色背景搭配浅灰色文字**，**以获得更柔和的对比度**。文字在暗色模式下更友好，阅读也更舒适。要查看预览，你需要启用交互式编辑器。

![image-20251211154905671](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211154905671.png)

Another consideration is the use of dark mode with the site's brand identity. A brand identity is a set of visual elements that represent a brand, such as the logo, colors, and typography. When implementing dark mode, you should consider how the dark mode feature is consistent with your brand's colors and style. It is fine to have the brand icon and buttons at full saturation, while the surrounding elements are desaturated.
另一个考虑是**网站品牌识别中使用暗黑模式**。**A brand identity品牌识别是一组代表品牌的视觉元素**，**如标志、颜色和字体**。**在实施暗黑模式时，你应考虑深色模式功能是否与品牌的颜色和风格保持一致**。**品牌图标和按钮保持全饱和，而周围元素则保持去饱和是可以的**。

In general, when it comes to design, you always want to be mindful of the user experience and contrast levels. Dark mode is no exception, and by following these best practices, you can create a dark mode feature that is effective and user-friendly.
一般来说，设计时你总是要注意用户体验和对比度。暗黑模式也不例外，遵循这些最佳实践，你可以打造一个高效且用户友好的暗黑模式功能。

### 4、设计面包屑Breadcrumbs的最佳实践是什么？

When it comes to web design, there are many types of navigational aids you can use. Examples include top navigation bars, sidebars, and footers. But if your site is on the more complex side with deeper levels of navigation, you might want to consider using breadcrumbs.
**在网页设计方面，有许多类型的导航辅助工具可以使用**。例如**顶部导航栏、侧边栏和页脚**。但**如果你的网站较复杂，导航更深层次，你可能需要考虑使用breadcrumbs面包屑**。

Breadcrumbs are a navigation aid that shows the user where they are in the site's hierarchy. Here is an example of what breadcrumbs look like for a mock-up electronics website:
**面包屑Breadcrumbs是一种导航辅助工具**，**向用户展示自己在网站层级中的位置**。这里是一个面包屑在模拟电子网站上的示例：

![image-20251211155203009](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211155203009.png)

```css
<link rel="stylesheet" href="styles.css">
<div class="breadcrumbs">
  Home / Electronics / Phones / Smartphone XYZ
</div>
CSS
.breadcrumbs {
  font-size: 0.9rem;
  color: #555;
  margin: 1rem 0;
}
```

In most websites, breadcrumbs are displayed at the top of the page, showing the user the path they took to get to the current page. Starting from the Homepage, the user navigated to the Electronics category, then to the Phones category, and finally to the Smartphone XYZ product. You have probably interacted with breadcrumbs on a website as you were searching for a product or specific piece of information.
**在大多数网站上，面包屑会显示在页面顶部**，**向用户展示他们到达当前页面的路径**。从主页开始，用户会先浏览电子产品类别，然后是手机类别，最后进入智能手机 XYZ 产品。你很可能在寻找某个产品或特定信息时，接触过网站上的线索。

The use of breadcrumbs is helpful because it can help users understand where they are in the site's hierarchy and how to navigate back to the previous pages. This is especially useful when a user has come from a search result or an external link and needs to understand the context of the page they are on.
面包屑的使用很有帮助，因为**它可以帮助用户了解自己在网站层级中的位置**，**以及如何返回之前的页面**。**当用户从搜索结果或外部链接进入，需要理解所处页面的上下文时，这尤其有用**。

When it comes to designing breadcrumbs, there are a few considerations to keep in mind. The first is to decide on what the separator will be. The separator is the character that separates the different levels of the hierarchy. Common separators include the greater than sign (>), right angle quotation marks (») ,and the forward slash (/).
在设计面包屑时，有几个需要注意的因素。第一个是决定**separator 分隔符是什么**。**分隔符separator 是区分层级不同层级的字符**。**常见的分隔符包括大于符号（>）、直角引号（»）和前斜杠（/）。**

![image-20251211155437072](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211155437072.png)

```
<link rel="stylesheet" href="styles.css">
<div class="breadcrumbs">
  Home &gt; Electronics &gt; Phones &gt; Smartphone XYZ
</div>
CSS
.breadcrumbs {
  font-size: 0.9rem;
  color: #555;
  margin: 1rem 0;
}
```

The second consideration is the placement of the breadcrumbs. Breadcrumbs are typically placed at the top of the page, either above or below the main navigation bar. Users shouldn't have to struggle to find the breadcrumbs, so make sure they are visible and easy to locate.
**第二个考虑是面包屑的位置**。**面包屑通常放置在页面顶部**，**主导航栏的上方或下方**。**用户不应该为寻找线索而苦恼，所以一定要确保它们显眼且易于找到**。

![image-20251211155634825](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211155634825.png)

```css
<link rel="stylesheet" href="styles.css">
<nav class="main-nav">
  <a href="#">Home</a>
  <a href="#">Electronics</a>
  <a href="#">Phones</a>
</nav>
<div class="breadcrumbs">
  Home &gt; Electronics &gt; Phones &gt; Smartphone XYZ
</div>
CSS
.main-nav {
  background-color: #333;
  padding: 1rem;
}

.main-nav a {
  color: white;
  margin-right: 1rem;
  text-decoration: none;
}

.breadcrumbs {
  font-size: 0.9rem;
  color: #555;
  margin: 1rem 0;
}
```

Another consideration is the size of the breadcrumbs. You want to make sure the breadcrumbs are large enough to be easily read, but not so large that they take up too much space on the page. Remember, the breadcrumbs aren't meant to serve as a primary navigation tool, but rather as a secondary navigational aid. In websites where there is a lot of information on a page, users can easily see where they are in the hierarchy and navigate back to previous pages using breadcrumbs.
另一个考虑因素是面包屑的大小。**你要确保面包屑足够大以便阅读，但又不能太大以免占据页面太多空间**。**记住，面包屑并不是主要导航工具，而是辅助导航辅助工具**。在页面信息量大的网站中，用户可以轻松查看自己在层级结构中的位置，并通过面包屑返回之前的页面。

So when should you use breadcrumbs on your site? If your site is simple and has a shallow hierarchy, breadcrumbs might not be necessary. A shallow hierarchy means that the site has only a few levels of navigation, so breadcrumbs might not add much value. Typically, you will see breadcrumbs on e-commerce sites, news sites, and other sites with a deep hierarchy like technical documentation sites.
那么，什么时候应该在网站上使用面包屑呢？**如果你的网站简单且层级较浅，可能不需要面包屑**。**浅层级意味着网站只有几层导航，因此线索可能价值有限**。**通常，你会在电商网站、新闻网站以及其他层级较深的网站如技术文档网站上看到面包屑**。

### 5、设计卡片的最佳实践是什么？Cards

Card components are a very common occurrence in e-commerce, social media, and news sites. They are used to help display information in a structured way. When you are designing your cards, it is important to understand best practices so your users can easily understand the information you are trying to convey.
**卡片组件在电子商务、社交媒体和新闻网站中非常常见**。**它们被用来帮助以结构化的方式展示信息**。在设计卡片时，了解最佳实践非常重要，这样用户才能轻松理解你想要传达的信息。

The first consideration for card design should be simplicity. You don't want your cards to be visually cluttered or display too much information. For example, if a card design is visually cluttered, there will be too much information for the user to process all at once.
**卡片设计的首要考虑是简洁**。**你不希望卡片视觉上显得杂乱或显示过多信息**。**例如，如果卡片设计视觉上杂乱，用户将无法一次性处理过多信息**。

Here is an example of a cluttered card design:
这里有一个杂乱卡片设计的例子：

![image-20251211155954027](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211155954027.png)

Having less information and good spacing between items on the card makes it easier for the user to process the information, and allows for multiple cards on the page.
**卡片上信息量更少且物品间距合理**，**使用户更容易处理信息，并允许在页面上放置多张卡片**。

Here is an example of a simple card design:
这里有一个简单卡片设计的示例：

![image-20251211160020430](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160020430.png)

```CSS
<link rel="stylesheet" href="styles.css">

<div class="card">
  <img src="https://placehold.co/150x150" alt="Example Product Image">
  <h2>Product Name</h2>
  <button>Buy Now</button>
</div>
CSS
.card {
  border: 1px solid #ccc;
  padding: 16px;
  width: 200px;
  text-align: center;
}

.card img {
  max-width: 100%;
  height: auto;
}

.card h2 {
  font-size: 1.5em;
  margin: 8px 0;
}

.card button {
  background-color: #007BFF;
  color: white;
  padding: 10px 16px;
  border: none;
  cursor: pointer;
}
```

Another thing to consider is where the user can click on the card. Some card designs will have a single button, making it obvious where the user can click. Other card designs will have the entire card clickable. **When the user hovers over any part of the card**, **the card will change color or have a shadow effect to indicate that the card is clickable**. Whatever design you choose, it needs to be consistent throughout your site and easy for the user to understand.
**另一个需要考虑的是用户可以点击卡片的位置**。**有些卡片设计只有一个按钮，方便用户点击**。**其他卡片设计则是整张卡片都可以点击**。**当用户将鼠标悬停在卡片的任何部分时，卡片会变色或投射阴影效果**，**表示卡片可点击**。**无论你选择哪种设计，都需要在整个网站保持一致，方便用户理解**。

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160147655.png" alt="image-20251211160147655" style="zoom:50%;" />

```CSS
.card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

```

Another consideration is the use of media on your cards. Choosing high-quality media can significantly enhance the user experience. If you are using images or videos for say a product card, the higher the quality the more the user will be interested in that product. But if you use poor media quality, then the user might not trust the quality of your products and services.
**另一个考虑因素是卡片上的媒体使用**。**选择高质量媒体可以显著提升用户体验**。**比如你用图片或视频制作产品卡，质量越高，用户对该产品越感兴趣**。但**如果使用较差的媒体质量**，**用户可能不信任你产品和服务的质量**。

One of the last things to consider is the use of color hierarchy. You want to make sure that the most important information on the card is the most prominent. You can use bright colors for important elements like a call-to-action button, and light colors for less important items on a card.
**最后要考虑的一点是颜色层级的使用**。**你需要确保卡片上最重要的信息最突出**。**你可以用鲜艳的颜色表示重要元素，比如行动号召按钮，浅色则用在卡片上不那么重要的物品**。

![image-20251211160335439](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160335439.png)

As you continue to work on web applications, keep in mind the different best practices for card design. This will help you create better user experiences for your users.
**在继续开发网页应用时，请记住不同的卡片设计最佳实践。这将帮助你为用户创造更好的用户体验**。

### 6、设计无限滚轮Infinite Scrolls的最佳实践是什么？

Infinite scrolling is a design pattern that loads more content as the user scrolls down the page. Oftentimes, this is used on social media sites like Twitter. For example, if you are logged in and want to see more tweets, you can scroll down and more tweets will load. This is an example of infinite scrolling.
**无限滚动是一种设计模式，随着用户向下滚动页面，内容会加载更多内容**。**这种方式常用于像 Twitter 这样的社交媒体网站**。

**例如，如果你已登录并想查看更多推文，可以向下滚动，更多推文会被加载**。这就是无限滚动的一个例子。

![image-20251211160512808](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160512808.png)

```
<link rel="stylesheet" href="styles.css">

<div class="infinite-scroll">
  <div class="post">Post 1</div>
  <div class="post">Post 2</div>
  <div class="post">Post 3</div>
  <div class="post">Post 4</div>
  <div class="post">Post 5</div>
  <div class="post">Post 6</div>
  <div class="post">Post 7</div>
  <div class="post">Post 8</div>
  <div class="post">Post 9</div>
  <div class="post">Post 10</div>
  <!-- More posts will load here as the user scrolls down -->
</div>

<script src="index.js"></script>

CSS
.infinite-scroll {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.post {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

JS

// Simulate loading more content as the user scrolls
window.addEventListener('scroll', () => {
  if (window.innerHeight + window.scrollY >= document.body.offsetHeight) {
    loadMorePosts();
  }
});

function loadMorePosts() {
  const container = document.querySelector('.infinite-scroll');
  for (let i = 0; i < 3; i++) {
    const post = document.createElement('div');
    post.className = 'post';
    post.textContent = `Post ${container.children.length + 1}`;
    container.appendChild(post);
  }
}
```

Infinite scrolling is also used as a substitute for pagination. Pagination is a design pattern that breaks up content into pages. This is often used when there is a lot of content to display. An example of pagination is when you search for something on Google and you see the search results on multiple pages. With pagination, you have to click on a button to go to the next page. With infinite scrolling, you just keep scrolling down and more content will load.
**无限滚动也被用作分页的替代**。**分页是一种将内容拆分成页面的设计模式**。**这通常用于需要展示大量内容时**。

**分页的一个例子是你在谷歌搜索某样东西时，会看到多个页面的搜索结果**。**而分页则需要点击按钮才能进入下一页。而无限滚动则是不断向下滚动，更多内容会加载**。

![image-20251211160637639](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160637639.png)

```
<link rel="stylesheet" href="styles.css">

<div class="pagination">
  <div class="post">Post 1</div>
  <div class="post">Post 2</div>
  <div class="post">Post 3</div>
  <!-- More posts will be on the next pages -->
</div>
<div class="pagination-controls">
  <button class="prev" disabled>Previous</button>
  <button class="next">Next</button>
</div>
<script src="index.js"></script>

CSS
```

.pagination {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.post {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.pagination-controls {
  margin-top: 12px;
}

.pagination-controls button {
  padding: 8px 16px;
  margin-right: 8px;
}

JS

let currentPage = 1;
const postsPerPage = 3;
const totalPosts = 9; 
const totalPages = Math.ceil(totalPosts / postsPerPage);
const container = document.querySelector('.pagination');
const prevButton = document.querySelector('.prev');
const nextButton = document.querySelector('.next'); 

function renderPosts() {
  container.innerHTML = '';
  const start = (currentPage - 1) * postsPerPage;
  const end = start + postsPerPage;
  for (let i = start; i < end && i < totalPosts; i++) {
    const post = document.createElement('div');
    post.className = 'post';
    post.textContent = `Post ${i + 1}`;
    container.appendChild(post);
  }
  prevButton.disabled = currentPage === 1;
  nextButton.disabled = currentPage === totalPages;
}

prevButton.addEventListener('click', () => {
  if (currentPage > 1) {
    currentPage--;
    renderPosts();
  }
});

nextButton.addEventListener('click', () => {
  if (currentPage < totalPages) {
    currentPage++;
    renderPosts();
  }
});

renderPosts();

As you incorporate infinite scrolling into your design, there are a few best practices to keep in mind. The first consideration is to provide a "Load More" button that loads the next set of results when the user clicks on it. This is a good way to give the user control over when they want to see more content.
**在设计中加入无限滚动时，有几个最佳实践需要注意**。**首先考虑的是提供一个“加载更多”按钮**，**用户点击后加载下一组结果。这是让用户掌控何时想看到更多内容的好方法**。

![image-20251211160737544](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160737544.png)

```JS
const loadMoreButton = document.querySelector('.load-more');
const container = document.querySelector('.infinite-scroll');   
loadMoreButton.addEventListener('click', () => {
  loadMorePosts();
});

function loadMorePosts() {
  for (let i = 0; i < 3; i++) {
    const post = document.createElement('div');
    post.className = 'post';
    post.textContent = `Post ${container.children.length + 1}`;
    container.appendChild(post);
  }
}
```

Another consideration would be to add a "Back" button. This gives users the ability to go back to the previous page without having to scroll all the way back up. This creates a better user experience and gives them more control over their browsing experience.
**另一个考虑是增加“返回”按钮**。**这让用户无需往上滚动到最上面即可返回上一页**。**这提升了用户体验，并赋予他们更多浏览控制权**。

Sometimes you will see designs with a "Back to the top" button which leads users back to the top of the page of results. Another consideration is to provide a loading indicator. Users should have a clear indication that more content is being loaded; otherwise, they might think that the page is broken.
**有时你会看到带有“返回顶部”按钮的设计**，**引导用户返回结果页面顶部**。

**另一个考虑是提供加载指示器Loading。用户应能清楚显示有更多内容被加载;否则，他们可能会认为页面损坏**。

![image-20251211160932825](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211160932825.png)

```JS
const container = document.querySelector('.infinite-scroll');
const loadingIndicator = document.querySelector('.loading-indicator');
const backToTopBtn = document.getElementById('back-to-top');

window.addEventListener('scroll', () => {
  if (window.scrollY > 400) {
    backToTopBtn.style.display = 'block';
  } else {
    backToTopBtn.style.display = 'none';
  }

  if (window.innerHeight + window.scrollY >= document.body.offsetHeight) {
    loadMorePosts();
  }
});

backToTopBtn.addEventListener('click', () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
});

function loadMorePosts() {
  loadingIndicator.style.display = 'block';
  setTimeout(() => {
    for (let i = 0; i < 3; i++) {
      const post = document.createElement('div');
      post.className = 'post';
      post.textContent = `Post ${container.children.length + 1}`;
      container.appendChild(post);
    }
    loadingIndicator.style.display = 'none';
  }, 1000);
}
```

One of the last considerations would be to keep the footer accessible to the user. If the footer contains important information, then it should be accessible to the user at all times.
最后一个考虑因素是**保持用户对footer的可访问性**。**如果页脚包含重要信息，那么用户应随时可访问**。

In conclusion, infinite scrolling is a great way to display content on your website. However, you should keep in mind the best practices when designing your infinite scroll so that you can provide the best user experience possible.
**总之，无限滚动是展示网站内容的好方法**。**不过，在设计无限滚动时，你应牢记最佳实践，以提供最佳的用户体验**。

### 7、设计Modal Dialogs模态对话的最佳实践有哪些？

What is a modal? It's the type of pop-up that a website might show you on top of their content. HTML has a dialog element that you can use to create modals.
**什么是模态modal**？**这是网站在其内容之上会显示的弹窗类型**。

**HTML dialog元素有一个对话框，可以用来创建模态。**

The content behind a modal is usually dimmed. This helps the user visually focus on the area you want them to interact with – in this case, the modal.
**模态背后的内容通常会被调暗**。！

**这帮助用户视觉上聚焦于你希望他们互动的区域——在这里是模态**。

It's always a good idea to allow the user to click outside of the modal to close it.
允许用户点击模态外关闭它总是个好主意。

![image-20251211161331004](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211161331004.png)

```HTML\CSS\JS
<link rel="stylesheet" href="styles.css">
<button id="open-modal">Open Modal</button>
<dialog>
  <h2>Subscribe to our Newsletter!</h2>
  <p>Get the latest updates and offers.</p>
  <button>Subscribe</button>
  <button>Close</button>
</dialog>

<script src="index.js"></script>

CSS
dialog {
  border: none;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

dialog::backdrop {
  background: rgba(0, 0, 0, 0.5);
}
JS
const dialog = document.querySelector('dialog');
const closeButton = dialog.querySelector('button:last-of-type');
const openModalButton = document.getElementById('open-modal');

closeButton.addEventListener('click', () => {
  dialog.close();
});

openModalButton.addEventListener('click', () => {
  dialog.showModal();
});

// Close the modal when clicking outside of it
dialog.addEventListener('click', (event) => {
  const rect = dialog.getBoundingClientRect();
  const isInDialog = (
    event.clientX >= rect.left &&
    event.clientX <= rect.right &&
    event.clientY >= rect.top &&
    event.clientY <= rect.bottom
  );
  if (!isInDialog) {
    dialog.close();
  }
}); 


```

You'll often see very prominent buttons on modals. These are called CTAs, or call-to-action. You want these to be easily identifiable since the purpose of interrupting the user's flow with a modal is to prompt them to take a specific action.
**你经常会在模态上看到非常显眼的按钮**。**这些被称为 CTA**，**或call-to-action行动号召**。

**你希望这些信息易于识别，因为用模态打断用户的流程是为了提示他们采取特定动作**。

Modals should also have a close button. While you may really want the user to click on your CTAs, it's important to give them an option to back out of the modal and resume whatever they were previously doing.
**模态也应该有关闭按钮**。

**虽然你可能真的希望用户点击你的行动号召，但重要的是要给他们一个退出模态并恢复之前作的选项**。

![image-20251211161535393](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211161535393.png)

```JS
const dialog = document.querySelector('dialog');
const closeButton = dialog.querySelector('.close');
const openModalButton = document.getElementById('open-modal');

closeButton.addEventListener('click', () => {
  dialog.close();
});

openModalButton.addEventListener('click', () => {
  dialog.showModal();
});

// Close the modal when clicking outside of it
dialog.addEventListener('click', (event) => {
  const rect = dialog.getBoundingClientRect();
  const isInDialog = (
    event.clientX >= rect.left &&
    event.clientX <= rect.right &&
    event.clientY >= rect.top &&
    event.clientY <= rect.bottom
  );
  if (!isInDialog) {
    dialog.close();
  }
});

```

There are, of course, accessibility concerns with modals, such as correctly managing focus on elements. However, if you use these general practices as your starting point, you'll have a solid foundation to build on.
**当然，模态存在可及性问题，比如如何正确管理元素焦点**。**不过，如果你以这些通用实践为起点，你将拥有坚实的基础来完善**。

### 8、表格、注册和设置的进展指示有哪些最佳实践？Progress Indication on Forms, Registration, and Setup

Progress indication is a way to show users how far they are in a process. It can be used in forms, registration, and setup processes. The goal is to help users understand where they are in the process and how much more they need to do.
**进度指示是一种向用户展示流程进展的方法**。**它可以用于表单、注册和设置流程**。**目标是帮助用户了解自己处于流程的哪个阶段，以及还需要做多少事情**。

For example, you can use a progress indication bar to show users what is left to do when filling forms. You don't want to create a situation where the user needs to fill out a lengthy form and they don't know how many more steps they need to complete. **Transparency is key so the user knows whether they have enough time to sit down and complete the form or if they need to come back later.**
**例如，你可以使用进度指示栏向用户显示填写表单时剩余的任务**。

你不希望让用户填写冗长的表格，却不知道还要完成多少步骤。**Transparency透明度至关重要，这样用户才能知道自己是否有足够时间坐下来填写表格，或者是否需要稍后再来。**

![image-20251211162030713](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211162030713.png)

When designing a progress indication section, there are a few best practices to keep in mind. The first consideration is to keep it simple. You don't want to overwhelm the user with too much information where they get frustrated and leave the site.
**在设计进展指示部分时，有几个最佳实践需要牢记**。

**首先要考虑的是保持简单**。

你不想用太多信息压垮用户，让他们感到沮丧而离开网站。

The second consideration is to make it possible to go back to previous steps. This is important because users may want to go back and check their previous answers or make changes.
**第二个考虑是确保能够回到之前的步骤**。

这很重要，因为用户可能想回头查看之前的答案或做修改。

Another consideration is to make the progress indication section easy to find. If the user can't find it, they won't know how far they are in the process.
**另一个考虑是让进展指示部分容易找到**。

如果用户找不到，他们就不知道自己已经完成了多远。

The last consideration is to have clear section titles, percentages, or steps. If you just have a progress bar with no context, the user won't know what it means.
**最后一个考虑是明确章节标题、百分比或步骤**。

如果你只是有一个没有上下文的进度条，用户根本不会知道这意味着什么。

![image-20251211162331142](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211162331142.png)

These are just a few best practices to keep in mind when designing progress indication on forms, registration, and setup processes. Study a few examples on big websites and see how they implement progress indication. Then test your design with real users to see how well it works.
**这些只是设计表格、注册和设置流程进度指示时应注意的一些最佳实践。在大型网站上学习一些例子，看看他们是如何实施进展指示的**。然后用真实用户测试你的设计，看看效果如何。

### 9、设计Shopping Carts购物车的最佳实践有哪些？

There are thousands of e-commerce websites on the internet, and the shopping cart is a crucial part of the e-commerce experience. A good design can make the shopping cart experience more enjoyable and increase sales. A poor design can lead to abandoned carts and lost sales.
**互联网上有成千上万的电子商务网站，购物车是电子商务体验中至关重要的一部分**。

**良好的设计可以让购物车体验更愉快，并提升销售额**。**设计不佳可能导致购物车被遗弃和销售损失**。

In this lesson, we will discuss some best practices for designing shopping carts. The first design consideration is making sure the shopping cart is visible to users at all times. Most shopping cart designs will have the cart displayed in the upper right hand corner of the page. Users should see the number of items in their cart displayed next to the cart icon, and be able to click on the cart to see more details about the items they are purchasing.
**在本课中，我们将讨论一些购物车设计的最佳实践**。

**设计上的第一个考虑是确保购物车始终对用户可见**。**大多数购物车设计会将购物车显示在页面右上角**。

用户应能在购物车图标旁看到购物车中显示的商品数量，并能点击购物车查看购买商品的详细信息。

![image-20251211162624381](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211162624381.png)

```CSS
<link rel="stylesheet" href="styles.css" />

<div class="shopping-cart">
  <button id="cart-btn" aria-label="Shopping cart">
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="24"
      height="24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
      class="feather feather-shopping-cart"
      viewBox="0 0 24 24"
      aria-hidden="true"
      focusable="false"
    >
      <circle cx="9" cy="21" r="1"></circle>
      <circle cx="20" cy="21" r="1"></circle>
      <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
    </svg>
    <span id="item-count">2</span>
  </button>
</div>
CSS
.shopping-cart {
  position: fixed;
  top: 20px;
  right: 20px;
  font-family: sans-serif;
}

#cart-btn {
  background: none;
  border: none;
  cursor: default;
  position: relative;
  display: flex;
  align-items: center;
  padding: 4px;
  color: #333;
  font-size: 24px;
}

#item-count {
  background: red;
  color: white;
  border-radius: 50%;
  padding: 2px 6px;
  font-size: 13px;
  position: absolute;
  top: -6px;
  right: -6px;
  min-width: 18px;
  height: 18px;
  line-height: 14px;
  text-align: center;
  font-weight: 700;
  user-select: none;
  box-sizing: border-box;
}

#cart-details {
  background: white;
  border: 1px solid #ccc;
  max-height: 300px;
  overflow-y: auto;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  margin-top: 10px;
  padding: 10px;
  position: relative;
  z-index: 1000;
}

#cart-items {
  list-style: none;
  padding: 0;
  margin: 0;
}

#cart-items li {
  padding: 5px 0;
  border-bottom: 1px solid #eee;
}
```

Another consideration is providing a clear way for users to update the quantity of items in their cart. This can be done by providing a quantity input field next to each item in the cart. Users can easily update the quantity of an item by changing the number in the input field.
**另一个考虑是为用户提供清晰的方式来更新购物车中的商品数量**。

**这可以通过在购物车中的每个商品旁边提供一个数量输入字段来实现**。

用户可以通过更改输入字段中的数字，轻松更新物品数量。

You should also provide a "Remove" button next to each item in the cart. This allows users to easily remove items from their cart. You don't want to make it difficult for users to remove items from their cart, as this can lead to frustration and abandoned carts.
**你还应该在购物车里的每件物品旁边都标注一个“移除”按钮**。

这让用户可以轻松地从购物车中移除商品。你不希望让用户难以从购物车中移除商品，因为这可能导致沮丧和购物车被遗弃。

![image-20251211162825394](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211162825394.png)

```HTML
<link rel="stylesheet" href="styles.css" />

<div class="shopping-cart">
  <h2>Your Cart</h2>
  <ul class="cart-items">
    <li class="cart-item">
      <span class="item-name">T-Shirt</span>
      <input type="number" min="1" value="2" class="quantity-input" aria-label="Quantity for T-Shirt" />
      <button class="remove-btn">Remove</button>
    </li>
    <li class="cart-item">
      <span class="item-name">Hat</span>
      <input type="number" min="1" value="1" class="quantity-input" aria-label="Quantity for Hat" />
      <button class="remove-btn">Remove</button>
    </li>
  </ul>
</div>
```

css

```css
.shopping-cart {
  max-width: 400px;
  margin: 20px auto;
  font-family: sans-serif;
  border: 1px solid #ccc;
  padding: 15px;
  background: white;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  border-radius: 6px;
}

.shopping-cart h2 {
  margin-top: 0;
  font-weight: 600;
  font-size: 1.4rem;
  border-bottom: 1px solid #ddd;
  padding-bottom: 8px;
}

.cart-items {
  list-style: none;
  padding: 0;
  margin: 0;
}

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

.item-name {
  flex: 1;
  font-size: 1rem;
}

.quantity-input {
  width: 50px;
  padding: 4px 6px;
  font-size: 1rem;
  margin: 0 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  text-align: center;
}

.remove-btn {
  background: #e74c3c;
  border: none;
  color: white;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.remove-btn:hover,
.remove-btn:focus {
  background: #c0392b;
  outline: none;
}
```

Another consideration is the shopping cart icon itself. The icon should be something easily recognizable for all users. A common icon is a shopping cart with a handle and wheels. Other icons might be a shopping bag or a basket. But you don't want to choose an icon that is too abstract or difficult to understand.
**另一个考虑因素是购物车图标本身**。

**图标应当是所有用户都能轻松识别的**。**常见的标志是带有把手和轮子的购物车**。**其他图标可能是购物袋或篮子**。但你不想选择一个过于抽象或难以理解的图标。

![image-20251211162955963](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211162955963.png)

Finally, you should provide a clear call-to-action button for users to proceed to checkout. This button should be prominently displayed on the page, so users don't have to search for it.
最后，**你应该提供一个明确的行动按钮，让用户继续结账**。

这个按钮应该在页面上显眼显示，这样用户就不用去搜索了。

You don't want to have too many buttons on the page, as this can lead to confusion. The call-to-action button should be the most prominent button on the page, so users know exactly what to do next. You should use the brand's primary color for the button, so it stands out from the rest of the page.
**你不希望页面上的按钮太多，否则会引起混淆**。

**call-to-action 行动号召按钮应是页面上最显眼的按钮**，**这样用户才能准确知道下一步该做什么**。**你应该用品牌的主色作为 button**，这样才能在页面上突出。

![image-20251211163248305](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211163248305.png)

These are just a few best practices for designing shopping carts. By following these guidelines, you can create a shopping cart that is easy to use and will help increase sales for your e-commerce website.
这些只是设计购物车的一些最佳实践。**遵循这些指南，你可以创建一个易于使用的购物车，帮助提升电商网站的销售额。**

### 10、什么是渐进披露？Progressive Disclosure

A progressive disclosure is a design pattern used to only show users relevant content based on their current activity and hide the rest. This is done to reduce cognitive load and make the user experience more intuitive.
**渐进式披露是一种设计模式**，**仅根据用户当前活动向用户展示相关内容**，**其余内容则被隐藏**。

这样做是**为了减轻认知负担，使用户体验更直观**。

![image-20251211163845737](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211163845737.png)

```js
const btn = document.getElementById('show-details-btn');
const content = document.getElementById('extra-content');

btn.addEventListener('click', () => {
  const isHidden = content.classList.toggle('hidden');
  btn.setAttribute('aria-expanded', !isHidden);
  if (!isHidden) {
    content.focus();
  }
});
```

For example, when you use Google's search page, most of your searches will be simple. So having a simple user interface with very few options makes sense. But for the few times you will need a more advanced search, Google provides an advanced search option that will reveal more options.
例如，当你使用谷歌的搜索页面时，大多数搜索都会很简单。

**所以拥有一个简单的用户界面，选项很少是合理的**。**但在少数需要更高级搜索的情况下，谷歌提供了高级搜索选项，可以揭示更多选项**。

You can find Google's advanced search option from the settings menu on the Google homepage. Or you can go to google.com/advanced_search.
你可以在谷歌主页的设置菜单中找到谷歌的高级搜索选项。或者你可以去 google.com/advanced_search。

Another example of progressive disclosure would be the "More details" button on products in an e-commerce website. When you visit a site like Amazon, you will see a list of product images in different categories. This allows users to shop with ease and not get overwhelmed by too much information.
**另一个渐进披露的例子是电子商务网站上的产品上的“更多详情”按钮**。

**当你访问像亚马逊这样的网站时，会看到不同类别的产品图片列表**。**这让用户可以轻松购物，不会被过多信息淹没**。

If the user is interested in a particular product, they can click on the product image to reveal more details about the product. Displaying all of the information right away may be overwhelming for the user. So, by using progressive disclosure, the user can choose to see more information when they are ready.
**如果用户对某个特定产品感兴趣，可以点击产品图片以查看该产品的更多细节**。

**立即显示所有信息对用户来说可能会感到不知所措**。

**因此，通过使用渐进披露，用户可以在准备好时选择查看更多信息**。

![image-20251211164132292](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211164132292.png)

So, what are some best practices for designing with the progressive disclosure technique? The first consideration is to keep all important information visible at all times. Users should not have to struggle to find key information because it is hidden by extra advanced features.
那么，采用渐进披露技术设计有哪些最佳实践呢？

**首先要考虑的是始终保持所有重要信息可见**。**用户不应因为隐藏于高级功能而难以找到关键信息**。

![image-20251211164226966](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211164226966.png)

Another consideration is to provide a single access point for users to access additional features or information. This could be a button or link that is always visible on the page. Adding multiple access points can be confusing for users and can lead to a poor user experience.
**另一个考虑是为用户提供一个访问点以访问额外功能或信息**。

**这可以是一个始终显示在页面上的按钮或链接**。

**添加多个接入点可能会让用户感到困惑，并可能导致用户体验不佳**。

![image-20251211164436929](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251211164436929.png)

```
<link rel="stylesheet" href="styles.css" />
<script src="index.js" defer></script>

<div class="product-preview">
  <img src="https://placehold.co/150x150" alt="Example Product Image" />

  <h3>Sample Product</h3>
  <p class="price">$49.99</p>
  <button class="info-toggle" aria-expanded="false" aria-controls="product-info">
    More Info
  </button>
  <div id="product-info" class="product-info hidden" tabindex="-1">
    <p>This product is made from high-quality materials and comes with a 2-year warranty. Perfect for everyday use.</p>
    <ul>
      <li>Durable and lightweight</li>
      <li>Available in multiple colors</li>
      <li>Free shipping included</li>
    </ul>
  </div>
</div>

css
body {
  font-family: sans-serif;
  padding: 30px;
  display: flex;
  justify-content: center;
}

.product-preview {
  max-width: 300px;
  border: 1px solid #ccc;
  padding: 16px;
  border-radius: 8px;
  background: #fff;
  text-align: center;
}

.product-preview img {
  width: 100%;
  border-radius: 4px;
  margin-bottom: 10px;
}

.price {
  font-weight: bold;
  color: #333;
  margin: 10px 0;
}

.info-toggle {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 16px;
  font-size: 1rem;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.info-toggle:hover,
.info-toggle:focus {
  background-color: #0056b3;
  outline: none;
}

.product-info {
  margin-top: 15px;
  text-align: left;
  background-color: #f9f9f9;
  border: 1px solid #ddd;
  padding: 12px;
  border-radius: 6px;
}

.hidden {
  display: none;
}
js
const toggleBtn = document.querySelector('.info-toggle');
const infoPanel = document.getElementById('product-info');

toggleBtn.addEventListener('click', () => {
  const isHidden = infoPanel.classList.toggle('hidden');
  toggleBtn.setAttribute('aria-expanded', !isHidden);
  toggleBtn.textContent = isHidden ? 'More Info' : 'Hide Info';

  if (!isHidden) {
    infoPanel.focus();
  }
});
```

As you design your applications, think about the overall user experience and how you can use progressive disclosure to make it easier for users to find the information they need. When done correctly it can make a big difference to the overall user experience.
在设计应用时，考虑整体用户体验，以及如何利用渐进披露让用户更容易找到所需信息。如果做得好，这对整体用户体验会有很大影响。

### 11、什么是延迟注册和懒惰注册？Deferred and Lazy Registration

Lazy registration is a UI design pattern that allows users to browse and interact with your application without having to register. A good example of this would be an e-commerce site. Users should be able to browse through the products and add a few items to their cart. Then, if they are interested in purchasing, they will need to register.
**Lazy registration懒人注册是一种界面设计模式**，**允许用户无需注册即可浏览和交互你的应用**。

**一个很好的例子是电子商务网站。用户应能浏览产品并添加少量商品到购物车中。然后，如果他们有兴趣购买，就需要注册**。

The reason is that users need to see the value your site offers before they are willing to provide their information and register. When designing your applications, users should be able to see the value and feel like the application is safe to provide their information. Otherwise, they will not be willing to register and you will lose potential customers.
**原因是用户需要看到你的网站所提供的价值**，**才能愿意提供信息并注册**。

**在设计应用时，用户应能看到应用的价值，并觉得提供信息是安全的**。**否则，他们不会愿意注册**，**你也会失去潜在客户**。

You will need to make sure to communicate that the user's sensitive data will be protected and secure. In later modules, we will discuss how to secure your application and protect your user's data.
**你需要确保传达用户敏感数据将受到保护和安全**。

**在后续模块中，我们将讨论如何保护您的应用并保护用户数据**。

Another good example of lazy registration would be YouTube. YouTube is a video sharing platform with millions of videos on everything from tech, pop culture, and gaming. If you visit YouTube, users can watch as many videos as they like without needing to sign in or register. However, if they want to like, comment, or subscribe to a channel, they will need to register.
另一个懒惰注册的好例子是 YouTube。YouTube 是一个视频分享平台，拥有数百万个关于科技、流行文化和游戏的视频。

**如果你访问 YouTube，用户可以观看任意多的视频，无需登录或注册。不过，如果他们想点赞、评论或订阅某个频道，就需要注册**。

If the user likes the content they are watching or wants to participate in the conversations, then they will be more willing to register. Lazy registration is a useful design pattern that allows users to see the value of your application before they are willing to provide their information.
**如果用户喜欢他们正在观看的内容或想参与对话，他们会更愿意注册**。

**懒惰注册是一种有用的设计模式，允许用户在愿意提供信息之前，先看到你应用的价值**。

The next time you are designing an application, consider using lazy registration to increase user engagement and retention.
**下次设计应用时，考虑使用懒人注册来提升用户参与度和留存率**。



## 三、Commen Design Tools 常见设计工具

### 1、什么是设计简报，开发者如何处理它们？Briefs

When it comes to designing new features or applications, a good first step would be to create a **design brief**.
在设计新功能或应用时，一个好的第一步是制定设计简报。

A design brief is a document that outlines the objectives, goals, and requirements of a project. It is a roadmap that guides the design process and ensures that the final product meets the needs of the client.
**设计简报是一份概述项目目标、目标和需求的文档**。它是指导设计流程的路线图，确保最终产品满足客户需求。

Usually the client will write the design brief and it will serve as a working draft. Sometimes, the designer might write one and consult with the client to make sure it meets their needs.
**通常客户会撰写设计简报，并作为工作草稿**。有时，设计师会先写一份，并与客户协商，确保它符合他们的需求。

There are a few key elements that should be included in a design brief.
**设计简报中应包含几个关键要素**。

The first element is the overview of the project and business. This overview should include the company's details, mission, values, unique selling points, and products or services.
第一个要素是**项目和业务的概览**。

该概述应包括公司的详细信息、使命、价值观、独特卖点以及产品或服务。

The next key element should be to document the goals and objectives for the project. This should include the purpose of the project, and the desired outcomes.
下一个关键要素是记录**项目的目标和宗旨**。

这应包括项目的目的和期望的结果。

Examples of goals include increasing traffic to a site or increasing the number of monthly page visits by X percent.
**目标的例子包括增加网站流量或每月页面访问量增加 X%**。

Another key element would be the target audience. The design brief should include information about the target demographics, interests, and needs of the audience.
**另一个关键因素是目标受众**。

设计简报应包括目标受众的人口统计、兴趣和需求。

You should also include information about the competition and how the project will differentiate itself from the competition.
你还应包括竞品competition信息，以及项目如何区别于其他竞品。

Another key element would be the project scope. This should include the deliverables, timeline, and budget. The deliverables should include a list of all the items that will be produced as part of the project, such as mockups, and final designs.
**另一个关键因素是项目范围**。

这应包括交付物、时间表和预算。交付物应包括项目中将要制作的所有项目清单，如模型和最终设计。

Without clearly defining project scope, things can get out of hand and go over budget. So, it's best to be as detailed as possible about what is expected to be delivered and by when.
如果没有明确的项目范围，事情可能会失控，甚至超出预算。

因此，最好尽可能详细地说明预计交付的物品以及交付时间。

One of the challenging aspects about project design is the timescale and budget. It is important to be realistic about what can be achieved within the given timeframe and budget. So, having a design brief that outlines these constraints is important.
**项目设计的一个挑战是时间安排和预算**。

在**规定的时间框架和预算内，务必现实地了解能实现的目标**。因此，拥有一份明确这些限制条件的设计简报非常重要。

Once all of these details have been discussed and documented, the design brief should be reviewed and approved by all stakeholders before the project begins. At that point, that is when the designers can get started with their work.
**在所有细节讨论和记录完成后，设计简报应在项目开始前由所有利益相关者审阅并批准**。那时，设计师们就可以开始他们的工作了。

So, what is the developer's role in all of this? The developer's role is to take the designs, understand the project requirements, and turn them into a working product.
那么，**开发者在这一切中扮演什么角色**？

**开发者的角色是将设计内容理解项目需求，并将其转化为可运行的产品**。

This involves writing code, testing, and debugging the application to ensure that it meets the requirements outlined in the design brief.
这**包括编写代码、测试和调试应用程序，以确保其满足设计简报中提出的要求**。

Oftentimes, developers will work in teams where the work is split up between multiple developers.
**开发者通常会分成团队工作，工作分给多个开发者**。

There will also usually be a project manager who will be responsible for coordinating the work and making sure that the project stays on track.
通常还会有一位项目经理负责协调工作，确保项目按计划进行。

So, while you might not be involved in the design and initial decision making process as a developer, it is still important to understand the design brief and how it will impact your work.
因此，虽然你可能不直接参与设计和初步决策过程，但理解设计简报及其对工作的影响仍然非常重要。

### 2、开发者应该了解哪些行业设计师常用的工具？

Design is the foundation of every enterprise-level web application. That's why designers and developers work closely to create user-focused interfaces that are visually appealing and functional.
**设计是每个企业级网页应用的基础**。

**这就是为什么设计师和开发者紧密合作，打造以用户为中心、视觉上美观且实用的界面**。

Because of this, developers should be familiar with common design tools to make the most of what designers offer. Most of these design tools excel in vector-based design and prototyping.
因此，**开发者应熟悉常见的设计工具，以充分利用设计师所提供的服务**。

**这些设计工具大多在矢量设计和原型制作方面表现出色**。

Vector-based design involves creating digital art using mathematical formulas to define lines, shapes, and colors. Prototyping, on the other hand, refers to the process of creating an interactive model of a product or user interface.
**基于矢量的设计涉及利用数学公式来定义线条、形状和颜色来创作数字艺术**。

**而原型制作则指创建产品或用户界面的交互式模型的过程**。

Let's talk about some common design tools developers should know about.
让我们来谈谈开发者应该了解的一些常见设计工具。

Figma is one of the most common and essential design tools that developers should know. This cloud-based tool specializes in User Interface and User Experience (UI/UX) design. It enables design and development teams to collaborate from anywhere, offering built-in features such as:
**Figma 是开发者应该了解的最常见且必备的设计工具之一**。

这款基于云的工具专注于用户界面和用户体验（UI/UX）设计。它使设计和开发团队能够随时随地协作，提供以下内置功能：

- Vector-based design 基于矢量的设计
- Automatic layout 自动布局
- Commenting and feedback system
  评论与反馈系统
- Version history 版本历史
- Real-time collaboration 实时协作
- Design systems, and more.
  设计系统，等等。

To get started with Figma, you can use the web-based interface or download the desktop app for your computer. It has a generous free tier, so you can get a lot done without paying for the pro version.
要开始使用 Figma，**您可以使用基于网页的界面，或下载电脑上的桌面应用**。**它有慷慨的免费套餐，所以你可以在不付费购买专业版的情况下完成很多事情**。

Sketch is another essential design tool that developers should be familiar with. Like Figma, it is vector-based and primarily used for UI/UX design.
**Sketch草图是开发者应熟悉的另一个重要设计工具**。与 Figma 类似，它基于矢量，主要用于 UI/UX 设计。

Sketch is popular for its intuitive interface and simplicity, making it ideal for developers who want to quickly create prototypes. It's also widely used by designers for tasks like creating UIs, icons, and web layouts.
Sketch 因其直观的界面和简洁性而广受欢迎，非常适合希望快速创建原型的开发者。

设计师们也广泛使用它来完成界面、图标和网页布局等任务。

The main constraints with Sketch are its lack of a cloud-based interface and its availability only on macOS.
Sketch 的主要限制是缺乏基于云的界面，且仅支持 macOS。

Adobe XD is another vector-based design and prototyping tool for UI/UX design, known for its seamless integration with other Adobe apps like Photoshop, Illustrator, and After Effects.
**Adobe XD** 是**另一款基于矢量的设计和原型工具**，

**用于 UI/UX 设计，以其与 Photoshop、Illustrator 和 After Effects 等其他 Adobe 应用无缝集成而闻名**。

Another design tool worth mentioning is Canva. You can use Canva to create a wide range of visual content, including posters, cover photos, presentations, short videos, and more. Its user-friendly and simple design makes it ideal for beginners.
另一个值得一提的设计工具是 **Canva**。你可以用 Canva 创作各种视觉内容，包括海报、封面照片、演示文稿、短视频等。其用户友好且设计简洁，非常适合初学者。

Additionally, Canva offers a rich library of templates, images, and design elements that make it easy to create professional-looking designs.
此外，Canva 还提供了丰富的模板、图片和设计元素库，方便制作专业外观的设计。

Beyond these features, Canva supports web interface design and allows for collaboration with teammates. The platform is available on the web and as an Android app.
除了这些功能外，Canva 还支持网页界面设计，并支持与队友的协作。该平台可在网页版和安卓应用上使用。

Other popular design tools developers should know are Framer, InVision, Adobe Photoshop, Adobe Illustrator, and Miro.
其他流行的设计工具开发者还应了解，包括 Framer、InVision、Adobe Photoshop、Adobe Illustrator 和 Miro。