# town-changelog-site — 街の便り

市町村の「先月」を、公開されているデータから毎月まとめる静的サイトです（安曇野市・松本市）。
このリポジトリは自動生成です。毎回1コミットで上書きされ、履歴は持ちません。データとその変化の履歴は
[town-changelog-data](https://github.com/yuya8696/town-changelog-data) にあります。

- 何を数えているか・出典・ライセンス: `about.html`（この数字について）
- `data/<市コード>.json` `data/digest.json`: 画面用の集計（国税庁・長野県などのデータを加工）
- `data/basemap_<市コード>.json`: 地図の下地と目印。© OpenStreetMap contributors、ODbL 1.0

市の公式サービスではありません。閉鎖などの変化は、特定の事業者への評価ではありません。
