## Python3をダウンロードする

まず、何はなくともPythonのVer.3系列をダウンロードします。

[Pythonの公式ページのダウンロードページ](https://www.python.org/downloads/release/python-352/)から
"Windows x86-64 web-based installer"をダウンロードして実行します。

PATHを通して全ユーザーで実行出来るようにするには管理者権限が必要なので注意してください。

## pipでvirtualenvをインストールする

pipはNode.jsで言うnpmのようなパッケージ管理システムです。

このpipはデフォルトだとシステム全体にパッケージをインストールします。
そうせずにリポジトリ内にパッケージをインストールするためにはvirtualenvというパッケージが必要になります。

まず、pip自体を更新します。(管理者権限で)以下のコマンドを実行してください。

    C:\>python -m pip install --upgrade pip

次にvirtualenvをインストールします。(管理者権限で)以下のコマンドを実行してください。

    c:\>pip install virtualenv

これでvirtualenvがインストールされます。