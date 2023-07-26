## 今日の予定：
- ログ画面にDBデータを記入する
- 川上さんのレビュー

## やったこと：
- 川上さんのレビュー
- ログ画面にDBデータを記入する


## 何が終わっていないか・時間の見積もり
- ログ画面にDBデータを記入する


## 今日の問題点
- 川上さんが作成してくれたコードを理解できていなかったため、またコードの重複が発生した


## 振り返り・アウトプット：
- 自分が死なれければならないタスクから逆算して、作業を始められるようにしていきたい

## 質問
- userのログイン情報をグローバルで管理する場合、Contextを使用して管理すれば良いですか？
それとも、再度コンポーネントに下記コードを記入して、その場で管理すれば良いですか？
```    if (auth.currentUser) {
      const { uid } = auth.currentUser;
      const userDocRef = doc(collection(db, "users"), uid);
      const docSnapshot = await getDoc(userDocRef);
      console.log(docSnapshot.exists());
      const isRegistered = docSnapshot.exists();```
