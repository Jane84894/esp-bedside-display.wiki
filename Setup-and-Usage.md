## 安装与使用

1. 确认板卡、ST7735 面板和电压与 README 接线表一致；光敏分压输入和背光 PWM 属不同线路。
2. 按模板创建自己的 `secrets.yaml`，并在 Home Assistant 配置项目所用的 OpenWeatherMap 实体。检查实体 ID 与 YAML 引用对应。
3. 使用本机 ESPHome 编译、上传：

   ```sh
   esphome compile bedside-display.yaml
   esphome upload bedside-display.yaml
   ```

4. 连接 Home Assistant，分别测试时间同步、天气更新和调节环境光时的背光变化。

[Wiki 首页](https://github.com/Jane84894/esp-bedside-display/wiki) · [项目 README](https://github.com/Jane84894/esp-bedside-display#readme)
