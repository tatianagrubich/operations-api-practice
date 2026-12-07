Ш1
Actor: Клиент в Mobile App
Command: CreateOperation
Domain Event: OperationCreated
Policy: Core Banking холдирует средства и проверяет клиента в Scoring. Лента уведомление сохраняет данные операции 

Ш2
Actor: Core Banking
Command: ReserveFunds 
Domain Event: FundsReserved 
Policy: Лента операций передает событие "Средства захолдированы" в Mobile App и CRM. CRM показывает статус HOLD. Mobile App показывает "Операция выполняется" 

Ш3 
Actor: Core Banking
Command: CheckOperationByScoring
Domain Event: CheckOperationByScoringStarted
Данные: accountId, данные клиента. Не передаем accountNumber  
Policy: Если успех - переход на ветку скоринга. 

Ш4 
Actor: Scoring
Command: CallScoring
Domain Event: ScoringCompleted
Policy: Результат проверки с переходом на Ш5

Ш5 
Actor: Core Banking (после получения события событие "Скорринг проведен успешно")
Command: ExecuteOperation
Domain Event: OperationExecuted 
Policy: Лента операций читает операцию 

Ш6
Actor: Лента операций
Command: ChangeOperationStatus
Domain Event: OperationStatusChanged 
Policy1: Не получили в течение 15с. Лента операций передает событие "Операция не завершена" в Mobile App и CRM. CRM показывает статус  "Операция выполняется". Mobile App показывает "Операция выполняется" + шедулер по cron-выражению делает повторные запросы по рест для получения актуального статуса 
Policy2: Получили в течение 15с. Лента операций передает событие "Операция завершена" в Mobile App и CRM. CRM показывает статус  "Settled". Mobile App показывает "Settled"    




