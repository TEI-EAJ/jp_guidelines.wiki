TEIに準拠した文書の基本的な構造についてご説明します。

一番大事なのは、文書本体に加えてヘッダが必須となっていると言う点です。
ヘッダを必須とすることで、テクストファイルを見た時に何がなんだかわからなくなってしまうという事態を避けることを目指しています。


&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;TEI xmlns="http://www.tei-c.org/ns/1.0"&gt;

  &lt;teiHeader&gt;

      &lt;fileDesc&gt;

         &lt;titleStmt&gt;

            &lt;title&gt;タイトル&lt;/title&gt;

         &lt;/titleStmt&gt;

         &lt;publicationStmt&gt;

            &lt;p&gt;刊行に関する情報&lt;/p&gt;

         &lt;/publicationStmt&gt;

         &lt;sourceDesc&gt;

            &lt;p&gt;元資料の情報&lt;/p&gt;

         &lt;/sourceDesc&gt;

      &lt;/fileDesc&gt;

  &lt;/teiHeader&gt;

  &lt;text&gt;

      &lt;body&gt;

         &lt;p&gt;本文はここ&lt;/p&gt;

      &lt;/body&gt;

  &lt;/text&gt;

&lt;/TEI&gt;