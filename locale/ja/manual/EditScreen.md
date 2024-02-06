# 編集画面

## 概要

ストレージの接続情報を作成・編集します。

## 画面構成

### 画面イメージ

<img src="./images/screen_edit_1.png" width="240px" />

### 画面詳細


<table>
  <thead>
    <tr>
      <th>項目</th>
      <th>画像</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>バックボタン</th><th><img src="images/screen_edit_1_back.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると遷移元の画面に戻ります。<br />
      設定に変更がある場合、確認ダイアログを表示します。<br />
      ダイアログでOKボタンをタップすると、変更を破棄して遷移元の画面に戻ります。
      </td>
    </tr>
    <tr>
      <th>接続チェックボタン</th><th><img src="images/screen_edit_1_check.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、現在入力中の設定に対してストレージの接続チェックを行います。チェックの結果、ポップアップメッセージを表示してアイコンを変更します。<br />
      チェック結果の内容は次の通りになります。
      <table>
        <tr><td><img src="images/screen_edit_1_check_success.png" height="32" /></td><td>接続に成功しました。ストレージは利用可能です。</td></tr>
        <tr><td><img src="images/screen_edit_1_check_warning.png" height="32" /></td><td>接続に成功しましたが、一部設定に問題があります。(指定のフォルダが存在しない、等)</td></tr>
        <tr><td><img src="images/screen_edit_1_check_error.png" height="32" /></td><td>接続に失敗しました。設定を見直すか、ネットワークを確認してください。</td></tr>
        </tr>
      </table>
      接続に影響のある設定値を変更した場合、アイコンをリセットします。
      </td>
    </tr>
    <tr>
      <th>削除ボタン</th><th><img src="images/screen_edit_1_delete.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、削除確認ダイアログを表示します。<br />
      ダイアログでOKボタンをタップすると、設定を削除して<a href="HomeScreen.md">ホーム画面</a>に遷移します。
      </td>
    </tr>
    <tr>
      <th>ID</th><th><img src="images/screen_edit_1_input_id.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続情報のIDを設定します。必須入力です。<br />
      初回登録時はランダムに生成されたUUIDが初期値として入力されており、任意の文字列に変更可能です。登録後は変更できません。また、他の接続情報IDと重複することはできません。<br />
      他のアプリに共有するURIに利用します。
      </td>
    </tr>
    <tr>
      <th>名称</th><th><img src="images/screen_edit_1_input_name.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続情報の名称を設定します。必須入力です。<br />
      <a href="HomeScreen.md">ホーム画面</a>やファイル選択ピッカーに表示する名称になります。
      </td>
    </tr>
    <tr>
      <th>ストレージ</th><th><img src="images/screen_edit_1_input_storage.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      ストレージの種別を選択します。<br />
      ストレージ種別によって、以降の設定入力項目が変化します。
      </td>
    </tr>
    <tr>
      <th>ドメイン</th><th><img src="images/screen_edit_1_input_domain.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のドメインを設定します。<br />
      ストレージ種別がSMBの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>ホスト</th><th><img src="images/screen_edit_1_input_host.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のホスト名またはIPアドレスを入力します。
      </td>
    </tr>
    <tr>
      <th>ホスト検索ボタン</th><th><img src="images/screen_edit_1_input_host_button.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、<a href="HostScreen.md">ホスト検索画面</a>に遷移します。ホスト画面でホスト名またはIPアドレスを選択すると、選択結果の内容に基づきホストの内容を更新します。
      </td>
    </tr>
    <tr>
      <th>ポート</th><th><img src="images/screen_edit_1_input_port.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      接続先のポート番号を設定します。初期値は未入力です。<br />
      未入力の場合、ストレージに合わせた標準ポートを利用します。
      </td>
    </tr>
    <tr>
      <th>DFS(Distributed File System)利用</th><th><img src="images/screen_edit_1_input_dfs.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、DFS(Distributed File System)が有効になります。<br />
      ストレージ種別がSMBの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>ユーザー名</th><th><img src="images/screen_edit_1_input_user.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      認証に使用するアカウント名を設定します。<br />
      匿名がONの場合、利用不可になります。
      </td>
    </tr>
    <tr>
      <th>パスワード</th><th><img src="images/screen_edit_1_input_password.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      認証に使用するパスワードを設定します。<br />
      匿名がONの場合、利用不可になります。
      </td>
    </tr>
    <tr>
      <th>匿名</th><th><img src="images/screen_edit_1_input_anonymous.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、匿名アカウントでアクセスします。
      </td>
    </tr>
    <tr>
      <th>アクティブモード</th><th><img src="images/screen_edit_1_input_ftp_active.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ONの場合、アクティブモードで通信します。<br />
      ストレージ種別がFTPの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>文字コード</th><th><img src="images/screen_edit_1_input_encoding.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      通信の文字コードを選択します。<br />
      文字化けする場合に変更します。<br />
      ストレージ種別がFTPの場合に表示します。
      </td>
    </tr>
    <tr>
      <th>フォルダ</th><th><img src="images/screen_edit_1_input_folder.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      他のアプリに共有するフォルダのパスを設定します。初期値は未入力です。<br />
      接続先のルートからの相対パスになります。未入力の場合はルートになります。
      </td>
    </tr>
    <tr>
      <th>フォルダ選択ボタン</th><th><img src="images/screen_edit_1_input_folder_button.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、<a href="FolderScreen.md">フォルダ選択画面</a>に遷移します。選択結果の内容に基づき、フォルダの内容を更新します。<br />
      他のアプリに共有するフォルダのパスを設定します。<br />
      接続先のルートからの相対パスになります。
      </td>
    </tr>
    <tr>
      <th>安全なデータ転送</th><th><img src="images/screen_edit_1_input_safe.png" height="48" /></th>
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
      <th>読込み専用</th><th><img src="images/screen_edit_1_input_readonly.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ストレージを読込み専用とします。書き込みが発生した場合はエラーとなります。ストレージに対して書込みを許可したくない場合に利用します。
      </td>
    </tr>
    <tr>
      <th>保存時に拡張子を付与</th><th><img src="images/screen_edit_1_input_extension.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      タップすると、ON/OFFを切り替えます。初期値はOFFです。<br />
      ファイル保存時に、データ種別に応じた拡張子を付与します。同一の拡張子を持つ場合や、種別の判定に失敗した場合は付与しません。ファイル保存時に拡張子が付与されないアプリに対して利用します。
      </td>
    </tr>
    <tr>
      <th>ストレージURI</th><th><img src="images/screen_edit_1_info_storage_uri.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      現在の設定値から作成された、アクセス先となるストレージURIを表示します。他のアプリからは、URL以下のデータにアクセス可能となります。
      </td>
    </tr>
    <tr>
      <th>共有URI</th><th><img src="images/screen_edit_1_info_shared_uri.png" height="48" /></th>
    </tr>
    <tr>
      <td colspan="2">
      現在の設定値から作成された、他のアプリに共有するDocumentProviderのルートURI (content://...) を表示します。他のアプリがこのURIにアクセスすると、ストレージURIにマッピングされます。<br />
      一度接続情報が作成された後は変更されません。
      </td>
    </tr>
  </tbody>
</table>



<!-- 
### 編集画面

編集画面は、共有フォルダ接続情報の登録、編集を行います。

<img src="https://raw.githubusercontent.com/wiki/wa2c/cifs-documents-provider/locale/ja/images/screen_edit_1.png" width="20%" />

**画面詳細**

* 識別名
  * 接続情報を識別するための名前を入力します。
  * 未入力の場合、ホストがされます。
  * 接続の可否とは無関係です。
* ドメイン
  * 接続先のドメインを入力します。
  * ドメイン情報を利用しない場合は未入力とします。
* ホスト
  * 接続先のホストを入力します。
  * IPアドレスまたはホスト名を入力します。
    (ネットワーク内でDNSが運用されていない場合、通常はIPアドレスになるかと思います)
* ユーザ名
  * 接続先のユーザ名を入力します。
  * 匿名の場合は入力不要です。
  * 匿名にチェックが入っていると入力できません。
* パスワード
  * 接続先のパスワードを入力します。
  * 匿名の場合は入力不要です。
  * 匿名にチェックが入ってると入力できません。
* 匿名
  * 接続先が匿名接続の場合はチェックを入れます。
* フォルダ
  * 接続先のフォルダパスを入力します。
* フォルダ選択ボタン
  * 接続先のフォルダをピッカーから選択します。
  * 接続情報が入力されていないとエラーとなります。
  * 接続情報と異なるフォルダを選択するとエラーとなります。
* 保存時に拡張子を付与
  * ファイル保存時に、ファイル種別に基づいて自動的に拡張子を付与します。
  * 付与する拡張子が現在の拡張子と一致する場合は何もしません。
  * 手動保存時に自動で拡張子を付与したい場合や、自動でファイル名が決定されるアプリで拡張子が付与されない場合に利用します。
* SMB URI
  * 入力内容に基づいて作成される接続先URIを表示します。このURIが本アプリから共有フォルダに接続する際に利用されます。
* 共有URI
  * 入力内容に基づいて作成される共有URIを表示します。このURIが他のアプリから利用されます。
* 接続確認ボタン
  * 入力内容に基づき、接続確認を行います。接続の成功/失敗をメッセージで通知します。
  * フォルダが入力されている場合は、フォルダにアクセスできることを確認します。
* 保存ボタン
  * 入力内容を保存して、メイン画面に戻ります。
  * ホストが入力されていない場合は保存に失敗します。
* 削除ボタン
  * 確認ダイアログを表示します。OKボタンを押すと接続情報を削除します。
* 戻るボタン
  * メイン画面に戻ります。
  * 編集中の場合、確認ダイアログを表示します。OKボタンを押すと入力中の内容を破棄してメイン画面に戻ります。

## 共通操作

### 共有フォルダ接続情報の登録手順

共有フォルダ接続情報の登録手順を次に示します。

1. メイン画面で追加ボタンを押して、編集画面を開きます。
2. 編集画面で接続先の共有フォルダ情報を入力します。ホストは必須となり、それ以外に必要なパラメータを入力してください。
3. 編集画面で保存ボタンを押します。

以上で、共有フォルダの接続情報が登録されます。メイン画面に接続情報が追加されていることを確認します。

### 共有フォルダ接続情報の変更手順

共有フォルダ接続情報の編集手順を次に示します。

1. メイン画面で編集したい接続情報の項目を押して、編集画面を開きます。
2. 編集画面で必要な項目を編集します。
3. 編集画面で保存ボタンを押します。

以上で、共有フォルダの接続情報が変更されます。

### 共有フォルダ接続情報の削除手順

共有フォルダ接続情報の削除手順を次に示します。

1. メイン画面で削除したい接続情報の項目を押して、編集画面を開きます。
2. 編集画面で削除ボタンを押し、確認ダイアログを開きます。
3. 確認ダイアログでOKボタンを押します。

以上で、共有フォルダの接続情報が削除されます。メイン画面から接続情報が削除されていることを確認します。

## 機能

CIFS Documents Providerは大きく次の2つの機能を持っています。

* 外部アプリからの共有フォルダ利用
  本アプリを通じて、外部アプリから共有フォルダにアクセスします。
  ファイルの読込み、書込み、フォルダのアクセスをサポートします。
* 共有フォルダ内のファイル共有
  本アプリを使って、共有フォルダに保存されたファイルを外部のアプリに共有します。

**[注意]**
* これらの機能を利用するためには、共有フォルダ接続情報が最低1件登録されている必要があります。

### 外部アプリからの共有フォルダ利用手順

外部アプリからの共有フォルダ利用手順は次のようになります。

1. 外部アプリから、Storage Access Frameworkのファイルピッカーを開きます。
2. メニューのプロバイダから「CIFS Documents Provider」を選択します。
3. 目的のファイル・フォルダを選択します。

この操作により、外部アプリから該当のファイル・フォルダにアクセスすることができるようになります。

<img src="https://raw.githubusercontent.com/wiki/wa2c/cifs-documents-provider/locale/ja/images/screen_provider_1.png" width="20%" />

### 共有フォルダ内のファイル共有手順

共有フォルダ内のファイル共有手順は次のようになります。

1. メイン画面で共有ボタンを押し、ファイルピッカーを開きます。
2. 登録済みの共有フォルダ内から目的のファイルを選択します。(複数選択可)
3. 共有先アプリの選択画面が表示されるので、目的のアプリを選択します。

この操作により、目的のアプリに選択したファイルを共有できます。

**[注意]**
* 登録済みの共有フォルダ以外からファイルを選択しても無効となります。 -->

<!-- Original text

1. Launch the app.
2. Push add button.
3. Input the connection information for the target server andshared folder, and save it.
4. Launch the picker from an app that uses SAF, and select CIFS Documents Provider.
5. Select a file or directory in the shared folder.
6. After that, the external app can access the selected file or directory.


1. アプリを起動します。
2. 追加ボタンを押します。
3. 対象のサーバーおよび共有フォルダの接続情報を入力し、保存します。
4. SAFを利用する外部アプリからピッカーを起動し、CIFS Documents Providerを選択します。
5. 共有フォルダのファイルまたはディレクトリを選択します。
6. 以上の操作で、外部アプリから選択したファイルを選択したファイルにアクセス。

-->
