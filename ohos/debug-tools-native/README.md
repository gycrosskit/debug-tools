# GY CrossKit 鸿蒙 Debug Tools

Maven 保持已发布的 `1.0.3`；本轮私有 OHPM `1.0.4` 候选尚未发布，最低 HarmonyOS API20（6.0.0），target 保持 API22（6.0.2）。候选发布后安装命令：`ohpm install @gycrosskit/debug-tools-native@1.0.4`。以 Jenkins 发布回执和 Registry 精确版本安装结果为准。模块职责、五入口与验证范围见[功能与平台差异](../../docs/功能与平台差异.md)。

将 `GycDebugToolsModule.MODULE_NAME` 注册到 Kuikly renderer；每页持有对应 Module。宿主声明 `ohos.permission.ACCELEROMETER`，在允许调试工具的生命周期内启动/停止摇动。

Token 使用持久 HUKS AES-256-GCM，独立随机 nonce，prefs 只存密文。草稿/待提交记录只保存用户输入与文件标识；文件内容和自动诊断证据由宿主持有。目录、alias 和键名须按品牌/产品隔离，升级继续注入相同值。

`configure` 完成后才读取 Store；`startShake` 返回真实传感器注册结果。Kotlin 桥等待异步原生回执，不能把排队当作 STARTED。销毁停止传感器并撤销回调，取消不等于已完成落盘被撤销。

最低接口要求 API12；本轮仅降低 compatible 至 API20，不改变 HUKS、偏好、namespace/alias、传感器或 Module 行为。最终 HAR 最低版本与精确安装消费须经受管入口验证，接口版本不代替实际产物或设备证据。编译与设备 HUKS/传感器验收分开记录。
