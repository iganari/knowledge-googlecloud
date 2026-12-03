# Organization に付与するおすすめ IAM ロール

## 概要

本ドキュメントは、Google Cloud の Organization（組織）ノードに付与する IAM ロールを、独自に定義した「ロールグループ」として整理したものです。

ロールグループを組み合わせることで、ユーザーごとに必要なロールの全体像を構成できます。

## 判断基準

ロールグループの定義では、次の基準を採用します。優先度は上から順に高くなります。

| 優先度 | 基準 | 内容 |
|:--|:--|:--|
| 1 | 事前定義ロールのみを使用する | カスタムロールは使用しません。Google Cloud が管理する事前定義ロールのみで構成します。 |
| 2 | 最小権限の原則を守る | 用途に必要な権限のみを含むロールを選択します。権限が広いロールは、必要性が明確な場合に限り採用します。 |
| 3 | ロールグループ間の重複を極力避ける | ロールグループ間でロールや権限が重ならないようにします。ただし、重複の回避よりも優先度 1 と 2 を優先します。 |

## 共通の前提

- 組織ノードに付与したロールは、配下のフォルダ、プロジェクト、リソースに継承されます。付与範囲が広くなるため、必要なユーザーにのみ付与します。
- 付与範囲を限定できる場合は、組織ではなく、フォルダ、プロジェクト、請求先アカウントなど、より下位のリソースに付与します。
- 基本ロール（Owner、Editor、Viewer など）は広範な権限を含むため、使用しません。
- 閲覧権限のみのロールであっても、閲覧できる情報には機密性の高いものが含まれます。付与対象は必要最小限にします。
- 公式ドキュメントで確認できない項目は、推測で記載せず `[TODO: 〇〇の確認要]` として残します。

## ロールグループの命名規則

| プレフィックス | 区分 | 内容 |
|:--|:--|:--|
| RG-VIEW | 閲覧系 | 組織内のリソースや設定を閲覧します。 |
| RG-BILL | 課金系 | 課金情報の閲覧や、請求先アカウントの管理を行います。 |
| RG-AUDIT | 監査系 | 監査ログ、ポリシー、セキュリティ検出結果を閲覧します。 |

## 閲覧系のロールグループ（RG-VIEW）

| グループ ID | グループ名 | ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|:--|:--|
| RG-VIEW-01 | 組織階層の閲覧 | Browser | roles/browser | 組織、フォルダ、プロジェクトの階層を閲覧します。プロジェクトの許可ポリシーも閲覧できます。プロジェクト内のリソースは閲覧できません。 | プロジェクト以上 | [リンク](https://cloud.google.com/resource-manager/docs/access-control-org) |
| RG-VIEW-02 | リソースの横断検索 | Cloud Asset Viewer | roles/cloudasset.viewer | 資産のメタデータを閲覧し、組織内のリソースを横断的に検索します。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/asset-inventory/docs/access-control) |
| RG-VIEW-02 | リソースの横断検索 | Service Usage Consumer | roles/serviceusage.serviceUsageConsumer | Cloud Asset Inventory の呼び出しに必要な `serviceusage.services.use` 権限を提供します。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/asset-inventory/docs/access-control) |
| RG-VIEW-03 | ネットワーク構成の閲覧 | Compute Network Viewer | roles/compute.networkViewer | Cloud VPN（VPN ゲートウェイとトンネル）、VPC ネットワーク、サブネット、ファイアウォール、Cloud Router、Cloud Interconnect の構成を読み取り専用で閲覧します。Shared VPC の設定は [TODO: テスト環境での閲覧可否の確認要] | インスタンス以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/compute) |
| RG-VIEW-04 | カスタムロールの閲覧 | Organization Role Viewer | roles/iam.organizationRoleViewer | 組織と配下のプロジェクトにあるカスタムロールを閲覧します。 | 組織 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/iam) |
| RG-VIEW-05 | クォータの閲覧 | Quota Viewer（Beta） | roles/servicemanagement.quotaViewer | サービスのクォータを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/servicemanagement) |
| RG-VIEW-06 | セキュリティ資産の閲覧 | Security Center Assets Viewer | roles/securitycenter.assetsViewer | Security Command Center の資産を閲覧します。検出結果は RG-AUDIT-05 で扱います。 | プロジェクト以上 | [リンク](https://docs.cloud.google.com/security-command-center/docs/access-control-org) |

### roles/browser と roles/viewer の違い

| 項目 | roles/browser（Browser） | roles/viewer（Viewer） |
|:--|:--|:--|
| 種類 | 事前定義ロール | 旧基本ロール（レガシー） |
| 閲覧できる範囲 | フォルダ、組織、プロジェクトの階層と、それらの許可ポリシー | すべてのサービスのリソースとその構成、データ（読み取りのみ） |
| リソースの内容 | 閲覧できません | 閲覧できます |
| 含まれる権限の規模 | 階層の閲覧に必要な少数の権限のみ | 数千の権限を含みます |
| IAM 条件の付与 | 公式ドキュメントで確認が必要です。[TODO: IAM 条件の対応確認要] | 旧基本ロールのため、IAM 条件を付けられません |
| 付与可能なリソース | プロジェクト以上 | [TODO: 付与可能なレベルの確認要] |
| 本ドキュメントでの扱い | RG-VIEW-01 として採用します | 採用しません（最小権限の原則に反するため） |

- Browser は、組織の階層を確認したいだけのユーザーに向いています。リソースの設定やデータは閲覧できないため、影響範囲が限定されます。
- Viewer は、組織内のすべてのサービスの情報を読めるため、組織ノードに付与すると影響範囲が非常に広くなります。
- Viewer の後継として、Reader（`roles/reader`）が公式ドキュメントで挙げられています。ただし、Reader もすべてのサービスに効く基本ロールのため、最小権限の原則から外れるため採用しません。
- 公式ドキュメントでは、基本ロールは本番環境では付与せず、より限定された事前定義ロールを使うことを推奨しています。

## 課金系のロールグループ（RG-BILL）

### 付与先の考え方

- 組織ノードに付与すると、その組織配下のすべての請求先アカウントとプロジェクトに権限が及びます。
- 請求先アカウントに付与すると、その請求先アカウントに対してのみ権限が及びます。最小権限の原則に基づき、対象の請求先アカウントが限定できる場合は、請求先アカウントへの付与を優先します。
- `roles/billing.creator` は組織にのみ付与できます。
- `roles/billing.projectManager` は組織、フォルダ、プロジェクトに付与できます。

| グループ ID | グループ名 | ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|:--|:--|
| RG-BILL-01 | 課金情報の閲覧 | Billing Account Viewer | roles/billing.viewer | 請求先アカウントのコスト情報、料金情報、支払い情報、取引を閲覧します。経理部門での利用を想定します。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-02 | 予算とコストの管理 | Billing Account Costs Manager | roles/billing.costsManager | 予算の作成と編集、コスト情報の閲覧とエクスポートを行います。料金情報は含まれず、プロジェクトの紐付けもできません。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-03 | プロジェクト別コストの閲覧 | Project Billing Costs Manager | roles/billing.projectCostsManager | プロジェクトのコスト閲覧権限と組み合わせて、そのプロジェクトに関する課金情報を閲覧します。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-04 | プロジェクトと請求先の紐付け | Billing Account User | roles/billing.user | Project Creator または Project Billing Manager と組み合わせて、プロジェクトを請求先アカウントに紐付けます。権限は限定的です。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-04 | プロジェクトと請求先の紐付け | Project Billing Manager | roles/billing.projectManager | Billing Account User と組み合わせて、プロジェクトの請求先の紐付けと解除を行います。リソースへのアクセス権は付与されません。 | 組織、フォルダ、プロジェクト | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-05 | 請求先アカウントの作成 | Billing Account Creator | roles/billing.creator | 組織の配下に請求先アカウントを新規作成します。 | 組織 | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |
| RG-BILL-06 | 請求先アカウントの管理（高権限） | Billing Account Administrator | roles/billing.admin | 請求先アカウントの全般を管理します。支払い方法の変更や、請求先アカウントへのロール付与も行えるため、付与は必要最小限にします。 | 組織、請求先アカウント | [リンク](https://cloud.google.com/billing/docs/how-to/billing-access) |

## 監査系のロールグループ（RG-AUDIT）

| グループ ID | グループ名 | ロール名 | ロール ID | 主な用途 | 付与可能なリソース | 公式ドキュメント |
|:--|:--|:--|:--|:--|:--|:--|
| RG-AUDIT-01 | ログの閲覧 | Logs Viewer | roles/logging.viewer | `_Required` バケットと `_Default` バケットのログを閲覧します。データアクセス監査ログは含まれません。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| RG-AUDIT-02 | プライベートログの閲覧 | Private Logs Viewer | roles/logging.privateLogViewer | Logs Viewer の権限に加えて、データアクセス監査ログなどのプライベートログを閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/logging/docs/access-control) |
| RG-AUDIT-03 | 組織ポリシーの閲覧 | Organization Policy Viewer | roles/orgpolicy.policyViewer | 組織のポリシー（制約）の設定内容を閲覧します。 | プロジェクト以上 | [リンク](https://cloud.google.com/iam/docs/roles-permissions/orgpolicy) |
| RG-AUDIT-04 | アクセスポリシーの閲覧 | Access Context Manager Reader | roles/accesscontextmanager.policyReader | アクセスポリシーを読み取り専用で閲覧します。組織レベルのアクセスポリシーを対象とします。 | 組織 | [リンク](https://cloud.google.com/access-context-manager/docs/access-control) |
| RG-AUDIT-04 | アクセスポリシーの閲覧 | Organization Viewer | roles/resourcemanager.organizationViewer | Google Cloud コンソールで Access Context Manager を操作するために必要です。 | 組織 | [リンク](https://cloud.google.com/access-context-manager/docs/access-control) |
| RG-AUDIT-05 | セキュリティ検出結果の閲覧 | Security Center Findings Viewer | roles/securitycenter.findingsViewer | Security Command Center の検出結果を閲覧します。 | 組織、フォルダ、プロジェクト | [リンク](https://docs.cloud.google.com/security-command-center/docs/access-control-org) |

## ロールグループの組み合わせ方

- 必要なロールグループを、ユーザー（または Google グループ）に対して組み合わせて付与します。
- 組み合わせたときに、不要なロールグループが含まれていないかを確認します。最小権限の原則に基づき、用途に必要なロールグループのみを選択します。
- 次のロールグループの組み合わせは、権限が重複します。

| 組み合わせ | 重複の内容 | 対応 |
|:--|:--|:--|
| RG-AUDIT-01 と RG-AUDIT-02 | Private Logs Viewer は Logs Viewer の権限を含みます。 | データアクセス監査ログが必要な場合は RG-AUDIT-02 のみを付与します。必要ない場合は RG-AUDIT-01 のみを付与します。 |
| RG-BILL-01 と RG-BILL-02 | コスト情報の閲覧に関する権限が一部重複します。 | 閲覧のみが必要な場合は RG-BILL-01 のみを付与します。予算管理も必要な場合に RG-BILL-02 を追加します。 |
| RG-BILL-06 と他の RG-BILL | Billing Account Administrator は、他の課金系ロールが持つ多くの権限を含みます。 | RG-BILL-06 を付与する場合は、他の RG-BILL の追加付与は原則として不要です。 |
| RG-VIEW-01 と RG-AUDIT-04 | Browser と Organization Viewer の双方が `resourcemanager.organizations.get` を含みます。 | 影響が小さいため、そのまま併用します。 |

## 採用していないロール

最小権限の原則と重複の回避に基づき、次のロールは採用していません。

| ロール ID | 採用していない理由 |
|:--|:--|
| roles/resourcemanager.folderViewer | Browser と階層の閲覧権限が重複するうえ、組織ポリシーや Essential Contacts の閲覧権限も含むためです。階層の閲覧は RG-VIEW-01 に集約します。 |
| roles/iam.securityReviewer | すべてのリソースと許可ポリシーを一覧表示できる広い権限を持ちます。IAM ポリシーの横断検索は Cloud Asset Viewer で行えるため、採用しません。 |
| roles/logging.configWriter | ログシンクやログバケットなどのログ設定を変更できるため、閲覧用途のロールグループには含めません。 |
| roles/compute.xpnAdmin | Shared VPC の設定を変更できる管理者ロールのため、閲覧系のロールグループには含めません。 |
| roles/securitycenter.adminViewer | 組織レベルで資産、検出結果、攻撃パスをすべて閲覧できるため、RG-VIEW-06 と RG-AUDIT-05 の権限と重複します。また、閲覧範囲が広くなるため採用しません。 |
| 基本ロール（Owner、Editor、Viewer など） | 広範な権限を含み、最小権限の原則に反するためです。roles/viewer と roles/browser の違いは、「roles/browser と roles/viewer の違い」を参照してください。 |

### 追加で確認するロール

- `roles/iam.securityAuditor` を監査系のロールグループの候補として検討します。[TODO: 権限内容と付与可能なリソースの確認要]

## 注意点

- 組織ノードへの付与は、配下のすべてのプロジェクトとリソースに影響します。付与前に、影響範囲を確認します。
- 課金系のロールグループは、組織ノードと請求先アカウントのどちらに付与するかで影響範囲が変わります。運用ルールとして、付与先を明確にします。
- `roles/logging.privateLogViewer`（RG-AUDIT-02）は、データアクセス監査ログなどの機密性の高いログを閲覧できます。付与対象は監査担当者に限定します。
- `roles/servicemanagement.quotaViewer`（RG-VIEW-05）は Beta のロールです。GA 後に内容が変わる可能性があるため、定期的に確認します。
- `roles/compute.networkViewer`（RG-VIEW-03）で Shared VPC の設定（ホストプロジェクトとサービスプロジェクトの紐付け）を閲覧できるかは、公式ドキュメントでは確認できていません。[TODO: テスト環境での閲覧可否の確認要]
- `roles/compute.networkViewer`（RG-VIEW-03）で VPN トンネルの読み取り結果に共有シークレット（Shared Secret）が含まれるかは、公式ドキュメントでは確認できていません。[TODO: 共有シークレットの閲覧可否の確認要]

## 変更履歴

| 日付 | 変更内容 | 変更背景 |
|:--|:--|:--|
| 2026-12-01 | 本ドキュメントを作り直し、独自定義のロールグループ（RG-VIEW、RG-BILL、RG-AUDIT）に再構成 | 既存の表が重複し、`TBD` の項目が多く残っていたため。また、ロールグループを組み合わせて、必要なロールの全体像を構成できるようにするため |
| 2026-12-01 | 判断基準として、事前定義ロールのみの使用と最小権限の原則を最優先とすることを明記 | ロールグループを選定する際の基準を明確にするため |
| 2026-12-01 | `roles/resourcemanager.browser` を `roles/browser` に修正 | 公式ドキュメントでのロール ID の記載に合わせるため |
| 2026-12-01 | `roles/reader` を削除 | 基本ロールは広範な権限を含むため、使用しないこととしたため |
| 2026-12-01 | `roles/resourcemanager.folderViewer` と `roles/iam.securityReviewer` を採用しないロールとして整理 | 最小権限の原則と、ロールグループ間の重複の回避に基づくため |
| 2026-12-01 | `roles/logging.privateLogViewer` を監査系のロールグループ（RG-AUDIT-02）に移動 | 監査ログを閲覧する用途に該当するため |
| 2026-12-01 | 課金系のロールグループ（RG-BILL）を追加 | 課金管理に特化したユーザーへの付与方針を明確にするため |
| 2026-12-01 | `roles/compute.networkViewer` の用途に Cloud VPN、VPC ネットワーク、サブネット、ファイアウォール、Cloud Router、Cloud Interconnect を明記し、Shared VPC の閲覧可否を `[TODO]` として追加 | ネットワーク構成の閲覧可否に関する問い合わせがあり、公式ドキュメントで確認できた範囲を明記するため |
| 2026-12-01 | ロールグループ RG-VIEW-06（セキュリティ資産の閲覧、`roles/securitycenter.assetsViewer`）を追加 | 追加候補のうち、閲覧系として採用することを選択したため |
| 2026-12-01 | `roles/securitycenter.adminViewer` を採用しないロールとして整理 | RG-VIEW-06 と RG-AUDIT-05 と権限が重複し、閲覧範囲も広くなるため |
| 2026-12-01 | 変更系のロールグループ（RG-PROJ-01、RG-FOLDER-01、RG-TAG-01、RG-AUDIT-06、RG-GOV-01、RG-NET-01）は今回は追加せず、提案に留める | 追加の是非を検討中のため。採用する場合は閲覧系と分けた区分（RG-MGMT）を設ける方針 |
| 2026-12-04 | 「roles/browser と roles/viewer の違い」の節を追加 | 閲覧系のロール選定で、roles/browser と roles/viewer の違いを確認できるようにするため |
| 2026-12-04 | 「roles/browser と roles/viewer の違い」の節に、後継の roles/reader を追記 | Viewer の後継として公式に挙げられているロールを明記し、採用しない理由（基本ロールであり最小権限の原則から外れること）を残すため |
