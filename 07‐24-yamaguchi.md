## 今日の予定：
- 検索バー部分の機能開発
- ログ画面にDBデータを記入する
- 川上さんのレビュー

## やったこと：
- 川上さんのレビュー
- 検索バー部分の機能開発


## 何が終わっていないか・時間の見積もり
- ログ画面の検索機能の開発（3h）
- ログ画面にDBデータを記入する
- スケジュールの提出


## 今日の問題点
- onChangeイベントやuseStateがうまく利用できず、検索バーの開発が進まない


## 振り返り・アウトプット：
- useEffect では、第二引数の部分に関数を入れてあげることで、依存関係が連携され、その関数が発火した時に再レンダリングをかけてくれる
- useEffectのコールバック関数内では更新関数を使用してしまうと無限ループになってしまうので使用しない
※依存関係(第二引数の部分)がなければ無限ループは発生しない


## 質問
- 
```import { Box, Select } from "@chakra-ui/react";
import { FC, useState } from "react";

export const DateSearchSelect: FC = () => {
  const months = ["2023/06", "2023/07", "2023/08"];
  const [selectMonth, setSelectMonth] = useState(months[0]);

  const handleChange = (e: any) => {
    setSelectMonth(e.target.value);
  };
  return (
    <Box>
      <Select
        bg="white"
        outline="none"
        value={selectMonth}
        onChange={handleChange}
      >
        {months.map((month) => (
          <option key={month}>{month}</option>
        ))}
      </Select>
    </Box>
  );
};
```
stringで型を設定したいが、エラーが出てしまう、対処法を知りたいです

- 同期処理、非同期処理の使い分け
上記の時、asyncとawaitを使用しないとどれくらいの差が発生するのか
例）
```  useEffect(() => {
    const getCompanyData = async () => {
      const companyList: DocumentData[] = [];
      const querySnapshot = await getDocs(collection(db, "company"));
      querySnapshot.forEach((doc) => {
        companyList.push(doc.data());
      });
      setCompanyData(companyList);
    };
    getCompanyData();
  }, []);```