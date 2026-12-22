# HBM's Nuclear Tech CE 2.6.1.0 简体中文补丁（非官方）

适用于 Minecraft 1.12.2 Forge 的 **HBM's Nuclear Tech - Community Edition 2.6.1.0**。
本仓库包含两个配套文件：简体中文资源包，以及一个把硬编码英文提示替换为中文的模组 JAR。

> 这是非官方修改版，与 HBM/NTM 开发团队无关。安装前请先备份原模组 JAR。

## 文件

| 文件 | 说明 |
| --- | --- |
| `HBM-NTM-CE-zh_cn.zip` | 简体中文资源包（`assets/hbm/lang/zh_cn.lang`） |
| `[HBM的核科技社区版] NTM-CE-1.12.2-2.6.1.0.jar` | HBM CE 2.6.1.0 的汉化补丁版模组 JAR |

## 安装

1. 退出游戏，备份 `mods` 文件夹里原来的 `[HBM的核科技社区版] NTM-CE-1.12.2-2.6.1.0.jar`。
2. 用本仓库的 JAR 替换原模组。
3. 把 `HBM-NTM-CE-zh_cn.zip` 放入 `resourcepacks`，在 **选项 → 资源包** 中启用。
4. 确认游戏语言为简体中文，重启游戏。

## 改动说明

### 资源包

- 文本来自 [HBM CE 的 PR #1775](https://github.com/Warfactory-Official/Hbm-s-Nuclear-Tech-CE/pull/1775)（作者：muwenyan521）。
- 额外补齐了 19 个 PR 中没有、但本地 2.6.1.0 仍使用的键（取自模组内置的 `zh_cn.lang`）。
- 本地 `en_us.lang` 的 8606 个键现在都有对应中文条目。

### 模组 JAR

- 参照 PR #1775 的翻译，替换了 hardcoded 的英文提示字符串。
- 只改写了 class 文件中的字符串常量：83 个 class，297 条替换规则，共 307 处字符串。
- 不修改逻辑、注册名或物品 ID，也不包含 PR 中的 Java 逻辑重构。
- 覆盖物品/方块 tooltip、喷气背包说明、机器/辐射传感器提示、命令反馈、GUI 文本等。
- PR #1775 未收录的少量硬编码文本（部分日志/调试信息及旧文本）不在替换范围内，仍可能是英文。

## 来源与许可

- 上游项目：[Warfactory-Official/Hbm-s-Nuclear-Tech-CE](https://github.com/Warfactory-Official/Hbm-s-Nuclear-Tech-CE)
- 翻译参考：[PR #1775](https://github.com/Warfactory-Official/Hbm-s-Nuclear-Tech-CE/pull/1775)
- 项目许可：GNU GPLv3 / LGPLv3，详见 `LICENSE`、`LICENSE.LESSER` 和 `NOTICE`。
- 本仓库为非官方衍生补丁，遵循上游项目许可。如需更新 HBM，请重新应用本补丁，或恢复原版 JAR。
