# 💬 HyvexIA Desktop

Aplicativo **desktop** de chat com inteligência artificial, feito em **Java 21 + JavaFX**. Cada usuário tem conta própria, conversas salvas e uma **base de conhecimento** pessoal que a IA consulta para responder com mais contexto.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-1572B6)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

## ✨ Funcionalidades

- 🔐 **Cadastro e login** de usuários, com senhas protegidas por hash (BCrypt)
- 💬 **Chat com IA** usando a API da [Groq](https://groq.com/) (modelo `openai/gpt-oss-20b`), com o histórico da conversa enviado a cada pergunta
- 🗂️ **Várias conversas** por usuário: criar, renomear e excluir, tudo salvo no MongoDB
- 📚 **Base de conhecimento**: cadastre documentos (título, palavras-chave e texto) e a IA usa os mais relevantes como contexto na resposta (busca por palavras-chave, ao estilo RAG)
- 🌗 **Tema claro e escuro**
- 🚀 Tela de abertura (splash) animada

## 🧱 Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | JavaFX 21 (controls, FXML, WebView) |
| Linguagem | Java 21 |
| Banco de dados | MongoDB (driver `mongodb-driver-sync`) |
| IA | API da Groq (HTTP + Jackson) |
| Segurança | jBCrypt |
| Build | Maven |

## 🗺️ Estrutura

```
src/main/java/br/com/chatia/
├── MainApp.java        # ponto de entrada (splash → login)
├── config/             # conexão com o MongoDB
├── model/              # User, Conversation, Message, KnowledgeDocument
├── repository/         # acesso ao banco
├── service/            # autenticação, conversas, base de conhecimento, Groq
├── util/               # sessão do usuário logado
└── view/               # telas: Login, Cadastro, Principal, Base de conhecimento
```

## ▶️ Como rodar

### Pré-requisitos

- **JDK 21**
- **Maven**
- Um banco **MongoDB** (local ou [Atlas](https://www.mongodb.com/atlas))
- Uma chave de API da **Groq** ([console.groq.com](https://console.groq.com/))

### 1. Clone o projeto

```bash
git clone https://github.com/Liipez/ChatIA-Desktopp.git
cd ChatIA-Desktopp
```

### 2. Configure as variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `GROQ_API_KEY` | ✅ | Chave da API da Groq |
| `MONGODB_URI` | ✅ | String de conexão do MongoDB |
| `MONGODB_DATABASE` | ❌ | Nome do banco (padrão: `chatia`) |

```bash
export GROQ_API_KEY="sua-chave"
export MONGODB_URI="mongodb://localhost:27017"
```

No Windows (PowerShell):

```powershell
$env:GROQ_API_KEY="sua-chave"
$env:MONGODB_URI="mongodb://localhost:27017"
```

> 🔒 Nunca coloque suas chaves no código nem as envie ao GitHub.

### 3. Execute

```bash
mvn javafx:run
```

## 🧭 Como usar

1. Crie sua conta (senha com no mínimo 8 caracteres) e entre.
2. Clique em **Nova conversa** e escreva sua mensagem.
3. Em **Base de conhecimento**, salve textos sobre assuntos que você quer que a IA considere.
4. Use o botão de tema para alternar entre claro e escuro.

## 🛣️ Próximos passos

- [ ] Busca semântica na base de conhecimento (hoje é por palavras-chave)
- [ ] Respostas em streaming
- [ ] Empacotar como instalador (jpackage)

## 👨‍💻 Autor

**Luiz Felipe** — [LinkedIn](https://www.linkedin.com/in/luiz-felipe-rodrigues-gusm%C3%A3o-5462b234b) · [GitHub](https://github.com/Liipez)
