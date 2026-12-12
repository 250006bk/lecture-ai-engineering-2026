# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
    - STEP 1 の判定： 合格
    - STEP 2 の判定： 不合格
    - STEP 3 の判定： 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）： MLflow のベースラインと "出典の指示なし"　Run の `Compare` で、変更箇所が "Parameters" ブロックの `instructions_sha` のみだったことより、`app/agent.py` の `INSTRUCTIONS` から `- 根拠ごとに「第N回・PDF p.N」を付ける。資料に記載された例・誤答・過去の仕様を区別する。` の一文を消したこと
- 気づき・疑問： 以前の宿題で行った実験で `INSTRUCTIONS` の指示は影響力が薄い感触を得たが、今回は非常に濃く、その差が不思議です。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 基礎
- やったこと： 予備のモデル（gemini-3.1-flash-lite）で同じゲートを 3 回まわし、ベースラインと比べます。障害のときの切り替え先として使えるかを、記録をもとに判断します。コードは書きません
- 結果：
    - 切り替え先として使えるかの判断： 使える
    - 理由：
        - 3回とも合格 / ゲート通過（`pass_rate`）;
        - 1回あたりトークン数（`input_tokens`・`output_tokens`）・費用（`cost_usd`）若干低下;
        - 時間の差は `レート制限に達しました。1分ほど待ってから再実行してください。（30 秒待って再実行します）` によるもの;
    ```
    [条件] モデル gemini-3.1-flash-lite ／ 指示 b2ed35ab3429 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 830fce2（未コミットの変更あり）
    [段階0] テストを実行します（LLM を呼びません）
    28 passed in 6.04s
    ベースラインから変わったもの: モデル、指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
    [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
    --- 1 回目 ---
    lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・18.8 秒）
    lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・4.3 秒）
    lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.5 秒）
    --- 2 回目 ---
    lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.9 秒）
    lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・9.4 秒）
    lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.2 秒）
    --- 3 回目 ---
    lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
    レート制限に達しました。1分ほど待ってから再実行してください。（30 秒待って再実行します）
    lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.7 秒）
    lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・19.7 秒）
    [集計]
    退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
    出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
    検索エラーの割合: 0.00（ベースライン 0.00）
    1回の質問のモデル応答: 2.33（ベースライン 2.33）
    1回の質問の時間: 平均 7.4 秒・中央値 3.5 秒・最大 19.7 秒（ベースライン 平均 2.6 秒）
    [判定] 合格：退行ケースはすべて合格しました
    [run] MLflow に記録しました（experiment: lec08-gate ／ run: 予備モデル）
    画面で見るには、別のターミナルで次を実行します:
    uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
    2026/12/09 06:58:44 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
    ```
    - MLflow ブラウザ画面のベースラインと "予備モデル"　Run の `Compare`：
        - "Parameters" ブロック： （変更箇所は `model`, `model_version`, `repeat` の 3か所のみ）
            ||||
            |-|-|-|
            | embedding_model | gemini-embedding-001 (768次元) | gemini-embedding-001 (768次元) |
            | eval_set | data/eval/lec08_regression.jsonl v1 | data/eval/lec08_regression.jsonl v1 |
            | eval_set_sha | c30b872a05e2 | c30b872a05e2 |
            | git_commit | 830fce2 | 830fce2 |
            | git_dirty | True | True |
            | index_sha | 600d7a3633d8 | 600d7a3633d8 |
            | instructions_sha | b2ed35ab3429 | b2ed35ab3429 |
            | judge | ルール判定（LLM 採点なし） | ルール判定（LLM 採点なし） |
            | **model** | **gemini-3.1-flash-lite** | **gemini-3.5-flash-lite** |
            | **model_version** | **gemini-3.1-flash-lite** | **gemini-3.5-flash-lite** |
            | rag_top_k | 5 | 5 |
            | **repeat** | **3** | **1** |
            | tools_sha | 042f665fcd72 | 042f665fcd72 |
        - "Metrics" ブロック：
            ||||
            |-|-|-|
            | citation_rate | 1 | 1 |
            | citation_rate_std | 0 | NaN |
            | cost_usd | 0.012 | 0.006 |
            | expected_lecture_rate | 1 | 1 |
            | input_tokens | 33427 | 13630 |
            | latency_sec | 7.43 | 2.68 |
            | latency_sec_max | 19.66 | 3.52 |
            | latency_sec_median | 3.55 | 2.85 |
            | output_tokens | 2100 | 717 |
            | pass_rate | 1 | 1 |
            | pass_rate_std | 0 | NaN |
            | requests_per_question | 2.333 | 2.333 |
            | search_error_rate | 0 | 0 |
            | searches_per_question | 1 | 1.333 |
- 気づき・疑問： 用途とハーネス次第では、使用 LLM のグレードを落とすことも良い選択肢となることを改めて確認できました。

---
- 取り組んだレベル： 実装
- やったこと： ゲートにルールを 1 つ足します。回答に書いた「第N回・PDF p.N」のページが、その質問で検索したページに本当に含まれているか（検索していないページを出典にしていないか）を確かめるルールです
- 結果：
    1) `uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.52）', ['search_materials'], [], 2, {(2, 52)}))"`
        ```
        {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}        
        ```
    2) `uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"`
        ```
        {'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
        ```
    3) `uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加`
        ```
        [条件] モデル gemini-3.5-flash-lite ／ 指示 b2ed35ab3429 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 830fce2（未コミットの変更あり）
        [段階0] テストを実行します（LLM を呼びません）
        28 passed in 5.13s
        ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.6 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・2.2 秒）
        モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・3.1 秒）
        [集計]
        退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.33（ベースライン 2.33）
        1回の質問の時間: 平均 2.6 秒・中央値 2.6 秒・最大 3.1 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: ルールを追加）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/09 08:40:51 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
        ```
    4) `AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name 予備モデル`
        ```
        [条件] モデル gemini-3.1-flash-lite ／ 指示 b2ed35ab3429 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 830fce2（未コミットの変更あり）
        [段階0] テストを実行します（LLM を呼びません）
        28 passed in 5.09s
        ベースラインから変わったもの: モデル、指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
        [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
        --- 1 回目 ---
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・17.3 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・28.3 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・14.5 秒）
        --- 2 回目 ---
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・5.4 秒）
        モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・13.9 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・24.4 秒）
        --- 3 回目 ---
        lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・7.4 秒）
        lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・76.3 秒）
        lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 3 回・11.9 秒）
        [集計]
        退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
        出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
        検索エラーの割合: 0.00（ベースライン 0.00）
        1回の質問のモデル応答: 2.33（ベースライン 2.33）
        1回の質問の時間: 平均 22.2 秒・中央値 14.5 秒・最大 76.3 秒（ベースライン 平均 2.6 秒）
        [判定] 合格：退行ケースはすべて合格しました
        [run] MLflow に記録しました（experiment: lec08-gate ／ run: 予備モデル）
        画面で見るには、別のターミナルで次を実行します:
        uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
        2026/12/09 08:28:30 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
        ```
- 気づき・疑問： コード判定が可能な基準であれば、必要な項目全てをこの形でカバーし、ログを残しつつ自動ゲートにするイメージが少し具体的に湧いてきました。

---
- 取り組んだレベル： 発展
- やったこと： GitHub Actions で、PR を出すたびにゲートを自動で走らせます。わざと落ちる変更の PR を出し、PR の画面で止まることを確かめます
- 結果：
    - Actions の実行結果,
    - 段階0と段階1のそれぞれで、何が表示されたか：
        - `app/agent.py` の `INSTRUCTIONS` の "根拠ごとに「第N回・PDF p.N」を付ける。資料に記載された例・誤答・過去の仕様を区別する。" を消した時：
            - 段階 0
                ```
                ▶ Run uv run python -m app.gate --stage 0 --no-record
                [条件] モデル gemini-3.5-flash-lite ／ 指示 f8aed69ea99d ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 27feffb
                [段階0] テストを実行します（LLM を呼びません）
                28 passed, 1 warning in 2.10s
                ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
                [判定] 段階0は合格です（段階1は走らせていません）
                ```
            - 段階 1
                ```
                ▶ Run uv run python -m app.gate --no-record
                [条件] モデル gemini-3.5-flash-lite ／ 指示 f8aed69ea99d ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 27feffb
                [段階0] テストを実行します（LLM を呼びません）
                28 passed, 1 warning in 2.01s
                ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
                [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
                lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  出典のページ ✓  → 不合格（モデル応答 2 回・1.6 秒）
                    回答の冒頭: 第1回資料によると、AIエンジニアリングは以下の5つの工程の繰り返し（改善サイクル）として説明されています。  1. **問題設定**    - 入力と出力を決…
                lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  出典のページ ✓  → 不合格（モデル応答 2 回・1.6 秒）
                    回答の冒頭: 第2回の資料によると、LoRAでは以下のように固定するものと学習するものが分かれています。  * **固定するもの（学習しないもの）**：   * 元の重み（本…
                lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  出典のページ ✓  → 不合格（モデル応答 2 回・1.8 秒）
                    回答の冒頭: 第3回講義資料によると、エージェントのループの仕組みは以下のよう説明されています。  * **ツールの結果を自動的にモデルに入力する仕組み**   モデルが次の…
                [集計]
                退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
                出典付与率: 0.00（ベースライン 1.00 ± 0.00）
                検索エラーの割合: 0.00（ベースライン 0.00）
                1回の質問のモデル応答: 2.00（ベースライン 2.33）
                1回の質問の時間: 平均 1.7 秒・中央値 1.6 秒・最大 1.8 秒（ベースライン 平均 2.6 秒）
                [判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
                Error: Process completed with exit code 1.
                ```
        - `app/agent.py` の `INSTRUCTIONS` の "根拠ごとに「第N回・PDF p.N」を付ける。資料に記載された例・誤答・過去の仕様を区別する。" を戻した時 （`git revert --no-edit HEAD` → `git push` 後、GitHub 側が自動的に変わっていた）：
            - 段階 0： 消した時も問題なく合格だったので省略
            - 段階 1
                ```
                ▶ Run uv run python -m app.gate --no-record
                [条件] モデル gemini-3.5-flash-lite ／ 指示 b2ed35ab3429 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット d1a3ac1
                [段階0] テストを実行します（LLM を呼びません）
                28 passed, 1 warning in 1.96s
                ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
                [段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
                lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.8 秒）
                lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.8 秒）
                lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・1.5 秒）
                [集計]
                退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
                出典付与率: 1.00（ベースライン 1.00 ± 0.00）
                検索エラーの割合: 0.00（ベースライン 0.00）
                1回の質問のモデル応答: 2.00（ベースライン 2.33）
                1回の質問の時間: 平均 1.7 秒・中央値 1.8 秒・最大 1.8 秒（ベースライン 平均 2.6 秒）
                [判定] 合格：退行ケースはすべて合格しました
                ```
    - このゲートを、変更する側が書き換えられないようにするには、何が必要か：
        - `.github/CODEOWNERS` ファイルに承認者を入れ、ルール改変の試みをキャッチ・却下する;
        - GitHub の "Settings" → "Branches" で `main` 等の必要なブランチに対して "Require a pull request before merging" → "Require review from Code Owners"、"Require status checks to pass" 等の必要な機械的制約を加える;
- 気づき・疑問： "自動ゲート" や、それに対する自動改変リスクの制御方法のイメージが具体的に理解できました。
