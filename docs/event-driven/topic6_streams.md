Консьюмер читает поток операций - transactionsInitatied
Состав: eventId, accountId, timestamp и атрибуты транзакции
События группируются по идентификатору счета - accountId
Окно - SlidingWindow 5 мин - т.к. проивязано к самим событиям
Стратегия обработки поздних сообщенний - grace period (?) - 30 сек



transactionEvents
eventType == transactionsInitatied
dedup by transaction
groupBykey (transationId)
windowedBy  SlidingWindow 5 мин grace 20 сек
count (materialized.as transaction_count)
filter (count>10).to ("fraud-alarm")

Обоснование:
окно (SlidingWindow): подходит
Tumbling : у злоумышленника появляется окно чтобы проскочить с выводом средств
Hopping : окно все еще есть + избыточная обработка для пересечений

Падение и восстановление

Каждая партиция  получает свой изолированный экземпляр RocksDB на диске и обрабатываетрого свой диапазон ключей (account_id), попавших в соответствующую партицию. Также требуется развернуть отдельную таблицу changelog (одну?)

Если один инстанс приляжет - требуется вычитать changelog и распределить сообщения по ключам по остальным

Требуются-ли реплики - да.

