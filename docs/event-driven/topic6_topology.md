## 1. Топик и ключ партиционирования

- Topic: posting.events

- Partition Key: postingId

  Order: PostingCreated → PostingFinished

  Trade-off: hot-key skew → consumer lag monitoring

 

## 2. Расчёт мощности

- Input: ~4000 ops/s

- Events per op: 3

- Peak throughput: 4000 × 3 = ~12000 msg/s

- Consumer pods: ceil(12000 / 2500) + 1 = 6 pods

- Partitions: 6 × 2 =  12 partitions

 

## 3. Надёжность, Идемпотентность и DLQ

- Delivery semantics: At-Least-Once

- Idempotency key: eventId (processed_events)

- DLQ topic: delivery.dlq