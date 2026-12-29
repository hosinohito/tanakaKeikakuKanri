# tanakaKeikakuKanri

プロジェクト管理文書のひな形を管理する。

## 利用方法

[templates/](templates/) から必要な文書を対象プロジェクトのルートへコピーし、空欄を埋める。ファイル名は変更しない。既存文書がある場合は上書きせず、内容を照合して統合する。

## テンプレート一覧

| 文書 | 役割 |
|---|---|
| [AGENTS.md](templates/AGENTS.md) | 恒常的な作業規則 |
| [CURRENT_TASK.md](templates/CURRENT_TASK.md) | 現在の作業・再開地点 |
| [PROJECT_STATUS.md](templates/PROJECT_STATUS.md) | 全体のタスクと現況 |
| [ARCHITECTURE.md](templates/ARCHITECTURE.md) | 設計・実装構造（必要時） |
| [README.md](templates/README.md) | 開発者向け操作 |
| [SPEC.md](templates/SPEC.md) | 確定した製品仕様 |
| [REQUIREMENTS.md](templates/REQUIREMENTS.md) | 継続的な製品要求（必要時） |
| [MANUAL.md](templates/MANUAL.md) | 利用者向け操作（分離する場合） |
| [RESEARCH_REPORT.md](templates/RESEARCH_REPORT.md) | 外部調査（必要時） |
| [VALIDATION_REPORT.md](templates/VALIDATION_REPORT.md) | 検証条件・結果（必要時） |
| [RELEASE_NOTES.md](templates/RELEASE_NOTES.md) | 公開版・機能・変更（必要時） |
| [WORK_LOG.md](templates/WORK_LOG.md) | 作業・判断の履歴 |

ファイル名は英大文字、単語区切りにアンダースコア、拡張子は `.md` とする。番号・日本語の補足は付けない。

## このプロジェクト自身の管理

- [AGENTS.md](AGENTS.md)：このプロジェクトの恒常規則。
- 収集元一覧.csv、出典一覧.csv：原文書の出典・収集元（非公開情報を含むためローカルのみ）。
- [役割別一覧.csv](役割別一覧.csv)：テンプレートのファイル名・サイズ・ハッシュ。

上記はコピー対象に含めない。
