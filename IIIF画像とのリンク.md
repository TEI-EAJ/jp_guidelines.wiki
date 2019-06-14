IIIF画像とのリンク方法について説明する。 なお、本マークマップ手法は研究開発段階のものであり、あくまで一例である点に注意されたい。

マークアップ例は[こちら](https://archdataset.dl.itc.u-tokyo.ac.jp/collections/law/text/xml/102a847a-ea96-464a-84ba-cb714696bfbd.xml)

可視化例は[こちら](https://tei-eaj.github.io/aozora_tei/tools/visualization/facs/)

参考： Nicholas Laiacona, Ben Brumfield, Naoki Kokaze, Kiyonori Nagasaki, Makoto Goto：Connecting TEI and IIIF, 2018 IIIF Conference - [Abstract](https://iiif.io/event/2018/washington/program/paper-61/)

# surfaceGrp: IIIF Manifestの指定
　facsimile要素内にsurfaceGrp要素を追加する。そのfacs属性にIIIF ManifestのURIを指定する。

```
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

# surface: 画像とカンバスIDの指定
　surfaceGrp要素内にsurface要素、さらにその中にgraphic要素を追加する。そのurl属性に画像のURLを指定し、n属性にカンバスIDを指定する。

```
<surfaceGrp ...>
　　　<surface>
　　　　　　<graphic url="https://iiif.dl.itc.u-tokyo.ac.jp/iiif/koshu/images/koshu.tif/full/8000,/0/default.jpg" 
　　　　　　　　　n="https://iiif.dl.itc.u-tokyo.ac.jp/repo/iiif/102a847a-ea96-464a-84ba-cb714696bfbd/canvas/p1"/>
　　　</surface>
　　　<surface> ... </surface>
</surfaceGrp>
```

# zone: surface要素にある表面上の矩形範囲の定義
　surface要素内にzone要素を追加する。そのxml:id属性にIDを与え、矩形の左下（lrx属性とlry属性）と右上（ulx属性とuly属性）の点を指定する。

```
<surface>
　　　<graphic  ... />
　　　<zone lrx="7613" lry="237" ulx="7568" uly="0" xml:id="zone_l0001_l_0001"/>
　　　<zone ... />
</surface>
```

# facs属性
　特定の要素内にfacs属性を与え、テキストと画像を関連づける。

```
<span facs="#zone_l0001_l_0001">　　 甲州法度之次第</span>
```
