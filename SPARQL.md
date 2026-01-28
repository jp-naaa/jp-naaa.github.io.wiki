## SPARQL例

### 正答率の低い小問Top10（算数）

```sparql
PREFIX na: <https://w3id.org/jp-naaa/>
PREFIX cs: <https://w3id.org/jp-cos/>
PREFIX schema: <http://schema.org/>
select ?name ?description ?rate ?s where { 
?s a na:Item;
 cs:subjectArea cs:Elementary\/2017\/算数;
 na:correctAnswerRate ?rate;
 schema:name ?name;
 schema:description ?description 
}
ORDER BY ?rate
LIMIT 10
```

#### 結果

?name | ?description | ?rate | ?s
-- | -- | -- | --
令和5年度 小学校算数 [2] (4) | テープを直線で切ってできた二つの三角形の面積の大小について分かることを選び、選んだわけを書く | 21.1 | https://w3id.org/jp-naaa/小算2023-02_04/item
令和4年度 小学校算数 [2] (3) | 果汁が含まれている飲み物の量を半分にしたときの，果汁の割合について正しいものを選ぶ | 21.6 | https://w3id.org/jp-naaa/小算2022-02_03/item
令和7年度 小学校5年算数 [3] (2) | ３/４+２/３について、共通する単位分数と、３/４と２/３が、共通する単位分数の幾つ分になるかを書く | 23.3 | https://w3id.org/jp-naaa/小算2025-03_02/item
令和5年度 小学校算数 [2] (3) | 切って開いた三角形を正三角形にするために、テープを切るときのＡの角の大きさを書く | 25.3 | https://w3id.org/jp-naaa/小算2023-02_03/item
令和7年度 小学校算数 [1] (2) | 都道府県Ａのブロッコリーの出荷量が増えたかどうかを調べるために、適切なグラフを選び、出荷量の増減を判断し、そのわけを書く | 31.2 | https://w3id.org/jp-naaa/小算2025-01_02/item
令和6年度 小学校算数 [4] (3) | 家から学校までの道のりが等しく、かかった時間が異なる二人の速さについて、どちらが速いかを判断し、そのわけを書く | 31.2 | https://w3id.org/jp-naaa/小算2024-04_03/item
令和4年度 小学校算数 [1] (4) | ８５×２１の答えが１４７０より必ず大きくなることを判断するための数の処理の仕方を選ぶ | 34.9 | https://w3id.org/jp-naaa/小算2022-01_04/item
令和7年度 小学校算数 [3] (3) | 数直線上に示された数を分数で書く | 35.4 | https://w3id.org/jp-naaa/小算2025-03_03/item
令和6年度 小学校算数 [3] (3) | 直径２２ｃｍのボールがぴったり入る箱の体積を求める式を書く | 36.9 | https://w3id.org/jp-naaa/小算2024-03_03/item
令和7年度 小学校算数 [2] (4) | 五角形の面積を求めるために五角形を二つの図形に分割し、それぞれの図形の面積の求め方を書く | 37.3 | https://w3id.org/jp-naaa/小算2025-02_04/item
