## 今日の予定：
- ログイン機能の改変とグローバル管理
- ログ画面の機能開発

## やったこと：
- ログイン機能の改変とグローバル管理
- 川上さんのレビュー


## 何が終わっていないか・時間の見積もり
- ログイン機能の改変とグローバル管理
- ログ画面の機能開発


## 今日の問題点
- 自力で解決したいという思いがあって、数打って解決すればいいという発想で作業した結果、自分が何をしているのかわからなくなってしまった


## 振り返り・アウトプット：
- これまでは、エラーが出てそのエラー文を検索エンジンで調べたり、chatGPTに聞いたりして問題を解決してきました。
ただそれだけでは、エラーの本質的な部分がわかっていないのでなかなか問題点がわからないでいました。
研修を通して、単語の意味はある程度理解できましたが、それを開発中のアプリに応用して進めていくことはとても高度で自力が必要だと実感しました。
とりあえずやれば、動いたというのはudemyなどのキャッチアップまでで終わらせて、そこからは1行1行の理解を深めていかないといけないと感じました。
機能開発の部分では、全く歯が立たず自分の自力の無さを実感しました。もう一度初心に帰って、udemyの講座を学習し直していきます

- mixiの会社が公開している記事が面白そうだったので、休みの日にキャッチアップがてら取り組んでみます！
https://mixi-developers.mixi.co.jp/23-technical-training-20a6f610140c

## 質問
- 明確な解決策が見つからなかったため、valueにどのような形で配置すればいいのか知りたいです

```
import { ReactNode, createContext, useState } from "react";

type LoginUserContextType = {
  uid: string | null;
  name: string | null;
};

export const LoginUserContext = createContext<LoginUserContextType | null>(
  {} as LoginUserContextType
);

export const LoginUserProvider = (props: { children: ReactNode }) => {
  const { children } = props;

  return (
    <LoginUserContext.Provider value={{ id, name }}>
      {children}
    </LoginUserContext.Provider>
  );
};
```
