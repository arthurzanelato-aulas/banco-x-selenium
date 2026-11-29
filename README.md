# Banco X · Testes automatizados com Selenium

Nesta aula, você vai usar **Selenium WebDriver** para interagir com aplicações web no Chrome e **JUnit 5** para verificar os resultados dos testes. Primeiro, vamos conhecer o ParaBank em uma demonstração guiada. Depois, vamos praticar no Banco X, uma simulação que roda no computador.

## Demonstração inicial · ParaBank

O [ParaBank](https://parabank.parasoft.com/parabank/index.htm) é um ambiente público de demonstração da Parasoft. Antes da atividade, vamos inspecionar manualmente o HTML no navegador, entender o Maven e executar três testes automatizados.

**[Baixar ParaBank-Demonstracao.zip](https://raw.githubusercontent.com/arthurzanelato-aulas/banco-x-selenium/main/downloads/ParaBank-Demonstracao.zip)**

| Teste | O que será demonstrado |
| --- | --- |
| `localizarElementos()` | Localização por `name` e seletor CSS; verificação da visibilidade dos campos e da habilitação do botão. |
| `preencherFormulario()` | Preenchimento com `sendKeys()` e validação dos valores com JUnit. |
| `acessarCadastro()` | Clique no link Register, espera explícita e validação do título e da URL. |

A demonstração não realiza login, não cria contas e não envia transações. Ela depende de acesso à internet. O ZIP contém um projeto Maven independente e um README com instruções e explicações dos comandos. Requisitos: JDK 17 ou superior, Eclipse com suporte a Maven e Google Chrome.

Esta etapa é uma demonstração guiada, não uma atividade avaliativa. Caso o ParaBank esteja indisponível, podemos continuar com o Banco X local.

## Baixe o projeto da etapa

| Etapa | Download | Atividade |
| --- | --- | --- |
| **1 · Login** | [BancoX-Login-Alunos.zip](downloads/BancoX-Login-Alunos.zip?raw=true) | Use o teste pronto do Arthur como modelo. Complete os dois logins válidos e o caso de senha incorreta com os dados da aula. |
| **2 · Operações** | [BancoX-Operacoes-Alunos.zip](downloads/BancoX-Operacoes-Alunos.zip?raw=true) | Use o saque pronto de R$ 150,00 como modelo. Complete o teste de saque de R$ 80,00. A transferência é um desafio extra. |

Cada ZIP contém um projeto independente. Você pode começar a Parte 2 assim que ela for apresentada. O login e a conferência do saldo inicial de R$ 500,00 já estão no código de preparação dessa etapa.

## Comece por aqui

1. Baixe e extraia o ZIP da etapa.
2. Siga o [Guia do Eclipse](GUIA-ECLIPSE.md) para importar o projeto e rodar o exemplo.
3. Consulte as [Dicas de sintaxe](docs/dicas-de-sintaxe.md) enquanto escreve os testes.
4. Quando terminar, rode a classe e entregue o código que completou e um print da aba **JUnit**. Na Parte 2, o teste de transferência pode continuar ignorado.

A resolução será disponibilizada depois da atividade.
