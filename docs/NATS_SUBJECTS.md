# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-telemetry-hub.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-telemetry-hub.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-telemetry-hub.state.mcp.create` - Criação de novo MCP
- `mcp-telemetry-hub.state.mcp.update` - Atualização de MCP existente
- `mcp-telemetry-hub.state.mcp.delete` - Exclusão de MCP
- `mcp-telemetry-hub.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-telemetry-hub.state.events.>` - Todos os eventos de estado
- `mcp-telemetry-hub.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-telemetry-hub.state.events.template` - Eventos relacionados a templates
- `mcp-telemetry-hub.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-telemetry-hub.state.cache.invalidate` - Invalidação de cache
- `mcp-telemetry-hub.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-telemetry-hub.mcp.generate` - Geração de projeto MCP
- `mcp-telemetry-hub.mcp.validate` - Validação de projeto MCP
- `mcp-telemetry-hub.mcp.deploy` - Deploy de projeto MCP
- `mcp-telemetry-hub.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-telemetry-hub.mcp.handlers.>` - Todos os handlers MCP
- `mcp-telemetry-hub.mcp.handlers.tools` - Handlers de tools
- `mcp-telemetry-hub.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-telemetry-hub.ai.chat` - Requisições de chat
- `mcp-telemetry-hub.ai.rag` - Operações de RAG
- `mcp-telemetry-hub.ai.memory` - Operações de memória
- `mcp-telemetry-hub.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-telemetry-hub.ai.models.>` - Operações com modelos
- `mcp-telemetry-hub.ai.models.load` - Carregamento de modelo
- `mcp-telemetry-hub.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-telemetry-hub.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-telemetry-hub.infrastructure.storage.>` - Operações de storage
- `mcp-telemetry-hub.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-telemetry-hub.services.orchestration.>` - Operações de orquestração
- `mcp-telemetry-hub.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-telemetry-hub.monitoring.metrics.>` - Publicação de métricas
- `mcp-telemetry-hub.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-telemetry-hub.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-telemetry-hub.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-telemetry-hub.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-telemetry-hub.<componente>.<evento>` ou `mcp-telemetry-hub.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-telemetry-hub-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-telemetry-hub.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-telemetry-hub.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-telemetry-hub.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-telemetry-hub.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

