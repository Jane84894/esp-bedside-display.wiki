## 常见问题与排障

- **整屏不亮**：分别排查屏幕供电、SPI 和背光 PWM。背光正常但无图像时重点查面板配置、DC/CS/复位和 SPI 接线。
- **时间正常但天气为空**：在 HA 开发者工具查看 OpenWeatherMap 实体的真实 ID 与当前值，核对 YAML 引用。
- **自动亮度不变**：先确认 ADC 传感器值随光照改变，再看 PWM 输出和亮度映射。
- **CI 能编译，本地不能**：CI 使用占位配置；请补齐你自己的密钥，并检查 ESPHome 版本与目标板。

[Wiki 首页](https://github.com/Jane84894/esp-bedside-display/wiki) · [项目 README](https://github.com/Jane84894/esp-bedside-display#readme)
