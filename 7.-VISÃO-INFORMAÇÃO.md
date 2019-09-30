### 1. Criação do Evento

Nome: newEvent

Pré-requisitos: Consumidor deve preencher um breve formulário especificando detalhes sobre o evento desejado.

Fluxo de eventos:

Consumidor seleciona tipo de evento
Consumidor informa número de convidados
Consumidor informa dados para entrega
Sistema informa disponibilidade
Atores: Consumidor, sistema

### 2. Pagamento

Nome: checkout

Pré-requisitos: Consumidor deve possuir cartão válido

Fluxo de eventos:

Sistema informa valor total
Consumidor realiza pagamento
Sistema informa confirmação com previsão de entrega
Atores: Consumidor, sistema

### 3. Avaliação

Nome: rating

Pré-requisitos: Pedido deve ser concluído ou cancelado

Fluxo de eventos:

Sistema disponibiliza campo para avaliação
Consumidor avalia ou não
Sistema computa e armazena os dados
Atores: Consumidor, sistema