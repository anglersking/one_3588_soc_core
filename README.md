# One RK3588 SoC Core

基于瑞芯微 RK3588 的自制 Linux 开发板系统移植项目，延续 Peutiy-Pi (H616) 的主线 Linux + Buildroot 路线。

## 硬件

- **SoC**: Rockchip RK3588 (Quad Cortex-A76 + Quad Cortex-A55)
- **工艺**: 8nm
- **GPU**: Mali-G610 MP4
- **NPU**: 6 TOPS
- **存储**: TBD
- **显示**: HDMI 2.1 / eDP / MIPI DSI
- **网络**: TBD

> ⚠️ 项目早期阶段，硬件设计进行中。

## 目标

- [ ] PCB 设计
- [ ] 主线 U-Boot 移植
- [ ] 主线 Linux 内核移植
- [ ] Buildroot 根文件系统
- [ ] HDMI / 显示输出
- [ ] 以太网 / WiFi
- [ ] USB / PCIe
- [ ] NPU 推理

## RK3588 参考资料

- [RK3588 Technical Reference Manual](https://github.com/rockchip-linux/rkbin)
- [Mainline Linux RK3588 Status](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/arm64/boot/dts/rockchip/rk3588.dtsi)
- [Armbian RK3588](https://github.com/armbian/build)
- [U-Boot RK3588](https://source.denx.de/u-boot/u-boot)

## 相关项目

- [Peutiy-Pi (H616)](https://github.com/anglersking/h616_sys_migrate) — 上一代自制板，H616 主线 Linux 移植

## License

MIT
