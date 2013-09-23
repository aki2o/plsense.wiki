plsenseの全般的な動作設定について


## 設定項目

以下の設定項目があります。

* `cachedir` ... ソースコードの解析結果を保存するディレクトリパス
* `maxtasks` ... 同時実行するタスクの最大数
* `port1`/`port2`/`port3` ... サーバプロセスが待ち受けるポート番号
* `logfile` ... ログ出力先ファイル
* `loglevel` ... ログ出力レベル

※ `cachedir`は絶対パスです。  
※ `cachedir`に保存する情報は継続して利用可能なので、/tmpなどの一時領域でない方が良いです。  
※ 頻繁にI/Oが発生するので、`cachedir`に指定するパスは高速なデバイスの方が良いです。  
※ `cachedir`に必要な容量、`maxtasks`の指定数に関しては、[[消費リソース|Resource-@ja]]を参照して下さい。  
※ plsenseはサーバ/クライアントモデルで動作し、サーバプロセスが3つ実行されます。  
※ ログファイルが未指定の場合、ログ出力しません。  
※ ログ出力にはLog::Handlerを使っています。
指定できるログレベル名については、[Log::Handler](http://search.cpan.org/~bloonix/Log-Handler-0.79/lib/Log/Handler.pm)のヘルプを参照して下さい。  


## 設定方法

上記の設定項目は、以下の方法で設定することができます。

* コマンドライン引数
* 設定ファイル

※ コマンドライン引数は設定ファイルより優先されます。  

### コマンドライン引数

以下に指定例を載せます。

```
$ plsense --cachedir=~/.plsense.d
```

※ 引数解析にはGetopt::Longを使っています。
指定方法について、詳しくは[Getopt::Long](http://search.cpan.org/~jv/Getopt-Long-2.41/lib/Getopt/Long.pm)のヘルプを参照して下さい。  

### 設定ファイル

ユーザのホームディレクトリに`.plsense`というファイルを配置し、以下のように記述して下さい。

```
$ cat ~/.plsense
cachedir=/home/user1/.plsense.d
logfile=/tmp/plsense.log
loglevel=info
maxtasks=20
port1=33333
port2=33334
port3=33335
$ 
```

※ 事前に作成しなくても、plsenseコマンド実行時に作成できます。  

