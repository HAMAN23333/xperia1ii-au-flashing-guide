# Xperia 1 II（AU 版 SOG01）双卡 + 国行 5G 刷机操作手册

> 适用机型：Sony Xperia 1 II AU 版（型号 **SOG01**）
> 当前系统版本：**58.2.C.5.10**（属于 Android 12 固件家族，58.2 系列对应 Android 12）
> 目标：保留双卡功能 + 获得卡一国行三网 5G 支持
> 关键前提：**AU 版无需解锁 BL、无需 Root、无需 diag 端口**
>
> **✅ 实战已验证**：本手册已在 SOG01（58.2.C.5.10）实机刷机成功，结果：
> - 双卡正常识别可用
> - 中国移动 B41 频段正常工作
> - 国行三网兼容
>
> 实测刷机思路：阶段 3 单刷 **国行 XQ-AT72 的 modem 一个文件**，阶段 4 用 **XQ-AT42 日本公开版整包** + 替换国行 modem + 用港版 XQ-AT52 的 4 个 `oem*` 文件替换日版（防止 HSDPA 回落后返回 4G 延迟）。

---

## 一、风险与免责

1. 刷机存在变砖风险，特别是错刷分区或固件版本回滚（防回滚 anti-rollback）。
2. **Xperia 1 II 型号对应**：
   - **XQ-AT42** = **日本公开版（无锁双卡）** ← 本教程主刷固件
   - **XQ-AT72** = **国行（中国大陆）** ← 提取 modem 用
   - **XQ-AT52** = **港版（Hong Kong / SEA）** ← 备选 modem 和 oem 文件来源
   - **SOG01** = AU KDDI 日本运营商定制版（你的当前机型）
3. NFC 兼容性：SOG01 与 XQ-AT42 都是日本市场机器，**FeliCa NFC 兼容**；跨刷港版/国行后 FeliCa 可能不可用，但普通 NFC（公交/门禁）一般 OK。
4. 防回滚机制：Sony 固件版本号或安全补丁级别（SPL）变小可能被视为降级，因此**目标固件版本号、SPL 建议 ≥ 当前 58.2.C.5.10**。
5. 全过程会清空手机数据，请先备份。

---

## 二、所需工具清单

### 2.1 电脑端工具

| 工具 | 用途 | 下载来源 |
|------|------|----------|
| **Newflasher v57** | 用绿灯模式（Flash Mode）刷写 .sin 固件，是核心刷机工具 | [GitHub - munjeni/newflasher](https://github.com/munjeni/newflasher) 或 [XDA 官方贴](https://xdaforums.com/t/tool-newflasher-xperia-command-line-flasher.3619426/) |
| **XperiFirm v5.8.1** | 下载 Sony 官方固件（XQ-AT52 国行 / 日本公开版 / SOG01 等） | [XDA XperiFirm 官方贴](https://xdaforums.com/t/tool-xperifirm-xperia-firmware-downloader-v5-8-1.2834142/) |
| **Android SDK Platform-Tools（ADB + Fastboot）** | 备份数据、查询当前分区/版本，必要时切换 active slot | [Google 官方](https://developer.android.com/tools/releases/platform-tools) |

### 2.2 固件包

| 名称 | 型号 | 用途 | 获取方式 |
|------|------|------|----------|
| **国行最新固件** | **XQ-AT72** | 提取 `modem_*.sin` 作为国行 modem 来源 | XperiFirm → Xperia 1 II → **XQ-AT72** → CN |
| **日本公开版双卡固件** | **XQ-AT42** | 主刷固件，提供双卡支持 | XperiFirm → Xperia 1 II → **XQ-AT42** → JP |
| **港版固件（备选 modem 来源）** | **XQ-AT52** | 当国行 modem 出问题时的备选 | XperiFirm → Xperia 1 II → **XQ-AT52** → HK |
| **保命包** | **SOG01** | 刷砖时回滚到 AU 原版 | XperiFirm → Xperia 1 II → **SOG01** → KDDI JP |

> 提示：XperiFirm 下载完是一堆 .sin、.ta、.xml 文件，本身就可以喂给 Newflasher，不需要再解包。

### 2.3 配件

- **原装或品质好的 USB-C 数据线**（必须支持数据传输，不少劣质线只能充电）
- **电脑**：Windows 10/11 64 位（macOS / Linux 也行，但驱动和命令略有差异；本手册按 Windows 编写）

---

## 三、ADB / Fastboot 在这次刷机里的作用

**重要说明**：AU 版双卡刷机的"主力工具是 Newflasher，不是 fastboot**。** AU 版默认锁着 BL，fastboot 命令大多数没权限。但 ADB / Fastboot 在以下环节仍有用：

| 场景 | 命令 | 说明 |
|------|------|------|
| 检查 ADB 是否能连上手机 | `adb devices` | 应能看到设备序列号 |
| 查看当前固件版本 | `adb shell getprop ro.build.id` | 确认 58.2.C.5.10 |
| 查看当前 active slot | `adb shell getprop ro.boot.slot_suffix` | 输出 `_a` 或 `_b` |
| 查看分区表 | `adb shell ls -la /dev/block/bootdevice/by-name/` | 可看到所有分区 |
| 备份 user 数据（仅未加密路径） | `adb pull /sdcard/ ./backup` | 复制到电脑 |
| 进入 Fastboot 模式（蓝灯） | `adb reboot bootloader` | AU 版进入后只能读不能写 |
| 进入 Recovery（如需） | `adb reboot recovery` | 用于清缓存 |

> **Newflasher 自身可以切换 active slot**（无需 fastboot --set-active），命令是：
> ```
> newflasher.exe set_active:a
> ```
> 这一步不需要 BL 解锁权限。

---

## 四、详细操作步骤

### 阶段 0：环境准备（电脑端）

#### 0.1 安装 Platform-Tools（ADB + Fastboot）

1. 下载 `platform-tools-latest-windows.zip`
2. 解压到例如 `C:\platform-tools\`
3. 把该路径加入系统环境变量 PATH
4. 打开 CMD 输入 `adb version` 和 `fastboot --version`，能输出版本号即可

#### 0.2 安装 Newflasher 并安装 Sony 驱动

1. 把 `newflasher_v57.zip` 解压到 `D:\Xperia\Newflasher\`
2. 双击 `newflasher.exe`，按提示输入 `y` 让它在同目录生成 `Sony_Mobile_Software_Update_Drivers_x64_Setup.msi`
3. 双击该 .msi 安装 Sony 驱动
4. **重启电脑**（不重启驱动可能不生效）

#### 0.3 安装 XperiFirm 并下载固件

1. 下载 XperiFirm v5.8.1，解压
2. 运行 `XperiFirm.exe`
3. 左侧目录树展开 → Xperia 1 II → **XQ-AT52**
4. 下载下面两个：
   - **CN（China）** 或 **HK** 或 **TW** 区域的最新固件（用来提取 modem）
   - **Japan（Open）** 公开版（作为主刷固件）
5. 同时建议下载 **SOG01 KDDI JP** 的同版本号或更高版本固件，作为保命包

> XperiFirm 下载完默认在 `XperiFirm\FTF` 或 `XperiFirm\Firmwares` 目录，里面是按机型分文件夹。

---

### 阶段 1：手机端准备

1. **退出 Google 账号**（设置 → 账号 → Google → 删除账号）
2. **关闭锁屏密码 / PIN / 指纹**（设置 → 安全 → 屏幕锁定 → 无）
3. **关闭"查找我的设备"**（防止刷完无限激活）
4. 备份重要数据：照片、联系人、TF 卡可以不动
5. **检查当前版本**：设置 → 关于手机，确认是 **58.2.C.5.10**

> 防回滚提醒：你要刷的目标固件版本号必须 **≥ 58.2.C.5.10**。
> 在 XperiFirm 里选固件时看好版本号，例如 `58.2.A.7.93` 这种 5.10 之后的版本才安全。

---

### 阶段 2：通过 ADB 确认当前 active slot

1. 手机开机，进入开发者选项打开 USB 调试（设置 → 关于手机 → 连点版本号 7 次开启开发者选项）
2. USB 连接电脑
3. CMD 执行：
   ```
   adb devices
   adb shell getprop ro.boot.slot_suffix
   adb shell getprop ro.build.id
   adb shell getprop ro.build.version.incremental
   ```
4. 记录下当前 active slot 是 `_a` 还是 `_b`，以及确认固件版本号
5. 如果当前不是 `_a`，待会儿刷机前要用 Newflasher 切到 a

---

### 阶段 3：刷国行 modem（核心步骤一）

> 目的：把国行 modem 单独写进手机，让芯片识别国行三网频段。

#### 3.1 准备 modem-only 固件包

1. 在电脑上新建文件夹 `D:\Xperia\Step1_modem_only\`
2. 从 XperiFirm 下载到的 **XQ-AT72（国行）** 固件文件夹中，**只复制一个文件**到 `Step1_modem_only`：
   - `modem_X-FLASH-ALL-*.sin`
3. 把 Newflasher 所有文件（`newflasher.exe`、`Sony_Mobile_Software_Update_Drivers_x64_Setup.msi` 等）复制到 `Step1_modem_only` 目录

#### 3.2 进入绿灯模式

1. 把手机关机（彻底关，不是重启）
2. 拔掉 USB
3. **按住"音量减 Vol-"键不松开**
4. 用 USB-C 线把手机连到电脑
5. 看到呼吸灯变 **绿色长亮** 即成功进入 Flash Mode

#### 3.3 切换 active slot 到 a

1. 在 `Step1_modem_only` 目录打开 CMD（地址栏输 `cmd` 回车）
2. 执行：
   ```
   newflasher.exe set_active:a
   ```
3. 这一步会快速完成，不会刷数据，只改活动分区指针

#### 3.4 刷入 modem

1. 同目录再次运行：
   ```
   newflasher.exe
   ```
2. 按以下顺序选择：
   - 第一问 install driver? → **n**（已装过）
   - 第二问 keep userdata? → **n**（不保留，避免冲突）
   - 第三问 reboot after flash? → **a**（自动重启）
   - 第四问 backup TA? → **n**
3. 等待 Newflasher 跑完所有 .sin，结束后手机会自动重启

#### 3.5 验证

1. 开机后进系统（**安卓 11/12 此时相机或 WiFi 可能异常，是正常的，先不管**）
2. 等 1–2 分钟，信号格出现说明 modem 刷入成功
3. 用 ADB：
   ```
   adb shell getprop gsm.version.baseband
   ```
   能看到国行版基带字符串

---

### 阶段 4：刷日本公开版双卡系统（核心步骤二）

> 目的：把整机系统替换为日本公开版（XQ-AT52 Japan Open），获得双卡硬件激活；同时保留刚刚刷进去的国行 modem。

#### 4.1 准备主刷固件包

1. 新建 `D:\Xperia\Step2_main_flash\`
2. 把 **XQ-AT42（日本公开版双卡）** 整个固件文件夹的内容**全部复制**进去
3. **删除以下文件**（仅删 mdm 三个，其它一律保留）：
   - `mdm1m9kefs1_X-FLASH-ALL-*.sin`
   - `mdm1m9kefs2_X-FLASH-ALL-*.sin`
   - `mdm1m9kefs3_X-FLASH-ALL-*.sin`
4. **替换 modem**（让基带变国行）：
   - 删除 `Step2_main_flash` 里日版自带的 `modem_X-FLASH-ALL-*.sin`
   - 从国行 **XQ-AT72** 固件文件夹复制 `modem_X-FLASH-ALL-*.sin` 进来
5. **替换 4 个 `oem*` 文件为港版**（关键！防止 HSDPA 回落后返回 4G 延迟过长）：
   - 删除 `Step2_main_flash` 里日版的 4 个以 `oem` 开头的 `.sin` 文件（通常是 `oem_X-FLASH-ALL-*.sin` 等）
   - 从港版 **XQ-AT52** 固件文件夹复制对应的 4 个 `oem*.sin` 文件进来覆盖

   > 为什么这么做：日版 oem 配置对国内网络场景下的 3G/4G 回落时机不友好，实测在 HSDPA 切换回 4G 时延迟严重；用港版的 oem 配置在国内三网环境下表现更稳定。
6. 把 Newflasher 全套文件复制进 `Step2_main_flash`

#### 4.2 再次进入绿灯模式

1. 手机关机
2. 长按音量减 + 插 USB 线 → 呼吸灯变绿

#### 4.3 确认 active slot 为 a

```
newflasher.exe set_active:a
```

#### 4.4 开刷

```
newflasher.exe
```

依次选：**n（不装驱动）→ n（不保留 userdata）→ a（自动重启）→ n（不备份 TA）**

等 Newflasher 跑完，手机自动重启。

#### 4.5 首次启动

1. 第一次开机会比较慢（5–10 分钟），不要拔线、不要重启
2. 进入日版系统后按常规走 Setup Wizard 即可
3. 设置 → 关于手机，确认型号变成 **XQ-AT42**（系统层面）
4. 插两张 SIM 卡，进设置 → 网络与互联网 → SIM 卡，两张卡都应能识别

---

### 阶段 5：验证双卡 + 5G

1. 设置 → 网络 → SIM 卡管理 → 应当看到两个 SIM 槽
2. 主卡（用于上网那张）设置首选网络为 **5G**，应能注册 5G NSA/SA
3. 副卡保持 4G/LTE 即可（高通 865 限制，副卡只能 4G）
4. 拨号盘输入 `*#*#4636#*#*` 可查看详细信号状态（部分版本被禁用）
5. 用 ADB 验证：
   ```
   adb shell getprop | findstr -i "modem baseband telephony"
   ```

---

## 五、常见问题排查

| 现象 | 原因 | 解决 |
|------|------|------|
| 刷完无信号 | mdm 文件没删干净 / modem 没换 | 重新检查阶段 4.1，确保删了 3 个 mdm 且换了国行 modem |
| "Your device is corrupt" | 误删了 simlock.ta 或 fwinfo.xml；或防回滚降级 | **保留** simlock.ta 和 fwinfo.xml；或换更高版本固件 |
| Bootloop（开机卡 Sony Logo） | 防回滚降级 / 阶段 4 文件操作错误 | 换更高版本固件；或回保命包重来 |
| 绿灯模式电脑识别不到 | Sony 驱动没装好 | 重装 `Sony_Mobile_Software_Update_Drivers_x64_Setup.msi`，重启 |
| Newflasher 提示 "Wrong device" | 选错了分区 / 固件不匹配 | 确认 active slot 是 a，固件型号是 XQ-AT42 |
| 相机 / WiFi 失效（阶段 3 之后） | 跨基带的临时现象 | 进入阶段 4 刷完日版系统就恢复 |
| FeliCa NFC 不可用 | 误用了港版/国行作为主刷 | 主刷固件用 XQ-AT42 日本公开版（SOG01 ↔ XQ-AT42 都支持 FeliCa） |
| HSDPA → 4G 切换延迟严重 | 沿用了日版 oem 配置 | 用港版 XQ-AT52 的 4 个 `oem*.sin` 替换日版 |
| 刷到一半中断 | USB 线接触不良 / 线材太差 | 换原装线，重新进绿灯刷 |

---

## 六、保命方案（万一变砖）

1. **再次进入绿灯模式**永远可用（即使系统坏了），所以变砖几乎都能救
2. 把 **SOG01 KDDI JP** 原厂同版本固件包 + Newflasher 准备好
4. 保留 SOG01 包里所有其他文件（boot/、partition/、所有 .sin / .ta / .xml）
5. `set_active:a` → `newflasher.exe` → 走默认流程（n / a / n）
6. 回到原厂 AU 系统

> 如果出现 "Your device is corrupt"：进绿灯模式，用 SOG01 整包重刷即可恢复 TA 兼容的 boot 链。

---

## 七、命令速查表

```bat
:: 查看设备
adb devices

:: 查看当前固件 / slot
adb shell getprop ro.build.id
adb shell getprop ro.boot.slot_suffix
adb shell getprop gsm.version.baseband

:: 进入 Fastboot（蓝灯）
adb reboot bootloader

:: Newflasher 切 slot（绿灯模式下，在固件目录运行）
newflasher.exe set_active:a

:: 开始刷机
newflasher.exe
```

---

**祝刷机顺利。开始前再读一遍阶段 4.1 的"删什么、留什么、换什么"。**

