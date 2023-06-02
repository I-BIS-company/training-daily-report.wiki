# 本文
## 今日の予定
- セクション4(21)〜セクション6(42)

目的<br>
javaScriptでどの様に書けば動くのかアウトプットする<br>
目標
- 素のJavaScriptのみでtodoアプリを制作する

## やったこと
- udemy Reactの基礎を学ぶ モダンJavaScriptの基礎から始める挫折しないためのReact入門 
- セクション4(21)〜セクション5（33）まで


# 振り返り・アウトプット
- セクション４の内容に関して、前提知識がないので１単語ごとに検索をかけたため、時間がかかった
- for文やsayhello関数など授業外の知識も得ることができた
- notionの使い方を理解したため、リファレンス帳を作成し、そこに気づいたことやまた見直したいことを記入していく習慣をつけていきたい
- 本日中にタスクを終了させる

- 分割代入=>定義した名前を簡潔に記入できる手法=>"const { name, age } = myProfile;"を書くことによって簡素化できる
例）`const myProfile = {　　　　name: "あいすけ",　　　　　　　　　　　　　　　　　　　
age: 28,<br>
};<br>
const message1 = 名前は${myProfile.name}です。年齢は${myProfile.age}歳です。;<br>
console.log(message1);`

const { name, age } = myProfile;
const message1 = `名前は${name}です。年齢は${age}歳です。`;
console.log(message1);

- sayHello関数=>命令を呼び出せる関数
- デフォルト値　例）（name = "ゲスト"）<=左記のように設定すると命令時に何も書かない時ゲストと表示される
- スプレッド構文
- 配列の展開 => 例）sumFunc(...attr1);const <...>これを使うとコンソール結果は「３」になる。解釈としては「〜を順番に処理する」　　sumFunc = (num1,num2) => console.log(num1+num2); 
- 参照の引き継ぎにも使用できる　「...」をつけると、arr2= [20,30]であれば、arr6を定義する際、[...arr2]を記入すれば結果が「20,30」となる。
- javascriptには「インクリメント」という値を１つ増加させる演算子がある　参考文献＝＞（https://www.sejuku.net/blog/22279）
- lengthとは、配列や文字列などのオブジェクトに存在するプロパティで、このプロパティは、オブジェクトの要素の数や文字列の文字数を表している
- for文は特定の回数や範囲の繰り返し処理や、リストやオブジェクトの要素を反復処理する際に便利な制御構造のこと
- そのfor文を簡潔に書くことができるのが、mapメソッド
- `const nameArr = ["田中","山田","あいすけ"];  
   for (let index = 0; index < nameArr.length; index++) {  
     console.log(nameArr[index]);  
   }`と
- nameArr.map((name)=> console.log(name));のコンソール結果は一緒になる
- filterとはある条件に対して一致するものだけを取り出す処理に使用できる
- ===は、厳密等価演算子という比較演算子で、データ型の比較と値の比較を厳密に行うため、予期しない結果を避けるために推奨される比較演算子である
- 例）%2 === 1は1が余るもの、つまり奇数の時だけという意味　　　　逆に％２　＝＝＝　０やと、偶数が出力される
- mapの中でindexの要素を何かしら使用したい場合は引数を２つ用意する　例）.map(name,index)
- mapメソッドは元の配列を変更せずに、各要素に対して同じ処理を適用して新しい配列を生成するメソッド
- 三項演算子は、条件式の結果が真（true）であれば、真の場合の値が返されます。条件式の結果が偽（false）であれば、偽の場合の値が返されます。
- ある条件　？　条件がtrueの時　：　条件がfalseの時　　　　const val1 = 1 > 0 ? 'trueです' : 'falseです'
- typeofはデータの型を判定してくれる
- "undefined": 未定義の値（undefined）
- "boolean": ブール値（trueまたはfalse）
- "number": 数値
- "string": 文字列
- "object": オブジェクトやnull（注意: typeof nullの結果も"object"となりますが、nullは実際にはオブジェクトではありません）
- "function": 関数
- || または
- ▷||は左側がfalseなら右側を返す 例）nullが使用されているとき（27の動画確認）
- && 〜かつ
