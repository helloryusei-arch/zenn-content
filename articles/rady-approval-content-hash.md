---
title: "承認した内容だけを投稿する：内容のハッシュで承認をしばる"
emoji: "🛠"
type: "tech"
topics: ["typescript", "nodejs", "sqlite", "claudecode"]
published: true
---
:::message
個人開発中のアプリ「RADY STUDIO」（Claude Code で開発）で、「人が承認した内容だけを投稿する」をどう作ったかのメモです。コードは実際のものから、説明に関係ない行を省いています。
:::

## 決めたルール

このアプリは、開発記録から SNS や技術記事の原稿を作ります。ただし、**承認ボタンと投稿ボタンは人が押す**と決めました。

承認したあとに原稿が書き換わったら、どうなるでしょうか。「承認済み」の印だけ残っていると、承認していない文章が投稿されてしまいます。これを防ぐ仕組みを作りました。

## 1. 承認は「内容のハッシュ」にひもづける

投稿先・タイトル・本文・タグ・リンク・公開範囲・予約日時をつなげて、SHA-256 のハッシュを作ります。

```ts
export function contentHash(c: Content) {
  const norm = (v: string[] | string) => (Array.isArray(v) ? JSON.stringify(v) : v);
  return crypto
    .createHash("sha256")
    .update([c.platform, c.title, c.body, norm(c.parts), norm(c.tags), c.link_url ?? "", c.visibility, c.scheduled_at ?? "", c.slug ?? ""].join("\u0000"))
    .digest("hex");
}
```

承認するときは、このハッシュを一緒に保存します。区切りに `\u0000` を使っているのは、「タイトルの最後」と「本文の最初」の境目がずれて、別の内容が同じ文字列になるのを防ぐためです。

## 2. 承認後に書き換えたら、承認を取り消す

編集でハッシュが変わったら、承認を取り消して、予約中のジョブも止めます。

```ts
const hash = hashOf(next);
if (hash === c.content_hash) return c; // 何も変わっていない
const ap = activeApproval(db, id);
if (ap) {
  db.prepare("UPDATE ContentApprovals SET revoked_at=..., revoke_reason='内容・公開範囲・日時が変わったため' WHERE id=?").run(ap.id);
  db.prepare("UPDATE PublishingJobs SET status='CANCELLED' WHERE content_id=? AND status IN ('SCHEDULED','QUEUED')").run(id);
  status = "NEEDS_REVIEW";
}
```

## 3. 送る直前にも、もう一度くらべる

予約の時間が来たときにも、承認したときのハッシュと今のハッシュをくらべます。

```ts
if (!ap || ap.revoked_at || c.content_hash !== job.approved_hash) {
  finish(db, job, "CANCELLED", { error: "承認後に内容が変わったため、投稿しませんでした" });
  continue;
}
```

承認の取り消しがどこかで漏れていても、送る直前のこの確認で止まります。

## 確かめたこと

- 単体テスト 92 件・画面テスト 12 件がすべて成功
- テストでは実際の SNS には送らず、練習用の接続を使っています

## まとめ

「承認した」は、ボタンを押した事実ではなく、**どの内容を承認したか**として記録する。

これだけで、承認後の書き換えも、予約中の書き換えも、同じ考え方で止められるようになりました。
