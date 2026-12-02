# 基于 SpacemiT K1 Muse Pi Pro 的 AI Agent 智能快递分拣中枢系统

速递智管面向社区驿站和校园快递点，以 SpacemiT K1 Muse Pi Pro（RISC-V）为主控，联动摄像头、步进电机滑台和机械夹爪，实现运单识别、自动入库、包裹查询、自助取件和异常处理。Qt 触屏终端、Web 管理后台和移动 App 共享 MySQL 中的包裹状态。

[项目报告（PDF）](SpacemiT-K1-MusePi-Pro-AI-Sorting-Hub.pdf) · [演示视频（MP4）](演示视频/SpacemiT-K1-MusePi-Pro-AI-Sorting-Hub.mp4)

## 系统流程

- **入库**  摄像头识别运单二维码，系统分配格口。K1 的 NPU 运行量化 YOLOv8n 进行目标检测，滑台通过 PID 闭环控制对准包裹，机械夹爪完成放置。
- **取件**  用户在 Qt 终端输入手机尾号，或通过 App 提交取件请求。K1 驱动滑台与夹爪将包裹移送至出口，并同步取件状态。
- **管理与 AI 助手**  Web 和 App 提供包裹管理、货架查看、异常工单和统计功能。OpenClaw 工具支持自然语言查件、异常上报和预约取件。

## 目录

| 路径 | 内容 |
| --- | --- |
| [Qt/ExpressSystem](Qt/ExpressSystem/) | Qt 5 / C++ 触屏终端、Python 视觉与硬件控制脚本、OpenClaw 工具 |
| [Web](Web/) | PHP + MySQL 业务接口和 Web 管理后台 |
| [APP](APP/) | React Native / Expo 移动端源码与 Android 构建说明 |
| [下位机](下位机/) | STM32F411 固件工程压缩包 [ARM.zip](下位机/ARM.zip) |
| [PCB](PCB/) | 下位机控制板和 IP6518 电源板工程 |
| [3D建模](3D建模/) | 滑台固定件、摄像头支架等 SolidWorks 零件 |
| [演示视频](演示视频/) | 系统运行演示 |

## 快速开始

1. **Web 与数据库**  按 Web 文档初始化 MySQL，并在 Web 接口中配置数据库连接。在根目录运行 `php -S localhost:8080 -t Web`，然后打开 `http://localhost:8080/login.html`。 [Web 部署文档](Web/README.md)
2. **Qt 终端**  在 Qt Creator 中打开 `Qt/ExpressSystem/ExpressSystem.pro`，使用 Qt 5、QMYSQL 驱动和 qmake 构建。按终端文档配置数据库、Python 环境及设备串口，再在 Muse Pi Pro 上运行。 [Qt 终端文档](Qt/ExpressSystem/README.md)
3. **移动 App**  在 `APP/sudizhiguan-app/src/config.js` 中配置 Web API 地址，进入 `APP/sudizhiguan-app` 运行 `npm install` 和 `npx expo start`。Android APK 可按 App 开发文档构建。 [App 开发文档](APP/sudizhiguan-app/README.md)

数据库连接使用 `YOUR_DB_PASSWORD` 作为密码示例，部署时需填写自己的值。Web 取件接口从 `QIANSAI_PICKUP_API_KEY` 环境变量读取密钥，板端取件轮询脚本中的 `YOUR_PICKUP_API_KEY` 需替换为同一个值。Qt 云端对话的密钥示例为 `YOUR_DASHSCOPE_API_KEY`。

## 许可证

本项目的原创软件及配套文档采用 [MIT 许可证](LICENSE)。第三方组件及素材遵循各自的许可条款，App 模板的许可声明见 [Expo 许可证](APP/sudizhiguan-app/LICENSE)。
