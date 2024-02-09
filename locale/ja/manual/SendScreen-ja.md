# ファイル転送画面

## 概要

ファイルの転送を行います。<br />
ファイル共有時に本アプリを指定すると、この画面を表示して転送を開始します。<br />
転送対象ファイルが一覧に残っている場合、アプリ起動時は本画面を開きます。

## 画面構成

### 画面イメージ

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1.png" width="240px" />

### 画面詳細

<table>
  <thead>
    <tr>
      <th width="120">項目</th>
      <th>画像</th>
    </tr>
  </thead>
  <tbody align="left">
    <tr>
      <th>閉じるボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1_close.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、終了確認ダイアログを表示します。<br />
      ダイアログのOKボタンを押すと、現在の転送中・転送待機中の項目をすべてキャンセルして一覧をクリアし、アプリを終了します。
      </td>
    </tr>
    <tr>
      <th>転送情報</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1_item_transfer.png" width="360" /><br /><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1_item_ready.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      ホスト検索結果を、ソート設定に従った順序で一覧表示します。<br />
      1行目はファイル名を表示します。<br />
      2行目は転送状態を示します。転送中とそれ以外の状態で表示内容が異なります。
      <dl>
      <dt>転送中</dt>
      <dd>現在の転送状態を0.5秒間隔で更新します。また、下端には転送進捗率のプログレスバーを表示します。</dd>
      <dt>それ以外</dt>
      <dd>現在の状態を示します。表示する状態は次の通りです。
        <dl>
        <dt>待機</dt>
        <dd>転送待機中です。</dd>
        <dt>ファイルが存在します</dt>
        <dd>同名のファイルが存在するため中断しています。</dd>
        <dt>完了しました</dt>
        <dd>転送が完了しました。</dd>
        <dt>失敗しました</dt>
        <dd>転送に失敗しました。</dd>
        <dt>キャンセルしました</dt>
        <dd>転送をキャンセルしました。</dd>
        </dl>
      </dd>
      </dl>
      項目をタップすると、メニューを表示します。メニュー項目次に示します。選択可能な項目は、転送状態によってに異なります。
      <dl>
      <dt>キャンセル</dt>
      <dd>転送中、待機中、中断中の項目をキャンセルします。</dd>
      <dt>再試行</dt>
      <dd>キャンセル、転送失敗、中断中の項目を待機状態にします。</dd>
      <dt>削除</dt>
      <dd>項目を削除します。転送中の場合は転送をキャンセルした上で削除します。</dd>
      </dl>
      </td>
    </tr>
    <tr>
      <th>キャンセルボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1_cancel.png" width="360p" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、現在の転送中・転送待機中の項目をすべてキャンセルします。
      </td>
    </tr>
  </tbody>
</table>

## 動作

<table>
<tr><th width="100">アクション</th><th>動作</th></tr>
<tr><th>初期表示</th><td>遷移元アプリからファイルが渡された場合、一覧に転送情報を追加します。転送先にファイルが存在する場合、上書き確認ダイアログを表示します。転送中のファイルが存在しない場合、転送を開始します。</td></tr>
<tr><th>バックキー</th><td>終了確認ダイアログを表示します。<br />ダイアログのOKボタンを押すと、現在の転送中・転送待機中の項目をすべてキャンセルして一覧をクリアし、アプリを終了します。</td></tr>
<tr><th>転送</th><td>一覧の中にある待機中のファイル転送を開始します。転送が完了すると、次の待機中ファイルの転送を開始します。待機中のファイルが無い場合、転送を終了します。<br />転送中は、Androidの通知を表示します。</td></tr>
</table>
