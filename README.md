# HMSproject · 医疗帮 — 智慧医疗物联网系统

一个「Android 客户端 + Flask 服务端」的智慧医疗项目：面向医院场景，提供就医流程引导、室内定位与导航、检查报告/处方查看、输液监控、护士站地图调度，以及基于大模型的辅助诊断建议。适用于课程设计、毕业设计或医疗物联网原型验证。

## ✨ 功能概览

### Android 客户端（Kotlin，应用名「医疗帮」）

- **登录**：患者 / 管理员账号登录（`Login`）。
- **就医流程引导（Fragment1）**：按「挂号 → 排队 → 就诊 → 检验 → 取药 → 完成」展示当前就诊步骤。
- **地图与定位（Fragment2）**：集成百度地图 SDK，通过 MQTT 接收服务端推送的位置消息并在地图上实时刷新标记。
- **报告与处方（Fragment3）**：拉取诊断报告、影像图片与药品信息并表格化展示。
- **健康商城 / 资讯（Fragment4）**：轮播 Banner + 列表展示。
- **实时通信**：Eclipse Paho MQTT 客户端（`Utils/MqttHelper.kt`），支持断线重连。

### Flask 服务端

- **账号体系**：管理员与患者两套账号（`AdminUser` / `PatientUser`），Flask-Login 会话管理，SQLAlchemy + MySQL（`hms_user` 库），密码使用 pbkdf2 哈希存储。
- **病区地图与路径规划**：读取 `data.xlsx` 的节点 / 障碍物 / 楼梯表与 `map/*.dxf` 平面图（ezdxf），用 networkx + shapely 构建多层室内图并计算避障最短路径；接口 `/graph`、`/graph/devicepos` 返回图数据、设备位置、规划路径与障碍物。
- **设备接入与调度**：华为云 IoTDA MQTT 消息经 `/mqtt/on-message` 转交 `DeviceSets` 处理设备注册、目标设置、位置更新等。
- **输液监控与护士站**：`/map-nurse`、`/map-nurse/finishInfusion`、`/infusion-submit`，SocketIO 实时推送输液进度与报警。
- **报告与处方**：`/report`、`/report-files/<patients>/<filename>`、`/medicine/Prescribe`、`/medicine/get`、`/upload-userpic`。
- **AI 辅助诊断**：`AIchat.py` 调用智谱 GLM-4，根据咳嗽 / 发热 / 初诊复诊给出分点诊断建议，前端通过 `/map/ai-chat` 获取。
- **后台页面**：Bootstrap 风格管理端模板，含地图、护士站、输液、个人中心、患者注册等页面。

## 📁 项目结构

```
HMSproject/
├── app/                                   # Android 客户端（Kotlin + Gradle）
│   ├── build.gradle.kts                   # compileSdk 33 / minSdk 30，百度地图、Paho MQTT 等依赖
│   └── src/main/
│       ├── AndroidManifest.xml            # 权限、Activity、百度地图 AK
│       ├── java/com/example/hmsproject/
│       │   ├── Login.kt / MainPageActivity.kt
│       │   ├── Fragment1~4.kt             # 就医流程 / 地图 / 报告 / 商城
│       │   ├── Utils/MqttHelper.kt        # MQTT 连接与重连
│       │   ├── Utils/BaiduMapManager.kt
│       │   └── Adapter/                   # ViewPager、商品列表适配器
│       └── res/                           # 布局、图标、主题、字符串
└── server/                                # Flask 服务端
    ├── server.py                          # 路由入口（SocketIO 监听 0.0.0.0:8880）
    ├── DeviceSets.py                      # 设备状态、输液、路径等业务逻辑
    ├── graph.py                           # 多楼层室内图构建与路径规划
    ├── UserSet.py                         # 应用配置、数据库模型与登录管理
    ├── tools.py                           # 角度、点到线段距离等工具函数
    ├── AIchat.py                          # 智谱 GLM-4 辅助诊断
    ├── requirements.txt
    ├── data.xlsx                          # 节点 / 障碍物 / 楼梯数据
    ├── map/                               # DXF 平面图与 graph.json
    ├── static/ · templates/               # 管理端前端资源
    └── assets 相关：medicine.json、graph.js、map 页面
```

## 🚀 快速开始

### 1. 启动服务端

前置条件：Python 3.9+、MySQL 8、可用的 MQTT Broker。

```bash
cd server
pip install -r requirements.txt
pip install pymysql          # SQLAlchemy 连接串使用 mysql+pymysql
```

配置项位于 `server/UserSet.py`：

| 配置项 | 说明 |
| --- | --- |
| `SQLALCHEMY_DATABASE_URI` | MySQL 连接串，默认 `mysql+pymysql://root:123456@localhost/hms_user`，需提前创建 `hms_user` 库 |
| `MQTT_BROKER_URL` / `MQTT_USERNAME` / `MQTT_PASSWORD` | 华为云 IoTDA 实例地址与设备接入凭据 |
| `SECRET_KEY` | Flask 会话密钥 |

`server/AIchat.py` 中填写智谱 API Key。然后启动：

```bash
python server.py     # SocketIO 运行在 http://0.0.0.0:8880
```

首次使用访问 `/register` 注册管理员账号（默认以 `admin` 作为管理员标识），患者端使用 `/register-patient` 或 App 内注册。

### 2. 编译运行 Android 客户端

用 Android Studio 打开 `HMSproject` 根目录（Gradle 工程，Kotlin），同步后运行到 Android 11（API 30）及以上的真机或模拟器。

相关配置位置：

| 位置 | 内容 |
| --- | --- |
| `app/src/main/AndroidManifest.xml` | 百度地图 `com.baidu.lbsapi.API_KEY` |
| `app/src/main/java/com/example/hmsproject/Utils/MqttHelper.kt` | MQTT Broker 地址 `host` |
| `Fragment2.kt` / `Fragment3.kt` 等 | 服务端地址（如 `https://hms.1149528.xyz/...`） |
