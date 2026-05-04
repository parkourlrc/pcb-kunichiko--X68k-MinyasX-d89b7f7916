# MinyasX

MinyasX は、Windows (AT互換機) 用の FDD を**無改造で** X68000 に接続して使えるようにするアダプタです。

## 特徴

- Windows 用の **3モード FDD** を使って、**720KB (2DD)**、**1.2MB (2HD)**、**1.44MB (2HD)** のフロッピーディスクが読み書き可能
- **9scdrv.x** による自動モード切替をサポート（OPTION SELECT 信号を使った自動回転数切り替え）
- **USB PD** による FDD への電源供給（+5V / +12V）。12V が取得できない場合は 5V のみで動作
- **2ドライブ同時接続** に対応（1枚の基板で 2台の FDD を制御可能）
- X68000 本体の電源 ON/OFF に連動した FDD 電源制御
- READY 信号の即時応答（GreenPAK によるハードウェア応答で、X68000 FDC の厳しいタイミング要件に対応）
- DISK_IN / ERR_DISK / FDD_INT のエミュレーション（メディア挿抜の検出・通知）
- INA3221 による VBUS / +12V / +5V の電圧・電流モニタリング
- OLED ディスプレイによるステータス表示（ドライブ状態、回転数、電圧・電流）
- WS2812 LED によるステータス表示

## ハードウェア構成

MinyasX は以下の IC で構成されています:

| IC | 役割 |
|----|------|
| **CH32X035** | マイコン。USB PD ネゴシエーション、FDD 制御ロジック、OLED/LED 制御、I2C マスター |
| **GreenPAK (SLG46826)** x4-5 | READY / DISK_IN 等の即時応答、信号のバッファリング・ロック制御 |
| **INA3221** | 3ch 電圧・電流モニタ IC |
| **SSD1306** | 128x64 OLED ディスプレイコントローラ |

## ディレクトリ構成

```
CH32X035/     - マイコン (CH32X035) ファームウェア
GreenPAK/     - GreenPAK (SLG46826) 設定データ
KiCAD/        - 基板設計データ (KiCad)
docs/         - Web ページ (GitHub Pages)
  firmware/   - WebUSB によるファームウェア更新ページ
```

## ファームウェア更新

CH32X035 のファームウェアは Web ブラウザ (Chrome / Edge) から更新できます:

https://kunichiko.github.io/X68k-MinyasX/firmware/

## 接続方法

X68000 の外部 FDD 端子（D-SUB 37ピン）から 34ピンフラットケーブルに変換し（kani さんの変換基板等を使用）、MinyasX に接続します。MinyasX から DOS/V 用 3モード FDD にストレートケーブルで接続します。

```
X68000 ── D-SUB 37pin → 34pin変換 ── MinyasX ── DOS/V用 3モードFDD
                                         │
                                         └── USB-C (USB PD電源)
```

## ライセンス

[MIT License](LICENSE)
