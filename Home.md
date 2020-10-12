nginxを対象に、ルーティングの設定やリバースプロキシの設定を学んでいく。

まず大前提として、我々がよく使うPHPは、GoやNode.jsのようにhttpdになることはできません。  
※ php -S はデバッグ用で、本番環境では非推奨

そのため、Apacheやnginxといったミドルウェアにその役割を託します。  
今回はnginxでPHPのアプリケーションを起動します。  

# ハンズオン

## アプリケーション

本ハンズオンに使うアプリケーションを準備してあります。  
下記を手元にダウンロードしてください。  

```
git clone https://github.com/juve534/nginx-lesson.git
```

手元に持ってきましたら、 `docker-compose` で立ち上げて、 `localhost:8088` にアクセスしてください。

```
docker-compose up -d
```

`http://localhost:8088` にアクセスして、下記画面が出れば準備OKです。
