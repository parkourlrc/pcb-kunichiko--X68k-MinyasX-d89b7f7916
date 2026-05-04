# MinyasX Firmware Update

CH32X035 のファームウェアを Web ブラウザから書き込むためのページです。

## 使い方

1. CH32X035 の BOOT ボタンを押しながら USB ケーブルを接続する（または BOOT を押しながら RESET を押して離す）
2. Chromium 系ブラウザ（Chrome, Edge）で [ファームウェア更新ページ](https://kunichiko.github.io/X68k-MinyasX/firmware/) を開く
3. 「デバイスに接続」を押し、「QinHeng Electronics 製のデバイス」を選択する
4. ファームウェアバージョンを選択して「書き込み」を押す
5. 書き込み完了後、USB ケーブルを抜き差しして通常モードで起動する

## 動作環境

- **ブラウザ**: Chrome, Edge（WebUSB 対応ブラウザが必要。Safari / Firefox は非対応）
- **OS**: Windows, macOS, Linux, ChromeOS, Android

## 技術情報

- [WebUSB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API) を使用して WCH ISP プロトコルで CH32X035 に書き込みます
- `ch32flasher.js` は [chprog](https://github.com/wagiminator/MCU-Flash-Tools)（MIT License）のプロトコル実装を参考に JavaScript で再実装したものです
