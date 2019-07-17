## Task
* [x] 簡単な画面のモックを作ってみる
* [x] RESTAPIサーバのモック
  * [doko-server-mock](https://github.com/t-murata-star/doko-server-mock)
* [x] モック用データ作成
* [ ] 各ボタン機能
* [ ] (不要かもしれないけど)離席状態も表示する
* [ ] 初回起動時
  * [ ] 自動起動設定
  * [ ] 名前登録
* [ ] 状態によって色を変える
* [ ] 初回起動以降、自分の情報を保持する（electron内部で設定保持可能か？）
* [x] リサイズできないようにする
* [ ] serviceWorkerの役割調査
* [x] redux導入(APIリクエストのロジックも組む)
* [ ] APIリクエストエラー処理
* [x] 最小化時にタスクトレイに格納する@Windows

## 必要なAPI
* 登録者情報一覧取得(GET)
* 登録者情報編集(POST)
* 登録者情報削除(DELETE)