# BT AutoPlay

Bluetooth 機器（車・スピーカー・イヤホンなど）につないだら、音楽アプリで自動的に再生を始める Android アプリです。

車に乗ってスマホがカーオーディオにつながると、いつものプレイリストが流れ始める。そんな使い方を想定しています。再生は画面を出さずに始まるので、操作の邪魔をしません。

## 主な機能

### 自動再生
- 登録した Bluetooth 機器につながると、自動で再生を始めます（複数の機器を登録できます）
- YouTube Music では、プレイリストを指定して再生できます。ほかの音楽アプリでは、前回聴いていた続きを再生します
- 前回止まったところ（曲と位置）から再開できます
- 機器に音声がつながってから再生するので、スマホのスピーカーから急に音が出ることはありません
- 通話中は再生しません
- 切断したら一時停止し、すぐにつなぎ直したときは続きから再生します

### 機器ごとの設定
機器ごとに、次の項目を変えられます。
- 再生するアプリ・プレイリスト・シャッフル／リピート
- 再生を始めるまでの待ち時間
- 充電中のときだけ再生する（車でエンジンをかけたときだけ、など）
- つないだときの音量（ゆっくり上げることもできます）
- 音質（イコライザー。プリセットのほか、10バンドで細かく調整して名前を付けて保存できます）

### 曜日・時間帯で切り替え
平日の朝は通勤用、土日はドライブ用のように、曜日と時間帯でプレイリストを切り替えられます。

### そのほか
- 再生の履歴（うまく再生できなかったときは理由も表示し、通知でもお知らせします）
- クイック設定のタイル、ホーム画面のウィジェット、アプリのショートカットから、オン／オフや「今すぐ再生」を操作できます
- 設定のバックアップ（機種変更のときに、ファイルで引き継げます）
- アプリの中から新しいバージョンに更新できます

## 動作環境
- Android 13 以降
- YouTube Music、またはメディアの操作に対応した音楽アプリ

## インストール
1. [Releases](https://github.com/uroboy/BluetoothAutoPlay/releases/latest) から最新の `BtAutoPlay-vX.X.X.apk` をダウンロードします
2. スマホで開いてインストールします（初回は「不明なアプリのインストール」の許可が必要です）

2回目以降は、アプリの「設定 → このアプリ → アプリの更新」から更新できます。

## 使い方
1. アプリを開き、「セットアップ」の項目をすべて許可します
   - Bluetooth の利用、通知の表示、ほかのアプリの上に表示、通知へのアクセス、電池の使用（制限なし）
2. 「ホーム」の「機器を追加・変更」で、使う Bluetooth 機器を選びます
3. 「自動再生をオンにする」を押します

あとは機器につなぐだけで再生が始まります。再生するアプリやプレイリストは「設定」で変えられます。

## 設定の構成
| 大項目 | 内容 |
|---|---|
| 共通の設定 | 再生する内容、再生を始めるとき、曜日・時間帯で切り替え、切断したとき、うまく再生できないとき |
| 機器ごとの設定 | 機器ごとに、再生する内容・再生を始めるとき・音量・音質を変更 |
| このアプリ | 設定のバックアップ、アプリの更新、使用状況の送信、ライセンス |

## うまく動かないとき
- **再生が始まらない**：「セットアップ」に未設定の項目がないか確かめてください。特に電池の使用が「制限なし」になっていないと、画面が消えている間に止められることがあります
- **「通知へのアクセス」が選べない**：アプリ情報の右上の「︙」→「制限付き設定を許可」を選んでから、もう一度お試しください
- **再生できなかった理由を知りたい**：ホームの「再生履歴」に理由が表示されます

## プライバシー
アプリの改善のため、利用者が同意した場合に限り、使用状況とアプリの異常終了の情報を Google（Firebase）に送信します。
初回起動時に送信するかどうかを確認し、あとから「設定 → このアプリ → 使用状況の送信」でいつでも変更できます。同意しない場合は何も送信しません。

**送信する情報**
- 自動再生の結果（再生できたか、できなかった理由、再試行の回数、再生までにかかった時間、使用した音楽アプリ）
- アプリが異常終了したときの情報（エラーの内容と発生箇所）
- 端末の機種、Android のバージョン、アプリのバージョン、おおまかな地域（国・地域）、利用の回数や時間など、Google Analytics for Firebase が自動で集める情報

**送信しない情報**
- Bluetooth 機器の名前とアドレス
- プレイリストの名前、再生した曲
- アプリ内のログと再生履歴
- 広告 ID（広告には使用しません）

送信した情報は、不具合の調査とアプリの改善のためだけに使用し、第三者への販売や広告には使用しません。情報は Google のサーバーに保存され、[Google のプライバシーポリシー](https://policies.google.com/privacy)に従って扱われます。
使用するサービス：[Google Analytics for Firebase](https://firebase.google.com/docs/analytics)、[Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)

## ライセンス
Copyright © 2026 uroboy. All rights reserved.

本アプリの著作権は uroboy に帰属します。本アプリの全部または一部を、許可なく再配布することを禁止します。本アプリは、このリポジトリの [Releases](https://github.com/uroboy/BluetoothAutoPlay/releases) から入手してください。詳しくは [LICENSE](LICENSE) をご覧ください。

## 使用しているオープンソースソフトウェア
このアプリは、次のソフトウェアを使用しています。含まれるライブラリの一覧とライセンスの全文は、アプリの「設定 → このアプリ → ライセンス」で確認できます。

| 名称 | ライセンス | 用途 |
|---|---|---|
| [Kotlin Standard Library](https://github.com/JetBrains/kotlin) | Apache License 2.0 | アプリ全体（Kotlin の標準ライブラリ） |
| [Material Icons](https://github.com/google/material-design-icons) | Apache License 2.0 | 画面下部のメニュー、クイック設定のタイル、ショートカットのアイコン |
| [Firebase Android SDK](https://github.com/firebase/firebase-android-sdk)（Analytics、Crashlytics） | Apache License 2.0、Android Software Development Kit License | 使用状況とクラッシュの送信 |
| Google Play 開発者サービス | [Android Software Development Kit License](https://developer.android.com/studio/terms) | 使用状況の送信（Firebase が使用） |
| [AndroidX](https://developer.android.com/jetpack/androidx) | Apache License 2.0 | Firebase が内部で使用 |
| Kotlin Coroutines / Serialization、Guava、Okio、Google Data Transport ほか | Apache License 2.0 | Firebase が内部で使用 |
| [Checker Framework Qualifiers](https://checkerframework.org/) | MIT License | Firebase が内部で使用 |
| Protocol Buffers（DataStore に同梱） | BSD 3-Clause License | Firebase が内部で使用 |

Apache License 2.0 の全文：https://www.apache.org/licenses/LICENSE-2.0
