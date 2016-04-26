# ローカル環境構築

## はじめに

テーマ制作における環境構築は、

1. WordPress のローカル環境構築
2. フロントエンドのローカル環境構築

の順に行ってください。

### 注意事項

環境構築の作業は、ターミナルの使用を前提として進めています。

## 必要なもの

- Virtual Box: v5.0.x
- Vagrant: v1.8.x
- Node.js: v5.8.0 でテスト済み
- npm: v3.8.1 でテスト済み

## 1. WordPress のローカル環境構築
### 1-1. 下準備

#### Virtual Box と Vagrant がない場合
Virtual Box と Vagrant がない方はインストールしてください。

1. Vitual Box をダウンロードしてインストール(※): [Download Virtual Box](https://www.virtualbox.org/wiki/Downloads)
  - `VirtualBox 5.0.16 for OS X hosts` の `amd64` をクリック
1. Vagrant をダウンロード　してインストール(※): [DOWNLOAD VAGRANT](https://www.vagrantup.com/downloads.html)
  - MAC OS X の `Universal (32 and 64-bit)` をクリック

(※)それぞれインストーラの指示通りにやれば問題ありません。

#### Virtual Box と Vagrant がある場合

Vagrant のバージョンを確認します。

※ 今回の制作で使う vccw のバージョンは v2.19.0 です。その際 Vagrant のバージョンは v1.8.x でないと動きません。

```
$ vagrant -v
```

出力結果の例

```
Vagrant 1.8.1
```

##### 出力結果が `>= 1.8` (1.8以上)

[次に進んで](https://github.com/wct2016/wct2016/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89#virtual-box-%E3%81%A8-vagrant-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%8C%E5%AE%8C%E4%BA%86%E3%81%97%E3%81%9F%E3%82%89)ください。

##### 出力結果が 1.8以下

1. Vagrant の[ダウンロードページ](https://www.vagrantup.com/downloads.html) から新しいバージョンをダウンロードしてください。既存の Vagrant は新しいバージョンのインストール時に置き換わるため自動で破棄されます。
1. 作業していたターミナルのタブを一旦閉じて、再度タブを開いて `vagrant -v` してバージョンが新しくなっていることを確認します。

##### もし古いまま vagrant up したら

Vagrant のバージョンが古いまま vccw を起動させて `vagrant up` すると下記のようなメッセージが出ます。

```
This Vagrant environment has specified that it requires the Vagrant
version to satisfy the following version requirements:

  >= 1.8

You are running Vagrant 1.6.3, which does not satisfy
these requirements. Please change your Vagrant version or update
the Vagrantfile to allow this Vagrant version. However, be warned
that if the Vagrantfile has specified another version, it probably has
good reason to do so, and changing that may cause the environment to
not function properly.
```

#### Virtual Box と Vagrant のインストールが完了したら

Vagrant の [vagrant hostupdater](https://github.com/cogitatio/vagrant-hostsupdater) というプラグインをインストールします。

```
$ vagrant plugin install vagrant-hostsupdater
```

### 1-2. vccw をクローンする

[vccw の GitHub](https://github.com/vccw-team/vccw) にアクセスして、vccw をクローンします。

```
$ git clone git@github.com:vccw-team/vccw.git wct2016
```

### 1-3. site.yml を編集

```
$ cd wct2016;
  cp provision/default.yml site.yml
```

1. `provision/default.yml` を `site.yml` という名前にしてコピーして編集してください。
1. WordPress の設定等を統一したいので、[Wiki の site.yml](https://github.com/wct2016/wct2016/wiki/site.yml) の内容をコピペしてください。


### 1-4. vccw の起動

```
$ vagrant up // 移動した wct2016 のディレクトリ上で vccw を起動する
```

1. 途中でパスワードの入力を求められるので、Mac にログインするときのパスワードを入力します。
1. パスワードの文字は非表示なので、入力したらそのまま `Enter` キーを押してください。

```
Password:
```

※ 初回の `vagrant up` は10~15分ほどかかりますが、2回目以降はすぐに vccw が起動します。

vagrant up が完了したら、ブラウザで `http://wct2016.dev` にアクセスしてサイトが表示されたら成功です。
ログイン情報などは **[[WordPress]]** を参照してください。


### 1-4. テーマを git clone する

WordPress の `themes/` ディレクトリに移動して、リポジトリをクローンします。

```
$ cd www/wordpress/wp-content/themes/; git clone git@github.com:wct2016/wct2016.git wct2016
```

### 1-5. テーマとプラグインを有効化する

1. `src/plugins/` ディレクトリにあるすべてのプラグインを、WordPress の `wp-content/plugins/` にコピーします。
1. WordPress にログインして、プラグインを全て有効化してください。
1. 初期状態では twentysixteen のままなので、[ 外観 ] -> [ テーマ ] から、wct2016 のテーマを有効化します。

## 2. フロントエンドのローカル環境構築

### 2-1. 下準備

Node.js と npm があるかどうか確認します。ターミナルで以下のコマンドを入力してください。

```
$ node -v
$ npm -v
```

出力結果の例

```
<username>-no-MacBook-Pro:wct2016 <username>$ node -v
v5.8.0
<username>-no-MacBook-Pro:wct2016 <username>$ npm -v
3.8.1
```
バージョン情報が出れば OK です。

`command not found` と言われたら、Node.js と npm が入っていないということなので、[Homebrew](http://brew.sh/index_ja.html) などでインストールしてください。

Homebrew でインストールする場合は、

```
$ brew install node
```

とコマンドを入力します。

### 2-2. 必要なものをインストール

1. `$ pwd` のコマンドで、自分が今どこのディレクトリ上にいるのか確認します。
  - `/path/to/wordcamp-base-v2/` にいれば OK です。
  - `wordcamp-base-v2` 上にいなければ、`$ cd` を使って `wordcamp-base-v2` まで移動してください。
1. 必要な node_modules をインストールします。

```
$ npm install
```

### 2-3. gulp の実行

#### 注意事項

**このとき、vccw が立ち上がった状態にしておいてください。**
vccw の起動状態を確認するには、`$ vagrant global-status` で確認できます。

npm install が終わったら、同じディレクトリ上で gulp を実行するコマンドを打ちます。

```
$ npm run gulp
```

WordPress が表示されれば成功です。

## 参考
- [Vagrant の Box の Guest Additions を最新化する方法](http://weblabo.oscasierra.net/vagrant-vbguest-plugin-1/)