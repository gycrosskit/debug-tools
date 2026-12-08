# 更新日志

## 1.0.4 （HAR 候选，尚未发布）

- 最低HarmonyOS兼容版本降至API20（6.0.0），target保持API22（6.0.2）；Maven仍为已发布1.0.3。
- 保持HUKS密文、namespace/alias、随机nonce、持久journal及传感器/Module生命周期行为，Renderer仍精确2.29.1。
- SDK打包、产物最低版本与精确消费另验，旧版发布和设备记录不能代算本轮。

## 1.0.3 （Maven）

- Maven 默认版本和独立消费者对齐现有 HAR/OHPM `1.0.3`，不重发 HAR、不新增 Pod/SPM。
- 沿用现有 core/Module、存储键冲突保护及生命周期合同；保留 JDK 21 构建与原字节码目标。
- Maven 归档已公开且精确公开产物核验通过；公开消费者编译与设备验收分别记录，旧 Tag、checksum 和历史验收保持原样。

## 1.0.3 （HAR 准备记录）

- 补齐包内当前版本更新记录，修复 OHPM 提交时缺少当前版本 CHANGELOG 的拒绝。
- 延续上一版组件能力及宿主可选的 Kuikly Renderer 范围；API、厂商依赖与生命周期行为不变。
- 使用新不可变 HAR 版本，不覆盖旧标签或制品；构建、公开消费、审核与 Registry 安装分别验收，当前尚未发布。

## 1.0.2（Maven / HAR）

- Kuikly sender 补齐同步回执、取消与 dispose 后清理，保留 journal、凭据 namespace 和不自动重发合同。
- Maven 与 HAR 为 `1.0.2`，不新增原生 Pod/SPM；Renderer 范围允许宿主选择 Kuikly 2.x，构建基线保持 2.29.1。
- 渠道状态以精确 Release/Registry 及消费收据为准；不覆盖历史标签、checksum 或设备验收。

## 1.0.1 - 2026-10-25

- 为本轮最新 dev 配套候选使用新版本，保留既有 1.0.0 标签和制品摘要；源码验证、制品生产与公开消费重新执行，当前尚未发布。

## 1.0.0（正式版准备，尚未发布）

- Maven / HAR 统一准备 `1.0.0`；当前安装示例与默认消费者同步，历史渠道记录保持原样。
- Kuikly 保持 `2.29.1` 系列、Kotlin 保持 `2.2.21-1.0.0`。
- Jenkins、冻结归档、精确公开消费及 Registry 安装待本轮真实收据；不代表设备或宿主业务验收。

## 2.29.1 基线调整（历史准备）

- Kuikly KMP 与宿主统一为 `2.29.1-2.0.21-ohos`，配套 iOS/OHOS Renderer 固定 `2.29.1`；同步配置与锁文件，后续随宿主升级。尚未发布，完整 SDK 与消费验证分别记录。

## 0.2.0-rc.7（准备中，2026-10-18）

- Android/iOS Store 拒绝相同物理键的配置，避免覆盖 journal；保留 OHOS 已有判重。
- iOS 构造失败通过 `@Throws` 交给调用方，接入须处理配置异常；移除未使用的 Kuikly Request 字段。
- 仅准备 Maven 候选，HAR 继续 0.2.0-rc.3；归档、完整 CI 和精确公开消费待该 RC 证据，真实设备、账号及宿主业务不由源码测试代验。
