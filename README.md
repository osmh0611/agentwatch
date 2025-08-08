# エージェントウォッチ（β）スターター

このフォルダは、匿名口コミを集めて簡易集計を表示する**超軽量プロトタイプ**です。  
ホスティングは GitHub Pages / Netlify などの静的ホスティングでOK。

## 構成
- `index.html` … トップ
- `form.html` … 口コミ投稿フォーム（GASエンドポイントにPOST）
- `rankings.html` … 集計表示（`data/sample.json` を読み込み）
- `script.js` / `style.css`
- `data/sample.json` … デモデータ
- `privacy.html` … 簡易ポリシー

## 使い方（最短）
1. このZIPを展開して GitHub リポジトリへプッシュ
2. GitHub Pages を有効化（または Netlify にドラッグ&ドロップ）
3. まずは `rankings.html` が動く（デモデータ）。
4. 投稿を受け付けるには下の「Google スプレッドシート連携」を設定し、`form.html` の `GAS_ENDPOINT_URL` を差し替え。

---

## Google スプレッドシート連携（GAS）

**目的**：`form.html` からのJSONを Google スプレッドシートへ書き込む。

### 1. スプレッドシート準備
- シート名：`posts`
- ヘッダ行 A1〜：`timestamp, company, agent, stage, result, wait_days, school_tier, grad_year, pros, cons, email`

### 2. Apps Script を作成
スプレッドシートから「拡張機能」→「Apps Script」。以下を貼り付け：

```javascript
function doPost(e) {
  try {
    const ss = SpreadsheetApp.getActive();
    const sheet = ss.getSheetByName('posts');
    const data = JSON.parse(e.postData.contents);
    const row = [
      new Date(),
      data.company || "",
      data.agent || "",
      data.stage || "",
      data.result || "",
      data.wait_days || "",
      data.school_tier || "",
      data.grad_year || "",
      data.pros || "",
      data.cons || "",
      data.email || ""
    ];
    sheet.appendRow(row);
    return ContentService.createTextOutput(JSON.stringify({ok:true}))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ok:false, error:String(err)}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e){
  // データをJSONで返す（公開集計用）
  const ss = SpreadsheetApp.getActive();
  const sheet = ss.getSheetByName('posts');
  const values = sheet.getDataRange().getValues();
  const headers = values.shift();
  const rows = values.map(r => {
    const o = {};
    headers.forEach((h, i) => o[h] = r[i]);
    return o;
  });
  return ContentService
    .createTextOutput(JSON.stringify(rows))
    .setMimeType(ContentService.MimeType.JSON);
}
```

### 3. デプロイ
- 「デプロイ」→「新しいデプロイ」→「種類を選択」→「ウェブアプリ」
- アクセス権：**全員**（匿名投稿を受けるため）
- 発行後に表示される URL をコピー → `form.html` の `GAS_ENDPOINT_URL` に貼り付け。

### 4. 公開JSONを `rankings.html` に反映（任意）
- 上記の `doGet` URL を `data/sample.json` の代わりに使うなら、`rankings.html` で `script.js` を少し変更して、API URL を読みにいくようにする。

#### 例（簡易差し替え）
`script.js` の先頭を：
```javascript
// const data = await loadJSON("data/sample.json");
const data = await loadJSON("https://script.google.com/macros/s/XXXXX/exec"); // doGet のURL
```
に置換。

> 注意：公開JSONにはメール等の個人情報を含めない運用にするか、GAS側でフィールドを除外してください。

---

## データ項目の説明
- company：企業名（文字列）
- agent：エージェント名（文字列）
- stage：選考段階（書類/一次面接/二次面接/最終面接/内定後）
- result：通過/不通過/保留
- wait_days：連絡までの日数（数値）
- school_tier：学歴レンジ（任意）
- grad_year：卒年（任意、数値）
- pros, cons：自由記述（任意）
- email：任意。公開しない。

---

## 法務・モデレーションの注意
- 誹謗中傷・個人特定情報の投稿禁止を明記（`privacy.html` に追記）
- 通過率などは**投稿件数が一定以上のときのみ**表示（サンプルは簡略化）
- 企業名表記は正式名称推奨（揺れ対策は後で正規化）

---

## ロードマップ（次）
- reCAPTCHA等のボット対策
- 学歴レンジの自己申告バリデーション
- データの重複・異常値検出
- 企業・エージェント詳細ページ
- CSVエクスポート / 週次レポート生成
```

