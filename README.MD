# llm_fundamentals

A minimal Spring Boot application that exposes a REST endpoint to forward user prompts to Groq's OpenAI-compatible Chat Completions API using Spring's `RestClient`.

## Tech Stack

- **Java:** 27
- **Framework:** Spring Boot 4.2.1 (`spring-boot-starter-webmvc`)
- **HTTP Client:** Spring `RestClient`
- **Build Tool:** Maven (via bundled `mvnw` / `mvnw.cmd`)
- **External API:** Groq OpenAI-compatible Chat Completions (`POST https://api.groq.com/openai/v1/chat/completions`)

## Project Structure

```text
llm_fundamentals/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/meatproxy/llm_fundamentals/
    │   │   ├── LlmFundamentalsApplication.java   # Spring Boot entry point
    │   │   ├── config/
    │   │   │   └── RestClientConfig.java         # RestClient bean configuration
    │   │   ├── controller/
    │   │   │   └── ChatController.java           # HTTP endpoint layer
    │   │   └── service/
    │   │       └── ChatService.java              # Prompt building & API call logic
    │   └── resources/
    │       └── application.yml                   # App and LLM configuration
    └── test/
        └── java/com/meatproxy/llm_fundamentals/
            └── LlmFundamentalsApplicationTests.java
```

## Request Flow

```text
Client
  │
  │  GET /api/v1/chat?query=<your question>
  ▼
ChatController  (src/.../controller/ChatController.java)
  │
  │  Reads the `query` request param and calls chatService.chat(query)
  ▼
ChatService     (src/.../service/ChatService.java)
  │
  │  1. Builds request body with:
  │     - model:    ${llm.api.model}  (from env var LLM_MODEL)
  │     - messages: [system prompt, user prompt]
  │  2. Attaches header:
  │     - Authorization: Bearer ${llm.api.key}  (from env var API_KEY)
  │  3. Sends POST /v1/chat/completions via the injected RestClient bean
  ▼
RestClient Bean (src/.../config/RestClientConfig.java)
  │
  │  Base URL: ${llm.api.baseURL} (https://api.groq.com/openai)
  │  Full URL: https://api.groq.com/openai/v1/chat/completions
  ▼
Groq Chat Completions API
  │
  │  Returns JSON completion response
  ▼
ChatService -> ChatController -> Client
  (raw JSON string is returned directly as the HTTP response body)
```

### Step-by-Step Breakdown

1. **Startup (`LlmFundamentalsApplication.java`)**
   - `SpringApplication.run(...)` boots the Spring application context and embedded web server (port `8080`, configured via `server.port`).
   - Spring loads `application.yml` and resolves the placeholders `${API_KEY}` and `${LLM_MODEL}` from environment variables (or system properties).

2. **Client Bean Creation (`RestClientConfig.java`)**
   - `@Configuration` registers a singleton `RestClient` bean configured with `baseUrl` injected from `llm.api.baseURL` (currently `https://api.groq.com/openai`).
   - This bean is constructor-injected into `ChatService`.

3. **Incoming HTTP Request (`ChatController.java`)**
   - Mapped to base path `/api/v1` with a `@GetMapping("/chat")` handler.
   - Accepts a required query parameter: `query`.
   - Delegates directly to `chatService.chat(query)` and returns the result.

4. **Prompt Construction & Outbound Call (`ChatService.java`)**
   - Injects `llm.api.key` and `llm.api.model` via `@Value`.
   - Builds a `Map<String, Object>` payload matching the OpenAI Chat Completions schema:
     ```json
     {
       "model": "<LLM_MODEL>",
       "messages": [
         {
           "role": "system",
           "content": "You are a Senior AI Architect. Answer user questions precisely."
         },
         {
           "role": "user",
           "content": "<query>"
         }
       ]
     }
     ```
   - Issues a `POST` request to `/v1/chat/completions` with the `Authorization: Bearer <API_KEY>` header.
   - Retrieves the response body as a raw `String` (`.body(String.class)`) and returns it unchanged back through `ChatController`.

## Configuration

Defined in `src/main/resources/application.yml`:

| Property | Env Variable | Purpose |
| --- | --- | --- |
| `server.port` | — | HTTP server port (`8080`) |
| `spring.application.name` | — | Application name (`llm_fundamentals`) |
| `llm.api.model` | `LLM_MODEL` | Model identifier sent in the request payload |
| `llm.api.key` | `API_KEY` | Bearer token for the `Authorization` header |
| `llm.api.baseURL` | — | Base URL for the API (`https://api.groq.com/openai`; swap to `https://api.openai.com` for OpenAI) |

## Running the Application

1. Export the required environment variables:
   ```bash
   export API_KEY="your-groq-api-key"
   export LLM_MODEL="your-model-name"
   ```

2. Start the server using Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
   (On Windows, use `mvnw.cmd spring-boot:run`.)

3. Call the endpoint:
   ```text
   http://localhost:8080/api/v1/chat?query=Who is the POTUS
   ```
   Or using `curl` (URL-encoding spaces automatically):
   ```bash
   curl --get "http://localhost:8080/api/v1/chat" \
     --data-urlencode "query=Who is the POTUS"
   ```

4. Run tests (requires `API_KEY` and `LLM_MODEL` to be set so the Spring context can load):
   ```bash
   ./mvnw test
   ```

## Notes

- To use OpenAI directly (or another OpenAI-compatible provider), update `llm.api.baseURL` in `src/main/resources/application.yml` and provide a matching `API_KEY` and `LLM_MODEL`.
- The endpoint returns the raw JSON response string from the LLM API without parsing or extracting only the assistant's message content.
