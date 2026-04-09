# Cloud service guidelines

Enterprise-oriented **cloud resource naming** and **governance** references for teams building on **Microsoft Azure** and **Amazon Web Services (AWS)**.

Consistent names and tags reduce operational friction: faster search in portals and CLIs, clearer ownership, better cost allocation, safer change management, and smoother automation (Infrastructure as Code, policies, and observability).

## Repository layout

| Path | Description |
|------|-------------|
| [Azure/README.md](Azure/README.md) | Azure entry point and links to full naming rules |
| [AWS/README.md](AWS/README.md) | AWS entry point and links to full naming rules |

## How to use these guidelines

1. Choose the folder for your cloud provider and read the canonical **`naming-conventions.md`** file.
2. Adopt a **small set of mandatory tags** (or tag keys) across subscriptions or accounts so finance, security, and platform teams can scale governance.
3. **Standardize abbreviations** for environment (`dev`, `test`, `prod`), region short codes, and application or service identifiers—document exceptions when a service’s platform limits force a different shape.
4. Treat names as **human- and CLI-friendly identifiers**; use tags for **policy, billing, and inventory** at enterprise scale.

## Cross-cutting themes

- **Environment codes:** Use stable, short values (for example `dev`, `test`, `stg`, `prod`) and avoid synonyms for the same stage.
- **Workload identity:** One primary application or service identifier per major stack; align with CMDB or service catalog names where they exist.
- **Regions:** Prefer provider-native region names (`eastus`, `eu-west-1`) or an approved abbreviation table so names stay parseable.
- **Ownership and cost:** Prefer tags such as `Owner`, `ManagedBy`, `CostCenter`, and `Application` (or your org’s standard equivalents) for showback and chargeback.
- **Exceptions:** When a platform rule conflicts with this document (length, character set, global uniqueness), follow the provider rule and **record the exception** in your workload design or in a short addendum.
- **Review:** Revisit naming and tagging once per year or after major org changes (mergers, new regions, new landing zones).

## Attribution

Azure naming patterns in this repository are **aligned with** an internal *Cloud Resources Naming Specification* (Confluence). AWS content follows the same enterprise goals—consistency, tag-first governance, and service-aware constraints—with patterns tailored to AWS naming rules.

## Contributing

Propose changes via pull request. Keep edits **normative** (clear format + example) and **scoped** (one concern per change when possible).
