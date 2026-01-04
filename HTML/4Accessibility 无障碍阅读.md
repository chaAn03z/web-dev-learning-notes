# Accessibility 无障碍性

## 一、无障碍性Accessibility和良好HTML结构Structure的重要性

### 1、什么是无障碍？Accessibility

Accessibility involves creating products and services that everyone can use. In the context of web development, it's making websites that everyone can understand and interact with, including people with visual, auditory, motor, and cognitive disabilities.
**无障碍意味着创造每个人都能使用的产品和服务。**在网页开发的背景下，它就是制作所有人都能理解和互动的网站，包括视觉、听觉、运动和认知障碍者。

Some examples of disabilities that can impact users' online experience include:
一些可能影响用户在线体验的残疾示例包括：

- Blindness. 失明。
- Low vision. 视力低下。
- Color blindness. 色盲。
- Deafness. 耳聋。
- Difficulty using keyboards, mice, or touchscreens.
  使用键盘、鼠标或触摸屏的困难。
- Attention disorders 注意力障碍
- Memory issues. 记忆问题。
- Difficulty speaking or understanding spoken language.
  口语或理解语言困难。
- Sensitivity to flashing lights.
  对闪光灯敏感。

These are just a few of many conditions that can impact users around the world.
这些只是影响全球用户的众多疾病中的一部分。

To help you create accessible websites, the World Wide Web Consortium, known as W3C, developed a set of international standards that you can follow to make your websites more accessible and easier to use for people with disabilities.
为了帮助您创建无障碍网站，万维网联盟（W3C）制定了一套国际标准，您可以遵循这些标准，使网站对残障人士更易访问和使用。

These standards are known as the "**Web Content Accessibility Guidelines" (WCAG).**
**这些标准被称为“网页内容无障碍指南”（WCAG）。**

These guidelines are designed with four core principles in mind, known as **POUR**.
这些指导方针设计时遵循了四个核心原则，称为 **POUR。**

- `P` stands for Perceivable. Users must be able to perceive the information that you are presenting. For example, you can provide alternative text for images, so users who access your website with a screen reader can understand them.
  `P` 代表**可感知****（Perceivable）**。用户必须能够感知你所呈现的信息。例如，你可以为图片提供替代文本，让使用屏幕阅读器访问网站的用户能够理解。
- `O` stands for **Operable**. Users must be able to interact with the user interface. For example, you can make sure that all functionality is accessible through the keyboard too, not just the mouse.
  `O` 代表**可操作**。用户必须能够与用户界面互动。例如，你可以确保所有功能都能通过键盘访问，而不仅仅是鼠标。
- `U` stands for Understandable. Users must be able to understand the information. For example, you can avoid complex sentences and use simple language as much as possible.
  `U` 代表**“可理解”（Understandable）**。用户必须能够理解这些信息。例如，你可以避免复杂的句子，尽量使用简单的语言。
- `R` stands for Robust. A wide range of browsers and other tools, including assistive technologies, must be able to interpret the content.
  `R` 代表 **Robust**。各种浏览器和其他工具，包括辅助技术，必须能够解读内容。

Using semantic HTML is very helpful for making your website compatible with different browsers and assistive technologies.
使用语义 HTML 对于使网站兼容不同浏览器和辅助技术非常有帮助。

If your content doesn't follow any one of these core principles, not everyone will be able to use your website.
如果你的内容不符合这些核心原则，并非所有人都能使用你的网站。

To check if you are following these guidelines correctly, you can access the Quick Reference of the World Wide Web Consortium. There, you will find a comprehensive list of criteria and techniques.
为了确认自己是否正确遵循这些指南，可以访问万维网联盟的快速参考。在那里，你会找到一份全面的标准和方法清单。

Accessibility is essential for web development. By developing with inclusivity in mind, you can ensure that everyone can access and engage with your content, promote equality and create a better user experience for everyone around the world.
**可访问性对网页开发至关重要。通过以包容性为出发点开发，你可以确保每个人都能访问并参与你的内容，促进平等，并为全球每个人创造更好的用户体验。**

### 2、什么是屏幕阅读器，谁在使用它们？Screen Readers

Screen readers are assistive technology programs that help blind and visually impaired people use computers and mobile devices.
**屏幕阅读器是一种辅助技术项目，帮助盲人和视障人士使用电脑和移动设备。**

Screen readers are not just tools for the blind and visually impaired to access computers and mobile devices.
屏幕阅读器**不仅仅是盲人和视障人士使用电脑和移动设备的工具。**

They empower these individuals to access education, work opportunities, and social media. This ensures digital inclusion and enhances their ability to participate fully in society.
**他们赋能这些人获得教育、工作机会和社交媒体。**这**确保了数字包容性，增强了他们充分参与社会的能力。**

There's a common misconception that screen readers are text-to-speech devices.
**人们普遍误以为屏幕阅读器是文字转语音设备。**

However, text-to-speech is just one of the features of a screen reader. Some screen readers even render the text to braille output instead of speech.
**然而，文本转语音只是屏幕阅读器的一个功能。有些屏幕阅读器甚至将文本输出为盲文，而非语音。**

Apart from text-to-speech and braille output, other notable features of screen readers are navigation aids and **web browsing assistance.**
**除了文本转语音和盲文输出外，屏幕阅读器的其他显著功能还包括导航辅助和网页浏览辅助。**

Screen reader programs are also not only made for the blind and visually impaired. Dyslexic individuals and people with cognitive disabilities also use screen readers. All the popular operating systems out there have screen readers built into them.
屏幕阅读器程序不仅仅为盲人和视障人士设计。**阅读障碍者和认知障碍者也会使用屏幕阅读器。**所有流行的系统都内置了屏幕阅读器。

macOS and iOS both have VoiceOver built-in. You can turn it on on your computer by pressing `CMD + F5`. You can access it on iPhones through Settings.
**macOS 和 iOS 都内置了 VoiceOver。**你可以按 **`CMD + F5` 在电脑上开启它。**你可以通过设置在 iPhone 上访问它。

Windows computers have Narrator built-in. You can turn it on by pressing `WIN + CTRL + ENTER`. NonVisual Desktop Access (NVDA) and Job Access With Speech (JAWS) are also available for Windows computers. NVDA is free and open-source, while JAWS is paid.
**Windows 电脑内置了旁白功能。你可以通过按 `WIN + CTRL + Enter` 来开启它。**Windows 电脑也提供**非视觉桌面访问（NVDA）NonVisual Desktop Access 和语音工作访问（JAWS）Job Access With Speech**。NVDA 是免费且开源的，而 JAWS 是付费的。

Linux has *Orca* for the desktop environment and *Speakup* for the Linux terminal.
Linux 的桌面环境用的是 *Orca，Linux* 终端用的是 *Speakup*。

Android phones have TalkBack built-in. You can turn it on by accessing *Settings > Special Function > Accessibility > Talkback.*
安卓手机内置了 TalkBack 功能。你可以通过访问*设置 > 特殊功能 > 辅助功能 > Talkback* 来开启。

Some Android devices also have Ella and Select to Speak built in.
一些安卓设备还内置了 Ella 和 Select to Speak。

One major challenge for screen reader users is that many software developers don't design their products with screen-reader friendliness and accessibility in mind.
**屏幕阅读器用户面临的一个主要挑战是，许多软件开发者并没有考虑其产品对屏幕阅读器的友好性和无障碍性。**

Even though accessibility is a broad topic, every developer needs to learn how to make their web software accessible for the blind and visually impaired, as well as other groups of people with disabilities.
尽管无障碍是一个广泛的话题，**每位开发者都需要学会如何让他们的网页软件对盲人、视障人士以及其他残障群体都友好。**

This demonstrates empathy and a commitment to inclusivity, ensuring that all users can benefit from their work.
**这体现了同理心和对包容性的承诺，确保所有用户都能从他们的工作中受益。**

### 3、什么是大文字键盘或盲文键盘，谁在使用它们？ Large Text or Braille Keyboards

Large text and braille keyboards are designed for users with visual disabilities. In Large Text Keyboards, also called Large Print Keyboards, the letters, numbers, and symbols are larger compared to standard keyboards. This design is helpful for people who may find smaller text in the keys difficult to see. Most of them also have enhanced contrast and brightness.
**大型文字和盲文键盘专为视障用户设计。在大文字键盘（也称为大字键盘）中，字母、数字和符号比标准键盘更大。**这种**设计对那些觉得按键中较小文字难以辨认的人很有帮助。大多数还增强了对比度和亮度。**

A large print keyboard made by the brand MaxiAids has yellow keys with black, big, and bold letters, numbers, and symbols on them. This is helpful for people with low vision.
由 MaxiAids 品牌生产的大字键盘，键盘为黄色，配有黑色、大字和粗体字母、数字和符号。这对低视力患者很有帮助。

Another keyboard is the black large print keyboard with white print on the keys. This keyboard is also backlit, so users can adjust its brightness to different lighting conditions.
另一款键盘是黑色大字字键盘，按键上有白色字体。该键盘也有背光设计，用户可以根据不同光线条件调整亮度。

While large print keyboards provide visual cues for users with low vision, braille keyboards provide a completely tactile experience for people with more severe vision disabilities, including people who are blind.
**大字键盘为低视力用户提供视觉提示，盲文键盘则为视力较重的障碍者（包括盲人）提供完全触觉的体验。**

Braille is a tactile reading and writing system. It consists of raised dots arranged in specific patterns to represent letters, numbers, and punctuation.
盲文是一种触觉阅读和书写系统。**它由凸起的点组成，排列成特定图案，用来表示字母、数字和标点符号。**

Braille keyboards use this system to help users find the right keys on the keyboard by feeling these patterns with their fingers. The keys have raised dots in patterns that represent letters, numbers and symbols.
**盲文键盘利用这种系统，帮助用户通过手指触摸这些图案来找到键盘上的正确按键。按键上有凸起的点状图案，代表字母、数字和符号。**

And some keyboards combine both approaches- large fonts and braille patterns in the keys. This is helpful for people with visual disabilities and for people who are learning braille.
有些键盘结合了这两种方式——大字体和按键盲文图案。这对视障人士和正在学习盲文的人非常有帮助。

Large text and braille keyboards are tools that empower people with visual disabilities. By providing alternative input methods, these assistive technologies ensure that everyone can be part of the digital world.
**大文字和盲文键盘是赋能视障人士的工具。通过提供替代输入方式，这些辅助技术确保每个人都能成为数字世界的一部分。**

### 4、其他指点设备Alternative Pointing Devices如轨迹球Trackballs、纵杆Joysticks和触摸板 Touchpads有什么用途？

Alternative pointing devices are input devices that make good alternatives to the traditional mouse. They are essential for improving computer accessibility for those with disabilities, forelimb impairments, and limited mobility.
**替代指点设备是输入设备**，**是传统鼠标的良好替代品**。**对于改善残障人士、前肢损伤和行动受限者的计算机无障碍性至关重要。**

Common examples of alternative pointing devices are trackballs, joysticks, and touchpads.
**常见的替代指点设备例子**包括**轨迹球、纵杆和触摸板。**

A trackball is a stationary pointing device that consists of a large, movable ball within a socket. It also includes additional buttons for clicking and performing other functions.
轨迹球是**一种固定的指向装置**，由**一个大型可移动球体装在一个插座内**。它**还增加了用于点击和执行其他功能的按钮**。

Unlike the traditional mouse, which requires movement around a surface to control the cursor, a trackball remains in place. Users manipulate the ball directly with their fingers, thumb, or palm to move the cursor on the screen.
与传统鼠标需要在表面移动来控制光标不同，**轨迹球会保持固定位置。**用户**可直接用手指、拇指或手掌作球**，以**移动屏幕上的光标。**

Some traditional mice also have a trackball on the top or side. These mice could make a good starting point if you want to gradually switch to a trackball.
一些传统鼠标的顶部或侧面也装有轨迹球。如果你想逐步转向轨迹球，这些鼠标可以作为不错的起点。

Trackballs reduce the physical movement the user needs for navigation, making them ideal for users with mobility issues. Apart from that, if you need high precision and have limited desk space, a trackball is more ideal than a traditional mouse.
**轨迹球减少了用户导航所需的物理移动，非常适合行动不便的用户。**除此之外，**如果你需要高精度且桌面空间有限，轨迹球比传统鼠标更理想。**

A joystick is a pointing device primarily designed for games and certain industrial applications like machinery control. It consists of a lever that pivots up, down, left, and right, and often includes additional buttons for various actions
**纵杆是一种主要为游戏和某些工业应用（如机械控制）设计的指向装置。**它由**一个可上下左右旋转的杠杆组成**，**通常还包含用于各种作的额外按钮**

Joysticks provide precise control over movement and actions within digital environments. This makes them popular for flight simulators, cranes, driving games, and other applications requiring precise directional input.
**纵杆在数字环境中提供对移动和动作的精确控制。**这**使得它们在飞行模拟器、吊臂、驾驶游戏及其他需要精确方向输入的应用中非常受欢迎。**

Because joysticks accommodate larger and more deliberate movements, they are beneficial for individuals with tremors and unsteady hands.
**由于摇杆能够实现更大且更有目的的动作**，**对于有颤抖和手部不稳的人群尤为有益。**

They also reduce the strain and pain that comes with repetitive movements, making them ideal for individuals with arthritis and carpal tunnel syndrome.
它们还能**减轻重复动作带来的压力和疼痛**，**非常适合关节炎和腕管综合征患者。**

A touchpad is a flat, touch-sensitive device built into laptops and some keyboards. It allows users to control the cursor on the screen by sliding their fingers across its surface.
**触摸板是一种内置于笔记本电脑和部分键盘中的平面触控设备**。**它允许用户通过手指在屏幕上滑动光标来控制光标。**

Apart from the surface for cursor control, touchpads also feature buttons that emulate the actions of a traditional mouse, such as right-click and left-click.
除了用于光标控制的表面外，触摸板还配备了模拟传统鼠标作的按钮，如右键和左键。

Most people see touchpads as a better alternative to a mouse because they significantly enhance navigation by supporting multi-touch gestures like pinch-to-zoom, two-finger scrolling, tap-to-click, and three-finger swipes.
**大多数人认为触摸板是鼠标更好的选择，因为它们支持多点触控手势，如捏合缩放、两指滚动、点击和三指滑动，显著增强了导航体验。**

Touchpad is ideal for individuals with low arm or hand movement because the forelimb is almost always stationary while using it. It is also suitable for people with arthritis and joint pain because they don't get to move their arms too much.
**触摸板非常适合手臂或手部动作较低的人，因为使用时前肢几乎总是静止的。**它**也适合关节炎和关节疼痛患者，因为他们不能频繁活动手臂。**

### 5、屏幕放大镜是用来做什么的？Screen Magnifiers 

Screen magnifiers are tools that help people with low vision and other visual impairments better access digital content and the web.
**屏幕放大镜是帮助低视力及其他视力障碍者更好地访问数字内容和网络的工具。**

Let's delve deeper into what these tools are and the role they play in digital content accessibility.
让我们深入探讨这些工具是什么，以及它们在数字内容无障碍中的作用。

Screen magnifiers work by enlarging texts, graphics, and other elements on a computer or mobile device screen. Many screen magnifiers allow users to enlarge the display by more than 200%. Users can then navigate the page using their pointing device or keyboard. Additionally, most magnifiers offer customizable zoom percentages and other features in their settings.
**屏幕放大镜的工作原理是放大电脑或移动设备屏幕上的文字、图形及其他元素。**许多屏幕放大镜允许用户将显示屏放大超过200%。用户随后可以使用指点设备或键盘浏览页面。**此外，大多数放大镜在设置中都提供可定制的变焦百分比和其他功能。**

Screen magnifiers primarily help people with low vision read text, as small fonts in documents or applications can be challenging for them. By enlarging the text, they can read emails, articles, and other content without straining their eyes. Screen magnifiers also assist with web browsing. They help users locate and click on buttons, links, and other interactive elements that might be difficult to see. This improved visibility ensures that users can browse websites, fill out forms, and engage in online activities without difficulty.
**屏幕放大镜主要帮助低视力人士阅读文字，因为文档或应用程序中的小字体对他们来说可能具有挑战性。**通过**放大文字，他们可以在不费眼的情况下阅读电子邮件、文章及其他内容。**屏幕放大镜还能**帮助网页浏览。**它们帮助用户**定位并点击按钮、链接及其他可能难以察觉的互动元素。**这种提升的可见度**确保用户可以轻松浏览网站、填写表格并参与在线活动。**

Therefore, software developers need to make their digital products accessible to people with low vision. Some considerations include:
因此，**软件开发者需要让他们的数字产品对低视力人士也能使用。**一些考虑因素包括：

- Using scalable fonts so the user can resize the page without the layout breaking.
  **使用可缩放字体**，让用户在不破坏布局的情况下调整页面大小。
- Ensuring the user interface adapts to different screen sizes through responsive design.
  **通过响应式设计确保用户界面适应不同屏幕尺寸**。
- Using high-contrast color schemes and customizable colors.
  **采用高对比度配色方案和可自定义颜色。**
- Implementing a non-sticky and tiny navbar so users can still see content when using magnifiers.
  **实现了一个不可粘性且小巧的导航栏，让用户在使用放大镜时仍能看到内容。**
- Using regular HTML text instead of images of text.
  使用**普通 HTML 文本代替文本图片。**
- Providing feedback directly next to the element that triggers it, and more.
  比如直接**在触发触发的元素旁边提供反馈**，还有更多。

All the mainstay Operating Systems have at least one magnifier built into them by their manufacturers:
所有主流作系统的制造商至少内置了一个放大镜：

- macOS and iOS both have Zoom. You can turn it on on macOS by going to Settings, filter by Accessibility, and then click on "Zoom". Toggle the "Use keyboard shortcuts to zoom" option to enable it.


  **macOS 和 iOS 都有 Zoom。**你可以在 macOS 上打开它，进入设置，按无障碍筛选，然后点击“缩放”。切换“使用键盘快捷键来缩放”选项来启用它。

  - You can turn it on on iPhone through *Settings > Accessibility > Zoom*.
    你可以在 iPhone 上通过*设置 > 可访问性 > Zoom* 开启。

- Android devices have Magnification. To turn it on, go to *Settings > Special Function > Accessibility> Magnification*. Since this may vary from device to device, you can search for "Magnification" on the settings homepage to access it.
  安卓设备有放大功能。要开启它，请进入*设置 > 特殊功能 > 可访问性> 放大。* 由于不同设备可能不同，你可以在设置主页搜索“放大”来访问。
- Windows has Magnifier. You can use it by going to *Settings > Ease of Access > Magnifier*.
  Windows 有放大镜Magnifier。你可以通过*设置 > 访问便利性 > 放大镜*来使用它。
- The magnifiers for Linux operating systems vary. It is either Zoom or Magnifier.
  Linux 作系统的放大镜各不相同。它要么是 Zoom，要么是放大镜。

Apart from the ones built into operating systems, some useful third party screen magnifiers are:
除了作系统内置的放大镜外，还有一些有用的第三方屏幕放大镜：

- ZoomText for Windows. Windows 版 ZoomText。
- ClaroView for both macOS and Windows.
  ClaroView 适用于 macOS 和 Windows。
- iZoom for Windows. Windows 版 iZoom。
- Zoomify - Screen Magnifier for macOS.
  Zoomify——macOS 版的屏幕放大镜。
- LunarPluse for Windows. Windows 版 LunarPluse。
- Loupe for macOS. macOS 版的放大镜。

### 6、语音识别软件的用途是什么？ Voice Recognition Software

Voice recognition software helps people with disabilities interact with computers and other digital devices. Let's discuss what voice recognition software is and the role it plays in digital inclusion.
**语音识别软件帮助残障人士与计算机及其他数字设备互动**。让我们来讨论什么是语音识别软件，以及它在数字包容中的作用。

In the context of accessibility, voice recognition tools let people with disabilities use their voice to pass commands to perform various tasks instead of using traditional input devices like keyboards and mice. This includes writing emails and other documents, surfing the net, and controlling smart home devices.
**在无障碍领域，语音识别工具让残障人士能够用声音传递指令，执行各种任务，而非使用传统的输入设备如键盘和鼠标**。这包括**写邮件和其他文档、上网以及控制智能家居设备。**

Because voice recognition software tools eliminate the need for physical interaction, they empower people with disabilities with significant independence and control over their environment.
**由于语音识别软件工具消除了对身体互动的需求**，**它们赋予残障人士对环境的高度独立性和控制权**。

Here are the specific people who may find voice recognition software significantly helpful:
**以下是可能觉得语音识别软件非常有帮助的具体人群**：

- People with visual impairments, including those with low-vision or blindness.
  包括**低视力或失明者在内的视力障碍者。**
- Individuals with mobility impairments, such as limited use of hands and arms or conditions like arthritis and carpal tunnel syndrome.
  **行动不便的个体，如手部和手臂使用受限，或关节炎、腕管综合征等疾病。**
- Those recovering from hand or arm injuries.
  那些正在**从手部或手臂伤势中恢复的人。**
- Individuals with cognitive disorders, like memory issues or attention deficit disorders.
  **患有认知障碍的人，比如记忆问题或注意力缺陷障碍。**
- Elderly individuals who might find it easier to use voice commands.
  **老年人可能觉得使用语音命令更方便。**

Note that people with disabilities are not the only ones who use voice recognition technology. Law enforcement agencies, gamers, drivers, and busy professionals also use voice recognition tools.
**请注意，使用语音识别技术的并非只有残障人士。执法机构、玩家、司机和繁忙的专业人士也会使用语音识别工具。**

A few examples of voice recognition software that allows people to interact with their computer include Voice Control for macOS/iOS, Voice Access for Android, and Windows Speech Recognition for Windows (referred to as Voice Access in the most recent versions of Windows). Dragon by Nuance is a popular third-party voice recognition software for Windows.
**一些允许用户与电脑交互的语音识别软件示例包括 macOS/iOS 的语音控制、Android 的语音访问以及 Windows 的语音识别（在最新版本的 Windows 中称为语音访问）**。Nuance 的 Dragon 是一款在 Windows 平台上流行的第三方语音识别软件。

### 7、有哪些常见的无障碍审计工具？Accessibility Auditing Tools 

Accessibility is a crucial yet often overlooked aspect of digital content. When making your digital content accessible, it's important to ensure it meets accessibility standards.
**数字内容是无障碍中一个关键但常被忽视的方面。在使数字内容无障碍时，确保其符合无障碍标准非常重要。**

An accessibility auditing tool is an application that helps you improve the accessibility of your digital content by reporting accessibility issues that can be easily found through automated testing. This content includes websites, web applications, and mobile apps.
**无障碍审计工具是一种通过报告可自动测试轻松发现的无障碍问题**，**帮助您提升数字内容的无障碍性**。内容包括网站、网页应用和移动应用。

It is important to note that while automated accessibility tools have a role in improving accessibility, they typically will only find about a third of all possible accessibility issues. Therefore, it is important **not to rely on them entirely** to evaluate the accessibility of your content. **Manual testing, preferably by people with disabilities, will always be required to ensure that your content is as accessible as possible.**
**需要注意的是，虽然自动化无障碍工具在提升无障碍方面发挥作用，但它们通常只能发现大约三分之一的潜在无障碍问题。**因此，重要的是**不要完全依赖他们来评估你内容的可访问性**。**手动测试，最好由残障人士进行，以确保你的内容尽可能易于获取**。

Let's look at some free tools that can help you improve the accessibility of your digital content.
**让我们来看看一些免费工具，可以帮助你提升数字内容的可访问性。**

Google Lighthouse is a popular web metric checker you can use directly within Chrome DevTools or online. This means you can check not only live websites but also locally-developed ones.
**Google Lighthouse 是一个流行的网络指标检查工具，你可以直接在 Chrome 开发者工具中使用，也可以在线使用。这意味着你不仅可以查看在线网站，还可以查看本地开发的网站。**

The metrics you can check include accessibility, SEO, best practices, and performance.
您可以查看的指标包括**无障碍、SEO、最佳实践和绩效。** include accessibility, SEO, best practices, and performance.

To use Lighthouse, open your DevTools by pressing `F12` and switching to the Lighthouse tab. Select the metrics you want to check, choose the device you want to test on, and click the "Analyze page load" button.
要使用 Lighthouse，按 `F12` 打开 DevTools，切换到 Lighthouse 标签页。选择你想检查的指标，选择你想测试的设备，然后点击“分析页面加载”按钮。

![image-20251206110135830](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206110135830.png)

![image-20251206110359394](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206110359394.png)

An accessibility score will appear after the check is complete, along with a list of any issues that need fixing.
检查完成后，将显示无障碍评分，并列出需要修复的问题。

If you want more reliable metrics, consider using the web version. The downside is that it doesn't support testing local websites. You can access the web version on `pagespeed.web.dev`.
**如果你想要更可靠的指标，可以考虑使用网页版。缺点是它不支持测试本地网站。你可以在 `pagespeed.web.dev` 访问网页版。**

WAVE is another reliable accessibility checker you can use as a Chrome extension or on the web. All you need to do is enter the URL of your website and a comprehensive accessibility report will be generated for you. This report includes accessibility features implemented, ARIA, and contrasts.
**WAVE 是另一个可靠的无障碍检查工具，**你可以**作为 Chrome 扩展或网页上使用**。您**只需输入网站的网址，系统就会生成一份全面的无障碍报告。本报告包含已实现的无障碍功能、ARIA 及对比。**

The IBM Equal Accessibility Checker is another robust tool for improving digital content accessibility. With it, you can scan your websites for accessibility issues and generate a detailed report.
**IBM 平等无障碍检查器IBM Equal Accessibility Checker是提升数字内容无障碍性的另一强大工具。**通过它，您**可以扫描网站的无障碍问题，并生成详细报告。**

You can use it as a Chrome extension or Firefox add-on.
**你可以把它当作 Chrome 扩展或 Firefox 插件使用。**

To use the IBM Accessibility Checker as a Chrome extension, download it from the Chrome web store. Open your Devtools by pressing `F12` and selecting the "Accessibility Checker" tab located in the Elements panel. Click the scan button to start the check and a report will be generated for you. You can export the report as a spreadsheet and an HTML file by clicking the "Export XLS" button.
**要将 IBM 无障碍检查器作为 Chrome 扩展使用，请从 Chrome 网页商店下载。按 `F12`，选择元素面板中的“无障碍检查器”标签，打开你的开发工具。点击扫描按钮开始检查，报告将为您生成。你可以点击“导出 XLS”按钮，将报告导出为电子表格和 HTML 文件。**

Please keep in mind, while these automated tools help you make your content more accessible, a perfect score from any of them does not mean that your content is entirely accessible. The range of issues that these tools test for is limited, and manual testing will always be needed to ensure a more accessible experience for everyone.
**请记住，虽然这些自动化工具能帮助你让内容更易获取，但无论获得哪一个都得满分，并不意味着你的内容完全可访问。**这些工具测试的问题范围有限，**始终需要手动测试以确保每个人都能获得更便捷的体验。**

### 8、合适的标题层级结构如何影响无障碍性？Proper Heading Level Structure

ou previously learned about proper heading level structure. Now, you will learn how a good heading structure affects accessibility.
你之前学过正确的标题层级结构。**现在，你将学习一个良好的标题结构如何影响无障碍性。**

Proper use of headings creates a visual hierarchy for users to navigate and understand your web page. Using a logical heading hierarchy allows screen reader users to understand the structure of your content and navigate your content quickly. Creating appropriate heading text that accurately describes the content that follows helps everyone find the information they need on your site. As an additional benefit, well-formed headings may also improve the SEO of your site.
**正确使用标题为用户创建视觉层级结构，帮助用户导航和理解你的网页。**使用**逻辑标题层级结构可以让屏幕阅读器用户理解内容结构并快速浏览内容**。**创建准确描述后续内容的恰当标题文本**，**有助于每个人在你的网站上找到所需信息**。**作为额外好处，结构良好的标题也能提升你网站的 SEO**。

Here is a basic example:
这里有一个基本例子：

```html
<h1> Music Store Page</h1>

<h2>Featured Albums</h2>
<p>Check out our featured albums below:</p>
```

Think of headings as the foundation of your site. Without a good foundation, the accessibility of your content will suffer.
把标题看作是你网站的基础。没有良好的基础，内容的可访问性将受到影响。

Let's look at how you can make your web projects friendly for people who use assistive technologies by using headings correctly.
让我们看看如何通过正确使用标题，使使用辅助技术的人更友好地使用网页项目。

Headings, ranging from `h1` to `h6`, create a navigational structure for screen reader users. Screen readers can list all headings on a page, allowing users to jump directly to the sections they need. So, correctly arranging headings is important for helping these users avoid unnecessary content and finding the information they are looking for quickly.
标题范围从 `h1` 到 `h6`，**为屏幕阅读器用户创建导航结构。屏幕阅读器可以列出页面上的所有标题，方便用户直接跳转到所需章节。**因此，正确排列标题对于帮助这些用户避免多余内容、快速找到所需信息非常重要。

<h1>I am an h1 heading</h1>
<h2>I am an h2 heading</h2>
<h3>I am an h3 heading</h3>
<h4>I am an h4 heading</h4>
<h5>I am an h5 heading</h5>
<h6>I am an h6 heading</h6>

```html
<h1>I am an h1 heading</h1>
<h2>I am an h2 heading</h2>
<h3>I am an h3 heading</h3>
<h4>I am an h4 heading</h4>
<h5>I am an h5 heading</h5>
<h6>I am an h6 heading</h6>
```

People with partial sight or cognitive disabilities need to process information quickly and easily to reduce cognitive load.
**部分视力或认知障碍者需要快速且轻松地处理信息以减轻认知负担。**

While proper arrangement of headings is important, it is also necessary to make heading texts clear and descriptive.
**虽然标题的正确排列很重要，但同样需要使标题文本清晰且具描述性。**

Here are some key practices to follow to use headings properly:
**以下是正确使用标题的一些关键做法：**

- Use headings in a hierarchy that reflects clear organization. For example, the page title should be an `h1`, major sections should be introduced with `h2` headings, subsections with `h3` , and so on, down to `h6`.
  使用能体现清晰组织的层级标题。**例如，页面标题应为 `h1`，主要章节应以 `h2` 标题引入，子章节以 `h3` 为标题，依此类推，直到 `h6`。**
- Don't skip from `h1` to `h3`, or from `h2` to `h4`, and so on.
  **不要从 `h1` 跳到 `h3`，或者从 `h2` 跳到 `h4`，依此类推。**
- Use clear and descriptive text that summarizes the content that follows each heading.
  **使用清晰且描述性强的文字，总结每个标题后的内容。**
- Don't use a heading in isolation – some content must follow the heading.
  **不要单独使用标题——部分内容必须跟随标题。**
- Use appropriate headings where necessary instead of formatting text to look like headings.
  **必要时使用合适的标题，而不是让文本看起来像标题。**
- Each page should have a single `h1` element representing the main topic or title.
  **每页应有一个代表主要主题或标题的 `h1` 元素。**

Here's a basic markup that represents how you should use headings on a page:
这里有一个基本的标记，说明你应该如何在页面上使用标题：

```html
<!-- Page title -->
<h1>What is HTML</h1>

<!-- First section -->
<section>
  <h2>Introduction to HTML</h2>
  <p>
    HTML stands for HyperText Markup Language. It is the standard language for
    creating web pages.
  </p>
</section>
<!-- Second section -->
<section>
  <h2>History of HTML</h2>
  <p>HTML began to take shape in the early 90s</p>
  <h3>Origins</h3>
  <p>
    HTML was created by Tim Berners-Lee in 1991. It has evolved significantly
    over the years.
  </p>
</section>
```

<img src="C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206112018016.png" alt="image-20251206112018016" style="zoom:33%;" />

### 9、※Debug a Coding Journey Blog Page※

![image-20251206181416204](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206181416204.png)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Camperbot's Blog</title>
</head>
<body>
  <h1>Welcome to Camperbot's Blog</h1>

  <nav>
    <h2>Navigation</h2>
    <ul>
      <li><a href="#post1">My Journey</a></li>
      <li><a href="#post2">Accessibility</a></li>
      <li><a href="#post3">Next Steps</a></li>
    </ul>
  </nav>

  <main>
    <article>
      <h2 id="post1">My Journey Learning to Code</h2>
      <p>I started learning to code a few months ago and it's been a wild ride!</p>
      
      <h3>Early Challenges</h3>
      <p>At first, syntax was really confusing.</p>
      
      <h3>Breakthroughs</h3>
      <p>Eventually things started to click.</p>
    </article>

    <article>
      <h2 id="post2">Accessibility Matters</h2>
      <p>Today I learned that not everyone uses the web the same way I do.</p>

      <h3>Screen Readers</h3>
      <p>These tools help visually impaired users browse websites.</p>
    </article>

    <article>
      <h2 id="post3">What's Next?</h2>
      <p>I'm excited to dive into JavaScript and build interactive features!</p>

      <h3>Coming soon: My first JavaScript project!</h3>
      <p>Stay tuned for some exciting interactive blog features.</p>
    </article>
  </main>
  <footer>
    <h2>Contact Me</h2>
    <p>Email me at <a href="mailto:camperbot@blog.io">camperbot@blog.io</a></p>
  </footer>
</body>
</html>
```

## 二、无障碍图表

### 1、表格无障碍的最佳实践是什么？

When we see a table, we immediately start making visual associations between the data and the headers.
当我们看到一个表格时，会**立即开始将数据与头部进行视觉关联。**

For example, let's say we have a table representing our pets. We have two dogs and two cats and the table is showing us their names and ages. While a sighted person may be able to understand the relationships in this table, making the connections between the values and the headers is much harder for people who use screen readers to navigate the table.
举个例子，假设我们有一张代表宠物的表格。我们有两只狗和两只猫，表格上显示着它们的名字和年龄。虽然有视力的人可能能理解表格中的关系，但**对于使用屏幕阅读器导航的人来说，建立值与页头之间的联系要困难得多。**

As a web developer, you are in charge of creating these associations and structuring your HTML markup in a way that is also easy for screen reader users to interpret.
**作为网页开发者，你负责创建这些关联，并以屏幕阅读器用户易于理解的方式构建 HTML 标记。**

So, let's see how you can create accessible tables that everyone can understand. The first best practice that we will cover is using table caption. With the `caption` element, you can write the caption (or title) of a table, so users, especially those who use assistive technologies, can quickly understand the table's purpose and content. You should place the `caption` element immediately after the opening tag of the `table` element. This way, screen readers and other assistive technologies can provide more context by announcing the caption before reading the content.
那么，让我们看看如何创建所有人都能理解的无障碍表格。我们将介绍的**第一个最佳实践是使用表格说明**。通过`标题`caption元素，你可以为表格写出标题（或标题），这样用户，尤其是使用辅助技术的用户，可以快速理解表格的目的和内容。你应该把`说明`元素放在`表格`元素的开头标签之后。这样，屏幕阅读器和其他辅助技术可以通过在阅读内容前先宣布字幕，提供更多上下文。

```html
<table>
  <caption>Our Pets</caption>
  <!-- Table Rows and Columns -->
</table>
```

Now let's talk about row and column headers. Headers are special cells, typically found at the start of a row or column, that describe the type of data stored in the row or column. You can define a row or column header with the table header element, `th`.
现在我们来说说行头和列头。头部是特殊的单元格，通常位于行或列的开头，用来描述该行或列中存储的数据类型。你可以用表头元素 `th` 定义行头或列头。

For example, the code below creates a table for two pets. Every row has a row header (the name of the pet) and every column has a column header, which describes what the data in the column represents (age and type).
例如，下面的代码为两只宠物创建了一个表格。每一行都有行头（宠物的名称），每列都有一列头，描述列中数据代表的（年龄和类型）。

```html
<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <!-- Column Headers -->
      <th>Name</th>
      <th>Age</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Nora</th> <!-- Row Header -->
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th>Gino</th> <!-- Row Header -->
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>
```

<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <!-- Column Headers -->
      <th>Name</th>
      <th>Age</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Nora</th> <!-- Row Header -->
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th>Gino</th> <!-- Row Header -->
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>

Notice that the above code has a `caption` element immediately after the opening `table` element. Then, inside the table head (`thead`) element, it has the column headers (`Name`, `Age`, and `Type`). In the second and third rows, inside the table body (`tbody`) element, we find the data for each one of our pets. The names of the pets are the row headers because they are inside table header elements (`th`).
请注意，上述代码在开头`表格`元素之后紧接着有一个`说明caption`元素。然后，在表头（`thead`）元素内，包含列头（` 名称 `、` 年龄`和`类型 `）。在第二和第三行，在表格正体（`tbody`）元素内，我们找到了每只宠物的数据。宠物的名称是行头，因为它们位于表头元素（`th`）内。

Associating the data cells with their corresponding headers is also very important for screen readers. The `scope` attribute determines if a header is a row header or a column header. Screen readers may guess this correctly from the table's structure, but it's usually recommended to explicitly indicate the `scope` to ensure clarity.
**将数据单元格与其对应的头关联起来对屏幕阅读器也非常重要。` 作用域scope`属性决定一个头是行头还是列头。**屏幕阅读器可能从表格结构中正确猜测，但通常建议明确指出scope`范围`以确保清晰。

The `scope` attribute has four possible values. The two you will use most often are `col` for column and `row` for row. In the code below, you can see that we added the `scope` attribute to the column and row headers. The three column headers (`Name`, `Age`, and `Type`) have a `scope` of `col`, column.
`作用域`scope属性有四个可能的值。你最常用的两个是`列用 col` `和行`raw用行。在下面的代码中，你可以看到我们在列和行的头部添加了 `scope` 属性。三个列头（` 名称 `、` 年龄`和`类型 `）的`范围`为 `col`、column。

The two row headers (`Nora` and `Gino`) have a `scope` of `row`.
两个行头（`Nora` 和 `Gino`）都有 `行``的范围 `。

```html
<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <!-- Now they have scope -->
      <th scope="col">Name</th>
      <th scope="col">Age</th>
      <th scope="col">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Nora</th>
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th scope="row">Gino</th>
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>
```

<table>
  <caption>Our Pets</caption>
  <thead>
    <tr>
      <!-- Now they have scope -->
      <th scope="col">Name</th>
      <th scope="col">Age</th>
      <th scope="col">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Nora</th>
      <td>5</td>
      <td>Dog</td>
    </tr>
    <tr>
      <th scope="row">Gino</th>
      <td>2</td>
      <td>Cat</td>
    </tr>
  </tbody>
</table>

If a column or row header spans across multiple cells, the `scope` will also be applied to each one of the cells individually. Here's an example of that:
如果一个列或行头跨越多个单元格，作用`域`也会单独应用到每个单元格。举个例子：

```html
<table>
  <tbody>
    <tr>
      <td></td>
      <th scope="col">Name</th>
      <th scope="col">Age</th>
    </tr>
    <tr>
      <th rowspan="2" scope="row">Dogs</th>//rowspan=2管理2行
      <th scope="row">Nora</th>
      <td>5</td>
    </tr>
    <tr>
      <th scope="row">Gino</th>
      <td>2</td>
    </tr>
    <tr>
      <th rowspan="2" scope="row">Cats</th>
      <th scope="row">Lulu</th>
      <td>10</td>
    </tr>
    <tr>
      <th scope="row">Elizabeth</th>
      <td>6</td>
    </tr>
  </tbody>
</table>
```



<table>
  <tbody>
    <tr>
      <td></td>
      <th scope="col">Name</th>
      <th scope="col">Age</th>
    </tr>
    <tr>
      <th rowspan="2" scope="row">Dogs</th>
      <th scope="row">Nora</th>
      <td>5</td>
    </tr>
    <tr>
      <th scope="row">Gino</th>
      <td>2</td>
    </tr>
    <tr>
      <th rowspan="2" scope="row">Cats</th>
      <th scope="row">Lulu</th>
      <td>10</td>
    </tr>
    <tr>
      <th scope="row">Elizabeth</th>
      <td>6</td>
    </tr>
  </tbody>
</table>

In this table, the cell with `Nora`'s age (`5`) will have one column header (`Age`) and two row headers (`Dogs` and `Nora`). `Gino`'s age (`2`) will also have one column header (`Age`) and two row headers (`Dogs` and `Gino`).
在表中，带有 `Nora` 年龄（`5`）的单元格将有一个列头（` 年龄 `）和两个行头（`Dogs` 和 `Nora`）。`Gino` 的年龄（`2`）也会有一个列头（` 年龄 `）和两个行头（`Dogs` 和 `Gino`）。

However, some screen readers may not be able to interpret tables with complex structures, so you should also try to flatten the table as much as possible to avoid row and column headers that span across multiple cells.
**不过，有些屏幕阅读器可能无法解释结构复杂的表格，因此你也应尽量将表格平整，以避免跨越多个单元格的行列头。**

Your goal should always be to make sure users can access this information, even if their screen readers can handle complex table structures.
**你的目标始终是确保用户能够访问这些信息，即使他们的屏幕阅读器能处理复杂的表格结构。**

Now, for cell width, it's recommended to avoid using fixed values. You should use relative values instead, like percentages. Also, try to avoid defining cell height. This will allow users to adjust the text size to fit their needs.
**关于单元宽度，建议避免使用固定值。**你应该**用相对数值，比如百分比。**另外，**尽量避免定义单元高度。这将允许用户根据自身需求调整文字大小。**

And finally, you should let the browser determine the table width whenever possible, to reduce the need for horizontal scrolling.
最后，**尽可能让浏览器自行决定表格宽度，减少横向滚动的需求。**

HTML tables are essential for presenting structured data in an accessible and understandable format. By following these accessibility guidelines, you can create tables that are easy to understand for everyone.
**HTML 表格对于以易于理解的格式呈现结构化数据至关重要。遵循这些无障碍指南，你可以创建对所有人都易于理解的表格。**

### 2、为什么输入Inputs必须有相应的标签？

Labels on input fields might seem like small details, but they play a crucial role in making forms easier for everyone to use.
**输入字段上的标签看似细节，但它们在让表格更方便所有人使用中起着关键作用。**

Labels help people with disabilities, make forms more user-friendly for everyone, and ultimately improve form conversion rates.
**标签帮助残障人士，使表格对所有人更友好，最终提高表格转换率。**

Let's dive into why adding labels to input elements is important for accessibility and usability.
**让我们深入探讨为何在输入元素中添加标签对无障碍和可用性至关重要。**

Screen readers often rely on labels to describe the purpose of input fields. In order for this to work properly, the label must be programmatically associated with the `input`. While there are several ways to do that, the most common is to use the HTML `label` element.
**屏幕阅读器通常依赖标签来描述输入字段的目的。**为了让这个功能正常工作，**标签必须与`输入`程序关联。**虽然有多种方法，但最常见的是使用 HTML `标签`元素。

Here's how to associate a `label` with an `input`:
以下是将`标签`与`输入`关联的方法：

```html
<form>
   <label for="name">Your Name</label>
   <input type="text" id="name" />
</form>
```

<form>
   <label for="name">Your Name</label>
   <input type="text" id="name" />
</form>

In this example, the `for` attribute of the `label` element is associated with the `id` of the `input` element. This connection allows screen readers to announce the `label` when the `input` is in a focused state, allowing screen reader users to understand the purpose of the `input`.
**在这个例子中，` 标签`元素的 `for` 属性与`输入`元素的 `ID` 相关联。这种连接使屏幕阅读器在`输入`处于聚焦状态时能够宣布`标签 `，使屏幕阅读器用户能够理解`输入`的目的。**

Associating labels with all input fields also benefits SEO. With proper labels, search engines will understand the page content better, leading to a positive impact on the page search rankings.
将标签与所有输入字段关联起来也有利于 SEO。**有了合适的标签，搜索引擎将更好地理解页面内容，从而对页面搜索排名产生积极影响。**

But it is important to understand that you're making content for humans, not search engines. So, you should make sure the labels are as clear and descriptive as possible.
**但重要的是要明白，你制作的内容是为人类而非搜索引擎。因此，你应确保标签尽可能清晰且具描述性。**

### 3、※Build a Tech Conference Schedule Table 技术会议议程表※

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tech Conference 2025 Schedule</title>
</head>
<body>
  <h1>Tech Conference 2025 Schedule</h1>

  <table>
    <caption>Schedule by Track and Time</caption>

    <thead>
      <tr>
        <th scope="col">Time</th>
        <th scope="col">Track A</th>
        <th scope="col">Track B</th>
        <th scope="col">Track C</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <th scope="row">9:00 AM</th>
        <td>Keynote: Tech Future</td>
        <td>Intro to Web Dev</td>
        <td>UX for All</td>
      </tr>

      <tr>
        <th scope="row">10:00 AM</th>
        <td>Accessibility Deep Dive</td>
        <td>CSS for Beginners</td>
        <td>Inclusive Design Principles</td>
      </tr>

      <tr>
        <th scope="row">11:00 AM</th>
        <td colspan="3">Break</td>
      </tr>

      <tr>
        <th scope="row">11:30 AM</th>
        <td>AR/VR in Education</td>
        <td>JavaScript Fundamentals</td>
        <td>Design Systems at Scale</td>
      </tr>

      <tr>
        <th scope="row">12:30 PM</th>
        <td colspan="3">Lunch Break</td>
      </tr>

      <tr>
        <th scope="row">2:00 PM</th>
        <td>Voice UI Workshop</td>
        <td>Git & GitHub Essentials</td>
        <td>Color & Contrast in UI</td>
      </tr>
    </tbody>
  </table>
</body>
</html>![image-20251206184307548](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206184307548.png)
```

## 三、Introduction to ARIA介绍ARIA

### 1、WAI-ARIA 的目的是什么？它是如何运作的？

Making static content accessible can be relatively straightforward, but dynamic content can be more challenging. This is where WAI-ARIA comes in.
**让静态内容变得可访问相对简单，但动态内容可能更具挑战性。这正是 WAI-ARIA 发挥作用的地方。**

Let's look at what WAI-ARIA is, its purpose, how it works, and some examples.
让我们来看看 WAI-ARIA 是什么，它的目的、工作原理以及一些例子。

WAI-ARIA stands for Web Accessibility Initiative - Accessible Rich Internet Applications. It's a specification that enhances accessibility for dynamic content and UI (User Interface) components.
**WAI-ARIA 代表 Web Accessibility Initiative（网络无障碍倡议） - Accessible Rich Internet Applications（可访问丰富互联网应用）。这是一个增强动态内容和界面（UI）组件可访问性的规范。**

Note that WCAG and WAI-ARIA are not the same. WCAG provides general guidelines for web accessibility, while WAI-ARIA offers specific rules for making dynamic and interactive content accessible for users of assistive technologies.
请注意，WCAG 和 WAI-ARIA 并不相同。**WCAG 提供了网络无障碍的通用指南，而 WAI-ARIA 则提供了使动态和交互内容对辅助技术用户可访问的具体规则。**

So, the primary purpose of WAI-ARIA is to improve accessibility for dynamic content and UI components that do not have native HTML equivalents.
**因此，WAI-ARIA 的主要目的是提升动态内容和界面组件的可访问性，这些组件没有原生 HTML 对应物。**

WAI-ARIA works by introducing a set of attributes you can add to HTML elements to provide additional semantic information. These attributes are categorized into roles, states, and properties.
**WAI-ARIA 通过引入一组属性来添加到 HTML 元素中，以提供额外的语义信息。这些属性被分类为角色、状态和属性。**

ARIA role defines the purpose of an element within a website or web app. Here is an example of setting the role to `button` for a `div` element.
**ARIA 角色定义了网站或网页应用中元素的目的。这里有一个将 `div` 元素角色role设置为`按钮button`的示例。**

```html
<div role="button">Click Me</div>
```

By doing this you are indicating to assistive technology that the element is a button. Roles do not provide any functionality however. Merely giving this `div` a `role` of `button` will not make it act like a button. To make it look and behave like a button you would need to use CSS and JavaScript to get the desired result.
**这样做就是在向辅助设备表明该元件是一个按钮。**然**而，角色本身并未提供任何功能**。仅仅给这个 div 一个button按钮的角色role**并不会让它真正像个按钮**。**要让它看起来像按钮，你需要用 CSS 和 JavaScript 来达到想要的结果**。

Here is an example of using HTML, CSS and JavaScript to create a custom `button` element.
这里有一个使用 HTML、CSS 和 JavaScript 创建自定义`按钮`元素的示例。

**NOTE**: Don't worry about trying to understand the CSS and JavaScript code. You will learn those

```
HTML:
<link href="styles.css" rel="stylesheet">
<div id="custom-btn" role="button">Click Me</div>
<script src="index.js"></script>

CSS:
#custom-btn {
  display: inline-block;
  padding: 0.4em 1em;
  font-size: 1rem;
  font-family: sans-serif;
  color: buttontext;
  background-color: buttonface;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  user-select: none;
  text-align: center;
}

#custom-btn:focus {
  outline: 2px solid Highlight;
  outline-offset: 2px;
}

#custom-btn:active {
  background-color: #ddd;
}

JAVASCRIPT:
const button = document.getElementById("custom-btn");

button.addEventListener("click", () => {
  alert("Button clicked!");
});

button.addEventListener("keydown", (e) => {
  if (e.key === "Enter" || e.key === " ") {
    e.preventDefault(); 
    button.click();
  }
});
```

It is always better to use the native `button` or `input` element with `type="button"` instead.
**最好还是使用带有 `type=“button”` 的本地`按钮BUTTON`或`输入`INPUT元素。**

ARIA properties provide additional details about elements. For example, the `aria-labelledby` property lets you connect an element to a specific label:
**ARIA 属性提供了关于元素的额外细节。例如，`aria-labelledby` 属性允许你将元素连接到特定的标签：**

```html
<h2 id="header-id">About freeCodeCamp</h2>
<button id="button-id" aria-labelledby="header-id button-id">Learn More</button>
```

This will make the elements understandable and navigable for users of assistive technologies.
**这将使辅助技术用户能够理解和导航这些元素。**

To get the best out of WAI-ARIA, try to stick with native HTML whenever possible since it generally provides more accessibility out of the box.
**为了充分利用 WAI-ARIA，尽量坚持使用原生 HTML，因为它通常开箱即用，提供更多无障碍性。**

Use WAI-ARIA only when HTML falls short, and don’t forget to test with assistive technologies like screen readers, or have people with disabilities test your work. Also, make sure your WAI-ARIA states and properties update with the content in real time. Avoid overusing ARIA, as it can often be confusing.
只有在 HTML 不合格时才使用 WAI-ARIA，别忘了用屏幕阅读器等辅助技术测试，或者让残障人士帮你测试作品。另外，**确保你的 WAI-ARIA 状态和资产实时更新内容**。**避免过度使用 ARIA，因为它常常会让人感到困惑**。

### 2、什么是 ARIA roles？

**NOTE**: Some of these interactive examples might include CSS and JavaScript code. Don't worry about trying to understand the code. The previews are there to help illustrate some of the main points discussed in the lesson. To see the previews, you will need to enable the interactive editor.
**注意** ：这些交互式示例中可能包括 CSS 和 JavaScript 代码。别担心去理解代码。预览的目的是帮助说明课程中讨论的一些主要要点。要查看预览，你需要启用交互式编辑器。

ARIA stands for Accessible Rich Internet Applications.
ARIA 代表可访问富互联网应用（Accessible Rich Internet Applications）。

ARIA roles specify the semantic meaning of HTML elements. They're essential for making web content accessible to people who use assistive technologies, like screen readers.
**ARIA 角色roles指定了 HTML 元素的语义含义。它们对于让使用辅助技术（如屏幕阅读器）的人能够访问网页内容至关重要。**

HTML has semantic and non-semantic elements, based on whether they convey meaning about their content.
HTML 有语义和非语义元素，取决于它们是否传达了内容的含义。

Many semantic HTML elements already have an ARIA role assigned by default. For example, the `button` element has a default ARIA role of `button`.
**许多语义 HTML 元素默认已分配了 ARIA role角色。例如，` 按钮BUTTON`元素在 ARIA role中默认扮演`按钮BUTTON `。**

```html
<button>Example button</button>
```

<button>Example button</button>

But non-semantic elements don't have a role. For example, screen readers will not know how to interpret the purpose of a div if you don't specify its role explicitly.
**但非语义元素没有作用。例如 ，如果不明确指定 div 的作用，屏幕阅读器就无法理解其目的。**

```html
<div>
  <!-- more elements go here -->
</div>
```

To specify the ARIA role of an element, you just need to add the role attribute, like this role="ARIA role", where value is the name of a role in the ARIA specification.
**要指定元素的 ARIA 角色ROLE，只需添加角色ROLE属性，比如这个角色=“ARIA role”，其中 value 是 ARIA 规范中角色名称。**

Here is an example of using the role attribute with a value of "alert":
**以下是使用角色Role属性并设置 “alert” 值的示例：**

```css
HTML：
<link rel="stylesheet" href="styles.css">

<div class="alert" id="exp-warning" role="alert">
  <span class="hidden">Your log in session will expire in 3 minutes.</span>
</div>

CSS：
.alert {
  background-color: #fff3cd;
  border: 1px solid #ffeeba;
  color: #856404;
  padding: 1em;
  margin-top: 1em;
  border-radius: 4px;
  font-weight: bold;
}

.alert span {
  display: inline-block;
}
```

It is important to note that specifying a role on an element only does one thing: It informs assistive technology of the purpose of the element. It does not add any functionality or behavior to the element. If people expect a role to behave a certain way, it is up to you, the developer, to add that expected behavior.
**需要注意的是，指定元素角色只做一件事：它向辅助技术机构传达该元素的用途。它不会为该元素添加任何功能或行为。**如果**有人期望某个角色以某种方式表现，那就得你——开发者——添加那个预期的行为。**

For example, adding a role of button to a div does not automatically make it clickable with a mouse or usable with a keyboard. It is the responsibility of the developer to add the expected behavior that allows the div to act like a button, and in most cases, it is just better to use the button element.
例如，**给 div 添加按钮Button角色Role并不会自动让它用鼠标点击或用键盘使用**。**开发者有责任添加预期行为，使 div 能像按钮一样工作，在大多数情况下，使用按钮元素更好。**

There are six main categories of ARIA roles:

#### ARIA ROLES主要分为六大类：

- Document structure roles
  **文档结构角色**
- Widget roles **控件角色**
- Landmark roles **标志性角色**
- Live region roles **现场地区角色**
- Window roles **窗口角色**
- And Abstract roles **以及抽象角色**

Let's take a look at them in more detail.
让我们更详细地看看它们。

Document structure roles define the overall structure of the web page. With these roles, assistive technologies can understand the relationships between different sections and help users navigate the content.
**文档结构角色定义了网页的整体结构。通过这些角色，辅助技术可以理解不同板块之间的关系，帮助用户导航内容。**

However, most of the document structure roles are not used in modern web development because browsers already support equivalent semantic HTML elements, which should be prioritized whenever possible.
**然而，大多数文档结构角色在现代网页开发中并未被使用，因为浏览器已经支持等效的语义 HTML 元素，这些元素应尽可能优先处理。**

You should specify the roles that don't have an equivalent semantic element. For example: toolbar, tooltip, feed, math, presentation, none, and note.
**你应该指定哪些角色没有等价的语义元素。例如： 工具栏 、 提示 、 信息流 、 数学 、 演示 、 无和备注 。toolbar, tooltip, feed, math, presentation, none, and note.**

There are other similar roles but these are the most commonly used ones. This is an example of a div with the math ARIA role. The div contains a mathematical equation.
还有其他类似的角色，但这些是最常用的。这是一个拥有math数学 ARIA 角色role的分部示例。div 包含一个数学方程。

![image-20251206192253808](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206192253808.png)

```css
HTML:
<link rel="stylesheet" href="styles.css">

<div role="math" aria-label="x squared + y squared = 3">
  x<sup>2</sup> + y<sup>2</sup> = 3
</div>
CSS:
.math-expression {
  font-family: "Times New Roman", serif;
  font-size: 1.2rem;
  background-color: #f4f4f4;
  border-left: 4px solid #007acc;
  padding: 0.75em 1em;
  margin-top: 1em;
  display: inline-block;
}

.math-expression sup {
  font-size: 0.8em;
}
```

You'll also notice that the div has an aria-label attribute. The value of this attribute should be a string that represents the expression.
你还会注意到 div 有一个aria-label 属性。**该属性的值应为表示表达式的字符串**。

Widget roles define the purpose and functionality of interactive elements, like scrollbars.
小部件角色定义了交互元素（如滚动条）的目的和功能。

Examples of widget roles include scrollbar, searchbox, separator (when focusable), slider, spinbutton, switch, tab, tabpanel, and treeitem.
**控件角色的例子包括滚动条scrollbar 、 搜索框searchbox 、分隔符 （可聚焦时）eparator (when focusable)、 滑块slider 、 旋转按钮spinbutton 、 开关 switch 、Tab、标签面板tabpanel和树状物品 treeitem。**

Here is an example of a searchbox:
这里有一个搜索框的示例：

![image-20251206192236402](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206192236402.png)

```CSS
html:
<link rel="stylesheet" href="styles.css">

<div class="search-container" role="search">
  <label for="searchbox" class="visually-hidden">Search</label>

  <div
    id="searchbox"
    class="searchbox"
    role="searchbox"
    aria-label="Search the site"
    tabindex="0"
    contenteditable="true">
  </div>

  <button type="button" aria-label="Submit search">Search</button>
</div>

css:
.search-container {
  display: flex;
  align-items: center;
  gap: 0.5em;
  margin-top: 1em;
}

.searchbox {
  flex: 1;
  padding: 0.5em;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1em;
  min-height: 1.5em;
}

.searchbox:focus {
  border-color: #007acc;
  outline: none;
  box-shadow: 0 0 0 2px rgba(0, 122, 204, 0.3);
}

button {
  padding: 0.5em 1em;
  background-color: #007acc;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #005fa3;
}

/* Hide visually but keep for screen readers */
.visually-hidden {
  position: absolute;
  left: -9999px;
}

```

Some of these roles have equivalent semantic elements. You should prioritize the semantic element over the role if there is one. For example, you should favor using the HTML button element over adding a role of button to a div.
**其中一些角色具有等效的语义元素。如果有语义因素，你应该优先考虑语义因素。**例如，**你应该优先使用 HTML 按钮元素，而不是在 div 中添加 button 的角色 。**

**Landmark roles classify and label the primary sections of a web page.** Screen readers use them to provide convenient navigation to important sections of a page. You should use them sparingly to keep the overall layout simple and easy to understand. Examples of landmark roles are **banner, complementary, contentinfo, form, main, navigation, region, and search**. Each of these roles has a corresponding HTML equivalent, such as **header, footer, aside, form, main, nav, section, and search**. If you use the proper HTML elements to define the sections of your page then it is not necessary to explicitly add the role attribute to these elements.
**地标角色对网页的主要部分进行分类和标注。屏幕阅读器利用它们方便地导航到页面的重要部分。**你应该适量使用它们，以保持整体布局简洁易懂。标志性角色的例子包括横幅banner 、 补充complementary、 内容信息 contentinfo、 表单form 、 主main、 导航navigation 、 区域region和搜索search 。这些角色各自有对应的 HTML 对应物，如标题 header 、 页脚 footer 、 侧边aside 、 表单 form 、 主main、 导航nav 、 部分section和搜索search 。**如果你使用正确的 HTML 元素来定义页面的各个部分，那么就不必在这些元素中明确添加角色属性。**

![image-20251206192227719](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206192227719.png)

```css
html:
<link rel="stylesheet" href="styles.css">


<div role="banner" class="site-banner">
  <h1>Accessible Web Design</h1>
  <nav>
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">Articles</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>
</div>
css:
.site-banner {
  background-color: #007acc;
  color: #fff;
  padding: 1em 1.5em;
  border-radius: 4px;
}

.site-banner h1 {
  margin: 0 0 0.5em;
  font-size: 1.5em;
}

.site-banner nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 1em;
}

.site-banner nav a {
  color: #fff;
  text-decoration: none;
  font-weight: 500;
}

.site-banner nav a:hover {
  text-decoration: underline;
}
```

**Live region roles define elements with content that will change dynamically.** This way, screen readers and other assistive technologies can announce changes to users with visual disabilities. These roles include: alert, log, marquee, status, and timer.
**Live 区域角色定义了内容会动态变化的元素。这样，屏幕阅读器和其他辅助技术可以向视障用户宣布变更。**这些角色包括： **警报 、 日志 、 显示 、 状态和计时器 。**

Here is an example of a status:
这里有一个状态示例：

![image-20251206192622941](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206192622941.png)

```css
<link rel="stylesheet" href="styles.css">

<div class="status-demo">
  <button id="update-status-btn">Check Status</button>
  <div id="status-msg" role="status" class="status-message">
    No updates yet.
  </div>
</div>

<script src="index.js"></script>
CSS
.status-demo {
  margin-top: 1em;
}

button {
  padding: 0.5em 1em;
  background-color: #007acc;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #005fa3;
}

.status-message {
  margin-top: 0.75em;
  padding: 0.75em;
  background-color: #e8f4ff;
  border: 1px solid #b3d8ff;
  border-radius: 4px;
  font-weight: 500;
}
JS
const button = document.getElementById("update-status-btn");
const statusMessage = document.getElementById("status-msg");

button.addEventListener("click", () => {
  statusMessage.textContent = "Your upload has completed successfully.";
});


```

**Window roles define sub-windows, like pop up modal dialogues.** These roles include alertdialog and dialog. Please note that it is now considered a best practice to use the HTML dialog element and its associated JavaScript methods instead of manually creating a dialog.
Window roles**窗口角色定义子窗口，如弹出式模态对话框。这些角色包括 alertdialog 和 dialog**。**请注意，现在认为使用 HTML 对话框dialog元素及其相关的 JavaScript 方法是最佳实践，而不是手动创建对话框。**

Here is an example of using a dialog role for a custom dialog:
**这里是一个使用对话角色进行自定义对话的示例：**

![image-20251206192816943](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251206192816943.png)

```css
HTML
<link rel="stylesheet" href="styles.css">

<button id="open-dialog">Open Dialog</button>

<div id="custom-dialog" role="dialog" aria-modal="true" aria-labelledby="dialog-title" class="dialog">
  <div class="dialog-content">
    <h3 id="dialog-title">Confirm Action</h3>
    <p>Are you sure you want to delete this file?</p>
    <div class="dialog-actions">
      <button id="confirm-btn">Yes</button>
      <button id="close-dialog">Cancel</button>
    </div>
  </div>
</div>

<script src="index.js"></script>

CSS
body {
  font-family: Arial, sans-serif;
  margin: 2em;
}

button {
  padding: 0.5em 1em;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  background-color: #007acc;
  color: white;
  font-size: 1em;
}

button:hover {
  background-color: #005fa3;
}

.dialog {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5); 
  justify-content: center; 
  align-items: center;   
  z-index: 1000;
}

.dialog-content {
  background-color: white;
  padding: 1.5em;
  border-radius: 8px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.5em;
  margin-top: 1em;
}

JS
const dialog = document.getElementById("custom-dialog");
const openBtn = document.getElementById("open-dialog");
const closeBtn = document.getElementById("close-dialog");
const confirmBtn = document.getElementById("confirm-btn");

openBtn.addEventListener("click", () => {
  dialog.style.display = "flex";
});

closeBtn.addEventListener("click", () => {
  dialog.style.display = "none";
});

confirmBtn.addEventListener("click", () => {
  alert("File deleted.");
  dialog.style.display = "none";
});

```

And finally, we have abstract roles. These roles help organize the document. They're only meant to be used internally by the browser, not by developers, so you should know that they exist but you shouldn't use them on your websites or web applications.
**最后，我们有抽象角色abstract roles。这些角色有助于组织文档。它们只供浏览器内部使用，开发者不使用，所以你应该知道它们的存在，但不应该在你的网站或网页应用中使用它们。**

With ARIA roles, you can create accessible and inclusive websites and web applications. They provide semantic information about the purpose and function of HTML elements.
**通过 ARIA roles，您可以创建无障碍且包容的网站和网页应用。它们提供了关于 HTML 元素目的和功能的语义信息。**

Screen readers and other assistive technologies use this information to help users understand the content of your page and set expectations for how to use it, which helps ensure that everyone can have a great user experience.
**屏幕阅读器和其他辅助技术利用这些信息帮助用户理解页面内容，并设定如何使用的期望，从而确保每个人都能获得良好的使用体验。**

### 3、aria-label和aria-labelledby属性扮演怎样的角色？

It is important to make sure that all users, including those living with disabilities, can access websites without issues.
确保所有用户，包括残障人士，都能顺利访问网站非常重要。

For people using screen readers, the `aria-label` and `aria-labelledby` attributes provide crucial information about page elements that might be unclear or invisible.
**对于使用屏幕阅读器的人来说，`aria-label` 和 `aria-labelledby` 属性提供了关于页面元素的关键信息**，这些元素可能不清晰或不可见。

Let's look at what the aria-label and aria-labelledby attributes are and the roles they play in making the web accessible to people with visual impairments and related disabilities.
让我们来看看 aria-label 和 aria-labelledby 属性是什么，以及它们在让网络对视障及相关残疾人士更友好中所扮演的角色。

You'll notice both aria-label and aria-labelledby are prefixed with aria. So what does that mean? ARIA stands for Accessible Rich Internet Applications. It's a set of attributes prefixed with aria-, which lets developers communicate the purpose of elements to assistive technologies. The aria-label attribute is an invisible label for interactive elements. It adds a text label to an element that screen readers can read.
**你会注意到 aria-label 和 aria-labelledby 都以 aria 为前缀。那这意味着什么？ARIA 代表可访问富互联网应用（Accessible Rich Internet Applications）。它是一组以 aria- 为前缀的属性**，**允许开发者向辅助技术传达元素的用途**。**ARIA 标签属性是交互元素的隐形标签。它在屏幕阅读器可以阅读的元素上添加文本标签。**

aria-label is especially useful for elements that do not have visible text but still need to be described by screen readers. For example, buttons with only icons often need aria-label to convey their purpose.

**ARIA label标签对于那些没有可见文本但仍需屏幕阅读器描述的元素尤其有用**。**例如，只有图标的按钮通常需要咏叹调标签来传达其用途。**

```html
<button aria-label="Search">
  <i class="fa-solid fa-magnifying-glass"></i>
</button>
```

n this case, a screen reader may announce this button as Search, button, even though the button only contains an icon. The aria-label attribute tells screen readers what text to use in place of the icon.
**在这种情况下，屏幕阅读器可能会将该按钮宣告为 “搜索”按钮** ，**尽管该按钮仅包含一个图标**。 **咏叹调标签属性告诉屏幕阅读器应用哪些文本替代图标**。

If the button contained the text "Search" instead of an icon, then there would be no need for the aria-label attribute as the text would provide the label for the button.
**如果按钮中包含“搜索”而非图标，那么就不需要 aria-label 属性，因为文本会为按钮提供标签。**

For input elements, the aria-label attribute provides a label directly if there isn't a visible label associated with the input.
**对于输入元素，如果输入没有可见标签，Aria-label 属性会直接提供标签。**

The aria-labelledby attribute does the exact same thing as the aria-label attribute, but instead of defining the text directly in the attribute, you use a reference to text that already exists on the page. The existing text must have an id attribute, which will be used for the reference value in the aria-labelledby attribute.
**aria-labelledby 属性的功能和 aria-label 属性完全一样**，**但你不是直接在属性里定义文本**，**而是用页面上已有的文本引用**。**现有文本必须有一个 id 属性，该属性将用于 aria-labelledby 属性中的引用值。**

```html
<input type="text" aria-labelledby="search-btn">
<button type="button" id="search-btn">Search</button>
```

In this case, the text for the button is being used as the label for the search input. Screen readers will announce the input as something like Search, edit. If you later decide you want to change the button text to Find, the label for the input will automatically be updated to the new text since it is referencing the button text. Combining multiple id values into a single aria-labelledby attribute value is also possible. Here's how that works:
**在这种情况下，按钮的文本被用作搜索输入的标签。屏幕阅读器会把输入标记为 “搜索，编辑 ”**。**如果你后来想把按钮文本改成 “查找 ”**，**输入标签会自动更新为新文本**，**因为它引用的是按钮文本**。**也可以将多个 id 值合并为单一的 ARIA 标签属性值。具体流程如下：**

```html
<div>
  <span id="volume-label">Volume</span>
  <span id="volume-details">Adjust the volume level</span>
  <input
    type="range"
    min="0"
    max="100"
    value="30"
    aria-labelledby="volume-label volume-details">
</div>
```

<div>
  <span id="volume-label">Volume</span>
  <span id="volume-details">Adjust the volume level</span>
  <input
    type="range"
    min="0"
    max="100"
    value="30"
    aria-labelledby="volume-label volume-details">
</div>

For the slider, the screen reader will look out for the content of the volume-label and volume-details elements and announce Volume Adjust the volume level.
对于滑块，**屏幕阅读器会查找卷标volume-label和卷明信息volume-details元素的内容，并宣布 Volume Adjust the volume level 。**

You've seen that both aria-label and aria-labelledby attributes help screen readers understand what elements do. So, which one should you use? Since they both provide the same functionality, either can be used, but there may be a few advantages to using aria-labelledby over aria-label:
你已经看到， aria-label和aria-labelledby属性都帮助屏幕阅读器理解元素的作用。那么，你应该用哪一个呢？由于两者都提供相同功能，任一都可以使用，但使用 aria-labelledby 相较于 aria-label 可能有一些优势：

- If someone is using a translation service to translate the content on your page, the text in an `aria-label` attribute may not always be translated.
  **如果有人使用翻译服务来翻译你页面上的内容，aria-label属性中的文本可能并不总是被翻译。**
- Using `aria-labelledby` can also help prevent a mismatch **between the visible label text and the invisible label for screen read**er users since updating the visible text will automatically update the invisible label.
  **使用 `Aria-labelledby` 还可以帮助屏幕阅读器用户避免可见标签文本与隐形标签之间的不匹配，因为更新可见文本会自动更新隐形标签。**
- `aria-labelledby` can make it much easier to programmatically create complex invisible labels consisting of multiple sources of text.
  **`Aria-Labelledby` 可以大大简化程序化创建由多个文本源组成的复杂隐形标签。**

One last note, do not use aria-label and aria-labelledby on an element at the same time. In this case, the invisible label for screen readers will always be determined by aria-labelledby and aria-label will be completely ignored.
最后一点，**不要同时在元素上使用 aria-label 和 aria-labelledby**。在这种情况下，**屏幕阅读器的隐形标签总是由 aria-labelledby 决定，而 aria-label 将完全被忽略。**

### 4、什么是“ aria-hidden”属性，它是如何运作的？

If you ever need to display content while at the same time hiding it from people who use assistive technology, like screen readers, you can use the aria-hidden attribute.
**如果你需要展示内容，同时又要对使用辅助技术（如屏幕阅读器）的人隐藏，可以使用 “aria hidden 属性”。**

You just need to add it to the HTML element that you want to hide and set its value to true, like you can see over here: aria-hidden="true".
**你只需要把它添加到你想隐藏的 HTML 元素中，并将其值设置为 true，就像这里看到的：aria-hidden=“true”。**

This attribute hides the element and all of its children from the accessibility tree, while keeping them visible on the page. Common use cases include:
**该属性隐藏该元素及其所有子节点，同时保持它们在页面上的可见性。常见的使用场景包括：**

- Icons and images that only have a decorative purpose.
  **那些仅有装饰目的的图标和图像。**
- Duplicated content. **内容重复。**

It is important to remember that aria-hidden only hides content from assistive technology, such as screen readers. If the content should be hidden from everyone, then you should not use aria-hidden to hide it. For example, a hamburger menu that is currently collapsed must be hidden from all keyboard users, not just screen reader users. In this case you could set the CSS display property to none on the menu to remove it from the DOM when it is collapsed.
**需要记住的是，ARIA 隐藏只会隐藏辅助技术（如屏幕阅读器）的内容**。**如果内容应该对所有人隐藏**，**那你就不应该用 aria-hidden 来隐藏它**。例如，当前折叠的汉堡菜单必须对所有键盘用户隐藏，而不仅仅是屏幕阅读器用户。**在这种情况下，你可以在菜单中将 CSS 显示display属性设置为none无** ，这样当 DOM 折叠时它会被移除。

You should never use aria-hidden to hide an element that is focusable with the keyboard. The aria-hidden attribute only removes the element from the accessibility tree. It does not remove it from the DOM. Thus, it will still be possible for screen reader users to tab to the element, but their screen reader will not announce the element, effectively causing them to focus on "nothing".
**你绝不应该用aria-hidden来隐藏一个可以用键盘聚焦的元素**。**Aria 隐藏属性仅会将该元素从可达性树中移除**。**它不会把它从 DOM 中移除**。**因此，屏幕阅读器用户仍然可以切换到元素，但屏幕阅读器不会宣布该元素，实际上使他们专注于“无”**。

Here's an example where we hide an icon from the accessibility tree by adding the aria-hidden attribute with a value of true.
这里有一个例子，我们通过添加带有 true 值的 aria-hidden 属性来隐藏一个图标。

We only keep the text exposed to assistive technologies to avoid any confusion that may arise from the redundancy of having both an icon and text for the same purpose.
**我们仅保留文本接触辅助技术，以避免因同时使用图标和文本而产生重复的混淆。**

**NOTE**: This interactive example includes the Font Awesome CDN so you can see the gear icon displayed in the preview window. To see the previews, you will need to enable the interactive editor.
**注意** ：这个互动示例包含了 Font Awesome CDN，所以你可以在预览窗口中看到齿轮图标。要查看预览，你需要启用交互式编辑器。

```html
<head>
  <!-- Font Awesome CDN -->
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.0/css/all.min.css"
  />
</head>

<button>
  <i class="fa-solid fa-gear" aria-hidden="true"></i>
  <span class="label">Settings</span>
</button>
```

You do not need to use aria-hidden when:
当以下情况下，你不需要使用 aria-hidden：

- The HTML element already has a hidden attribute.
- HTML 元素已经有一个隐藏hidden属性。
- The element or the element's ancestor is already hidden with display: none.
- 元素或元素的祖先已经被隐藏，显示为无display: none 。
- The element or the element's ancestor is already hidden with visibility: hidden.
- 元素或其祖先已经隐藏，显示为隐藏visibility: hidden 。

In these three cases, the element is already removed from the DOM and thus hidden from the accessibility tree, so the aria-hidden attribute is not necessary.
**在这三种情况下，元素已经从 DOM 中移除，因此隐藏在可访问性树中，因此不需要使用 aria-hidden 属性。**

As with using any ARIA attributes, you should always test with assistive technologies, and preferably having people with disabilities test your work, to make sure that it's easy to understand, even with these hidden elements.
与使用任何 ARIA 属性一样，你**应始终使用辅助技术进行测试，最好让残障人士来测试你的作品**，以**确保即使有这些隐藏元素，也能轻松理解。**

You should also know that setting aria-hidden to false will not expose the element to assistive technologies if any of its parents has this attribute set to true.
你还应该知道，**将 aria-hidden 设置为 false 并不会让该元素暴露于辅助技术，如果其任何父属性都设置为 true。**

**The aria-hidden attribute is used to hide elements from people who use assistive technology, such as screen reader users.**
**ARIA-hidden 属性用于隐藏使用辅助技术用户（如屏幕阅读器用户）的元素**。

While it can be helpful for hiding purely decorative elements and duplicated content, it should be used sparingly to avoid hindering accessibility.
**虽然它有助于隐藏纯装饰性和重复内容，但应适度使用以避免影响无障碍。**

In general, all content and functionality available on the page should also be available to people using assistive technology. The use case for aria-hidden is very narrow and should be limited primarily to making the experience cleaner for screen reader users by removing purely decorative or duplicate information. Do not use aria-hidden to hide content that you don’t think screen reader users would be interested in. Screen reader users deserve to have access to all information on the page.
**一般来说，页面上所有内容和功能也应对使用辅助技术的人开放**。**ARIA hidden隐藏的使用场景非常狭窄，主要应限于通过去除纯装饰性或重复信息，使屏幕阅读器用户体验更简洁**。**不要用 aria hidden隐藏隐藏你认为屏幕阅读器用户不会感兴趣的内容**。**屏幕阅读器用户应当访问页面上的所有信息**。

By following these best practices and testing the user experience, you can create inclusive online experiences for everyone.
通过遵循这些最佳实践并测试用户体验，你可以为所有人创造包容的在线体验。

### 5、什么是 aria-describedby属性，它是如何工作的？

The aria-describedby attribute is used to provide additional information about an element to screen reader users by referencing existing content on the page. It creates a programmatic association between the element and the content (technically referred to as an accessible description), which screen readers can use to inform users of the additional information when they interact with the element.
**aria-descriptdby 属性用于通过引用页面上已有内容，向屏幕阅读器用户提供关于元素的额外信息**。**它在元素与内容之间建立了程序化关联（技术上称为可访问描述），屏幕阅读器可以利用此关联告知用户在与元素互动时的额外信息**。

The most common use for aria-describedby is to associate instructions and error messages with form inputs. Due to the various methods screen reader users have for navigating a page, they may miss these messages when navigating between inputs. Using aria-describedby helps ensure that they will hear them.
**aria-descriptedby 最常见的用途是将指令和错误消息与表单输入关联起来**。**由于屏幕阅读器用户在浏览页面时有多种方式**，**他们在切换输入时可能会错过这些信息。使用 aria-describedby 有助于确保他们能听到这些内容**。

Let's take a look at a few examples to understand how it works. In this first example, we have a form element that accepts a password.
让我们来看几个例子，了解它是如何运作的。在这个第一个例子中，我们有一个接受密码的表单form元素。

Enable the interactive editor and type a few characters into the password input field. You will see that the password is masked in the preview window. You should also see that the password-help text remains red until you provide 8 or more characters into the input.
**启用交互式编辑器，并在密码输入栏输入几个字符。你会看到预览窗口里的密码是被遮蔽的。你还应该看到password-help文本保持红色，直到输入 8 个或以上字符。**

NOTE: This interactive example is using CSS and JavaScript to dynamically update the color for the password-help text. Don't worry about trying to understand the JavaScript code because you will learn JavaScript in future modules.
注意：本交互示例使用 CSS 和 JavaScript 动态更新密码帮助文本的颜色。别担心去理解 JavaScript 代码，因为你以后会在模块中学到 JavaScript。

```css
<link rel="stylesheet" href="styles.css">

<form>
  <label for="password">Password:</label>
  <input type="password" id="password" aria-describedby="password-help" />
  <p id="password-help">Your password must be at least 8 characters long.</p>
</form>

<script src="index.js"></script>
CSS
#password-help {
  color: red;
}
JS
const passwordEl = document.getElementById("password");
const passwordHelpText = document.getElementById("password-help");

passwordEl.addEventListener("input", (e) => { 
  const userInput = e.target.value;
  passwordHelpText.style.color = userInput.length >= 8 ? "green" : "red";
});
```

We are using a label element for the Password text and associating that with the password input field.
我们用标签 label元素来表示密码Password文本，并将其与密码输入 input字段关联起来。

We also have a paragraph element that describes the password requirements. We are using the aria-describedby attribute to associate the password input field with the password requirements in the paragraph element. When a screen reader user interacts with this input, their screen reader will announce the name of the input (Password) and may then also announce the password requirements. This is not an absolute guarantee however as some screen readers may not automatically announce the additional content, or may only announce it in specific circumstances. This is not uncommon. Each screen reader is different and handles ARIA attributes in their own way. This does not negate the use of aria-describedby, as it will benefit screen reader users in general.
我们还有一个段落元素，描述密码要求。**我们使用 aria-descriptdby 属性将密码输入input字段与段落元素中的密码要求关联起来。当屏幕阅读器用户与该输入input交互时**，**屏幕阅读器会宣布输入inputPassword名称（ 密码 ）**，**并可能宣布密码要求**。不过这并非绝对保证，因为有些屏幕阅读器可能不会自动宣布额外内容，或者仅在特定情况下才会公告。这并不罕见。每个屏幕阅读器都不同，并以各自的方式处理 ARIA 属性。这并不否定 aria-describedby 的使用，因为它对屏幕阅读器用户整体有益。

Another good use case for the aria-describedby attribute is when you have a delete button. Here is an example of a delete button followed by a message describing what will happen when the button is clicked:
**另一个很好的用例是当aria-describedby你有删除按钮时。这里是一个删除按钮button的示例，后面跟着一条描述点击按钮时发生事情的消息**：

```html
<button aria-describedby="delete-message">Delete</button>

<p id="delete-message">Warning! All deletions are permanent.</p>
```

<button aria-describedby="delete-message">Delete</button>

<p id="delete-message">Warning! All deletions are permanent.</p>

Just like in the earlier example, we associate the delete button with the message using the aria-describedby attribute. The id value and the value of the aria-describedby attribute must match.
就像前面的例子一样，我们用 aria-descriptedby 属性将删除按钮与消息关联。**id 值与 aria-describedby 属性的值必须相匹配。**

The aria-describedby attribute is a powerful attribute that can be used to help ensure that additional information about an element is provided to screen reader users when they interact with the element. It is most commonly used to associate instructions and error messages with form inputs in order to reduce the chance that screen reader users will miss these messages as they navigate the form.
**aria-descriptedby 属性是一个强大的属性，可用于确保在屏幕阅读器用户与元素互动时，能够获得关于该元素的额外信息**。**它最常用于将指令和错误信息与表单输入关联起来，以减少屏幕阅读器用户在浏览表单时错过这些信息的可能性**。

### 6、※Audio Controls※

![image-20251207073050858](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251207073050858.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Accessible Controls</title>
  </head>
  <body>

    <h1>Audio Controls</h1>

    <button type="button">Play</button>

    <div>
      <span id="volume-label">Volume</span>
      <span id="volume-description">Adjust the sound level</span>
      <input type="range" min="0" max="100" value="50"
           aria-labelledby="volume-label volume-description">
    </div>
    <button type="button">Mute</button>

  </body>
</html>
```

## 四、无障碍媒体的工作Accessible Media Elements

### 1、什么时候需要 alt 属性？有哪些好的 Alt 文本示例？

Alternative text, often abbreviated as alt text, is a brief text description of an image. It provides essential information about the image for users who cannot see it, such as people who use screen readers and other assistive technologies.
**Alternative text替代文本**，**常缩写为 alt text**，**是对图像的简短文本描述**。**它为无法看到图像的用户提供关键信息，比如使用屏幕阅读器和其他辅助技术的用户。**

It's essential for making websites accessible to people with visual disabilities.
它对于让网站对视障人士更为无障碍至关重要。

Alternative text is also used by search engines to understand images. Some browsers may also display it when an image is not loaded properly. This can happen when the image file is missing or when the user has connectivity issues. So it's helpful for many different purposes.
**搜索引擎也使用替代文本来理解图像。有些浏览器在图片加载不正确时也会显示该信息。这可能发生在图片文件缺失或用户连接问题时。所以它在很多不同方面都很有帮助。**

A person with a visual disability will not be able to know what's in the image unless it's described in the alt text. An example of bad alt text for an image of a puppy would be "A cute puppy."
**视障人士无法知道图片中的内容，除非在替代文本中有描述。一个糟糕的替代文本例子是“一只可爱的小狗”。**

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/puppy.png" alt="A cute puppy." style="zoom:50%;" />

This text is not specific enough to convey the important details of the image, like what does the puppy look like? Where is the puppy? Are there any important objects around the puppy?
**这段文字不够具体，无法传达图像中重要的细节，比如小狗长什么样？小狗在哪里？小狗周围有重要的物品吗？**

Let's improve this. An example of good alternative text would be: "A black and white puppy with an orange collar lies on its belly in the sand, looking off to the side. A bright orange ball rests near its front paws."
让我们改进一下。**一个好的替代文本示例是：“一只黑白相间的小狗，戴着橙色项圈，趴在沙子里，望向一旁。它前爪附近停着一个鲜艳的橙色球。”**

Here you can see this in HTML with an image element, the alt attribute, and a more detailed description:
这里你可以用 HTML 看到这个，包含图片元素、alt 属性和更详细的描述：

```html
<img src="puppy.png" alt="A black and white puppy with an orange collar lies on its belly in the sand, looking off to the side. A bright orange ball rests near its front paws." />
```

It is important to note that there is no one correct way to write alt text for an image. What you include in your description will depend on the context the picture is used in. For example, if the puppy picture was on a website about dog breeds, you might want to include more specifics about the physical description of the puppy and possibly ignore the fact that the puppy is at the beach playing with an orange ball. Ultimately, the alt text you use for an image should reflect the primary purpose for including the image on the page, and the information you provide should give people who can't see the image the necessary details to understand that purpose.
**需要注意的是，没有唯一正确的图片替代文本写法。你描述中包含的内容取决于图片使用的语境。例如，如果小狗照片是在关于狗品种的网站上，你可能需要更具体地描述小狗的外貌描述，并可能忽略小狗在海滩玩橙色球的事实**。**最终，你用来写图片的替代文本应反映包含该图片的主要目的，而你提供的信息应当为看不到图片的人提供理解该目的所需的细节**。

Here we have another example of a beautiful tropical resort. Let's describe it.
这里又是一个美丽的热带度假胜地的例子。让我们描述一下。

<img src="https://cdn.freecodecamp.org/curriculum/lecture-transcripts/resort.jpg" alt="Resort." style="zoom:50%;" />

An example of bad alt text for this image would be "Resort."
这张图片的一个糟糕替代文本例子是“Resort”。

This is too short and it doesn't provide enough information about the image. To improve this description, you could expand it to include the most important elements of the image:
这篇太短了，也没有提供足够的图片信息。为了更好地描述，你可以扩展它，包含图像中最重要的元素：

"Tropical resort featuring a swimming pool surrounded by palm trees and bungalows."
“热带度假村，设有被棕榈树和平房环绕的游泳池。”

You can use the alt attribute in HTML like this:
你可以在 HTML 中使用 alt 属性，比如这样：

```html
<img src="resort.png" alt="Tropical resort featuring a swimming pool surrounded by palm trees and bungalows." />
```

Now that you know what makes good and bad alt text, let's see some of the best practices.
既然你已经知道什么是好坏的替代文本，接下来让我们看看一些最佳实践。

- ou should try to keep `alt` text short. It should be detailed enough to understand the image but not so long that it becomes confusing.
  **你应该尽量保持替代文本简短。它应该足够详细以帮助理解图片，但又不能太长以免让人感到困惑。**
- You should not try to describe every little detail. Focus on the most important aspects of the image.
  **你不应该试图描述每一个细节。关注图像中最重要的方面**。
- Generally, you don't need to start with "image of" or "picture of." You can just start the description directly.
  **通常，你不需要从“图片”或“图片”开始。你可以直接开始写描述**。
- Also, if there's similar text around the image, you don't need to write it again.
  **另外，如果图片周围有类似的文字，你就不需要再写一遍**。
- It's usually recommended to end the alt text with a period for consistency.
  **通常建议在替代文本末尾加句号以保持一致性**。
- If the image is a link to another page, instead of describing the image itself, the `alt` text should describe what will happen if users click on it.
  **如果图片是指向另一个页面的链接，替代文本应描述用户点击后会发生什么**。

For example, if your website has a right arrow icon that takes the user to the next page, instead of writing an alt text that only says "right arrow", like in this example, where you can see the alt attribute with this description:
**例如，如果你的网站有一个右箭头图标，可以带用户进入下一页，而不是像这个例子中那样写一个只写“右箭头”的替代文本，你可以看到带有以下描述的 alt 属性**：

```html
<a href="about.html">
  <img src="arrow-right.png" alt="Right arrow." />
</a>
```

You should write something like this instead, where the alt text describes what will happen if users clicks on the image. They will go to the next page.
**你应该写类似这样的内容， 替代文本描述用户点击图片时会发生什么。他们会跳到下一页。go to the next page**

```html
<a href="about.html">
  <img src="arrow-right.png" alt="Go to next page." />
</a>
```

Only images that convey important information should have alt text. If an image is only used for decorative purposes, it should have null (empty) alt text, so it can be ignored by screen readers and other assistive technologies.
**只有传达重要信息的图片才应该有替代文本**。**如果图像仅用于装饰用途，应使用空文本**， **以便屏幕阅读器及其他辅助技术能忽略**。

Here is an example of an empty `alt` attribute is empty:
这里有一个空 `alt` 属性为空的例子：

```html
<img src="decorative_image.jpg" alt="" />
```

Every image on your website should have an `alt` attribute, even if it's empty. If you omit the `alt` attribute completely, some screen readers will read the file name instead, which can be distracting for people who use assistive technologies, so this is not recommended.
**你网站上的每张图片都应该有一个 `alt` 属性，即使它是空的**。**如果完全省略 `alt` 属性，有些屏幕阅读器会读取文件名，这对使用辅助技术的人来说可能会分散注意力，因此不推荐这样做**。

Finally, before your website is live, you should carefully test if screen readers can read the alt text correctly.
**最后，在网站上线前，你应仔细测试屏幕阅读器是否能正确读取替代文本**。

Writing effective alt text is essential for creating accessible web content. As a web developer, by providing clear descriptions of your images, you can make sure that everyone can engage with your website in an inclusive online experience.
**写出有效的替代文本对于创建无障碍的网页内容至关重要**。**作为网页开发者，通过清晰地描述你的图片，你可以确保每个人都能在包容性的线上体验中参与你的网站**。

### 2、Good Link Text优质链接文本有哪些无障碍优势Benefits？优秀链接文本有哪些示例？

Let's take a look at the benefits of writing good link texts in the context of accessibility, and some examples of good link texts.
让我们来看看在无障碍背景下写出良好链接文本的好处，以及一些优秀链接文本的示例。

The first visible benefit of a good link text is that it makes it easier for everyone to find information quickly. Descriptive links help users know where they're headed and what they'll access. This ensures the user doesn't feel lost and improves the overall user experience.
**好的链接文本的第一个明显好处是让每个人都更容易快速找到信息。描述性链接帮助用户了解他们的目的地以及将访问的内容。这确保用户不会感到迷茫，并提升整体用户体验。**

For those using screen readers, a clear and descriptive link text is a must. Screen readers read the link text aloud, so a text like "Read our accessibility guide" is way better than "Click here."
**对于使用屏幕阅读器的玩家来说，清晰且描述性的链接文本是必不可少的**。**屏幕阅读器会大声朗读链接文本，所以像“阅读我们的无障碍指南”这样的文字比“点击这里”要好得多**。

Making link text clear and descriptive isn't just beneficial for those living with visual impairments. Descriptive links also help people with cognitive disabilities by providing clear context.
**让链接文本清晰且具描述性不仅对视障人士有益。描述性链接还通过提供清晰的背景，帮助认知障碍者**。

Here are some best practices to keep in mind while writing link texts:
以下是撰写链接文本时需要牢记的一些最佳实践：

- Make sure links are visually distinct by using underlining and other visual cues, so users can easily identify and navigate them.
  **通过使用下划线和其他视觉提示，确保链接在视觉上有明显区别，这样用户便于识别和导航**。
- Avoid generic link texts like "here", "click here", and "more-info" as they don't provide any useful information.
  **避免使用像“这里”、“点击这里”和“更多信息”这样的通用链接文本，因为它们没有提供任何有用的信息**。
- Aim for concise and descriptive link texts, ideally between 2-5 words, that convey the link's purpose.
  **目标是简洁且描述性的链接文本，最好在2-5个单词之间，传达链接的目的**。
- Avoid jargon and abbreviations that users may not understand.
  **避免使用用户可能不懂的行话和缩写**。
- Focus on the destination, not the action. For example, "user behavior results", instead of "click here to read more".
  **专注于目的地，而非动作。例如，“用户行为结果”，而不是“点击这里阅读更多”**。
- Don’t repeat the same link text for different destinations.
  **不要重复使用相同的链接文本来覆盖不同的目的地**。
- Place links in a way that they make sense within the surrounding text. For example, "for more details, visit our events page" instead of "Click here for more".
  **将链接放置在与周围文本中通顺的方式。例如，“欲了解更多详情，请访问我们的活动页面”，而不是“点击此处了解更多”**。

Here are some examples of good link texts for specific use cases, compared to less helpful ones. Let's say you want to link to a page providing details about an event like this:
以下是一些针对特定用例的良好链接文本示例，与那些帮助较差的相比。假设你想链接到一个提供类似事件详情的页面：

```html
<a href="webinar-details-link">Details</a>
```

Details is vague and doesn’t provide specific information about what the user will find if they click the link. Without additional context, users might not know if the link leads to details about a webinar, a product, a policy, or something else.
**具体细节很模糊，没有具体说明用户点击链接后会发现什么。如果没有更多上下文，用户可能不知道链接是否指向网络研讨会、产品、政策或其他内容的详细信息**。

Now, here is an example of good link text:
现在，**这里有一个很好的链接文本示例**：

```html
<a href="webinar-details-link">
  Get details about our upcoming webinar
</a>
```

This link text gives users context about the content they will find, making it easier to decide whether they want to click on it. It reduces ambiguity by specifying that the link is related to a webinar.
**这个链接文本为用户提供了关于内容的上下文，帮助他们更容易决定是否要点击**。**它通过明确说明链接与网络研讨会相关，减少了歧义**。

Here is an another example linking to a post in a blog:
这里还有一个链接到博客文章的例子：

```html
<a href="/blog-post-link">Read more</a>
```

The link text Read more is not ideal in terms of accessibility because it lacks context.
链接文字“Read more”在可访问性方面并不理想，因为它缺乏上下文。

Here is a better link text example:
这里有一个更好的链接文本示例：

```html
<a href="/blog-post-link">
   Read our latest blog post on web accessibility
</a>
```

This updated link text provides users with a clearer idea of what to expect and why they might want to click the link, which is particularly important for those using screen readers.
**更新后的链接文本让用户更清楚地了解了预期内容以及为何需要点击该链接，这对使用屏幕阅读器的用户尤为重要**。

Let's take a look at one more example. Let's say you want to provide more information about a certain topic:
让我们再来看一个例子。假设你想提供关于某个主题的更多信息：

```html
<a href="/link-to-topic">More info</a>
```

More info is also vague and can be problematic for accessibility. It doesn't provide specific details about the link's destination, which can be confusing for users relying on screen readers or those who might be navigating the site in a non-linear way.
更多信息也很模糊，可能影响无障碍。它没有提供链接目的地的具体细节，这对依赖屏幕阅读器的用户或可能以非线性方式浏览网站的用户来说可能会感到困惑。

```html
<a href="/link-to-topic">
   Learn more about our accessibility efforts
</a>
```

This updated link text is better because it clearly describes what the user will find if they click the link. Users can immediately understand that the link leads to information about your accessibility efforts.
更新后的链接文本更好，因为它清晰描述了用户点击链接后会发现的内容。用户可以立即理解该链接指向有关您无障碍工作的信息。

### 3、有哪些好方法可以让音频和视频内容更易访问？ Good Ways to Make Audio and Video Content Accessible

Multimedia, especially video, has become the go-to format for sharing information online.
多媒体，尤其是视频，已成为在线分享信息的首选格式。

With this surge in content, there's a growing need to ensure everyone can access and enjoy video and audio content online, irrespective of their abilities or environment.
随着内容激增，确保每个人都能在线访问并享受视频和音频内容的需求日益增长，无论其能力或环境如何。

Making your audio and video content accessible isn't just a nice-to-have, it's essential for reaching a wider audience. Let's look at some inexpensive ways to make your video and audio content more accessible.
**让你的音频和视频内容可访问不仅是一项可有可无的优点，更是触达更广泛受众的关键**。**让我们来看看一些低成本的方法，让你的视频和音频内容更易获取**。

A video is not just about visuals but also audio, so the first thing you should consider doing is adding captions or subtitles to your video content.
视频不仅是视觉，也包括音频，**所以你首先应该考虑为视频内容添加字幕或字幕**。

**Captions provide the text version of spoken words and important non-verbal sounds, like music or laughter, synchronized with the video.**
**字幕Captions提供与视频同步的语音和重要的非语言声音，如音乐或笑声**。

**Subtitles on the other hand are essential for people who don't understand the language you're speaking. This helps not only people who are deaf or hard of hearing but also those watching videos in noisy or quiet environments**.
**另一方面，翻译字幕Subtitles对于不懂你所说语言的人来说是必不可少的。这不仅帮助聋人或听力障碍者，也适用于在嘈杂或安静环境中观看视频的人**。

To add captions or subtitles to your video or audio content, you can use the track element inside your video or audio element:
**要为视频或音频内容添加字幕或字幕，可以在视频video或音频audio元素中使用轨道track元素：**

```html
<video
  width="400"
  height="300"
  controls
  src="https://cdn.freecodecamp.org/curriculum/labs/what-is-the-map-method-and-how-does-it-work.mp4"
>
  <track
    src="captions.vtt"
    kind="captions"
    srclang="en"
    label="English"
  />
</video>

<audio controls src="sample.mp3">
  <track
    src="captions.vtt"
    kind="captions"
    srclang="en"
    label="English"
  />
</audio>
```

The kind attribute is used to tell the track element how it should be used. Valid values for the kind attribute include captions, subtitles, chapters, and metadata.
**kind 属性**用于告诉轨道元素应如何使用。 **类型kind属性的有效值包括说明captions 、 字幕 subtitles、 章节chapters和元数据metadata 。**

The srclang attribute represents the language for the track content. The label attribute is a descriptive title for the text track that browsers use to identify and display it in the list of available text tracks.
**srclang 属性代表该曲目内容的语言。label 属性是浏览器用来识别并在可用文本轨列表中显示的文本轨的描述性标题。**

Another important thing to consider is providing a transcript for your audio and video content. A transcript is a text version of all the spoken words in your audio or video. Unlike captions, transcripts don’t need to be synchronized with the media. Transcripts are useful for deaf people and those hard of hearing. They're also beneficial for people who prefer reading instead of watching or listening. Transcripts also make your content searchable, allowing users to quickly find specific parts of your audio or video. If you have a video or audio on a website, you can simply add the transcript below the audio or video:
**另一个重要考虑是为你的音频和视频内容提供文字记录。文字稿是你音频或视频中所有口语的文本版本**。**与字幕不同，文字稿不需要与媒体同步**。**转录记录对聋人和听力障碍者非常有用**。**对于喜欢阅读而非观看或聆听的人来说，这些视频也很有帮助**。**转录还使内容可搜索，用户能快速找到音频或视频的具体部分。如果你网站上有视频或音频，可以简单地在音频或视频下方添加文字稿**：

```html
<audio controls>
  <source src="audio.mp3" />
  Your browser does not support the audio element.
</audio>

<!-- Transcript -->
<h3>Transcript</h3>
<p>
  [Speaker 1]: Welcome to the tutorial on making accessible content
</p>
<p>
  [Speaker 2]: Today, we'll cover captions, transcripts, and more.
</p>

<!-- Rest of transcript -->
```

If you're publishing videos on a video-sharing platform like YouTube or Vimeo, they have automatic captions and transcripts for videos. But if you're not satisfied, you can use services like veed.io, Rev, Amara, and Descript.
**如果你在像 YouTube 或 Vimeo 这样的视频分享平台上发布视频，他们会自动提供视频字幕和文字稿。但如果你不满意，可以使用 veed.io、Rev、Amara 和 Descript 等服务。**

Other ways to make your video and audio content accessible include:
**其他让你的视频和音频内容无障碍的方法包括：**

- Adding a sign language overlay for videos for deaf people and those hard of hearing.
  **为聋人和听力障碍者的视频添加手语叠加。**
- Providing volume and speed controls.
  **提供音量和速度控制。**
- Ensuring good contrast for on-screen text.
  **确保屏幕上文字的对比度良好。**
- Offering multiple formats.
  **提供多种格式。**

### 4、有哪些方法可以让网页应用的键盘更易访问？ Make Web Applications Keyboard Accessible

Many users rely on keyboards instead of mice due to physical disabilities, repetitive strain injuries, or personal preference. This includes users of screen readers and those who may not have a working mouse. Keyboard accessibility ensures these users can navigate web applications effectively without barriers.
许多用户因身体残疾、重复性劳损或个人偏好而依赖键盘而非鼠标。这包括屏幕阅读器的用户以及可能没有正常使用鼠标的人。**键盘无障碍确保这些用户能够无障碍地作网页应用**。

Let's look at some practical techniques you can employ to make web applications keyboard accessible.
让我们来看看一些实用的技巧，帮助你让网页应用的键盘更易访问。

Many users rely on the Tab key to move through interactive elements on a webpage. By default, browsers let users tab through elements like links, buttons, and form fields in the order they appear in the HTML. This is called the natural tab order.
	**许多用户依赖 Tab 键来在网页上移动互动元素**。**默认情况下，浏览器允许用户按 HTML 中出现的顺序通过链接、按钮和表单字段等元素进行标签。这被称为自然制表顺序natural tab order**。

Sometimes, you may want to adjust which elements are focusable or change their focus order. The tabindex attribute allows you do this.
**有时，你可能需要调整哪些元素可以对焦，或者改变它们的对焦顺序。tabindex 属性允许你这样做。**

Here is the basic syntax:
以下是基本语法：

```html
<element tabindex="number">Element Text</element>
```

The value of tabindex determines how the element behaves in keyboard navigation:
tabindex 的值决定了该元素在键盘导航中的表现：

tabindex="0" adds the element to the natural tab order.
tabindex=“0” 将该元素添加到自然制表顺序中。

Tabbing will move focus from the button to the div, then to the link, following their order in the HTML.
**按键键会将焦点从按钮button移动到 div，再到链接 link，按照 HTML 中的顺序。**

Click anywhere in the whitespace of the preview window. Then use the `Tab` key to see the focus move between the different elements. To interact with the example, you will need to enable the interactive editor.
点击预览窗口空白区域的任意位置。然后用 `Tab` 键观察对焦在不同元素间的移动。要与示例交互，你需要启用交互式编辑器。

```html
<button>First</button>
<div tabindex="0">Second</div>
<a href="#">Third</a>
```

<button>First</button>
<div tabindex="0">Second</div>
<a href="#">Third</a>

tabindex="-1" makes an element focusable programmatically. This is useful for managing focus in elements that are not normally focusable, such as headings, containers, dialogs, or error messages:
**tabindex=“-1” 使元素在程序上可聚焦**。**这对于管理通常无法聚焦的元素（如标题、容器、对话或错误信息）非常有用**：

```html
<p tabindex="-1">Sorry, there was an error with your submission.</p>
```

In this example, the paragraph is not part of the normal tab order, so users cannot reach it by pressing the Tab key. However, if you set focus to this element via a script, the message will be brought to the user's attention. You'll learn more about this technique in JavaScript lessons.
**在这个例子中，该段落不属于正常的制表顺序，因此用户无法通过按 Tab 键进入。然而，如果你通过脚本将焦点设定在该元素上，消息就会被引导到用户注意。你将在 JavaScript 课程中学到更多关于这项技术的内容**。

When the tabindex is greater than 0 it sets a custom tab order. So elements with lower positive values are focused first.
**当 tabindex 大于 0 时，它会设置自定义 tab 顺序。因此，正值较低的元素先被聚焦。**

In this example, tabbing will focus the input with tabindex="1" first, then 2, then 3, regardless of their order in the HTML.
在这个例子中，**tab 键会先聚焦输入 ，tabindex=“1”， 然后是 2，然后是 3，不管它们在 HTML 中的顺序如何**。

```html
<input tabindex="2">
<input tabindex="1">
<input tabindex="3">
```

Custom positive values are sometimes used in complex widgets, such as a toolbar where you want a specific navigation order. However, this approach is discouraged because it can make navigation confusing and hard to maintain, especially as the page grows or changes.
**自定义正值有时会用于复杂的控件，比如工具栏中你希望特定导航顺序。然而，这种做法不被鼓励，因为它会让导航变得混乱且难以维护，尤其是在页面增长或变化时。**

accesskey is another attribute you can use to make your web project keyboard accessible. It allows you to define a key that focuses on or activates a particular element.
	**Accesskey 是另一个你可以用来让网页项目键盘无障碍的属性**。**它允许你定义一个聚焦或激活特定元素的密钥**。

Here is an interactive example you can try out following the suggestions below (enable the interactive editor first):
这里有一个你可以按照下面的建议尝试的互动示例（先启用交互式编辑器）：

- accesskey="s" assigns the key S to the Save button. On most browsers, pressing ALT + S (on Windows) and CTRL + Option + S (on Mac) will activate this button.**accesskey=“s” 将键 S 分配给保存按钮在大多数浏览器中，Windows 上按 ALT+S，Mac 上按 CTRL+Option+S，即可激活该按钮。**
- accesskey="c" sets the key C to the Cancel button, allowing users to activate it using ALT + C (Windows) and CTRL + Option + C (Mac).
- accesskey="h" assigns the key H to the Home link, allowing users to navigate to the homepage using ALT + H (Windows) and CTRL + Option + H (Mac).

Please note that the exact key combination to activate the accesskey might vary depending on the browser and operating system. It's typically ALT + Specified Key on Windows and CTRL + Option + Specified Key on Mac.
请注意，**激活访问密钥的具体密钥组合可能因浏览器和作系统而异**。Windows 上通常是 ALT+指定键 ，Mac 上是 CTRL+Option+指定键 。

```html
<button accesskey="s">Save</button>
<button accesskey="c">Cancel</button>
<a href="index.html" accesskey="h">Home</a>
```

<button accesskey="s">Save</button>
<button accesskey="c">Cancel</button>
<a href="index.html" accesskey="h">Home</a>

Another way to make the keyboard accessible in your apps is to make sure you provide clear focus indicators. If you feel the default browser focus indicator is not enough, you can override it by targeting the focus state of the element.
	**让键盘在应用中易于访问的另一种方法是确保提供清晰的焦点指示。如果你觉得默认的浏览器焦点指示器不够，可以通过针对元素的焦点状态来覆盖它**。

Here is an example of styling the focus state for a button element. Click anywhere in the whitespace of the preview window followed by pressing the Tab key to focus the button. To interact with the example, you will need to enable the interactive editor.
这里是一个**为按钮button元素样式化焦点状态的示例**。点击预览窗口空白区域的任意位置，然后按 Tab 键聚焦按钮。要与示例交互，你需要启用交互式编辑器。

```css
<link href="styles.css" rel="stylesheet">

<button>Example button</button>
CSS
button:focus {
  outline: 2px solid #005fcc;
}
```

The outline property is used to define the outline around the element. This example sets the outline to a solid blue line with 2 pixels set for the thickness. The focus indicator should be styled in a way that makes it obvious which element currently has focus. In order to be accessible, the indicator must have a minimum color contrast of at least 3:1 with the background color it covers.
**轮廓outline属性用于定义元素周围的轮廓。**这个**例子将轮廓设置为实心蓝色线条，粗细设置为 2 像素。焦点指示器应设计得清楚，清楚显示当前哪个元素处于焦点状态。为了可访问，指示器必须与其所覆盖的背景色至少有 3：1 的颜色对比度。**

You should also avoid keyboard traps, which occur when a user cannot move focus away from a certain element in components like modals and popups.
**你还应避免键盘陷阱，即用户无法将焦点从某个元素移开，比如模态和弹出窗口**。

## 五、※lab 实验室※

### 1、※Bulid a Checkouot Page ※建立结账页面

![image-20251207085513868](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251207085513868.png)

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <title>Checkout Page</title>
</head>

<body>
    <h1>Checkout</h1>
    <section>
        <h2>Your Cart</h2>
        <img src="https://cdn.freecodecamp.org/curriculum/labs/cube.jpg" alt="AA">
    </section>
    <section>
        <h2>Payment Information</h2>
        <form>
            <label for="card-name">
                <span aria-hidden="true">*</span>
                Card Name:</label>
            <input required id="card-name" name="card-name" type="text">
            <label for="card-number">
                <span aria-hidden="true">*</span>
                Card Number:</label>
            <input aria-describedby="card-number-help" required id="card-number" name="card-number" type="text">
            <p id="card-number-help">你应该这么填写balbalaba</p>
        </form>
    </section>
</body>

</html>
```

### 2、※Design a Movie Review Page※设计一部电影评论页面

![image-20251207085441470](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251207085441470.png)

```html
<!DOCTYPE html>
 <html lang="en">
 <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Movie Review</title>
 </head>

<body>
    <main>
        <h1>电影标题XXXX</h1>
        <img src="https://cdn.freecodecamp.org/curriculum/labs/rise-beyond-2.png" alt="这是什么什么电影">
        <p>这一段是关于这个电影的描述</p>
        <p>关于电影的
            <strong>Movie Rating:</strong>
             <span aria-hidden ="true">⭐⭐⭐⭐⭐⭐⭐⭐⭐☆</span>
              (9.2/10)
        </p>

        <h2>Cast Members</h2>
        <ul>
            <li><strong>James Holloway</strong> as Ethan Carter</li>
            <li><strong>James Holloway</strong> as Ethan Carter</li>
        </ul>
    </main>
</body>

</html>
```

### 3、※Bulid a Multimedia Player※构建一个多媒体播放器

For the audio element, you will need to include a source element which is used to specify the media being used.
对于音频元素，你需要包含一个源元素， 用来指定所使用的媒介。

Here is an example:
这里有一个例子：

```html
<audio controls aria-label="descriptive label goes here">
  <source src="url-to-audio-goes-here" type="audio/mpeg">
</audio>
```

The source element can also be used in the video element like this:
源元素也可以用于视频元素，如下：

```html
<video controls width="600" aria-label="descriptive label goes here">
  <source src="link-to-mp4-goes-here" type="video/mp4">
  <!-- Remaining code goes here -->  
</video>
```

![image-20251207091441596](C:\Users\18456\AppData\Roaming\Typora\typora-user-images\image-20251207091441596.png)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Multimedia Player</title>
</head>

<body>
  <h1>我的Multimedia Player标题</h1>
  <section>
    <h2> section1 正在播放歌曲的标题</h2>
    <audio controls aria-label="这里是描述标签" >
      <source src="https://cdn.freecodecamp.org/curriculum/js-music-player/sailing-away.mp3" type="audio/mpeg">
    </audio>
  </section>
  
  <section>
    <h2>section2 正在播放视频的标题</h2>
  <video controls width="400" aria-label="这里是描述标签">
    <source src="https://cdn.freecodecamp.org/curriculum/labs/what-is-the-map-method-and-how-does-it-work.mp4" type="video/mp4">
    <track 
    src="captions.vtt" 
    kind="captions" 
    srclang="en" 
    label="English">
  </video>
  </section>

  <section id="transcript">
    <h2>section3 Transcript</h2>
    <p >逐字稿：飒飒法大使大使</p>

  </section>
</body>

</html>
```

