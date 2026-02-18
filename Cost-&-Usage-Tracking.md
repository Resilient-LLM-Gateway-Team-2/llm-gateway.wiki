# Cost & Usage Tracking

Each request logs:
- API key
- Tokens used
- Model selected
- Latency
- Estimated cost

Token usage is stored in PostgreSQL and can be aggregated per:
- API key
- Endpoint
- Time range

Redis caching reduces repeated token consumption.
