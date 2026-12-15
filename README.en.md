# TutorIA

[Português](README.md) · **English**

A study assistant that uses the Google Gemini API to create summaries, quizzes and flashcards and to answer questions based on text or PDFs. The interface is in Portuguese.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Features

- Summaries of text or PDFs, in Markdown
- Multiple-choice quizzes, with answer key
- Flashcards for memorization
- Answers to questions, with or without supporting material
- User sign-up, login and profile

## Tech stack

| Layer | Choice |
|---|---|
| Back end | Java 24 with Spark Framework |
| AI | Google Gemini API (`gemini-2.0-flash`) |
| Database | PostgreSQL |
| Authentication | JWT, with passwords hashed by BCrypt |
| PDF | Apache PDFBox |
| Interface | HTML, CSS and JavaScript |

## Getting started

```bash
git clone https://github.com/maria-brito15/TutorIA.git
cd TutorIA
```

You need JDK 24, Maven, PostgreSQL and a Gemini API key, created in [Google AI Studio](https://aistudio.google.com/).

1. Create the database. The table is created on the first run.

   ```sql
   CREATE DATABASE tutoria;
   ```

2. Copy the configuration file and fill in the values:

   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```

   | Property | Description |
   |---|---|
   | `db.url`, `db.user`, `db.password` | PostgreSQL connection |
   | `jwt.secret` | JWT secret, with at least 32 characters |
   | `ai.api.key` | Gemini API key |

3. Build and start:

   ```bash
   mvn clean install
   mvn exec:java -Dexec.mainClass="com.tutoria.App"
   ```

The application runs at `http://localhost:4567`.

## Project structure

```
src/main/java/com/tutoria/
├── App.java       # starts the server and the routes
├── controller/    # AI, login and user routes
├── service/       # Gemini calls, JWT and user rules
├── dao/           # PostgreSQL access
├── model/         # quiz, flashcard, summary, question and user
└── util/          # configuration, PDF reading and route tests
src/main/resources/public/   # web interface
```

## API

Routes marked "Yes" require the `Authorization: Bearer <token>` header.

| Method | Route | Description | Login |
|---|---|---|---|
| `POST` | `/register` | Creates a user | No |
| `POST` | `/login` | Returns the token | No |
| `POST` | `/logout` | Ends the session | Yes |
| `GET` | `/me` | User details | Yes |
| `PUT` | `/me/nome`, `/me/senha` | Changes the name or password | Yes |
| `POST` | `/api/ai/resumir/texto`, `/api/ai/resumir/pdf` | Creates a summary | Yes |
| `POST` | `/api/ai/quiz/texto`, `/api/ai/quiz/pdf` | Creates a quiz | Yes |
| `POST` | `/api/ai/flashcards/texto`, `/api/ai/flashcards/pdf` | Creates flashcards | Yes |
| `POST` | `/api/ai/perguntar` | Answers a question | Yes |
| `POST` | `/api/ai/perguntar/contexto`, `/api/ai/perguntar/pdf` | Answers using supporting material | Yes |
| `GET` | `/health` | Checks the server | No |
| `GET` | `/api/ai/health` | Checks the AI service | Yes |

Example:

```http
POST http://localhost:4567/api/ai/quiz/texto
Authorization: Bearer <token>
Content-Type: application/json

{ "conteudo": "Photosynthesis is...", "titulo": "Biology", "numeroQuestoes": 5 }
```

## Limits

| Item | Limit |
|---|---|
| Text | 100,000 characters |
| Supporting material | 50,000 characters |
| Question | 1,000 characters |
| PDF | 25 MB, with selectable text |
| Quiz | 1 to 20 questions |
| Flashcards | 1 to 50 cards |
| Login token | 24 hours |

## Troubleshooting

- **"Token inválido ou expirado" (invalid or expired token):** log in again and check the request header.
- **"Erro ao comunicar com serviço de IA" (AI service error):** check the Gemini key and your account's usage limit.
- **Database connection failure:** check that PostgreSQL is running and test with `psql -U your_user -d tutoria`.
- **PDF without text:** files scanned as images cannot be read.

## Screens

**Dashboard**

![Dashboard](prints/dashboard.png)

**Summary**

![Summary](prints/resumir_conteudo_exemplo.png)

**Quiz**

![Quiz](prints/gerar_quiz_exemplo.png)

**Flashcards**

![Flashcards](prints/gerar_flashcard_exemplo.png)

**Questions**

![Questions](prints/tirar_duvida_exemplo.png)

**Profile**

![Profile](prints/perfil.png)

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
