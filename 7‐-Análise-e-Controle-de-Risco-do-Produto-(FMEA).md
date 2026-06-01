Como o nosso sistema lida com agendamentos importantes e registros de saúde de idosos, eu não posso me dar ao luxo de deixar o sistema falhar na mão do usuário. Por isso, apliquei o método FMEA (Análise de Modos de Falha e Seus Efeitos).

A ideia aqui foi sentar, imaginar os piores cenários possíveis que poderiam quebrar o ApoioCerto, dar uma nota para a gravidade de cada um e já documentar como eu vou resolver isso no código antes mesmo do problema acontecer.

Fui direto ao ponto e avaliei os riscos usando quatro critérios básicos:

**Como eu calculei as notas (Escala de 1 a 5)**
* Gravidade (S): Vai de 1 (Incomoda, mas o app continua funcionando) até 5 (Grave, o sistema para de funcionar ou vaza dados).

* Frequência (O): Vai de 1 (Quase impossível de acontecer) até 5 (Acontece toda hora).

* Detecção (D): Vai de 1 (O próprio sistema avisa o erro na hora) até 5 (Ninguém percebe que deu erro até o cliente reclamar).

* Risco Total: É a multiplicação das três notas (S × O × D). Qualquer resultado acima de 30 eu classifiquei como "Alerta Vermelho" e virou prioridade máxima para eu consertar.

**Tabela de Mapeamento de Falhas (FMEA)**
`<table width="100%">
  <thead>
    <tr>
      <th align="center">ID</th>
      <th>Onde Falha (Módulo)</th>
      <th>Como Falha (O Problema)</th>
      <th>O que causa no usuário (Efeito)</th>
      <th align="center" title="Gravidade">S</th>
      <th>Qual a causa real no sistema?</th>
      <th align="center" title="Frequência">O</th>
      <th align="center" title="Detecção">D</th>
      <th align="center" title="Risco Total">Risco</th>
      <th>Como eu resolvo isso (Controle)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>F01</b></td>
      <td><b>Agendamento</b></td>
      <td>Dois agendamentos marcados na mesma hora.</td>
      <td>O Cuidador falta no serviço porque o sistema marcou ele em duas casas ao mesmo tempo.</td>
      <td align="center"><kbd>5</kbd></td>
      <td>O usuário clicou várias vezes muito rápido no botão de "Confirmar".</td>
      <td align="center"><kbd>3</kbd></td>
      <td align="center"><kbd>2</kbd></td>
      <td align="center"><kbd>30</kbd></td>
      <td>Travar o botão (desabilitar) imediatamente após o primeiro clique do usuário.</td>
    </tr>
    <tr>
      <td align="center"><b>F02</b></td>
      <td><b>Diário de Rotina</b></td>
      <td>O registro do remédio não salva no banco de dados.</td>
      <td>A família acha que o idoso não tomou o remédio e o histórico médico é perdido.</td>
      <td align="center"><kbd>5</kbd></td>
      <td>A internet do celular do cuidador caiu bem na hora que ele apertou para salvar.</td>
      <td align="center"><kbd>4</kbd></td>
      <td align="center"><kbd>2</kbd></td>
      <td align="center"><kbd>40</kbd></td>
      <td>Salvar a anotação na memória do próprio celular até a internet voltar.</td>
    </tr>
    <tr>
      <td align="center"><b>F03</b></td>
      <td><b>Tela de Login</b></td>
      <td>Vazamento de e-mail e senha.</td>
      <td>Invasão de contas e exposição dos dados de saúde da família.</td>
      <td align="center"><kbd>5</kbd></td>
      <td>A comunicação entre o aplicativo e o servidor não tem proteção de segurança.</td>
      <td align="center"><kbd>1</kbd></td>
      <td align="center"><kbd>1</kbd></td>
      <td align="center"><kbd>5</kbd></td>
      <td>Obrigar o sistema a usar apenas conexões seguras e criptografadas.</td>
    </tr>
    <tr>
      <td align="center"><b>F04</b></td>
      <td><b>Pesquisa de Cuidadores</b></td>
      <td>A tela fica carregando para sempre e não mostra ninguém.</td>
      <td>O familiar desiste de usar o aplicativo e procura o serviço em outro lugar.</td>
      <td align="center"><kbd>3</kbd></td>
      <td>O servidor tentou carregar todas as fotos de perfil de uma vez só e travou.</td>
      <td align="center"><kbd>3</kbd></td>
      <td align="center"><kbd>2</kbd></td>
      <td align="center"><kbd>18</kbd></td>
      <td>Carregar a lista aos poucos (paginação), mostrando apenas 10 cuidadores por vez.</td>
    </tr>
    <tr>
      <td align="center"><b>F05</b></td>
      <td><b>Filtro de Busca</b></td>
      <td>Invasão pelo campo de pesquisa.</td>
      <td>Alguém apaga o banco de dados escrevendo comandos maliciosos na barra de busca.</td>
      <td align="center"><kbd>5</kbd></td>
      <td>O sistema confia em tudo que o usuário digita e não filtra os textos.</td>
      <td align="center"><kbd>2</kbd></td>
      <td align="center"><kbd>3</kbd></td>
      <td align="center"><kbd>30</kbd></td>
      <td>Criar regras que proíbem o usuário de digitar símbolos especiais na pesquisa.</td>
    </tr>
  </tbody>
</table>`