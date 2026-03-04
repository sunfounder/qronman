与PC协同工作
============================

.. |link_download_app_lab| raw:: html

   <a href="https://www.arduino.cc/en/software/#app-lab-section" target="_blank">Download Arduino App Lab</a>

在个人电脑上 |link_download_app_lab| , 并安装。



通过USB连接
------------------------------------


1. 将UNO Q通过USB连接到电脑上。

2. 打开Arduino App Lab

.. note:: 首次启动 Arduino App Lab 时，您可能会收到来自 Windows Defender（或其他安全软件）的关于 mdns-discovery.exe 的提示。您必须允许此访问权限，以便系统能够发现您的开发板。注意：如果您的系统之前已经运行过 Arduino IDE，则可能不会出现此提示。


网络模式
------------------------------------

**将UNO Q连接上网**

如果你正确设置了UNO Q, 那么应当已经连接了Wi-Fi。你也可以通过以下步骤将UNO Q连接到网络：

* 要将 UNO Q 连接到互联网，只需转到右上角并单击网络图标。然后，搜索可用的 Wi-Fi® 网络并选择一个。

 【】

* 或者在终端中运行以下命令：

   .. code-block:: bash

      sudo nmcli d wifi connect <SSID> password <YOUR_PASSWORD>

**安装Arduino App Lab**

您也可以使用 Arduino App Lab 桌面和网络模式从您的个人计算机远程访问它。


#. 打开 Arduino App Lab，此时你应该可以在本地网络上发现您的开发板。

#. 点击它，并输入Linux密码登录。

#. 这样，您就可以像直接连接到开发板一样使用 Arduino App Lab，从而以与通过 USB-C® 连接时相同的方式开发和运行应用程序。

.. include:: /use_as_pc.rst
   :start-after: start_app_lab_hello_world
   :end-before: end_app_lab_hello_world

