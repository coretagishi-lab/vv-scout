# Vぶい スカウト管理

スカウト兼マネージャーだけが使うページ（https://coretagishi-lab.github.io/vv-scout/ ）。Vぶいのサイトには置かない。

- 画面は `index.html` だけ。データはVぶいのデータベースの `scout_` の関数から読み書きする（中身は shinjin-vlab の `supabase/migrations/20261227_scout.sql`）。
- 許可リスト（scout_managers）に入っているGoogleメールの人だけが使える。追加は画面の「マネージャー」から（運営だけ）。
