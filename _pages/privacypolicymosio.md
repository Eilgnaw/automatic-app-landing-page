---
layout: page
title: Mosio 隐私政策
include_in_header: false
---

# Mosio 隐私政策 / Privacy Policy

**最后更新日期 / Last Updated:** 2026年12月27日 / December 27, 2026

---

## 中文版本

### 一、适用范围

本隐私政策适用于 **Mosio**（以下简称“本应用”，包括 iOS/iPadOS 与 Android / Google Play 版本）。Mosio 是一款 AI 小组件创作与管理工具，采用 **本地优先存储** 与 **自带模型密钥（BYOK）** 架构，不提供开发者账号系统、不展示广告，也不包含第三方广告追踪 SDK。

### 二、我们不收集的数据

开发者不运营用于收集用户个人数据的后端服务器。本应用不会向开发者收集、上传、出售或共享您的个人身份信息，包括但不限于：

- 姓名、电话号码、电子邮件地址或其他身份信息；
- 您配置的 AI 模型 API Key；
- 您的 AI 对话记录、小组件布局、脚本、参考图片或 `.omni` / `.mosio` 组件包；
- 广告标识符（IDFA / AAID）、跨应用追踪标识符或广告定向数据。

### 三、自带模型接口（BYOK）与第三方网络请求

1. **AI 模型接口：**本应用支持您自行配置 OpenAI、Anthropic Claude、Google Gemini 或其他兼容接口地址与 API Key。
   - API Key 仅加密保存在您设备的 **iOS 系统钥匙串（Keychain）** 或 **Android Keystore（AES-256-GCM）** 中，仅在发起请求时直接发送至您自行配置的目标接口，不经过开发者服务器中转；
   - 当您使用 AI 创作或编辑小组件时，您输入的提示词、相关组件定义、主动添加的参考图片，以及在开启“视觉识别支持”时自动生成的组件预览图，会直接发送至您选择的模型服务商；此类数据处理受对应模型服务商的隐私政策约束。
2. **自定义小组件数据源：**如果您创建或导入的小组件脚本主动访问外部网络 API（例如天气、汇率、RSS 或局域网设备），相关请求由您的设备直接发起，并仅访问脚本所指定的接口地址。

### 四、系统权限说明

本应用仅在您使用对应功能或添加相关类型的小组件时，按需申请以下系统权限，您可随时在系统“设置”中管理或关闭：

- **通知与前台服务（Android）：**仅用于在 AI 后台生成小组件期间维持任务执行并向您展示实时生成进度通知。
- **照片 / 媒体选择（iOS & Android）：**仅用于读取您主动选择的图片，作为 AI 设计小组件的参考图或小组件本地背景素材。
- **健康（iOS HealthKit 读取与写入）：**仅用于在小组件中本地展示您的健康指标，或在交互式小组件中保存您主动记录的数据。**从 HealthKit 获取的数据仅在您的设备本地使用，绝不用于广告、营销、数据经纪或信息挖掘，也绝不会上传给开发者或与无关第三方共享。**
- **日历、定位与天气、蓝牙（iOS）：**仅用于在设备本地为对应类型的小组件展示日程、位置天气或蓝牙状态。

### 五、本地存储与可选诊断日志

- **本地数据：**您的聊天会话、小组件文件、偏好设置及导入/导出的 `.omni` / `.mosio` 组件包仅存储在本应用的本地沙盒（及 iOS App Group 容器）中，用于在主应用与桌面小组件之间共享数据。
- **可选诊断日志：**（如适用）“保存 AI 调用日志”功能默认关闭，开启后仅在设备本地记录请求耗时、Token 用量等调试信息（**不包含 API Key 或图片内容**），仅在您主动导出时离开设备，您可随时一键清空。
- **数据删除：**您可在应用内随时删除任意小组件、对话记录、模型配置或日志；卸载本应用将移除设备本地保存的全部应用数据。

### 六、应用内购买、订阅与 RevenueCat

Mosio Pro 的月度订阅、年度订阅及一次性终身买断按平台分别处理：

- **iOS / iPadOS（Apple App Store）：**通过 Apple StoreKit 处理。支付、账单、续费与退款由 Apple 独立完成，受 [Apple 隐私政策](https://www.apple.com/legal/privacy/) 约束。
- **Android（Google Play & RevenueCat）：**支付与账单由 **Google Play** 独立处理（受 [Google 隐私政策](https://policies.google.com/privacy) 约束），开发者无法获取您的银行卡或付款账户信息。为在无自有后端架构下安全验证订阅与买断权益、支持跨设备恢复购买，Android 版本集成了 **RevenueCat SDK**：
  - RevenueCat 仅通过 **HTTPS 加密传输**处理您的**购买记录（Purchase history）**与自动生成的**匿名应用内用户标识符（Anonymous App User ID）**，用途严格限定为**应用功能（验证与同步 Mosio Pro 权益）**；
  - 上述数据不会与您的姓名、邮箱、AI 对话、小组件内容或 API Key 关联，也不会出售或用于广告投放；
  - 相关数据处理受 [RevenueCat 隐私政策](https://www.revenuecat.com/privacy/) 约束。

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

This Privacy Policy applies to **Mosio** (the “App”), including both its iOS/iPadOS and Android (Google Play) versions. Mosio is an AI-powered widget authoring and management studio built on a **local-first storage** and **Bring Your Own Key (BYOK)** architecture. The App provides no developer account system, displays no advertisements, and integrates no third-party advertising or cross-app tracking SDKs.

### 2. Data We Do Not Collect

The developer does not operate backend servers to collect or store your personal data. The App does not collect, upload, sell, or share personally identifiable information with the developer, including:

- Your name, phone number, email address, or other identity details;
- Your configured AI provider API keys;
- Your AI chat history, widget layouts, scripts, reference images, or `.omni` / `.mosio` packages;
- Advertising identifiers (IDFA / AAID), cross-app tracking identifiers, or ad-targeting data.

### 3. Bring Your Own Key (BYOK) & Third-Party Network Requests

1. **AI Model Endpoints:** You may configure your own OpenAI, Anthropic Claude, Google Gemini, or compatible endpoints and API keys.
   - API keys are stored locally in the encrypted **iOS Keychain** or **Android Keystore (AES-256-GCM)** and are sent directly only to the endpoint you configure, never proxied through developer servers.
   - When you generate or edit widgets with AI, your prompts, relevant widget definitions, reference images you explicitly attach, and (when Vision Support is enabled) rendered widget preview images are sent directly to your chosen model provider. That provider’s handling of data is governed by its own privacy policy.
2. **Custom Widget Data Sources:** If a widget you create or import fetches external API data (such as weather, exchange rates, RSS feeds, or local LAN devices), those requests are made directly from your device to the endpoints specified in the widget.

### 4. System Permissions

The App requests optional system permissions only when needed by features or widgets you choose to use. You may revoke any permission at any time in your device Settings:

- **Notifications & Foreground Service (Android):** Used solely to keep active AI widget generation running reliably if you switch apps and to show live progress notifications.
- **Photos / Media Picker (iOS & Android):** Used solely to access photos you explicitly select as AI design references or local widget assets.
- **Health (iOS HealthKit Read & Write):** Used solely to display health metrics in your widgets or save metrics you explicitly record via interactive widgets. **HealthKit data is processed locally on your device, is never used for advertising, marketing, or data brokering, and is never transmitted to the developer or shared with unauthorized third parties.**
- **Calendars, Location & Weather, Bluetooth (iOS):** Used solely to display calendar events, location-based weather, or local Bluetooth state in widgets.

### 5. Local Storage & Optional Diagnostic Logs

- **Local Data:** Chat sessions, widgets, preferences, and `.omni` / `.mosio` packages are stored locally within the App’s device sandbox (and iOS App Group container) to share widget data between the app and Home Screen widgets.
- **Optional Diagnostic Logs:** Where available, “Save AI Call Logs” is off by default. When enabled, it records only timing, token usage, and diagnostic metadata locally (**never API keys or image data**). Logs leave your device only if you explicitly export them, and can be cleared anytime.
- **Data Deletion:** You can delete widgets, chats, model profiles, and logs within the App at any time. Uninstalling the App removes locally stored app data.

### 6. In-App Purchases, Subscriptions & RevenueCat

Mosio Pro subscriptions (Monthly, Annual) and the one-time Lifetime purchase are handled per platform:

- **iOS / iPadOS (Apple App Store):** Processed exclusively by Apple StoreKit. Billing, renewals, and refunds are managed by Apple under [Apple’s Privacy Policy](https://www.apple.com/legal/privacy/).
- **Android (Google Play & RevenueCat):** Payments and billing are processed by **Google Play** under [Google’s Privacy Policy](https://policies.google.com/privacy); the developer never receives your payment card details. To securely verify purchase entitlements and support purchase restoration without running a custom backend, the Android App uses the **RevenueCat SDK**:
  - RevenueCat processes only **purchase history / store receipts** and an automatically generated **anonymous App User ID**, transmitted strictly over **HTTPS encryption**, solely for **App functionality** (verifying and syncing Mosio Pro entitlements).
  - This data is never linked to your name, email, AI chats, widgets, or API keys, and is never sold or shared for advertising.
  - Such processing is governed by [RevenueCat’s Privacy Policy](https://www.revenuecat.com/privacy/).

### 7. Children’s Privacy

The App is not directed to children under 13 and does not knowingly collect personal information from children.

### 8. Changes to This Privacy Policy

If the App introduces new data practices in the future, we will update this Privacy Policy on this page and revise the “Last Updated” date.

### 9. Contact Us

If you have questions or suggestions regarding this Privacy Policy, please contact us at:

- Email: [mail@umiibo.app](mailto:mail@umiibo.app)
