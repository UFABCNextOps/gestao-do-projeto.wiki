# Apresentação

## Time
...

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

### Ciclo 3
- Teste unitário: Helper `coefficientes` (computa informações gerais sobre uma grade)
- Teste unitário: Helper `pickFields` (filtra informações de maneira genérica)
- Teste unitário: Helper `parseError` (lida com todos os erros da aplicação)

### Ciclo 4
- ...
- ...
- ...

## Resultado final
- Implementação de testes unitários que não eram abordados no projeto, aumentando a cobertura de teste
- Adição de template de Pull Request, a fim de estabelecer um modelo 
- Adição de esteira de CI/CD com GitHub Actions, integrando com testes e novas regras de Lint
