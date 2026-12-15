# TutorIA

**Português** · [English](README.en.md)

Assistente de estudos que usa a API do Google Gemini para criar resumos, quizzes e flashcards e responder a dúvidas a partir de textos ou PDFs.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Funcionalidades

- Resumos de textos ou PDFs, em Markdown
- Quizzes de múltipla escolha, com gabarito
- Flashcards para memorização
- Respostas a dúvidas, com ou sem material de apoio
- Cadastro, login e perfil de usuário

## Tecnologias

| Camada | Escolha |
|---|---|
| Back-end | Java 24 com Spark Framework |
| IA | Google Gemini API (`gemini-2.0-flash`) |
| Banco de dados | PostgreSQL |
| Autenticação | JWT, com senhas protegidas por BCrypt |
| PDF | Apache PDFBox |
| Interface | HTML, CSS e JavaScript |

## Como executar

```bash
git clone https://github.com/maria-brito15/TutorIA.git
cd TutorIA
```

É preciso ter JDK 24, Maven, PostgreSQL e uma chave da API do Gemini, criada no [Google AI Studio](https://aistudio.google.com/).

1. Crie o banco de dados. A tabela é criada na primeira execução.

   ```sql
   CREATE DATABASE tutoria;
   ```

2. Copie o arquivo de configuração e preencha os valores:

   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```

   | Propriedade | Descrição |
   |---|---|
   | `db.url`, `db.user`, `db.password` | Conexão com o PostgreSQL |
   | `jwt.secret` | Segredo do JWT, com pelo menos 32 caracteres |
   | `ai.api.key` | Chave da API do Gemini |

3. Compile e inicie:

   ```bash
   mvn clean install
   mvn exec:java -Dexec.mainClass="com.tutoria.App"
   ```

A aplicação fica em `http://localhost:4567`.

## Estrutura do projeto

```
src/main/java/com/tutoria/
├── App.java       # inicia o servidor e as rotas
├── controller/    # rotas de IA, login e usuário
├── service/       # chamadas ao Gemini, JWT e regras de usuário
├── dao/           # acesso ao PostgreSQL
├── model/         # quiz, flashcard, resumo, dúvida e usuário
└── util/          # configuração, leitura de PDF e testes das rotas
src/main/resources/public/   # interface web
```

## API

As rotas marcadas com "Sim" exigem o cabeçalho `Authorization: Bearer <token>`.

| Método | Rota | Descrição | Login |
|---|---|---|---|
| `POST` | `/register` | Cria um usuário | Não |
| `POST` | `/login` | Retorna o token | Não |
| `POST` | `/logout` | Encerra a sessão | Sim |
| `GET` | `/me` | Dados do usuário | Sim |
| `PUT` | `/me/nome`, `/me/senha` | Altera nome ou senha | Sim |
| `POST` | `/api/ai/resumir/texto`, `/api/ai/resumir/pdf` | Cria um resumo | Sim |
| `POST` | `/api/ai/quiz/texto`, `/api/ai/quiz/pdf` | Cria um quiz | Sim |
| `POST` | `/api/ai/flashcards/texto`, `/api/ai/flashcards/pdf` | Cria flashcards | Sim |
| `POST` | `/api/ai/perguntar` | Responde a uma pergunta | Sim |
| `POST` | `/api/ai/perguntar/contexto`, `/api/ai/perguntar/pdf` | Responde com material de apoio | Sim |
| `GET` | `/health` | Verifica o servidor | Não |
| `GET` | `/api/ai/health` | Verifica o serviço de IA | Sim |

Exemplo:

```http
POST http://localhost:4567/api/ai/quiz/texto
Authorization: Bearer <token>
Content-Type: application/json

{ "conteudo": "A fotossíntese é...", "titulo": "Biologia", "numeroQuestoes": 5 }
```

## Limites

| Item | Limite |
|---|---|
| Texto | 100.000 caracteres |
| Material de apoio | 50.000 caracteres |
| Pergunta | 1.000 caracteres |
| PDF | 25 MB, com texto selecionável |
| Quiz | 1 a 20 questões |
| Flashcards | 1 a 50 cartões |
| Token de login | 24 horas |

## Solução de problemas

- **"Token inválido ou expirado":** faça login de novo e confira o cabeçalho da requisição.
- **"Erro ao comunicar com serviço de IA":** confira a chave do Gemini e o limite de uso da sua conta.
- **Falha na conexão com o banco:** confira se o PostgreSQL está ativo e teste com `psql -U seu_usuario -d tutoria`.
- **PDF sem texto:** arquivos digitalizados como imagem não são lidos.

## Telas

**Painel**

![Painel](prints/dashboard.png)

**Resumo**

![Resumo](prints/resumir_conteudo_exemplo.png)

**Quiz**

![Quiz](prints/gerar_quiz_exemplo.png)

**Flashcards**

![Flashcards](prints/gerar_flashcard_exemplo.png)

**Dúvidas**

![Dúvidas](prints/tirar_duvida_exemplo.png)

**Perfil**

![Perfil](prints/perfil.png)

---

Desenvolvido por [Maria Brito](https://mariabdev.netlify.app/)
