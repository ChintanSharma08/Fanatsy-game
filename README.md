# AEPS Settlement Flow

Scope: AEPS only, batch `AEPSAccounts`. MATM (`AEPSMATMBatch`) and Softmint (`SoftmintBatch`) flows are excluded.

Source: `/home/antariksha/Downloads/PTA_Core/ptaprod-aepsmatm-settlement` and related Kubernetes manifests in `/home/antariksha/Downloads/PTA_Core`.

## Flow at a glance

```mermaid
flowchart TD
    A["Kubernetes CronJob in namespace ptaprod-aepsmatm-settlement<br/>batchId=AEPSAccounts, appId=APPPTA"] --> B["POST http://pta-settlement-imps-ptaprod-transactions.apps.ptaprod.finopaymentbank.in/api/v1/settlement/pta"]
    B --> C["pta-settlement-imps<br/>namespace ptaprod-transactions, port 8080"]
    C --> D["Settlement rules<br/>kogito-settlementrules.ptaprod-settlement.svc:80/batch-config"]
    C --> E["EOD rules<br/>kogito-settlementrules.ptaprod-settlement.svc:80/eod-batch-config"]
    C --> F["CBS / Finacle single-leg settlement API<br/>CBS.Finacle.Enabled=false in config"]
    C --> G["MTA / transaction posting API<br/>post-transaction/api/v1/transaction"]
    C --> H["PostgreSQL post_transaction_v8<br/>settlement state and transaction legs"]
    G --> H
```

## Trigger

Every active AEPS settlement run is a Kubernetes CronJob in namespace `ptaprod-aepsmatm-settlement`, timezone `Asia/Kolkata`, using image `settlementsaeps-matm:2025-10-23-1`.

Common request:

```bash
curl --location 'http://pta-settlement-imps-ptaprod-transactions.apps.ptaprod.finopaymentbank.in/api/v1/settlement/pta' \
--header 'Content-Type: application/json' \
--data '{
  "batchId": "AEPSAccounts",
  "appId": "APPPTA",
  "userClass": "ptauser",
  "apiExecutionMode": true,
  "settlementOfTheDay": 1
}'
```

Representative source: `cronjobs/aepsaccountssettlement0505/aepsaccountssettlement0505_cronjob.yaml:24-32,46-48`.

## Active AEPS-only schedule

| Time (IST) | Cron | CronJob name |
|---:|---|---|
| 05:05 | `5 5 * * *` | `aepsaccountssettlement0505`, `aeps-matmsettlement0500` |
| 08:05 | `5 8 * * *` | `aeps-matmsettlement0800` |
| 08:25 | `25 8 * * *` | `aepsaccountssettlement0825` |
| 10:05 | `5 10 * * *` | `aepsaccountssettlement1005`, `aeps-matmsettlement1000` |
| 11:00 | `0 11 * * *` | `aeps-matmsettlement1100` |
| 11:25 | `25 11 * * *` | `aepsaccountssettlement1125` |
| 12:35 | `35 12 * * *` | `aepsaccountssettlement1235` |
| 13:25 | `25 13 * * *` | `aepsaccountssettlement1325` |
| 13:35 | `35 13 * * *` | `aeps-matmsettlement1330` |
| 14:40 | `40 14 * * *` | `aepsaccountssettlement1440` |
| 16:15 | `15 16 * * *` | `aepsaccountssettlement1615` |
| 16:40 | `40 16 * * *` | `aeps-matmsettlement1645` |
| 17:40 | `40 17 * * *` | `aepsaccountssettlement1740` |
| 18:30 | `30 18 * * *` | `aepsaccountssettlement1855` |
| 18:35 | `35 18 * * *` | `aeps-matmsettlement1830` |
| 19:35 | `35 19 * * *` | `aepsaccountssettlement1935` |
| 20:35 | `35 20 * * *` | `aepsaccountssettlement2035` |
| 21:05 | `5 21 * * *` | `aeps-matmsettlement2100` |
| 21:40 | `40 21 * * *` | `aepsaccountssettlement2140` |
| 22:19 | `19 22 * * *` | `aeps-matmsettlement2219` |
| 22:49 | `49 22 * * *` | `aepsaccountssettlement2249`, `aeps-matmsettlement2242` |

Notes:

- The `schedule:` field is authoritative; several CronJob names do not match their actual time (`aepsaccountssettlement1855` runs at 18:30, `aeps-matmsettlement2100` runs at 21:05).
- Duplicate jobs exist at 05:05, 10:05 and 22:49 with the same payload. `concurrencyPolicy: Forbid` is per CronJob and does not prevent two distinct CronJobs from starting at the same time.

## Downstream hops visible in configuration

| Hop | Target | Evidence |
|---|---|---|
| Settlement entrypoint | `pta-settlement-imps`, namespace `ptaprod-transactions`, port 8080 | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_service.yaml:4-21` |
| Batch rules | `http://kogito-settlementrules.ptaprod-settlement.svc:80/batch-config` | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_configmap.yaml:24` |
| EOD rules | `http://kogito-settlementrules.ptaprod-settlement.svc:80/eod-batch-config` | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_configmap.yaml:22` |
| CBS / Finacle | `http://finacle.apps.esbfinprod.finopaymentbank.in/esb/finacle/ptaplus/cbs/settlement/single-leg`; `CBS.Finacle.Enabled=false` | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_configmap.yaml:4,6,21` |
| MTA / posting | `http://microservice.apps.ptaprod.finopaymentbank.in/post-transaction/api/v1/transaction` | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_configmap.yaml:23` |
| State | PostgreSQL `post_transaction_v8` | `../ptaprod-transactions/pta-settlement-imps/pta-settlement-imps_configmap.yaml:29-33` |

## AEPS settlement component state

| Component | State | Evidence |
|---|---|---|
| `aeps-matmpartner-settlement` | Deployment `replicas: 0`; Service exists on 8080 | `aeps-matmpartner-settlement/aeps-matmpartner-settlement_deployment.yaml:8`; `aeps-matmpartner-settlement/aeps-matmpartner-settlement_service.yaml:14-19` |
| `kogito-matm-settlementrules` | Deployment `replicas: 1`; Service on 8080 | `kogito-matm-settlementrules/kogito-matm-settlementrules_deployment.yaml:10`; `kogito-matm-settlementrules/kogito-matm-settlementrules_service.yaml:14-19` |
| `pta-settlement-gl-balance` | Deployment `replicas: 1`; route port 8002 | `pta-settlement-gl-balance/pta-settlement-gl-balance_deployment.yaml:10,43-44,72-74` |

## Relevant AEPS config keys

From `aeps-matmpartner-settlement/aeps-matmpartner-settlement_configmap.yaml`:

- `settlementAppId: APPPTA` (line 90)
- `parallelBatchRunAllowed: true`, `allowedParallelBatchRunState: PTA_POSTING_SUCCEEDED` (lines 18, 55)
- `eodPostProcessingEnabled: true`, `cbsCommentEoDType: SETTLEMENTEOD` (lines 20, 24)
- `resetIFTSerialOnEOD: true` (line 86)
- `ptaSettlementTransCategory: SETTLEMENT`, `ptaSettlementTransReversalCategory: SETTLEMENT-REVERSAL` (lines 67-68)
- `partnerSettlementDebitTranType: CAW`, `partnerSettlementTranTypeForIFT: CAD`, `glSettlementTranTypeForIFT: MDR` (lines 44, 62, 64)
- Settlement IFT upload `IFT_Request`, response `IFT_Response/`, prefix `IFT_OVR_PTA_PTAAEPSMATMSETTLE_` (lines 93, 95-96)
- GL balance service `pta-settlement-gl-balance.ptaprod-aepsmatm-settlement.svc:8002` (line 9)
- Posting service `pta-posting.ptaprod-posting.svc:80/post-transaction/api/v1` (line 11)
- Reversal service `pta-reversal.ptaprod-transactions.svc:80/post-transaction/api/v1/transaction` (line 12)
- Status update service `pta-status-update.ptaprod-transactions.svc:80` (line 13)
- Restriction check `checkaccountrestrictions-jvm.ptaprod-rules.svc:80` (line 14)
- Duplicate check `getduplicate-jvm.ptaprod-transactions.svc:80` (line 7)

## Excluded from this flow

- All `*-v1` CronJobs using `batchId: AEPSMATMBatch` and `/api/v1/settlement/glbased/pta`.
- All `softmintbatch*` CronJobs using `batchId: SoftmintBatch`.
- Suspended CronJobs: `aeps-matmsettlement05`, `aeps-matmsettlement08`, `aeps-matmsettlement10`, `aeps-matmsettlement11jan`, `aeps-matmsettlement2158`.
- Active legacy CronJobs using old `/post-transaction/api/v1/aepsmatmsettlement/execute` with external `/tmp/payload1.json`: `aeps-matmsettlement11`, `aeps-matmsettlement08jan`.

## Limits of this document

- Kubernetes YAML shows configuration and service targets, not application code. The exact internal ordering, rule decisions, error handling and whether every configured downstream call executes for `AEPSAccounts` cannot be proven from these manifests alone.
- No Route/Ingress manifest in the repo confirms the external hostname-to-workload mapping beyond naming and config.
- Credential-like values present in the source YAML are intentionally not reproduced here.
