# smabo

*[English](./README.md) / 日本語*

<p align="center">
  <img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/hero_ja.webp" alt="smabo" width="300">
</p>

<h3 align="center">手持ちのスマホが顔とセンサーになる、手のひらサイズのロボット</h3>

<p align="center"><a href="https://smabo-smartphone-robot.github.io/ja/">紹介サイト</a> ・ <a href="https://smabo-smartphone-robot.github.io/ja/guides/startup/">起動ガイド</a> ・ <a href="https://github.com/smabo-smartphone-robot/smabo-sim">実機なしで試す</a></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/robots.jpg" alt="組み替えて、ハンド・首振り・移動ロボット・ロボットアーム・ナビゲーションに" width="880"><br>
  <b>組み替えて、ハンド・首振り・移動ロボット・ロボットアーム・ナビゲーションに</b>
</p>

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/assemble.gif" alt="工具なしで組み立て" width="230"><br><b>工具なしで組み立て</b><br>3D プリンターの部品をブロックのように</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/face.gif" alt="スマホが顔になる" width="230"><br><b>スマホが顔になる</b><br>表情・視線・おしゃべり</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/follow.gif" alt="見て、追いかける" width="230"><br><b>見て、追いかける</b><br>色・顔・マーカー・QR コード</td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/arm.gif" alt="アームを動かす" width="230"><br><b>アームを動かす</b><br>ブラウザから、MoveIt 2 の計画でも</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/nav.gif" alt="自分で走る" width="230"><br><b>自分で走る</b><br>地図を作って、目的地まで</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/hand.gif" alt="手を振る" width="230"><br><b>手を振る</b><br>操作しても、smabo に任せても</td>
  </tr>
</table>

本organizationでは、スマートフォンが入るロボット「smabo」に関するリポジトリを管理しています。

smaboには、以下のような特徴があります。
- 各パーツをブロックのように、完全工具不要でつけ外し可能
- お手持ちのスマホをロボットのセンサ、顔として使用可能

工具不要で組み立て可能なので、初学者の方にもピッタリなロボットです！

詳しくは、[smabo紹介サイト](https://smabo-smartphone-robot.github.io/ja/)をご覧ください。


# できること

| 機能 | 内容 | 必要な構成 |
|---|---|---|
| [顔と表情](https://smabo-smartphone-robot.github.io/ja/guides/smabo_face/) | スマホの画面が smabo の顔になり、表情や視線を変えられる | smabo-app |
| [音声処理](https://smabo-smartphone-robot.github.io/ja/guides/audioproc/) | ウェイクワードで話しかけると音声認識し、好きな文章を話す | smabo-app |
| [画像処理](https://smabo-smartphone-robot.github.io/ja/guides/imgproc/) | カメラで AR マーカー・色・顔・QR を認識し、目や首、走行で追いかける | smabo-app |
| 手動操作 | ブラウザのジョイスティックで走行、スライダーでサーボを操作 | smabo-app + smabo-web + smabo-mcu |
| [ナビゲーション](https://smabo-smartphone-robot.github.io/ja/guides/nav/) | LiDAR で地図を作り（SLAM）、指定した場所まで自律移動 | smabo-app + smabo-mcu + smabo-ros |
| [動作計画](https://smabo-smartphone-robot.github.io/ja/guides/plan/) | MoveIt 2 でアームの動きを計画して実行 | smabo-app + smabo-mcu + smabo-ros |

実機がなくても、[smabo-sim](https://github.com/smabo-smartphone-robot/smabo-sim) で smabo-web と smabo-ros を試せます（サーバーは smabo-app、または PC で動かす smabo_server）。

# しくみ

```mermaid
flowchart LR
  subgraph phone["📱 スマホ"]
    app["📱 smabo-app<br/>顔・センサー・音声認識・画像処理"]
    server["サーバー :9090<br/>（アプリの中）"]
  end
  web["🖥️ smabo-web<br/>ブラウザ"]
  mcu["🔌 smabo-mcu<br/>モータ・サーボ・LiDAR"]
  ext["🤖 外部のプログラム<br/>smabo-ros など（PC）"]
  app <-->|WebSocket| server
  web <-->|WebSocket| server
  mcu <-->|WebSocket| server
  ext <-->|WebSocket| server
  app -.->|"カメラ映像（WebRTC）"| web
```

スマホの smabo-app がサーバーになり、すべての機器とプログラムが、同じ Wi-Fi から同じアドレスにつながります。サーバーは、届いたメッセージを、それを申し込んだ相手に配ります。smabo-ros は、ナビゲーションや動作計画を使うときだけ加えます（操作画面は smabo-ros が自分で配ります）。

# リポジトリ

smaboに関するリポジトリは、以下の通りです。
- [smabo-app](https://github.com/smabo-smartphone-robot/smabo-app)
    - スマートフォンアプリ
    - スマホをロボットのセンサ、ロボットの顔として使用
    - 各コンポーネントがつなぐサーバー、音声認識・画像処理、LLM との会話の担当
- [smabo-mcu](https://github.com/smabo-smartphone-robot/smabo-mcu)
    - マイコンのファームウェア（既定はESP32）
    - ロボットのアクチュエータ（モータなど）を制御
- [smabo-ros](https://github.com/smabo-smartphone-robot/smabo-ros)
    - smabo-appのサーバーにつなぎ、smaboの通信をROS2通信（DDS）に変換
    - ROSの豊富なライブラリやツール（nav2, moveitなど）をsmaboで利用可能にする（オプション、必須ではない）
- [smabo-web](https://github.com/smabo-smartphone-robot/smabo-web)
    - smaboの設定変更、手動操作、センサ情報の可視化などをweb上で可能とする補助ツール
- [smabo-hardware](https://github.com/smabo-smartphone-robot/smabo-hardware)
    - smaboの組み立て手順を記載
    - 各パーツのstl, stepファイルを管理
- [smabo-sim](https://github.com/smabo-smartphone-robot/smabo-sim)
    - smabo-mcuとスマホの代わりに動くシミュレータ（MuJoCo）
    - 実機がなくても、smabo-webとsmabo-rosをそのまま試せる
- [smabo-protocol](https://github.com/smabo-smartphone-robot/smabo-protocol)
    - リポジトリ間の通信の決めごと（トピックと型）の正本
    - 各リポジトリで使う定義ファイルを生成
- [smabo-extension-template](https://github.com/smabo-smartphone-robot/smabo-extension-template)
    - smaboにつなぐ自分のプログラムのテンプレート（Python、ROS 2 不要）
    - 走らせる、LLMのツールを足す、音声認識を替える、の3つの例つき
- [smabo-smartphone-robot.github.io](https://github.com/smabo-smartphone-robot/smabo-smartphone-robot.github.io)
    - smaboのサイトの管理（概要、セットアップ手順、設計書など）

# はじめかた

1. [smabo紹介サイト](https://smabo-smartphone-robot.github.io/ja/) の組み立てガイドで、3Dプリントした部品を組み立てる（部品のデータは [smabo-hardware](https://github.com/smabo-smartphone-robot/smabo-hardware)）
2. [起動手順](https://smabo-smartphone-robot.github.io/ja/guides/startup/) に沿って、smabo-app・smabo-web・smabo-mcu を起動してつなぐ

# 貢献

不具合の報告、機能の提案、プルリクエストを歓迎しています。各リポジトリの Issue から、テンプレートに沿って作成してください。
進め方は [CONTRIBUTING.md](https://github.com/smabo-smartphone-robot/.github/blob/main/CONTRIBUTING.md) を見てください。

# ライセンス

すべてのリポジトリは [MIT ライセンス](https://opensource.org/license/mit) です。
