Markdown
# Teste de Tela 02 — Anotações do Diário

## 1. Modelagem do Teste — Tabela de Decisão

**Tela testada:** Painel de anotações da rotina do paciente.

| Condição / Regra | CT01 | CT02 |
| :--- | :--- | :--- |
| **Texto digitado na caixa?** | Sim | Não |
| **Resultado esperado** | Salvo com sucesso | Alerta de texto vazio |

**Casos de Teste**

**CT01 — Anotação preenchida**
* **Texto:** Paciente tomou o remédio de pressão às 10h.
* **Resultado:** O sistema deve mostrar "Registro salvo com sucesso!".

**CT02 — Tentativa de salvar vazio**
* **Texto:** (Nenhum texto)
* **Resultado:** O botão não deve deixar salvar ou deve dar erro pedindo para escrever algo.

---

## 2. Código do Teste Automatizado

A automação que faz o preenchimento dessa tela sozinha está salva no arquivo `diario.robot` no repositório.

---

## 3. Relatório de Resultados

* **Ferramenta usada:** Robot Framework.
* **Ambiente:** Computador local.
* **Data:** 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- |
| **CT01 — Anotação preenchida** | Salvo com sucesso | Salvo com sucesso | Aprovado |
| **CT02 — Tentar salvar vazio** | Alerta de erro | Nada aconteceu (Anotou vazio) | Falhou |

**Resumo final:**
Rodamos 2 testes. Tivemos 1 aprovado e 1 falha encontrada. O sistema deixou eu clicar no botão d