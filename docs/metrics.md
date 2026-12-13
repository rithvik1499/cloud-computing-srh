# Metrics: reliability per lane (SHP04 Greenleaf Foods)

Target: 65% on time on every lane. On time means the actual arrival is
at most 24 h after the planned arrival. Source: freight.schedules in
BigQuery, ocean shipments with an actual arrival, checked 2026-12-13.

| Lane | Trade lane | Shipments | Avg delay (h) | On-time % | Target | Meets target? |
|---|---|---|---|---|---|---|
| GBFXT → CNSHA | North Europe-Asia | 26 | 38.8 | 76.9 | 65 | Yes |
| CNSHA → NLRTM | Asia-North Europe | 28 | 36.0 | 57.1 | 65 | No |
| NLRTM → USHOU | Transatlantic | 25 | 47.3 | 52.0 | 65 | No |
| CNYTN → USLAX | Transpacific | 26 | 54.2 | 42.3 | 65 | No |

Lanes missing the target: CNSHA → NLRTM, NLRTM → USHOU, CNYTN → USLAX.
Worst lane: CNYTN → USLAX, 22.7 points below target.

## Earlier version (October, 114 shipments)
GBFXT → CNSHA 79.3%, CNSHA → NLRTM 54.8%, NLRTM → USHOU 56.7%,
CNYTN → USLAX 45.8%. Same three lanes missed the target.

## How to reproduce
Run the query below in BigQuery (project cc-rithvik).

    SELECT CONCAT(origin, " → ", destination) AS lane,
      COUNT(*) AS shipments,
      ROUND(AVG(TIMESTAMP_DIFF(CAST(actual_arrival AS TIMESTAMP),
        CAST(planned_arrival AS TIMESTAMP), MINUTE)) / 60, 1) AS avg_delay_h,
      ROUND(100 * COUNTIF(TIMESTAMP_DIFF(CAST(actual_arrival AS TIMESTAMP),
        CAST(planned_arrival AS TIMESTAMP), HOUR) <= 24) / COUNT(*), 1) AS on_time_pct
    FROM freight.schedules
    WHERE mode = "OCEAN" AND actual_arrival IS NOT NULL
      AND CONCAT(origin, ">", destination) IN
        ("GBFXT>CNSHA", "CNSHA>NLRTM", "NLRTM>USHOU", "CNYTN>USLAX")
    GROUP BY origin, destination
