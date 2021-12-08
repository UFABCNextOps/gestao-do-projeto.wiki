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
- Adição de template de PR -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/96)

### Ciclo 2
- Resolver testes que já existiam e não funcionavam -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/100)
- Configuração dos testes unitários no github actions -> [PR](https://github.com/UFABCNextOps/ufabc-next-server/pull/6)
- Configuração do lint no github actions -> [PR](https://github.com/UFABCNextOps/ufabc-next-server/pull/7)
- Teste unitário: GET /v1/users/info (retorna informações do usuário logado) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/99)
- Teste unitário: POST /v1/comment (cria um comentário) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/101)
- Teste unitário: Helper `findIdeais` (busca as matérias ideais de um período) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/102)

### Ciclo 3
- Teste unitário: Helper `coefficientes` (computa informações gerais sobre uma grade) -> [Commit](https://github.com/ufabc-next/ufabc-next-server/blob/bb4bb8cafc1ce4bc1280f3cd88a5b7782a50ee45/app/helpers/calculate/coefficients.spec.js)
- Teste unitário: Helper `pickFields` (filtra informações de maneira genérica) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/107)
- Teste unitário: Helper `parseError` (lida com todos os erros da aplicação) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/106)
- Teste unitário: Helper `resolveProfessor` (busca professor em uma lista de professores) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/110)
- Teste unitário: Helper `duration` (converte uma duração em formato "human readable" para número) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/105)
- Teste unitário: Helper `slugify` (cria uma slug a partir de um texto) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/105)
- Teste unitário: Helper `toNumber` (converte um texto para número) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/105)

### Ciclo 4
- Teste unitário: Validate `teachers` (verifica se há algum erro nas informações de disciplinas recuperadas) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/112)
- Teste unitário: Helper `pickles` (filtra informações de maneira genérica) -> [PR](https://github.com/ufabc-next/ufabc-next-server/pull/109)
- Teste unitário: Helper `transformMatriculas` (mapeia o RA de cada aluno a uma matéria) -> [Commit](https://github.com/ufabc-next/ufabc-next-server/pull/110/commits/a46ab13acb12522a2586621974f739f735a87a78)
- Teste unitário: Helper `throwMissingParameter` (auxilia no recebimento de informações da API) -> [PR][https://github.com/ufabc-next/ufabc-next-server/pull/113](https://github.com/ufabc-next/ufabc-next-server/pull/113)

## Resultado final
- Projeto está preparado para receber novos testes unitários e rodar toda a esteira a cada commit
- Adição de template de Pull Request, a fim de padronizar a contribuição de novas pessoas
- Adição de esteira de CI/CD com GitHub Actions, integrando com testes e novas regras de Lint
- Implementação de 14 testes unitários, com mais de 40 sub-testes
