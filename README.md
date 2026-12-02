# OpenPnP Config Wizard

面向 OpenPnP 贴片机的独立配置向导：在一个页面里选择主板与硬件，自动计算步距、校验引脚，并同步生成主板 `config.txt` 与上位机 `machine.xml`。

> 当前状态：v2 原型，单文件、零依赖。先在独立仓库完善，暂不修改 OpenPnP 本体。

## 功能

- 三步向导：选择主板 → 轴参数与引脚 → 机器结构与实时调试
- 步距自动换算：步进角 × 细分 × 齿距 / 齿数 → `steps_per_mm`
- 引脚分配与冲突高亮
- `config.txt` / `machine.xml` 实时预览、复制、下载
- 方向反转、点动、气阀与补光灯测试（离线预览）

## 快速开始

无需构建，直接打开 `index.html` 即可。推荐用本地 HTTP 服务，避免浏览器对本地文件的限制：

```bash
python3 -m http.server 8080
```

访问 `http://localhost:8080`，建议使用 Chrome / Edge。

> 当前页面中的串口连接与写入为离线演示。真实的 Web Serial 读写需要在支持该 API 的浏览器中直接运行，并确保没有其他软件占用串口。

## 目录结构

```text
.
├── index.html    # 单文件应用（样式、结构、逻辑）
├── README.md
└── .gitignore
```

## 路线图

### M1 安全与可用性

- [ ] 串口写入改为等待 `ok` 的发送队列，避免丢指令
- [ ] 引脚冲突未解决时禁止导出与写入
- [ ] 修复串口日志的 XSS（改用 `textContent`）
- [ ] 写入前备份现有配置，使用临时文件 + 校验 + 替换
- [ ] 复制/下载失败处理与 URL 释放
- [ ] 重复连接、断开与 `pipeTo` 异常处理

### M2 配置正确性

- [ ] 主板差异数据化（board profiles：引脚表、驱动类型、电压）
- [ ] 行程、归位方向与限位引脚的一致性校验
- [ ] CoreXY 下 X/Y `steps_per_mm` 必须一致的约束
- [ ] 补全 `machine.xml`：`driver-id`、步距、软限位、`HOME_COMMAND` / `MOVE_TO_COMMAND`、底部相机
- [ ] 非法输入（0、空、负数、过大值）显式报错，禁止静默回退
- [ ] 删除或实现当前无效果的控件（Z 传动方式、相机模式、供电电压）

### M3 读取与备份

- [ ] 通过 File System Access API 选择 TF 卡目录，读取并备份 `config.txt`
- [ ] 可选：通过串口 `cat /sd/config.txt` 读取
- [ ] 读回内容与页面生成结果做 diff，确认后再写入

### M4 与 OpenPnP 集成（后续）

- [ ] 调研集成方式：独立插件、外部工具，或 OpenPnP 驱动扩展
- [ ] 仅在独立项目稳定、接口明确后再修改 OpenPnP 本体

## 设计约束

- 维持零依赖，便于通过 GitHub Pages 直接托管
- 固件配置逻辑留在本项目，不塞进 OpenPnP 上游
- OpenPnP 本体为 GPLv3，后续集成时需评估许可证影响

## 部署

GitHub Pages：仓库 Settings → Pages → Source 选择 `main` 分支根目录，保存后即可通过 Pages 地址访问。

## License

待定。首次公开发布前需要确定许可证（如 MIT、Apache-2.0 或 GPLv3）。
