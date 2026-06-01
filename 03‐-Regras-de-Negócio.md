[RN01] - Validação de Vínculo Contratual para Avaliação:

Diretriz: A plataforma apenas liberará a funcionalidade de "Avaliação/Feedback" de um Cuidador para o usuário Familiar caso o banco de dados registre a conclusão sistêmica de um plantão entre as partes.

Justificativa: Proteção da reputação dos profissionais contra manipulação de métricas por contas sem vínculo real de serviço.

[RN02] - Trava Temporal de Preenchimento de Prontuário:

Diretriz: O formulário de "Diário de Rotina" permanecerá inativo (disabled) para digitação, a menos que a hora do servidor corresponda ao intervalo de um agendamento com o status "Em Andamento".

Justificativa: Mitigação do risco de registros retroativos ou previsões futuras, garantindo o rigor e a veracidade legal das anotações de enfermagem.

[RN03] - Exclusividade de Locação de Agenda:

Diretriz: O sistema bloqueará a efetivação de novas reservas se houver qualquer intersecção de minutos com um plantão previamente confirmado para o mesmo Cuidador.

Justificativa: Prevenção de falhas humanas (o chamado double-booking), assegurando a entrega do serviço contratado sem interrupções.