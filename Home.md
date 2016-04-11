#Jenkinsで実現したいこと
できるところから段階的に導入進めていく
- Unityプロジェクトのビルド自動化
- iOS, Androidアプリ（ipa, apk）のパブリッシュ
- Gitから最新ソース取得してビルド
- ビルド結果の通知（Slack）
- テストの自動化
- テスト結果の通知
- 画像圧縮ツールなどの実行

#参考資料
##書籍
- [改訂新版Jenkins実践入門 ――ビルド・テスト・デプロイを自動化する技術 (WEB+DB PRESS plus)](http://www.amazon.co.jp/dp/4774174238/)
- [チーム開発実践入門 ~共同作業を円滑に行うツール・メソッド (WEB+DB PRESS plus)](http://www.amazon.co.jp/dp/4774164283/)

##参考になりそうなページ
- [Unityで開発しているゲームの単体テストをCI環境で運用している話 | GREE Engineers' Blog](http://labs.gree.jp/blog/2015/12/15392/)
- [Jenkins を使って継続的デリバリー・フレームワークをセットアップする](https://www.ibm.com/developerworks/jp/devops/library/d-continuous-delivery-framework-jenkins/)
- [開発者（個人）のためのJenkins - Slave編 - Qiita](http://qiita.com/yasuhiroki/items/d618796a1ba1366c4f80)
- [開発者（個人）のためのJenkins - Git Plugin編 - Qiita](http://qiita.com/yasuhiroki/items/61a2be613fc7dcfc8682)
- [開発者（個人）のためのJenkins - Parameter編 - Qiita](http://qiita.com/yasuhiroki/items/daff66ab18b315ae4298)

##インストール手順とか
Jenkinsのインストールまわりの手順とかをQiitaに書いた
- [MacにHomebrewをインストールする手順とWarningの解決方法 - Qiita](http://qiita.com/unsoluble_sugar/items/6ac1848ba1933ac05c76)
- [MacにHomebrewを使ってJenkinsをインストールする方法 - Qiita](http://qiita.com/unsoluble_sugar/items/db26dca5fc7df0033ae8)
- [MacにHomebrewでインストールしたJenkinsのホームディレクトリの確認方法 - Qiita](http://qiita.com/unsoluble_sugar/items/ff05496aed23c23b4bff)
- [Jenkinsのユーザー作成と権限管理 - Qiita](http://qiita.com/unsoluble_sugar/items/55508a6319463acc863d)

#必要な作業

## Jenkins環境の構築
分散ビルド（ビルド時間が膨大になった際に並列実行して時間短縮したいなど）する場合は、マスター - スレーブ環境を構築する必要がある。必要ない場合は1台にまとめておｋ。

###Jenkinsをインストールするマシン（マスター）
- 社内に専用サーバーを設置
- 外部サービス等との連携が必要な場合は外部からのアクセスが可能な状態にする(リバースプロキシ or firewallの設定変更が必要？)
- 個人PCからでもリモート接続できる状態にする

###ビルド用のマシン（スレーブ）
- 構築手順の概要は[改訂新版Jenkins実践入門 ――ビルド・テスト・デプロイを自動化する技術 (WEB+DB PRESS plus)](http://www.amazon.co.jp/dp/4774174238/)を参考
- スレーブにはJenkins入れる必要はない（Jenkinsスレーブエージェントが起動）
- スレーブは複数に分散も可能（分散することによりマシンの負荷, ビルド時間の削減になる）
- マスター - スレーブ間で通信が出来る状態にする
    - [Jenkinsの管理] - [ノードの管理] - [新規ノード作成] でセットアップ
    - 同一ネットワーク内であれば http://<IPアドレス>:8080/ でアクセス可
- UnityやXcodeなどビルドに必要なツール入れる
- テストツール入れる
- 画像圧縮ツールなど必要なツール入れる

###ビルドツール
- Unityのインストール
- JDKのアップデート
- Android SDKのインストール
- Xcodeのインストール
- 開発証明書、プロビジョニングファイルのインストール

###テストツール
- [Unity5.3からUnit Tests Runnerが組み込みになった - Qiita](http://qiita.com/RyotaMurohoshi/items/9ef76d76de691a98975a)

##セキュリティ設定
ユーザー作成や権限の設定まわり  
Qiitaに書いた→[Jenkinsのユーザー作成と権限管理 - Qiita](http://qiita.com/unsoluble_sugar/items/55508a6319463acc863d)

## GitHubとの連携＆設定

## Unityのビルド設定
Qiitaに書いた→[Unity3dBuilder Pluginを使ってJenkinsでUnityのビルドを自動化。Androidのapkを作ってみた - Qiita](http://qiita.com/unsoluble_sugar/items/a268b6c38d9603d871da)

## Slackとの連携＆設定（通知）
Qiitaに書いた→[Jenkinsのビルド結果をSlackに通知させる - Qiita](http://qiita.com/unsoluble_sugar/items/a42795d108624fcd02d4)

## Jenkinsの便利プラグイン
- [Job Configuration History Plugin](https://wiki.jenkins-ci.org/display/JENKINS/JobConfigHistory+Plugin)（設定の変更履歴を保存できる。差分見たりリストアしたりもできる）
- [Build Pipeline Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Build+Pipeline+Plugin)（ビルドパイプラインの可視化）
    + [Jenkinsの管理] - [プラグインの管理] から「Build Pipeline Plugin」をインストール
    + ダッシュボードのタブで「＋」ボタンをクリック
    + Build Pipeline View を選択し、ビュー名を入力して「OK」をクリック
    + ダッシュボードに入力したビュー名のタブができる
    + ビュー名のタブをクリックするとビルドパイプラインが表示される

## テストの用意＆設定
## 必要ツールの用意＆設定


