# JSM: Classificação de Incidentes, Requisições, Problemas e Mudanças

Laboratório 08 da minha trilha prática de estudos em **Atlassian: Jira + Confluence**.

## Objetivo

Configurar o **Jira Service Management (JSM)** para trabalhar com quatro práticas fundamentais do gerenciamento de serviços de TI, baseadas no ITIL: Incidentes, Requisições, Problemas e Mudanças.

O laboratório aborda a criação e organização de tipos de solicitação, configuração de campos e fluxos de trabalho, classificação de chamados e criação de filas personalizadas para cada categoria.

Também tem como objetivo demonstrar o relacionamento entre registros, vinculando três incidentes relacionados a falhas de Wi-Fi a um problema identificado e, posteriormente, a uma mudança planejada para corrigir sua causa.

## Arquitetura

![Arquitetura](prints/arquitetura.png)

## O que foi realizado

1. Analisei o projeto JSM e verifiquei os tipos de itens e configurações existentes.
2. Identifiquei os tipos de item que precisavam ser criados, incluindo Problema e Mudança.
3. Configurei os tipos de solicitação no portal para representar os quatro conceitos de gerenciamento de serviços.
4. Registrei oito chamados fictícios pelo portal do cliente, simulando diferentes situações de atendimento.
5. Corrigi a classificação de um chamado que havia sido aberto com o tipo incorreto.
6. Criei um registro de Problema para agrupar e investigar três incidentes relacionados a falhas de conexão Wi-Fi.
7. Criei uma Mudança para representar a correção planejada da causa identificada e estabeleci o vínculo com o Problema.
8. Configurei filas personalizadas utilizando JQL para separar e acompanhar cada tipo de item.

## Conceitos aplicados — ITIL

### 1. Incidente (Incident)

Um incidente representa uma interrupção não planejada ou uma redução na qualidade de um serviço de TI.

**Exemplo:** usuários sem acesso à rede Wi-Fi ou com conexão instável.

O objetivo do gerenciamento de incidentes é restaurar o funcionamento normal do serviço o mais rápido possível.

### 2. Requisição de serviço (Service Request)

Uma requisição representa uma solicitação de serviço realizada por um usuário, geralmente relacionada a uma necessidade previamente conhecida e padronizada.

**Exemplo:** solicitação de acesso a um sistema, criação de usuário ou instalação de um software autorizado.

O objetivo é atender às solicitações de maneira organizada e seguindo os procedimentos estabelecidos.

### 3. Problema (Problem)

Um problema representa a causa, ou possível causa, de um ou mais incidentes.

**Exemplo:** três chamados relacionados à instabilidade do Wi-Fi podem indicar uma causa comum na infraestrutura de rede.

O gerenciamento de problemas busca identificar as causas dos incidentes e reduzir a possibilidade de novas ocorrências.

### 4. Mudança (Change)

Uma mudança representa a adição, modificação ou remoção de algo que possa afetar os serviços de TI.

**Exemplo:** realizar uma alteração planejada na configuração da infraestrutura de rede para corrigir a causa das falhas de Wi-Fi.

O gerenciamento de mudanças busca avaliar os riscos, organizar a implementação e reduzir impactos nos serviços.

## Relacionamento entre os registros

Durante o laboratório, foi simulada uma situação em que diferentes incidentes apresentavam sintomas semelhantes.

A partir dessa relação, foi criado um registro de Problema para investigar a possível causa comum. Em seguida, uma Mudança foi registrada para representar a ação planejada de correção.

**Fluxo aplicado:**

1. Três incidentes de instabilidade no Wi-Fi foram registrados.
2. Os incidentes foram vinculados a um Problema para centralizar a investigação.
3. Uma Mudança foi criada para representar a correção da causa identificada.
4. A Mudança foi vinculada ao Problema, mantendo o relacionamento entre os registros.

## Evidências do laboratório

Os prints abaixo demonstram a configuração dos tipos de solicitação, a classificação dos chamados e o relacionamento entre incidentes, problemas e mudanças.

<!-- Salve os prints na pasta /img e adicione as referências abaixo. -->

### 1. Tipos de solicitação no portal

![Tipos de solicitação](prints/portal.png)

### 2. Chamados fictícios registrados

![Chamados registrados](prints/chamados.png)

### 3. Classificação dos itens

![Classificação dos itens](prints/itens.png)

### 4. Problema vinculado aos três incidentes de Wi-Fi

![Problema e incidentes](prints/problema.png)

### 5. Mudança vinculada ao Problema

![Mudança e problema](prints/mudança.png)

### 6. Filas personalizadas com JQL

![Filas JQL](prints/jql.png)

## O que aprendi

- Diferenciar Incidentes, Requisições, Problemas e Mudanças no gerenciamento de serviços de TI.
- Como organizar os tipos de solicitação para facilitar a classificação dos chamados.
- Como corrigir classificações incorretas e manter os registros organizados.
- Como relacionar diferentes incidentes a um problema para investigar causas comuns.
- Como registrar uma mudança relacionada à correção de um problema.
- Como utilizar vínculos entre itens para manter o histórico e a rastreabilidade das atividades.
- Como criar filas personalizadas utilizando JQL para separar diferentes categorias de atendimento.
- Como aplicar conceitos do ITIL em um cenário prático de gerenciamento de serviços de TI.

## Área de conhecimento

**Jira Service Management —** ITSM, ITIL, gerenciamento de incidentes, requisições de serviço, problemas, mudanças, classificação de chamados, relacionamentos entre itens e filas com JQL.

## Limpeza e gerenciamento de recursos

O laboratório foi realizado utilizando o plano **Atlassian Free**, sem custos adicionais dentro dos limites disponíveis.

Como limpeza opcional, os oito chamados fictícios e os registros relacionados podem ser removidos ou arquivados, conforme as permissões disponíveis no projeto.

Caso queira preservar o laboratório como parte do portfólio, recomendo manter os registros e evidências documentados.
