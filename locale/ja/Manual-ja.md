# マニュアル

## 概要

CIFS Documents Providerの利用方法について説明します。

本アプリはSAF(Storage Access Framework)を介して、外部アプリにオンラインストレージへのアクセス機能を提供します。SAFには、ファイル読込み、ファイル書込み、フォルダアクセスの3種類のアクセス方法がありますが、いずれの方法でも利用することができます。

## 主な機能と操作手順

### ストレージの登録

まず最初に、外部アプリに公開するオンラインストレージの接続情報を、本アプリに登録する必要があります。<br />
ステージ接続情報を登録する手順を次に示します。

1. [メイン画面](MainScreen-ja)の追加ボタンを押して[編集画面](EditScreen-ja)を開きます。
2. [編集画面](EditScreen-ja)で、接続先のオンラインストレージ接続情報を入力します。接続チェックボタンを押して接続可能であることを確認し、保存ボタンを押します。
3. [メイン画面](MainScreen-ja)の一覧に、追加した接続情報が表示されている確認します。

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_main_1.png" width="200px" />


### 外部アプリからの利用

登録したオンラインストレージは、外部アプリからSAFのピッカーを通じて利用することができます。<br />
外部アプリから利用する手順を次に示します。

1. 外部アプリから、SAFピッカーを開きます。(図参照)
2. ピッカーのメニューから「CIFS Documents Provider」を選択します。
3. 登録したオンラインストレージが一覧に表示されるので、利用する対象を選択します。
4. 選択したストレージから、操作対象のファイル・フォルダを選択します。
    * ファイル読込みの場合は、対象のファイルを選択します。
    * ファイル書込みの場合は、保存先フォルダでファイル名を入力します。
    * フォルダアクセスの場合は、対象のフォルダを選択します。

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_provider_1.png" width="200px" />

### ファイル共有

オンラインストレージのファイルを、外部アプリに共有することができます。<br />
ファイルを共有する手順を次に示します。

1. [メイン画面](MainScreen-ja)の共有ボタンを押し、SAFピッカーを開きます。
2. ストレージから、対象のファイルを選択します。(複数選択可)
3. 共有先アプリの選択画面から、目的のアプリを選択します。

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_share_1.png" width="200px" />

### ファイル転送

アプリに共有されたファイルを、ストレージに転送(コピー)することができます。<br />
ファイルを転送する手順を次に示します。

1. 外部アプリよりファイルを共有します(複数可)。
2. 共有先アプリの選択画面から、CIFS Documents Providerを選択します。
3. SAFピッカーが表示されるので、転送先を選択します。
   * 単一ファイルを選択した場合は、ファイル書込みピッカーになります。
   * 複数ファイルを選択した場合は、フォルダ選択ピッカーになります。
4. 選択後、[ファイル転送画面](SendScreen-ja)が開き、ファイル転送を開始します。

<img src="https://github.com/wa2c/cifs-documents-provider/wiki/images/manual/screen_send_1.png" width="200px" />

## FAQ

<dl>
<dt>利用アプリからSAFのピッカーに表示されません。</dt>
<dd>ご利用のアプリが、利用可能なDocumentsProvidedrをローカルストレージに限定しています。<a href="SettingsScreen-ja">設定画面</a>で「ローカルストレージとして使う」を有効にすると、アクセスできるようになります。ただし、ご利用のアプリがローカルストレージ上の動作を想定しているため、正常に動作しない可能性があります。</dd>
<dt>長時間ファイルを利用していると、突然ファイルにアクセス出来なることがあります。</dt>
<dd>AndroidのシステムによってCIFS Documents Providerのアプリが強制終了されると、それに伴いDocumentsProviderも終了し、ファイルにアクセスできなくなります。<a href="SettingsScreen-ja">設定画面</a>で「ファイル利用時に通知を表示」を有効にすると、強制終了を防ぐことができます。</dd>
<dt>データの保存先に指定するとアプリがクラッシュします。</dt>
<dd>動的なストリームデータの保存先に指定すると、アプリがクラッシュします。原因を調査中です。</dd>
<dt>対応言語を追加・修正したい。</dt>
<dd><a href="https://docs.google.com/spreadsheets/d/1y71DyM31liwjcAUuPIk3CuIqxJD2l9Y2Q-YZ0I0XE_E/edit#gid=0">CIFS Docuemtns Provider Translation Seet</a>に、言語を追加してテキストを記述した上で、開発者まで連絡ください(テキストは全て埋めてください)。操作が分からない場合は、Excelシートなどを直接開発者に送付頂いても構いません。</dd>
</dl>