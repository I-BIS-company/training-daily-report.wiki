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


## 今日の問題点
- onChangeイベントやuseStateがうまく利用できず、検索バーの開発が進まない
- おそらくuseState,useEffect,propsなど基本的なreactを根本的に理解できていないため、何が間違っていて合っているのかがわからない

## 振り返り・アウトプット：
- 理解できていたと思い込んでいただけで、基本的な理解ができていなかったため、機能開発の部分で応用して開発ができなかった


## 質問
- ページ内で画面を切り替える時、どのようなロジックで表示切り替えを実装すればいいのか
- onChangeイベントが正常に子コンポーネントに渡せているか

親コンポーネント
```
import { Box } from "@chakra-ui/react";
import { FC, memo, useState } from "react";
import { HeadLine } from "../atoms/HeadLine";
import { DateSearchSelect } from "../atoms/box/DateSearchBox";
import { MainScreenTopContainer } from "../molecules/container/MainScreenTopContainer";
import { LogDate } from "../atoms/LogDate";
import { ContentBgTemplate } from "../molecules/container/ContentBgTemplateContainer";
import { LogTableTemplateList } from "../molecules/list/LogTableTemplateList";
import { IconButton } from "../atoms/button/IconButton";

export const Log: FC = memo(() => {
  const [selectedMonth, setSelectedMonth] = useState<string>("2023/06");

  const handleMonthChange = (selectedMonth: string) => {
    setSelectedMonth(selectedMonth);
  };
  return (
    <>
      <HeadLine text="ログ" />
      <MainScreenTopContainer>
        <DateSearchSelect value={selectedMonth} onChange={handleMonthChange} />
        <Box>
          <IconButton text="工数を登録する" />
        </Box>
      </MainScreenTopContainer>
      <Box>
        <LogDate date="2023/6" />
        <ContentBgTemplate>
          <LogTableTemplateList />
        </ContentBgTemplate>
      </Box>
      <Box>
        <LogDate date="2023/7" />
        <ContentBgTemplate>
          <LogTableTemplateList />
        </ContentBgTemplate>
      </Box>
      <Box>
        <LogDate date="2023/8" />
        <ContentBgTemplate>
          <LogTableTemplateList />
        </ContentBgTemplate>
      </Box>
    </>
  );
});
```

子コンポーネント
```
import { Box, Select } from "@chakra-ui/react";
import { FC, memo } from "react";

type Props = {
  value: string;
  onChange: (selectedMonth: string) => void;
};

export const DateSearchSelect: FC<Props> = memo((props) => {
  const { value, onChange } = props;
  const months = ["2023/06", "2023/07", "2023/08"];

  const handleChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
    const selectedMonth = e.target.value;
    console.log(selectedMonth);
    onChange(selectedMonth);
  };

  return (
    <Box>
      <Select bg="white" outline="none" value={value} onChange={handleChange}>
        {months.map((month) => (
          <option key={month} value={month}>
            {month}
          </option>
        ))}
      </Select>
    </Box>
  );
});
```