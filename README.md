<img src="./assets/banner.png" width="100%" alt="xromza — Kirill Petrov / Java Backend">

<p align="center">
  <a href="https://t.me/xromza"><strong>Telegram ↗</strong></a> &nbsp; · &nbsp;
  <a href="mailto:xxxromza@gmail.com">xxxromza@gmail.com</a> &nbsp; · &nbsp;
  Краснодар
</p>

Я Кирилл. Пишу бэкенд на **Java и Spring Boot**. Начинал с C++ и фулстека. Сейчас больше всего интересуюсь тем, что происходит между сервисами. Например, как принять заказ, если склад временно недоступен, и как потом по трейсам понять, где возникла задержка.

В коммерческих проектах работал с распределёнными системами, Kafka и Kubernetes, настраивал метрики и мониторинг. Ниже — два моих проекта с разными задачами.

## <img src="./assets/box.svg" width="24" style="margin-bottom: -4px" alt=""> [HEKR](https://github.com/xromza/HEKR.tech.microservices)

Интернет-магазин одежды. Начал с [монолита](https://github.com/xromza/HEKR.tech), потом разделил каталог, склад, пользователей и заказы на отдельные сервисы. В репозиториях можно сравнить обе версии.

**Как проходит заказ**  
Запрос приходит через API Gateway. Сервис заказов принимает его и отправляет событие в RabbitMQ. Дальше заказ обрабатывает отдельный воркер. Он же публикует изменения статуса. Так клиенту не приходится ждать завершения всей обработки.

Для межсервисных вызовов использую retry и circuit breaker из Resilience4j. Каталог кэширую в Redis. Сервисы и инфраструктура запускаются вместе через Docker Compose.

[Открыть микросервисы ↗](https://github.com/xromza/HEKR.tech.microservices) &nbsp; · &nbsp; [Посмотреть монолит ↗](https://github.com/xromza/HEKR.tech)

## <img src="./assets/graph.svg" width="24" style="margin-bottom: -4px" alt=""> [GraphVisualizer](https://github.com/xromza/GraphVisualizer)

Пошаговая визуализация **BFS, DFS, алгоритмов Дейкстры и A\***.

Алгоритм выполняется на сервере. Каждый шаг уходит в браузер отдельным событием по SSE, и клиент обновляет граф прямо по ходу вычислений. На сервере использую Java 25 и Spring Boot 4 с WebFlux, на клиенте — Next.js.

Частоту запросов ограничиваю через Redis. Для диагностики собираю метрики, логи и трейсы. По отчёту JaCoCo тесты покрывают **97% инструкций и 100% ветвлений**.

<details>
<summary><strong>Ещё пять проектов на C++ и Java</strong></summary>

| Репозиторий | Что внутри |
| --- | --- |
| [Ballistics-Engine](https://github.com/xromza/Ballistics-Engine) | Баллистический движок на C++ |
| [Web-Server](https://github.com/xromza/Web-Server) | HTTP-сервер для раздачи статических сайтов в локальной сети |
| [xlookup](https://github.com/xromza/xlookup) | Консольная утилита для DNS-запросов по аналогии с `nslookup` |
| [FuncPACK](https://github.com/xromza/FuncPACK) | Библиотека математических функций и решатель уравнений на Java |
| [SudokuSolverCPP](https://github.com/xromza/SudokuSolverCPP) | Решатель судоку на C++ |

</details>

<details>
<summary><strong>Стек и инструменты</strong></summary>

| Задача | Инструменты |
| --- | --- |
| API и сервисы | Java, Spring Boot, WebFlux, Spring Security, Spring Data JPA, Spring Cloud Gateway |
| Данные и события | PostgreSQL, Redis, Apache Kafka, RabbitMQ |
| Надёжность и тесты | Resilience4j, Bucket4j, JUnit, JaCoCo |
| Инфраструктура | Linux, Docker Compose, Kubernetes, Nginx |
| Метрики, логи и трейсы | Actuator, Micrometer, Prometheus, Grafana, Loki, OpenTelemetry |
| Клиентская часть | TypeScript, React, Next.js |
| Другие языки | C++, Go |

</details>

---

Открыт к предложениям по Java-бэкенду. Написать можно [в Telegram →](https://t.me/xromza)
