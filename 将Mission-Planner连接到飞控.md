本文将介绍如何将Mission Planner连接到飞控，以用来接收回传信息和发送控制指令。

> 注意：如果是为了加载固件而连接Mission Planner，请参见[加载固件](https://github.com/msnrooon/ardupilot_wiki/wiki/%E5%8A%A0%E8%BD%BD%E5%9B%BA%E4%BB%B6)。

## 设置连接
要建立连接，您必须先选择要使用的通信方法/通道，然后设置硬件和安装Windows设备驱动程序。您可以使用USB电缆，无线数传， 蓝牙，IP连接等连接电脑和飞控。

> 注意：用来连接相应硬件的驱动程序必须已经装好。只有这样，Mission Planner才能使用相应的COM口和连接速率。

通过USB口连接：
![通过USB口连接](https://github.com/msnrooon/ardupilot_wiki/blob/master/images/pixhawk_usb_connection.jpg)

通过无线数传连接（数传都是一对来的，飞机上也要）：
![通过无线数传连接](https://github.com/msnrooon/ardupilot_wiki/blob/master/images/new-radio-laptop.jpg)

接下来打开Mission Planner，使用屏幕右上角的下拉框设置连接端口和数据速率。
![选择端口](https://github.com/msnrooon/ardupilot_wiki/blob/master/images/MisionPlanner_ConnectButton.png)

通过USB或者数传连接飞控后，电脑会分配一个COM口，会显示在这个下拉菜单中（上图中COM4，实际编号无所谓），连接的速率也会被自动设置，如果没有，可以自行设置，一般通过USB连接，速率为115200，通过数传连接的，速率为57600.

选择好端口和速率后，点击旁边的连接按钮来连接到飞控，连接成功后，Mission Planner会自动从飞控下载设置数据，连接按钮会变成断开连接按钮，如下图所示：
![断开连接](https://github.com/msnrooon/ardupilot_wiki/blob/master/images/MisionPlanner_DisconnectButton.png)

> PS: 连接端口的选择菜单里还有TCP或者UDP选项，用于通过网络连接Mission Planner和飞控。

## 故障排除
如果Mission Planner无法连接：

* 检查对应的连接方式是否选择了正确的波特率，正常情况下，USB连接为115200，数传连接为57600。
* 如果是在windows上使用，请检查选择的COM端口是否存在于设备管理器的串行端口列表中。
* 如果使用USB端口，请尝试更换一个USB试试，不推荐连接USB HUB，推荐直接连接位于主板上的USB。
* 如果使用UDP或TCP连接，请检查防火墙设置。

您还应该确认已经在飞控上安装了适当版本的固件，并且飞控已经正常启动（在PIX上，有用于指示飞控是否正常工作的指示灯和声音）。

## 相关话题
Mission Planner蓝牙连接