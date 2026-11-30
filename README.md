# Banco X · Testes automatizados com Selenium

Nesta aula, você vai usar **Selenium WebDriver** para interagir com aplicações web no Chrome e **JUnit 5** para verificar os resultados dos testes. Primeiro, vamos conhecer o ParaBank em uma demonstração guiada. Depois, vamos praticar no Banco X, uma simulação que roda no computador.

## Demonstração inicial · ParaBank

O [ParaBank](https://parabank.parasoft.com/parabank/index.htm) é um ambiente público de demonstração da Parasoft. Vamos inspecionar manualmente o HTML, entender o Maven e acompanhar três testes automatizados.

**Não é necessário baixar o projeto nesta etapa.** A demonstração será conduzida pelos apresentadores. O projeto fica disponível como material complementar: [ParaBank-Demonstracao.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/downloads/ParaBank-Demonstracao.zip).

| Teste | O que será demonstrado |
| --- | --- |
| `localizarElementos()` | Localização por `name` e seletor CSS; visibilidade dos campos e habilitação do botão. |
| `preencherFormulario()` | Preenchimento com `sendKeys()` e validação dos valores com JUnit. |
| `acessarCadastro()` | Clique em Register, espera explícita e validação do título e da URL. |

A demonstração não realiza login, não cria contas e não envia transações. Depende de acesso à internet. Caso o ParaBank esteja indisponível, podemos continuar com o Banco X local.

## Atividade prática · Versão aluno

| Etapa | Download | Atividade |
| --- | --- | --- |
| **1 · Login** | [BancoX-Login-Alunos.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/downloads/BancoX-Login-Alunos.zip) | Use o teste pronto do Arthur como modelo. Complete os dois logins válidos e o caso de senha incorreta com os dados da aula. |
| **2 · Operações** | [BancoX-Operacoes-Alunos.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/downloads/BancoX-Operacoes-Alunos.zip) | Use o saque pronto de R$ 150,00 como modelo. Complete o teste de saque de R$ 80,00. A transferência é um desafio extra. |

Cada ZIP contém um projeto independente. Na Parte 2, o login e a conferência do saldo inicial de R$ 500,00 já estão no código de preparação.

## Comece por aqui

1. Baixe e extraia o ZIP da etapa. Requisitos: JDK 17 ou superior, Eclipse com suporte a Maven e Google Chrome.
2. Siga o [Guia do Eclipse](GUIA-ECLIPSE.md) para importar o projeto e rodar o exemplo.
3. Consulte as [Dicas de sintaxe](docs/dicas-de-sintaxe.md) enquanto escreve os testes.
4. Quando terminar, rode a classe e entregue o código que completou e um print da aba **JUnit**. Na Parte 2, o teste de transferência pode continuar ignorado.

## Resoluções e versões professor

Os materiais abaixo estão disponíveis para consulta e estudo. Recomendamos tentar resolver os exercícios antes de abrir os códigos completos e seguir as orientações dos responsáveis pela atividade quanto à consulta durante a avaliação.

| Etapa | Guia passo a passo | Projeto resolvido |
| --- | --- | --- |
| **1 · Login** | [Resolução de login](docs/resolucao-login.md) | [BancoX-Login-Professor.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/solucoes/BancoX-Login-Professor.zip) |
| **2 · Operações** | [Resolução de operações](docs/resolucao-operacoes.md) | [BancoX-Operacoes-Professor.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/solucoes/BancoX-Operacoes-Professor.zip) |

Os guias explicam como inspecionar o HTML, escolher os localizadores, automatizar as ações e verificar os resultados com JUnit. As versões professor contêm os testes completos.
