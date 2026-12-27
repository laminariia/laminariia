![laminariia · Python, AI systems, TypeScript](assets/cover.svg)

**Владислав Ли** · Проектирую AI-системы на Python и разрабатываю веб-приложения на TypeScript.

[Написать в Telegram](https://t.me/laminar1a) · [Попробовать Bloom без камеры](https://laminariia.github.io/bloom/session/?test=1) · [English](https://github.com/laminariia/laminariia/blob/main/README.en.md)

<p align="center">
  <a href="https://github.com/laminariia/multi-agent-system#интерфейс"><img width="38%" src="assets/dashboard.png" alt="MAS · панель управления с демонстрационными данными"></a>
  <a href="https://laminariia.github.io/bloom/garden/?demo=1"><img width="31.3%" src="assets/garden.png" alt="Bloom · интерактивный сад"></a>
  <a href="https://laminariia.github.io/zal-pwa/"><img width="9%" src="assets/plan.png" alt="Зал · план"></a><a href="https://laminariia.github.io/zal-pwa/"><img width="9%" src="assets/rest.png" alt="Зал · таймер"></a><a href="https://laminariia.github.io/zal-pwa/"><img width="9%" src="assets/muscles.png" alt="Зал · карта нагрузки"></a>
</p>

### [Multi-Agent System](https://github.com/laminariia/multi-agent-system) · управление работой AI-агентов

В системе **11 агентов** на LangGraph. В цикле разработки планировщик разбивает заказ на задачи, критик проверяет результат, а сдачу подтверждает человек. Valkey и PostgreSQL позволяют продолжить работу после перезапуска.

Я отвечал за архитектуру, постановку задач, ревью и отладку. Код генерировал Claude Code.

[Архитектура](https://github.com/laminariia/multi-agent-system#архитектура) · [Сохранение состояния](https://github.com/laminariia/multi-agent-system/blob/main/src/core/checkpoints.py) · [Тесты](https://github.com/laminariia/multi-agent-system/blob/main/tests/integration/test_checkpoint_storage.py) · [Моя роль](https://github.com/laminariia/multi-agent-system#как-велась-разработка)

### [Origami](https://github.com/laminariia/Origami) · разработка игры с ИИ-агентами

<a href="https://github.com/laminariia/Origami"><img align="right" width="31%" src="assets/origami.jpg" alt="Origami · карта Бумажного города на письменном столе"></a>

В командной игре на **Unity и C#** я связал мастерскую оригами с картой и пошаговыми боями. В Codex задавал агентам сценарии, через MCP прослеживал связи в коде, а результат проверял тестами и повторами.

Для настройки баланса я подключил те же правила к симулятору на .NET 8. В **6 720 боях** проверил, как выбор наклеек меняет тактику разных героев.

[Работа с агентами](https://github.com/laminariia/Origami#разработка-с-ии) · [Ошибка после перезапуска](https://github.com/laminariia/Origami#черепаха-исчезала-после-перезапуска) · [Результаты эксперимента](https://github.com/laminariia/Origami#баланс-в-6720-боях)

### [Bloom](https://github.com/laminariia/bloom) · компьютерное зрение в браузере

Прототип для занятий после инсульта. Игрок двигает рукой, чтобы полить грядку. MediaPipe отслеживает движение на устройстве. Следующий повтор можно засчитать только после возврата руки в исходное положение.

[Демо без камеры](https://laminariia.github.io/bloom/session/?test=1) · [Игровой сад](https://laminariia.github.io/bloom/garden/?demo=1) · [Анализатор движений](https://github.com/laminariia/bloom/blob/af2aff74bc425c96201132437beedaa870703a32/src/services/movementAnalyzer.ts#L224)

### [Зал](https://github.com/laminariia/zal-pwa) · офлайн-дневник тренировок

Запишите подход и закройте вкладку. Когда вернётесь, таймер покажет, сколько осталось отдыхать. Сервис-воркер кэширует приложение, а журнал и текущий подход сохраняются в браузере.

[Открыть дневник](https://laminariia.github.io/zal-pwa/) · [Офлайн-режим](https://github.com/laminariia/zal-pwa/blob/main/sw.js) · [Самопроверка](https://laminariia.github.io/zal-pwa/#test)
