# Organization に付与するおすすめ IAM ロール

## 概要

本ドキュメントは、Google Cloud の Organization（組織）ノードに付与する IAM ロールを、用途別に整理したものです。

用途は次の 3 つのパターンに分類します。

| パターン | 想定ユーザー | 概要 |
|:--|:--|:--|
| パターン1: 横断閲覧 | 組織全体の状況を把握するユーザー | 組織内のリソースを横断的に検索・閲覧します。変更権限は含みません。 |
| パターン2: 課金管理 | 課金管理に特化したユーザー | 請求先アカウントのコスト確認、予算管理、プロジェクトの請求先紐付けなどを行います。 |
| パターン3: 監査 | 監査に特化したユーザー | 監査ログ、組織ポリシー、セキュリティ検出結果などを閲覧します。 |

## 共通の前提

- 組織ノードに付与したロールは、配下のフォルダ、プロジェクト、リソースに継承されます。付与範囲が広くなるため、必要なユーザーにのみ付与します。
- 基本ロール（Owner、Editor、Viewer など）は広範な権限を含むため、本ドキュメントの推奨対象外とします。
- パターン1 のロールは、いずれも変更権限を含みません。ただし、閲覧できる情報には機密性の高いものが含まれるため、付与対象は必要最小限にします。
- 公式ドキュメントで確認できない項目は、推測で記載せず `[TODO: 〇〇の確認要]` として残します。

## パターン1: 組織全体の横断閲覧（読取専用）

組織内のリソース、階層、IAM 設定などを横断的に閲覧するためのロールです。

| ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|
| Organization Viewer | roles/resourcemanager.organizationViewer | 組織の属性を閲覧します。コンソールで Access Context Manager を操作する場合にも必要です。 | 組織 | [リンク](https://cloud.google.com/resource-manager/docs/access-control-org) |
| Folder Viewer | roles/resourcemanager.folderViewer | フォルダと、その配下のフォルダおよびプロジェクトを閲覧します。 | フォルダ以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/resourcemanager) |
| Browser | roles/browser | フォルダ、組織、プロジェクトの階層を閲覧します。プロジェクト内のリソースは閲覧できません。 | プロジェクト以上 | [リンク](https://cloud.google.com/resource-manager/docs/access-control-org) |
| Organization Role Viewer | roles/iam.organizationRoleViewer | 組織と配下のプロジェクトにあるカスタムロールを閲覧します。 | 組織 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/iam) |
| Security Reviewer | roles/iam.securityReviewer | すべてのリソースと、それに設定された許可ポリシーを一覧表示します。 | [TODO: 付与可能なレベルの確認要] | [リンク](https://cloud.google.com/iam/docs/roles-permissions/iam) |
| Cloud Asset Viewer | roles/cloudasset.viewer | 資産のメタデータを閲覧し、組織内のリソースを横断的に検索します。`roles/serviceusage.serviceUsageConsumer` と組み合わせて使用します。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/asset-inventory/docs/access-control) |
| Compute Network Viewer | roles/compute.networkViewer | ネットワークに関するリソースの構成を読み取り専用で閲覧します。 | インスタンス以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/compute) |
| Service Management Quota Viewer（Beta） | roles/servicemanagement.quotaViewer | サービスのクォータを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/servicemanagement) |

## パターン2: 課金管理

請求先アカウントのコスト情報の閲覧、予算管理、プロジェクトの請求先紐付けなどを行うためのロールです。

### 付与先の考え方

- 組織ノードに付与すると、その組織配下のすべての請求先アカウントとプロジェクトに権限が及びます。
- 請求先アカウントに付与すると、その請求先アカウントに対してのみ権限が及びます。
- 「付与可能なリソース」列に記載がないロールは、付与先として該当するレベルを選択できません。
  - `roles/billing.creator` は組織にのみ付与できます。
  - `roles/billing.projectManager` は組織、フォルダ、プロジェクトに付与できます。

| ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|
| Billing Account Viewer | roles/billing.viewer | 請求先アカウントのコスト情報、料金情報、支払い情報、取引を閲覧します。経理部門での利用を想定します。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Billing Account Costs Manager | roles/billing.costsManager | 予算の作成と編集、コスト情報の閲覧とエクスポートを行います。料金情報は含まれず、プロジェクトの紐付けもできません。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Project Billing Costs Manager | roles/billing.projectCostsManager | プロジェクトのコスト閲覧権限と組み合わせて、そのプロジェクトに関する課金情報を閲覧します。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Billing Account User | roles/billing.user | Project Creator または Project Billing Manager と組み合わせて、プロジェクトを請求先アカウントに紐付けます。権限は限定的です。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Project Billing Manager | roles/billing.projectManager | Billing Account User と組み合わせて、プロジェクトの請求先の紐付けと解除を行います。リソースへのアクセス権は付与されません。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Billing Account Creator | roles/billing.creator | 組織の配下に請求先アカウントを新規作成します。 | 組織 | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| Billing Account Administrator | roles/billing.admin | 請求先アカウントの全般を管理します。支払い方法の変更や、請求先アカウントへのロール付与も行えるため、付与は必要最小限にします。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |

## パターン3: 監査

監査ログ、組織ポリシー、セキュリティ検出結果、アクセスポリシーなどを閲覧するためのロールです。

| ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|
| Logs Viewer | roles/logging.viewer | `_Required` バケットと `_Default` バケットのログを閲覧します。データアクセス監査ログは含まれません。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| Private Logs Viewer | roles/logging.privateLogViewer | Logs Viewer の権限に加えて、データアクセス監査ログなどのプライベートログを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| Access Context Manager Reader | roles/accesscontextmanager.policyReader | アクセスポリシーを読み取り専用で閲覧します。組織レベルのアクセスポリシーを対象とします。 | 組織 | [リンク](https://cloud.google.com/access-context-manager/docs/access-control) |
| Organization Policy Viewer | roles/orgpolicy.policyViewer | 組織のポリシー（制約）の設定内容を閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/orgpolicy) |
| Security Center Findings Viewer | roles/securitycenter.findingsViewer | Security Command Center の検出結果を閲覧します。 | 組織、フォルダ、プロジェクト | [リンク](https://docs.cloud.google.com/security-command-center/docs/access-control-org) |

### パターン3 の補足

- `roles/logging.configWriter` は、ログシンクやログバケットなどのログ設定を変更できます。監査専任ユーザーの閲覧用途とは性質が異なるため、本パターンには含めません。
- `roles/iam.securityAuditor` を監査専任ロールの候補として検討します。[TODO: 権限内容と付与可能なリソースの確認要]

## パターン1とパターン3を兼ねるユーザー向けのロール一覧

組織全体の横断閲覧と監査の両方を担当するユーザーに付与するロールの一覧です。パターン1とパターン3のロールに重複はありません。

| 区分 | ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|:--|
| パターン1 | Organization Viewer | roles/resourcemanager.organizationViewer | 組織の属性を閲覧します。 | 組織 | [リンク](https://cloud.google.com/resource-manager/docs/access-control-org) |
| パターン1 | Folder Viewer | roles/resourcemanager.folderViewer | フォルダと、その配下のフォルダおよびプロジェクトを閲覧します。 | フォルダ以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/resourcemanager) |
| パターン1 | Browser | roles/browser | フォルダ、組織、プロジェクトの階層を閲覧します。プロジェクト内のリソースは閲覧できません。 | プロジェクト以上 | [リンク](https://cloud.google.com/resource-manager/docs/access-control-org) |
| パターン1 | Organization Role Viewer | roles/iam.organizationRoleViewer | 組織と配下のプロジェクトにあるカスタムロールを閲覧します。 | 組織 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/iam) |
| パターン1 | Security Reviewer | roles/iam.securityReviewer | すべてのリソースと、それに設定された許可ポリシーを一覧表示します。 | [TODO: 付与可能なレベルの確認要] | [リンク](https://cloud.google.com/iam/docs/roles-permissions/iam) |
| パターン1 | Cloud Asset Viewer | roles/cloudasset.viewer | 資産のメタデータを閲覧し、組織内のリソースを横断的に検索します。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/asset-inventory/docs/access-control) |
| パターン1 | Compute Network Viewer | roles/compute.networkViewer | ネットワークに関するリソースの構成を読み取り専用で閲覧します。 | インスタンス以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/compute) |
| パターン1 | Service Management Quota Viewer（Beta） | roles/servicemanagement.quotaViewer | サービスのクォータを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/servicemanagement) |
| パターン3 | Logs Viewer | roles/logging.viewer | `_Required` バケットと `_Default` バケットのログを閲覧します。データアクセス監査ログは含まれません。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| パターン3 | Private Logs Viewer | roles/logging.privateLogViewer | Logs Viewer の権限に加えて、データアクセス監査ログなどのプライベートログを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| パターン3 | Access Context Manager Reader | roles/accesscontextmanager.policyReader | アクセスポリシーを読み取り専用で閲覧します。組織レベルのアクセスポリシーを対象とします。 | 組織 | [リンク](https://cloud.google.com/access-context-manager/docs/access-control) |
| パターン3 | Organization Policy Viewer | roles/orgpolicy.policyViewer | 組織のポリシー（制約）の設定内容を閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/orgpolicy) |
| パターン3 | Security Center Findings Viewer | roles/securitycenter.findingsViewer | Security Command Center の検出結果を閲覧します。 | 組織、フォルダ、プロジェクト | [リンク](https://docs.cloud.google.com/security-command-center/docs/access-control-org) |

### 前提

- `roles/cloudasset.viewer` は、`roles/serviceusage.serviceUsageConsumer` と組み合わせて使用します。
- `roles/logging.privateLogViewer` は、データアクセス監査ログを閲覧する場合に必要です。付与対象は監査担当者に限定します。

## 注意点

- 組織ノードへの付与は、配下のすべてのプロジェクトとリソースに影響します。付与前に、影響範囲を確認します。
- 課金ロールは、組織ノードと請求先アカウントのどちらに付与するかで影響範囲が変わります。運用ルールとして、付与先を明確にします。
- `roles/logging.privateLogViewer` は、データアクセス監査ログなどの機密性の高いログを閲覧できます。付与対象は監査担当者に限定します。
- `roles/servicemanagement.quotaViewer` は Beta のロールです。GA 後に内容が変わる可能性があるため、定期的に確認します。

## 変更履歴

| 日付 | 変更内容 | 変更背景 |
|:--|:--|:--|
| 2026-12-01 | 本ドキュメントを作り直し、用途別のパターン1〜3に再構成 | 既存の表が重複し、`TBD` の項目が多く残っていたため |
| 2026-12-01 | `roles/resourcemanager.browser` を `roles/browser` に修正 | 公式ドキュメントでのロール ID の記載に合わせるため |
| 2026-12-01 | `roles/reader` を削除 | 基本ロールは広範な権限を含むため、推奨対象外としたため |
| 2026-12-01 | `roles/logging.privateLogViewer` をパターン3に移動 | 監査ログを閲覧する用途に該当するため |
| 2026-12-01 | 課金管理（パターン2）を追加 | 課金管理に特化したユーザーへの付与方針を明確にするため |
| 2026-12-01 | パターン1とパターン3を兼ねるユーザー向けのロール一覧を追加 | 横断閲覧と監査の両方を担当するユーザーのロールを一覧で確認できるようにするため |
