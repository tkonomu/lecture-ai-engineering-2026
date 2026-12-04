# 第6回

## 宿題（基礎）

`lec06-start` から始めて、`app/mcp_server.py` に次の1行を追加しました。エージェント本体の `app/mcp_agent.py` と接続先の `app/mcp_servers.json` は変更していません。

```python
server.tool()(tools.get_lecture_summary)
```

`uv run python -m app.mcp_agent --list-tools` で比べると、変更前は `glossary_search_glossary` の1個、変更後は `glossary_get_lecture_summary` が加わって2個になりました。追加したツールの引数は `lecture`（整数）でした。

2026年12月4日に `gemini-3.5-flash-lite` で、次の質問を実行しました。

```bash
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
```

実際の呼び出しは次の通りでした。

```text
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[usage] 入力 1,264 tokens / 出力 261 tokens / モデル応答 2 回
```

ツールから第2回の要点が返り、回答にはファインチューニング、SFT、LoRA・QLoRA、Colabでの演習が挙げられました。ツール呼び出しは1回でした。`lec06-start` での変更後のテストは21件すべて通りました。

サーバーに1行足すだけで、エージェントの再起動時に新しいツールが見えるようになりました。接続先の設定と、サーバーが公開する機能は別に管理できることが分かりました。ツールを増やしたときは、一覧にあるかだけでなく、質問に合ったものが選ばれたかもトレースで確認したいです。
