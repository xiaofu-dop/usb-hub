# USB 扩展坞

基于 **SL2.1A** 的四口 USB 集线器。一个 USB-C 上游口连接主机并引入 5 V，四个 USB-A 下游口连接外设。板载 12 MHz 晶振、自恢复保险丝和电源指示灯，双层 PCB 的板框为 **30 × 100 mm**。

![USB 扩展坞 PCB 布局](docs/pcb.webp)

## 设计文件

- [嘉立创 EDA 本地工程](hardware/usb-hub.eprj2)，包含可编辑的原理图和 PCB，最后保存于 2026-11-21 15:50。
- [原理图预览](docs/schematic.webp)，图签版本为 V1.0。
- [Gerber 制板包](manufacturing/usb-hub-gerbers.zip)，包含两面铜层、阻焊、丝印、板框和钻孔文件，导出于 2026-11-21 15:44。

在嘉立创 EDA 专业版桌面客户端的半离线或全离线模式下选择「打开工程」，然后选择下载的 `.eprj2` 文件。该工程使用 V3.2.175 保存。[嘉立创 EDA 客户端指南](https://prodocs.lceda.cn/cn/faq/client/)

## 许可证

原创硬件设计，包括原理图、PCB 布局和相应的 Gerber 制板数据，以 [CERN Open Hardware Licence Version 2 – Permissive](LICENSE)（`CERN-OHL-P-2.0`）发布。随工程附带的第三方器件库、封装和商标遵循各自的权利声明。
