# macOS 移植交接记录（2026-12-19）

> 目的：把当前 Linux 侧做到的一切，完整交接到 macOS 设备继续。
> 目标设备：小米 MIX 2S（polaris，SDM845，6GB RAM / 64GB 存储）。
> 本文同时推送到 fork 分支 `docs/HANDOFF-macos-2026-12-19.md`，macOS 设备 clone 后可直接读到。

---

## 0. 先分清两条线（最重要，别做错方向）

| 线 | 系统 | 仓库/包 | 状态 |
|---|---|---|---|
| **A. 你现在要的** | **iOS 26.5（预编译二进制）** | `/run/media/da/AOSP/Polaris-iOS26.5-6GB-64GB/`（成品包） | 卡在 APFS 容器挂载；本机能改的已改完，需真机验证 |
| **B. 这两天在做的** | iPadOS 17 / Darwin 23 / XNU 10063（实验平台内核） | `lhlhlht/UniXNU-polaris` 分支 `work/da-bringup` | 无 userland/触摸/GPU，只是平台层；CI 编内核 |

**用户明确目标 = A（iOS 26.5），但"移动到 macOS 设备移植"这条动作只对 B 有意义**（A 的内核是预编译的，没有源码，macOS 也无从编起）。
→ 若最终目标是让 iOS 26.5 起机，macOS 设备要做的是**真机刷入 + 抓首屏日志**；若目标是继续 B 的平台移植，macOS 设备要做的是**本地编内核**。下文两节都写清楚。

---

## 1. 仓库与凭据（macOS 设备第一步）

- fork：`https://github.com/lhlhlht/UniXNU-polaris`（public， Actions 已开）
- 工作分支：`work/da-bringup`
- 上游 pin：`UniXNU/UniXNU` @ `37987aea410691df3c1e0e146a1bfd6127932149`（在 `upstream.json`，**不要**改成最新）
- 凭据：本机 `gh auth login` 已完成（账号 `lhlhlht`），token 存在 `~/.config/gh/hosts.yml`。macOS 设备需重新登录一次：
  ```bash
  brew install gh && gh auth login     # GitHub.com → HTTPS → web browser
  gh auth setup-git
  ```
- clone（macOS 设备）：
  ```bash
  git clone -b work/da-bringup https://github.com/lhlhlht/UniXNU-polaris.git polaris
  cd polaris
  # 参考树按 pin 拉，不要 HEAD
  mkdir -p ../refs && git clone https://github.com/UniXNU/UniXNU.git ../refs/UniXNU
  git -C ../refs/UniXNU checkout 37987aea410691df3c1e0e146a1bfd6127932149
  ```

---

## 2. 分支上已完成的修改（4 个提交，均已推送）

| 提交 | 内容 |
|---|---|
| `65bfedec` | CI 补初始化 `NativeMobileDisplay`/`NativeAES`/`NativeRamBlock` 三个子模块（defconfig 开了但 build 只 init 了另外三个） |
| `d3529dcf` | 删除 text-console 补丁里冲突的 `initialize_screen(void*,int)` 局部声明（真实原型 `PE_Video*, unsigned int`，导致 `video_console.c:3080` 编译失败） |
| `2cd8c41e` | kernel workflow runner 从 `macos-15` 改 `macos-26`（Xcode 26.2 的 MIG/IIG 匹配 Darwin 23） |
| `a89350ad` | 修正 6GB 内存布局：`DRAM_SIZE_6=0xFCC00000`（原 `0x7CC00000` 漏算 2GiB 低 bank）、`DRAM_SIZE_8=0x17CC00000`、默认 DarwinBoot 窗口 `0xF0000000` |
| `board.toml`（本次 API 直推） | archives 增加 `"build-arm-driver.py NativeAES"`，修 `build/native-aes/` 目录缺失 |

基线：`6c2a71dd`（2026-11-03，in-core compressor / 单内存区间）及之前是原作者提交，**未改动**。

---

## 3. CI 结果（fork `lhlhlht/UniXNU-polaris`）

- `checks.yml`（host + EFI/QEMU）：**绿**。最新 `50093444978`（`ci: initialise the display and storage driver submodules`），2m50s。
  - host 检查：timer/PPI/loader window/512 block offsets/CPU prefix 全通过
  - EFI/QEMU：10 个 loader 场景全通过
- `kernel.yml`（Darwin 23 platform kernel）：
  - 排队超时失败（非代码）：`50093621133`、`50093630050`、`50093462722`、`50094309883`、`50095534347`（均为 `macos-*` runner 15 分钟未分配）
  - **抢到 runner 的 `50095524707``：Tools 成功，`Build source kernel and platform drivers` 失败，日志：
    ```
    clang -cc1as: error: unable to open output file
      '.../build/native-aes/original-bindings.o': 'No such file or directory'
    == kernel: archive 7/9: build-native-aes-bindings.py
    ```
    根因 = `board.toml` archives 缺 `build-arm-driver.py NativeAES`（该脚本才创建 `build/native-aes/` 目录并生成 `NativeAES.o`）。**本次已修并推送**，下次编译应先过这一步。
  - `native-check` job 因 kernel 失败被 skipped。

- 查看命令：
  ```bash
  gh run list -R lhlhlht/UniXNU-polaris --limit 10
  gh run view <run-id> -R lhlhlht/UniXNU-polaris --log-failed
  ```

---

## 4. macOS 设备上的两种接续方式

### 4.1 本地直接编（推荐，Mac mini / MacBook 有 Xcode 26.2 时）

```bash
cd polaris
# 1) 环境（首次）
brew install cmake ninja unifdef llvm lld
XC=/Applications/Xcode_26.2.app
sudo xcode-select -s "$XC"
echo "DEVELOPER_DIR=$XC/Contents/Developer" >> ~/.zshrc   # 或当前 shell export

# 2) 参考树按 pin 拉全子模块（脚本会再 init 一次，重复无害）
git -C ../refs/UniXNU submodule update --init --depth 1

# 3) 纯 Linux/macOS 通用检查（本地就能跑）
python3 scripts/check-host.py
python3 scripts/check-efi.py --base ../refs/UniXNU

# 4) 编内核（macOS only）
python3 scripts/build-platform-kernel.py --base ../refs/UniXNU -j 4 \
  --defconfig polaris_ipados17_systemos_dyld_defconfig
# 产物：out/native/polaris/kernel/kernel.macho

# 5) 平台校验
python3 scripts/check-platform-kernel.py --kernel out/native/polaris/kernel/kernel.macho --efi out/efi-check
```

### 4.2 继续用 Actions 编（本机无 Xcode 时）

```bash
gh workflow run kernel.yml -R lhlhlht/UniXNU-polaris \
  --ref work/da-bringup -f defconfig=polaris_ipados17_systemos_dyld_defconfig
gh run list -R lhlhlht/UniXNU-polaris --limit 3
# 下载 artifact
gh run download -R lhlhlht/UniXNU-polaris <run-id> -n platform-kernel-results
```

**抢 runner 的现实**：`macos-26` 容量紧张，queue 15 分钟未分配即失败。做法是每 5–10 分钟补发一个 run，保持队列里有多个不同排队时长的 run；谁先拿到机器谁跑。旧 run 超时不用管。

---

## 5. 已知卡点与下一步（按优先级）

1. **B 线编译**：本次已修 `board.toml` 的 NativeAES archive 缺失。重编后若还有新报错，按日志 `archive N/9: xxx` 定位对应 builder；本分支 `kernel-overrides/xnu/*.patch` 里 `__text` 改动后必须重新 seal（`scripts/seal-source-crypto-kernel.py`），否则 QEMU 全绿、真机才炸。
2. **B 线真机**：现在平台层能跑到 `Failed to mount root device`（设计边界，无 userland）。要继续往 userspace 走，按 README 探针地图从 `arm_init_diag` → `bsd_init_diag` → `root_gate_diag` → `systemos_*` 二分；真机屏幕是唯一输出（`serial=0`）。
3. **A 线（iOS 26.5）**：包已改到最新，但**第五次修正后未拿到首屏日志**。设备当前不在 USB（`lsusb` 无 `18d1`/`2717`）。在 macOS 设备需要：
   ```bash
   cd "/run/media/da/AOSP/Polaris-iOS26.5-6GB-64GB"     # 或 macOS 上对应的挂载路径
   fastboot flash userdata images/userdata-universal-40g.simg   # sha 882db602…c68897
   fastboot flash cache    images/esp-6gb-ram.img             # sha d3366207…91c94
   fastboot boot           images/boot-polaris.img
   ```
   从 `fastboot boot` 开始录屏 3–5 秒，抓首行 `panic(cpu 0 caller 0x…): …` 或 `Failed to mount root device`。

---

## 6. 坑位与红线

- 上游 pin `37987aea` 不动；`upstream.json` 里 8 处 local_changes 与 16 个补丁按路线 B 小步跟进，不要 rebase 250 个提交。
- `macos-15` arm64 曾 15 分钟抢不到 runner；`macos-15-intel` 的 Homebrew 无 llvm bottle（源码编译 15 分钟不完），已弃用；当前用 `macos-26`。
- Xcode 必须 26.2（`/Applications/Xcode_26.2.app`），别改版本，MIG/IIG ABI 依赖它。
- 诊断探针会改 `__text`，改完必须 re-seal；编译通过 ≠ 真机可跑。
- iPadOS 17 dmg 是裸 APFS（NXSB），不要用 `dmg2img`（报 corrupted）。
- Windows 刷 >4GB 必崩，用 OrangeFox + adb dd；Git Bash 调 adb 要 `export MSYS_NO_PATHCONV=1`。
- Apple 镜像、固件、设备转储、序列号、`unique-chip-id` 不进 git；ADT 放 `out/local-only/`。
- HackiOS 私有驱动（`redwood_ufs.c`）未经授权不得引用源码，只做行为参照。
- 证据分级 device/CI/offline 不可互换。

---

## 7. 关键文件清单

| 文件 | 作用 |
|---|---|
| `docs/HANDOFF-unixnu-polaris.md` | 原作者交接（权威依据，§10 下一步 / §13 红线） |
| `research/root-stage-plan.md` | root 阶段计划 |
| `research/polaris-ufs-port.md` | UFS 移植计划 |
| `scripts/build-platform-kernel.py` | 内核构建入口（含子模块初始化） |
| `scripts/check-host.py` / `check-efi.py` | 纯 Linux 检查 |
| `scripts/seal-source-crypto-kernel.py` | `__text` 改动后重新 seal |
| `board.toml` | 板级配置（archives / dram_size / kernel_args） |
| `configs/polaris_ipados17_systemos_dyld_defconfig` | 当前内核配置（dyld 探针） |
