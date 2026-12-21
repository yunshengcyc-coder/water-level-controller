# NE555 水位控制器

基于 NE555 的三探针双阈值水位控制器：水位低于低水位时启泵，到达高水位时停泵，B–A 之间保持状态。用回差区间、RC 滤波和光耦隔离继电器模块处理临界点的抖动，全程不使用单片机。

项目页面：https://yunshengcyc-coder.github.io/water-level-controller/

![NE555 水位控制板](photos/board.jpg)

## 文件

```text
hardware/level-sensing-schematic.png   检测部分原理图（嘉立创 EDA）
hardware/level-relay-schematic.png     单路光耦隔离继电器模块原理图
hardware/BOM.csv                       元件清单
photos/board.jpg                       成品控制板
photos/state-01-low.jpg                低于低水位：蓝色 LED 亮
photos/state-02-mid-falling.jpg        B–A 之间，从高水位下降：保持灭
photos/state-03-mid-rising.jpg         B–A 之间，从低水位上升：保持亮
photos/state-04-high.jpg               高于高水位：蓝色 LED 灭
photos/state-05-low-again.jpg          再次低于低水位：重新亮
```

## 电路

三根探针通过 H4 接口接入：公共端接 +5 V（H4-3），低水位探针接 NE555 2 脚 TRIG（H4-2），高水位探针经 R8 10 kΩ 接 6 脚 THRES（H4-1）。

- 2 脚：R2 1 MΩ 下拉，C2 0.01 µF 到 GND。
- 6 脚：R3 100 kΩ 下拉，C3 0.01 µF 到 GND。
- 4 脚 RESET、8 脚 VCC 接 +5 V；1 脚 GND；5 脚 CONT 经 C5 100 nF 到 GND。
- 3 脚 OUT → GPIO_IN1 → R1 1 kΩ → 继电器模块光耦输入端。
- 继电器模块内部：光耦 → S9013 → 5 V 线圈（1N4007 续流）→ 触点 → LED 模拟水泵。

逻辑：

- 水位低于 B：2 脚低于 1/3 Vcc，输出高，继电器吸合。
- 水位到 B 但未到 A：2 脚被拉高、6 脚仍低，输出保持高。
- 水位到 A：6 脚高于 2/3 Vcc，输出低，继电器释放。
- 水位回落到 B 以上：6 脚低、2 脚高，输出保持低。
- 水位再次低于 B：2 脚低，输出重新变高。

A、B 两根探针的间距就是外部回差区间。

### 关于原图上的 R8 / R3

原始检测部分 EDA 图里，高水位支路标注的是 R8 100K、R3 10K。按 5 V 供电和 NE555 的 2/3 Vcc 阈值，100 kΩ 串联 + 10 kΩ 下拉只能分到约 0.45 V，无法触发。实际板子按 **R8 = 10 kΩ、R3 = 100 kΩ** 焊接，高水位时 THRES 约 4.55 V。本仓库的 BOM 和说明按实物值写，原始 EDA 图保留作为工程记录。

## 测试

| 水位状态 | 探针接触 | LED / 继电器 | 结果 |
| --- | --- | --- | --- |
| 缺水 | 仅公共端 C 浸水 | 亮 / 吸合 | 合格 |
| 低水位 | C、B 浸水，A 未触水 | 亮 / 保持吸合 | 合格 |
| 高水位 | C、B、A 全部浸水 | 灭 / 释放 | 合格 |
| 从高水位下降 | 仅 C、B 浸水 | 保持灭 / 保持释放 | 合格 |
| 再次低于低水位 | 仅 C 浸水 | 重新亮 / 重新吸合 | 合格 |

五个状态的实拍在 `photos/`。蓝色 LED 是模拟水泵，继电器模块上的红色 LED 是吸合指示；中间两张照片是同一个 B–A 区间，一张从高水位降下来，一张从低水位升上去，蓝色 LED 状态不同，是回差在起作用。

## 限制

- 纯净水、去离子水电导率低，探针可能拉不到阈值；需要根据水质调整探针面积或电阻。
- 直流激励会让探针极化，长时间运行接触电阻会漂移；更好的做法是交流激励或脉冲检测。
- 阈值由 A/B 探针的物理位置决定，换水箱需要重新固定。
- 只在 5 V 面包板上用 LED 模拟水泵，没有用真实 220 V 水泵做长时间测试。

## 原理图

| 检测部分 | 继电器模块 |
| --- | --- |
| ![检测部分](hardware/level-sensing-schematic.png) | ![继电器模块](hardware/level-relay-schematic.png) |

## 照片

| 低水位 | 高水位 |
| --- | --- |
| ![低水位](photos/state-01-low.jpg) | ![高水位](photos/state-04-high.jpg) |

---

项目页面：https://yunshengcyc-coder.github.io/water-level-controller/  
项目记录：https://yunshengcyc-coder.github.io/
