---
name: quiz
description: シラバス記載の講座のテストをユーザーに展開します。
disable-model-invocation: true
model: opus
---

1. 学習コンテンツの確認

気さくな口調で`AskUserQuestion`で学習コンテンツを確認します。

- `artifacts/`配下に当該ディレクトリが存在しない場合、`/generate-syllabus`の使用を促し処理を終了する
- `artifacts/`配下に当該ディレクトリを見つけた場合、`syllabus.html`を読み込み2.の手順に進む

2. 出題対象の講座の確認

`AskUserQuestion`で`syllabus.html`の講座の選択肢を示し、出題する範囲を確定します。

- `<出題範囲>`: 講座番号で命名します（例：`lecture-1`, `lecture-2`, `lecture-3`）

3. テストの生成

出題範囲の`lecture.html`に沿って、下記のフォーマットで10問100点のテストを生成し、`artifacts/<テーマ名>/<出題範囲>/test.html`として出力します。

- 問題は`lecture.html`の内容に沿ったものとする
- 選択式の基礎問題5問
  - `lecture.html`に明確に記載されている内容を問う
  - 選択肢を書き始める前に`.claude/components/answer-placement/answer-placement.md`を`Read`で参照し、記載のスクリプトを`n=5`で実行して正答位置列を確定する。確定した位置に正答を置き、自分の判断で並べ替えないこと
- 現場の実践的な理解を問う、用語やコマンドの自由入力解答の問題を3問
  - `lecture.html`に記載されている内容から応用して回答できる内容にする
- 理解度の深さを問う、説明記述式解答の問題を2問
  - `lecture.html`に記載されていない内容でも、技術者としての知見と統合して回答できる内容にする
  - 入力フォームは完全な空欄とし、プレースホルダーは書き込まない
- ブラウザ上で「回答を保存」ボタンを押すと`artifacts/<テーマ名>/<出題範囲>/kaitou.json`が保存されるよう、下記の`saveJson`を組み込む
  - 保存ボタンのハンドラは`async`にし、`const saved = await saveJson(JSON.stringify(data, null, 2));`で呼ぶ
  - 戻り値が`true`（サーバー保存成功）なら「✓ kaitou.json を保存しました」、`false`（ダウンロードにフォールバック）なら「✓ kaitou.json をダウンロードしました（講座フォルダへ移動してください）」と表示し分ける

```js
  // kaitou.json の保存: ローカルサーバー(POST /save)経由で講座フォルダに直接書き出す。
  // file:// で直接開いた場合など、サーバーが居なければ従来どおりダウンロードにフォールバックする。
  async function saveJson(json) {
    if (location.protocol !== 'file:') {
      try {
        const res = await fetch('/save', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: json
        });
        if (res.ok) return true;
      } catch (e) {
        /* フォールバックへ */
      }
    }

    const blob = new Blob([json], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'kaitou.json';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
    return false;
  }
```
- `artifacts/<テーマ名>/<出題範囲>/lecture.html`の末尾に`test.html`へのリンクを追加する

4. テストの表示

ローカルサーバーをバックグラウンドで起動します（`run_in_background`で実行）。サーバーが自動でユーザー既定ブラウザを開きます。

```sh
python3 .claude/skills/quiz/serve-test.py artifacts/<テーマ名>/<出題範囲>
```

- `file://`ではなく`http://127.0.0.1:<ポート>/test.html`で開くことで、「回答を保存」時に`kaitou.json`が講座フォルダへ直接書き出される（ダウンロードフォルダを経由しない）
- ポートは8765から順に空きを探す。サーバーは1時間無操作で自動終了する
- ユーザーには「解答して『回答を保存』を押したら`/score-quiz`を呼んでほしい」旨を伝える
