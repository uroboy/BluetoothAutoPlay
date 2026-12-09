# BT AutoPlay（配布用）

Bluetooth 機器（車・スピーカー・イヤホンなど）につないだら、音楽アプリで自動的に再生を始める Android アプリです。

このリポジトリは **配布専用** です。アプリ（APK）と変更点だけを [Releases](https://github.com/uroboy/BluetoothAutoPlay/releases) に置いています。ソースコードは公開していません。

## 入れ方

1. [最新の Release](https://github.com/uroboy/BluetoothAutoPlay/releases/latest) から `BtAutoPlay-vX.XX.apk` をダウンロードします。
2. スマホで開いてインストールします（初回は「不明なアプリのインストール」の許可が必要です）。
3. 一度入れたあとは、アプリの「設定 → このアプリ → アプリの更新」から更新できます。

対応：Android 13 以降

## 本物かどうかの確かめ方

すべての APK は同じ鍵で署名しています。署名の証明書の SHA-256 は次のとおりです。

```
ae4f9ead00cb60d37d0cab12e24b2777d13f1562df42c9e5443e386f270db890
```

パソコンでは、Android SDK の `apksigner` で確かめられます。

```
apksigner verify --print-certs BtAutoPlay-vX.XX.apk
```

`Signer #1 certificate SHA-256 digest` が上の値と同じなら、正規の APK です。各 Release には、APK ファイル自体の SHA-256 も載せています。

- Android は、署名が違う APK を上書きインストールしません。
- アプリ内の更新機能も、署名が一致することを確かめてからインストールします。
- アプリは起動時にも自分の署名を確かめ、正規のものでなければ動作しません。
