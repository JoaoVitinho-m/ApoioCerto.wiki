# Teste de Tela 01 — Entrar no Sistema (Login)

## 1. Modelagem do Teste — Tabela de Decisão

**Tela testada:** Página inicial de acesso ao sistema ApoioCerto.

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :--- | :--- | :--- |
| **Email preenchido corretamente?** | Sim | Sim | Não |
| **Senha preenchida corretamente?** | Sim | Não | Sim |
| **Resultado esperado** | Acesso liberado (Painel) | Mensagem de erro | Mensagem de erro |

**Casos de Teste**

**CT01 — Dados válidos**
* **Email:** cuidador@apoiocerto.com
* **Senha:** 123456
* **Resultado:** O sistema deve mostrar o painel do diário.

**CT02 — Senha errada**
* **Email:** cuidador@apoiocerto.com
* **Senha:** 000000
* **Resultado:** O sistema deve mostrar "Usuário ou senha incorretos".

---

## 2. Código do Teste Automatizado

O código que faz o robô testar essa tela está salvo no arquivo `login.robot` nos arquivos principais do nosso projeto.

---

## 3. Relatório de Resultados

* **Ferramenta usada:** Robot Framework com biblioteca do Navegador.
* **Ambiente:** Meu computador (Localhost).
* **Data:** 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01 — Dados válidos** | Acesso liberado | Acesso liberado | Aprovado |
| **CT02 — Senha errada** | Mensagem de erro | Mensagem de erro | Aprovado |

**Resumo final:**
Rodamos 2 testes e os 2 passaram. O sistema não deixa ninguém entrar com a senha errada, garantindo a segurança das informações. Os arquivos de prova (log.html e report.html) foram gerados com sucesso pelo robô e anexados ao projeto.