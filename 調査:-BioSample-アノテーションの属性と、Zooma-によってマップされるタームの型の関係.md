## disease にマップされやすい attribute

ChIP-Atlas のヒトサンプル 38038 を用いて調査を行った。

これらが持っている BioSample の attribute の総数が 525240  
(単語分割すると多くなりすぎるので今回はしない)

このうち attribute と value が両方同じであるものを除くと 151831  

これを Zooma クエリとし、レスポンスのうち、

- Confidence が HIGH
- propertyType が disease または disease or phenotype

であるものの BioSample attribute 名の分布は以下の通り。
```
63  cell type
43  source name
38  disease
20  tissue
11  health state
10  tumor type
7   cell description
(以下略)
```
"health state" とか "tumor type" は、これを持っているサンプル数で言えばわずか(それぞれ 28, 15)なので、無視してよさそう。

## Confidence HIGH で返される BioSample attribute
前項の 151831 クエリのうち、Zooma レスポンスの Confidence が HIGH のものの BioSample attribute 名は以下の通り。

| Attribute         |   # |
|-------------------|-----|
| cell line         | 310 |
| source name       | 305 |
| cell type         | 240 |
| tissue            | 174 |
| treatment         |  62 |
| disease           |  40 |
| title             |  22 |
| line              |  20 |
| compound          |  20 |
| cell description  |  20 |
| genotype          |  19 |
| organism part     |  16 |
| description       |  16 |
| sample type       |  15 |
| health state      |  13 |
| synonym           |  11 |
| alias             |  11 |
| tumor type        |  10 |
| development stage |  10 |  
(以下略)

この上位にある、BioSample Attribute が
`cell line` `cell type` `tissue` `disease` `source name`
であるものの Zooma propertyType の分布は下図の通り。

![](https://github.com/sh-ikeda/biosample_plus/wiki/images/fig1.png)

BioSample Attribute が  
`cell line` `cell type` `tissue` `disease` `source name` である値は、Zooma によって  
`cell line` `cell type` `organism part` `disease` のいずれかにマップされやすい。  
Attribute が `cell line` のものは当然 `cell line` にマップされやすいといった傾向は当然あるが、  
Attribute が `cell type` のものが `disease` にマップされるといった例も少なくない。  
また `source name` のマッピング先は多岐にわたるが概ねこれら４つに収まる。

よって方針として、ゴールとなる属性を先に決めておくのではなく、上記５種の Attribute 名から値を取ってきて Zooma に投げ、  
書いてあるのが `disease` なのか `cell line` なのかといったことを後から決めていくことにする。