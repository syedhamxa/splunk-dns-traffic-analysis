# DNS Log Field Reference

This document describes the key fields used during DNS log analysis.

| Field | Description |
|---|---|
| `scr_ip` | Source IP address associated with a DNS event. |
| `query` | Domain name requested in a DNS query. |
| `_time` | Timestamp associated with the event in Splunk. |

## SPL Commands Used

| Command | Purpose |
|---|---|
| `stats` | Performs statistical calculations on events. |
| `count` | Counts events or records. |
| `dc()` | Calculates the distinct count of field values. |
| `sort` | Sorts search results. |
| `table` | Displays selected fields in tabular format. |
| `head` | Returns the first specified number of results. |

## Notes

- Field availability depends on the dataset and field extraction configuration.
- Field names are case-sensitive in Splunk.
- Refer to the original event data when validating field meanings.
