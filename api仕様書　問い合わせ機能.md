<html>
<body>
<!--StartFragment--><h1>API仕様書 - 問い合わせAPI</h1>
<h2>概要</h2>
<p>問い合わせ機能に関するAPIの仕様書です。</p>
<hr>
<h2>エンドポイント一覧</h2>
<h3>1. 問い合わせ追加</h3>
<p><strong>エンドポイント</strong></p>
<pre><code>POST /api/inquiry/insert
</code></pre>
<p><strong>リクエストボディ</strong></p>

パラメータ | 型 | 必須 | 制約 | 説明
-- | -- | -- | -- | --
subject | String | ○ | 100文字以内 | 問い合わせ件名
content | String | ○ | 300文字以内 | 問い合わせ内容
mailaddress | String | ○ | 254文字以内 | メールアドレス
inquiry_status | Number | ○ | 0, 1, 2のみ | 対応状態（0:未対応 / 1:対応中 / 2:対応済み）


<!--EndFragment-->
</body>
</html>