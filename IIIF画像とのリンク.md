IIIF 画像とのリンク方法について説明する。 なお、本マークマップ手法は研究開発段階のものであり、あくまで一例である点に注意されたい。

# 2024 年度版

2024 年度版では、[FairCopy](https://www.faircopyeditor.com/)の出力をベースに、IIIF 画像とのリンク方法の一例を紹介する。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
	<facsimile sameAs="https://www.dl.ndl.go.jp/api/iiif/3437686/manifest.json">
		<surface xml:id="f000" ulx="0" uly="0" lrx="6890" lry="4706" sameAs="https://www.dl.ndl.go.jp/api/iiif/3437686/canvas/1">
			<label>1</label>
			<graphic width="6890px" height="4706px" url="https://www.dl.ndl.go.jp/api/iiif/3437686/R0000001/full/full/0/default.jpg" sameAs="https://www.dl.ndl.go.jp/api/iiif/3437686/R0000001"/>
		</surface>
		<surface xml:id="f001" ulx="0" uly="0" lrx="6890" lry="4706" sameAs="https://www.dl.ndl.go.jp/api/iiif/3437686/canvas/2">
			<label>2</label>
			<graphic width="6890px" height="4706px" url="https://www.dl.ndl.go.jp/api/iiif/3437686/R0000002/full/full/0/default.jpg" sameAs="https://www.dl.ndl.go.jp/api/iiif/3437686/R0000002"/>
		</surface>
		...
	</facsimile>
</TEI>
```

`facsimile` 要素の `sameAs` 属性に IIIF Manifest の URI を指定する。`surface` 要素の `sameAs` 属性に IIIF Canvas の URI を指定する。`graphic` 要素の `sameAs` 属性に IIIF Image の URI を指定する。

# 2019 年度版

マークアップ例は[こちら](https://archdataset.dl.itc.u-tokyo.ac.jp/collections/law/text/xml/102a847a-ea96-464a-84ba-cb714696bfbd.xml)

可視化例は[こちら](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/)

参考： Nicholas Laiacona, Ben Brumfield, Naoki Kokaze, Kiyonori Nagasaki, Makoto Goto：Connecting TEI and IIIF, 2018 IIIF Conference - [Abstract](https://iiif.io/event/2018/washington/program/paper-61/)

## surfaceGrp: IIIF Manifest の指定

facsimile 要素内に surfaceGrp 要素を追加する。その facs 属性に IIIF Manifest の URI を指定する。

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0">
　　　<teiHeader>...</teiHeader>
　　　<facsimile>
　　　　　　<surfaceGrp
　　　　　　　　　facs="https://iiif.dl.itc.u-tokyo.ac.jp/repo/iiif/102a847a-ea96-464a-84ba-cb714696bfbd/manifest">
　　　　　　...
　　　　　　</surfaceGrp>
　　　</facsimile>
　　　<text>...<text>
</TEI>
```

## surface: 画像とカンバス ID の指定

surfaceGrp 要素内に surface 要素、さらにその中に graphic 要素を追加する。その url 属性に画像の URL を指定し、n 属性にカンバス ID を指定する。

```xml
<surfaceGrp ...>
　　　<surface>
　　　　　　<graphic url="https://iiif.dl.itc.u-tokyo.ac.jp/iiif/koshu/images/koshu.tif/full/8000,/0/default.jpg"
　　　　　　　　　n="https://iiif.dl.itc.u-tokyo.ac.jp/repo/iiif/102a847a-ea96-464a-84ba-cb714696bfbd/canvas/p1"/>
　　　</surface>
　　　<surface> ... </surface>
</surfaceGrp>
```

## zone: surface 要素にある表面上の矩形範囲の定義

surface 要素内に zone 要素を追加する。その xml:id 属性に ID を与え、矩形の左下（lrx 属性と lry 属性）と右上（ulx 属性と uly 属性）の点を指定する。

```xml
<surface>
　　　<graphic  ... />
　　　<zone lrx="7613" lry="237" ulx="7568" uly="0" xml:id="zone_l0001_l_0001"/>
　　　<zone ... />
</surface>
```

## facs 属性

特定の要素内に facs 属性を与え、テキストと画像を関連づける。

```xml
<span facs="#zone_l0001_l_0001">　　 甲州法度之次第</span>
```
