# 智能宠物窝 / 鱼缸环境监测（WS63E 物联网期末项目）

基于 **HiHope NearLink DK-WS63E** 开发板的宠物窝/鱼缸环境监测场景：本地 OLED 实时显示温湿度，温度超过 **30℃** 声光报警，可选通过 WiFi 上报华为云 IoTDA。

## 功能

- **温湿度采集**：AHT20（EM 环境板），每 2 秒采样一次
- **本地显示**：SSD1306 128×64 OLED，0.5 秒刷新，16×16 汉字「温度 / 湿度」+ 数值
- **报警**：温度高于 30.0℃ 时核心板 RGB 灯转红 + 蜂鸣器 1.67Hz 滴滴；回落自动静音转绿
- **自检**：开机一声 150ms 短鸣，验证 PWM 通路
- **云端**：MQTT 上报 temp / hum 到华为云（本版本按要求搁置，三元组保留）

## 硬件

| 板卡 | 作用 |
|---|---|
| DK-WS63E 核心板 | 主控（WS63，RISC-V） |
| HiSpark_WiFi_IoT_OLED_VER.A | 128×64 OLED（I2C） |
| HiSpark_WiFi_IoT_EM_VER.A | AHT20 温湿度 + 蜂鸣器 |

叠插顺序：核心板 → OLED 板 → EM 板。I2C1：SCL=GPIO15、SDA=GPIO16；蜂鸣器 GPIO9 / PWM 通道 1；RGB 灯 GPIO5（WS2812 单总线直写寄存器）。

## 关键代码

`application/samples/peripheral/mqtt/mqtt_demo.c` —— 整份重写：OLED 绘制、AHT20 采样、WS2812 驱动、PWM 蜂鸣器、MQTT 上报。

## 调试踩过的坑

1. **蜂鸣器不出声**：该 SDK 单通道 `uapi_pwm_start(channel)` 不产生波形，必须 `uapi_pwm_set_group` + `uapi_pwm_start(group)`。
2. **蜂鸣器关不掉**：只 `uapi_pwm_close` 不够，要 close + `uapi_pwm_deinit` + 引脚切 GPIO 拉低；`uapi_pwm_stop` 被 `CONFIG_PWM_USING_V150` 宏挡住，本工程用不了。
3. **I2C 引脚写反**：SDA/SCL 反接会狂刷 I2cWrite(71) failed，屏幕不亮。
4. **启动即崩溃**：app 任务栈仅 2KB，入口里打几行 printf 就崩；改为入口只建任务，驱动初始化放进自建任务（栈 16KB）。
5. **printf 不支持浮点**：日志里温湿度用整数拼小数打印。

## 目录

| 文件 | 说明 |
|---|---|
| 华为云设备信息.md | 华为云 IoTDA 设备/产品档案：实例、产品 pet、设备 pet_001、物模型、MQTT 参数 |
| product-model.json | 产品模型（物模型），可在控制台「产品 → 模型定义 → 上传模型文件」导入 |
| index.html / buzzer.htnl.html | 演示用页面 |

## 华为云

- 区域：华北-北京四（cn-north-4），实例 wangfuji
- 接入地址：4a16a1e904.st1.iotda-device.cn-north-4.myhuaweicloud.com
- 设备：6b18f645cbb0cf6bb99f1ef8_pet_001（产品 pet，密钥认证）
- 上报主题：$oc/devices/{device_id}/sys/properties/report
