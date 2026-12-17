# apiws

Backend em Go para criar salas temporárias e retransmitir mensagens entre clientes por WebSocket. O frontend que consome este serviço é o [Super Jogo da Velha](https://github.com/matheusdsilva01/super-tic-tac-toe).

## Como funciona

- `POST /create-room` gera um identificador aleatório e registra a sala.
- Os jogadores conectam em `/ws?id=<room-id>`. Cada sala aceita até dois clientes.
- Mensagens recebidas de um cliente são encaminhadas como texto ao outro cliente conectado. O serviço atua como retransmissor: não interpreta as regras da partida nem mantém uma cópia do tabuleiro.
- A lista de salas fica na variável global `rooms`, um `map[string]Room` em memória. Cada `Room` contém seu nome, as conexões WebSocket e o horário de expiração. Não há banco de dados nem persistência em disco.
- Salas sem clientes expiram oito minutos após a criação; uma rotina verifica a expiração a cada 30 segundos. Salas com clientes conectados não são removidas pelo TTL.
- Quando uma conexão termina, o servidor fecha as demais conexões daquela sala e remove a sala do mapa. Se o processo reiniciar, todas as salas existentes são perdidas.

Como o mapa existe apenas na memória de uma instância, os dados não são compartilhados entre múltiplas instâncias do serviço.

## Requisitos e execução local

É necessário Go na versão indicada em `go.mod` ou compatível.

```bash
go run .
```

Por padrão, o servidor escuta na porta `8080`.

## Configuração

- `PORT`: porta HTTP/WebSocket. O padrão é `8080`.
- `ALLOWED_ORIGINS`: origens permitidas, separadas por vírgula. Sem essa variável, o servidor aceita qualquer origem (`*`).

Exemplo:

```bash
PORT=8080 ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001 go run .
```

## Endpoints

### `POST /create-room`

Cria uma sala e responde com status `201 Created` e um ID hexadecimal aleatório:

```json
{"id":"<room-id>"}
```

O ID contém 32 caracteres hexadecimais.

### `GET /ws?id=<room-id>`

Atualiza a conexão HTTP para WebSocket. O ID deve corresponder a uma sala existente e não expirada. Uma terceira conexão é recusada. Mensagens de texto recebidas são repassadas ao outro cliente da sala.

### `GET /`

Retorna uma resposta JSON simples, `{"Hello":"World"}`.
