# RetailStream

Real-time retail analytics pipeline with Kafka, Postgres, FastAPI and React.

## Architecture

```
 1. CSV file          data.csv (the Kaggle dataset)
      │  read rows in time order
      ▼
 2. Producer          producer.py  (pretends to be the online shop)
      │  sends each row as a JSON message
      ▼
 3. Kafka             topic: "transactions"  (stores the messages in order)
      │  each consumer reads on its own
      ├──────────────────┬──────────────────┐
      ▼                  ▼                  ▼
 4. Consumers   storage_consumer.py   revenue_consumer.py   alert_consumer.py
      │           saves clean rows      sums revenue per       finds big orders /
      │                                 minute and country     cancellations
      │                  │                  │                  │
      ▼                  ▼                  ▼                  ▼
 5. Postgres      transactions table   revenue_windows table   Kafka topic "alerts"
      │
      ▼
 6. FastAPI       backend API: reads Postgres, pushes updates over WebSocket
      │
      ▼
 7. React         live dashboard
```

## Components

| # | Component | Role |
|---|-----------|------|
| 1 | CSV | Raw source data (UK online retailer transactions, Dec 2010 – Dec 2011) |
| 2 | Producer | Reads the CSV in `InvoiceDate` order and sends each row to Kafka as JSON, simulating a live shop |
| 3 | Kafka | Stores messages in the `transactions` topic and delivers them to consumers |
| 4 | Consumers | Independent Python services, each with one job (storage, revenue aggregation, alerts) |
| 5 | Postgres | Permanent storage for cleaned transactions and aggregated results |
| 6 | FastAPI | Serves data to the frontend via REST and WebSocket |
| 7 | React |