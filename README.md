# 通用模组兼容启动器 (GIML)

**简体中文** | [English](README.en.md)

⚡ **Generic Interoperability Mod Launcher** — Mod兼容性、报错修复工具

<div align="center">
  <img src="icon.png" alt="GIML Icon" width="200">

  <p>
    <a href="https://github.com/CHN-HelloWorld/GIML/releases/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&amp;query=%24.tag_name&amp;label=version&amp;color=blue&amp;cacheSeconds=300" alt="最新发行版"></a>
    <img src="https://img.shields.io/badge/platform-Windows-lightgrey.svg" alt="Platform">
    <img src="https://img.shields.io/badge/license-Proprietary-red.svg" alt="License">
    <a href="https://github.com/CHN-HelloWorld/GIML/releases/latest"><img src="https://img.shields.io/github/downloads/CHN-HelloWorld/GIML/total" alt="Downloads"></a>
  </p>

  **💬 QQ 交流群：[1075913947](https://qm.qq.com/q/qYrUfeigeI)**
</div>

> **兼容性说明**：当前版本仅针对受支持的 PC 游戏客户端版本进行测试。兼容性可能随目标客户端的变化而变化，无法保证在所有设备或版本上正常运行。

---

## 📷 程序界面

<div align="center">

<details open>
<summary><b>📱 主界面</b></summary>
<br>
<img src="RunImage1.png" alt="GIML 4.0.0 主界面" width="80%">
</details>

<details>
<summary><b>⚙️ 设置界面</b></summary>
<br>
<img src="RunImage2.png" alt="启动与路径" width="80%">
<br><br>
<img src="RunImage3.png" alt="帧率与画面" width="80%">
</details>

<details>
<summary><b>🎨 个性化</b></summary>
<br>
<img src="RunImage4.png" alt="主题与背景设置" width="80%">
</details>

<details>
<summary><b>🔌 扩展功能</b></summary>
<br>
<img src="RunImage5.png" alt="自定义插件管理" width="80%">
</details>

<details>
<summary><b>📊 游戏时长统计</b></summary>
<br>
<img src="RunImage6.png" alt="游戏时长统计" width="80%">
</details>

</div>

> 截图仅作界面演示，插件路径与统计数据为示例。

---

## 📥 快速开始

### 系统要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11 |
| 权限 | 管理员权限（创建软链接需要） |
| 文件系统 | 所在盘符须为 NTFS |
| 显示 | 高 DPI 自适应，多显示器兼容 |

### 安装步骤

1. 从 [Releases](https://github.com/CHN-HelloWorld/GIML/releases) 页面下载最新版本
2. 解压到任意目录（NTFS 盘符）
3. **右键程序 → 以管理员身份运行**

### 首次配置
> 新安装 XXMI 的用户需要先用 XXMI 启动一次游戏，让 GIMI 完成初始化后再使用 GIML。

1. **按首次配置向导选择加载器文件夹** — 自动识别 GIMI / 3DMigoto，无需手动切换模式

2. **配置文件夹路径**

   | 模式 | 选择目标路径 | 必需内容 | 可选内容 |
   |---|---|---|---|
   | GIMI | XXMI 的 GIMI 目录 | Core、Mods、ShaderFixes 文件夹，d3dx.ini | d3dcompiler_47.dll、d3dx_user.ini |
   | 3DMigoto | 3DMigoto 程序目录（兼容 d3dxSkinManage 的 work 目录） | Mods、ShaderFixes 文件夹，3DMigoto Loader.exe、d3dx.ini | d3dcompiler_46.dll、d3dx_user.ini |

   `ShaderCache` 会在需要时自动创建。若选择“使用GIMI配套”，还需保留原加载器的 `d3d11.dll`。

3. **配置游戏路径并完成向导** — 选择游戏可执行文件，阅读并同意使用条款

4. **高级设置（可选）** — 在左侧导航打开 ⚙️ 设置，调整启动与路径、兼容与自动纠错、帧率与画面；插件在 🔌 扩展中管理

设置修改后会自动保存；若出现保存失败提示，请按提示修正后重试。

### 日常使用

> **管理员运行** → **点击启动** → **等待“启动完成”**

启动完成后，主窗口通常约 3 秒关闭，部分主题会先播放完成动效。关闭启动器后，游戏时长仍会继续记录。

> ⚠️ **公平游戏承诺**：若启用帧率调整功能，程序会在竞技、挑战或受限制场景中自动恢复原生帧率，仅在普通探索场景启用高帧率。严禁结合宏或其他作弊工具破坏游戏平衡。

---

## ⚙️ 设置说明

### 基础设置

路径：左侧 ⚙️ 设置 → 启动与路径 / 兼容与自动纠错

| 选项 | 说明 |
|---|---|
| DLL 版本 | 遇到"与服务器断开连接"或"非法工具"错误时可尝试切换版本 |
| 兼容方案 | 截流法 / 隐匿法 / 双生法 / 衣钵法，支持组合使用；衣钵法开启时，双生法不生效 |
| 截流法拦截模式 | 基础模式（不影响其他应用网络） / 增强模式（效果更强，会影响微信等应用网络） |
| 手动启动游戏 | 准备完成后进入等待，请按界面倒计时在 15 秒内手动启动游戏 |
| 延迟启动时间 | 自动启动游戏前的等待时间，范围 1–7000ms，默认 1000ms |
| 显示 GIMI 警告 | 控制 GIMI 警告输出，方便排查 Mod 加载问题（默认关闭）；与衣钵法的兼容性以界面提示为准 |
| 自动纠错 | 可选开启“虚空引擎”，监测并处理已知报错，支持设置监测时长、响应速度与修复后操作 |

### 帧率与画面

路径：左侧 ⚙️ 设置 → 帧率与画面

支持目标帧率、窗口模式、显示器选择、分辨率、HDR 等，相关设置需开启对应功能后生效。

- **仅高帧率模式**：只调整帧率，不加载 Mod。
- **手动启动游戏**：不支持由启动器应用窗口模式、分辨率等显示设置。

### 扩展功能

路径：左侧 🔌 扩展

**自定义插件**：

支持添加 `.dll`（游戏启动时加载）或 `.exe` 插件。EXE 可在游戏启动前、启动时或启动后运行，并可设置提前/延迟时间与独立启动参数。

**操作步骤**：**添加插件** → 选择 DLL / EXE → 输入路径或 **浏览** 选择文件 → 按需设置启动时机与参数 → **保存**

**排序与启停**：拖动插件左侧手柄调整顺序，使用旁边的开关启用或禁用；列表修改会自动保存，后续启动时按新配置执行。禁用无需删除文件，也不会卸载已加载到游戏中的插件。

> ⚠️ **注意**：
> - GIML 不检查插件合法性，请自行保证合规性，因插件造成的损失由用户承担。
> - 若插件在 GIML 下运行无效/异常/功能不全，说明该插件不兼容，请移除。

### 🎨 主题设置

- **路径**：左侧 🎨 个性化，也可点击首页的“个性化”按钮。
- **预设主题**：默认按主题开放时间自动选择；开启“自定义主题”后，可选择已开放的主题，或在每次启动时随机选择。
- **自定义背景**：统一应用于整个窗口，支持单张图片、图片文件夹或本地 MP4 / WebM 视频。图片文件夹可随机或按名称顺序更换，视频静音循环播放。
- **外观调整**：支持背景模糊、遮罩、亮度与配色等调整，可即时预览，并可单独调整设置页的柔化效果。
- **界面语言**：支持简体中文、English 与跟随系统，修改后自动保存，重启启动器生效。

### 📊 游戏时长统计

- **路径**：左侧 📊 统计，也可点击首页的时长按钮。
- **查看记录**：提供时长概览、游玩日历、趋势与会话历史，方便回顾游玩情况。
- **持续计时**：启动完成后关闭 GIML 仍会记录，直到游戏退出；系统睡眠时间不计入。
- **统计范围**：包括登录、加载、后台运行与挂机时间，仅记录实际观察到的游戏运行时间，不补录过去的游玩历史；数据仅在本机加密保存。

### 公告、帮助与更新

- **公告**：点击窗口右上角的铃铛查看公告与图文详情。
- **帮助**：左侧“帮助”提供常见问题搜索与分类，离线也可查阅随包或已缓存的内容。
- **更新**：左侧“更新”可检查新版本，支持下载暂停/继续、断点续传与代理；下载失败时自动尝试其他线路。

---

## 🚀 命令行自动启动GIML

> 适合进阶用户，用于创建快捷方式或批处理脚本实现一键启动。

**创建快捷方式**：
1. 右键桌面 → 新建 → 快捷方式
2. 目标路径填写 `"D:\启动器路径\GIML.exe" --auto-launch`（替换为实际路径）
3. 右键快捷方式 → 属性 → 高级 → 勾选"用管理员身份运行"

**批处理脚本示例**：
```batch
@echo off
cd /d "D:\启动器路径"
GIML.exe --auto-launch
```

> ⚠️ 使用前请确保已在界面中完成所有配置。配置有误时启动器会弹出错误提示并停止运行。

---

## ❓ 常见问题

### 启动与权限

<details>
<summary><b>提示"需要管理员权限"</b></summary>

右键程序 → 以管理员身份运行。
</details>

<details>
<summary><b>已用管理员启动，仍报错"创建软链接失败"</b></summary>

请检查启动器所在盘符的文件系统是否为 NTFS。若不是，请将启动器移动到 NTFS 盘符下。
</details>

<details>
<summary><b>运行 GIML 没反应</b></summary>

请依次检查：
1. 是否完整解压发行包，且启动器位于 NTFS 盘符
2. Windows 安全中心 → 保护历史记录中是否有拦截；仅在确认文件来自官方渠道后再处理误报
3. 更新显卡驱动后重试，包括设备使用的集成显卡驱动

若仍无效，则当前设备暂不支持 GIML。
</details>

<details>
<summary><b>出现 Windows Defender 白名单申请对话框</b></summary>

启动器的部分行为可能触发安全软件提示。请先确认程序来自官方渠道并查看拦截详情，再决定是否允许或添加例外；不建议为此关闭全部安全防护。
</details>

### 报错与防护

<details>
<summary><b>出现"与服务器断开连接"或"非法工具"错误</b></summary>

请依次尝试：
1. 关闭所有杀毒软件，确保三种防报错方案全部勾选。若报错，重新进游戏（不要关闭进程）再观察
2. 在 设置 → 基础 中切换 DLL 版本，推荐优先选择较高版本号（如 0.7.0、0.6.8）
3. 重启设备，清除报错缓存（工具需自行寻找），修复客户端，后台保持干净（无 Mod 管理器程序），关闭解帧功能和自动纠错功能后重试
</details>

<details>
<summary><b>四种防报错方案有什么区别？</b></summary>

| 方案 | 特点 |
|---|---|
| 截流法 | 过滤传输流量 |
| 隐匿法 | 传统方案，稳定可靠 |
| 双生法 | 更轻量、启动更快、针对性强 |
| 衣钵法 | 新一代兼容方案；与双生法不能同时生效，且不兼容 3DMigoto 模式。**手动启动时可能导致游戏崩溃，可尝试关闭后重试** |

请按界面提示选择可用组合，不必强行同时启用全部方案。
</details>

<details>
<summary><b>衣钵法和双生法为什么不能同时启用？</b></summary>

两者不能同时生效。开启衣钵法后，双生法选项会置灰并保留原有勾选，但本次不会生效；关闭衣钵法后可再次调整双生法。
</details>

<details>
<summary><b>截流法基础模式和增强模式有什么区别？</b></summary>

| 模式 | 特点 |
|---|---|
| 基础模式 | 不影响其他应用网络，效果一般 |
| 增强模式 | 效果更佳，但会影响微信等应用的网络 |

默认基础模式。若基础模式仍报错可切换增强模式。**使用增强模式无需配合火绒拦截。**
</details>

<details>
<summary><b>启动器报错与游戏版本不兼容</b></summary>

请依次尝试：

1. **检查游戏路径与版本** — 确认选中的是正确的游戏可执行文件，并更新到支持该客户端版本的 GIML。
2. **按提示处理证书问题** — 若版本校验提示系统证书异常，可使用启动器提供的自动修复
3. **检查游戏文件** — 通过官方启动器检查或修复游戏文件后重试；若仍不兼容，请通过官方渠道反馈

</details>

<details>
<summary><b>总是提示GIML违规通告</b></summary>

若提示检测到直播推流软件（如 OBS、直播姬等），请先结束直播并彻底关闭相关进程，再重新启动。本启动器严禁在直播环境下使用。

若提示设备已被限制或封禁，请查看具体提示并通过官方渠道反馈；关闭直播软件不会自动解除封禁
</details>

### Mod 与游戏

<details>
<summary><b>启动后不显示 Mod</b></summary>

请确认未开启“仅高帧率模式”，加载器路径与 Mod 文件完整，并检查是否启用了不兼容的 AI 插帧功能。
</details>

<details>
<summary><b>GIMI 不显示绿字</b></summary>

请关闭衣钵法
</details>

<details>
<summary><b>GIMI 产出的数据找不到 / 丢失</b></summary>

运行时数据位于启动器目录下的 `loader/X-GIMI`（GIMI）或 `loader/3DM-GIMI`（3DMigoto）。部分内容链接到原加载器目录，请按实际文件位置查看；4.0.0 首页不再提供旧版“工作目录”按钮。
</details>

<details>
<summary><b>游戏窗口不见 / 游戏崩溃</b></summary>

- 使用手动启动时，先尝试关闭衣钵法
- 使用了不兼容的 Mod —— 请排查并移除
- 将启动器目录整体上移一级，如之前是：D:\1\2\GIML，上移一级为：D:\1\GIML
- d3dx.ini 配置不正确 —— 请使用 XXMI-GIMI 或 3DMigoto-GIMI 官方配置文件，而非第三方整合
</details>

### 帧率与显示

<details>
<summary><b>帧率应该设置多少？</b></summary>

建议与显示器刷新率一致：60Hz→60FPS，144Hz→144FPS，240Hz→240FPS。程序会自动将上限设为显示器最高刷新率。
</details>

<details>
<summary><b>战斗场景帧率自动降低</b></summary>

若启用帧率调整功能，程序会在竞技、挑战或受限制场景中自动恢复原生帧率，仅在普通探索场景启用高帧率。严禁结合宏或其他作弊工具破坏游戏平衡。
</details>

<details>
<summary><b>显示器相关问题</b></summary>

- **拔掉显示器后启动失败** — 在 设置 → 帧率与画面 中重新确认显示器与分辨率，再尝试启动
- **切换显示器后分辨率变少** — 正常现象，程序根据当前显示器过滤可用选项
- **高分辨率 UI 异常** — 检查 Windows 显示设置中的缩放比例
</details>


---

## 👨‍💻 项目信息

| 项目 | 信息 |
|---|---|
| 名称 | GIML (Generic Interoperability Mod Launcher) |
| 版本 | [![最新发行版](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&query=%24.tag_name&label=version&color=blue&cacheSeconds=300)](https://github.com/CHN-HelloWorld/GIML/releases/latest) |
| 作者 | Aether |
| 许可证 | 专有软件许可证 (Proprietary License) |
| 更新时间（UTC） | [![最新发行版发布时间](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&query=%24.published_at&label=updated&color=brightgreen&cacheSeconds=300)](https://github.com/CHN-HelloWorld/GIML/releases/latest) |

<!-- 版本与更新时间均取自 GitHub /releases/latest 的 tag_name / published_at；发布最新正式版后自动刷新，受徽章与 GitHub 图片缓存影响可能稍有延迟。 -->

## 🤝 反馈与支持

- **GitHub Issues**：[提交问题或建议](https://github.com/CHN-HelloWorld/GIML/issues)
- **QQ 交流群**：[1075913947](https://qm.qq.com/q/qYrUfeigeI)

## 📜 许可证

本软件为专有软件（闭源），仅供个人学习、研究和非商业用途使用。详见 [LICENSE](LICENSE) 文件。

- ✅ 完全免费，禁止商业使用
- ✅ 若付费购买，请凭此说明退款
- ⚠️ 严禁倒卖或以“远程协助”“付费安装”“解决报错”等名义变相收费，请遵守使用规则；违规可能导致设备被限制或封禁，甚至项目停更
- ⚠️ 禁止反编译、修改或创建衍生作品
- ⚠️ 请低调使用，严禁大肆宣传

> **免责声明**：本工具仅供学习和研究使用。使用 Mod 可能违反游戏服务条款，请自行承担风险。我们不提倡在正式服务器使用 Mod，建议仅在私人服务器使用。

---

## 💝 赞赏支持

**⚠️ 本启动器依赖游戏生态，请优先考虑支持游戏而不是本启动器！**

如果您觉得本项目对您有帮助，可以通过以下方式支持开发者：

<p align="center">
  <img src="Appreciation code.png" alt="赞赏码" width="300">
</p>

<p align="center">
  <em>您的支持是我们持续更新的动力！</em>
</p>
