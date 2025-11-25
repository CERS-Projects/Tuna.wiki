# Inquiry API 仕様書

## 基本情報

| 項目 | 内容 |
|------|------|
| ベースURL | `/api/inquiry` |
| データ形式 | JSON |

---

## 1. 問い合わせ追加

### **POST** `/api/inquiry/insert`

### Request Body

| キー | 型 | 制約 | 説明 |
|------|------|------|------|
| subject | string | 必須 / 100文字以内 | 件名 |
| content | string | 必須 / 300文字以内 | 問い合わせ内容 |
| mailaddress | string | 必須 / 254文字以内 | メールアドレス |
| inquiry_status | number | 必須 / `0, 1, 2` のみ | 問い合わせ状態 |

### Response (例)

```json
{
  "message": "Inserted successfully",
  "inquiry_id": 123
}
2. 問い合わせ全件取得
GET /api/inquiry/findAll
Request Params
なし

Response (例)
json
コードをコピーする
[
  {
    "_id": "64ad71f1cd2c10fa25e5b112",
    "subject": "example",
    "content": "sample text",
    "mailaddress": "test@example.com",
    "inquiry_status": 0
  }
]
3. 問い合わせID取得
GET /api/inquiry/findById
Request Params
キー	型	説明
_id	string	MongoDB ObjectId

Response (例)
json
コードをコピーする
{
  "_id": "64ad71f1cd2c10fa25e5b112",
  "subject": "example",
  "content": "sample text",
  "mailaddress": "test@example.com",
  "inquiry_status": 1
}
4. 問い合わせ削除
DELETE /api/inquiry/delete
Request Body
キー	型	説明
_id	string	MongoDB ObjectId

Response (例)
json
コードをコピーする
{
  "message": "Deleted successfully"
}
5. 問い合わせ対応状態更新
PATCH /api/inquiry/updateStatus
Request Body
キー	型	制約	説明
_id	string	必須	MongoDB ObjectId
inquiry_status	number	必須 / 0, 1, 2 のみ	問い合わせ状態

Response (例)
json
コードをコピーする
{
  "message": "Status updated successfully"
}