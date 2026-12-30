# 智联 Auto

> [!CAUTION]
> **非常重要：务必使用 HMS-OSS 或类似的隐藏模块对本模块进行隐藏，防止被智联招聘官方检测到。**

智联招聘全自动投递与 AI 求职助手，支持 LSPosed / Zygisk 双模式，控制端采用 Miuix（HyperOS 风格）设计。

- 作者：**by.酷安：苏格拉没有底寻雾启示**
- 源码：https://github.com/VAHua/ZhilianAuto
- 作用域：`com.zhaopin.social`
- 环境：Android 8.0+ / LSPosed（或 Xposed）或 Magisk + Zygisk / 智联招聘

## 功能

- 岗位名称包含词、排除词，岗位详情包含/排除关键词，公司包含/排除词、标签包含/排除词
- 地区模糊匹配（输入省份自动匹配下辖城市）、薪酬区间（上下限，支持单边留空）
- 招聘者活跃状态多选过滤：在线 / 今日活跃 / 3日内活跃 / 本周活跃等
- 智联 官方经验要求、学历要求过滤
- 公司黑名单、历史投递去重、同公司本地缓存去重、多套求职方案
- UI 自动点击投递 / 沟通与 L2 后端直投（调用内部 positionApply 接口，失败自动回退 UI 点击）
- 自定义招呼语：首次沟通自动写入打招呼面板，多条可用单独一行 `---` 分隔随机轮换
- 先预加载列表到底部再回到顶部，自动下滑加载更多
- 智联 内可拖拽、可最小化的 Material 3 悬浮控制窗，一键启停
- 实时日志、扫描/匹配/成功/跳过/失败仪表盘
- 后台/锁屏持续运行；随机延迟、运行时段、随机长休息与每日上限自动停机
- **简历中心**：支持 PDF / DOCX / TXT 上传，AI 分析核心技能、工作经验、教育背景，生成个性化自我介绍
- **AI 设置**：内置 DeepSeek / 硅基流动 / 火山引擎 / 阿里云百炼 / 讯飞星火 / 智谱 / Kimi / MiniMax / 百度千帆 / OpenAI / Gemini / OpenRouter / OpenCode Go 等接口与多模型预设，也支持任意 OpenAI 兼容接口
- **AI 聊天处理**：结合简历、岗位名与最近 20 条聊天记录生成回复，并结构化判断继续沟通 / 拒绝 / 婉拒 / 约面试 / 发简历
- **拒绝识别**：本地规则 + AI 双重识别，拒绝/婉拒只记录不回复
- **自动发简历**：HR 提到“简历/附件”时自动同意请求或发送附件简历，并按岗位匹配多份简历
- **投递数据分析**：近 7/14 天趋势、岗位分布 TOP5/TOP10、地区分布 TOP5/TOP10、状态统计
- **Miuix UI**：HyperOS 风格页头与圆角卡片、SuperSwitch / SuperArrow 设置项、胶囊 Chip、Miuix 底部导航、跟随系统深色模式
- **模式检测**：仪表盘模块状态行显示当前为 LSPosed 模式还是 Zygisk 模式
- **KSU WebUI（Zygisk 版）**：在 KernelSU WebUI 中查看注入状态、开启 / 关闭 Hook 注入、重启目标应用；关闭后目标应用重启即不再加载 Hook
- **自动检测更新**：启动时检查 GitHub Release，发现新版本在仪表盘与关于页提示；支持应用内下载 APK、显示进度、按资产 SHA-256 digest 校验完整性并拉起系统安装
- **新手向导与帮助中心**：首次启动 4 步向导（使用须知、权限与保活、LSPosed / Zygisk 注入方式、示例流程）；权限引导实时检测悬浮窗 / 通知 / 电池优化 / 目标应用并一键前往设置；帮助中心内置权限、上手、刷入步骤与常见问题排障
- **诊断中心**：环境与权限自检、模块心跳与运行模式、AI 配置测试、最近日志预览，支持一键复制 / 分享脱敏诊断报告（自动遮蔽 API Key / Token）
- **配置与数据备份 / 恢复**：导出 / 导入 JSON 备份，覆盖用户配置、AI 配置（可选含 API Key）、简历、黑名单、去重库、求职方案、投递记录、聊天记录、统计与日志；导入前摘要确认并使用数据库事务写入
- **与油猴脚本对齐**：HR 在线优先、岗位匹配度排序、按地区顺序分组、断点续投、风控提示分级（冷却 / 每日上限 / 验证码与账号安全暂停）、关键消息提醒与人工接管（诊断中心可恢复）、日志分享
- **备份 JSON 与油猴脚本（v1.7.0）互通**：schema 1 共享格式，支持双向导入导出，不含 API Key 时保留当前设备 Key

## 安装

1. 安装 APK
2. LSPosed 中启用模块并勾选作用域 **智联招聘**
3. 强制停止 智联招聘
4. 打开 智联 Auto 配置规则并保存
5. 按需在「简历」页上传简历并 AI 分析；在「配置 → AI 设置」填写 API Key
6. 打开 智联招聘职位列表页，悬浮窗点「开始自动投递」

> 也提供 Zygisk 独立版 `Zhilian_Auto_Zygisk_*.zip`，刷入 Magisk/KernelSU 后重启即可，不需要 LSPosed。不要同时启用 LSPosed 版和 Zygisk 版。

## 安全建议

- 设备或账号已被平台限制时，本模块无法解除限制，请通过官方渠道申诉。
- 每日建议 20-40 次，间隔 4-9 秒，并开启随机长休息与运行时段。
- 多条招呼语可用单独一行 `---` 分隔，随机轮换。
- 不需要时关闭悬浮窗；LSPosed 中配合隐藏 / DenyList / Shamiko 使用。

## 相关项目

- **BOSS 直聘版 Android 插件（BOSS Auto）**：[GitHub](https://github.com/VAHua/BossAuto) ｜ [最新 Release](https://github.com/VAHua/BossAuto/releases/latest) ｜ [Xposed 仓库](https://github.com/Xposed-Modules-Repo/io.github.vahuaer.bosshelper)

## 友情链接

- **BOSS海投助手（浏览器脚本）**：[Greasy Fork](https://greasyfork.org/zh-CN/scripts/611004-ai-boss%E6%B5%B7%E6%8A%95%E5%8A%A9%E6%89%8B) ｜ [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/9655) ｜ [GitHub](https://github.com/VAHua/boss-haitou)
- **智联海投助手（浏览器脚本）**：[Greasy Fork](https://greasyfork.org/zh-CN/scripts/611163-ai-%E6%99%BA%E8%81%94%E6%B5%B7%E6%8A%95%E5%8A%A9%E6%89%8B) ｜ [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/9670) ｜ [GitHub](https://github.com/VAHua/zhilian-haitou)
- **猎聘海投助手（浏览器脚本）**：[Greasy Fork](https://greasyfork.org/zh-CN/scripts/613712-ai-%E7%8C%8E%E8%81%98%E6%B5%B7%E6%8A%95%E5%8A%A9%E6%89%8B) ｜ [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/9923) ｜ [GitHub](https://github.com/VAHua/liepin-haitou)
- **前程无忧51job海投助手（浏览器脚本）**：[Greasy Fork](https://greasyfork.org/zh-CN/scripts/613832-ai-%E5%89%8D%E7%A8%8B%E6%97%A0%E5%BF%A751job%E6%B5%B7%E6%8A%95%E5%8A%A9%E6%89%8B) ｜ [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/9935) ｜ [GitHub](https://github.com/VAHua/51job-haitou)
- **鱼泡招聘海投助手（浏览器脚本）**：[Greasy Fork](https://greasyfork.org/zh-CN/scripts/613833-ai-%E9%B1%BC%E6%B3%A1%E6%8B%9B%E8%81%98%E6%B5%B7%E6%8A%95%E5%8A%A9%E6%89%8B) ｜ [ScriptCat](https://scriptcat.org/zh-CN/script-show-page/9936) ｜ [GitHub](https://github.com/VAHua/yupao-haitou)

## 支持作者

如果这个项目对你有帮助，欢迎请作者喝杯咖啡。应用内「关于」页已内置微信与支付宝赞赏码。

## 开源致谢

- Xposed Framework / XposedBridge API（rovo89 及社区，Apache-2.0）
- LSPosed / LSPlant（LSPosed Developers，GPL-3.0 / LGPL-3.0）
- Dobby（LSPosed / jmpews，Apache-2.0）
- Miuix（YuKongA 及贡献者，Apache-2.0，HyperOS 风格 Compose UI）
- AndroidX / Jetpack Compose / Material Components（Google，Apache-2.0）
- Apache PDFBox Android（Tom Roush，Apache-2.0）
- Room、Kotlin、Kotlin Coroutines（Google / JetBrains，Apache-2.0）

本项目以 GPL-3.0 开源。
