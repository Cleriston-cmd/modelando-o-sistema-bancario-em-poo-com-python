# Sistema Bancário Simples

Este projeto é uma implementação em Python de um sistema bancário orientado a objetos.  
Ele foi desenvolvido como exercício de prática de classes, herança, composição e abstração.

## Funcionalidades

- Criar clientes (Pessoa Física)
- Criar contas correntes vinculadas a clientes
- Realizar depósitos
- Realizar saques (com limite de valor e quantidade)
- Exibir extrato com histórico de transações
- Listar contas cadastradas

## Estrutura do código

- `Cliente` e `PessoaFisica`: representam os clientes do banco
- `Conta` e `ContaCorrente`: representam contas bancárias
- `Historico`: armazena transações realizadas
- `Transacao`, `Deposito`, `Saque`: abstrações para operações financeiras
- Funções auxiliares: `criar_cliente`, `criar_conta`, `depositar`, `sacar`, `exibir_extrato`, `listar_contas`

## Como executar

1. Clone o repositório:
   ```bash
   git clone <url-do-seu-repositorio>
   cd sistema_bancario_simples