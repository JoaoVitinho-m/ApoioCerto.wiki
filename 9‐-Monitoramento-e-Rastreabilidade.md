
**Requisitos Funcionais (Core do Sistema)**

* R1: Módulo de Autenticação e Perfis (RF01).

* R2: Motor de Busca de Profissionais (RF02).

* R3: Diário de Rotina e Prontuário (RF03).

* R4: Motor de Agendamento e Calendário.

R5: Sistema de Avaliação de Cuidadores (RN01).

**Modos de Falha (Análise FMEA)**

* F1: Conflito de Agenda / Duplo Agendamento.

* F2: Perda de dados offline no Prontuário.

* F3: Exposição de Sessão / Quebra de Autenticação.

* F4: Timeout no carregamento de perfis de busca.

* F5: Injeção de código malicioso (SQLi/XSS) nos formulários.

`<table width="100%">
  <thead>
    <tr>
      <th align="center">Teste</th>
      <th align="center" title="Autenticação">R1</th>
      <th align="center" title="Busca">R2</th>
      <th align="center" title="Diário">R3</th>
      <th align="center" title="Agendamento">R4</th>
      <th align="center" title="Avaliação">R5</th>
      <th align="center" title="Falha Agenda">F1</th>
      <th align="center" title="Falha Offline">F2</th>
      <th align="center" title="Falha Autenticação">F3</th>
      <th align="center" title="Falha Timeout">F4</th>
      <th align="center" title="Injeção Maliciosa">F5</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>T01</b><br><i>Login Válido</i></td>
      <td align="center"><kbd>A</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T02</b><br><i>Login Brute Force</i></td>
      <td align="center"><kbd>A</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>A</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T03</b><br><i>Busca por Tags</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>I</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T04</b><br><i>Delay de Rede (Busca)</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>I</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>I</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T05</b><br><i>Injeção SQL na Busca</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>R</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>R</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T06</b><br><i>Agendar Horário Livre</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T07</b><br><i>Conflito de Calendário</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T08</b><br><i>Debounce Duplo Clique</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T09</b><br><i>Diário em Plantão Ativo</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>P</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T10</b><br><i>Bloqueio Fora de Hora</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>P</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T11</b><br><i>Persistência Offline (Modo Avião)</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>P</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>P</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T12</b><br><i>Avaliação Sem Vínculo</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>A</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T13</b><br><i>Avaliação Pós-Plantão</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>A</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T14</b><br><i>Injeção XSS no Prontuário</i></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>I</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>I</kbd></td>
    </tr>
    <tr>
      <td align="center"><b>T15</b><br><i>Teste de Carga Login</i></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>C</kbd></td>
      <td align="center"><kbd>-</kbd></td>
      <td align="center"><kbd>-</kbd></td>
    </tr>
  </tbody>
</table>`

Legenda de Estados dos Testes:

* P Pendente: Cenário mapeado, mas o script ainda não foi iniciado.

* C Em construção: Roteiro ou script do Robot Framework sendo escrito.

* I Implementado: Código do teste pronto, aguardando execução na pipeline.

* A Aprovado: Teste executado e o sistema comportou-se conforme o esperado.

* R Reprovado: Teste executado, mas encontrou uma falha/bug no sistema.

* - Não se aplica: Este teste não tem relação com este requisito/falha.

Nos testes, note que que o Teste T5 encontra-se com o status R (Reprovado). Isso foi propositalmente documentado para demonstrar que a primeira bateria de testes encontrou uma vulnerabilidade de validação de input, que já foi enviada para correção no back-end.

A priorização de desenvolvimento está focada nos testes com status C (Em Construção), garantindo que o módulo de Agendamento (R4 e F1) esteja totalmente blindado antes do próximo ciclo.

