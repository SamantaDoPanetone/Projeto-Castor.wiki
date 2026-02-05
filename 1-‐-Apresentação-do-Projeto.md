# Sistema de Restaurante  
Projeto Acadêmico – Documento de Visão



## Visão Geral

Este repositório contém um projeto acadêmico desenvolvido para fins de estudo, cujo objetivo é aplicar, na prática, conceitos de arquitetura de software, modelagem de domínio e desenvolvimento incremental, utilizando um cenário realista: a gestão de um restaurante de pequeno porte.

O projeto não possui finalidade comercial e não deve ser entendido como um sistema pronto para produção. Trata-se de um ambiente de aprendizado, onde decisões arquiteturais e de domínio são analisadas, testadas e documentadas ao longo do tempo.



## Propósito do Projeto

O propósito principal deste projeto é estudo e experimentação técnica, abordando:

- Modelagem de domínio aplicada a um problema real
- Separação de responsabilidades entre camadas
- Evolução incremental de um sistema
- Aplicação prática de Spring Boot, Thymeleaf e APIs REST
- Organização de código e documentação em um projeto realista

O domínio de restaurante foi escolhido por ser simples de compreender, porém suficientemente rico para explorar conceitos relevantes de engenharia de software.



## Objetivos Acadêmicos

Os objetivos acadêmicos deste projeto incluem:

- Compreender a diferença entre eventos comerciais e eventos financeiros
- Aplicar princípios de arquitetura limpa e baixo acoplamento
- Evoluir um sistema sem necessidade de grandes refatorações estruturais
- Produzir documentação clara, versionada e rastreável
- Praticar organização de repositório e versionamento com Git



## Escopo Inicial de Estudo

Na fase inicial, o projeto está focado em dois pilares principais:

- Controle de estoque
- Registro de entradas financeiras (recebimentos)

Esses módulos formam a base conceitual para estudos futuros envolvendo fluxo de caixa, relatórios gerenciais e integração entre domínios.



## Filosofia de Desenvolvimento

Este projeto acadêmico segue as seguintes diretrizes:

- Simplicidade como princípio fundamental
- Clareza de domínio acima de otimizações prematuras
- Evolução incremental e controlada
- Separação clara de responsabilidades
- Código legível, organizado e documentado

Cada funcionalidade adicionada tem como foco principal o aprendizado, e não a cobertura total de requisitos de mercado.



## Conceitos-Chave do Domínio

Os principais conceitos explorados neste projeto são:

- Produto: item disponível para venda
- Estoque: controle de quantidade disponível de produtos
- Comanda: agrupamento temporário de consumo
- Pedido: consumo formalizado
- Venda: evento comercial
- Recebimento: evento financeiro

Um princípio central estudado neste projeto é:

> Venda não é igual a recebimento.

Essa separação conceitual é essencial para uma modelagem correta e para a evolução futura do sistema.



## Escopo Atual do Projeto

O escopo atual contempla:

- Cadastro de produtos e categorias
- Controle básico de estoque
- Cadastro de mesas e comandas
- Registro de preços
- Cadastro de formas de pagamento
- Registro de entradas financeiras
- Relatórios simples de entradas

Estão fora do escopo atual, por se tratarem de evoluções futuras de estudo:

- Controle de saídas financeiras
- Fluxo de caixa completo
- Conciliação bancária
- Controle de usuários
- Integrações externas



## Arquitetura em Alto Nível

O projeto utiliza as seguintes tecnologias, escolhidas com foco didático:

- Backend: Java + Spring Boot
- Frontend: Thymeleaf (telas administrativas)
- Integração: APIs REST
- Persistência: Banco de dados relacional

A arquitetura foi pensada para ser simples, porém conceitualmente correta e extensível.



## Evolução e Aprendizado Contínuo

Este projeto foi planejado para evoluir conforme novos conceitos e necessidades de estudo surgirem, incluindo:

- Fluxo de caixa projetado
- Relatórios gerenciais
- Controle de usuários e permissões
- Integração com sistemas externos
- Simulação de PDV e aplicações mobile

Essas evoluções fazem parte do processo natural de aprendizado e experimentação.



## Público-Alvo

Este projeto acadêmico é voltado para:

- Estudantes de desenvolvimento de software
- Profissionais em aprendizado contínuo
- Estudos de arquitetura de sistemas
- Prática de Spring Boot e modelagem de domínio
- Demonstração de evolução incremental de um sistema



## Organização do Repositório

- README.md — Documento de visão acadêmica e técnica
- HOME.md — Visão conceitual e estratégica do projeto
- Código-fonte — Implementação incremental das funcionalidades



## Considerações Finais

Este repositório deve ser encarado como um laboratório de aprendizado, onde decisões técnicas são documentadas e revisadas conforme o projeto evolui.

O foco principal é aprendizado, clareza conceitual e evolução consciente, e não a entrega de um produto final para uso comercial.
