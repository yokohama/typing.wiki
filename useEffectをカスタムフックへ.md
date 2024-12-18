# 目的
カスタムフックを導入して、
- ロジックを分離し、Pageコンポーネントをよりシンプルに読みやすくする。
- データ取得ロジックを再利用可能にし、テストしやすくする。

# 悪い例
`useEffect`がたくさんあって、読みずらい。

```jsx
export default function Page() {
  const endpoint = ${process.env.NEXT_PUBLIC_API_ENDPOINT_URL}/user/results;

  const [results, setResults] = useState<Result[]>([]);
  const [sortedResults, setSortedResults] = useState<Result[]>([]);

  useEffect(() => {
    const fetchResults = async () => {
      const data = await fetchData(endpoint, 'GET');
      setResults(Array.isArray(data) ? data : []);
    };

    fetchResults();
  }, [endpoint]);

  useEffect(() => {
    setSortedResults(
      results
        ?.filter((result) => result.created_at !== undefined)
        .sort((a, b) => 
          new Date(b.created_at!).getTime() - new Date(a.created_at!).getTime()
        )
    );
  }, [results]);

  return(
    <div className="overflow-x-auto p-4">
      {sortedResults ? (
        <ResultTable sortedResults={sortedResults} />
      ) : (
        <Loading />
      )}
    </div>
  );
};
```

# 良い例
以下にカスタムフックを作成
```
src/
├── hooks
│   └── useResults.ts
```

作成した`useResults.ts`の中に、ビジネスロジックをまとめます。これによりこのビジネスロジックは他のコンポーネントからの利用可能となりました。
```jsx
import { useEffect, useState } from 'react';
import { fetchData } from '@/lib/api';
import { Result } from '@/types/result';

export const useResults = () => {
  const endpoint = ${process.env.NEXT_PUBLIC_API_ENDPOINT_URL}/user/results;

  const [results, setResults] = useState<Result[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchResults = async () => {
      try {
        const data = await fetchData(endpoint, 'GET');
        setResults(Array.isArray(data) ? data : []);
      } catch (error) {
        console.error('Failed to fetch results:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchResults();
  }, []);

  return { results, loading };
};
```

もともとのファイルを以下の様に修正します。このページコンポーネントがなにをしているのかが一目瞭然。
```jsx
"use client";

import React, { useMemo } from 'react';

import { useResults } from '@/hooks/useResults';
import { ResultTable } from '@/app/result/components/ResultTable';
import Loading from '@/components/Loading';

export default function Page() {
  const { results, loading } = useResults();

  /*
   * この部分は当リファクタリングの対象ではありません。
   * ソートされた結果を useMemo を使って効率化
   */
  const sortedResults = useMemo(() => {
    return results
      ?.filter((result) => result.created_at !== undefined)
      .sort(
        (a, b) =>
          new Date(b.created_at!).getTime() - new Date(a.created_at!).getTime()
      );
  }, [results]);

  return (
    <div className="overflow-x-auto p-4">
      {loading ? <Loading /> : <ResultTable sortedResults={sortedResults} />}
    </div>
  );
}
```
