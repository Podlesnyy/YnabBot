# YnabBot

## OpenSpec

Все изменения, включая исправления, документацию и тесты, ведите через OpenSpec. Начните с `openspec list --json`, `openspec list --specs` и [требований проекта](openspec/specs/telegram-transactions/spec.md).

1. Продолжите связанное изменение или выполните `openspec new change <имя>`. По инструкциям CLI опишите цель, сценарии и задачи. В design.md зафиксируйте существенные решения и их причины.
2. До реализации выполните `openspec validate <имя> --strict` и `openspec instructions apply --change <имя> --json`. Проверьте результат по сценариям и правилам проекта.
3. Отметьте выполненные задачи, затем запустите `openspec archive <имя> --yes` и `openspec validate --all --strict`. Сверьте итоговые требования. Незавершенные изменения оставьте открытыми.
