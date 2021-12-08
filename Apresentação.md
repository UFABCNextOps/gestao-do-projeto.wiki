# Apresentação

## Organização do time
- Nos dividimos em sprints de duas semanas
- A divisão de tarefas foi feita pelo [Trello](https://trello.com/b/uhx8pvWM/ufabc-next-devops)
- Utilizamos um grupo do whatsapp para se comunicar no dia-a-dia e discord quando necessário
- No inicio de cada sprint discutiamos qual teste cada um de nós queriamos fazer
- O @felipetiozo foi responsável pela revisão dos PRs
- Utilizou-se o projeto principal do [UFABC Next](https://github.com/ufabc-next/ufabc-next-server) no github por opção do time

## Ciclos

### Ciclo 1
- Discussões sobre qual ferramenta de CI/CD utilizar
- Bugs gerais que impossibilitavam testes unitários no repositório
- Padrão para testes unitários
- Tag de build no README.md
- Configurar lint no projeto

### Ciclo 2
- Resolver testes que já existiam e não funcionavam
- Teste unitário: GET /v1/users/info (retorna informações do usuário logado)
- Teste unitário: POST /v1/comment (cria um comentário)
- Teste unitário: Helper `duration` (converte uma duração em formato "human readable" para número)
- Teste unitário: Helper `slugify` (cria uma slug a partir de um texto)
- Teste unitário: Helper `toNumber` (converte um texto para número)
- Teste unitário: Helper `findIdeais` (busca as matérias ideais de um período)

### Ciclo 3
- Teste unitário: Helper `coefficientes` (computa informações gerais sobre uma grade)
- Teste unitário: Helper `pickFields` (filtra informações de maneira genérica)
- Teste unitário: Helper `parseError` (lida com todos os erros da aplicação)
- Teste unitário: Helper `resolveProfessor` (busca professor em uma lista de professores)

### Ciclo 4
- ...
- ...
- ...

## Resultado final
- Projeto está preparado para receber novos testes unitários e rodar toda a esteira a cada commit
- Adição de template de Pull Request, a fim de padronizar a contribuição de novas pessoas
- Adição de esteira de CI/CD com GitHub Actions, integrando com testes e novas regras de Lint
- Implementação de XX testes unitários, aumentando XX% de cobertura no projeto
