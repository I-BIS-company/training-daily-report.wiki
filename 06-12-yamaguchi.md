# 今日の予定
セクション４

# やったこと
セクション４（32まで）

# 振り返り・アウトプット
* firebaseのデータベースを認証するためには`const db = getFirestore(app);`で定義し、インポート`import { getFirestore } from "firebase/firestore/lite"`する
* firebaseの認証：
* google認証：`const provider = new GoogleAuthProvider();`で定義し、`import { GoogleAuthProvider, getAuth } from "firebase/auth"`でインポート
* Sliceとはstateをどのように更新するかを定義しているreducerと、stateを更新する新しい値actionの機能がセットになったオブジェクト
* initialState: { user: null },を設定することでnullを初期値として設定することで、アプリケーションの初期状態ではuserの値は存在しないことを示す。後でユーザーがログインするなどのアクションが発生した場合に、その値を更新して利用することができるようにする。
* `initialState: initialState,`のようにプロパティと変数名が同じ場合省略可能　=> initialState,でok