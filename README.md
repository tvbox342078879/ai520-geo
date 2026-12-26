# ai520-geo

Ai520 App 离线村级坐标包。**行政村 / 社区居委会级**，不含自然村。

## 协议
- 格式：JSON → gzip（`.dat`）
- 结构：`{"v":1,"prov":"53","level":"village","crs":"WGS84","count":N,"rows":[[村码,村名,乡镇码,县码,经度,纬度],...]}`
- `经度=0` 表示该村暂无坐标（按所在乡镇兜底）

## 索引
`index.json` 列各省包的文件、村数、有坐标数、字节数、sha256。

## 数据来源
1. 村界：Zenodo *China Village Boundaries* v2026.06（CC0，WGS84），取要素属性 `PAC/NAME/UPPAC/X/Y`
2. 补缺：民政部 中国·国家地名信息库 公开接口（CGCS2000）

## 许可
原始数据分别为 CC0 与官方公开数据。本仓仅做格式归一，供 Ai520 App 使用。
