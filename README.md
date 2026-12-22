# Keiju Fukuda (福田 圭樹)

広島大学 情報科学部 情報科学科 3年（2028年卒業予定）  
大学で統計学・機械学習を学びながら、AIエンジニアリングの実装に取り組んでいます。

---

## Featured Repositories（公開リポジトリ）

### 1. [smart-campus-dx](https://github.com/dokushin/smart-campus-dx)
- **概要**：大学の空き教室「検索・予約」アプリの提案・発表資料（ServiceNowを活用したスマートキャンパスDX）
- **背景**：ServiceNow Academic Program（2026年3月〜9月）最終課題の3日間ハッカソン（5人チーム）で進行役を担当。デモ内容・発表ともに高い評価を獲得。
- **補足**：開発環境はServiceNowから提供されたもので、アプリ本体は公開できないため、発表資料のみを掲載しています。

### 2. [GCI_final](https://github.com/dokushin/GCI_final)
- **概要**：AI離職予測モデル（LightGBM）を用いた人材定着・採用最適化プログラムの提案
- **背景**：東京大学 松尾・岩澤研究室「GCI（AI・データサイエンス基礎講座）2026 Summer」最終課題。

### 3. [lecture-ai-engineering-2026](https://github.com/dokushin/lecture-ai-engineering-2026)
- **概要**：東京大学 松尾・岩澤研究室「AIエンジニアリング実践講座」の演習・宿題リポジトリ（公式リポジトリよりFork）。講座の教材アプリ（講義資料をもとに答えるAI）を土台に、機能の追加と検証に取り組んでいます。
- **見かた**：`main` は講座の元のコードです。自分が追加・変更した部分は回ごとのブランチ（`lec01`〜`lec09`）にあり、下の「差分を見る」から確認できます（第2・7・9回はコードの変更はなく、実験・検証の記録です）。

**宿題で取り組んだ主な機能**

宿題は「基礎・実装・発展」から1つを選ぶ形式で、いずれも「実装」です。作る機能は講座の課題に沿ったもので、実装と動作確認、結果の比較を行いました。

| 機能 | 内容 | コード |
| :--- | :--- | :---: |
| **前後のページも渡す検索**<br>（第5回・RAG） | 1ページ単位の検索では文脈が途切れるため、見つかったページの前後も重複なくAIに渡す関数を実装。テストも作成し、回答とトークン数の変化を比較 | [差分を見る](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec05) |
| **出典ページの自動チェック**<br>（第8回・品質ゲート） | 回答に書かれた出典ページが、実際の検索結果に含まれるかを判定するルールを追加。AIを使わず、正規表現と集合の比較で判定 | [差分を見る](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec08) |
| **人の承認を挟むツール実行**<br>（第3回・AIエージェント） | AIがファイルを保存する前に、人に確認を求める処理を実装。断られた場合も止まらず、その結果をAIに伝えて会話を続行 | [差分を見る](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec03) |

<details>
<summary><strong>各回の実装・検証の詳細を見る（第1回〜第9回、回の名前から差分へ移動できます）</strong></summary>

| 回 | テーマ / 技術 | 主な実装・検証内容と結果 |
| :---: | :--- | :--- |
| [**第1回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec01) | LLM呼び出し<br>（Gemini API） | ・`app/ask.py` を改修し入出力トークン数を表示<br>・講座固有の質問を2モデル×3回で比較し、全6回不正解（上位モデルのほうが、言い切る形の誤答が多かった） |
| [**第2回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec02) | LoRAファインチューニング<br>（Qwen3.5-0.8B） | ・JSON形式の出力を学習し、形式遵守率 `0.095 → 1.000`・正答率 `0 → 0.905` に改善（評価21問）<br>・学習率を `2e-4 → 2e-3` に上げると正答率が `0.714` に低下。最終lossはほぼ同じだったため、汎化が悪くなったと考察（各1回の実行）<br>・ファインチューニングは形式をそろえる用途に向き、変わりやすい知識を扱う用途には不向きと整理 |
| [**第3回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec03) | AIエージェント<br>（Pydantic AI） | ・確認問題生成ツール `make_quiz` を追加<br>・ファイル保存前に `[y/N]` で人の承認を求めるツール（Human-in-the-Loop）を実装。拒否時も停止せずモデルへ伝達する設計にした |
| [**第4回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec04) | 自動採点<br>（LLM-as-a-Judge） | ・評価基準（`rubric.md`）に方針を追記し、要確認を `1件 → 0件` に。一方で人の判定との不一致は `5件 → 7件` に増え、LLM採点の揺れを確認<br>・独自評価セット10件（通常4・例外6）を作成し、人の判定との一致率を確認。「形式チェックはコード、意味判断はLLM」の切り分けを整理 |
| [**第5回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec05) | RAG<br>（検索拡張生成） | ・4方式（全文・ベクトル・Tree・Graph）を比較し、ベクトル検索のコストは全文投入の約1/27（全文投入のみ対象資料が広いため参考値）<br>・ヒット前後1ページも返す `search_with_neighbors` とテストを実装。説明が詳しくなる一方、資料にない質問では入力トークンが約2.3倍に増えることを測定 |
| [**第6回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec06) | MCP<br>（外部ツール公開） | ・MCPサーバーを3つまで段階的に追加し、入力トークンが `715 → 2,230 → 11,249` と増えることを観察（質問は段階ごとに異なり、検索結果の分も含む）<br>・`make_quiz` をMCPサーバーのツールとして公開し、存在しない回指定時に有効一覧を返すよう改善（講座付属のテスト28件すべてパス） |
| [**第7回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec07) | AWSデプロイ<br>（Terraform） | ・Lambda / API Gateway / Cognito / CloudFront / Bedrock を用いた講座提供のチャットアプリを、Terraformで運営配布のAWSアカウントにデプロイ（36リソース）<br>・動作ログ・認証境界（未ログイン時401）・構成対応を整理し、月2万回利用時のAIモデル利用料を月約 $1.38 と試算（Lambdaなど他の費用は含まない） |
| [**第8回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec08) | 品質ゲート<br>（MLflow） | ・出典の指示を1行消すと品質ゲートが不合格にすることを演習で確認し、runの比較とトレースから原因を切り分け<br>・回答中の「第N回・PDF p.N」が実検索結果に含まれるかを正規表現と集合の包含判定で検証するルールを追加し、検索結果にないページ番号を検出できることを確認 |
| [**第9回**](https://github.com/dokushin/lecture-ai-engineering-2026/compare/main...lec09) | チャットボット改善<br>（open-quri） | ・システムプロンプトに1文を足し、前後3回ずつ比較。教材外の内容に「一般知識」と明記されるようになった一方、正答できるかは検索ツールの選択に左右された<br>・12問を評価（○5・△6・×1）し、失敗7件の原因がすべて検索段階にあると分類 |

</details>

---

## Skills
- **Main**：Python
- **Tools / Learning**：Git, Docker（学習中）
- **Coursework**：C, Java, SQL

## Programs & Internships
- **2026.10 – Present**：東京大学 松尾・岩澤研究室「AIエンジニアリング実践講座」受講中
- **2026.09**：アオラナウ株式会社 5daysインターンシップ参加（ServiceNow SDK・Claude Codeを用いたATF自動テスト実装の非IT部門向けハンズオン企画・実施）
- **2026.03 – 2026.09**：ServiceNow Academic Program 参加
- **2026 Summer**：東京大学 松尾・岩澤研究室「GCI（AI・データサイエンス基礎講座）」修了
