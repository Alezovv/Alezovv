<h1 align="center">Привет, я Алексей! 👋</h1>
<p align="center">
  <b>Python Backend • AI / RAG Engineer • Data & Systems</b>
  <br>
  Python • SQL (PostgreSQL) • FastAPI • Offline RAG / LLM • C++ • Go
  <br>
  <i>Open to work: full-time (40 ч/нед), Москва / гибрид / удалённо</i>
</p>

<p align="center">
  <a href="https://t.me/alezovv" target="_blank"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="mailto:alezovv2523@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/Alezovv/neetcode-submissions-kd2q4x92" target="_blank"><img src="https://img.shields.io/badge/NeetCode-Blind75-00C853?style=for-the-badge&logo=leetcode&logoColor=white" alt="NeetCode" /></a>
</p>

---

### 🚀 Обо мне

* ⚙️ **Фокус:** Асинхронные backend-сервисы на Python, проектирование и аналитика БД (PostgreSQL), автономные offline AI/RAG-пайплайны и системное программирование.
* 🎓 **Образование и курсы:** **МАИ** («Фундаментальная информатика и ИТ»), **Яндекс Практикум** (Backend Python), **VK Education** (Системное программирование: C/C++, Linux, IPC, сокеты), **Яндекс Лицей** (Go).
* 💻 **Подход:** Основная ОС - **Ubuntu**. Люблю чистую архитектуру, воспроизводимые сборки в Docker, строгую типизацию и автоматизацию рутины.
* 🧠 **Алгоритмы:** Регулярная практика алгоритмов и структур данных (NeetCode / Blind 75 + практика по олимпиадному программированию в МАИ).

---

### 🛠️ Стек технологий

<div align="center">

| Категория | Стек и технологии |
| :--- | :--- |
| **Языки** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) |
| **Backend & API** | `FastAPI` `Django` `REST API` `Swagger / OpenAPI` `Asyncio` `SQLAlchemy` `Alembic` `Pytest` `Clean Architecture` |
| **Базы данных & Очереди** | `PostgreSQL 17` `PL/pgSQL` `Window Functions` `pgvector` `SQLite (WAL)` `Redis` `Celery` `RabbitMQ` |
| **AI / ML & Data** | `Offline RAG` `Sentence-Transformers (rubert-tiny2)` `PaddleOCR` `ONNX Runtime` `llama.cpp (GGUF)` `Pandas` `NumPy` `SciPy` `Matplotlib` `Jupyter` |
| **Systems & DevOps** | `Docker` `Docker Compose` `Linux (Ubuntu)` `GitHub Actions` `PyInstaller` `CMake` `GDB` `Valgrind` `POSIX Threads` |

</div>

---

### 💼 Избранные проекты

#### 🤖 AI, Offline RAG & Document Pipelines

* **[DocumentRegistry](https://github.com/Alezovv/document-registry)** *(Python 3.12, PySide6, PaddleOCR ONNX, RuBERT, llama.cpp, SQLite WAL)*
  * Автономное (offline-first) приложение для распознавания сканов/PDF и структурированного учёта документов без облачных API.
  * Пайплайн: `PyMuPDF` → `PaddleOCR (ONNX Runtime)` → `RuBERT / llama.cpp (GGUF)` → `SQLite (WAL)`. Внедрены Memory Governor, дедупликация (SHA-256), экспорт в Excel/CSV и автообновление с откатом.
* **[Smart Procurement Service](https://github.com/Alezovv/RosEltorg)** *(FastAPI, PostgreSQL pgvector, rubert-tiny2, Docker)*
  * Сервис семантического подбора закупок под сложные номенклатуры (хакатон **RosEltorg 2026**).
  * Двухэтапный **Offline RAG**: векторный поиск Top-K (`pgvector`, `ivfflat`) с пред-фильтрацией по ОКПД2 → реранжирование через `rubert-tiny2`. Модели предкэшированы в Docker-образе, экспорт отчётов в `.xlsx`.

#### 🌐 Backend & Distributed Services

* **[PriceTracker API](https://github.com/Alezovv/PRICETRACKER_API)** *(FastAPI, Celery, Redis, PostgreSQL, Alembic, Docker Compose)*
  * Асинхронный сервис мониторинга котировок (CoinGecko) с планировщиком `Celery (beat + worker)`, кэшированием в `Redis` (TTL), Swagger/OpenAPI и отдельным `migrator`-сервисом Alembic.
* **[Contract Accounting API](https://github.com/Alezovv/contract-accounting-api)** *(FastAPI, SQLAlchemy, PostgreSQL, Alembic, Docker)*
  * REST API для учёта договоров, взаиморасчётов с контрагентами и контроля дебиторской задолженности.

#### 📊 Data Analysis, ML & SQL

* **[ML & Data Analysis Labs](https://github.com/Alezovv/mai_labs_machine_learning)** *(Python, Pandas, NumPy, Matplotlib, Jupyter)*
  * Воспроизводимые исследования: EDA и визуализация, модели скоринга (**RiskScore** — линейная регрессия, **LoanApproved** — классификация и ансамбли), собственный модуль `DecisionTree`, кластеризация и понижение размерности.
* **[PostgreSQL 17 Analytical SQL & DB Design](https://github.com/Alezovv/db-labs)** *(PostgreSQL 17, PL/pgSQL, Docker)*
  * Проектирование БД медицинской ИС и аналитический слой: оконные функции (Window Functions), `VIEW`, `MATERIALIZED VIEW` и процедуры на `PL/pgSQL`.

#### ⚡ Systems, Cryptography & Simulation

* **[Custom Relational DBMS & Storage Engine](https://github.com/Alezovv/cw_database)** *(C++14, B\*+-Tree, File I/O)*
  * Файловая реляционная СУБД с нуля: собственный SQL-интерпретатор (DDL/DML), самобалансирующееся `B*+-дерево` (ускорение `SELECT ... WHERE` с `O(n)` до `O(log n)`) и `String Interning` (Flyweight).
* **[E2EE Secure Messenger](https://github.com/Alezovv/e2ee-messenger-rc5-twofish)** *(C# / .NET, Multithreading, Cryptography)*
  * Мессенджер со сквозным шифрованием и собственной криптобиблиотекой (RC5, Twofish, DES, DEAL, обмен ключами Диффи–Хеллмана, zero-retention бэкенд).
* **[Rigid Body Interpolation & Simulation](https://github.com/Alezovv/Python_Project)** *(Python, NumPy, SciPy, OpenGL, PyBullet)*
  * Интерполяция траекторий твёрдого тела в 3D и регрессионная модель для предсказания промежуточных состояний.

---

### 🏆 Хакатоны и достижения

* **RosEltorg 2026** — разработал прототип offline RAG-пайплайна для семантического сопоставления тысяч позиций номенклатуры с тендерами.
* **Авиахакатон 2025 (МАИ / Т1)** — трек «Системный взлёт»: проектирование отказоустойчивой архитектуры высоконагруженного сервиса в сжатые сроки.

---

### 🧩 Алгоритмическая подготовка и статистика

<p align="center">
  <a href="https://github.com/Alezovv/neetcode-submissions-kd2q4x92">
    <img src="https://img.shields.io/badge/NeetCode-Roadmap_Progress-00C853?style=for-the-badge&logo=leetcode&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&label=Solved&query=%24.length&url=https%3A%2F%2Fapi.github.com%2Frepos%2FAlezovv%2Fneetcode-submissions-kd2q4x92%2Fcontents%2FData%2520Structures%2520%2526%2520Algorithms&logo=leetcode&logoColor=black&color=FFA116" />
  <img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&label=Submissions&query=%24%5B0%5D.contributions&url=https%3A%2F%2Fapi.github.com%2Frepos%2FAlezovv%2Fneetcode-submissions-kd2q4x92%2Fcontributors&color=26A5E4" />
</p>

<p align="center">
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api?username=Alezovv&show_icons=true&theme=radical&include_all_commits=true&count_private=true" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=Alezovv&layout=compact&theme=radical&langs_count=6" alt="Top Languages" />
</p>

---

### 📫 Контакты

* **Telegram:** [@alezovv](https://t.me/alezovv)
* **Email:** [alezovv2523@gmail.com](mailto:alezovv2523@gmail.com)
* **Локация:** Москва (UTC+3)
