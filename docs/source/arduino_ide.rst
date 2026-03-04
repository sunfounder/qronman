Play with Arduino IDE 
================================

Arduino UNO Q 与标准 Arduino IDE 兼容，允许您使用熟悉的 Arduino 语言和生态系统对电路板进行编程。


**安装 UNO Q Core**


.. |link_download_arduino_ide| raw:: html

   <a href="https://www.arduino.cc/en/software/" target="_blank">Download Arduino IDE</a>


#. |link_download_arduino_ide|（如果尚未安装）。

#. 打开 Arduino IDE。

#. 单击左侧边栏中的“看板管理器”图标。

#. 在搜索栏中输入UNO Q。

#. 找到Arduino UNO Q并点击安装。

   .. note:: 如果核心程序未出现在搜索结果中，您可能需要手动添加该程序包。请转到“文件”>“首选项”，并将以下链接添加到“其他开发板管理器 URL”字段中： ``https://downloads.arduino.cc/packages/package_zephyr_index.json``

#. 在IDE左侧菜单中找到库管理器，安装Arduino_RouterBridge库。安装时请同时安装其所有依赖项。


**Hello World**


#. 选择“工具”>“开发板”>“Arduino UNO Q 开发板”，然后选择“Arduino UNO Q”。

#. 选择“工具”>“端口”，然后选择与您的 UNO Q 对应的端口。

#. 打开文件 > 示例 > 01.basic > blink。

#. 点击顶部工具栏中的上传按钮（右箭头图标）。

#. 现在你应该可以看到内置RGB LED的红色LED灯亮一秒钟，灭一秒钟，如此反复。