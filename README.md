# LineageOS 14.1 for Sharp 402SH

**Language:** [English](#english) · [한국어](#korean) · [日本語](#japanese) · [简体中文](#chinese)

---

<a name="english"></a>
## English

This document explains how to install LineageOS 14.1 on the Sharp AQUOS CRYSTAL X (402SH, pa26).

> [!WARNING]
> Installation deletes all apps, settings, messages and contacts. Back up everything you need first.
> Do not install the original ROM zip as it is. It writes its kernel to the recovery partition and erases TWRP.

| Item | Details |
|---|---|
| File | `lineage-14.1-20201213-pa26-402sh-std.zip` (336,616,846 bytes) |
| Device | Sharp 402SH only |
| Android version | 7.1.2 (LineageOS 14.1) |
| Security patch level | 5 September 2020 |
| Original | Unofficial build dated 13 December 2020 (build user name: hiru) |
| Required kernel | `Nadeshiko-Kernel-402SH-v1.img` (11.6 MB) |
| Required environment | lk2nd, and a TWRP for the 402SH whose name ends in `-std` |

### Differences from the original ROM
- The step that writes a kernel to the recovery partition is removed
- The recovery script that can damage lk2nd is deleted
- Installation also works in a TWRP that identifies the phone as `LA26`

The system content is the same as in the original. No kernel is included.

### Features
These results were confirmed on one 402SH with the dedicated kernel installed.

| Feature | Status |
|---|---|
| Display, touch, Wi-Fi | Works |
| Speaker, 3.5 mm headphone output | Works |
| Camera (photos, autofocus, video) | Works, dedicated kernel required |
| Sensors (such as screen rotation) | Works, dedicated kernel required |
| Bluetooth | Stays on, dedicated kernel required. Audio output not verified |
| SIM card detection | Works, dedicated kernel required |
| FeliCa | Detects another device, dedicated kernel required. Payment not verified |
| Voice calls, mobile data | Not verified |
| TV viewing | Not supported |
| Google apps | Not included (separate installation) |
| Root access | Installed separately with `addonsu-14.1-arm-signed.zip` (optional) |

### Installation
1. Charge the battery to at least 50% and make a full backup.
2. With the phone turned off, hold Volume Up while turning it on to enter TWRP.
3. Run **Wipe → Swipe to Factory Reset**. Do not run **Format Data**.
4. Copy the ROM file from the PC to the phone.
   ```
   adb push lineage-14.1-20201213-pa26-402sh-std.zip /sdcard/
   ```
5. Select the ROM file under **Install** and install it. Check that the message `kernel and recovery are NOT written by this zip` appears.
6. If Google apps are needed, install Open GApps (arm, 7.1, pico) next, without rebooting.
7. If root access is needed, install `addonsu-14.1-arm-signed.zip` next, without rebooting. After the first start, enable it under **Settings → Developer options → Root access**.
8. Turn the phone off, then hold Volume Down while turning it on to enter fastboot mode.
9. Install the dedicated kernel and reboot.
   ```
   fastboot flash boot Nadeshiko-Kernel-402SH-v1.img
   fastboot reboot
   ```
10. The first start can take more than 10 minutes. If the camera or the sensors do not work, reboot once more.

### Precautions
> [!CAUTION]
> - Do not write to or erase the `aboot`, `sbl1`, `tz`, `rpm`, `sdi`, `modemst1` or `modemst2` partitions.
> - Do not write the `boot` partition directly with `dd` or TWRP. This can erase lk2nd and leave the phone unable to start.
> - Do not install regular Magisk. It can overwrite lk2nd. Use addonsu if root access is needed.
> - Do not initialize the FeliCa chip. Registered cards cannot be recovered.

> [!NOTE]
> - Security patches ended in 2020 and SELinux runs in permissive mode. Use for banking or other important purposes is not recommended.
> - The dedicated kernel adds the files it needs to a newly installed ROM automatically. This has not been tested on an actual phone.
> - The carrier lock (SIM lock) is not removed.
> - This ROM contains proprietary Qualcomm and Sharp files. No license permitting redistribution has been found.
> - The user is responsible for any problem caused by the installation.

---

<a name="korean"></a>
## 한국어

Sharp AQUOS CRYSTAL X(402SH, pa26)에 LineageOS 14.1을 설치하기 위한 문서입니다.

> [!WARNING]
> 설치 시 앱, 설정, 문자, 연락처가 모두 삭제됩니다. 필요한 자료는 사전에 백업하십시오.
> 원본 롬 zip은 그대로 설치하지 마십시오. 커널이 recovery 파티션에 기록되어 TWRP가 삭제됩니다.

| 항목 | 내용 |
|---|---|
| 파일 | `lineage-14.1-20201213-pa26-402sh-std.zip` (336,616,846바이트) |
| 대상 기기 | Sharp 402SH 전용 |
| 안드로이드 버전 | 7.1.2 (LineageOS 14.1) |
| 보안 패치 수준 | 2020년 9월 5일 |
| 원본 | 2020년 12월 13일자 비공식 빌드 (빌드 사용자명: hiru) |
| 필요한 커널 | `Nadeshiko-Kernel-402SH-v1.img` (11.6MB) |
| 필요한 환경 | lk2nd, 이름이 `-std`로 끝나는 402SH용 TWRP |

### 원본 롬과의 차이
- recovery 파티션에 커널을 기록하는 과정 제거
- lk2nd를 손상시킬 수 있는 복구 스크립트 삭제
- 기기명이 `LA26`으로 인식되는 TWRP에서도 설치 가능

시스템 내용은 원본과 같으며, 커널은 포함되어 있지 않습니다.

### 기능
다음은 전용 커널을 함께 설치한 402SH 1대에서 확인한 결과입니다.

| 기능 | 상태 |
|---|---|
| 화면, 터치, Wi-Fi | 정상 |
| 스피커, 3.5mm 이어폰 | 정상 |
| 카메라 (사진, 자동 초점, 동영상) | 정상, 전용 커널 필요 |
| 센서 (화면 자동 회전 등) | 정상, 전용 커널 필요 |
| 블루투스 | 켜짐 유지 확인, 전용 커널 필요. 음성 출력은 미확인 |
| 유심 인식 | 정상, 전용 커널 필요 |
| FeliCa | 다른 기기 감지 확인, 전용 커널 필요. 결제는 미확인 |
| 음성 통화, 모바일 데이터 | 미확인 |
| TV 시청 | 지원하지 않음 |
| Google 앱 | 포함되지 않음 (별도 설치) |
| 루트 권한 | `addonsu-14.1-arm-signed.zip`으로 별도 설치 (선택 사항) |

### 설치 절차
1. 배터리를 50% 이상 충전하고 전체 백업을 진행합니다.
2. 전원이 꺼진 상태에서 볼륨 업 버튼을 누른 채 전원을 켜 TWRP로 진입합니다.
3. **Wipe → Swipe to Factory Reset**을 실행합니다. **Format Data**는 실행하지 않습니다.
4. PC에서 롬 파일을 기기로 복사합니다.
   ```
   adb push lineage-14.1-20201213-pa26-402sh-std.zip /sdcard/
   ```
5. **Install**에서 롬 파일을 선택하여 설치합니다. `kernel and recovery are NOT written by this zip` 문구가 표시되는지 확인합니다.
6. Google 앱이 필요한 경우, 재부팅하지 않고 이어서 Open GApps(arm, 7.1, pico)를 설치합니다.
7. 루트 권한이 필요한 경우, 재부팅하지 않고 이어서 `addonsu-14.1-arm-signed.zip`을 설치합니다. 첫 부팅 후 **설정 → 개발자 옵션 → 루트 권한**에서 활성화합니다.
8. 전원을 끈 뒤 볼륨 다운 버튼을 누른 채 전원을 켜 fastboot 모드로 진입합니다.
9. 전용 커널을 설치하고 재부팅합니다.
   ```
   fastboot flash boot Nadeshiko-Kernel-402SH-v1.img
   fastboot reboot
   ```
10. 첫 부팅에는 10분 이상 소요될 수 있습니다. 카메라 또는 센서가 동작하지 않는 경우 한 번 더 재부팅합니다.

### 주의 사항
> [!CAUTION]
> - `aboot`, `sbl1`, `tz`, `rpm`, `sdi`, `modemst1`, `modemst2` 파티션에 기록하거나 해당 파티션을 삭제하지 마십시오.
> - `dd` 또는 TWRP로 `boot` 파티션에 직접 기록하지 마십시오. lk2nd가 삭제되어 부팅이 불가능해질 수 있습니다.
> - 일반 Magisk를 설치하지 마십시오. lk2nd를 덮어쓸 수 있습니다. 루트 권한이 필요한 경우 addonsu를 사용하십시오.
> - FeliCa 칩을 초기화하지 마십시오. 등록된 카드를 복구할 수 없습니다.

> [!NOTE]
> - 보안 패치가 2020년에 중단되었고 SELinux가 permissive 상태로 동작합니다. 금융 거래 등 중요한 용도로는 권장하지 않습니다.
> - 새로 설치한 롬에서 전용 커널이 필요한 파일을 자동으로 추가하는 기능은 실제 기기에서 시험하지 않았습니다.
> - 통신사 잠금(심락)은 해제되지 않습니다.
> - 이 롬에는 퀄컴과 샤프의 비공개 파일이 포함되어 있으며, 재배포를 허용하는 라이선스는 확인되지 않았습니다.
> - 설치로 인해 발생하는 문제의 책임은 사용자에게 있습니다.

---

<a name="japanese"></a>
## 日本語

本書は、Sharp AQUOS CRYSTAL X（402SH、pa26）に LineageOS 14.1 をインストールするための説明書です。

> [!WARNING]
> インストールを行うと、アプリ、設定、メッセージ、連絡先がすべて削除されます。必要なデータは事前にバックアップしてください。
> 元の ROM の zip はそのままインストールしないでください。カーネルが recovery パーティションに書き込まれ、TWRP が消去されます。

| 項目 | 内容 |
|---|---|
| ファイル | `lineage-14.1-20201213-pa26-402sh-std.zip`（336,616,846 バイト） |
| 対象機種 | Sharp 402SH 専用 |
| Android バージョン | 7.1.2（LineageOS 14.1） |
| セキュリティパッチレベル | 2020年9月5日 |
| 元の ROM | 2020年12月13日付の非公式ビルド（ビルドユーザー名: hiru） |
| 必要なカーネル | `Nadeshiko-Kernel-402SH-v1.img`（11.6 MB） |
| 必要な環境 | lk2nd、および名前が `-std` で終わる 402SH 用 TWRP |

### 元の ROM との違い
- recovery パーティションにカーネルを書き込む処理を削除
- lk2nd を破損させるおそれのある復旧スクリプトを削除
- 機種名が `LA26` と認識される TWRP でもインストール可能

システムの内容は元の ROM と同一です。カーネルは含まれていません。

### 機能
専用カーネルを併せてインストールした 402SH 1 台で確認した結果です。

| 機能 | 状態 |
|---|---|
| 画面、タッチ、Wi-Fi | 正常 |
| スピーカー、3.5 mm イヤホン | 正常 |
| カメラ（写真、オートフォーカス、動画） | 正常、専用カーネルが必要 |
| センサー（画面の自動回転など） | 正常、専用カーネルが必要 |
| Bluetooth | オンの維持を確認、専用カーネルが必要。音声出力は未確認 |
| SIM カードの認識 | 正常、専用カーネルが必要 |
| FeliCa | 他の端末の検出を確認、専用カーネルが必要。決済は未確認 |
| 音声通話、モバイルデータ通信 | 未確認 |
| テレビ視聴 | 非対応 |
| Google アプリ | 含まれていません（別途インストール） |
| root 権限 | `addonsu-14.1-arm-signed.zip` により別途インストール（任意） |

### インストール手順
1. バッテリーを 50% 以上充電し、全体のバックアップを行います。
2. 電源を切った状態で、音量上ボタンを押しながら電源を入れ、TWRP に入ります。
3. **Wipe → Swipe to Factory Reset** を実行します。**Format Data** は実行しないでください。
4. PC から ROM ファイルを端末にコピーします。
   ```
   adb push lineage-14.1-20201213-pa26-402sh-std.zip /sdcard/
   ```
5. **Install** で ROM ファイルを選択してインストールします。`kernel and recovery are NOT written by this zip` と表示されることを確認します。
6. Google アプリが必要な場合は、再起動せずに続けて Open GApps（arm、7.1、pico）をインストールします。
7. root 権限が必要な場合は、再起動せずに続けて `addonsu-14.1-arm-signed.zip` をインストールします。初回起動後、**設定 → 開発者向けオプション → root 権限**で有効にします。
8. 電源を切り、音量下ボタンを押しながら電源を入れ、fastboot モードに入ります。
9. 専用カーネルをインストールし、再起動します。
   ```
   fastboot flash boot Nadeshiko-Kernel-402SH-v1.img
   fastboot reboot
   ```
10. 初回の起動には 10 分以上かかる場合があります。カメラまたはセンサーが動作しない場合は、もう一度再起動します。

### 注意事項
> [!CAUTION]
> - `aboot`、`sbl1`、`tz`、`rpm`、`sdi`、`modemst1`、`modemst2` パーティションへの書き込みおよび消去は行わないでください。
> - `dd` または TWRP による `boot` パーティションへの直接書き込みは行わないでください。lk2nd が消去され、起動できなくなるおそれがあります。
> - 通常の Magisk はインストールしないでください。lk2nd が上書きされるおそれがあります。root 権限が必要な場合は addonsu を使用してください。
> - FeliCa チップを初期化しないでください。登録済みのカードは復元できません。

> [!NOTE]
> - セキュリティパッチの提供は 2020 年に終了しており、SELinux は permissive 状態で動作します。金融取引などの重要な用途には推奨しません。
> - 新規にインストールした ROM に対し、専用カーネルが必要なファイルを自動的に追加する機能は、実機で検証していません。
> - 通信事業者によるロック（SIM ロック）は解除されません。
> - この ROM には Qualcomm およびシャープの非公開ファイルが含まれており、再配布を許可するライセンスは確認できていません。
> - インストールにより生じた問題の責任は利用者が負うものとします。

---

<a name="chinese"></a>
## 简体中文

本文档说明如何在 Sharp AQUOS CRYSTAL X（402SH、pa26）上安装 LineageOS 14.1。

> [!WARNING]
> 安装会删除所有应用、设置、短信和联系人。请事先备份所需数据。
> 请勿直接安装原始 ROM 的 zip。它会将内核写入 recovery 分区，导致 TWRP 被清除。

| 项目 | 内容 |
|---|---|
| 文件 | `lineage-14.1-20201213-pa26-402sh-std.zip`（336,616,846 字节） |
| 适用机型 | 仅限 Sharp 402SH |
| Android 版本 | 7.1.2（LineageOS 14.1） |
| 安全补丁级别 | 2020年9月5日 |
| 原始 ROM | 2020年12月13日的非官方版本（编译用户名: hiru） |
| 所需内核 | `Nadeshiko-Kernel-402SH-v1.img`（11.6 MB） |
| 所需环境 | lk2nd，以及名称以 `-std` 结尾的 402SH 专用 TWRP |

### 与原始 ROM 的区别
- 移除将内核写入 recovery 分区的步骤
- 删除可能损坏 lk2nd 的恢复脚本
- 在将机型识别为 `LA26` 的 TWRP 中也可安装

系统内容与原始 ROM 相同，不包含内核。

### 功能
以下结果在一台同时安装了专用内核的 402SH 上确认。

| 功能 | 状态 |
|---|---|
| 屏幕、触摸、Wi-Fi | 正常 |
| 扬声器、3.5 mm 耳机 | 正常 |
| 相机（拍照、自动对焦、录像） | 正常，需要专用内核 |
| 传感器（屏幕自动旋转等） | 正常，需要专用内核 |
| 蓝牙 | 已确认可保持开启，需要专用内核。音频输出未验证 |
| SIM 卡识别 | 正常，需要专用内核 |
| FeliCa | 已确认可检测到其他设备，需要专用内核。支付未验证 |
| 语音通话、移动数据 | 未验证 |
| 观看电视 | 不支持 |
| Google 应用 | 不包含（需另行安装） |
| root 权限 | 使用 `addonsu-14.1-arm-signed.zip` 另行安装（可选） |

### 安装步骤
1. 将电池充电至 50% 以上，并进行完整备份。
2. 在关机状态下按住音量加键并开机，进入 TWRP。
3. 执行 **Wipe → Swipe to Factory Reset**。请勿执行 **Format Data**。
4. 将 ROM 文件从电脑复制到手机。
   ```
   adb push lineage-14.1-20201213-pa26-402sh-std.zip /sdcard/
   ```
5. 在 **Install** 中选择 ROM 文件并安装。请确认显示 `kernel and recovery are NOT written by this zip`。
6. 如需 Google 应用，请不要重启，接着安装 Open GApps（arm、7.1、pico）。
7. 如需 root 权限，请不要重启，接着安装 `addonsu-14.1-arm-signed.zip`。首次启动后，在**设置 → 开发者选项 → Root 权限**中启用。
8. 关机后按住音量减键并开机，进入 fastboot 模式。
9. 安装专用内核并重启。
   ```
   fastboot flash boot Nadeshiko-Kernel-402SH-v1.img
   fastboot reboot
   ```
10. 首次启动可能需要 10 分钟以上。如相机或传感器无法工作，请再重启一次。

### 注意事项
> [!CAUTION]
> - 请勿写入或清除 `aboot`、`sbl1`、`tz`、`rpm`、`sdi`、`modemst1`、`modemst2` 分区。
> - 请勿使用 `dd` 或 TWRP 直接写入 `boot` 分区，否则可能清除 lk2nd，导致手机无法启动。
> - 请勿安装普通版 Magisk，它可能覆盖 lk2nd。如需 root 权限，请使用 addonsu。
> - 请勿初始化 FeliCa 芯片。已注册的卡片将无法恢复。

> [!NOTE]
> - 安全补丁已于 2020 年停止更新，且 SELinux 以 permissive 状态运行。不建议用于金融交易等重要用途。
> - 专用内核会自动向新安装的 ROM 添加所需文件，此功能尚未在实际手机上测试。
> - 运营商锁（SIM 锁）不会被解除。
> - 本 ROM 包含高通和夏普的非公开文件，未发现允许再分发的许可证。
> - 因安装产生的问题由用户自行承担责任。
