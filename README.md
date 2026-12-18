# Gidroizol GPT | Corporate RAG assistant
**Виталий Иванов · AI-assisted development**

[English](#english) · [Общее портфолио](https://github.com/Vitalii-kripto/ai-developer-portfolio)

## Задача
Нейроконсультант для поиска информации в корпоративной базе знаний и документации. Ответы формируются на основе извлечённого контекста, а не только общих знаний модели.

## Функциональность
- Подготовка документов и веб-материалов, разбиение на фрагменты и построение векторного индекса.
- Классификация запроса, выделение поисковых терминов, семантический поиск.
- Отбор релевантных фрагментов, оценка релевантности и генерация ответа с учётом контекста.
- История диалогов, Telegram-интерфейс, управление доступом и административные функции.

## Архитектура (обзор)
```mermaid
flowchart TD
  A[Documents / web pages] --> B[Parse and chunk]
  B --> C[Embeddings / FAISS]
  D[Telegram question] --> E[Classify and retrieve]
  C --> E
  E --> F[Select relevant context]
  F --> G[LLM response]
  G --> H[Telegram]
```
**Стек:** Python, LangChain, FAISS, OpenAI, Gemini, Aiogram, SQLAlchemy, SQLite, BeautifulSoup.

## Участие и ограничения
Практика проектирования RAG-систем, AI-assisted development, настройка обработки знаний и проверка результатов. Корпоративные документы, пользовательские данные, индекс и исходный код не публикуются. Схема описывает реализованные компоненты на высоком уровне; независимых метрик качества или заявления о промышленной эксплуатации нет.

## English
A corporate knowledge assistant using retrieval-augmented generation: document ingestion, chunking, vector retrieval, relevance selection, context-based generation and a Telegram interface. Built around Python, LangChain, FAISS and LLM APIs. This documentation-only showcase excludes private source code and knowledge-base content.

## Demonstration / Демонстрация
[Example query, evidence and expected answer (synthetic)](DEMO.md)
