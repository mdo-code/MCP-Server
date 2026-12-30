# MCP-Server-Demo

Demo-Projekt für das [Model Context Protocol (MCP)](https://modelcontextprotocol.io) mit Spring Boot und Spring AI. Es besteht aus einem MCP-Server und einem MCP-Client als Maven-Module.

> **Stand:** Grundgerüst. Der Server startet und beantwortet MCP-Anfragen, bietet aber noch keine Tools, Resources oder Prompts an. Der Client ist noch nicht mit dem Server verbunden und beendet sich nach dem Start wieder.

## Module

| Modul | Beschreibung | Starter |
|---|---|---|
| [`mcp-server`](mcp-server) | MCP-Server über Streamable HTTP (synchron) | `spring-ai-starter-mcp-server-webmvc` |
| [`mcp-client`](mcp-client) | MCP-Client | `spring-ai-starter-mcp-client` |

## Voraussetzungen

- JDK 27
- Maven muss nicht installiert sein, der Wrapper (`./mvnw`) liegt bei

Spring Boot (4.2.1) und Spring AI (2.1.1) werden in der [`pom.xml`](pom.xml) im Hauptverzeichnis verwaltet.

## Bauen und testen

```bash
./mvnw package   # baut beide Module und führt die Tests aus
./mvnw test      # nur Tests
```

## Server starten

```bash
java -jar mcp-server/target/mcp-server-0.0.1-SNAPSHOT.jar
```

Der MCP-Endpoint ist danach unter `http://localhost:8081/mcp` erreichbar. Ist der Port belegt, lässt er sich mit `--server.port=18080` ändern.

Schnelltest mit einer `initialize`-Anfrage:

```bash
curl -i http://localhost:8080/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

Die Antwort enthält den Servernamen `ai-mcp-server` und im Header eine `Mcp-Session-Id`.

## Client starten

```bash
./mvnw -pl mcp-client spring-boot:run
```

## Konfiguration

- Server: [`mcp-server/src/main/resources/application.yaml`](mcp-server/src/main/resources/application.yaml) (Port, Name, Version, Protokoll)
- Client: [`mcp-client/src/main/resources/application.yaml`](mcp-client/src/main/resources/application.yaml)
