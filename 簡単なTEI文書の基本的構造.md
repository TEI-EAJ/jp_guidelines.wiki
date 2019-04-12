TEIに準拠した文書の基本的な構造についてご説明します。

一番大事なのは、文書本体に加えてヘッダが必須となっていると言う点です。
ヘッダを必須とすることで、テクストファイルを見た時に何がなんだかわからなくなってしまうという事態を避けることを目指しています。


<?xml version="1.0" encoding="UTF-8"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
  <teiHeader>
      <fileDesc>
         <titleStmt>
            <title>タイトル</title>
         </titleStmt>
         <publicationStmt>
            <p>刊行に関する情報</p>
         </publicationStmt>
         <sourceDesc>
            <p>元資料の情報</p>
         </sourceDesc>
      </fileDesc>
  </teiHeader>
  <text>
      <body>
         <p>本文はここ</p>
      </body>
  </text>
</TEI>