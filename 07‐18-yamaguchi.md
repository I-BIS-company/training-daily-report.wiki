- 見積もり
最終レビューの修正（.5h）
ログ画面の検索バー機能の開発（４h）
工数編集画面の情報をLogテーブルに更新する機能を開発（６h）
ログ画面にDBのデータを表示する（６h）
工数登録画面の情報をLogテーブルに追加する機能を開発（６h）

- 今日の見積もりに対してどこまで終わっているか
最終レビューの修正（80%）

- 終わってない場合、なぜ終わらなかかったのか・今日の問題点
最終レビューの修正に時間がかかった
QAの回答を理解できずに作業していたため時間がかかってしまった

- 終わってない場合、あとどの程度で終わるか
3日（２４h）

- 見積もり時間があまりに多い場合は、スケジュール調整をする
- 振り返り・アウトプット
flexコンテナの中の要素をflex-shrinkで縮小幅を統一すること、要素の感覚を確保できることがわかった
childrenの要素に入るものは、maintamplateの中の要素のような、色々なものが入る要素に対して適応した方が効率が良い
`&&`では、左側がtrueの時右側の値を返す

- 質問
要素をコンポーネント化する基準やコツについて
```<Flex justifyContent="center" alignItems="center" flexWrap="wrap">
        <Box
          mx="auto"
          h="auto"
          bg="white"
          justifyContent="center"
          boxShadow="base"
          borderRadius="5px"
          p="25px"
          w="450px"
          mb="50px"
        >
          <ProfitHeadlineItem text="A" />
          <Box>
            <Flex>
              <ProfitInfoItem pTitle="売上" pDescription="1,000,000" />
              <ProfitInfoItem pTitle="粗利益" pDescription="500,000" />
            </Flex>
            <Divider my="4" />
            <Flex>
              <ProfitInfoItem pTitle="コスト合計" pDescription="500,000" />
              <ProfitInfoItem
                pTitle="コスト合計"
                pDescription="200"
                unit="時間"
              />
            </Flex>
          </Box>
        </Box>
```
