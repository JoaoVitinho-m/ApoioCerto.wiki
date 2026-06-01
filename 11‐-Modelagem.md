Modelagem de Casos de Teste (Índice Geral)

Como responsável técnico pelo projeto, centralizei neste documento toda a modelagem de testes de caixa preta do sistema ApoioCerto.
1. Técnica: Partição de Equivalência (PE)
Aqui eu dividi as entradas de dados em grupos (válidos e inválidos). Se o sistema aceita um dado do grupo válido, ele deve aceitar todos; se recusa um do inválido, recusa todos.

[[CT01] - Validação de Formato de E-mail para Login (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT01)

[[CT02] - Tipo de Especialidade Médica no Filtro de Busca (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT02)

[[CT03] - Cadastro de Senha com Padrão de Segurança (Controle de Falha - F03)](https://www.google.com/search?q=11.-Modelagem-CT03)

[[CT04] - Injeção de Código Malicioso na Busca (Controle de Falha - F05)](https://www.google.com/search?q=11.-Modelagem-CT04)

[[CT05] - Seleção de Categoria de Medicamento no Diário (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT05)

[[CT06] - Formato de Arquivo Aceito para Foto de Perfil (Controle de Falha)](https://www.google.com/search?q=11.-Modelagem-CT06)

[[CT07] - Seleção de Turno Padrão (Manhã, Tarde, Noite) (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT07)

[[CT08] - Formato do Código de Recuperação de Senha (Controle de Falha)](https://www.google.com/search?q=11.-Modelagem-CT08)

2. Técnica: Análise de Valor de Borda (AVB)
Nesta técnica, meu foco foi testar os limites extremos do sistema. Os bugs geralmente se escondem no máximo ou no mínimo permitido pelos campos.

[[CT09] - Limite de Cliques Rápidos no Botão de Agendar (Controle de Falha - F01)](https://www.google.com/search?q=11.-Modelagem-CT09)

[[CT10] - Limite Máximo de Caracteres no Diário de Rotina (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT10)

[[CT11] - Agendamento na Virada do Servidor (23h59 para 00h00) (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT11)

[[CT12] - Idade Mínima Permitida para Cadastro de Cuidador (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT12)

[[CT13] - Tempo Limite de Carregamento na Busca de Perfis (Controle de Falha - F04)](https://www.google.com/search?q=11.-Modelagem-CT13)

[[CT14] - Quantidade Máxima de Especialidades por Profissional (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT14)

[[CT15] - Limite de Caracteres no Nome Completo do Paciente (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT15)

[[CT16] - Tamanho Máximo em Megabytes para Envio de Foto (Controle de Falha)](https://www.google.com/search?q=11.-Modelagem-CT16)

3. Técnica: Tabela de Decisão (TD)
Usei essa técnica para as Regras de Negócio mais complexas. Ela cruza várias condições para definir o que o sistema é obrigado a fazer (Se X e Y acontecerem, então o resultado é Z).

[[CT17] - Liberação de Avaliação Baseada em Plantão Concluído (Aceite - RN01)](https://www.google.com/search?q=11.-Modelagem-CT17)

[[CT18] - Bloqueio do Diário Fora do Horário Oficial do Plantão (Aceite - RN02)](https://www.google.com/search?q=11.-Modelagem-CT18)

[[CT19] - Bloqueio de Confirmação por Conflito de Agenda (Controle de Falha - F01)](https://www.google.com/search?q=11.-Modelagem-CT19)

[[CT20] - Restrição de Acesso a Telas Baseado no Perfil (Familiar vs Cuidador) (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT20)

[[CT21] - Comportamento do Sistema sem Internet no Preenchimento (Controle de Falha - F02)](https://www.google.com/search?q=11.-Modelagem-CT21)

[[CT22] - Sincronização de Dados Locais com a Nuvem após Reconexão (Controle de Falha)](https://www.google.com/search?q=11.-Modelagem-CT22)

[[CT23] - Exportação de Histórico Médico com Filtro de Datas (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT23)

[[CT24] - Cancelamento de Plantão pelo Familiar dentro do Prazo Válido (Aceite)](https://www.google.com/search?q=11.-Modelagem-CT24)