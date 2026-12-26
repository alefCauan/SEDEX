# SEDEX

Simulação de um sistema de entregas em C, usando lista, fila e pilha.

## Como funciona
- **Clientes** (lista): cadastro, remoção por ID ou CPF e listagem. O programa já começa com 6 clientes.
- **Rota** (fila): ao abrir para pedidos, eles chegam aleatoriamente por 10 segundos. Pedidos do mesmo cliente ou endereço ficam juntos.
- **Não entregues** (pilha): guarda as entregas que falharam na primeira tentativa.
- **Devoluções** (fila): guarda o que falhou também na segunda.

Cada entrega muda a pontuação: +5 na primeira tentativa, +3 na segunda e -1 na devolução.

## Estrutura
- `header/delivery.h`: structs e protótipos
- `src/client/`, `src/route/`, `src/delivery/`: clientes, rota e entregas (com o menu)
- `src/allocation/`, `src/aux/`: alocação de memória e funções auxiliares

## Como executar
Requer GCC e Linux:

```bash
./build.sh
```

O CPF é simplificado e tem 5 dígitos.

## Autores
Alef Cauan e Gabriel Alves

## Licença
[MIT](LICENSE)
