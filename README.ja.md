[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSecurity

**HCC のための独立したテスト、品質検証、サイバーセキュリティの作業領域です。**

## 概要

NextSecurity は全 HCC プロジェクト向けの NextLife の独立検証・セキュリティモジュールです。NextDeveloper が割り当てたテスト・セキュリティ専門担当の正本作業領域です。人、AI、両者の組み合わせが、承認範囲で機能・統合・回帰・性能・アクセシビリティ・セキュリティを評価します。テスト数だけではなく、人・権利・データとシステムの信頼性を守ることが目的です。

**状態：非公開の初期文書用ワークスペースです。稼働サービス、自動スキャン、本番アクセス、強制適用される承認手続き、検証済みの安全性を意味しません。**

## 基準とプロジェクト構成

- 正式なプロジェクト／モジュール ID ごとにルートディレクトリを一つ使います。承認済み評価の開始時に作成し、ここに登録します。以後の評価改訂も同じ場所を使い、テストの実行ごとに新設しません。
- [プロジェクト評価テンプレート](templates/ASSESSMENT.md) と [検証基準](STANDARDS.md) を使用します。ルート README は定義・基準・移動先の案内に使い、複数のプロジェクト記録を一つの報告にまとめません。
- 計画、承認されたテスト範囲、機密情報を除いた根拠の参照、発見事項、是正状況、テストした正確な改訂を記録します。機密性のある根拠は別途承認されたアクセス制限付き経路にのみ保管し、通常の Git 履歴には入れません。
- 実行可能テスト、修正、製品固有の設定は製品専用のリポジトリに置きます。NextSecurity からはテストした正確な成果物と結果にリンクし、製品のソースを複製しません。
- NextRoadmap は分析と計画、NextDeveloper は調整と割り当て、NextSecurity は承認範囲のテストと評価を担います。NextAudit は根拠と衝突を独立検証し、NextLog は運用イベントを記録し、NextMonitor はサービスの稼働状態を監視し、NextResult は実際の人への便益を評価します。決定権は人の承認者に残ります。

## 作業手順

HCC の基準と NextRoadmap の審査済み分析を読みます。テスト対象、アクセス権、データ制限、独立審査者、基準値、受入チェック、リスクを定義します。承認後にのみ実行します。正確な成果物の改訂、ツール、結果、限界、発見事項、是正を記録し、NextAudit に根拠を提供します。権利やセキュリティに重大な未解決リスクがあれば承認しません。自己承認や AI 審査後の自動公開は行いません。

## プロジェクト作業領域

まだ個別のプロジェクト評価は始まっていません。承認済みの評価ごとにテンプレートで専用ディレクトリを作成します。

## 共通ポリシー

[HCC セキュリティポリシー](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md) · [エンジニアリング基準](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) · [NextDeveloper](https://github.com/human-centered-computing/nextdeveloper).

英語版を正本とします。将来公開するソフトウェアは HCC による成果物ごとのライセンス審査に従い、組織所有のソフトウェアは既定で AGPL-3.0 を採用します。この非公開文書は公開やライセンス付与を意味しません。
