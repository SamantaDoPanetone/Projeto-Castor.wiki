# Sistema de Restaurante

## Documento de Visão – Versão 0.0.1

## 1. Objetivo do Sistema

Este projeto tem como objetivo fornecer uma base simples, modular e evolutiva para a gestão operacional de um restaurante de pequeno porte.

O foco inicial do sistema é:

- Controle de estoque de produtos
- Registro de entradas financeiras (recebimentos)

O desenvolvimento será realizado de forma incremental, permitindo a expansão gradual das funcionalidades sem comprometer a arquitetura.



## 2. Escopo Inicial (MVP)

Esta primeira versão contempla apenas funcionalidades essenciais para a operação diária do restaurante.

Estão fora do escopo desta versão:

- Controle de saídas financeiras
- Fluxo de caixa completo
- Conciliação bancária
- Controle avançado de permissões



## 3. Cadastro de Produtos

Os produtos serão organizados por categorias, permitindo melhor organização, manutenção e geração de relatórios.

### 3.1 Categorias de Produtos (exemplos)

#### 3.1.1 Porções
- Batata
- Tilápia
- Panga
- Frango

#### 3.1.2 Salgados
- Coxinha
- Risoles
- Bolinho de carne

#### 3.1.3 Bebidas (Não Alcoólicas)
- Coca-Cola 2L
- Fanta 2L
- Guaraná 2L
- Sprite
- Água
- Tampico
- Del Valle
- Energético

#### 3.1.4 Bebidas (Alcoólicas)

**Cervejas**
- Brahma
- Brahma Zero
- Antarctica
- Amstel
- Heineken
- Heineken Zero
- Original

**Destilados**
- Velho Barreiro
- Whisky
- Gin

#### 3.1.5 Iscas
- Pastilha
- Massa



## 4. Funcionalidades do Sistema

### 4.1 Cadastro de Produtos

- Nome do produto
- Categoria
- Unidade de medida (unidade, litro, porção, etc.)
- Status (Ativo / Inativo)



### 4.2 Cadastro de Estoque

- Produto
- Quantidade atual
- Quantidade mínima
- Data da última atualização

Objetivos:
- Acompanhar disponibilidade dos produtos
- Evitar ruptura de estoque
- Preparar base para alertas futuros



### 4.3 Cadastro de Mesa / Comanda

- Número ou identificador da mesa
- Nome do cliente (opcional)
- Status da comanda:
    - Aberta
    - Fechada
- Lista de itens consumidos

A comanda representa um estado temporário e não gera impacto financeiro até seu fechamento.



### 4.4 Cadastro de Linha de Preço

- Produto
- Valor de venda
- Data de início de vigência
- Histórico de preços

Este modelo permite alteração de preços sem perda de histórico.



### 4.5 Cadastro de Formas de Pagamento

- Dinheiro
- PIX
- Cartão de débito
- Cartão de crédito
- Aplicativos de delivery (opcional)

Cada forma de pagamento poderá, futuramente, conter:
- Taxas
- Prazo de recebimento



### 4.6 Registro de Entradas (Relatório Financeiro)

Funcionalidade central desta versão.

O sistema deverá registrar:

- Data da venda
- Produto(s) vendidos
- Valor bruto
- Forma de pagamento
- Valor líquido (quando aplicável)
- Data prevista de recebimento
- Data efetiva de recebimento

Este módulo não contempla controle de saídas financeiras, funcionando exclusivamente como controle de entradas.



## 5. Arquitetura Técnica (Visão Inicial)

### 5.1 Backend
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA

### 5.2 Frontend
- Thymeleaf (telas administrativas)
- APIs REST para futura integração (mobile, PDV, etc.)

### 5.3 Banco de Dados
- Banco relacional (PostgreSQL)



## 6. Premissas e Diretrizes

- Arquitetura simples e extensível
- Evolução incremental das funcionalidades
- Separação clara entre consumo, venda e recebimento
- Evitar acoplamento desnecessário entre domínios
- Clareza de domínio priorizada em relação à complexidade técnica



## 7. Evoluções Futuras (Fora do Escopo da Versão 0.0.1)

- Controle de saídas financeiras
- Fluxo de caixa projetado
- Relatórios gerenciais
- Controle de usuários e permissões
- Integração com sistemas de delivery
- Conciliação bancária
- PDV e aplicação mobile



## 8. Resumo

A versão 0.0.1 estabelece:

- Um núcleo funcional sólido
- Base técnica adequada para crescimento
- Separação clara de responsabilidades
- Baixo risco de retrabalho arquitetural

Este documento serve como referência inicial para o desenvolvimento do sistema.


