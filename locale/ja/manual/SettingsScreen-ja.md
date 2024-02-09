# 設定画面

## 概要

アプリの設定を行います。

## 画面構成

### 画面イメージ

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1.png" width="240px" />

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
      <th>バックボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_back.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると遷移元の画面に戻ります。
      </td>
    </tr>
    <tr>
      <th>テーマ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_item_theme.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、テーマ設定ダイアログを開きます。初期値は"デフォルト"です。<br />
      ダイアログからテーマを選択すると、アプリのテーマを切り替えます。<br />
      選択項目は次の通りです。
      <dl>
      <dt><strong>デフォルト</strong></dt>
      <dd>端末に設定に従います。</dd>
      <dt><strong>ライト</strong></dt>
      <dd>ライトテーマ固定で表示します。</dd>
      <dt><strong>ダーク</strong></dt>
      <dd>ダークテーマ固定で表示します。</dd>
      </dl>
      <p><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_dialog_theme.png" width="200" /></p>
      </td>
    </tr>
    <tr>
      <th>言語</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_item_language.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、言語設定ダイアログを開きます。初期値は端末の言語ですが、未対応言語の場合は"英語"です。<br />
      ダイアログからテーマを選択すると、アプリの表示言語を切り替えます。<br />
      選択項目は、アプリがサポートしている言語になります。
      <p><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_dialog_language.png" width="200" /></p>
      </td>
    </tr>
    <tr>
      <th>言語開けるファイル上限</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_item_file_open_limit.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      同時にオープン可能なファイルの数を、1-999の間で設定します。初期値は30です。<br />
      上限に達した後に新たなファイルをオープンしようとした場合、処理をロックします。値を大きくして一度に大量のファイルを開くと、動作が不安定になる場合があります。
      </td>
    </tr>
    <tr>
      <th>ファイル利用時に通知を表示</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_item_notification.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、ファイルアクセスが発生すると、ファイル名をAndroid通知としてを表示します。通知の表示中は、Androidからアプリが強制終了されることを防止します。
      </td>
    </tr>
    <tr>
      <th>ローカルストレージとして使う</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_item_local_storage.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、登録したストレージがローカルストレージとして認識されるようになります。利用先ストレージをローカルストレージに限定しているアプリから見えるようになります。ただし、そうしたアプリはローカルストレージ以外からアクセスすることを想定していないため、正しく動作しない可能性があります。<br />
      設定を反映するにはDocumentsProviderの再登録が必要となるため、Androidの再起動を行ってください。
      </td>
    </tr>
    <tr>
      <th>ライブラリ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_info_libraries.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、アプリに使用しているライブラリの一覧を開きます。
      </td>
    </tr>
    <tr>
      <th>貢献者</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_info_contributors.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、GitHubの<a href="https://github.com/wa2c/cifs-documents-provider/graphs/contributors">Contributors</a>を開きます。
      </td>
    </tr>
    <tr>
      <th>アプリ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_settings_1_info_contributors.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、アプリ情報画面を開きます。
      </td>
    </tr>
  </tbody>
</table>

## 動作

<table>
<tr><th width="120">アクション</th><th>動作</th></tr>
<tr><th>初期表示</th><td>現在の設定値を反映して画面を表示します。</td></tr>
<tr><th>バックキー</th><td>遷移元の画面に戻ります。</td></tr>
</table>

