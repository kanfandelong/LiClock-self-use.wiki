# 欢迎访问 LiClock-self-use 的 Wiki
wiki编写中,有共同开发意向者联系qq:2037443617
这个项目是基于[diylxy的LiClock](https://github.com/diylxy/LiClock)进行二次开发的产物
# 主要有以下修改
## 1.菜单页面的自定义
### 即自定义菜单页面显示的app,最多可以隐藏所有app(但不建议你那么做),
## 2.在设置中新增了更多选项
### 设置菜单
* 关于(有关设备的一些信息)
* TF信息(有关TF卡的一些信息)
### 时间设置
* 在复位为“power on”时自动对时
* 停用DS3231
### 网络设置
* 选择默认WiFi(从wifi_config文件读取WIFI连接历史,用户选择其中一个,将选择的WIFI写入config中)
* 搜索周围的WIFI(查找周围的WIFI,按信号由强->弱显示在列表中,选择对应的WIFI后便可进行配置)
* 设置WiFi发射功率
* 启动文件服务器(仅启动文件服务,而不启动WEB配置和blockly)



