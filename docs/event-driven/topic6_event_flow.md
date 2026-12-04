Actor: CoreBanking     
Command: CreateOperation
Domain Event: OperationCreated
Policies: Если создана операция - прими решение по ней
Атрибуты: идентификатор операции, идентификаторы клиентов, идентификаторы счетов, суммы, курсы

Actor: Scoring     
Command: MakeDecision
Domain Event: DecisionApplied
Policies: Если решение принято положительное  решение - формируй проводку
Атрибуты: идентификатор операции, код решения


Actor: CoreBanking     
Command: CreatePosting
Domain Event: PostingCreated
Policies: Если создана проводка - исполни ее
Атрибуты: идентификатор операции, идентификатор проводки, статус проводки (сразу hold)

Actor: CoreBanking     
Command: ExecutePosting
Domain Event: PostingFinalized
Policies: Если проводка выполнена - смени статус операции
Атрибуты: идентификатор операции,  идентификатор проводки, статус проводки

Actor: CoreBanking     
Command: ChangeOperationStatus
Domain Event: StatusChanged
Policies: Если изменен статус операции - завершай процесс
Атрибуты: идентификатор операции, статус операции



Часть 2
Предусловие: требуется посчитать сумму операций из kafka по клиенту и принять решение по превышению лимиту
Решение: Ключ партиционирования (1 клиент - 1 партиция)







