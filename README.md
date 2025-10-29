# RPCN franz-go Connection Reconnection Testing Guide

This directory contains resources for manually testing the franz-go reconnection fix during broker rolling upgrades.

## Overview

The fix addresses two issues:
1. **Missing reconnection logic** - Clients now properly close and recreate connections when errors occur
2. **TCP_USER_TIMEOUT support** - Application-level control for detecting dead connections (60s vs 900s default)

## Quick Start

### 1. Start 3-Broker Cluster

From this directory (`test-manual/kafka-reconnection/`):
```bash
docker compose up -d
```

Wait for all brokers to be healthy:
```bash
docker compose ps
```

### 2. Create Topic

```bash
# Use the internal listener (port 9093) when running rpk inside the container
docker exec redpanda-broker-1 rpk topic create test-reconnect-topic \
  --brokers redpanda-1:9093 \
  --partitions 3 \
  --replicas 3
```

### 3. Start Producer

In terminal 1 (from repository root):
```bash
./redpanda-connect run producer.yaml
```

This produces a message every 2 seconds.

### 4. Start Consumer

In terminal 2 (from repository root):
```bash
./redpanda-connect run consumer.yaml
```

You should see messages being consumed with INFO logs.

## Testing Scenarios

### Scenario 1: Graceful Broker Restart (Simulates Rolling Upgrade)

**What to test:** Client automatically reconnects after broker restart

**Steps:**

1. With producer and consumer running, restart broker 1:
   ```bash
   docker restart redpanda-broker-1
   ```

2. **Expected behavior:**
   - Consumer logs: `Closing Kafka client due to non-temporal errors`
   - Consumer logs: `Reconnecting to Kafka brokers`
   - Consumer logs: `Successfully reconnected to Kafka`
   - **No messages lost** - consumption continues after ~10-60 seconds
   - **No manual restart required**

3. Verify messages continue flowing:
   ```bash
   # Check consumer lag (use internal listener inside container)
   docker exec redpanda-broker-1 rpk group describe test-reconnect-cg \
     --brokers redpanda-1:9093
   ```

4. Repeat for brokers 2 and 3:
   ```bash
   docker restart redpanda-broker-2
   # Wait 30 seconds, observe reconnection
   docker restart redpanda-broker-3
   # Wait 30 seconds, observe reconnection
   ```

### Scenario 2: Broker Network Partition (Simulates Network Failure)

**What to test:** TCP_USER_TIMEOUT detects dead connection faster

**Steps:**

1. Kill broker 1 abruptly (simulates network partition):
   ```bash
   docker kill redpanda-broker-1
   ```

2. **Expected behavior:**
   - With `tcp_user_timeout: 60s`, connection detected as dead within ~60-90 seconds
   - Without the fix, would take ~900 seconds (15 minutes)
   - Consumer logs show reconnection attempts

3. Bring broker 1 back:
   ```bash
   docker start redpanda-broker-1
   ```

4. Consumer should reconnect within 1-2 minutes

### Scenario 3: Complete Cluster Restart

**What to test:** Multiple consecutive broker failures

**Steps:**

1. Restart all brokers in sequence:
   ```bash
   docker restart redpanda-broker-1
   sleep 30
   docker restart redpanda-broker-2
   sleep 30
   docker restart redpanda-broker-3
   ```

2. **Expected behavior:**
   - Consumer reconnects after each broker restart
   - No data loss
   - Total recovery time: ~2-3 minutes instead of 15+ minutes

### Scenario 4: Long-Running Stability Test

**What to test:** No connection leaks or stalls over time

**Steps:**

1. Run producer and consumer for 1+ hours

2. Restart brokers randomly:
   ```bash
   while true; do
     BROKER=$((RANDOM % 3 + 1))
     echo "Restarting broker $BROKER"
     docker restart redpanda-broker-$BROKER
     sleep 300  # Wait 5 minutes between restarts
   done
   ```

3. **Expected behavior:**
   - Consumer stays healthy indefinitely
   - No memory leaks
   - Consistent message throughput

## Monitoring

### Consumer Lag

```bash
docker exec redpanda-broker-1 rpk group describe test-reconnect-cg \
  --brokers redpanda-1:9093
```

### Broker Health

```bash
docker exec redpanda-broker-1 rpk cluster health --brokers redpanda-1:9093
```

### Connection Stats

Watch Redpanda Connect logs for:
- `Closing Kafka client due to non-temporal errors` - Connection failure detected
- `Reconnecting to Kafka brokers` - Reconnection attempt
- `Successfully reconnected to Kafka` - Reconnection succeeded
- `Failed to recreate Kafka client` - Reconnection failed (will retry)

## Cleanup

From this directory (`test-manual/kafka-reconnection/`):
```bash
# Stop and remove containers
docker compose down -v
```

## Expected Results

| Scenario | Before Fix | After Fix |
|----------|------------|-----------|
| Graceful restart | **40+ min stall**, manual restart required | **~30-90s recovery**, automatic |
| Network partition | **~15 min** (kernel timeout) | **~60-90s** (tcp_user_timeout) |
| Rolling upgrade (3 brokers) | **120+ min** (40 min × 3) | **~3-5 min** (1-2 min × 3) |
| Manual intervention | **Required every restart** | **Not required** |

## Configuration Recommendations

For production environments with frequent broker maintenance:

```yaml
input:
  kafka_franz:
    tcp_user_timeout: 60s           # Detect dead connections in 60s
    metadata_max_age: 2m             # Faster broker discovery
    session_timeout: 2m              # More tolerance for transient issues
    heartbeat_interval: 10s          # Less aggressive heartbeats
    conn_idle_timeout: 30s           # Reap idle connections faster
```

For stable environments (default config is fine):

```yaml
input:
  kafka_franz:
    # tcp_user_timeout: 0s (disabled by default)
    # metadata_max_age: 5m
    # session_timeout: 1m
```

## Troubleshooting

**Consumer not reconnecting?**
- Check broker logs: `docker logs redpanda-broker-1`
- Verify topic exists: `docker exec redpanda-broker-1 rpk topic list`
- Check consumer group: `docker exec redpanda-broker-1 rpk group describe test-reconnect-cg`

**Messages being redelivered?**
- Expected during hard kills (SIGKILL) - uncommitted offsets are reprocessed
- Not expected during graceful restarts - commits should succeed before shutdown

**High lag after reconnection?**
- Normal - consumer needs to catch up after downtime
- Should decrease over time
- Check `checkpoint_limit` and `commit_period` settings
