<html>
<body>
<!--StartFragment--><h2>概要</h2>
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


<!-- notionvc: 92786685-ad52-43e3-91fc-d41b1e51338f --><!--EndFragment-->
</body>
</html>

### 2. 問い合わせ全件取得

**エンドポイント**

```
GET /api/inquiry/findAll
```

**リクエストパラメータ**

なし

<html>
<body>
<!--StartFragment--><h3>3. 問い合わせID取得</h3>
<p><strong>エンドポイント</strong></p>
<pre><code>GET /api/inquiry/findById
</code></pre>
<p><strong>リクエストパラメータ</strong></p>

パラメータ | 型 | 必須 | 制約 | 説明
-- | -- | -- | -- | --
_id | String | ○ | MongoDBのObjectID形式 | 問い合わせID


<p><strong>備考</strong></p>
<p>使用するか未定</p>
<!-- notionvc: 31333804-50d5-4f03-9542-7cd137ce2fdb --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3>4. 問い合わせ削除</h3>
<p><strong>エンドポイント</strong></p>
<pre><code>DELETE /api/inquiry/delete
</code></pre>
<p><strong>リクエストボディ</strong></p>

パラメータ | 型 | 必須 | 制約 | 説明
-- | -- | -- | -- | --
_id | String | ○ | MongoDBのObjectID形式 | 問い合わせID


<!-- notionvc: 6e65b69c-3208-40b4-ab30-ab8fa69560e2 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3>5. 問い合わせの対応状態更新</h3>
<p><strong>エンドポイント</strong></p>
<pre><code>PUT /api/inquiry/updateStatus
</code></pre>
<p><strong>リクエストボディ</strong></p>

パラメータ | 型 | 必須 | 制約 | 説明
-- | -- | -- | -- | --
_id | String | ○ | MongoDBのObjectID形式 | 問い合わせID
inquiry_status | Number | ○ | 0, 1, 2のみ | 対応状態（0:未対応 / 1:対応中 / 2:対応済み）


<!-- notionvc: ef1d5952-ce35-41d9-9b31-6ce9b0818caf --><!--EndFragment-->
</body>
</html>

