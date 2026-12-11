<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141321,50:4a1942,100:141321&height=210&section=header&text=%D0%9F%D1%80%D0%B8%D0%B2%D0%B5%D1%82,%20%D1%8F%20%D0%90%D0%BB%D0%B5%D0%BA%D1%81%D0%B5%D0%B9&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Python%20Backend%20/%20AI%20/%20RAG%20/%20Data&descAlignY=58&descSize=18" width="100%"/>

<a href="https://t.me/alezovv"><img src="https://img.shields.io/badge/Telegram-@alezovv-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"/></a>
<a href="mailto:alezovv2523@gmail.com"><img src="https://img.shields.io/badge/Email-alezovv2523%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/Alezovv/neetcode-submissions-kd2q4x92"><img src="https://img.shields.io/badge/NeetCode-Blind75-00C853?style=for-the-badge&logo=leetcode&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Москва_(UTC+3)-2C5364?style=for-the-badge&logo=googlemaps&logoColor=white"/>

</div>

<br/>

Разрабатываю асинхронные backend-сервисы на Python, автономные offline AI/RAG-пайплайны, аналитические SQL-витрины (PostgreSQL) и системное ПО (C/C++, Linux). Учусь в **МАИ** («Фундаментальная информатика и ИТ»), прошёл программы **Яндекс Практикума** (Backend Python), **VK Education** (Системное программирование) и **Яндекс Лицея** (Go). Готов к **full-time (40 ч/нед)** в Москве гибрид или удалённо. Английский — B1–B2.

<br/>

## 📌 Главное за 30 секунд

<table>
<tr><td><b><a href="https://github.com/Alezovv/document-registry">DocumentRegistry</a></b></td><td>Offline-first AI-пайплайн распознавания PDF/сканов: PaddleOCR (ONNX) → RuBERT / llama.cpp → SQLite (WAL) · Memory Governor · portable-сборка</td></tr>
<tr><td><b><a href="https://github.com/Alezovv/RosEltorg">Smart Procurement Service</a></b></td><td>Offline двухэтапный RAG (хакатон RosEltorg 2026): PostgreSQL pgvector (ivfflat) + ОКПД2-префильтр → реранжирование rubert-tiny2 · Docker</td></tr>
<tr><td><b><a href="https://github.com/Alezovv/PRICETRACKER_API">PriceTracker</a> &amp; <a href="https://github.com/Alezovv/contract-accounting-api">Contract API</a></b></td><td>Асинхронные FastAPI-сервисы: PostgreSQL, SQLAlchemy, Alembic (migrator), Redis TTL-кэш, Celery (beat + worker), Swagger/OpenAPI</td></tr>
<tr><td><b><a href="https://github.com/Alezovv/db-labs">SQL</a> &amp; <a href="https://github.com/Alezovv/mai_labs_machine_learning">ML / Data</a></b></td><td>PostgreSQL 17 (PL/pgSQL, оконные функции, MATERIALIZED VIEW) · Pandas/Jupyter: скоринг RiskScore &amp; LoanApproved, DecisionTree с нуля</td></tr>
<tr><td><b><a href="https://github.com/Alezovv/cw_database">Custom DBMS</a> &amp; <a href="https://github.com/Alezovv/e2ee-messenger-rc5-twofish">E2EE Messenger</a></b></td><td>Своя файловая СУБД на C++14 (B*+-дерево: <b>O(n) → O(log n)</b>, String Interning) · E2EE-мессенджер с криптобиблиотекой с нуля (RC5, Twofish, DES, DEAL, DH)</td></tr>
</table>

<br/>

## 🚀 Ключевые проекты

<br/>

### 📄&nbsp; [DocumentRegistry](https://github.com/Alezovv/document-registry)
<sub>offline-first AI-система распознавания и структурированного учёта документов</sub>

Автономное desktop-приложение для Windows: берёт поток PDF и сканов, распознаёт текст локально без облачных API, извлекает реквизиты и ведёт структурированный реестр с экспортом в Excel/CSV.

| Слой | Реализация | Зачем |
|---|---|---|
| OCR-пайплайн | `PyMuPDF` → `PaddleOCR (PP-OCRv5 Mobile ONNX)` через `ONNX Runtime` | Пропуск OCR для PDF с текстовым слоем, быстрый локальный инференс без GPU |
| Извлечение реквизитов | `RuBERT` (NER) / `llama.cpp (GGUF)` + эвристики + память исправлений | Автозаполнение номера, даты, контрагента, темы и исполнителя с адаптацией под пользователя |
| Надёжность и память | `SQLite (WAL)`, `Memory Governor`, дедупликация по `SHA-256` | Контроль потребления ОЗУ при локальном инференсе и защита от дублей |
| Доставка | `PyInstaller` (runtime + ONNX-модели) + изолированный апдейтер с откатом | Работает «из коробки» на закрытых контурах без интернета и установки Python |

<p>
<img src="https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/>
<img src="https://img.shields.io/badge/PaddleOCR-2932E1?style=flat-square"/>
<img src="https://img.shields.io/badge/llama.cpp-111111?style=flat-square"/>
<img src="https://img.shields.io/badge/SQLite_WAL-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white"/>
</p>

<br/>

### 🔎&nbsp; [Smart Procurement Service](https://github.com/Alezovv/RosEltorg)
<sub>offline RAG-сервис семантического подбора закупок · хакатон RosEltorg 2026</sub>

Интеллектуальный бэкенд для сопоставления тысяч сложных товарных номенклатур с тендерами в закрытом контуре безопасности.

- **Двухэтапный поиск:** пред-фильтрация по справочнику ОКПД2 + векторный поиск Top-K в `PostgreSQL (pgvector, индекс ivfflat)` → реранжирование через `rubert-tiny2`.
- **Неблокирующий API:** тяжёлый матчинг вынесен в `run_in_executor` внутри асинхронного `FastAPI`; выгрузка итоговых отчётов напрямую в Excel (`.xlsx`).
- **Полный offline:** веса эмбеддинг-моделей предкэшированы внутри Docker-образа — сервис поднимается через `docker compose up` без обращений к внешним облачным LLM.

<p>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Sentence--Transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 📈&nbsp; [PriceTracker API](https://github.com/Alezovv/PRICETRACKER_API) &amp; [Contract Accounting API](https://github.com/Alezovv/contract-accounting-api)
<sub>асинхронные Python Backend-сервисы с очередями, кэшем и миграциями</sub>

- **PriceTracker API:** периодический сбор рыночных котировок (`CoinGecko`) через `Celery (beat + worker)` и `Redis` (брокер + TTL-кэш для снятия нагрузки с внешнего API). CRUD на `FastAPI` + автодокументация `Swagger/OpenAPI`, история в `PostgreSQL`, отдельный `migrator`-сервис `Alembic` в `Docker Compose`.
- **Contract Accounting API:** REST API и реляционная схема БД для учёта договоров с контрагентами, взаиморасчётов и контроля дебиторской задолженности (`FastAPI`, `SQLAlchemy`, `PostgreSQL`, `Alembic`, `Docker`).

<p>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
<img src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
</p>

<br/>

### 🗄️&nbsp; [Custom Relational DBMS](https://github.com/Alezovv/cw_database)
<sub>файловая реляционная СУБД и движок хранения с нуля на C++14</sub>

- **Индексирование:** реализовано самобалансирующееся **`B*+-дерево`** с адресацией по файловым смещениям (offsets) без дублирования записей — сложность выборки `SELECT ... WHERE` снижена с **`O(n)` до `O(log n)`**.
- **SQL-движок:** собственный парсер и исполнитель DDL/DML (`CREATE`, `DROP`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`), строгая типизация, ограничения `NOT_NULL` / `UNIQUE`, вывод в JSON, режимы REPL и batch.
- **Память:** дедупликация строк (**String Interning** / паттерн Flyweight) для снижения аллокаций RAM.

<p>
<img src="https://img.shields.io/badge/C%2B%2B14-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/B*+--Tree-1B365D?style=flat-square"/>
<img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white"/>
</p>

<br/>

## 📊 Data, ML &amp; Инженерная база

| | Проект | Что внутри |
|---|---|---|
| 🐘 | [**PostgreSQL 17 Analytical SQL**](https://github.com/Alezovv/db-labs) | Проектирование БД медицинской ИС в Docker + аналитические сценарии: **оконные функции (Window Functions)**, `VIEW`, `MATERIALIZED VIEW`, `PL/pgSQL` |
| 🧠 | [**ML &amp; Data Analysis Labs**](https://github.com/Alezovv/mai_labs_machine_learning) | Воспроизводимые ноутбуки (`Pandas`, `NumPy`, `Matplotlib`, `Jupyter`): EDA, скоринг **RiskScore** (регрессия) и **LoanApproved** (классификация и ансамбли), модуль `DecisionTree` с нуля, кластеризация |
| 🔐 | [**E2EE Secure Messenger**](https://github.com/Alezovv/e2ee-messenger-rc5-twofish) | Мессенджер со сквозным шифрованием на `C# / .NET` и собственной криптобиблиотекой с нуля (RC5, Twofish, DES, DEAL, сеть Фейстеля, Диффи–Хеллман, 7 режимов шифрования, 4 режима набивки, zero-retention бэкенд) |
| 🧪 | [**Django + Pytest**](https://github.com/Alezovv/django_sprint4) | Веб-сервис на Django с набором автоматических тестов на `Pytest` |
| 📐 | [**Rigid Body Simulation**](https://github.com/Alezovv/Python_Project) | Интерполяция матриц трансформации твёрдого тела в 3D (`NumPy`, `SciPy`, `OpenGL`) + регрессионная модель на датасете `PyBullet/Blender` |

<br/>

## 🏆 Хакатоны и достижения

<table>
<tr>
<td width="28%"><b>RosEltorg 2026</b><br/><sub>апрель 2026</sub></td>
<td>Разработка прототипа offline RAG-сервиса для автоматического подбора госзакупок под сложные номенклатуры: двухэтапный поиск (пред-фильтр <code>ОКПД2</code> + <code>pgvector ivfflat</code> → реранжирование <code>rubert-tiny2</code>), объяснимый топ-3 (<code>reason</code>), батчевая векторизация и экспорт в <code>.xlsx</code> (<code>FastAPI</code>, <code>PostgreSQL</code>, <code>Docker</code>).</td>
</tr>
<tr>
<td><b>Хакатон Т1 × МАИ</b><br/><sub>команда «Бижбуляк» · UI/UX &amp; Product Design</sub></td>
<td>Спроектировал UX/UI-архитектуру, пользовательские сценарии и интерфейс финтех-платформы для умного подбора и сравнения кредитных карт под структуру расходов (анализ кэшбэка, бонусов, ставок и льготных периодов); обеспечил быструю передачу макетов и дизайн-системы в разработку на <code>React</code> в условиях жёстких дедлайнов.</td>
</tr>
<tr>
<td><b>Алгоритмы и олимпиадная практика</b><br/><sub><a href="https://github.com/Alezovv/neetcode-submissions-kd2q4x92">NeetCode</a> · <a href="https://github.com/Alezovv/Summer_Practice_2026">МАИ 2026</a></sub></td>
<td>Регулярная практика алгоритмов и структур данных на Python (Blind 75 / NeetCode Roadmap) и технологическая практика МАИ по треку «Олимпиадное программирование».</td>
</tr>
</table>

<br/>

## 🛠 Стек

<table>
<tr>
<td valign="top" width="50%">

**Backend &amp; Databases**

<table><tr><td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/PL/pgSQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white"/>
<img src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square"/>
<img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
</td></tr></table>

<br/>

**Systems &amp; DevOps**

<table><tr><td>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>
<img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux_Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
</td></tr></table>

</td>
<td valign="top" width="50%">

**AI / RAG / OCR**

<table><tr><td>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Sentence--Transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/>
<img src="https://img.shields.io/badge/PaddleOCR-2932E1?style=flat-square"/><br/>
<img src="https://img.shields.io/badge/llama.cpp-111111?style=flat-square"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
</td></tr></table>

<br/>

**Data Analysis &amp; ML**

<table><tr><td>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white"/><br/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
<img src="https://img.shields.io/badge/Excel_/_CSV-217346?style=flat-square"/>
</td></tr></table>

</td>
</tr>
</table>

<br/>

## ✅ Как я работаю

- **Понимание «под капотом».** Не ограничиваюсь фреймворками — разбираюсь, как устроены B-деревья, память, криптография и индексы СУБД.
- **Offline-first и воспроизводимость.** Сервисы поднимаются одной командой (`docker compose up`) или поставляются автономным бинарником без зависимости от внешних облачных API.
- **Контроль ресурсов.** В AI- и бэкенд-пайплайнах сразу думаю о памяти, кэшировании (TTL), дедупликации и асинхронности.

<br/>

<div align="center">

<a href="https://github.com/Alezovv/neetcode-submissions-kd2q4x92">
  <img src="https://img.shields.io/badge/NeetCode-Roadmap_Progress-00C853?style=for-the-badge&logo=leetcode&logoColor=white" />
</a>
<img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&label=Solved&query=%24.length&url=https%3A%2F%2Fapi.github.com%2Frepos%2FAlezovv%2Fneetcode-submissions-kd2q4x92%2Fcontents%2FData%2520Structures%2520%2526%2520Algorithms&logo=leetcode&logoColor=black&color=FFA116" />
<img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&label=Submissions&query=%24%5B0%5D.contributions&url=https%3A%2F%2Fapi.github.com%2Frepos%2FAlezovv%2Fneetcode-submissions-kd2q4x92%2Fcontributors&color=26A5E4" />

<br/><br/>

<img src="https://github-readme-stats-fast.vercel.app/api?username=Alezovv&show_icons=true&theme=radical&hide_border=true&include_all_commits=true&count_private=true" height="165" alt="GitHub Stats"/>
<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=Alezovv&layout=compact&theme=radical&hide_border=true&langs_count=6" height="165" alt="Top Languages"/>

<br/><br/>

[Telegram](https://t.me/alezovv) · [alezovv2523@gmail.com](mailto:alezovv2523@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141321,50:4a1942,100:141321&height=95&section=footer" width="100%"/>

</div>
