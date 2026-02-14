## 目的
- 分别在freertos和linux环境下完成st7789、cst816驱动移植，并移植LGVL实现一个简单的触控模拟手表项目
- 通过这个项目，熟悉在linux环境下自己搭建工具链完成st7789和cst816的驱动开发流程，掌握在不同操作系统环境下的驱动移植技巧，并能够使用LVGL创建一个基本的触控界面应用。

## 硬件
- MCU：milkvduo(CV1800B)
- 屏幕芯片：st7789v
- 触控芯片：cst816d

## 相关资源
- [st7789v数据手册](https://newhavendisplay.com/content/datasheets/ST7789V.pdf)
- [cst816d数据手册](https://files.waveshare.com/wiki/common/CST816D_datasheet_En_V1.3.pdf)
- [LVGL官方文档](https://docs.lvgl.io/) / [LVGL韦东山文档](https://lvgl.100ask.net/master/index.html)
- [FreeRTOS中文文档](https://www.freertos.org/zh-cn-cmn-s/Documentation/00-Overview)
- [milkvduo开发板资料](https://milkv.io/zh/docs/duo/getting-started/duo)

## 项目结构
```.
├── freertos
│   ├── st7789
│   ├── cst816
│   └── watch_app
├── linux
│   ├── st7789
│   ├── cst816
│   └── watch_app
├── docs
│── README.md
```
- `freertos`目录下包含在FreeRTOS环境下的驱动移植和手表项目
- `linux`目录下包含在Linux环境下的驱动移植和手表项目
- `docs`目录下包含相关的文档资料和参考链接
