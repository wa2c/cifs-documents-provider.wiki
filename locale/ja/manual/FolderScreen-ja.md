# フォルダ選択画面

## 概要

ストレージ上の共有対象フォルダを選択します。<br />
一覧に、現在選択しているフォルダの内容を表示します。

## 画面構成

### 画面イメージ

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1.png" width="240px" />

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
      <th>バックボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_back.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると遷移元の画面に戻ります。
      </td>
    </tr>
    <tr>
      <th>リロードボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_reload.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、選択フォルダの内容を再読込みします。<br />
      読込み中は、アイコンが回転します。更新が完了すると停止します。
      </td>
    </tr>
    <tr>
      <th>上位ディレクトリ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_item_up.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、選択フォルダの上位フォルダを選択して内容を読込みます。<br />
      選択フォルダがルート以外の場合に表示します。
      </td>
    </tr>
    <tr>
      <th>フォルダ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_item.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      選択フォルダに含まれるフォルダを一覧表示します。<br />
      項目をタップすると、該当フォルダを選択して内容を読込みます。
      </td>
    </tr>
    <tr>
      <th>ストレージURI</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_uri.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      選択フォルダのストレージURIを表示します。<br />
      文字の長さが横幅に収まらない場合は、横スクロール操作が可能です。
      </td>
    </tr>
    <tr>
      <th>設定ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_folder_1_set.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、選択フォルダのURIを<a href="EditScreen-ja">編集画面</a>に渡して戻ります。
      </td>
    </tr>
  </tbody>
</table>

## 動作

<table>
<tr><th width="120">アクション</th><th>動作</th></tr>
<tr><th>初期表示</th><td>遷移元の<a href="EditScreen-ja">編集画面</a>で設定したフォルダ一覧に反映し、画面を表示します。</td></tr>
<tr><th>バックキー</th><td>選択フォルダの上位フォルダを選択して内容を読込みます。ルートの場合は遷移元の画面に戻ります。</td></tr>
</table>
