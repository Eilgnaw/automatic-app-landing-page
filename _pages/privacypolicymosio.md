---
layout: page
title: Mosio 隐私政策
include_in_header: false
---

# Mosio 隐私政策 / Privacy Policy

**最后更新日期 / Last Updated:** 2026年12月25日 / December 25, 2026

---

## 中文版本

### 一、适用范围

本隐私政策适用于 **Mosio**（以下简称“本应用”）。Mosio 是一款运行在 iOS/iPadOS 上的 AI 小组件创作与管理工具，采用 **100% 本地存储** 与 **自带模型密钥（BYOK）** 架构，不提供开发者账号系统、不展示广告，也不包含第三方统计或追踪 SDK。

### 二、我们不收集的数据

开发者不运营用于收集用户个人数据的后端服务器。本应用不会向开发者收集、上传、出售或共享您的个人信息，包括但不限于：

- 姓名、电话号码、电子邮件地址或其他身份信息；
- 您配置的 AI 模型 API Key；
- 您的 AI 对话记录、小组件布局、脚本、参考图片或 `.omni` 组件包；
- 广告标识符（IDFA）、设备追踪标识符、使用行为统计或广告定向数据。

### 三、自带模型接口（BYOK）与第三方网络请求

1. **AI 模型接口：**本应用支持您自行配置 OpenAI、Anthropic Claude、Google Gemini 或其他兼容接口地址与 API Key。
   - API Key 仅加密保存在您设备的 **iOS 系统钥匙串（Keychain）** 中，仅在发起请求时直接发送至您自行配置的目标接口，不经过开发者服务器中转；
   - 当您使用 AI 创作或编辑小组件时，您输入的提示词、相关组件定义、主动添加的参考图片，以及在开启“视觉识别支持”时自动生成的组件预览图，会直接发送至您选择的模型服务商；此类数据处理受对应模型服务商的隐私政策约束。
2. **自定义小组件数据源：**如果您创建或导入的小组件脚本主动访问外部网络 API（例如天气、汇率、RSS 等），相关请求由您的设备直接发起，并仅访问脚本所指定的接口地址。

### 四、系统权限说明

本应用仅在您使用对应功能或添加相关类型的小组件时，按需申请以下系统权限，您可随时在 iOS“设置”中管理或关闭：

- **健康（HealthKit 读取与写入）：**仅用于在小组件中本地展示您的健康指标，或在交互式小组件中保存您主动记录的数据。**从 HealthKit 获取的数据仅在您的设备本地使用，绝不用于广告、营销、数据经纪或信息挖掘，也绝不会上传给开发者或与无关第三方共享。**
- **日历（Calendar）：**仅用于在设备本地读取并展示您选择的日历日程。
- **定位与天气（Location & Apple WeatherKit）：**仅用于在前台或后台更新您设备所在位置的天气与地理信息小组件。
- **蓝牙（Bluetooth）：**仅用于在设备本地检测蓝牙开关状态以供小组件展示。
- **照片（Photo Library）：**仅用于读取您主动选择的图片，作为 AI 设计小组件的参考图或小组件本地背景素材。

### 五、本地存储与可选诊断日志

- **本地数据：**您的聊天会话、小组件文件、偏好设置及导入/导出的 `.omni` 组件包仅存储在本应用的本地沙盒与系统 App Group 容器中（用于在主应用与桌面/锁屏小组件扩展之间共享数据）。
- **可选诊断日志：**“设置 → 诊断日志”中的“保存 AI 调用日志”功能默认关闭。开启后仅在设备本地记录请求耗时、Token 用量、缓存命中、重试及工具告警信息（**不包含 API Key 或图片内容**），仅在您主动点击导出时才会通过系统分享面板分享；您可随时一键清空。
- **数据删除：**您可在应用内随时删除任意小组件、对话记录、模型配置或日志；卸载本应用将移除设备本地保存的全部应用数据。

### 六、应用内购买与订阅

Mosio Pro 的月度订阅、年度订阅及一次性永久买断均通过 **Apple App Store（StoreKit）** 处理。支付、账单、续费与退款均由 Apple 独立完成，开发者无法获取您的付款账户或银行卡信息。相关处理受 [Apple 隐私政策](https://www.apple.com/legal/privacy/) 约束。

### 七、儿童隐私

本应用不面向 13 周岁以下儿童，也不会有意收集任何儿童的个人信息。

### 八、隐私政策更新

若本应用未来调整功能或数据处理方式，我们将在本页面更新本隐私政策并标明最新更新日期。

### 九、联系我们

如您对本隐私政策有任何疑问或建议，请联系我们：

- 电子邮件：[mail@umiibo.app](mailto:mail@umiibo.app)

---

## English Version

### 1. Scope

This Privacy Policy applies to **Mosio** (the “App”). Mosio is an AI-powered widget authoring and management studio for iOS and iPadOS built on a **100% local storage** and **Bring Your Own Key (BYOK)** architecture. The App provides no developer account system, displays no advertisements, and integrates no third-party analytics or tracking SDKs.

### 2. Data We Do Not Collect

The developer does not operate backend servers to collect or store your personal data. The App does not collect, upload, sell, or share personal information with the developer, including:

- Your name, phone number, email address, or other identity details;
- Your configured AI provider API keys;
- Your AI chat history, widget layouts, scripts, reference images, or `.omni` packages;
- Advertising identifiers (IDFA), cross-app tracking identifiers, or behavioral analytics.

### 3. Bring Your Own Key (BYOK) & Third-Party Network Requests

1. **AI Model Endpoints:** You may configure your own OpenAI, Anthropic Claude, Google Gemini, or compatible endpoints and API keys.
   - API keys are stored locally in the encrypted **iOS Keychain** and are sent directly only to the endpoint you configure, never proxied through developer servers.
   - When you generate or edit widgets with AI, your prompts, relevant widget definitions, reference images you explicitly attach, and (when Vision Support is enabled) rendered widget preview images are sent directly to your chosen model provider. That provider’s handling of data is governed by its own privacy policy.
2. **Custom Widget Data Sources:** If a widget you create or import fetches external API data (such as weather, exchange rates, or RSS feeds), those requests are made directly from your device to the endpoints specified in the widget.

### 4. System Permissions

The App requests optional iOS system permissions only when needed by features or widgets you choose to use. You may revoke any permission at any time in iOS Settings:

- **Health (HealthKit Read & Write):** Used solely to display health metrics in your widgets or save metrics you explicitly record via interactive widgets. **HealthKit data is processed locally on your device, is never used for advertising, marketing, or data brokering, and is never transmitted to the developer or shared with unauthorized third parties.**
- **Calendars:** Used solely to read and display your calendar events locally in widgets.
- **Location & Weather (Apple WeatherKit):** Used solely to display and refresh location and weather data for widgets in the foreground or background.
- **Bluetooth:** Used solely to check local Bluetooth state for status widgets.
- **Photo Library:** Used solely to access photos you explicitly select as AI design references or local widget assets.

### 5. Local Storage & Optional Diagnostic Logs

- **Local Data:** Chat sessions, widgets, preferences, and `.omni` packages are stored strictly within the App’s local sandbox and App Group container (used to share widget data between the app and iOS Home/Lock Screen widget extensions).
- **Optional Diagnostic Logs:** “Save AI Call Logs” in Settings → Diagnostics is off by default. When enabled, it records only timing, token usage, cache hits, retries, and tool warnings locally on your device (**never API keys or image data**). Logs leave your device only if you explicitly export them, and you can clear them anytime.
- **Data Deletion:** You can delete widgets, chats, model profiles, and logs within the App at any time. Uninstalling the App removes locally stored app data.

### 6. In-App Purchases & Subscriptions

Mosio Pro subscriptions (Monthly, Yearly) and the one-time Lifetime purchase are processed exclusively by **Apple App Store (StoreKit)**. Billing, renewals, and refunds are managed by Apple, and the developer never receives your payment details. Such processing is governed by [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/).

### 7. Children’s Privacy

The App is not directed to children under 13 and does not knowingly collect personal information from children.

### 8. Changes to This Privacy Policy

If the App introduces new data practices in the future, we will update this Privacy Policy on this page and revise the “Last Updated” date.

### 9. Contact Us

If you have questions or suggestions regarding this Privacy Policy, please contact us at:

- Email: [mail@umiibo.app](mailto:mail@umiibo.app)
