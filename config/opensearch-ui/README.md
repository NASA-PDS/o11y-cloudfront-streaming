# OpenSearch UI dashboards

Saved objects for the streaming index `pds-o11y-cloudfront-streaming-index-*`:

| File | Contents |
|---|---|
| `build_export.py` | Generator (Python stdlib only). Source of truth for the panels. |
| `export.ndjson` | Generated output: 1 index pattern, 40 visualizations, 2 dashboards. |

Object IDs are derived from fixed keys, so importing again with `overwrite=true` updates the
objects in place. Dashboard titles start with `[Realtime]` so they group together in the
dashboard list.

## Dashboards

**[Realtime] CloudFront Delivery Health** (last 24 hours, refreshes every minute)

| Panel | Shows |
|---|---|
| Traffic summary | Requests, data served (`sc-bytes`), unique client IPs |
| Server errors (5xx), Client errors (4xx) | Error counts for the time range |
| Time to first byte p95 | Latency headline |
| Requests over time by outcome | Stacked bars by `request_outcome`, fixed status colors |
| Outcome mix over time (%) | Share of success / redirect / client_error / server_error |
| Time to first byte percentiles | p50, p95, p99 over time |
| Edge result type over time | Share of `x-edge-result-type`; the `Hit` share is the cache hit ratio |
| Status codes, Edge response result type, Top edge locations | Breakdowns, with p95 TTFB per edge location |
| Top paths with 5xx / 4xx | `cs-uri-stem` and status for failing requests |
| Egress over time by edge result | Stacked data served; the `Miss` share is origin load |
| Requests over time by client IP | Top 10 IPs stacked; one dominant IP is a single-source scraper |
| Unique client IPs and ASNs over time | Rising IPs with flat ASNs points to one provider's network |
| Requests over time by country (%) | A new country taking a large share is a swarm signal |
| Likely automated requests over time | Missing user agent, scripted or bot user agent, no `Accept-Encoding` |
| Top clients, Top ASNs | Requests, unique paths, data served, ASN, and country per client |
| User agents by unique IPs | One user agent across many IPs is a distributed swarm |
| Most requested paths, Paths by data served | Re-download loops and the largest egress objects |
| CloudFront errors by detail | `x-edge-detailed-result-type` other than Hit, Miss, RefreshHit, OriginShieldHit |
| Blocked or throttled (403/429) over time | Protection firing |
| Time taken percentiles | p50, p95, p99 of request-to-last-byte |

**[Realtime] CloudFront Data Usage** (last 7 days)

| Panel | Shows |
|---|---|
| Usage filters | Drop-downs for data area, mission, collection, request type, country |
| Download summary | Downloads, data downloaded, unique downloaders (`is_download:true`) |
| Directory listings | Count of `request_type:directory_listing` |
| Data downloaded over time by data area | Stacked bytes by `data_area` |
| Request type mix | Donut of `request_type` |
| Top missions by data downloaded | Horizontal bars |
| Top collections, Top downloaded files | Downloads, bytes, unique IPs |
| Downloads by file type, Top countries, Top referrers | Breakdowns |
| Top browsed directories | `path_prefix` for directory listings |
| Top user agents, Top clients by data downloaded | Who is pulling data |

Notes:

- The bot, ASN, `time-taken`, and detailed-result panels need the 22-field log layout
  (`time-taken`, `x-edge-detailed-result-type`, `cs-accept-encoding`, `cs-headers-count`, `asn`).
  They stay empty for records ingested before that layout was deployed.
- The "automated requests" panel matches user agents with KQL wildcards on the analyzed `text`
  field (case-insensitive tokens). It is a heuristic: legitimate crawlers match `*bot*`, and
  a bot that sends a browser user agent does not match.
- Unique IP counts use the `cardinality` aggregation and are approximate.
- `mission` keeps the case from the URL or `prefix` parameter, so one mission can show up
  under two spellings (for example `THEMIS` and `themis`).
- String fields aggregate on their `.keyword` subfield. With the default dynamic mapping,
  that subfield skips values over 256 characters, so very long paths or user agents are
  left out of the "Top" tables.
- The index pattern formats `sc-bytes` as bytes and `time-to-first-byte` as a number with
  three decimal places (`0.000`); the value is in seconds, but no unit is shown.
- Data volume panels sum `sc-bytes`. The index pattern formats the sum as bytes, so each value
  shows its own unit (KB, MB, GB, or TB).

## Field mapping prerequisite

The panels assume the index's default dynamic mapping: string fields are `text` with a
`.keyword` subfield. Check this in OpenSearch UI **Dev Tools**:

```http
GET pds-o11y-cloudfront-streaming-index-*/_mapping/field/mission*,sc-bytes,asn,time-taken,is_download,@timestamp
```

Expect: `mission.keyword` of type `keyword`, `sc-bytes` and `asn` of type `long`, `time-taken`
of type `float`, `is_download` of type `boolean`, and `@timestamp` of type `date`. If an index template maps the strings as plain
`keyword` instead, regenerate with `--keyword-suffix ""`.

## Alerting monitors

`monitors/*.json` are OpenSearch Alerting query-level monitors that run every 5 minutes
against the streaming index:

| File | Fires when (severity) |
|---|---|
| `ingest-stalled.json` | No records in 15 minutes (1) |
| `server-error-rate.json` | 5xx is over 5% of at least 200 requests in 5 minutes (2) |
| `single-client-flood.json` | One IP makes over 3000 requests in 5 minutes (2) |
| `egress-spike.json` | Over 50 GB served in 5 minutes (2) |
| `asn-dominance.json` | One ASN sends over 60% of at least 2000 requests in 5 minutes (3) |
| `ttfb-p95-high.json` | p95 time to first byte over 2 s with at least 100 requests (3) |
| `blocked-or-throttled.json` | Over 500 requests answered 403 or 429 in 5 minutes (3) |

The thresholds are starting values, not measured baselines. Tune them against the dashboards
after a week of traffic. `asn-dominance.json` and the `asn` field need the 22-field log layout.

The monitors have no actions, so a trigger creates an alert in **Alerting** in OpenSearch UI
but sends nothing. To notify someone, create a channel under **Notifications** (Slack or a
custom webhook need only a URL; SNS or email need AWS setup), then add an entry to a
trigger's `actions` array that references the channel ID.

Create a monitor in OpenSearch UI **Dev Tools** on the domain's data source by pasting a
file's contents as the body:

```http
POST _plugins/_alerting/monitors
```

`POST` always creates a new monitor, so to change one, find its ID and replace it:

```http
GET _plugins/_alerting/monitors/_search
{"query": {"match_phrase": {"monitor.name": "5xx rate high"}}}

PUT _plugins/_alerting/monitors/<monitor-id>
```

Expect: `"_id"` in the response and the monitor listed under **Alerting** > **Monitors**.

## Regenerate

After changing `build_export.py`:

```bash
REPO_DIR="<path-to-this-checkout>"
python3 "${REPO_DIR}/config/opensearch-ui/build_export.py"
```

## Import with the UI

In the target workspace, open **Assets** (or **Dashboards management** > **Saved
objects**), choose **Import**, select `export.ndjson`, choose **Check for existing assets** >
**Automatically overwrite conflicts**, and select the data source named after the domain.

## Import with the script

The import script is `opensearch-ui-import` from
[o11y-cloudfront-batch](https://github.com/NASA-PDS/o11y-cloudfront-batch/blob/main/config/opensearch-ui/README.md#import-with-the-script),
which also documents its options and errors. It reads the application endpoint from AWS, finds
the data source in the workspace, signs each request with SigV4, shows the target, and asks
before it imports. The calling role must be a workspace collaborator with **Read and write**
or **Admin**.

1. Install the script in a virtual environment and sign in:

   ```bash
   BATCH_REF="main"
   PROFILE_NAME="<sso-profile>"

   pip install "pds-o11y-cloudfront-batch @ git+https://github.com/NASA-PDS/o11y-cloudfront-batch.git@${BATCH_REF}"
   aws sso login --profile "${PROFILE_NAME}"
   ```

2. Show the target without importing. Copy the workspace ID from the browser URL of the
   workspace, which looks like `https://<app-host>/w/<workspace-id>/app/...`:

   ```bash
   APP_NAME="<application_name from the venue's opensearch-ui/terragrunt.hcl>"
   WORKSPACE_ID="<workspace-id>"
   REPO_DIR="<path-to-this-checkout>"

   opensearch-ui-import --profile "${PROFILE_NAME}" --application-name "${APP_NAME}" \
     --workspace-id "${WORKSPACE_ID}" --export-file "${REPO_DIR}/config/opensearch-ui/export.ndjson" \
     --dry-run
   ```

   Expect: the application host, the workspace, the data source named after the domain, and
   the object counts of the export.

3. Import. Run the same command without `--dry-run`, and answer `y` at the prompt:

   ```bash
   opensearch-ui-import --profile "${PROFILE_NAME}" --application-name "${APP_NAME}" \
     --workspace-id "${WORKSPACE_ID}" --export-file "${REPO_DIR}/config/opensearch-ui/export.ndjson"
   ```

   Expect: `Imported 43 objects.` OpenSearch UI appends the data source title to each imported
   title (for example `[Realtime] CloudFront Delivery Health_<domain-name>`). The IDs stay the
   same, so a later import updates these objects.

4. In the workspace, open **Dashboards** and choose either `[Realtime]` dashboard.

**If it fails**

Errors from the script, such as `HTTP 403`, are in the
[batch troubleshooting table](https://github.com/NASA-PDS/o11y-cloudfront-batch/blob/main/config/opensearch-ui/README.md#import-with-the-script).
After a successful import:

| Symptom | Check |
|---|---|
| Panels show "Could not locate that index-pattern-field" | The mapping differs from the prerequisite above; regenerate with the right `--keyword-suffix`. |
| Panels are empty | No documents in the time range; run `GET _cat/indices/pds-o11y-cloudfront-streaming-index-*?v` in Dev Tools. |
