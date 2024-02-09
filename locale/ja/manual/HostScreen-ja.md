# ホスト検索画面

## 概要

同一ネットワーク内のホストを検索します。<br />
一覧に、現在のネットワーク内で検索されたホストを表示します。

[ホーム画面](HomeScreen.md)から遷移する場合と、[編集画面](EditScreen.md)から遷移する場合があり、それぞれ表示が一部異なります。

## 画面構成

### 画面イメージ

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1.png" width="240px" />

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
      <th>バックボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_back.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると遷移元の画面に戻ります。
      </td>
    </tr>
    <tr>
      <th>ソートボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_sort.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ソート設定ダイアログを開きます。次のソートが可能です。
      <ul>
        <li>発見した順(昇順/降順)</li>
        <li>ホスト名順(昇順/降順), ホスト名が不明の場合は末尾に表示</li>
        <li>IPアドレス順(昇順/降順)</li>
      </ul>
      選択すると、表示中の 一覧をソートします。
      <p><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_dialog_sort.png" width="200" /></p>
      </td>
    </tr>
    <tr>
      <th>リロードボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_reload.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、現在の一覧をクリアしてネットワーク内のホストの検索を開始します。<br />
      ホスト検索中は、アイコンが回転します。検索が完了すると停止します。
      </td>
    </tr>
    <tr>
      <th>ホスト情報</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_item.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      ホスト検索結果を、ソート設定に従った順序で一覧表示します。<br />
      項目の1行目はホスト名(不明の場合はIPアドレス)、2行目はIPアドレスを表示します。<br />
      項目をタップすると、ホスト名またはIPアドレスを選択するダイアログを表示します。選択した値を<a href="EditScreen-ja">編集画面</a>に渡して遷移します。ホスト名が不明の場合は、ダイアログを表示せずIPアドレスを渡して戻ります。
      <p><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_dialog_select.png" width="200" /></p>
      </td>
    </tr>
    <tr>
      <th>手動設定ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_host_1_set.png" width="360p" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、初期値を設定せず<a href="EditScreen-ja">編集画面</a>に遷移します。<br />
      <a href="EditScreen-ja">編集画面</a>から遷移した場合は非表示となります。
      </td>
    </tr>
  </tbody>
</table>

## 動作

<table>
<tr><th width="100">アクション</th><th>動作</th></tr>
<tr><th>初期表示</th><td>ネットワーク内のホストの検索を開始して画面を表示します。</td></tr>
<tr><th>バックキー</th><td>遷移元の画面に戻ります。</td></tr>
<tr><th>ホスト検索</th><td>ホスト検索を開始すると、ネットワーク内のホストを検索します。発見したホストを一覧に逐次追加し、ソート設定に従った順序で表示します。</td></tr>
</table>