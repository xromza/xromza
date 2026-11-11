<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6DB33F,100:0B3D2E&height=170&section=header&text=Kirill%20Petrov&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Java%20%C2%B7%20Spring%20Boot&descSize=18&descAlignY=58" alt="header" />

  <img src="./avatar3.gif" width="140" height="140" alt="Avatar" />

  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=6DB33F&center=true&vCenter=true&width=620&lines=Backend+%7C+Java+%7C+Spring+Boot+4;Microservices+%26+Event-Driven+Architecture;Kafka+%C2%B7+RabbitMQ+%C2%B7+Redis+%C2%B7+PostgreSQL;Docker+%C2%B7+Kubernetes+%C2%B7+Prometheus+%C2%B7+Grafana" alt="Typing SVG" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
    <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
    <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" />
    <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" />
    <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
    <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
    <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
    <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  </p>

  <p>
    <a href="https://t.me/xromza"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" /></a>
    <a href="mailto:xxxromza@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
    <img src="https://komarev.com/ghpvc/?username=xromza&style=flat-square&color=6DB33F&label=Profile+views" />
  </p>

</div>

---

## 👋 Обо мне

Я **Backend-разработчик** (Java / Spring Boot). Проектирую и пишу серверные системы: REST API, микросервисы, асинхронное взаимодействие через брокеры сообщений (**Apache Kafka**, **RabbitMQ**), кэширование, отказоустойчивость и **наблюдаемость** (метрики, логи, трейсинг).

Начинал как Fullstack и писал на C++, поэтому хорошо понимаю обе стороны: что происходит под капотом и как API будет использоваться клиентом. Сейчас мой фокус — **backend, архитектура распределённых систем и инфраструктура вокруг них**.

- 💼 Есть опыт **коммерческой разработки распределённых систем** (Kafka, Kubernetes, метрики и мониторинг); проекты под NDA, поэтому публично показать их не могу
- 🏗 Проектирую сервисы с чёткими границами и контрактами
- 📨 Строю событийные взаимодействия (Kafka, RabbitMQ)
- 🛡 Закладываю отказоустойчивость: circuit breaker, retry, кэш
- 📈 Настраиваю метрики и мониторинг: Prometheus, Grafana, Loki, OpenTelemetry
- 🐳 Упаковываю всё в Docker, имею опыт работы с **Kubernetes**

---

## 🧭 Как я работаю

| | Принцип | На практике |
| :-: | :--- | :--- |
| 🧪 | **Тесты — часть фичи** | JUnit, WebFlux Test, JaCoCo; в GraphVisualizer покрытие 97% инструкций и 100% ветвлений |
| 📈 | **Observability с первого дня** | Метрики, логи и трейсинг закладываю сразу: Actuator, Micrometer, Prometheus, Grafana, Loki, OpenTelemetry |
| 🛡 | **Сбои — это норма** | Circuit breaker, retry, rate limiting, кэширование: система должна деградировать предсказуемо |
| 📐 | **Сначала контракт и границы** | Чёткие API и зоны ответственности сервисов; архитектуру документирую (C4, sequence, BPMN) |
| 🐳 | **Воспроизводимость** | Всё поднимается одной командой: Docker Compose, миграции БД, конфигурация через переменные окружения |
| 🔀 | **Чистая история** | Conventional Commits, небольшие осмысленные изменения, ревью и понятные PR |

---

## ⭐ Главный проект — HEKR

<table>
<tr>
<td>

### [HEKR.tech.microservices](https://github.com/xromza/HEKR.tech.microservices)
Микросервисная платформа e-commerce (торговля одеждой), выросшая из монолита [HEKR.tech](https://github.com/xromza/HEKR.tech).

| Сервис | Назначение |
| :--- | :--- |
| **api-gateway** | Единая точка входа, маршрутизация, JWT-аутентификация, Redis |
| **user-service** | Пользователи, профили, access/refresh токены |
| **catalog-service** | Каталог товаров, кэширование в Redis |
| **warehouse-service** | Складские остатки, события через RabbitMQ |
| **order-service** | Приём заказов, Resilience4j (circuit breaker + retry) |
| **order-service-worker** | Асинхронная обработка заказов, публикация статусов |

**Что внутри:**
- 🔀 **API Gateway** — маршрутизация запросов к сервисам
- 📨 **Event-driven** — обновления статусов заказов идут через **RabbitMQ**
- ⚡ **Redis** — кэш (LRU-политика вытеснения)
- 🛡 **Resilience4j** — circuit breaker и retry для межсервисных вызовов
- 🗄 **PostgreSQL** с миграциями
- 🐳 **Docker Compose** — вся инфраструктура и все сервисы одной командой
- 🖥 Фронтенд на **TypeScript**

```mermaid
flowchart LR
    C([Client]) --> G[API Gateway]
    G --> U[User Service]
    G --> K[Catalog Service]
    G --> W[Warehouse Service]
    G --> O[Order Service]
    O -- events --> MQ{{RabbitMQ}}
    MQ --> OW[Order Worker]
    MQ --> W
    OW -- status updates --> MQ
    U & K & W & OW --> DB[(PostgreSQL)]
    G & U & K & O --> R[(Redis)]
```

</td>
</tr>
</table>

---

## 🛠 Технологический стек

<div align="center">

**Backend**

<img src="https://skillicons.dev/icons?i=java,spring,maven,postgres,redis,kafka,rabbitmq&theme=dark" />

**Infrastructure & Observability**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,linux,nginx,prometheus,grafana,git,github,bash&theme=dark" />

**Другие языки и опыт**

<img src="https://skillicons.dev/icons?i=cpp,go,ts,react,nextjs&theme=dark" />

</div>

| Направление | Инструменты |
| :--- | :--- |
| 🟢 **Backend** | Java, Spring Boot (Web, WebFlux, Data JPA, Security, Gateway), REST API, SSE, JWT, Bucket4j |
| 🧩 **Архитектура** | Микросервисы, API Gateway, event-driven, Resilience4j |
| 🗄 **Данные** | PostgreSQL, SQL, Redis, миграции |
| 📨 **Messaging** | Apache Kafka, RabbitMQ |
| 🐳 **DevOps** | Docker, Docker Compose, Kubernetes, Nginx, администрирование Linux |
| 📈 **Observability** | Spring Actuator, Micrometer, Prometheus, Grafana, Loki, OpenTelemetry, cAdvisor, node-exporter |
| 🔧 **Системное** | C++ (многопоточность, OpenMP, MPI), Go |
| 🖥 **Frontend** | TypeScript, React, Next.js — для полноценной работы с клиентской частью |

---

## 📦 Другие проекты

| Проект | Описание | Стек |
| :--- | :--- | :--- |
| **GraphVisualizer** 🔒 | Визуализатор алгоритмов на графах (BFS, DFS, Dijkstra, A*) с пошаговой анимацией через SSE. Rate limiting на Redis, полный observability-стек (Prometheus, Grafana, Loki, OpenTelemetry), покрытие тестами 97% | Java 25, Spring Boot 4, WebFlux, Next.js, Docker |
| [HEKR.tech](https://github.com/xromza/HEKR.tech) | E-commerce для торговли одеждой (монолит) | Java, Spring Boot, PostgreSQL, Docker |
| [Ballistics-Engine](https://github.com/xromza/Ballistics-Engine) | Баллистический движок | C++ |
| [Web-Server](https://github.com/xromza/Web-Server) | Сервер для деплоя HTML/CSS/JS-сайтов в локальной сети | C++ |
| [xlookup](https://github.com/xromza/xlookup) | Аналог `nslookup` | C++ |
| [FuncPACK](https://github.com/xromza/FuncPACK) | Java-пакет математических функций и решатель уравнений | Java |
| [SudokuSolverCPP](https://github.com/xromza/SudokuSolverCPP) | Решатель судоку | C++ |

---

## 📊 GitHub-статистика

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=xromza&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=xromza&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=xromza&theme=tokyonight&hide_border=true" />

</div>

---

## 📫 Контакты

Открыт к интересным backend-задачам и обсуждению архитектуры.

- ✈️ **Telegram:** [@xromza](https://t.me/xromza)
- 📧 **Email:** [xxxromza@gmail.com](mailto:xxxromza@gmail.com)
- 📍 Краснодар

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D2E,100:6DB33F&height=100&section=footer" alt="footer" />

</div>
