# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | False |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | False |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: BQ_LOCATION, DATA_CAT_TAGS, DF_KMS_KEY, DRP_BQ, DRP_GCS, DRP_PRJ, DRP_PS, DWH_CONFIDENTIAL_BQ_DATASET, DWH_CONFIDENTIAL_GCS, DWH_CONFIDENTIAL_PRJ, DWH_CURATED_BQ_DATASET, DWH_CURATED_GCS, DWH_CURATED_PRJ, DWH_LAND_BQ_DATASET, DWH_LAND_GCS, DWH_LAND_PRJ, DWH_PLG_BQ_DATASET, DWH_PLG_GCS, DWH_PLG_PRJ, GCP_PROJECT, GCP_REGION, LOD_GCS_STAGING, LOD_NET_SUBNET, LOD_NET_VPC, LOD_PRJ, LOD_SA_DF, MONITORED_PROJECTS_LIST, MONITORING_PROJECT_ID, ORC_GCS, ORC_PRJ, ORGANIZATION_ID, PROJECT_ID, TERRAFORM, TRF_GCS_STAGING, TRF_NET_SUBNET, TRF_NET_VPC, TRF_PRJ, TRF_SA_BQ, TRF_SA_DF. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
- Possible hardcoded secret (triage)
