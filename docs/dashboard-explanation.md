# DNS Monitoring Dashboard

## Overview

This document explains the six panels included in the Splunk DNS Monitoring Dashboard.

### 1. Total DNS Events
Displays the total number of DNS events recorded within the selected time range.

**Purpose:** Monitor overall DNS activity and event volume.

### 2. Unique Source IPs
Displays the number of distinct source IP addresses generating DNS events.

**Purpose:** Understand the number of unique DNS clients.

### 3. Top 20 Source IPs
Identifies the 20 source IP addresses generating the highest number of DNS events.

**Purpose:** Identify the most active DNS clients.

### 4. Top 20 Queried Domains
Displays the 20 most frequently requested domains.

**Purpose:** Understand domain query distribution and identify domains that may require further investigation.

### 5. Top 10 Source IPs by Unique Domains
Identifies the 10 source IP addresses querying the highest number of distinct domains.

**Purpose:** Compare DNS query diversity across different clients.

### 6. Latest DNS Events
Displays individual DNS events from the dataset.

**Purpose:** Provide visibility into recent DNS activity and available event fields.

## Notes

- Results depend on the selected time range.
- Dashboard panels use SPL queries stored in the `queries/` directory.
- Unusual DNS activity requires further investigation before being classified as malicious.
