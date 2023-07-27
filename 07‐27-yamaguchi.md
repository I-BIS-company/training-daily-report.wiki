## 今日の予定：
- ログイン機能の改変とグローバル管理
- ログ画面の機能開発

## やったこと：
- ログイン機能の改変とグローバル管理


## 何が終わっていないか・時間の見積もり
- ログイン機能の改変とグローバル管理
- ログ画面の機能開発


## 今日の問題点
- contextの使い方や自作のログインコンポーネントのデータをどのように渡したり、受け取ったりすれば良いかわからず、それを調べるのに時間がかかった


## 振り返り・アウトプット：
- 昨日youtubeでreactを使用して、画像検索アプリを作成する動画を見ていて、propsの渡し方やonClickイベントの使い方などなるほどなと思うことが多々あったので
udemyの動画だけでなく、たまには視野を広げて新しいやり方をキャッチアップするもの勉強になることがわかった
https://youtu.be/-jx9PykKpYo

## 質問
- userのログイン情報をグローバルで管理する場合、Contextを使用して管理すれば良いですか？
それとも、再度コンポーネントに下記コードを記入して、その場で管理すれば良いですか？
```    if (auth.currentUser) {
      const { uid } = auth.currentUser;
      const userDocRef = doc(collection(db, "users"), uid);
      const docSnapshot = await getDoc(userDocRef);
      console.log(docSnapshot.exists());
```
- ログ画面->工数登録画面に画面遷移するときログイン情報がリセットされる
どのように管理すべきですか？