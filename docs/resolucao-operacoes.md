# Banco X — Resolução passo a passo: Operações

Este guia acompanha a Parte 2 da atividade. O saque de R$ 150,00 é o exemplo pronto; o saque de R$ 80,00 é o exercício e a transferência é o desafio extra. Tente resolver antes de consultar a solução.

[Versão aluno](../downloads/BancoX-Operacoes-Alunos.zip) · [Versão professor](../solucoes/BancoX-Operacoes-Professor.zip)

## Preparação do ambiente

1. Baixe e extraia o ZIP da versão aluno. Use JDK 17 ou superior, Eclipse com suporte a Maven e Google Chrome.
2. No Eclipse, acesse **File → Import → Maven → Existing Maven Projects**. Selecione a pasta que contém o `pom.xml` e finalize a importação.
3. Aguarde a resolução das dependências. A primeira execução pode precisar de internet para baixar as bibliotecas e o ChromeDriver.
4. Abra a classe de teste em `src/test/java`, no pacote `aula.bancox`. Execute o exemplo pronto com **Run As → JUnit Test**.

Nos projetos da versão professor, o POM declara Selenium 4.53.0 e JUnit Jupiter 5.13.4 com escopo `test`. O Maven gerencia as dependências; o Selenium interage com o navegador; as asserções do JUnit verificam os resultados.

## 1. Conheça o sistema manualmente

Abra `src/main/resources/banco.html` no Chrome. Entre com `Arthur` e `Zane123`. O saldo inicial é R$ 500,00. Faça um saque de R$ 150,00 e observe o saldo de R$ 350,00. Recarregue a página para restaurar os saldos iniciais antes de outro cenário independente.

O sistema é uma simulação local: os saldos ficam na memória da página. O saque representa um débito fictício. Não há transações financeiras reais.

Inspecione os elementos no Chrome. Trechos reais do HTML:

```html
<strong id="saldo"></strong>
<input id="valor-saque" inputmode="decimal" placeholder="0,00" required>
<button id="sacar" type="submit">Sacar</button>
<select id="destinatario" required></select>
<input id="valor-transferencia" inputmode="decimal" placeholder="0,00" required>
<button id="transferir" type="submit">Transferir</button>
<p id="mensagem-operacao" class="status" role="status"></p>
<button id="sair" type="button">Sair</button>
```

| ID | Finalidade | Comando |
| --- | --- | --- |
| `saldo` | Saldo exibido | `getText()` |
| `valor-saque` | Valor do saque | `sendKeys()` |
| `sacar` | Confirma o saque | `click()` |
| `mensagem-operacao` | Confirmação da operação | `getText()` |
| `destinatario` | Lista de destinatários | `Select` / `selectByVisibleText()` |
| `valor-transferencia` | Valor da transferência | `sendKeys()` |
| `transferir` | Confirma a transferência | `click()` |
| `sair` | Sai da conta atual | `click()` |

## 2. Entenda a preparação

A classe `TesteBanco` possui a mesma responsabilidade da Parte 1, mas abre `banco.html` em vez de `login.html`.

```java
package aula.bancox;

import java.net.URL;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

abstract class TesteBanco {

    protected WebDriver navegador;

    @BeforeEach
    void abrirBanco() {
        URL pagina = TesteBanco.class.getResource("/banco.html");
        navegador = new ChromeDriver();
        navegador.get(pagina.toExternalForm());
    }

    @AfterEach
    void fecharBanco() {
        if (navegador != null) {
            navegador.quit();
        }
    }

    void fazerLogin(String usuario, String senha) {
        navegador.findElement(By.id("usuario")).sendKeys(usuario);
        navegador.findElement(By.id("senha")).sendKeys(senha);
        navegador.findElement(By.id("entrar")).click();
    }
}
```

A classe de operações acrescenta sua própria preparação:

```java
@BeforeEach
void entrarNaContaDoArthur() {
    fazerLogin("Arthur", "Zane123");
    assertEquals("R$ 500,00", navegador.findElement(By.id("saldo")).getText());
}
```

O JUnit executa primeiro o `@BeforeEach` herdado da superclasse e depois o da subclasse. Assim, o Chrome já está aberto quando `fazerLogin()` é chamado. A asserção confirma a pré-condição de R$ 500,00. Se ela falhar, o corpo do teste não prossegue. Cada teste começa em uma nova sessão, sem herdar o saque ou a transferência anterior.

## 3. Exemplo pronto — saque de R$ 150,00

Resultado esperado: R$ 500,00 − R$ 150,00 = R$ 350,00.

```java
@Test
void deveAtualizarSaldoAposSaqueDe150() {
    navegador.findElement(By.id("valor-saque")).sendKeys("150");
    navegador.findElement(By.id("sacar")).click();

    assertEquals("Saque realizado!", navegador.findElement(By.id("mensagem-operacao")).getText());
    assertEquals("R$ 350,00", navegador.findElement(By.id("saldo")).getText());
}
```

1. Localize o campo de saque e digite `150` com `sendKeys()`.
2. Localize o botão `sacar` e clique. O JavaScript da página processa o débito e atualiza o DOM.
3. Leia a mensagem e verifique a confirmação.
4. Leia o saldo e compare com o resultado calculado previamente. A mensagem sozinha não provaria que o saldo foi atualizado corretamente.

## 4. Exercício obrigatório — saque de R$ 80,00

A lógica é a mesma, mas o valor e o saldo esperado mudam. Como o teste possui sua própria preparação, começa novamente em R$ 500,00, não em R$ 350,00.

Resultado esperado: R$ 500,00 − R$ 80,00 = R$ 420,00.

```java
@Test
void deveAtualizarSaldoAposSaqueDe80() {
    navegador.findElement(By.id("valor-saque")).sendKeys("80");
    navegador.findElement(By.id("sacar")).click();

    assertEquals("Saque realizado!", navegador.findElement(By.id("mensagem-operacao")).getText());
    assertEquals("R$ 420,00", navegador.findElement(By.id("saldo")).getText());
}
```

O argumento de `sendKeys()` é uma string porque estamos digitando em um campo da interface. O saldo lido por `getText()` também é uma string. Preserve `R$`, o espaço e a vírgula na comparação.

## 5. Desafio extra — transferência

Na versão professor enviada, Arthur transfere R$ 150,00 para Larissa. Os dois começam com R$ 500,00. Após a transferência, esperamos R$ 350,00 na origem e R$ 650,00 no destino.

### Passo A — selecionar a destinatária

```java
Select destinatario = new Select(navegador.findElement(By.id("destinatario")));
destinatario.selectByVisibleText("Larissa");
```

`Select` é uma classe auxiliar do Selenium própria para elementos HTML `select`. Ela recebe o `WebElement` encontrado. `selectByVisibleText()` escolhe a opção pelo texto exibido. Para utilizar a classe, importe `org.openqa.selenium.support.ui.Select`.

### Passo B — preencher e executar

```java
navegador.findElement(By.id("valor-transferencia")).sendKeys("150");
navegador.findElement(By.id("transferir")).click();
```

### Passo C — verificar a origem

```java
assertEquals("Transferência realizada!", navegador.findElement(By.id("mensagem-operacao")).getText());
assertEquals("R$ 350,00", navegador.findElement(By.id("saldo")).getText());
```

### Passo D — verificar o destino

```java
navegador.findElement(By.id("sair")).click();
fazerLogin("Larissa", "Mon123");
assertEquals("R$ 650,00", navegador.findElement(By.id("saldo")).getText());
```

É essencial sair pelo botão `sair` e entrar na conta de Larissa **na mesma página, sem recarregar ou iniciar outra sessão**. Os dados da transferência ficam na memória da página. Assim verificamos não apenas o débito, mas também o crédito.

## 6. Código completo — OperacoesBancoTest.java

Abaixo está a classe da versão professor, sem alterações.

```java
package aula.bancox;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.support.ui.Select;

class OperacoesBancoTest extends TesteBanco {

    @BeforeEach
    void entrarNaContaDoArthur() {
        fazerLogin("Arthur", "Zane123");
        assertEquals("R$ 500,00", navegador.findElement(By.id("saldo")).getText());
    }

    @Test
    void deveAtualizarSaldoAposSaqueDe150() {
        navegador.findElement(By.id("valor-saque")).sendKeys("150");
        navegador.findElement(By.id("sacar")).click();

        assertEquals("Saque realizado!", navegador.findElement(By.id("mensagem-operacao")).getText());
        assertEquals("R$ 350,00", navegador.findElement(By.id("saldo")).getText());
    }

    @Test
    void deveAtualizarSaldoAposSaqueDe80() {
        navegador.findElement(By.id("valor-saque")).sendKeys("80");
        navegador.findElement(By.id("sacar")).click();

        assertEquals("Saque realizado!", navegador.findElement(By.id("mensagem-operacao")).getText());
        assertEquals("R$ 420,00", navegador.findElement(By.id("saldo")).getText());
    }

    @Test
    void deveAtualizarSaldosAposTransferencia() {
        Select destinatario = new Select(navegador.findElement(By.id("destinatario")));
        destinatario.selectByVisibleText("Larissa");
        navegador.findElement(By.id("valor-transferencia")).sendKeys("150");
        navegador.findElement(By.id("transferir")).click();

        assertEquals("Transferência realizada!", navegador.findElement(By.id("mensagem-operacao")).getText());
        assertEquals("R$ 350,00", navegador.findElement(By.id("saldo")).getText());

        navegador.findElement(By.id("sair")).click();
        fazerLogin("Larissa", "Mon123");
        assertEquals("R$ 650,00", navegador.findElement(By.id("saldo")).getText());
    }
}
```

## 7. Execute e confira

Na versão aluno, retire `@Disabled` dos testes que completou, caso estejam desabilitados. Execute `OperacoesBancoTest.java` com **Run As → JUnit Test**. Os três testes devem passar na versão professor. Na versão aluno, se o desafio extra não for realizado, ele pode permanecer ignorado.

Se houver falha, confira o saldo inicial, o valor digitado, o texto da mensagem e o formato do saldo. Na transferência, confira se permaneceu na mesma página ao trocar de conta. Se ocorrer `NoSuchElementException`, confira o ID e o estado da interface. Para acompanhar as ações, use um breakpoint em `fazerLogin()`, **Debug As → JUnit Test**, F6 e F8.

Entregue o código que completou e uma captura da aba JUnit, conforme a orientação da aula.
