---
title: "2026年の振り返り"
emoji: "🙌"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["振り返り", "ポエム"]
published: true
---

[昨年に引き続き](https://zenn.dev/thorie/articles/926-2025-retrospective)、2026年も振り返り記事を書いてみる。

## 総括

今年は人生の中で激変の年だった。年始には自分のコードを書く遅さが悩みだったが、年末にはAIがコードを書くから自身の遅さは問題にならなくなったという、まさかの変化である。中学生の頃からの40年近いプログラミング歴がこんな終わり方をするとは思わなかったし、コードを書く現場から離れて事を嫌ってマネジメントの仕事を避けていたのが何だったのかと思う。

AIを使って今まで作りたかったものを作ってみたら、自分のやりたかった事は余暇に独りで出来る分量じゃなかったことが良く分かる。今までの目標や計画は無謀だったのかと思い知らされた。今までの世の中は、作りたいと言うだけで実行しない人が大多数で、実行する人は少数派であり、完成まで作る人は希少だった。たが、誰もがAIを使えるようになると、AIに「作って」と言って試してみる人が大量に出てくると思う。そんな中で、まだものを作り続けるのか、何を作るのかを考えないと、作ったけれど後悔しそうな気がする。

来年は、AIを使ってでも作りたいものは何かを考える年になりそう。

## 抱負とその結果

1. 技術書を書いて出版する  
   Kindleで『[Spring AI入門](https://www.amazon.co.jp/dp/B0GS9BC787)』を出版できた。
2. Javaで関数型プログラミングをする手法を確立する
   [Javaで実装](https://github.com/horie-t/programming-study/tree/master/functional_domain_modeling_in_java)してみた。
3. 技術トレンドの変遷の把握  
   2017年までは遡って[読んでみた](https://zenn.dev/thorie/articles/548cs-tech-radar-vol-16-20)。後は定期的に最新版を読むようにしたい。
4. 数学・物理の知識の幅を広げる  
   確率・統計と線形代数を勉強する予定だったが、圏論が面白くてそちらに時間を取られてしまった。圏論の体験記の記事を[Zenn](https://zenn.dev/thorie/articles/548pro-cat-user-lv3)にまとめたら、GoogleのDiscoverに載ってしまい、他の記事の数十倍のアクセスがあった。みんな、圏論に興味があるみたい。
5. こまめに技術記事を書く  
   techで8本、ideaで11本の記事を書いた。圏論や[AI駆動開発](https://zenn.dev/thorie/articles/548se-ai-driven-development)の記事がバズって、ちょっと嬉しかった。

抱負にはなかったが、[マイクロマウス金沢草の根大会](https://sites.google.com/a/itolab-ktc.com/mouse_hokuriku/%E7%AC%AC13%E5%9B%9E%E3%83%9E%E3%82%A4%E3%82%AF%E3%83%AD%E3%83%9E%E3%82%A6%E3%82%B9%E9%87%91%E6%B2%A2%E8%8D%89%E3%81%AE%E6%A0%B9%E5%A4%A7%E4%BC%9A)に参加して特別賞をもらえたのは大きな収穫だった。

抱負には「何か世の中にないものを創り出したいと思っているのだが時間が足りない。」と書いていたが、マイクロマウスを作ってみてAIがなければ期待したペースで開発が進まないことを実感した。

## 主にやっていた事

本を書いたり、マイクロマウスを作ったりと充実した1年だった。ただし、あんまり勉強はできなかった。

* **1月:** 『[Spring AI入門](https://amzn.asia/d/0gDKrbBn)』の執筆。
* **2月:** 『[Spring AI入門](https://amzn.asia/d/0gDKrbBn)』の執筆。
* **3月:** 『[Spring AI入門](https://amzn.asia/d/0gDKrbBn)』の執筆。[OmniMouse](https://github.com/horie-t/omni-mouse)の開発を再始動させた。JavaでAI駆動開発の組込み関連の開発へのAIの活用事例になると考えて再開。[関数型ドメインモデリング](https://tatsu-zine.com/books/domain-modeling-made-functional)を[Javaで実装](https://github.com/horie-t/programming-study/tree/master/functional_domain_modeling_in_java)してみた。
* **4月:** [OmniMouse](https://github.com/horie-t/omni-mouse)の開発。ユニバーサル基板での配線のはんだ付けをミスってモータ・ドライバの回路を壊してしまい、モータ・ドライバを買い直す羽目になった。はんだ付けは老眼には厳しいと実感する年頃になってきた事を痛感した。また [関数型ドメインモデリング](https://tatsu-zine.com/books/domain-modeling-made-functional)を[Javaで実装](https://github.com/horie-t/programming-study/tree/master/functional_domain_modeling_in_java)を続ける。
* **5月:** [関数型ドメインモデリング](https://tatsu-zine.com/books/domain-modeling-made-functional)を[Javaで実装](https://github.com/horie-t/programming-study/tree/master/functional_domain_modeling_in_java)を続ける。
* **6月:** [関数型ドメインモデリング](https://tatsu-zine.com/books/domain-modeling-made-functional)を[Javaで実装](https://github.com/horie-t/programming-study/tree/master/functional_domain_modeling_in_java)するのを完成させて[Zennの記事](https://zenn.dev/thorie/articles/548pro-domain-modeling-made-func-in-j)にまとめた。ページビューが300弱ぐらいでプチバズって嬉しかった。そして[AI駆動開発でスクラッチからSaaSアプリケーションを実装](https://zenn.dev/thorie/articles/548se-ai-driven-development)した。
* **7月:** [OmniMouse](https://github.com/horie-t/omni-mouse)の開発を断念し、[krilly](https://github.com/horie-t/krilly)というマイクロマウスを作り始めた。
* **8月:** [krilly](https://github.com/horie-t/krilly)の開発。
* **9月:** [krilly](https://github.com/horie-t/krilly)の開発。[マイクロマウス北陸信越地区大会](https://sites.google.com/site/mouse8hokushin/)に参加するもリタイア。
* **10月:** [krilly](https://github.com/horie-t/krilly)という[マイクロマウス](https://www.ntf.or.jp/?page_id=25)の改善。[マイクロマウス北陸信越地区大会](https://sites.google.com/site/mouse8hokushin/)での反省点の改善を行った。
* **11月:** [krilly](https://github.com/horie-t/krilly)の開発。[マイクロマウス金沢草の根大会](https://sites.google.com/a/itolab-ktc.com/mouse_hokuriku/%E7%AC%AC13%E5%9B%9E%E3%83%9E%E3%82%A4%E3%82%AF%E3%83%AD%E3%83%9E%E3%82%A6%E3%82%B9%E9%87%91%E6%B2%A2%E8%8D%89%E3%81%AE%E6%A0%B9%E5%A4%A7%E4%BC%9A)に参加。特別賞を頂く。
* **12月:** [krilly](https://github.com/horie-t/krilly)の開発。Ver. 2の開発を進める。走行中でもカメラの画像を使って位置補正する機能や、最初に迷路の画像を撮影して迷路のマップを作る機能を追加する予定。

## アウトプット

技術ブログ以外のアウトプットを出せて良かった。

1. 技術書執筆: Kindleで『[Spring AI入門](https://www.amazon.co.jp/dp/B0GS9BC787)』を出版できた。
2. マイクロマウスの製作: [krilly](https://github.com/horie-t/krilly)を作って、賞をいただけて嬉しかった。来年は、Ver. 2の開発を進めて、マイクロマウスの全日本大会に参加できるようにしたい。
3. 技術ブログ執筆: Zennで16本書けた。ただし、アクセス数が今年の後半から激減しているので書く気力を失ってしまった。自分自身も、他人の技術ブログを読む事が少なくなってしまったので、アクセス数が減るのは仕方ないのかもしれない。

## 勉強した(、触ってみた、調査した)プログラミング言語・ライブラリ等

技術の引き出しを増やす目的で色々と勉強するようにしてきたが、AIであっという間に解決できるようになってしまったので、勉強する必要性が薄れてしまった。勉強するよりも、AIを使って実際に作ってみる方が重要だと感じるようになった。

* [Processing](https://processing.org/): [VPython](https://vpython.org/)の代わりにJavaで科学計算結果の可視化をできないかと検討している。グラフの描画ができないのでJzy3dと併用かなと思う。
* [Jzy3d](http://www.jzy3d.org/): 3Dグラフの描画ができるライブラリ。

## 読書

振り返ってみると、それなりに読んでいた感じがするが、ほとんどが今年の前半に読んだ本で、後半はマイクロマウスの製作に夢中になってしまった。もう少し読書をしたかった。

### コンピュータ技術書

* [Domain Storytelling: A Collaborative, Visual, and Agile Way to Build Domain-Driven Software](https://learning.oreilly.com/library/view/domain-storytelling-a/9780137458974/): (Chapter 1, 2, 3, 4, 5, 6, 7)  
  Technology Radarで[紹介されていた](https://www.thoughtworks.com/radar/techniques/domain-storytelling)ので読んでみた。既存のシステムの全体把握にはEvent Stormingが良いと思うが、全くの新規サービスを構築する場合は過去形で語るのは難しいのでDomain Storytellingの方が良さそう。
* [Effective Java 第3版](https://www.maruzen-publishing.co.jp/book/b10120153.html): (第1, 2, 3章)  
  今頃? と思われるかもしれないが、今頃読んでいる。Javaは長年使っているが、Effective Javaは読んだことがなかったので。
* [アーキテクチャモダナイゼーション 組織とビジネスの未来を設計する](https://amzn.asia/d/0hox0Nlb): (読了)  
  ソフトウェアのアーキテクチャを改善するための方法論の本ではあるが、組織の構造やビジネスの構造を改善も一緒に考える必要があることを説いている。アーキテクチャの改善は、組織の構造やビジネスの構造の改善とセットで考える必要があることを改めて認識させられた。5年前にこの本があれば、もっと良いアーキテクチャを作れたのではないかと思う。
* [LLMの原理、RAG・エージェント開発から読み解く コンテキストエンジニアリング](https://gihyo.jp/book/2026/978-4-297-15419-6): (第1, 2, 3, 4, 5章; 読了)
  LLMの回答やタスクの性能を向上させるためには、どのようにLLMに渡すコンテキストを設計すれば良いのか、ということをLLMの原理やRAGについての説明を交えて解説している本。LLMの原理については、Transformerの説明から始まって、Attentionの説明やLLMの学習方法の説明などが丁寧にされている。LLMの仕組みについて良く理解せずに開発をしてきて、大きなタスクを実装しようとして行き詰った人にはお勧めの本。逆に、LLMやRAGの仕組みについてある程度理解している人には、物足りない内容かもしれない。
* [実践 AIエージェント開発 ― マルチエージェントシステムの設計と実装](https://www.oreilly.co.jp/books/9784814401598/): (第1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13章; 読了)  
  [Spring AI](https://amzn.asia/d/08TYpmZw)を使ってみてLLMを使ったワークフローの構築まではできたが、マルチエージェントシステムの設計や実装についてはまだまだ勉強が必要だと感じた。AIエージェントの設計や実装について、もう少し体系的に学びたいと思って読んでみたが、概念的は説明が多く、実装の具体的な方法についてはあまり詳しく説明されていなかった。AIエージェントの設計や実装について、もう少し具体的な方法を知りたいと思っている人には、物足りない内容かもしれない。
* [Computational Quantum Mechanics](https://link.springer.com/book/10.1007/978-3-319-99930-2): (第1, 2, 3, 4章)  
  [初学の編集者がわかるまで書き直した　基礎から鍛える量子力学](https://amzn.to/3YdEdtd)を読んでから、実際に量子力学の計算をプログラミングしてみたいと思って色々な日本語の本を探していたが、どれもしっくりこなくて、結局英語の本を読むことにした。
* [ゼロから作るDeep Learning ❻―LLM編](https://www.oreilly.co.jp/books/9784814401611/): (第1章)  
  昨年[つくりながら学ぶ！LLM 自作入門](https://book.mynavi.jp/ec/products/detail/id=146901)を読んだが、選好チューニングは扱っていなかったので、選好チューニングについて学ぶために読んでいる。
* [考える脳　考えるコンピューター](https://www.hayakawa-online.co.jp/shop/g/g0000614336/) (第1, 2, 3, 4, 5, 6, 7, 8章; 読了)  
  [AI QUEST](https://www.youtube.com/playlist?list=PLXqW0TzOy8AhnYJ3I_fW6iKihk74yBWZ4)で紹介されていたので読んでみた。原著が出版された年を考えると内容の正確さに驚く。

### 数学・科学系専門書

* [圏論の道案内 ～矢印でえがく数学の世界～ 数学への招待](https://amzn.to/3YqJtc3): (第1, 2, 3, 4章)  
  前に読んだ[はじめての圏論　ブンゲン先生の現代数学入門](https://amzn.to/44Urv5j)の続きとして読んでいる。4章までは圏論の基礎的な概念の説明が丁寧で分かりやすい。5章以降の説明はあまり丁寧ではないので、他の参考書をあたった方が良さそう。
* [みんなの圏論 ―演習中心アプローチ―](https://www.kyoritsu-pub.co.jp/book/b10003365.html): (読了)  
  色々と読む本が迷走していたが、これを腰を据えて読んでみた。何回か最初から読み返しているが、圏論の基礎的な概念を理解するのに役立っている。米田の補題も、なんとなくではあるが理解できた。
* [活躍する圏論 ―具体例からのアプローチ―](https://www.kyoritsu-pub.co.jp/book/b10025461.html): (第1, 2, 3, 4章)  
  『みんなの圏論』で分かりにくかった所が、具体的な例を使って説明されているので腹落ちしやすい。応用例を見ながら、プログラミングにおける圏論の考え方を理解するのに役立ちそう。

### その他専門書

* [恐れのない組織――「心理的安全性」が学習・イノベーション・成長をもたらす](https://eijipress.co.jp/products/2288): (第1, 2, 3, 4, 5, 6, 7, 8章; 読了)
  心理的安全性と仰々しい名前を付けているが、要は「風通しの良い組織」を作るための方法論である。アメリカの企業では上司が部下を首にする権利を持っていて、ある意味ではビッグモーターみたいに生殺与奪の権が上司に与えられている。そのため、部下が上司に対して意見を言いづらい状況が生まれやすい。日本の場合は解雇規制が厳しいため、上司が一方的に部下を首にすることは難しく、日本の法制度が日本の競争力を維持している面が良く分かる。
  アメリカでは小学校の頃からディベート教育等をしており、意見を言うことが奨励されるようになっている。でも、書籍では「でも、常識でしょう、誰とも絶対に衝突しちゃいけないなんてことは」と書かれており、アメリカの学校教育も無意味な努力をしていることが分かる。結局、社会に出てからも「空気を読む」ことが求められるのは日本もアメリカも同じである。
* [はじめての構造主義](https://www.kodansha.co.jp/book/products/0000146360): (読了)
  圏論を勉強していくなかで、圏論で重視されているものの一つに構造がある事が分かってきた。そういえば、現代思想の中で構造主義というのがあったなと思い、読んでみた。レビィ=ストロースの構造主義は、文化人類学の分野で、神話や婚姻などの文化的な現象を構造的に分析する方法論である。その中で群論の概念が使われていることが分かり、構造主義と圏論の関係性が少し見えてきた。
* [哲学マップ](https://www.chikumashobo.co.jp/product/9784480061829/): (読了)
  哲学の入門書。哲学の歴史を俯瞰することができる。名前を知っているだけの哲学者の思想の概要や歴史的な位置づけが分かった。
* [若い読者のための哲学史](https://www.subarusya.jp/book/b355621.html): (1, 2, 3, 4, 5, 6, 7, 8, 9)  
  Kindleで半額セールをしていたので購入。人物とその思想の概要について超簡単に説明されているだけの本なので、これで何かが分かったつもりになるのは危険な気がする。

### 小説等の一般書

* [ハイペリオン（上）](https://amzn.to/49vzEQv): 読了  
  それなりに面白いけど、期待していたほどではなかった。残り3巻もあると思うとちょっと気が重いので、別の本を読むことにする。
* [指輪物語1 旅の仲間](https://www.hyoronsha.co.jp/search/9784566023895/): (読了)  
  これまで指輪物語は映画でしか見たことがなかったので、原作を読んでみた。  