# 鸿蒙工具箱 · DevToolbox

HarmonyOS 开发者工具箱：JSON 格式化、Base64、时间戳转换、颜色转换、UUID 生成。

**纯离线，无网络请求、无系统权限、无账号体系。** 所有计算在本地完成。

> 项目开发中，首个版本尚未发布。

## 计划中的工具

| 工具 | 说明 |
|---|---|
| JSON | 格式化、压缩、语法校验 |
| Base64 | 文本与 Base64 互转，支持 URL-safe |
| 时间戳 | 秒/毫秒互转，本地时间、UTC、ISO 8601 |
| 颜色 | HEX / RGB / HSL 互转，色块预览、对比度 |
| UUID | v4 批量生成，可选大写、无连字符 |

## 设计特点

- **插件化**：每个工具是一个独立模块，实现统一接口后注册即可出现在列表里
- **双端自适应**：手机单栏，平板双栏（断点 840vp）
- **跟随主题**：深浅色自动切换，图标两套资源
- **零依赖**：只用系统 API，不引入第三方库

## 环境要求

| 项 | 版本 |
|---|---|
| DevEco Studio | 26.0.1.450 及以上 |
| HarmonyOS SDK | API 26（HarmonyOS 6.0/7.0） |
| 设备 | HarmonyOS 7.0.0 模拟器或真机 |

## 构建

```bash
hvigorw --mode module -p product=default assembleHap
```

产物在 `entry/build/default/outputs/default/entry-default-signed.hap`。

安装到设备：

```bash
hdc install entry-default-signed.hap
hdc shell aa start -a EntryAbility -b <bundleName>
```

首次构建前需要在 DevEco Studio 里配置签名：

```
文件 → 项目结构 → 项目 → Signing Configs → 勾选「自动生成签名文件」
```

## 如何贡献一个新工具

1. 在 `entry/src/main/ets/tools/` 下新建目录，实现一个 `@Component`
2. 文件底部导出一个 `ToolPlugin` 对象（`id` / `name` / `desc` / `icon` / `keywords` / `builder`）
3. 在 `core/ToolPlugin.ets` 的 `TOOLS` 数组里注册

具体接口定义见 `entry/src/main/ets/core/ToolPlugin.ets`。

## 许可证

[MIT](LICENSE)
