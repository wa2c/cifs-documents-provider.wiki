# 編集画面

## 概要

ストレージの接続情報を作成・編集します。

## 画面構成

### 画面イメージ

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1.png" width="240px" />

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
      <th>バックボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_back.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると遷移元の画面に戻ります。<br />
      設定に変更がある場合、確認ダイアログを表示します。<br />
      ダイアログでOKボタンをタップすると、変更を破棄して遷移元の画面に戻ります。
      </td>
    </tr>
    <tr>
      <th>接続チェックボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_check.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、現在入力中の設定に対してストレージの接続チェックを行います。チェックの結果、ポップアップメッセージを表示してアイコンを変更します。<br />
      チェック結果の内容は次の通りになります。
      <dl>
      <dt><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_check_success.png" width="32" /> 成功</dt>
      <dd>接続に成功しました。ストレージは利用可能です。</dd>
      <dt><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_check_warning.png" width="32" /> 警告</dt>
      <dd>接続に成功しましたが、一部設定に問題があります。(指定のフォルダが存在しない、等)</dd>
      <dt><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_check_error.png" width="32" /> 失敗</dt>
      <dd>接続に失敗しました。設定を見直すか、ネットワークを確認してください。</dd>
      </dl>
      接続に影響のある設定値を変更した場合、アイコンの表示をリセットします。
      </td>
    </tr>
    <tr>
      <th>削除ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_delete.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、削除確認ダイアログを表示します。<br />
      ダイアログでOKボタンをタップすると、設定を削除して<a href="HomeScreen-ja">ホーム画面</a>に遷移します。
      </td>
    </tr>
    <tr>
      <th>ID</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_id.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続情報のIDを設定します。必須入力です。<br />
      初回登録時はランダムに生成されたUUIDが初期値として入力されており、任意の文字列に変更可能です。登録後は変更できません。また、他の接続情報IDと重複することはできません。<br />
      他のアプリに共有するURIに利用します。
      </td>
    </tr>
    <tr>
      <th>名称</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_name.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続情報の名称を設定します。必須入力です。<br />
      <a href="HomeScreen-ja">ホーム画面</a>やファイル選択ピッカーに表示する名称になります。
      </td>
    </tr>
    <tr>
      <th>ストレージ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_storage.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      ストレージの種別を選択します。<br />
      ストレージ種別によって、以降の設定入力項目が変化します。
      </td>
    </tr>
    <tr>
      <th>ドメイン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_domain.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のドメインを設定します。<br />
      ストレージ種別がSMBの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>ホスト</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_host.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のホスト名またはIPアドレスを入力します。
      </td>
    </tr>
    <tr>
      <th>ホスト検索ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_host_button.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、<a href="HostScreen-ja">ホスト検索画面</a>に遷移します。ホスト画面でホスト名またはIPアドレスを選択すると、選択結果の内容に基づきホストの内容を更新します。
      </td>
    </tr>
    <tr>
      <th>ポート</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_port.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のポート番号を設定します。初期値は未入力です。<br />
      未入力の場合、ストレージに合わせた標準ポートを利用します。
      </td>
    </tr>
    <tr>
      <th>DFS(Distributed File System)利用</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_dfs.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、DFS(Distributed File System)が有効になります。<br />
      ストレージ種別がSMBの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>ユーザー名</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_user.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      認証に使用するアカウント名を設定します。<br />
      匿名がONの場合、利用不可になります。
      </td>
    </tr>
    <tr>
      <th>パスワード</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_password.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      認証に使用するパスワードを設定します。<br />
      匿名がONの場合、利用不可になります。
      </td>
    </tr>
    <tr>
      <th>匿名</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_anonymous.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、匿名アカウントでアクセスします。
      </td>
    </tr>
    <tr>
      <th>アクティブモード</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_ftp_active.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、アクティブモードで通信します。<br />
      ストレージ種別がFTPの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>文字コード</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_ftp_encoding.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      通信の文字コードを選択します。<br />
      文字化けする場合に変更します。<br />
      ストレージ種別がFTPの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>フォルダ</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_folder.png"  width="360"/></th>
    </tr>
    <tr>
      <td colspan="2">
      他のアプリに共有するフォルダのパスを設定します。初期値は未入力です。<br />
      接続先のルートからの相対パスになります。未入力の場合はルートになります。
      </td>
    </tr>
    <tr>
      <th>フォルダ選択ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_folder_button.png" width="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、<a href="FolderScreen-ja">フォルダ選択画面</a>に遷移します。選択結果の内容に基づき、フォルダの内容を更新します。<br />
      他のアプリに共有するフォルダのパスを設定します。<br />
      接続先のルートからの相対パスになります。
      </td>
    </tr>
    <tr>
      <th>安全なデータ転送</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_safe.png"  width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、ライブラリのアクセス処理を使用します。ファイルに対する部分的にアクセス処理に向いています。<br />
      OFFの場合、データ先読み処理によって転送を高速化します。ファイルのデータ転送に向いています。転送が不安定になる場合があります。<br />
      一部の対応ストレージを選択すると表示します。
      </td>
    </tr>
    <tr>
      <th>読込み専用</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_readonly.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ストレージを読込み専用とします。書き込みが発生した場合はエラーとなります。ストレージに対して書込みを許可したくない場合に利用します。
      </td>
    </tr>
    <tr>
      <th>保存時に拡張子を付与</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_input_extension.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ファイル保存時に、データ種別に応じた拡張子を付与します。同一の拡張子を持つ場合や、種別の判定に失敗した場合は付与しません。ファイル保存時に拡張子が付与されないアプリに対して利用します。
      </td>
    </tr>
    <tr>
      <th>ストレージURI</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_info_storage_uri.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      現在の設定値から作成された、アクセス先となるストレージURIを表示します。他のアプリからは、この場所がルートとして見えます。
      </td>
    </tr>
    <tr>
      <th>共有URI</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_info_shared_uri.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      現在の設定値から作成された、他のアプリに共有するDocumentProviderのルートURI (content://...) を表示します。他のアプリがこのURIにアクセスすると、ストレージURIの内容を返します。<br />
      一度接続情報が作成された後は変更されません。
      </td>
    </tr>
    <tr>
      <th>保存ボタン</th><th><img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_edit_1_save_button.png" width="360" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、現在の設定を保存して<a href="MainScreen-ja">メイン画面</a>に遷移します。
      </td>
    </tr>
  </tbody>
</table>

## 動作

| アクション | 動作 |
|------------|------|
| 初期表示<br />(<a href="HomeScreen-ja">ホーム画面</a>遷移) | 該当する接続情報を反映して画面を表示します。 |
| 初期表示<br />(<a href="HostScreen-ja">ホスト検索画面</a>遷移) | 渡された値をホストの初期値に、生成したランダムUUIDをIDの初期値にしてして画面を表示します。 |
| バックキー | 遷移元の画面に戻ります。 |


<table>
<tr><th width="100">アクション</th><th>動作</th></tr>
<tr><th>初期表示<br />(<a href="HomeScreen-ja">ホーム画面</a>遷移)</th><td>該当する接続情報を反映して画面を表示します。</td></tr>
<tr><th>初期表示<br />(<a href="HostScreen-ja">ホスト検索画面</a>遷移)</th><td>渡された値をホストの初期値に、生成したランダムUUIDをIDの初期値にしてして画面を表示します。</td></tr>
<tr><th>画面戻り表示</th><td>編集中の接続情報を読込んで画面を表示します。</td></tr>
<tr><th>バックキー</th><td>遷移元の画面に戻ります。<br />設定に変更がある場合、確認ダイアログを表示します。<br />ダイアログでOKボタンをタップすると、変更を破棄して遷移元の画面に戻ります。</td></tr>
</table>