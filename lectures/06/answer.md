# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
　　　　　　　　　　　　（サーB－名も含む場合：glossary_search_glossary）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
　　・mcp_servers.jsonに、記載するのみで追加でサーバーにアクセスできるかつ、それを複数のエージェントで利用できるため、構築・管理面で楽になると感じた。
　　・mcp_servers.jsonに、記載するSeverの順番によっては、利用するサーバーが異なってくるのだろうか。
　　

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
