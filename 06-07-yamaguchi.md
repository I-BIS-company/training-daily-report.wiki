# 今日の予定
- セクション5(24)〜セクション10まで

# やったこと
codesandbox/URL
- セクション５：https://codesandbox.io/s/inspiring-booth-qnrtn3?file=/src/Page404.jsx
- セクション６：https://codesandbox.io/s/elastic-joliot-6gizoj?file=/public/index.html

セクション５（２４）〜セクション６（３３）まで


# 振り返り・アウトプット
- react開発の流れが少しずつ理解できてきた
- コンポーネント化するということは、運用していく中で、相手が見やすく尚且つ効率的に制作していくために必須のスキルであると実感した

- ルーティングの設定やパスのマッチング、対応するコンポーネントの表示などを行う
- `key={}`は、Reactが要素を正しく追跡し、効率的に更新することができる
- urlパラメーターでパスを書くときは`/:（任意）`<=コロンを書くのを忘れない
- 画面遷移の際は、Linkコンポーネントを使う（htmlのaタグみたいなイメージ）
- `import {} from "react-router-dom"`を使用するとページ内で遷移が可能になる
- パラメーターで画面遷移を行うときは、react-router-domのHOOKである`useParams`を使う
- 配列を１００件並べるときは、 `const arr = [...Array(100).keys()];`
- hookの`useHistory`を使用すると、リンクを使用せずに画面遷移できる。※history定数を指定する必要あり
- その際、pushメソッドを使用すると下層ページへ飛べて、そこから親コンポに戻る場合はgoBackメソッドを使う（セクション５の２７）
- カードやボタンを生成する際、枠とパーツという概念で考え、パーツはチルドでコンポーネント化し、その枠に代入すれば汎用性が高くなる（セクション６　３３　９：00〜）
- `export const Card = (props) => {const { children } = props; return( <div></div>)}`