# Dataset Information

## Overview

This project uses a sample DNS log dataset for hands-on network traffic monitoring and analysis in Splunk Enterprise.

The dataset was used to practise SPL searches, explore DNS activity, identify frequently queried domains, analyse source IP addresses, and build a DNS monitoring dashboard.

## Dataset Details

| Attribute | Details |
|---|---|
| Data Type | DNS Logs |
| Platform | Splunk Enterprise |
| Index | `dns_log_data` |
| Sourcetype | `Sample DNS Log Data` |
| Total Events Observed | 422,130 |
| Unique Source IPs Observed | 249 |

*Event counts represent the observed results in the selected time range and may vary.*

## Data Usage

The dataset was used for:

- DNS event monitoring.
- Source IP analysis.
- Domain query analysis.
- DNS query frequency analysis.
- SPL practice and dashboard development.

## Important Notes

- This is a sample dataset used for educational purposes.
- The dataset is not representative of a live production network.
- Findings are based on the available log fields.
- Unusual patterns should not automatically be treated as confirmed security incidents.

## Dataset Source

Original dataset source: [Add the original dataset download URL here.]

## Reproducibility

To reproduce the searches:

1. Install Splunk Enterprise.
2. Import the sample DNS dataset.
3. Configure the index as `dns_log_data`.
4. Verify the sourcetype as `Sample DNS Log Data`.
5. Run the SPL queries available in the `queries/` directory.
