### 公式ドキュメント
* [Laravel](https://readouble.com/laravel/)  
* [Livewire](https://laravel-livewire.com/)  
* [Tailwind CSS](https://tailwindui.com/)  
* [Blade Icons](https://blade-ui-kit.com/blade-icons?search=edit)
* [WireUI](https://livewire-wireui.com/)
### Dockerでの環境構築
* [Laravel sailで環境構築する](https://readouble.com/laravel/10.x/ja/installation.html)  
* [sail環境へのphpMyAdminの追加方法](https://chigusa-web.com/blog/laravel-sail-phpmyadmin/)
* [Docker・Laravel8・PHP8・Nginx・MySQLを用いて開発環境を爆速で構築する](https://maasaablog.com/development/backend/php/laravel/758/)  
### Composer・npmとは  
* どちらもパッケージ管理ツール。C#のNuGetと同じ役割  
Composer→phpのライブラリバージョン管理ツール  
npm→node.jsのライブラリバージョン管理ツール
* 参考  
https://note.com/jipai1121/n/n21adb129a3ba
### 各種ライブラリの設定方法
* Laravel Debugbarのインストール  
`composer require barryvdh/laravel-debugbar`
* Jetstreamのインストール  
`composer require laravel/jetstream`  
`php artisan jetstream:install livewire`  
`npm install && npm run dev`  
`php artisan migrate`
* flatpickrの設定
`npm i flatpickr --save`  
/resources/jsにflatpickr.jsを追加  
flatpickr.jsの内容は  
`import flatpickr from "flatpickr";`  
`import { Japanese } from "flatpickr/dist/l10n/ja.js";`  
`flatpickr(".default_date", {locale: Japanese});`  
vite.config.jsを変更  
`input: [`  
`    'resources/js/flatpickr.js',`  
`    'resources/css/app.css',`  
`    'resources/js/app.js',`  
`],`  
resources/views/layouts/app.blade.phpを変更  
`@vite(['resources/css/app.css', 'resources/js/app.js', 'resources/js/flatpickr.js'])`
### フォルダ構成
```
app/
├─ Actions/
├─ Console/
├─ Consts/
├─ Domain/
│ ├─ Orders/
│ │  ├─ CollectionObjects/
│ │  ├─ Enums/
│ │  ├─ Entities/
│ │  ├─ ValueObjects/
│ │  └─ ...
│ ├─ Users/
│ │  └─ ...
│ └─ Products/
│     └─ ...
├─ Exceptions/
├─ Helpers/
├─ Http/
├─ Models/
├─ Providers/
├─ Shared/
│ ├─ Domain/
│ └─ UseCases/
├─ UseCases/
│ ├─ Orders/
│ ├─ Users/
│ ├─ Products/
│ └─ ...
└─ View/
```
### リポジトリをクローンした後の環境構築方法（sail環境）
1. \\\\wsl.localhost\Ubuntu\home\userにリポジトリ用のフォルダを作成（\Ubuntu、\user部分は環境により違う可能性があります）
1. 作成したフォルダにリポジトリをクローン
1. リポジトリフォルダの`.env.example`ファイルコピーして`.env`ファイルを作成する
1. `.env`ファイルのDB_PASSWORDに任意のパスワードを設定する
1. dockerDesktopを起動する。実行されているコンテナは停止する。
1. [Windowsターミナル](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701?hl=ja-jp&gl=jp&icid=TopNavWindowsApps)を起動し、WSL2 Linuxオペレーティングシステムの新しいターミナルセッションを開始します。
1. リポジトリのフォルダに移動し以下のコマンドを実行する  
```
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php81-composer:latest \
    composer install --ignore-platform-reqs
./vendor/bin/sail up -d
alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'
sail npm install
sail npm run build
sail artisan key:generat
sail artisan migrate:fresh --seed
```
* 参考  
https://qiita.com/kai_kou/items/bfea0281689b3d376812  
https://readouble.com/laravel/10.x/ja/sail.html
### リポジトリをクローンした後の環境構築方法（Windowsフォルダ環境）
1. クローンしたフォルダ直下とプロジェクトフォルダにある.env.exampleコピーして.envを作成する
1. `.env`ファイルのDB_PASSWORDに任意のパスワードを設定する
1. PowerSellを起動しクローンしたフォルダに移動
1. `docker-compose up -d`でdockerのコンテナを作成
1. DockerDesktopにてappコンテナのターミナルを開きプロジェクトフォルダに移動
1. `composer install` を実行
1. `php artisan key:generate` ( .env 内で APP_KEY が自動的に生成される)
1. `php artisan migrate:fresh --seed` (DBのマイグレート)
1. `npm install`を実行
1. `npm run build`を実行してjsとcssファイルを作成  
* 参考  
https://qiita.com/chimayu/items/321245f51d785811dbc7
### sailコマンドにについて
* phpコマンドはphp部分をsailに変えて実行  
* composer・npmコマンドは頭にsailを付けて実行
* 永続的にsailコマンドをalias設定をする方法  
WindowsターミナルでUbuntuを開く  
`vim ~/.bashrc`コマンドを実行  
一番したの行に移動し、insertボタンを押す  
`alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'`を書き込む  
Escボタンを押した後に`:wq`を入力してEnterを押す
### エラーの対応
* `could not be opened in append mode: failed to open stream: Permission denied`のエラーが出たとき  
→パーミッションの設定の変更のためプロジェクトのフォルダに移動後`chmod -R 777 storage`を実行する  
* sailコマンドで作成したファイルがvscodeとかから保存できない（書き込み禁止といわれる）  
→WSLを動かしているUserのID(UID)と、コンテナ内のsailユーザーのUIDが一致しないのが問題。  
sailで作成されたファイル・ディレクトリは所有者がsailのUIDとなるが、WSLからはログインしているuserのUIDで操作しようとする。  
応急処置ではあるが、sailのUidを変更することで対応可能。  
1. WLSでUIDを確認 `id user`
1. docker desktopあたりから、laravelのコンテナにログイン
1. `usermod -u 1000 sail`でuidを変更（1000は確認したUIDを入力）
1. すでに作られたファイル、ディレクトリのオーナーを変更 `chmod -R 1000:1000 /var/www/html`  
dockerの停止→再起動は問題ないが、buildし直したりするとまた設定が必要になりそうです。
### 基本構文
* `->` C#の`.`の意味
* `=>`連想配列のキーと値の結び付け（連想配列はC#だとDictionary）  
  `=>`の右がKey、左側がValue
* `::` Staticプロパティ・メソッドの呼び出しまたは、親クラスのプロパティ・メソッドの呼び出し
* `::class`ネームスペースを含んだクラス名を取得する  
* `Illuminate`は`vender/laravel/framework/src/Illuminate`
* 画面上に変数の中身を表示する方法`dd(変数)`
### コマンド
* js・cssの更新コマンド  
`npm run build`
* キャッシュのクリア  
`composer dump-autoload`  
`php artisan clear-compiled`  
`php artisan optimize`  
`php artisan cache:clear`  
`php artisan config:clear`
* 表側(public)から見れるようにリンク  
`php artisan storage:link`
* マイグレーション実行コマンド  
`php artisan migrate`  
https://qiita.com/mikakane/items/6ed937b4904be0f0a5cf
* ルート一覧の表示  
`php artisan route:list`
* コントローラー作成コマンド  
`php artisan make:controller コントローラー名`
* モデル作成コマンド  
`php artisan make:model モデル名 -m`
* モデル作成コマンド（マイグレーション・シーダー・ファクトリ）  
`php artisan make:model モデル名 -mfs`
* シード作成コマンド（データの挿入）  
`php artisan make:Seed シード名`
* Livewireコンポーネントの作成コマンド  
`php artisan make:livewire コンポーネント名`
* テスト作成コマンド  
`php artisan make:test テストクラス名`
* テスト実行コマンド  
`php artisan test`
* livewireのpaginateの表示をカスタマイズする方法  
    `php artisan livewire:publish --pagination`  
    https://livewire.laravel.com/docs/pagination#using-cursor-pagination
### TCPDF
* TCPDFとFPDFのインストール  
`composer require tecnickcom/tcpdf`  
`composer require setasign/fpdi`
* 最初の参考サイト  
https://tech.ilovex.co.jp/tech-blog/article-7-tcpdf-fpdi-laravel-pdf
* storageに保存したもののパス  
http://taustation.com/laravel-acauiring-url-of-files-under-storage-directory/
* サンプルPDFを読み込む形でも、サンプルなしでも作成可能  
* 基本的な作りは、PDF出力ボタンをクリックし、PDFを生成。storageに保存をして、dispatchBrowserEventによりjsを呼び出す形  
* Textによる文字の埋め込み、Cellによる文字の埋め込みが可能  
`$pdf->Text(15,25, htmlspecialchars( '半角/200' ) );`  
`$pdf->SetXY(20,20);`  
`$pdf->Cell(20, 10, 'あいうえお', '1', '1', 'L', false, '', '');`
* 画像ファイルの埋め込み  
`$pdf->Image(storage_path('app').'/public/images/LINE_App.png', 100, 30, 50);`
### VScode拡張機能
* Laravel Extension Pack (発行者がWinnie Linのもの)
* PHP Intelephense  
拡張機能の設定でUndefined Class Constants～Undefined Propertiesのチェックを外しておくと必要だけど警告がでてしまうというのがなくなる
* Tailwind CSS IntelliSense  
* Remote Development
* Dracula Theme
* Material Icon Theme
* Highlight Matching Tag  
* PHP DocBlocker
### デザインサンプル
* [tailblocks](https://tailblocks.cc/)  
* [erakiui](https://merakiui.com/)
* [Preline UI](https://preline.co/)
* [Tailwind Awesome](https://www.tailwindawesome.com/)
* [Windmill](https://windmillui.com/dashboard-html)
### UbuntuにLaravelの環境を構築する
* [ubuntu 22.04環境にnginx + php-fpmでLaravelアプリケーションを構築](https://qiita.com/honeytrap15/items/c614b49c2702b82efa9c)
* nginxのコマンド  
終了　`sudo nginx -s stop`  
起動　`sudo service nginx start`  
設定ファイルの編集　`sudo vim /etc/nginx/sites-available/default`
* [php-fpmの再起動方法をご紹介！](https://qumeru.com/magazine/471)
* [WSL 2 上で Node.js を設定する](https://learn.microsoft.com/ja-jp/windows/dev-environment/javascript/nodejs-on-wsl)
* [Ubuntu22.04 MySQL8.0.30をインストールする](https://qiita.com/lustm5/items/18dcea509e190a62e83a)
* [Ubuntu 22.04 LTSにMySQLをインストールする方法](https://arkgame.com/2022/05/04/post-307738/)
* [Laravelのmigrateでcould not find driverが出た時の対処法](https://qiita.com/takao-takass/items/6c3cdd4a1ef6acaa8e9a)
### IISにLaravelの環境を構築する
* [IIS で PHP アプリケーションが動作するようになるまで](https://ottan.jp/posts/2018/05/windows-server-iis-php-laravel/)
* [PHP7.4 - openssl のエラーでハマった件](https://qiita.com/medialogo/items/5c22e51056ba84598105)
### その他
* [fakerチートシート(fakerはダミーデータの作成クラス）](https://qiita.com/tosite0345/items/1d47961947a6770053af)  
* Viewの日本語化  
langフォルダの直下にja.jsonファイルを作成して変換する文字を設定する  
https://github.com/askdkc/breezejp/blob/main/stubs/lang/ja.json
* Viewの日本語化 別パターン  
config/app.phpの設定  
　'timezone' => 'Asia/Tokyo',  
　'locale' => 'ja',  
ver8  
`composer require laravel-lang/lang:~8.0`  
`cp ./vendor/laravel-lang/lang/json/ja.json ./lang/`  
`cp -r ./vendor/laravel-lang/lang/src/ja ./lang/`  
ver10  
`php artisan lang:publish`  
`composer require laravel-lang/lang:~10.0`  
`cp ./vendor/laravel-lang/lang/locales/ja/ja.json ./lang/`  
`cp -r vendor/laravel-lang/lang/locales/ja ./lang`
* docker環境で`npm run dev`を使用できるようにする  
https://biz.addisteria.com/10laravel-sail/  
vite.config.jsにserver部分を追加する  
```
    plugins: [
        ...
    ],
    server: {
        hmr: {
            host: 'localhost',
        },
    },
```  
### 参考リポジトリ
* https://github.com/HDInnovations/UNIT3D-Community-Edition
### 学習資料（動画は有料のもの）
* レベル1  
[PHPからLaravelまで サーバーサイドをとことんやってみよう【初心者から脱初心者へ】【わかりやすさ最重視】（動画）](https://www.udemy.com/course/phpbeginnertolaravel/)  
[独習PHP 第4版（書籍）](https://www.amazon.co.jp/%E7%8B%AC%E7%BF%92PHP-%E7%AC%AC4%E7%89%88-%E5%B1%B1%E7%94%B0-%E7%A5%A5%E5%AF%9B/dp/4798168491)  
* レベル2  
[【しっかり身につける】PHP基礎の学習後に見てほしいLaravel入門(Laravel10対応)（動画）](https://www.udemy.com/course/laravel9/)  
[Laravelの教科書 バージョン10対応（書籍）](https://www.amazon.co.jp/Laravel%E3%81%AE%E6%95%99%E7%A7%91%E6%9B%B8-%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B310%E5%AF%BE%E5%BF%9C-%E5%8A%A0%E8%97%A4-%E3%81%98%E3%82%85%E3%82%93%E3%81%93/dp/480261408X)  
[PHPフレームワークLaravel入門 第2版（書籍）](https://www.amazon.co.jp/PHP-E3-83-95-E3-83-AC-E3-83-BC-E3-83-A0-E3-83-AF-E3-83-BC-E3-82-AFLaravel-E5-85-A5-E9-96-80-E7-AC/dp/4798060992/ref=dp_ob_title_bk)  
[Laravel + Livewire で CRUD を実装してみる 〜 よりシンプルを求めて 〜（Webサイト）](https://blog.capilano-fw.com/?p=9844)  
[Laravel8で掲示板を作成する（Webサイト）](https://aburasoba.org/laravel8-livewire-1/)
* レベル3  
[【Laravel】マルチログイン機能を構築し本格的なECサイトをつくってみよう【Breeze/tailwindcss】（動画）](https://www.udemy.com/course/laravel-multi-ec/)  
[【Laravel】イベント予約システムをつくってみよう【Jetstream x Livewire】【TALLスタック】（動画）](https://www.udemy.com/course/laravel-livewire-event-calendar/)  
[PHPフレームワーク Laravel実践開発（書籍）](https://www.amazon.co.jp/PHP%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AF%E3%83%BC%E3%82%AF-Laravel%E5%AE%9F%E8%B7%B5%E9%96%8B%E7%99%BA-%E6%8E%8C%E7%94%B0-%E6%B4%A5%E8%80%B6%E4%B9%83/dp/4798059072/ref=pd_bxgy_img_sccl_1/356-7415471-3236309?pd_rd_w=0kulK&content-id=amzn1.sym.bc57a5ab-9f02-4944-8c5c-9e1696e0d32c&pf_rd_p=bc57a5ab-9f02-4944-8c5c-9e1696e0d32c&pf_rd_r=J748TPWJJFPAJ1VAQ6KG&pd_rd_wg=8R8IQ&pd_rd_r=cb1b8c61-f321-4253-ac7e-f2f966f74dcd&pd_rd_i=4798059072&psc=1)  
[プロフェッショナルWebプログラミング Laravel（書籍）](https://www.amazon.co.jp/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A7%E3%83%83%E3%82%B7%E3%83%A7%E3%83%8A%E3%83%ABWeb%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0-Laravel%E3%80%88%E6%9C%80%E6%96%B0Laravel-9%E5%AF%BE%E5%BF%9C%E3%80%89-%E4%B9%85%E4%BF%9D%E7%94%B0-%E8%B3%A2%E4%BA%8C%E6%9C%97/dp/4295202835/ref=d_pd_vtp_sccl_2_2/356-7415471-3236309?pd_rd_w=K3Oaj&content-id=amzn1.sym.cbb45385-7b99-44b7-a528-bff5ddaa153d&pf_rd_p=cbb45385-7b99-44b7-a528-bff5ddaa153d&pf_rd_r=DEAS07HCEHZ0RA27AFQH&pd_rd_wg=ZLMeQ&pd_rd_r=5c1e484e-35a9-489f-b139-2c343558c9b0&pd_rd_i=4295202835&psc=1)  
* レベル4  
[Laravel で Fat Controller をリファクタリングしよう(有料Webサイト)](https://www.techpit.jp/courses/176)  
[PHPフレームワーク Laravel Webアプリケーション開発 バージョン8.x対応（書籍）](https://www.amazon.co.jp/PHP%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AF%E3%83%BC%E3%82%AF-Laravel-Web%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E9%96%8B%E7%99%BA-%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B38-x%E5%AF%BE%E5%BF%9C-%E7%AB%B9%E6%BE%A4/dp/4802613008/ref=pd_bxgy_img_sccl_2/356-7415471-3236309?pd_rd_w=dG6sx&content-id=amzn1.sym.bc57a5ab-9f02-4944-8c5c-9e1696e0d32c&pf_rd_p=bc57a5ab-9f02-4944-8c5c-9e1696e0d32c&pf_rd_r=5V9KDCM4JTA9FSWJKWJ1&pd_rd_wg=d1Dxb&pd_rd_r=ecbf5ecd-be22-4074-aace-1f00ee9e3f28&pd_rd_i=4802613008&psc=1)
### 整理前
* **Qiita**  
[Laravelでネストが深いバリデーションエラーメッセージを返す](https://qiita.com/kiyc/items/84068240bd3eb55ee3b5)  
[Laravel8 livewire ロールでログイン後のリダイレクト先を変更](https://qiita.com/yyy752/items/60511e1ef799f9943ee7)  
[ご主人様、小難しいDDDやクリーンアーキテクチャはお忘れになって、”削除しやすい設計”から始められてはいかが？](https://qiita.com/mejileben/items/48473a572ec07cbaf65f)  
[初心者プログラマーのための変数/関数/メソッドの英語命名規則](https://qiita.com/YutaManaka/items/62dda256bb7ba6c08399)  
[【PHP／Laravel】配列と連想配列の概念と値の取り出し方の基本理解](https://qiita.com/rh8_mp1/items/f0201a2d75c467707ad9)  
[LaravelでClass定数を使う](https://qiita.com/Kakky08/items/0df13ad80fbb2ee29314)  
[DDD初心者でも仲良くなりたい ～値オブジェクト編～](https://qiita.com/tatsuya_1995/items/5a4a664e907e7385ea56)  
[Laravelのマイグレーション、シーダー、ファクトリー、フェイカーってどれが何なの？実際どうやって使うの？](https://qiita.com/AA_RU/items/de804b7e879a10e6f8b9)  
[Laravel脱入門のための学習ロードマップ！](https://qiita.com/uyudane/items/7ed57f3c162cfa9bbc46)  
[Laravel9 おすすめ機能](https://qiita.com/yuuta-hoshi/items/7f4d8d818bdc6543d4ab)  
[Laravel9 の app ディレクトリ構成はこれに決まりだ！](https://qiita.com/tomyf/items/4743aab2777177a78638)  
[Laravel Fortify メールアドレス以外でログインする](https://qiita.com/yusuke1209kitamura/items/a9b9ebfa299f907eba55)  
[Laravel Jetstreamのビュー・ルート・機能のカスタマイズ方法](https://qiita.com/HAYASHI-Masayuki/items/c964a32b67900ef72eb0)  
[laravel Blade内でuse宣言する方法](https://qiita.com/miriwo/items/48c1930f8af01bf8cd47)  
[Laravelでのデバッグ方法4パターンまとめ](https://qiita.com/rarrrrsQ/items/34f3867bbcb17604e136)  
[Laravelのクエリビルダでwhen()を使うときの書き方](https://qiita.com/michieru/items/58404aecf80e4e226181)  
[EloquentModelを使ってエンティティを取得しているメソッドのユニットテストの書き方](https://qiita.com/ogoshikazuki/items/448b1ac5b400ae33420b)  
[Laravel の Collection を使おう](https://qiita.com/mikakane/items/76ae73990bf1ece9e7ae)  
[座標を使ってPDFを出力するTCPDFの使い方](https://qiita.com/haruna-nagayoshi/items/85c172cf7c0a68e0c092)  
[Laravelの本番環境への設定切り替えメモ](https://qiita.com/ky-jp16/items/1e5043644f4498cb0a24)  
[Laravelのキャッシュを削除する](https://qiita.com/ryokurosu/items/1d5084215b9050bd91c6)  
* **Zenn**  
[nshiroさんの記事一覧](https://zenn.dev/nshiro)  
　[Laravel Livewire の public プロパティの注意点（その2）](https://zenn.dev/nshiro/articles/123391f83f3ee6)  
　[Laravel Enum 機能を試す](https://zenn.dev/nshiro/articles/dd82ab12afbc3d)  
　[Laravel 配列のバリデーションで、ちょっと留意しておきたい点](https://zenn.dev/nshiro/articles/18ce5ce0b44c78)
[5年間 Laravel を使って辿り着いた，全然頑張らない「なんちゃってクリーンアーキテクチャ」という落としどころ](https://zenn.dev/mpyw/articles/ce7d09eb6d8117)  
[Laravelで定数を使うときにConfigを使う腰抜けはもう死んだ](https://zenn.dev/aoi_avant/articles/19ca83d8ae67d7)  
[Laravel使いの情報源まとめ](https://zenn.dev/imah/articles/31c28f306487e2e5d141)  
[Laravel-enumを使おう！](https://zenn.dev/naoki_oshiumi/articles/4741c1c8ee1d44)  
[Laravelでリポジトリを実装してみた+ちょっとした考察](https://zenn.dev/tosa/articles/cb7635a0ee206a)  
[【Laravel6】Gate機能を使って権限機能を簡単に実装する](https://zenn.dev/shimotaroo/articles/1b952b1316b305)  
[手洗いさんの記事一覧](https://zenn.dev/sgrs38)  
　[【Laravel × livewire × FullCalendar】動的なスケジュールアプリを作ろう。Part1【予定表示〜作成編】](https://zenn.dev/sgrs38/articles/868826479a5fb1)  
　[【livewire × FullCalendar】動的なスケジュールアプリを作ろう。Part2【ドラッグ&ドロップで予定移動】](https://zenn.dev/sgrs38/articles/bebe4efab876fd)  
[Laravelの管理画面ライブラリVoyagerを使ってみた](https://zenn.dev/page32burn/articles/a14eaed4e8b55a)  
[Laravel(+Livewire)でEnumを使う](https://zenn.dev/noe489/articles/0733ca340807c1)  
[【Tailwind和訳】SIZING/Max-Height](https://zenn.dev/unreact/articles/tailwindcss-sizing-max-height-jp)  
[Laravel Mockery への勘違いと便利とおもったキッカケ](https://zenn.dev/hashi8084/articles/16a8cf0b851035)  
[laravel8￤unitテストでprivateのメソッドもテストする](https://zenn.dev/fuwakani/articles/bd569ccbb401e5)  
[【PHPDoc】PHPのarray型/Collection型をもっとわかりやすく！](https://zenn.dev/manalink_dev/articles/phpdoc-array)  
[Laravel 開発を快適にする PHP Doc (vscode での検証)](https://zenn.dev/ad5/articles/8133b2a2a4ea99)  
* **その他**  
[[Laravel8.12.3] jetstreamでログイン項目をEmailからnameに変更する手順](http://hpscript.com/blog/laravel8-12-3-jetstream%E3%81%A7%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E9%A0%85%E7%9B%AE%E3%82%92email%E3%81%8B%E3%82%89name%E3%81%AB%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86/)  
[PHP 8.1 から使える Enumで、選択肢〜バリデーションまで実装してみる](https://blog.capilano-fw.com/?p=9829)  
[PHP 8.1に実装されたEnum(列挙型)とEloquentの組み合わせを試してみた](https://nextat.co.jp/staff/archives/276)  
[【Tailwind CSS】@applyでスタイルをまとめてみる](https://devlog.neton.co.jp/develop/css/tailwind-apply/)  
[【Laravel】Eloquentで動的にWhere句などのクエリを指定する方法！](https://akizora.tech/laravel-eloquent-dynamic-query-4843)  
[【Laravel】クエリビルダでif文使うように条件付け足すwhen関数【696日目】](https://www.nyamucoro.com/entry/2019/09/09/224900)  
[Eloquentで上位10件を取得する](https://laravel.hatenablog.com/entry/2013/10/28/020348)  
[【Laravel】EloquentでLIKE検索をする方法！](【Laravel】EloquentでLIKE検索をする方法！)  
[[laravel]UseCaseを使ってみた。](https://codelikes.com/laravel-usecase/)  
[【Laravel】コントローラーから役割を分割する](https://cloudsmith.co.jp/blog/backend/laravel/2022/03/2052565.html)  
[Laravelでバッチ(コマンド)処理を作成する方法のまとめ](https://codelikes.com/laravel-batch-command/)  
[【Laravel】 エラーハンドラを使用してログや表示をカスタマイズ](https://progtext.net/programming/laravel-error-handling/)  
[改めて整理するアプリケーション設計の基本](https://logmi.jp/tech/articles/328341)  
[Laravelでトランザクションを張る2つの方法！](https://codelikes.com/laravel-use-transactions/)  
[Dependency injection](https://github.com/livewire/livewire/issues/380)  
[LaravelとPHPUnitでDB操作クラスのユニットテストを行う](https://www.ritolab.com/posts/168)  
[【開発現場でよく見る】laravelのおすすめcollection9選](https://tackblog.net/collection/)  
[PHP : TCPDF の Cell で一覧表を印字するサンプル](http://webmagic.winofsql.jp/sh_web100614162543.htm)  
[TCPDF で昔ながらのオーソドックスな印字処理](https://logicalerror.seesaa.net/article/399299609.html)  
[【PHP】PDFテンプレートの穴埋めを少しでも楽にする](https://cpoint-lab.co.jp/article/202003/14287/)  
[【PHP入門】nullと空文字を判定する3つの方法まとめと注意点](https://smallit.co.jp/blog/a2117/)  
[Laravel + livewireで誕生日から年齢を自動計算するサンプル](https://blog.capilano-fw.com/?p=4466)  
[Laravel 6 で今データベース接続がどうなっているか簡単に確認する方法](https://oki2a24.com/2020/03/03/check-laravel-6-db-connection-easily/)  
[型を使いこなすためのPHPDocの書き方](https://tech-blog.rakus.co.jp/entry/20210326/php)  
