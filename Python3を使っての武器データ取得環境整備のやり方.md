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

## virtualenvの仕組みと使い方

virtualenvを実行すると、パッケージをインストールするためのスクリプトとディレクトリ、そのディレクトリ内で全てを完結させるためのスクリプトが作られます。

試してみましょう。(管理者権限ではないコマンドラインで)次のように実行してみてください。

    c:\Users\user\Source\grbl_calc\scripts>virtualenv py_env

しばらく経つと`py_env`というディレクトリが出来ると思います。
こんどはこの中にパッケージをインストールするために檻の中に入ります。

    c:\Users\user\Source\grbl_calc\scripts>py_env\Scripts\activate.bat
    (py_env) C:\Users\user\Source\grbl_calc\scripts>

先頭に(py_env)と付いたのがわかると思います。
これはpy_envというディレクトリに作られた檻の中でPythonが実行されるということを示しています。

## 必要なパッケージをまとめてインストールする

今度はスクリプトを実行するのに必要なパッケージをまとめてインストールします。

npmとは違って、パッケージが記されているファイルを自分で指定してインストールします。

    (py_env) C:\Users\user\Source\grbl_calc\scripts>pip install -r requirements.txt
    (略)
    Successfully installed beautifulsoup4-4.5.1 requests-2.11.1 six-1.10.0 webencodings-0.5

とか表示されれば完了です。