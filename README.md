# carwithin-voge-build

> **直接下载成品 IPA**：[CarWithin · 无极 DS625（2026 款）7 寸仪表投屏 v4（未签名）](https://github.com/7rzjnd7rw5-ops/carwithin-voge-build/releases/tag/v4-ds625-2026)
>
> 这个包**基于开源项目 [CarWithin](https://github.com/xmz28/CarWithin)（AGPL-3.0）修改**，专为**无极 VOGE 仪表**适配；协议依据来自实车跑通的 Android 版 [`carbit-probe`](https://github.com/7rzjnd7rw5-ops/carbit-probe)。详细说明见 [`DS625-2026款-适配说明.md`](./DS625-2026款-适配说明.md)。

把 VOGE 无极仪表的投屏协议移植进 [CarWithin](https://github.com/xmz28/CarWithin)，并用云端 macOS 编出**未签名 IPA**，
绕开本地 macOS 12 装不了新版 Xcode 的问题。

- 补丁来源：`7rzjnd7rw5-ops/carbit-probe`（极享 Android 版，实车跑通的那套 PXC + RV 投屏）
- 补丁内容：新增 `VogeConnection.swift`、`InstrumentVideoSession.swift`，改 `CfmotoOutput.swift`、`MotorcycleProfile.swift`（无极车型档案）、`project.pbxproj`
- 本仓库只放工作流，**不放整份上游代码**：每次运行现拉上游 + 打补丁，避免跟着上游改动手工同步

## 车型选择（v5）

输出菜单「无极」下面现在有三档，按仪表年款选，不要选错一档：

| 菜单项 | 适用年款 | 仪表热点 | 网关 | 面板尺寸 | 码率 |
| --- | --- | --- | --- | --- | --- |
| 无极 DS625X 7 寸（2026 款） | 2026 款 | `VOGE-` | 192.168.13.1 | 1024×608 @30 | 4.0 Mbit/s |
| 无极 250GT 7 寸（2024/25 款） | 2024 / 2025 款 | `VOGE-5G-` | 192.168.0.1 | 800×480 @30 | 2.5 Mbit/s |
| 无极 DS800X | DS800X | — | — | 1280×720 | 3.5 Mbit/s（通用 EasyConn，未实车验证） |

两条 VOGE 专属会话（前两行）走同一套代码：敲门 10930 → 仪表回连 10922/10921/10920 → `0x0010` 采集配置 → 逐帧 `0x0072`。
**面板尺寸和码率不写死**，以仪表 `0x0010` 报上来的值为准（2024/25 款的 800×480 就是这么来的），选错档只会影响握手前的初始值和 IP 推断。

2024/25 款与 2026 款的实际差异（来自极享 8.63–8.66）：

- 热点网段从 `192.168.13.x` 换成 `192.168.0.x`，网关 `192.168.0.1`；
- 扫码 modelid 从 `45103` 换成 `37604`；
- 面板从 1024×608 换成 800×480，切尺寸时必须重建编码器（极享 8.66 修的就是这里）；
- 命令通道（车机侧 7240）要等两轮、约 25 秒才认，iOS 侧不涉及这一层。

## 一、怎么出 IPA

1. Codemagic → 应用 `CarWithin + VOGE 未签名 IPA` → **Start new build**
2. 等 10～20 分钟，构建结束在 Artifacts 取 `CarWithin-VOGE-unsigned.ipa`
3. 工作流优先用 CDN 上的补丁（`PATCH_URL` + sha256 校验），CDN 不可用时回退到仓库内 `voge-port.patch`

## 二、怎么装进 iPhone

1. 下载 [Sideloadly](https://sideloadly.io)（Mac/Windows 都有），打开
2. iPhone 插线，Sideloadly 顶部识别到设备后，把 `.ipa` 拖进 **IPA** 框
3. **Apple account** 填你的 Apple ID（免费账号即可），点 **Start**
4. 提示输入密码 → 走完；失败就按提示在 appleid.apple.com 生成一个 **App 专用密码** 再填
5. iPhone 上：设置 → 通用 → VPN与设备管理 → 开发者App → 信任你的 Apple ID
6. 打开 App，允许**本地网络**权限（不给这个权限，10922/10921/10920 一个都监听不了）

免费账号签的包 **7 天过期**，到期用 Sideloadly 重装一次即可。

## 三、上机使用

1. iPhone 在系统设置里连仪表广播的 Wi-Fi（确认过仪表是普通 AP 不是 P2P）
2. App → 设置 → 输出 → **无极** → 按年款选车型，IP 留空
3. 仪表停在「手机互联」页面 → 回 App 启动 CarPlay
4. 日志按这个顺序走通就是成功：
   ```
   敲 10930 …  → 收到 0x70000011
   已监听 …:10922/10921/10920
   接受回连 来源 192.168.0.1:xxxxx
   采集配置 → 仪表要求开流 → SN 校验通过 → 跳到投屏页
   接受回连 来源 192.168.0.1:xxxxx（10920）
   第 1 帧 … 已送
   ```

注意：仪表侧握手全通、但我们自己 CarPlay 没起来时，10920 上会「第 1 次拉帧」之后就没有下文，约 10 秒后三端口一起断——那是取流源没起，不是协议问题。日志里必须先出现 `收到控制连接` / `Pair-Verify 已通过`。

## 四、以后自己魔改怎么再出包

1. 本地改 `~/Downloads/CarWithin` 里的代码
2. 在该目录执行：

   ```bash
   git add -N App/VogeConnection.swift App/InstrumentVideoSession.swift App/TailingSocket.swift
   git diff -- App TDSCarKit.xcodeproj > voge-port.patch
   ```

3. 把新补丁传 CDN，改 `codemagic.yaml` 的 `PATCH_URL` / `PATCH_SHA256`，或者直接覆盖仓库里的 `voge-port.patch`
4. 再跑一次构建

## 五、注意

- 上游 CarWithin 是 **AGPL-3.0**，本仓库的补丁同协议，二次分发请保留协议与署名
- 工作流默认 pin 在 `cffbf58`（2026-11-27，补丁已验证可干净应用）
- 编出来的 IPA 是**未签名**的，必须自己签，不能直接装
- 已实车验证：DS625X 2026 款；2024/25 款按极享 8.66 的参数适配，等实车回报
