# Elasticsearch Role Auto-Updater

A Python tool for automating Elasticsearch role management across multiple clusters in a Cross-Cluster Search (CCS) environment.

## Features

### Index Pattern Management

| Feature | Remote Clusters | CCS Cluster |
|---------|-----------------|-------------|
| Inject patterns (`partial-*`, `restored-*`) | ✓ | ✓ |
| Inject `elastic-cloud-logs-*` | - | ✓ |
| Sync patterns from remote to CCS | - | ✓ |
| Remove subset patterns | ✓ | ✓ |
| Convert remote patterns to local | - | ✓ |

### Kibana Privilege Management (CCS Only)

| Feature | Description |
|---------|-------------|
| Add fine-grained privileges | Adds privileges for CSV/report generation without full `.all` access |
| Replace `space_read` | Converts to explicit fine-grained privileges |
| Skip `space_all` | Leaves entries with full access unchanged |
| Skip redundant privileges | Skips sub-privileges if `.all` or `.read` already exists |

## Installation

```bash
# Clone or download the scripts
# Install dependencies
pip install requests --break-system-packages
```

## Configuration

Create `es_clusters_config.json`:

```json
{
  "clusters": {
    "prod": {
      "url": "https://prod-elasticsearch:9200",
      "api_key": "YOUR_PROD_API_KEY",
      "verify_ssl": false,
      "description": "Production cluster"
    },
    "qa": {
      "url": "https://qa-elasticsearch:9200",
      "api_key": "YOUR_QA_API_KEY",
      "verify_ssl": false,
      "description": "QA cluster"
    },
    "ccs": {
      "url": "https://ccs-elasticsearch:9200",
      "kibana_url": "https://ccs-kibana:5601",
      "api_key": "YOUR_CCS_API_KEY",
      "verify_ssl": false,
      "description": "Cross-Cluster Search cluster"
    }
  },
  "defaults": {
    "remote_inject_patterns": ["partial-*", "restored-*"],
    "ccs_inject_patterns": ["partial-*", "restored-*", "elastic-cloud-logs-*"],
    "ccs_kibana_privileges": [
      "feature_discover.all",
      "feature_dashboard.all",
      "feature_visualize.all"
    ],
    "remote_clusters": ["prod", "qa"],
    "ccs_cluster": "ccs"
  }
}
```

### Configuration Options

| Field | Description |
|-------|-------------|
| `url` | Elasticsearch endpoint URL |
| `kibana_url` | Kibana endpoint URL (CCS only, for disabled feature detection) |
| `api_key` | API key for authentication |
| `verify_ssl` | Whether to verify SSL certificates |
| `remote_inject_patterns` | Patterns to inject into remote cluster roles |
| `ccs_inject_patterns` | Patterns to inject into CCS cluster roles |
| `ccs_kibana_privileges` | Kibana privileges to add to CCS roles |

## Usage

### Basic Commands

```bash
# Dry run for specific roles
python es_role_auto_update.py role1 role2 --dry-run

# Update specific roles
python es_role_auto_update.py role1 role2

# Update all matching roles across clusters
python es_role_auto_update.py --all-matching --dry-run

# Skip Kibana privilege updates
python es_role_auto_update.py role1 --skip-kibana-privileges

# Skip CCS cluster updates
python es_role_auto_update.py role1 --skip-ccs

# Skip remote cluster updates
python es_role_auto_update.py role1 --skip-remote

# Generate report
python es_role_auto_update.py --all-matching --dry-run --report updates.json
```

### Command-Line Options

| Option | Description |
|--------|-------------|
| `role_names` | Specific role names to update |
| `--all-matching` | Update all roles that exist in all clusters |
| `--dry-run` | Preview changes without applying |
| `--skip-ccs` | Skip CCS cluster updates |
| `--skip-remote` | Skip remote cluster updates |
| `--skip-kibana-privileges` | Skip Kibana privilege updates |
| `--continue-on-error` | Continue processing if a role update fails |
| `--report FILE` | Generate JSON report |
| `--config FILE` | Path to config file (default: `es_clusters_config.json`) |
| `--log-level` | Logging level (DEBUG, INFO, WARNING, ERROR) |

## How It Works

### 1. Index Pattern Injection

Adds missing patterns to role index permissions:

**Remote Clusters:**
```
Before: ['filebeat-*', 'metricbeat-*']
After:  ['filebeat-*', 'metricbeat-*', 'partial-*', 'restored-*']
```

**CCS Cluster:**
```
Before: ['filebeat-*']
After:  ['filebeat-*', 'partial-*', 'restored-*', 'elastic-cloud-logs-*']
```

### 2. Pattern Sync (Remote → CCS)

Syncs patterns from remote clusters to CCS:

```
Remote (prod): ['filebeat-*', 'metricbeat-*', 'apm-*']
Remote (qa):   ['filebeat-*', 'logs-*']
CCS Before:    ['filebeat-*']
CCS After:     ['filebeat-*', 'metricbeat-*', 'apm-*', 'logs-*']
```

### 3. Subset Pattern Cleanup

Removes patterns that are subsets of other patterns:

| Before | After | Removed |
|--------|-------|---------|
| `apm*`, `apm-*` | `apm*` | `apm-*` |
| `partial-*`, `partial-restored-*` | `partial-*` | `partial-restored-*` |
| `restored-*`, `restored-filebeat-*` | `restored-*` | `restored-filebeat-*` |
| `filebeat-*`, `filebeat-7*` | `filebeat-*` | `filebeat-7*` |

**Logic:** Pattern A is a subset of Pattern B if A's prefix starts with B's prefix (for `prefix*` patterns).

### 4. Remote Pattern Conversion (CCS Only)

Converts all remote index references to local patterns by stripping the cluster prefix:

| Remote Pattern | Converted To |
|----------------|--------------|
| `prod:filebeat-*` | `filebeat-*` |
| `*:logs-*` | `logs-*` |
| `qa:metricbeat-*` | `metricbeat-*` |
| `prod:traces-apm*,prod:logs-apm*` | `traces-apm*`, `logs-apm*` |

**Why?** After syncing patterns to CCS, remote references become redundant. Access to remote indices is granted through local patterns matching the same index names across clusters.

**Note:** If the local pattern already exists, no duplicate is added. The remote reference is always removed.

### 5. Kibana Privilege Updates (CCS Only)

#### Fine-Grained Privileges for CSV Generation

Instead of adding full `.all` privileges, the script adds specific fine-grained privileges to enable CSV report generation while maintaining minimal access:

**Discover privileges:**
- `feature_discover.minimal_read`
- `feature_discover.url_create`
- `feature_discover.store_search_session`
- `feature_discover.generate_report`

**Dashboard privileges:**
- `feature_dashboard.minimal_read`
- `feature_dashboard.url_create`
- `feature_dashboard.store_search_session`
- `feature_dashboard.generate_report`
- `feature_dashboard.download_csv_report`

**Visualize privileges:**
- `feature_visualize.minimal_read`
- `feature_visualize.url_create`
- `feature_visualize.generate_report`

**Other features (read access):**
- `feature_canvas.minimal_read`, `feature_canvas.generate_report`
- `feature_maps.read`, `feature_ml.read`, `feature_graph.read`
- `feature_dev_tools.read`, `feature_logs.read`, `feature_infrastructure.read`
- `feature_apm.read`, `feature_uptime.read`, `feature_savedObjectsManagement.read`
- `feature_savedObjectsTagging.all`

#### Skip Logic

The script intelligently skips adding privileges when higher-level access exists:

| Existing Privilege | Skipped Privileges |
|-------------------|-------------------|
| `feature_discover.all` | All `feature_discover.*` sub-privileges |
| `feature_dashboard.all` | All `feature_dashboard.*` sub-privileges |
| `feature_visualize.all` | All `feature_visualize.*` sub-privileges |
| `feature_X.read` | `feature_X.minimal_read` (redundant) |

#### Handling `space_read`

Entries with `space_read` are converted to explicit fine-grained privileges:

```
Before: ['space_read']
After:  ['feature_discover.minimal_read', 'feature_discover.url_create', 
         'feature_discover.store_search_session', 'feature_discover.generate_report',
         'feature_dashboard.minimal_read', ... (24 total)]
```

**Disabled Feature Detection:** If `kibana_url` is configured, the script queries the Kibana Spaces API to exclude disabled features from the replacement list.

#### Handling `space_all`

Entries with `space_all` are skipped entirely (already have full access).

## Order of Operations

### Remote Clusters
1. Add inject patterns (`partial-*`, `restored-*`)
2. Cleanup subset patterns
3. Update role via API

### CCS Cluster
1. Add inject patterns (`partial-*`, `restored-*`, `elastic-cloud-logs-*`)
2. Sync patterns from remote clusters
3. Convert remote patterns to local (strip cluster prefix)
4. Cleanup subset patterns
5. Update Kibana privileges
6. Update role via API

## Files

| File | Description |
|------|-------------|
| `es_role_auto_update.py` | Main script |
| `es_role_manager_utils.py` | Utility library with `ElasticsearchRoleManager` and `KibanaClient` |
| `es_clusters_config.json` | Cluster configuration |
| `README.md` | This documentation |
| `QUICKSTART.md` | Quick setup guide |
| `WORKFLOW.md` | Visual workflow diagrams |

## API Requirements

### Elasticsearch API Key Permissions

```json
{
  "cluster": ["manage_security"],
  "indices": [
    {
      "names": ["*"],
      "privileges": ["monitor"]
    }
  ]
}
```

### Kibana API Key Permissions

The same API key used for Elasticsearch should have access to Kibana APIs for:
- `GET /api/spaces/space/{space_id}` - Read space configurations

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Cluster connection fails | Script exits (or continues with `--continue-on-error`) |
| Role update fails | Logged and skipped (or exits without `--continue-on-error`) |
| Kibana API fails | Falls back to required privileges only for `space_read` replacement |
| Reserved role | Automatically skipped |

## Examples

### Example 1: Full Update with Dry Run

```bash
python es_role_auto_update.py --all-matching --dry-run --report preview.json
```

### Example 2: Update Specific Roles

```bash
python es_role_auto_update.py analyst_role developer_role --report update.json
```

### Example 3: Remote Clusters Only

```bash
python es_role_auto_update.py --all-matching --skip-ccs
```

### Example 4: CCS with Kibana Updates Only

```bash
python es_role_auto_update.py analyst_role --skip-remote
```

## Troubleshooting

### "Role definition is invalid" in Kibana

This usually means conflicting privileges. The script now handles:
- Removing superseded privileges when adding `.all`
- Filtering `transient_metadata` field
- Skipping `space_all` entries
- Converting `space_read` to explicit privileges

### Connection Timeouts

Check your cluster URLs and network connectivity. The script uses a 30-second timeout.

### SSL Certificate Errors

Set `verify_ssl: false` in the config for self-signed certificates.

## License

Internal use only.
