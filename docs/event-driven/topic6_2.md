Ш1
Actor: Клиент в Mobile App
Command: CreateOperation
Domain Event: OperationCreated
Policy: Core Banking холдирует средства и проверяет клиента в Scoring. Лента операций сохраняет данные операции

Ш4 
Actor: Scoring
Command: CallScoring
Domain Event: ScoringCompleted
Policy: Результат проверки с переходом на Ш5. Лента операций обновлчет данные по операции

Ш5 
Actor: Core Banking (после получения события событие "Скорринг проведен успешно")
Command: ExecuteOperation
Domain Event: OperationExecuted 
Policy: Лента операций читает операцию и обновляет статус   

asyncapi: '3.0.0'
info:
  title: Delivery Order Events
  version: '1.0.0'
channels:
  operation.events:
    address: operation.events
    messages:
      OperationCicleEvent:
        $ref: '#/components/messages/OperationCicleEventDto'
operations:
  publishOperationEvent:
    action: send
    channel: { $ref: '#/channels/operation.events' }
  consumeForExecution:
    action: receive
    channel: { $ref: '#/channels/operation.events' }
  consumeForSaveHistory:
    action: receive
    channel: { $ref: '#/channels/operation.events' }
components:
  messages:
    OperationCicleEventDto:
      x-kafka-key: "operationId"
      headers:
        required: [eventId, traceId, createdAt]
        properties:
          eventId: { type: string, format: uuid  }
      payload:
        required: [eventId, eventType, status, operationId]
        properties:
          eventId: { type: string, format: uuid }
          eventType:
            type: string
            enum:
              - OperationCreated
              - OperationSroringCompleted
              - OperationSettled
          operationId: { type: string, maxLength: 255 }
          status: { type: string, maxLength: 7, enum: ["HOLD", "SCORED","SETTLED"] }                             

## 1. Топик и ключ партиционирования
- Topic: operation.events
- Partition Key: operationId
  Order: OperationCreated → OperationSroringCompleted → OperationSettled

  Trade-off: hot-key skew → consumer lag monitoring (нет риска hot-key skew) 

## 2. Расчёт мощности

- Input: 4 000 operations/s
- Events per op: 3
- Peak throughput: 4 000 × 3 = ~12 000 msg/s
- Consumer pods: ceil(3.2) + 1 = 4 pods
- Partitions: 4 × 2 = 8 partitions

## 3. Надёжность, Идемпотентность и DLQ
- Delivery semantics: At-Least-Once
- Idempotency key: eventId (processed_events)
- DLQ topic: operation.cycle.dlq