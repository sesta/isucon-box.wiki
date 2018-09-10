## 1. このリポジトリをclone
渡されたユーザのhomeに設定ファイルやアプリケーションのコードがあるはずなのでそこに移動してからやる
```
cd ~
git clone git@github.com:sesta/hogehoge.git
```

## 2. 移動したhome以下のファイルをgit管理に含める
`.git` ファイルなどをまとめて移動させてしまう
```
cp -r isucon/. ./
```

## 3. `.gitignore` をいい感じに修正
基本的にもともとあったものは全てgit管理するが、

明らかにログファイルだったり無駄な差分がめちゃくちゃ出そうなのがあったらignoreしておく

## 4. config系のバージョンを保存
```
config/ ディレクトリにnginx.conf, my.cnf, sys.confなどを移す
cp -R /etc/nginx myetc/config/
mysql --help | grep cnf
一覧が出るのでcp
sysctl.confもcp
Makefileを修正
```

## 5. `Makefile` を更新
configファイルをいろいろ置いてるはずなので、それに合わせる