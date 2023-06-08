# 今日の予定
- セクション9〜セクション13(86)

# やったこと
- セクション９〜セクション１０（５６）まで

codesandbox:URL
- セクション７　https://codesandbox.io/s/elastic-joliot-6gizoj?file=/public/index.html
- セクション８　　https://codesandbox.io/s/festive-kirch-xgjp0e?file=/src/App.js
- セクション９　https://codesandbox.io/s/magical-morse-3fv9ph?file=/src/index.tsx
- セクション10 https://codesandbox.io/s/bold-zeh-qf3dz0?file=/package.json

# 振り返り・アウトプット
- Contextに関して、理解できていない部分が多いので再度学習し直す必要がある
- typescriptの型の理解に時間がかかった
- 変数や定数、引数など基本的単語の意味を再度理解することで学習理解が深まった

- 既存のコンポーネント（例.Link）を拡張して、cssを当てる場合、`style(Link)`と記述する
- Router.jsxを分ける理由は、APP.js内を整理し、見やすくするため
- useLocationでstateの現在のURLの情報を取得するために使用される
- 値を提供するために囲っていくものをプロバイダーという（３９、０：４５〜）
- jsは暗黙で型の変換をしてくれるため、計算をしたいのに”NaN”と出たときは文字列を疑う　例）数値に画面表記通り、カンマを入れたとき（48 ４：３０〜）
- 引数は渡す値のことを指す
- `const getTotalFee: (num: number) => number`はreturn numberという返却値が省略されている
- useState([]);を指定すると再読み込みされたときに何も表示されなくなる
- typescriptで型の名前を命名するときは、最初の文字は大文字で書くと良い　例）`type TodoType = {};`
- typescriptでは型の定義に則って、存在するデータを出してくれるのでタイポの可能性が低くなる
- propsは親から子への単方向のデータの受け渡しに使用され、stateはコンポーネント内でのデータの管理に使用される
- typeを指定してあげることで、エラーやバグが視覚的にわかるようになるのでpropsやstateで変化や状態の更新をかけるときは、typeを定義するのが良い
- ts拡張子は純粋なTypeScriptファイルでjsxの追加ができない
- tsx拡張子はJSXを含むファイルである