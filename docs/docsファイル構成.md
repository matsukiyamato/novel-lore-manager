docs/
├── requirements/
│   └── trial-requirements-v4.9.md
├── technology/
│   ├── technology-selection.md
│   └── adr/
├── basic-design/
│   ├── basic-design.md
│   ├── architecture/
│   ├── functional/
│   ├── ui/
│   ├── data/
│   ├── interface/
│   ├── security/
│   └── recovery/
├── detailed-design/
├── tests/
│   ├── poc-plan.md
│   └── acceptance-criteria.md
└── release/
    ├── distribution-design.md
    └── licenses.md

基本設計書の作成手順：

1. 基本設計書の骨子
2. 要求トレーサビリティ
3. システム構成図・機能構成図
4. データ管理方針書・データフロー図
5. ER図・論理データ設計書
6. ファイルバージョン管理設計書
7. 保存・復元状態遷移図
8. 障害復旧設計書・シーケンス図
9. 技術検証計画書・Poc
10. テーブル設計書・テーブル定義書
11. バックアップ・アーカイブ・取り込み設計書
12. Quick Recall・検索・内部リンク設計書
13. API/IPC設計書。セキュリティ設計書
14. 画面基本設計書・画面遷移図・UI/UX設計
15. 非機能設計・テスト計画・windows配布設計
16. 基本設計書v1.0の統合・レビュー

この順序は推奨する依存関係です。手順9のPoCは、手順5〜8の設計と一部並行して実施し、検証結果で設計を修正します。

