# 日本語向けTEIガイドライン（作成中・試行版）

このガイドラインは、[TEI (Text Encoding Initiative) 協会](https://tei-c.org/)が策定・公開している人文学資料デジタル化のためのガイドライン、[TEI P5ガイドライン](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html)に基づき、主に日本の資料をデジタル化するための日本語による解説です。国内各地で進められつつあるTEI準拠データ作成プロジェクトの成果を反映しつつ、これから取り組もうという方々に具体的な使い方についての情報を提供することを目的としています。

## 目次
* [TEIの全般的な解説](https://github.com/TEI-EAJ/jp_guidelines/wiki/TEI%E3%81%AE%E5%85%A8%E8%88%AC%E7%9A%84%E3%81%AA%E8%A7%A3%E8%AA%AC)（永崎）
* [簡単なTEI文書の基本的構造](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E7%B0%A1%E5%8D%98%E3%81%AATEI%E6%96%87%E6%9B%B8%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E6%A7%8B%E9%80%A0)（永崎）
* 電子ファイルとしての書誌情報の書き方の詳細
  * ⇒[TEIガイドライン本体第二章の日本語訳](https://www.dh.ku-orcas.kansai-u.ac.jp/?p=791):（関西大学東アジアDHポータルへ）
* [日本語歴史的典籍に関する解説](https://github.com/TEI-EAJ/jpn_classical)
* [TEI準拠ファイル作成を含むプロジェクトの運用](https://github.com/TEI-EAJ/jp_guidelines/wiki/TEI%E6%BA%96%E6%8B%A0%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E4%BD%9C%E6%88%90%E3%82%92%E5%90%AB%E3%82%80%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E9%81%8B%E7%94%A8%EF%BC%88%E2%89%92%E3%81%BF%E3%82%93%E3%81%AA%E3%81%A7TEI%EF%BC%89)
* 外字
* 用途に応じたマークアップ方法＋テンプレート
  * [青空文庫をマークアップ](https://github.com/TEI-EAJ/aozora_tei/wiki)
  * [ルビ](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E3%83%AB%E3%83%93) （おかだ）
  * [ルビに関するごく簡単なガイド](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E3%83%AB%E3%83%93%E3%81%AE%E3%83%9E%E3%83%BC%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%B0%A1%E5%8D%98%E3%81%AA%E3%82%AC%E3%82%A4%E3%83%89)（永崎）
  * [漢文の返り点](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E6%BC%A2%E6%96%87%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E8%BF%94%E3%82%8A%E7%82%B9) （永崎）
  * [校訂テクスト](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E5%AD%A6%E8%A1%93%E7%B7%A8%E9%9B%86%E7%89%88)
  * [IIIF画像とのリンク](IIIF画像とのリンク)（中村）
  * [戯曲](戯曲)（中村）
  * [書簡・手紙](手紙)（中村）
* ツール
  * [作成・編集ツール (Editing)](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E3%83%84%E3%83%BC%E3%83%AB#%E4%BD%9C%E6%88%90%E7%B7%A8%E9%9B%86%E3%83%84%E3%83%BC%E3%83%AB)（中村）
  * [変換ツール (Converting)](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E3%83%84%E3%83%BC%E3%83%AB#%E5%A4%89%E6%8F%9B%E3%83%84%E3%83%BC%E3%83%AB)（中村）
  * [公開ツール (Publishing)](https://github.com/TEI-EAJ/jp_guidelines/wiki/%E3%83%84%E3%83%BC%E3%83%AB#%E5%85%AC%E9%96%8B%E3%83%84%E3%83%BC%E3%83%AB)（中村）
  *  [視覚化ツール(Visualization)](https://github.com/TEI-EAJ/aozora_tei/wiki#%E8%A6%96%E8%A6%9A%E5%8C%96%E3%83%84%E3%83%BC%E3%83%AB)
* 日本語資料での事例の紹介
  * [青空文庫でTEI](https://github.com/TEI-EAJ/aozora_tei/)

## 執筆予定の項目
  * 3分でわかるTEI（宮本）
  * 翻刻＋OCR
  * 古典籍の書誌情報 （おかだ）
  * 動画と台本の対応付け
  * 古辞書
  * コーパス
  * 財務記録
  * 土地台帳
  * 系図・系譜？
  * 金石文
  * 目次⇒図書館マークアップも参照　
  * 新聞記事（NewsMLもあるけれど）
  * 図絵
  * 短歌俳句／韻文詩
  * 引用・参照文献
* よく使われるタグ
  * 　＋固有名詞マークアップ（中村＋小風）


## TEI P5 ガイドライン目次	
1. The TEI Infrastructure
1. The TEI Header
1. Elements Available in All TEI Documents
1. Default Text Structure
1. Characters, Glyphs, and Writing Modes
1. Verse
1. Performance Texts
1. Transcriptions of Speech
1. Dictionaries
1. Manuscript Description
1. Representation of Primary Sources
1. Critical Apparatus
1. Names, Dates, People, and Places
1. Tables, Formulæ, Graphics and Notated Music
1. Language Corpora
1. Linking, Segmentation, and Alignment
1. Simple Analytic Mechanisms
1. Feature Structures
1. Graphs, Networks, and Trees
1. Non-hierarchical Structures
1. Certainty, Precision, and Responsibility
1. Documentation Elements
1. Using the TEI