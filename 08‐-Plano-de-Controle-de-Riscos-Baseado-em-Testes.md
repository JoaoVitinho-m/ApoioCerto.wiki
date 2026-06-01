>T01 - Automação de Segurança de Sessão (Mitigação do F03):

 > Estratégia: Desenvolvimento de script Robot Framework para Stress Testing em formulários de Login, injetando arrays de credenciais inválidas. O critério de aceite exige o retorno do status 401 Unauthorized e o bloqueio da interface em 100% das tentativas falhas.

>T02 - Automação de Prevenção de Concorrência (Mitigação do F01):

 > Estratégia: O robô de automação localizará o botão de "Confirmar Reserva" e efetuará disparos de cliques em milissegundos. O cenário só será aprovado se a aplicação contabilizar exatamente 1 request ao banco e invalidar os cliques subsequentes.

>T03 - Teste Manual de Resiliência Offline (Mitigação do F02):

 > Estratégia: Execução de teste funcional de Caixa Preta simulando a perda de infraestrutura de rede (Modo Avião). Validação do mecanismo de armazenamento em LocalStorage até o restabelecimento da conectividade com a API.