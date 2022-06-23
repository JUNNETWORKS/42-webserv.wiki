## CGIスクリプトの出力をどのようにクライアントにHTTPレスポンスとして返すか

CGIスクリプトの出力に `Content-Length` ヘッダーが含まれていた場合はそのヘッダーをそのままHTTPレスポンスのヘッダーに搭載して返す｡
Content-Length に基づき受信するバイト数を制限するのはクライアント側の仕事であり､サーバーはすべてのボディをHTTPレスポンスとして送り続ける(Apacheの仕様)｡

`Content-Length` ヘッダーが無い時は chunked 通信にして､ CGIレスポンスボディをHTTPレスポンスボディとして返す｡ すべてのCGIスクリプトの出力が読み取り終わったら 0 (チャンク通信の終わり) を返す｡

## 文字コードについて

### HTTPリクエスト

URIのエンコーディング｡つまり､HTTPリクエストのパスに使われる文字セットは UTF-8｡ それ以外は必要ない｡

Content-Type の charset はクライアント側でどの文字コードを使い表示するかを定めるものであって､サーバー側でどうにかするものではない認識｡

### CGI

CGIとのやりとりではASCIIコードを使う必要があるが､これは UTF-8 でパーセントエンコードすれば要件を満たせる｡

`PATH_TRANSLATED` に関してはパーセントデコードする必要がある｡ ただし､これもURIの仕様で UTF-8 で来ることがわかっているので､文字コードについては UTF-8 でのパーセントデコードのみ考えれば良い｡

コマンドライン引数はパーセントデコードする必要がある｡ [4.4. The Script Command Line](https://tex2e.github.io/rfc-translater/html/rfc3875.html#:~:text=After%20parsing%2C%20each%20search%2Dword%20is%20URL%2Ddecoded%2C%20optionally%20encoded%20in%20a%20system%2Ddefined%20manner%20and%20then%20added%20to%20the%20command%20line%20argument%20list.)

[RFC3875 CGI/1.1](https://tex2e.github.io/rfc-translater/html/rfc3875.html) より [RFC3986 URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986#section-2.5) のほうが新しい｡ つまり､CGI/1.1 の仕様を決定した時点ではまだURIがUTF-8でパーセントエンコードされる仕様はなかったのかもしれない｡

サーバーからはCGIスクリプトが何の文字コードで処理するかはわからない｡それを考えると､URIの仕様に基づきUTF-8でデコード､エンコードされたものを渡すのが正解な気がする｡ 

ただし､CGIスクリプトに向けてクライアント側が送信したボディに関しては `Content-Type` の `charset` にて文字コードが定められているため､CGI側はそれに基づき処理を行う｡

### 結論

UTF-8 のパーセントエンコーディングのエンコード､デコードを作ればおk｡

サーバーはリクエストの Content-Type の charset を見ない｡

サーバーはCGIレスポンスの Content-Type の charset を見なくて良い｡