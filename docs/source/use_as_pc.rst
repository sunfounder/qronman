将UNO Q当作个人电脑
=======================================


In this tutorial, you will learn how to set up your UNO Q as a personal computer, ready for everyday tasks like web browsing, office work and media playback, alongside working with product specific features like using Arduino App Lab for developing amazing projects.

**Goals**

* Understand the required hardware and software for using the UNO Q as an SBC.
* Assemble your UNO Q into a functional desktop setup.
* Successfully complete the first boot and initial configuration.

.. * Explore the standalone Arduino App Lab mode.


**连接外设**

【图】

**首次使用**


.. tip::

   UNO Q 预装了基于 Debian 发行版的桌面操作系统，并已获得上游支持，因此您可以立即开始工作


UNO Q 启动完成后，将出现 Debian 登录界面。默认用户名和密码如下所示：

用户名：arduino
密码：new-password

接下来，系统会要求您确认密码。

[]

Arduino App Lab 将自动打开，并引导您完成一次性电路板配置过程，步骤如下：

设置键盘配置和键盘名称：

[]

选择您的 Wi-Fi® 网络SSID然后输入密码进行连接。

[]

设置您的 Linux 登录凭据。您可以使用登录时设置的密码，也可以输入新密码进行更改：

[]

最终，Arduino App Lab 将会打开，显示内置的示例应用程序。现在，您可以将 UNO Q 用作单板计算机了。Arduino App Lab 将自动打开，并引导您完成首次电路板设置。

[]

.. tip::

   Arduino App Lab 将在启动时始终运行，并将开发板及其依赖项更新到最新版本。




.. start_app_lab_hello_world

使用Ardiuno APP Lab
------------------------------

Arduino App Lab是一个统一的开发环境，它将经典的 Arduino 体验扩展到了高性能计算领域。Arduino App Lab 让您能够将 Arduino 程序、Python 脚本和容器化的 Linux 应用程序无缝地整合到一个工作流程中。

它利用名为 Bricks 的代码构建块、预配置的 AI 模型和集成编排功能，降低了复杂性，同时使您能够创建从简单的原型到高级的、计算密集型应用程序的一切。Arduino App Lab 已预装在 UNO Q 上，并可在单板计算机 (SBC) 模式下使用。



**Hello World**

让我们用 Arduino 生态系统中经典的Hello World示例——Blink 程序——来对 UNO Q 进行编程。我们将使用此示例来验证开发板是否已正确连接到 Arduino App Lab。

1. 打开 Arduino 应用实验室，它会在示例部分打开。

2. 在示例部分，选择“Blink”示例。

3. 点击右上角的 “运行”按钮，等待应用程序上传完成。

4. 如果一切正常，您应该会看到 UNO Q 上的 LED 开始闪烁。

[]


**Create Your Own Script**

在 Arduino App Lab 中，您可以使用 Bricks 来编写代码。Bricks 是代码构建块，您可以将它们拖放到工作区中，以创建程序。您可以使用 Bricks 来控制硬件、处理数据、执行计算等。

1. 在 Arduino App Lab 中，点击右上角的“新建”按钮。

2. 在新建对话框中，选择“脚本”选项。

3. 在脚本编辑器中，您可以使用 Bricks 来编写代码。例如，您可以使用“Digital Write”Brick 来控制 LED 的状态。在这里我们让LED常亮。

4. 点击右上角的“运行”按钮，您的程序将在 UNO Q 上执行。


**Run at startup**


#. 打开您的自定义应用程序（或示例的副本）。

#. 找到右上角的“运行”按钮。

#. 点击“运行”按钮旁边的箭头（▼）打开菜单。

#. 将启动时运行开关拨到“开”的位置。



.. end_app_lab_hello_world