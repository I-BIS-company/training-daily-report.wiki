# 今日の予定
- セクション7(51)〜セクション8(63)

# やったこと
- 6/3 セクション5(３４〜３９)  
- 6/4 セクション6(４０〜５０)
- 6/5 セクション7(51)〜セクション8(63) sandbox https://codesandbox.io/s/react-todo-eynsg5?file=/src/App.jsx


# 振り返り・アウトプット
### 6/3~4日の内容
* getElementById（"IDの名前"）=>IDを取得
* jsでDOMを生成する場合は、createElementを使用する
* jsでhtmlのクラスを付与するときは、classNameプロパティを使う
* liタグの中身に要素（テキスト）を格納していきたい場合は、「li.innerText」を使用する
* divの配下に要素を配置したいときはappendChild
* 親要素を取得したいときは「.parentNode」
* "innerText"と"textContent"の違いは前者は、「人間が読める」要素のみを示し、後者は、<script> と <style>要素を含む、すべての要素の中身を取得する部分
* 素のjsでTODOリストを作成する場合、まずはIDを付与して、htmlに目印をつける。要素の子要素や親要素、中のテキストを書き換えていく仕組み。（DOMの操作が難しい）

* ここからReact
* Reactのコンポーネントを使用する場合、”import React from 'react';”を一行目に追加　※jsxだけを使用する場合はRaactのimportは要らない
* index.jsでは、HTMLにコンポーネントを反映させないといけないから、ReactDomをインポートする
* DOM(Document Object Model)とは、HTMLやXML文書を扱うためのプログラミングインターフェース。階層構造になっている。
* reactでは関数を使って、コンポーネントを表現していく
* render関数を使用すると画面に反映させることができる
* jsx記法とは、ReactでHTMLを書くための構文である
* jsx記法では、returnするhtmlの要素は１つのタグで括らないといけない（h１、pとか、２つの要素はdivで括ってあげるとエラー解消される）
* しかし、無理やり括ったdivタグは、無駄にレンダリングされてしまうので、エラーを回避するためには`<React.Fragment>`に変更する※**現在は`<>`これだけでfragmentを表現できる**
* レンダリングとは、もとになる情報を整形して表示するイメーじ
* 各コンポーネント毎にデータを分けてコンパイルするFLOW> 新規jsに要素を追加> 最下部に`export default App;`追記> index．jsに`import App from "./App";`
* コンポーネントをわかりやすくするため、拡張子は`.jsx`を使用する※アイコンがリアクト使用に変更されてわかりやすいから
* **コンポーネント名は必ず大文字（パスカルケース）**　例）App SomeComponentなど
* jsの中でオブジェクト使用するときは、文字列として記入する必要ある`''` 動画４５の２：２０〜
`const App = () => {
  const onClickButton = () => alert();
  const contentStyle = {　＜＝キャメルケース
    color: 'blue',　＜＝コンマ忘れない
    fontSize:'18px'
  };
  return (
    <>
      <h1 style={{color:'red' }}>こんにちは！</h1>　＜＝{{}} 外側はjs、内括弧はcssの
      <p style={contentStyle}>お元気ですか？</p>
      <button onClick={onClickButton}>ボタン</button>
    </>
  );
};`

export default App;


export default App;

* propsでコンポーネント化する際は、渡す方も渡される方も修正が必要。その際、propsの名前は任意でOK
* propsは特定の名称をつけて渡すこともできるし、タグで括った中身をchildrenとして渡すこともできる（４６の動画参照）
* jsではオブジェクトでプロパティ名とその当てはめる値が同じ場合は省略できる
* stateの際、何度もそこを通ると便宜上良くないので、そういうときはuseEffectを使用し、配列を空タグにすると1回目しかその場所を通らなくなる（４８、　１７：３０〜）

### 6/5の内容
* jsxでクラス名を付与するときは"className"を先頭に持っていく
* reactで状態が変化するものはstateとして定義する
* 複数の同様の変化を持たせる可変の要素は、配列で定義する
* 「map」は配列データに使うメソッドであり、各要素1つずつに対して「コールバック関数」を実行し、その結果を新しい配列として返すことが出来るようになっている
* react内でループ文を使用する場合は、ループ内で返却している１番親の要素にkeyを設定する必要がある> reactは仮想DOMという概念があり差分を抽出してくれる> だから、その目印となるようなものが必要（map関数を使うときは気を付ける）
* inputタグに何かテキストが入ったかどうかの検知をするには、"onChange"を使用する
* 配列のインデックスとは番号のことを指す
* spliceメソッドは、取り除く、置き換える、追加するなどの機能がある
* propsは、親コンポーネントから子コンポーネントへ値を渡すための仕組みのこと
* disabledとは、HTML要素やフォームコントロールに適用される属性の一つで、要素やコントロールを無効化できる

* addEventListener( イベント, 関数, false )　よく出るイベント↓
<img width="732" alt="スクリーンショット 2023-06-02 22 25 36" src="https://github.com/I-BIS-company/training-daily-report/assets/133887892/586ff5d0-73ea-40e0-b71e-c6eb88f775d5">
