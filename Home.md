# SC210でLDAP  
## 詳細  
既に電話帳管理システムのデータベースがある。  
それを利用しつつ、共通の電話帳を有料のクラウド電話帳アプリを使わないで、何とか運用したい。  
ターゲットデバイスはiPhone。ユーザー数2000

## タップ・オン・コールを利用する方法  
html の  <a href="tel:2001">事務</a>  URLスキームを利用する方法  
iPhone は、標準の電話アプリが立ち上がってしまう。  
Android はアプリを選べる画面となるが、SC210はリストに上がらない。（ただし設定がすべてパスしていれば表示されるのかもしれない。）  
結論→使えない。

## 同期可能なアカウントを利用して標準電話帳とリンクさせる。  
iOS で同期可能なアカウントの種類は、iCloud , Exchange , Google なので、Googleアカウント一つ用意し、全デバイスに登録するという案もある。  
しかし、利用者が削除追加できてしまう。大規模ユーザーは問題がある。  
LDAPアカウントはローカル電話帳と同期しない。  

## LDAPを利用して標準電話帳とリンクさせる。
SC210 はiOS標準電話帳を呼びだせる。  
ほかのSIPクライアントアプリはデバイス内の電話帳データを利用するものの、標準電話帳アプリでなく独自リスト画面を持っている。そのため、電話帳アカウントを選択できない。  
iOS標準電話帳は、同期はしないもの設定済みならLDAP問い合わせを都度行える。  

## テストのためLDAPサーバーを立ち上げる。
* Docker で、LDAPサーバーを起動し、各種設定後、phpLDAPadminでテストデータを投入する。ファイヤウォール開放。  
[https://github.com/osixia/docker-openldap](https://github.com/osixia/docker-openldap)  
* iOS 電話帳アプリに、LDAPサーバーを登録する。  
動きは、以下を参照  

## LDAP を用いた電話帳の利用
### メリット
* 電話帳データDBが別にあるなら、LDAPと連携できる。データをコンバートして利用する。LDAPのバックエンドにMariaDBを利用できる。
### デメリット
* iOSの場合都度問い合わせになり初期で一覧表示されないのが最大のネック。よく使う番号は、ローカルの電話帳にユーザーが自分で登録してもらえればよいかもしれない。
* androidは、ローカル電話帳と同期できる。しかし、同期があやしいような気がする。

## 動き
![画面1](https://github.com/techosaki/dockeropenldap/blob/main/slide_1.JPG)
![画面2](https://github.com/techosaki/dockeropenldap/blob/main/slide_2.JPG)
![画面3](https://github.com/techosaki/dockeropenldap/blob/main/slide_3.JPG)

## Asterisk でSIPレジスト
sipが立たないと全く動かないSIPクライアントがあったため。  
[https://www.asterisk.org/](https://www.asterisk.org/)  
[https://www.voip-info.jp/index.php/Asterisk_18](https://www.voip-info.jp/index.php/Asterisk_18)  
Docker（on Windows WSL2） Ubuntu イメージ利用。マニュアル通り、展開・コンパイル・インストール。  
SIPレジストだけ可能にしてテスト。

