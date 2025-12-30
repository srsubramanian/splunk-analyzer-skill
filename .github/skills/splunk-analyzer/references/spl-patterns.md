# SPL Query Patterns

## Basic Search Structure

```spl
index=<index> sourcetype=<sourcetype> <keywords/filters>
| <transforming commands>
| <reporting commands>
```

## Time Modifiers

| Natural Language | SPL |
|------------------|-----|
| last hour | `earliest=-1h` |
| last 24 hours | `earliest=-24h` |
| last 7 days | `earliest=-7d` |
| today | `earliest=@d` |
| yesterday | `earliest=-1d@d latest=@d` |
| specific range | `earliest="MM/DD/YYYY:HH:MM:SS" latest="MM/DD/YYYY:HH:MM:SS"` |

## Common Filters

```spl
# Text contains
index=* "error"
index=* "exception"

# Field equals
index=* status=500
index=* level="ERROR"

# Field wildcard
index=* source="*/payment-service/*"
index=* host="prod-*"

# Multiple conditions
index=* (status=500 OR status=503) level="ERROR"

# Exclude
index=* NOT level="DEBUG"
index=* status!=200
```

## Transforming Commands

### Stats (aggregation)
```spl
| stats count by status
| stats count, avg(duration), max(duration) by endpoint
| stats dc(user_id) as unique_users
| stats earliest(_time) as first, latest(_time) as last
```

### Timechart (time-series)
```spl
| timechart span=1h count
| timechart span=5m avg(response_time) by service
| timechart span=1d count by status
```

### Top/Rare
```spl
| top 10 error_message
| top status by host
| rare endpoint
```

### Table (select fields)
```spl
| table _time, host, message, status
| table _time, source, level, message
```

### Eval (calculated fields)
```spl
| eval duration_sec=duration/1000
| eval status_group=if(status<400, "success", "error")
```

### Rex (regex extraction)
```spl
| rex field=message "user=(?<username>\w+)"
| rex field=_raw "duration=(?<duration>\d+)ms"
```

## Common Query Templates

### Error Rate
```spl
index=* level="ERROR" earliest=-1h
| timechart span=5m count as errors
```

### Service Health
```spl
index=* source="*/SERVICE_NAME/*" earliest=-1h
| stats count by level
| sort -count
```

### Slow Requests
```spl
index=* duration>1000 earliest=-1h
| stats count, avg(duration), p95(duration) by endpoint
| sort -avg(duration)
```

### Error Patterns
```spl
index=* level="ERROR" earliest=-24h
| rex field=message "^(?<error_type>[^:]+)"
| stats count by error_type
| sort -count
```

### User Activity
```spl
index=* user_id=* earliest=-1d
| stats count, dc(endpoint) as endpoints_hit by user_id
| sort -count
```

### Status Code Distribution
```spl
index=* status=* earliest=-1h
| stats count by status
| eval status_type=case(status<300,"2xx",status<400,"3xx",status<500,"4xx",true(),"5xx")
| stats sum(count) by status_type
```

## Natural Language Mappings

| User Says | SPL Pattern |
|-----------|-------------|
| "errors in X" | `index=* "error" source="*X*"` |
| "exceptions from Y" | `index=* "exception" host="*Y*"` |
| "count by Z" | `\| stats count by Z` |
| "over time" | `\| timechart span=auto count` |
| "top N" | `\| top N field` |
| "average duration" | `\| stats avg(duration)` |
| "unique users" | `\| stats dc(user_id)` |
| "slowest requests" | `\| sort -duration \| head 10` |
| "group by" | `\| stats count by field` |