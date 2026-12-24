## Analytical Architecture Decisions

1. Maintain separate order-level and item-level fact tables to prevent financial double-counting.
2. Aggregate payment and review records before order-level integration.
3. Preserve missing financial values rather than automatically replacing them with zero.
4. Use customer_id for relational integration and customer_unique_id for customer behavioral analysis.
5. Calculate delivery performance using delivered orders with valid required timestamps.
6. Compare actual and estimated delivery calendar dates when determining late delivery status.
7. Preserve financial discrepancies and temporal anomalies with explicit quality indicators.
8. Defer geolocation integration until required for geographic intelligence.
9. Introduce PostgreSQL only after analytical data model validation.
10. Do not infer actual profitability or cash flow from transaction values alone.