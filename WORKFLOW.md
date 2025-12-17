# Workflow Diagrams

Visual representation of the Elasticsearch Role Auto-Updater workflow.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ELASTICSEARCH ROLE AUTO-UPDATER                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CONFIGURATION                                   │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │ Remote Clusters │  │   CCS Cluster   │  │ Inject Patterns │             │
│  │  • prod         │  │  • url          │  │  • partial-*    │             │
│  │  • qa           │  │  • kibana_url   │  │  • restored-*   │             │
│  │  • dev          │  │  • api_key      │  │  • elastic-*    │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
┌───────────────────────────────┐     ┌───────────────────────────────────────┐
│       REMOTE CLUSTERS         │     │            CCS CLUSTER                 │
│                               │     │                                        │
│  1. Add inject patterns       │     │  1. Add inject patterns               │
│  2. Cleanup subset patterns   │     │  2. Sync patterns from remotes        │
│  3. Update via API            │     │  3. Cleanup subset patterns           │
│                               │     │  4. Remove remote patterns            │
│                               │     │  5. Update Kibana privileges          │
│                               │     │  6. Update via API                    │
└───────────────────────────────┘     └───────────────────────────────────────┘
```

## Remote Cluster Update Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                    REMOTE CLUSTER UPDATE FLOW                     │
└──────────────────────────────────────────────────────────────────┘

                         ┌─────────────┐
                         │  Get Role   │
                         └──────┬──────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  Current Index Names  │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ metricbeat-*    │  │
                    │  │ apm-*           │  │
                    │  │ apm*            │  │
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                                ▼
                ┌───────────────────────────────┐
                │  STEP 1: Add Inject Patterns  │
                │  + partial-*                  │
                │  + restored-*                 │
                └───────────────┬───────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  After Injection      │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ metricbeat-*    │  │
                    │  │ apm-*           │  │
                    │  │ apm*            │  │
                    │  │ partial-*       │◄─┼── NEW
                    │  │ restored-*      │◄─┼── NEW
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                                ▼
              ┌─────────────────────────────────┐
              │  STEP 2: Cleanup Subset Patterns │
              │                                 │
              │  apm-* is subset of apm*        │
              │  → Remove apm-*                 │
              └───────────────┬─────────────────┘
                              │
                              ▼
                    ┌───────────────────────┐
                    │  Final Patterns       │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ metricbeat-*    │  │
                    │  │ apm*            │  │  (apm-* removed)
                    │  │ partial-*       │  │
                    │  │ restored-*      │  │
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  STEP 3: Update Role  │
                    │  PUT /_security/role  │
                    └───────────────────────┘
```

## CCS Cluster Update Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                     CCS CLUSTER UPDATE FLOW                       │
└──────────────────────────────────────────────────────────────────┘

                         ┌─────────────┐
                         │  Get Role   │
                         └──────┬──────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  Current Index Names  │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ prod:filebeat-* │  │
                    │  │ qa:metricbeat-* │  │
                    │  │ *:logs-*        │  │
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                ┌───────────────┴───────────────┐
                ▼                               ▼
┌───────────────────────────┐   ┌───────────────────────────────┐
│  Remote Cluster Patterns  │   │  STEP 1: Add Inject Patterns  │
│  ┌─────────────────────┐  │   │  + partial-*                  │
│  │ prod: filebeat-*    │  │   │  + restored-*                 │
│  │       metricbeat-*  │  │   │  + elastic-cloud-logs-*       │
│  │       apm-*         │  │   └───────────────┬───────────────┘
│  │                     │  │                   │
│  │ qa:   filebeat-*    │  │                   │
│  │       metricbeat-*  │  │                   │
│  └─────────────────────┘  │                   │
└───────────────┬───────────┘                   │
                │                               │
                └───────────────┬───────────────┘
                                │
                                ▼
              ┌─────────────────────────────────┐
              │  STEP 2: Sync Remote Patterns   │
              │  + metricbeat-* (from remotes)  │
              │  + apm-* (from prod)            │
              └───────────────┬─────────────────┘
                              │
                              ▼
                    ┌───────────────────────┐
                    │  After Sync           │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ metricbeat-*    │◄─┼── SYNCED
                    │  │ apm-*           │◄─┼── SYNCED
                    │  │ partial-*       │  │
                    │  │ restored-*      │  │
                    │  │ elastic-cloud-* │  │
                    │  │ prod:filebeat-* │  │
                    │  │ qa:metricbeat-* │  │
                    │  │ *:logs-*        │  │
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                                ▼
             ┌──────────────────────────────────┐
             │  STEP 3: Convert Remote to Local │
             │                                  │
             │  prod:filebeat-* → filebeat-*    │
             │    (already exists, skip add)    │
             │                                  │
             │  qa:metricbeat-* → metricbeat-*  │
             │    (already exists, skip add)    │
             │                                  │
             │  *:logs-* → logs-*               │
             │    (ADD new local pattern)       │
             └───────────────┬──────────────────┘
                             │
                             ▼
                    ┌───────────────────────┐
                    │  After Conversion     │
                    │  ┌─────────────────┐  │
                    │  │ filebeat-*      │  │
                    │  │ metricbeat-*    │  │
                    │  │ apm-*           │  │
                    │  │ partial-*       │  │
                    │  │ restored-*      │  │
                    │  │ elastic-cloud-* │  │
                    │  │ logs-*          │◄─┼── CONVERTED
                    │  └─────────────────┘  │
                    └───────────┬───────────┘
                                │
                                ▼
              ┌─────────────────────────────────┐
              │  STEP 4: Cleanup Subset Patterns │
              │  (No subsets in this example)   │
              └───────────────┬─────────────────┘
                              │
                              ▼
              ┌─────────────────────────────────┐
              │  STEP 5: Update Kibana Privs    │
              │  (See Kibana Flow Below)        │
              └───────────────┬─────────────────┘
                              │
                              ▼
                    ┌───────────────────────┐
                    │  STEP 6: Update Role  │
                    │  PUT /_security/role  │
                    └───────────────────────┘
```

## Kibana Privilege Update Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                   KIBANA PRIVILEGE UPDATE FLOW                    │
└──────────────────────────────────────────────────────────────────┘

                    ┌───────────────────────┐
                    │  Current Kibana Apps  │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│   Entry 1     │       │   Entry 2     │       │   Entry 3     │
│ space:admin   │       │ space:users   │       │ space:viewer  │
│ ┌───────────┐ │       │ ┌───────────┐ │       │ ┌───────────┐ │
│ │ space_all │ │       │ │ space_read│ │       │ │ discover  │ │
│ └───────────┘ │       │ └───────────┘ │       │ │   .all    │ │
└───────┬───────┘       └───────┬───────┘       │ │ dashboard │ │
        │                       │               │ │   .read   │ │
        ▼                       ▼               │ └───────────┘ │
┌───────────────┐       ┌───────────────┐       └───────┬───────┘
│    SKIP       │       │   REPLACE     │               │
│ (full access) │       │  space_read   │               ▼
└───────────────┘       │  with fine-   │       ┌───────────────┐
                        │  grained      │       │    MERGE      │
                        │  privileges   │       │ Skip discover │
                        └───────┬───────┘       │ sub-privileges│
                                │               │ (has .all)    │
                                ▼               └───────┬───────┘
                        ┌───────────────┐               │
                        │ Query Kibana  │               │
                        │ Spaces API    │               │
                        │ for disabled  │               │
                        │ features      │               │
                        └───────┬───────┘               │
                                │                       │
                                ▼                       ▼
                        ┌───────────────┐       ┌───────────────┐
                        │   Result      │       │   Result      │
                        │ ┌───────────┐ │       │ ┌───────────┐ │
                        │ │ discover  │ │       │ │ discover  │ │
                        │ │.minimal_rd│ │       │ │   .all    │ │
                        │ │.url_create│ │       │ │ dashboard │ │
                        │ │.store_sess│ │       │ │.minimal_rd│ │
                        │ │.gen_report│ │       │ │.url_create│ │
                        │ │           │ │       │ │.download_ │ │
                        │ │ dashboard │ │       │ │ csv_report│ │
                        │ │.minimal_rd│ │       │ │           │ │
                        │ │.url_create│ │       │ │ visualize │ │
                        │ │.store_sess│ │       │ │.minimal_rd│ │
                        │ │.gen_report│ │       │ │.url_create│ │
                        │ │.download_ │ │       │ │.gen_report│ │
                        │ │ csv_report│ │       │ │           │ │
                        │ │           │ │       │ │ + others  │ │
                        │ │ + others  │ │       │ └───────────┘ │
                        │ └───────────┘ │       └───────────────┘
                        │ (24 total)    │
                        └───────────────┘


  Skip Logic Decision Tree:
  ┌─────────────────────────────────────────────────────────────────┐
  │                                                                 │
  │  For each privilege to add:                                     │
  │                                                                 │
  │  1. Does feature.all exist?                                     │
  │     YES → SKIP all sub-privileges for this feature              │
  │     NO  → Continue to step 2                                    │
  │                                                                 │
  │  2. Is this minimal_read AND feature.read exists?               │
  │     YES → SKIP (redundant)                                      │
  │     NO  → ADD privilege                                         │
  │                                                                 │
  └─────────────────────────────────────────────────────────────────┘


  Examples:
  ┌─────────────────────────┬──────────────────────┬─────────────────┐
  │ Existing                │ Attempting to Add    │ Result          │
  ├─────────────────────────┼──────────────────────┼─────────────────┤
  │ feature_discover.all    │ feature_discover.*   │ SKIP all        │
  │ feature_dashboard.all   │ feature_dashboard.*  │ SKIP all        │
  │ feature_visualize.all   │ feature_visualize.*  │ SKIP all        │
  │ feature_discover.read   │ feature_discover.    │ SKIP            │
  │                         │   minimal_read       │ (redundant)     │
  │ feature_discover.read   │ feature_discover.    │ ADD             │
  │                         │   generate_report    │                 │
  │ (nothing)               │ all privileges       │ ADD all 24      │
  └─────────────────────────┴──────────────────────┴─────────────────┘
```

## Subset Pattern Detection Logic

```
┌──────────────────────────────────────────────────────────────────┐
│                  SUBSET PATTERN DETECTION LOGIC                   │
└──────────────────────────────────────────────────────────────────┘

  Pattern A: "apm-*"              Pattern B: "apm*"
       │                               │
       ▼                               ▼
  ┌─────────┐                    ┌─────────┐
  │ Remove  │                    │ Remove  │
  │   '*'   │                    │   '*'   │
  └────┬────┘                    └────┬────┘
       │                               │
       ▼                               ▼
  Prefix: "apm-"                 Prefix: "apm"
       │                               │
       └───────────┬───────────────────┘
                   │
                   ▼
         ┌─────────────────────┐
         │ Does "apm-" start   │
         │ with "apm"?         │
         └──────────┬──────────┘
                    │
              ┌─────┴─────┐
              │    YES    │
              └─────┬─────┘
                    │
                    ▼
         ┌─────────────────────┐
         │  "apm-*" is SUBSET  │
         │  of "apm*"          │
         │                     │
         │  → Remove "apm-*"   │
         └─────────────────────┘


  Examples:
  ┌─────────────────────────┬──────────────────┬─────────────────┐
  │ Candidate               │ Potential Super  │ Is Subset?      │
  ├─────────────────────────┼──────────────────┼─────────────────┤
  │ apm-*                   │ apm*             │ YES (apm- > apm)│
  │ partial-restored-*      │ partial-*        │ YES             │
  │ restored-filebeat-*     │ restored-*       │ YES             │
  │ filebeat-7*             │ filebeat-*       │ YES             │
  │ logs-*                  │ filebeat-*       │ NO              │
  │ apm*                    │ apm-*            │ NO              │
  └─────────────────────────┴──────────────────┴─────────────────┘
```

## Remote Pattern Conversion Logic

```
┌──────────────────────────────────────────────────────────────────┐
│                  REMOTE PATTERN CONVERSION LOGIC                  │
└──────────────────────────────────────────────────────────────────┘

  ANY pattern with ':' is converted to local by stripping cluster prefix

  Remote Pattern: "prod:filebeat-*"
                         │
                         ▼
              ┌─────────────────────┐
              │ Extract base pattern│
              │ Split on ':'        │
              │ "filebeat-*"        │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Add to local if not │
              │ already present     │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ REMOVE remote       │
              │ "prod:filebeat-*"   │
              │                     │
              │ ADD local           │
              │ "filebeat-*"        │
              └─────────────────────┘


  Remote Pattern: "*:logs-*"
                         │
                         ▼
              ┌─────────────────────┐
              │ Extract base pattern│
              │ "logs-*"            │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ REMOVE remote       │
              │ "*:logs-*"          │
              │                     │
              │ ADD local           │
              │ "logs-*"            │
              └─────────────────────┘


  Comma-separated: "prod:traces-apm*,prod:logs-apm*"
                         │
                         ▼
              ┌─────────────────────┐
              │ Split by ','        │
              │ • prod:traces-apm*  │
              │ • prod:logs-apm*    │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Extract each base   │
              │ • traces-apm*       │
              │ • logs-apm*         │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ REMOVE remote       │
              │ ADD locals          │
              │ • traces-apm*       │
              │ • logs-apm*         │
              └─────────────────────┘


  Conversion Table:
  ┌─────────────────────────────────┬──────────────────────────────┐
  │ Remote Pattern                  │ Converted To                 │
  ├─────────────────────────────────┼──────────────────────────────┤
  │ prod:filebeat-*                 │ filebeat-*                   │
  │ *:logs-*                        │ logs-*                       │
  │ qa:metricbeat-*                 │ metricbeat-*                 │
  │ dev:apm-*                       │ apm-*                        │
  │ prod:traces-apm*,prod:logs-apm* │ traces-apm*, logs-apm*       │
  └─────────────────────────────────┴──────────────────────────────┘
```

## Complete Role Update Decision Tree

```
┌──────────────────────────────────────────────────────────────────┐
│                    ROLE UPDATE DECISION TREE                      │
└──────────────────────────────────────────────────────────────────┘

                         ┌─────────────┐
                         │  Get Role   │
                         └──────┬──────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │ Is role reserved?     │
                    └───────────┬───────────┘
                                │
                ┌───────────────┴───────────────┐
                │ YES                           │ NO
                ▼                               ▼
        ┌───────────────┐              ┌───────────────┐
        │ SKIP role     │              │ Continue      │
        └───────────────┘              └───────┬───────┘
                                               │
                                               ▼
                                   ┌───────────────────────┐
                                   │ Which cluster type?   │
                                   └───────────┬───────────┘
                                               │
                        ┌──────────────────────┴──────────────────────┐
                        │ REMOTE                                      │ CCS
                        ▼                                             ▼
            ┌───────────────────────┐                    ┌───────────────────────┐
            │ 1. Add inject patterns│                    │ 1. Add inject patterns│
            │ 2. Cleanup subsets    │                    │ 2. Sync from remotes  │
            │ 3. Update role        │                    │ 3. Convert remotes    │
            └───────────────────────┘                    │ 4. Cleanup subsets    │
                                                         │ 5. Update Kibana      │
                                                         │ 6. Update role        │
                                                         └───────────────────────┘
```

## Mermaid Diagrams

For tools that support Mermaid, here are equivalent diagrams:

### Main Flow

```mermaid
flowchart TD
    A[Start] --> B[Load Configuration]
    B --> C[Connect to Clusters]
    C --> D{Process Each Role}
    D --> E[Remote Clusters]
    D --> F[CCS Cluster]
    
    E --> E1[Add inject patterns]
    E1 --> E2[Cleanup subsets]
    E2 --> E3[Update role]
    
    F --> F1[Add inject patterns]
    F1 --> F2[Sync from remotes]
    F2 --> F3[Convert remote to local]
    F3 --> F4[Cleanup subsets]
    F4 --> F5[Update Kibana privs]
    F5 --> F6[Update role]
    
    E3 --> G[Next Role]
    F6 --> G
    G --> D
```

### Kibana Privilege Decision

```mermaid
flowchart TD
    A[Kibana Entry] --> B{Has space_all?}
    B -->|Yes| C[SKIP - Full access]
    B -->|No| D{Has space_read?}
    D -->|Yes| E[REPLACE with fine-grained]
    D -->|No| F[MERGE privileges]
    
    E --> G[Query Kibana API]
    G --> H{API Success?}
    H -->|Yes| I[Exclude disabled features]
    H -->|No| J[Use required only]
    
    I --> K[Build 24 privileges]
    J --> K
    
    F --> L{Has feature.all?}
    L -->|Yes| M[Skip sub-privileges for that feature]
    L -->|No| N{Has feature.read?}
    N -->|Yes| O[Skip minimal_read for that feature]
    N -->|No| P[Add all privileges]
    M --> Q[Add remaining privileges]
    O --> Q
    P --> Q
```

### Pattern Subset Detection

```mermaid
flowchart TD
    A[Pattern A, Pattern B] --> B{Both end with *?}
    B -->|No| C[Not Subset]
    B -->|Yes| D[Extract prefixes]
    D --> E{A prefix starts with B prefix?}
    E -->|No| C
    E -->|Yes| F{Same pattern?}
    F -->|Yes| C
    F -->|No| G[A is SUBSET of B]
```
