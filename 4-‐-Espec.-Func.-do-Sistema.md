# Template de Caso de Uso – BDD
`Nota: Após criar um cenário real, remover esse template`

# Identificação
**Funcionalidade:** `Nome da Funcionalidade`  
**Descrição:**  
`Breve descrição do comportamento esperado do sistema do ponto de vista do usuário.`  
  
**Ator(es):**  
* `Ex: Garçom, Caixa, Cliente, sistema`  
  
**Objetivo:**  
* `O que o ator deseja alcançar`  

## Funcionalidade
**Funcionalidade: nome da funcionalidade**  
**Como** ator  
**Quero** objetivo  
**Para** valor do negócio  

## Cenários

### Cenário 1 - Fluxo principal

**Cenário: Descrição curta do cenário**  
**Dado** contexto inicial  
**E** contexto adicional  
**Quando** ação executada  
**E** ação complementar  
**Então** resultado esperado  
**E** resultado adicional esperado  

### Cenário 2 - Fluxo alternativo

**Cenário: Descrição do fluxo alternativo**  
**Dado** contexto  
**Quando** ação  
**Então** resultado alternativo esperado  

### Cenário 3 – Erro ou exceção

**Cenário: Descrição do erro**  
**Dado** contexto inválido ou limite  
**Quando** ação  
**Então** erro ou rejeição esperada  


### Regras de Negócio (opcional)

**Regra: Descrição da regra de negócio**  
**Cenário: Validação da regra**  
**Dado** contexto  
**Quando** ação  
**Então** regra deve ser aplicada  

# Abaixo um exemplo simples de fluxo

**Funcionalidade: Abrir Comanda (Tab)**  
**Como** garçom  
**Quero** abrir uma comanda para uma mesa  
**Para** que os clientes possam realizar pedidos  

**Cenário 1: Abrir comanda para mesa disponível**  
**Dado** que a mesa 10 está disponível  
**E** que não existe comanda aberta para a mesa 10  
**Quando** o garçom abrir uma nova comanda  
**Então** uma nova comanda deve ser criada com status ABERTA  
**E** a comanda deve ser associada à mesa 10  

**Cenário 2: Impedir abertura de comanda duplicada**  
**Dado** que a mesa 10 já possui uma comanda aberta  
**Quando** o garçom tentar abrir uma nova comanda  
**Então** o sistema deve impedir a operação  
**E** uma mensagem de erro deve ser exibida  

