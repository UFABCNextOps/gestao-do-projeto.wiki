## Sprint 1
- Definição da ferramenta de CI/CD: Github Actions. Realizaremos um estudo de como implementar e usar em projetos.

## Sprint 2
- Análise e revisão de algoritmos;
- Validação de testes;
- Revisão de tags do README.

## Sprint 3
- [README](https://github.com/UFABCNextOps/ufabc-next-server/blob/master/README.md)
    - [![Build status](https://ci.appveyor.com/api/projects/status/lsob9vj7eyuejun2?svg=true)](https://ci.appveyor.com/project/JhonataSantana/ufabc-next-server) Inclusão da badge de 'Build' utilizando o AppVeyor
    - [![Codacy Badge](https://app.codacy.com/project/badge/Grade/c97a33d865fb4b35b257b538f1661ad7)](https://www.codacy.com/gh/UFABCNextOps/ufabc-next-server/dashboard?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=UFABCNextOps/ufabc-next-server&amp;utm_campaign=Badge_Grade) Inclusão da badge de 'Code Quality' utilizando o Codacy
    - [![codecov](https://codecov.io/gh/UFABCNextOps/ufabc-next-server/branch/master/graph/badge.svg?token=NTRX2LN5T0)](https://codecov.io/gh/UFABCNextOps/ufabc-next-server)
 Inclusão da badge de 'Coverage' utilizando o Codecov. Já havia sido implementado anteriormente na estrutura do algoritmo, porém o coverage report gerado pelo comando do sistema parece não estar adequado para avaliação, gerando ainda o resultado de 0%. Os testes estão sendo feitos em um fork do repositório 'ufabc-next-server' neste [link](https://github.com/JhonataSantana/ufabc-next-server), mais precisamente neste [arquivo](https://github.com/JhonataSantana/ufabc-next-server/blob/master/.github/workflows/ci.yml).
- Obs.: Como combinado em reunião com o professor, não houve tempo útil para a elaboração de um teste devido a implementação acima.

## Sprint 4
- [README](https://github.com/UFABCNextOps/ufabc-next-server/blob/master/README.md)
    - [![codecov](https://codecov.io/gh/UFABCNextOps/ufabc-next-server/branch/master/graph/badge.svg?token=NTRX2LN5T0)](https://codecov.io/gh/UFABCNextOps/ufabc-next-server) Badge de coverage funcionando. O problema estava no registro do coverage gerado ao rodar os testes automatizados.
- [app/package.json](https://github.com/UFABCNextOps/ufabc-next-server/blob/master/app/package.json): Agora o comando "Coverage" está funcional e o report é registrado no arquivo "coverage.lcov", deixando a função de análise dos resultados, para a geração de badge ou outras finalidades, de forma independente por meio de outros comandos, como o utilizado no CI em conjunto com o Codecov.