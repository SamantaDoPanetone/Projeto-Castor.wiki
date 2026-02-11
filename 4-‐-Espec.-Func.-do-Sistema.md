# Gerenciar categorias
**Como** usuário do backoffice  
**Quero** cadastrar, editar e visualizar categorias  
**Para** organizar os produtos do restaurante  

## Cenário 01 - Listar categorias cadastradas
**Dado** que existem categorias cadastradas no sistema  
**Quando** o usuário acessar a tela de categorias  
**Então** o sistema deve exibir a lista de categorias  
**E** cada categoria deve exibir seu nome  
**E** a descrição deve ser exibida quando existir  

## Cenário 02 - Cadastrar uma nova categoria
**Dado** que o usuário está na tela de categorias  
**Quando** o usuário informar o nome  
**E** informar a descrição  
**E** confirmar o cadastro  
**Então** a categoria deve ser salva com sucesso  
**E** a categoria deve aparecer na lista de categorias  

## Cenário 03 - Cadastrar categoria sem descrição
**Dado** que o usuário está na tela de categorias  
**Quando** o usuário informar o nome  
**E** não informar a descrição  
**E** confirmar o cadastro  
**Então** a categoria deve ser salva com sucesso  
**E** a descrição deve ser considerada vazia  

## Cenário 04 - Impedir cadastro de categoria sem nome
**Dado** que o usuário está na tela de categorias  
**Quando** o usuário não informar o nome da categoria  
**E** confirmar o cadastro  
**Então** o sistema deve impedir o salvamento  
**E** deve exibir uma mensagem informando que o nome é obrigatório  


## Cenário 05 - Editar categoria existente
**Dado** que existe uma categoria cadastrada
**Quando** o usuário editar a categoria
**E** alterar a descrição
**E** confirmar a alteração
**Então** a categoria deve ser atualizada com sucesso
**E** a nova descrição deve ser exibida na lista

## Cenário 06 - Cancelar cadastro ou edição
**Dado** que o usuário iniciou o cadastro ou edição de uma categoria
**Quando** o usuário cancelar a operação
**En**tão nenhuma alteração deve ser salva
**E** o sistema deve retornar à lista de categorias

## Regra 01 - Nome da categoria é obrigatório
A categoria deve possuir um nome válido para ser salva

## Campos
|Nome do campo|Tipo|Observação|
|-------------|----|----------|
|name|String|Campo é obrigatório|
|description|String|n/a|
|active|Boolean|Campo que indica se é uma categoria ativada ou desativada|
|createdAt|LocalDateTime|Campo com data de criação|
|updatedAt|LocalDateTime|Campo com data de atualização|










