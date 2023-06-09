# 今日の予定
- モダンjavascriptの基礎から始める挫折しないためのreact入門
セクション12
- [Dicroedクローン開発]
セクション２まで

# やったこと
- セクション12 64~79

codesandbox/URL
* セクション１１ https://codesandbox.io/s/hopeful-leavitt-fzhej5?file=/src/index.tsx
* セクション１２　https://codesandbox.io/s/magical-pond-spntgx?file=/public/index.html

# 振り返り・アウトプット
- `props: Pick<TodoType, "userId" | "title" | "completed">`> Pickを使用すると、型から要素を抽出した形で取得する
- `props: Omit<TodoType, "id" >` Omitとすると、要らないデータのみを記述することでデータ取得ができる
- コンポーネントを型で定義する場合は、FCという関数コンポーネントを使用する
- オプショナルチェーン (optional chaining)を使用することで、要素の値が空白でもその前の要素でリターンしてくれるようになる（58 ５：００〜）
- ライブラリを型定義するには基本的に、＠typesから始まるものをインストールして型を使う必要があるが、もともと型定義がされているライブラリもある
- 例）axios 見分け方は、公式のGitHubを参照し、ルート部分の`index.d.ts`<="**.d**"があれば型定義が付いている
- ts拡張子の部分では、オブジェクトの型宣言をしている
- VFCとすることで型を宣言し、簡潔に記述できる上、タイポのチェックもしてくれる
- データ取得の際、ローディング中の画面を作成するときは６１の動画参照する
- ReactNodeはタグで囲った要素を受け取る型の宣言
- `<Stack spacing={6} py={4} px={10}>` を使用すると、box内の要素を等間隔に配置できる便利なプロパティ
