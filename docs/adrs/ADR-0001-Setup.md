
# ADR-0001 Base do Projeto

### Proposed

## Context

Definir modelo arquitetural para implementar projeto CRUD de pequeno porte

## Decision
### Tecnologias
- Node.js (runtime para execução do javascript)
- Typescript (Adiciona a tipagem estática no javascript)
- Expres.js (Framework)

### Qualidade de Código
- ESLint (Correção de mas práticas)
- Prettier (Formatação de código)
- Tsconfig strict (Realçar erros de tipagem)

### Camadas e Organização

#### Layered Architecture 
- Arquitetura consolidada e bem utilizada, a separação em 03 camadas é suficiente para modelar o tipo de projeto
  - controller / routes (entry-points)
  - services (domain)
  - repository (data-access)

#### By Feature
- A organização do código por componentes (feature) permite ordenar o projeto por funcionalidades promovendo um fácil entendimento do que está sendo executado

Exemplo de Layered By Feature:

```
src/
    modules/
      tasks/
        task.controller.js   ← HTTP (request/response)     
        task.service.js      ← lógica de negócio      
        task.repository.js   ← acesso a dados
        task.routes.js       ← endpoints
        task.validation.js   ← validação
      users/
...
```

## Consequences

Adoção de padrões de projeto e tecnologias consolidados permite um desenvolvimento mais ágil, seja pelo reaproveitamento de recursos já experimentados, seja pela menor necessidade de criação de POCS para decidir a adoção de padrões e/ou tecnologias no projeto. 
