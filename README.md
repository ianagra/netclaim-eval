# netclaim-eval

Claim-by-claim audit of LLM explanations of network time series. The data is Brazilian broadband quality of service (QoS) from open M-Lab NDT tests; the ground truth comes from change-point detection and survival analysis.

**Status:** early development. Nothing here is a result yet.

## Question

When an LLM explains what happened in a network time series, does every number and event it mentions hold up against the data?

## Plan

1. Extract NDT download tests (throughput and RTT) from M-Lab BigQuery for the three ASNs with the most tests in Rio de Janeiro and São Paulo.
2. Detect change points and fit survival models per client–server series, reusing the method from [ndt-analysis](https://github.com/ianagra/ndt-analysis).
3. Ask LLMs to explain each series, split each explanation into atomic claims and check every claim against the detected change points and statistics.
4. Report claim-level accuracy per model and prompt, with confidence intervals.

## Data

Public M-Lab NDT data only. No private or personal data.

## License

MIT