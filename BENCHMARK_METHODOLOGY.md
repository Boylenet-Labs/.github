# Benchmark methodology

A useful result tells another engineer what changed, how to repeat it, and where it stops helping.

## Design the comparison

- Identify the baseline and candidate commits. When testing a fork, include the unmodified parent alongside any framework baseline.
- Hold inputs, precision, software settings, and hardware constant. Record the driver, backend actually used, and relevant topology.
- Check correctness first. Describe tolerances, how many outputs were compared, and any quality changes.
- Separate cold starts and warm runs. Alternate run order and record repetitions, median, spread, thermal limits, and competing work.

## Report the measurement

| Workload | Include |
| --- | --- |
| Inference | Model revision, input length, batch size, time to first token, prefill rate, decode rate, peak memory |
| Networking | Direction, link rates, payload, common timing window, receiver goodput, retransmissions, tail latency |
| Distributed work | Node count, concurrency, single-node baseline, total completed work divided by elapsed time |
| Energy | Meter location, sampling interval, average power, elapsed time, work completed |

Label kernel and application results separately. Distinguish summed rates from wall-clock throughput. Report skipped, throttled, and failed runs separately from completed measurements.

Share commands and sanitized machine-readable results. Use consistent units and state the denominator for each ratio. Remove identifiers, credentials, private addresses, and user data before publishing.
