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
 7. React         the dashboard you just saw