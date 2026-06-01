# Documentação e Testes — Agendamento de Cuidador

## 1. Modelagem de Teste API — Particionamento de Equivalência

**Endpoint:** `POST /agendamento`

**Partições de Equivalência — Data do Turno e Disponibilidade**

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Data Inválida (Passado) | Tentativa de agendar um turno para um dia anterior à data atual. | 400 - Data de agendamento inválida |
| **P2** | Conflito de Agenda | Horário já reservado para o cuidador solicitado. | 409 - Conflito de agendamento |
| **P3** | Agendamento Válido | Data futura e horário disponível na agenda do profissional. | 201 - Agendamento confirmado com sucesso |

**Casos de teste derivados**

**CT01 — Partição P1: Data Inválida**
```json
{
  "idCuidador": "1029",
  "idFamiliar": "505",
  "dataTurno": "2020-05-10",
  "horaInicio": "08:00"
}
{
  "idCuidador": "1029",
  "idFamiliar": "505",
  "dataTurno": "2026-10-15",
  "horaInicio": "14:00"
}
{
  "idCuidador": "1029",
  "idFamiliar": "505",
  "dataTurno": "2026-12-01",
  "horaInicio": "08:00"
}

CT02 — Partição P2: Conflito de Agenda

{
  "idCuidador": "1029",
  "idFamiliar": "505",
  "dataTurno": "2026-10-15",
  "horaInicio": "14:00"
}

Resultado esperado: Conflito de agendamento.

CT03 — Partição P3: Agendamento Válido

{
  "idCuidador": "1029",
  "idFamiliar": "505",
  "dataTurno": "2026-12-01",
  "horaInicio": "08:00"
}

Resultado esperado: Agendamento confirmado com sucesso.
