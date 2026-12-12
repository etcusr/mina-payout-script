## Batch payouts and confirmation checks

- `balance_mina` and `mina_pay` can now pay up to 30 recipients in one zkApp transaction. Each batch pays one network fee. After an interruption, the script checks the previous batch before continuing. An unknown outcome blocks resubmission.
- **New plans charge network fees to delegators by default.** Each batch splits its fee across actual recipients. To keep paying fees from validator income, set `PAYOUT_NETWORK_FEE_SOURCE: validator` before creating a plan. Saved plans retain their original terms.
- Payments settle after 3 confirmations by default. A new epoch requires at least **6 confirmations** on previous payouts. If your configuration still sets `PREVIOUS_PAYOUT_CONFIRMATIONS_NUM: 15`, it stays at 15. Set it to `6` to use the new minimum. Higher transaction thresholds still apply.
- When a batch needs more confirmations, the CLI shows the epoch, batch number, nonce, current depth and target block height. For an unsettled withdrawal, it prints a read-only reconciliation command.

**Validator commission.** From era 3, epoch 12, our validator charges **10% for all delegators** on regular and supercharged rewards. Earlier epochs retain their rates. Other operators can review the commented `COMMISSION_SCHEDULE` example in `config.example.yml`.

### Updating

Ordinary payments remain the default. To enable batching, use Node.js 22.19.5 or newer, run `npm ci --prefix batch-pay --ignore-scripts` from the project root and set `PAYOUT_TRANSPORT: zkapp_batch` in your private `config.yml`. Review the [batch setup guide](https://github.com/etcusr/mina-payout-script/blob/v0.6.0/docs/BATCH_MAINNET.md) before creating a new plan.

**Tests.** All 411 Python tests and 34 Node.js tests passed in the full installation. The public source archive skips 19 Python tests that require the optional private ledger.

## Пакетные выплаты и проверка подтверждений

- Через `balance_mina` и `mina_pay` теперь можно отправить до 30 выплат одной zkApp-транзакцией с одной сетевой комиссией. После прерывания скрипт сначала сверяет предыдущий пакет. Если результат неизвестен, повторная отправка блокируется.
- **В новых планах сетевую комиссию по умолчанию оплачивают делегаторы.** Комиссия пакета делится между фактическими получателями. Чтобы и дальше оплачивать её из дохода валидатора, до расчёта задайте `PAYOUT_NETWORK_FEE_SOURCE: validator`. Условия сохранённых планов остаются прежними.
- Для подтверждения выплаты по умолчанию нужны 3 блока. Для перехода к следующей эпохе нужно минимум **6 подтверждений** предыдущих выплат. Если в конфиге указано `PREVIOUS_PAYOUT_CONFIRMATIONS_NUM: 15`, порог останется равным 15. Чтобы перейти на новый минимум, укажите `6`. Более высокий порог для самих транзакций сохранит приоритет.
- Если пакету не хватает подтверждений, скрипт показывает эпоху, номер пакета, nonce, число подтверждений и высоту блока, которой нужно дождаться. Если не завершена сверка вывода, скрипт подскажет команду проверки без записи в журнал.

**Комиссия валидатора.** С 12-й эпохи эры 3 комиссия нашего валидатора составляет **10% для всех делегаторов**. Ставка применяется к обычным и повышенным наградам. Для прошлых эпох действуют прежние ставки. В `config.example.yml` есть закомментированный пример `COMMISSION_SCHEDULE` для других операторов.

### Обновление

По умолчанию сохраняются обычные платежи. Для пакетных выплат нужен Node.js 22.19.5 или новее. Выполните `npm ci --prefix batch-pay --ignore-scripts` из корня проекта и укажите `PAYOUT_TRANSPORT: zkapp_batch` в приватном `config.yml`. Перед расчётом нового плана прочитайте [инструкцию по настройке](https://github.com/etcusr/mina-payout-script/blob/v0.6.0/docs/BATCH_MAINNET.md).

**Проверка.** В полной установке прошли все 411 тестов Python и 34 теста Node.js. В публичной сборке пропускаются 19 тестов Python, которым нужен приватный модуль учёта.

[Полный список изменений / Full changelog](https://github.com/etcusr/mina-payout-script/compare/v0.5.1...v0.6.0)
