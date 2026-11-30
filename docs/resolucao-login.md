# Banco X — Resolução passo a passo: Login

Este guia acompanha a Parte 1 da atividade. Tente implementar os exercícios na versão aluno antes de consultar os códigos completos. As credenciais são fictícias e pertencem apenas à simulação local.

[Versão aluno](../downloads/BancoX-Login-Alunos.zip) · [Versão professor](../solucoes/BancoX-Login-Professor.zip)

## Preparação do ambiente

1. Baixe e extraia o ZIP da versão aluno. Use JDK 17 ou superior, Eclipse com suporte a Maven e Google Chrome.
2. No Eclipse, acesse **File → Import → Maven → Existing Maven Projects**. Selecione a pasta que contém o `pom.xml` e finalize a importação.
3. Aguarde a resolução das dependências. A primeira execução pode precisar de internet para baixar as bibliotecas e o ChromeDriver.
4. Abra a classe de teste em `src/test/java`, no pacote `aula.bancox`. Execute o exemplo pronto com **Run As → JUnit Test**.

Nos projetos da versão professor, o POM declara Selenium 4.53.0 e JUnit Jupiter 5.13.4 com escopo `test`. O Maven gerencia as dependências; o Selenium interage com o navegador; as asserções do JUnit verificam os resultados.

## 1. Conheça o sistema manualmente

Abra `src/main/resources/login.html` no Chrome. Digite `Arthur` e `Zane123`, clique em Entrar e observe a mensagem **Login realizado!** e o nome da conta. Em uma nova tentativa, use `Arthur` e `Mon123` para conferir a mensagem **Usuário ou senha inválidos**. A área da conta deve ficar escondida.

Use o botão direito → **Inspecionar** (ou `Ctrl + Shift + C`) para identificar os atributos no DOM. Alguns trechos reais do HTML são:

```html
<input id="usuario" name="usuario" autocomplete="username" required>
<input id="senha" name="senha" type="password" autocomplete="current-password" required>
<button id="entrar" type="submit">Entrar</button>
<p id="mensagem" class="status" role="status"></p>
<section id="conta" hidden>
    <p>Acesso autorizado para <strong id="cliente"></strong>.</p>
```

O recorte omite o fechamento da seção e outros elementos. O JavaScript atualiza o texto da mensagem e a visibilidade da conta durante a execução, sem reescrever o arquivo HTML original.

| ID | Finalidade | Interação ou leitura |
| --- | --- | --- |
| `usuario` | Campo de usuário | `sendKeys()` |
| `senha` | Campo de senha | `sendKeys()` |
| `entrar` | Botão de login | `click()` |
| `mensagem` | Resultado do login | `getText()` |
| `cliente` | Nome do cliente | `getText()` |
| `conta` | Área da conta | `isDisplayed()` |

## 2. Entenda a classe TesteBanco

A classe abstrata `TesteBanco` centraliza o código comum. `LoginTest extends TesteBanco` herda a referência `navegador` e o método auxiliar `fazerLogin()`.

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
        URL pagina = TesteBanco.class.getResource("/login.html");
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

- `@BeforeEach`: prepara uma sessão nova antes de cada teste.
- `getResource("/login.html")`: encontra o HTML no classpath. `toExternalForm()` converte a URL em uma string para `get()`.
- `new ChromeDriver()`: inicia uma sessão do Chrome; o Selenium Manager pode localizar ou obter o driver quando necessário.
- `fazerLogin()`: método nosso, não do Selenium. Recebe duas strings, encontra os campos por ID, digita os dados e clica em Entrar.
- `@AfterEach`: encerra a sessão após cada teste. `quit()` fecha as janelas associadas; o `if` evita chamar um método em uma referência nula.

## 3. Exemplo pronto — login de Arthur

```java
@Test
void deveEntrarComoArthur() {
    fazerLogin("Arthur", "Zane123");

    String mensagem = navegador.findElement(By.id("mensagem")).getText();
    String cliente = navegador.findElement(By.id("cliente")).getText();
    assertEquals("Login realizado!", mensagem);
    assertEquals("Arthur", cliente);
}
```

1. Chame `fazerLogin()` com as credenciais do cenário.
2. `By.id("mensagem")` define o localizador e `findElement()` retorna a referência ao elemento encontrado. `getText()` lê o texto visível.
3. Leia o nome exibido da mesma forma, usando o ID `cliente`.
4. `assertEquals(esperado, obtido)` compara os textos. As duas verificações precisam passar. Verificar somente a mensagem não confirmaria que a conta correta foi aberta.

## 4. Exercício — login de Larissa

Use o exemplo de Arthur como modelo. Altere os argumentos de `fazerLogin()` e o nome esperado na segunda asserção. O texto de sucesso permanece igual.

```java
@Test
void deveEntrarComoLarissa() {
    fazerLogin("Larissa", "Mon123");

    String mensagem = navegador.findElement(By.id("mensagem")).getText();
    String cliente = navegador.findElement(By.id("cliente")).getText();
    assertEquals("Login realizado!", mensagem);
    assertEquals("Larissa", cliente);
}
```

## 5. Exercício — login de Abenoué

Repita o raciocínio com as credenciais de Abenoué. Observe o acento no nome e as letras maiúsculas: a comparação de strings é exata.

```java
@Test
void deveEntrarComoAbenoue() {
    fazerLogin("Abenoué", "Bar123");

    String mensagem = navegador.findElement(By.id("mensagem")).getText();
    String cliente = navegador.findElement(By.id("cliente")).getText();
    assertEquals("Login realizado!", mensagem);
    assertEquals("Abenoué", cliente);
}
```

## 6. Exercício — rejeitar login inválido

O objetivo muda: agora esperamos que o sistema recuse o acesso. Use `Arthur` com a senha `Mon123`, que pertence à Larissa.

1. Execute o login com a combinação inválida.
2. Leia a mensagem e compare com `Usuário ou senha inválidos` (sem ponto final).
3. Localize a seção `conta` e consulte `isDisplayed()`, que retorna um booleano indicando visibilidade.
4. Use `assertFalse()` para confirmar que a conta não está visível. O elemento continua no DOM, mas está escondido.

```java
@Test
void deveRejeitarLoginInvalido() {
    fazerLogin("Arthur", "Mon123");

    String mensagem = navegador.findElement(By.id("mensagem")).getText();
    assertEquals("Usuário ou senha inválidos", mensagem);
    assertFalse(navegador.findElement(By.id("conta")).isDisplayed());
}
```

**Atenção:** um teste de login inválido aprovado significa que a aplicação rejeitou corretamente o acesso. Não significa que o usuário entrou na conta.

## 7. Código completo — LoginTest.java

Abaixo está a classe da versão professor, sem alterações.

```java
package aula.bancox;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;

import org.junit.jupiter.api.Test;
import org.openqa.selenium.By;

class LoginTest extends TesteBanco {

    @Test
    void deveEntrarComoArthur() {
        fazerLogin("Arthur", "Zane123");

        String mensagem = navegador.findElement(By.id("mensagem")).getText();
        String cliente = navegador.findElement(By.id("cliente")).getText();
        assertEquals("Login realizado!", mensagem);
        assertEquals("Arthur", cliente);
    }

    @Test
    void deveEntrarComoLarissa() {
        fazerLogin("Larissa", "Mon123");

        String mensagem = navegador.findElement(By.id("mensagem")).getText();
        String cliente = navegador.findElement(By.id("cliente")).getText();
        assertEquals("Login realizado!", mensagem);
        assertEquals("Larissa", cliente);
    }

    @Test
    void deveEntrarComoAbenoue() {
        fazerLogin("Abenoué", "Bar123");

        String mensagem = navegador.findElement(By.id("mensagem")).getText();
        String cliente = navegador.findElement(By.id("cliente")).getText();
        assertEquals("Login realizado!", mensagem);
        assertEquals("Abenoué", cliente);
    }

    @Test
    void deveRejeitarLoginInvalido() {
        fazerLogin("Arthur", "Mon123");

        String mensagem = navegador.findElement(By.id("mensagem")).getText();
        assertEquals("Usuário ou senha inválidos", mensagem);
        assertFalse(navegador.findElement(By.id("conta")).isDisplayed());
    }
}
```

## 8. Execute e confira

Na versão aluno, retire `@Disabled` dos métodos que completou, caso estejam desabilitados. Execute `LoginTest.java` com **Run As → JUnit Test**. O resultado esperado para a versão completa é quatro testes aprovados, zero erros e zero falhas.

Se houver falha, confira a mensagem esperada, as credenciais e o acento do nome. Se ocorrer `NoSuchElementException`, confira o ID e a página aberta. Para acompanhar cada ação no Chrome, coloque um breakpoint em `fazerLogin()` e execute **Debug As → JUnit Test**. Use F6 para avançar e F8 para continuar.

Entregue o código que completou e uma captura da aba JUnit, conforme a orientação da aula.
