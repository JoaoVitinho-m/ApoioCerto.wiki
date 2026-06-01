1. Seleção dos Atributos de Qualidade Relevantes
Dada a criticidade do domínio do sistema (saúde e cuidados domiciliares), estabeleci dois pilares primários para validação:

1.1 Adequação Funcional (Functional Suitability): O sistema não tolera inconsistências na gestão de horários ou perdas de registros médicos. Defini como meta técnica atingir 100% de aprovação (Pass rate) nos testes automatizados dos requisitos primários (RF01, RF02, RF03).

1.2 Usabilidade (Operabilidade e Prevenção de Erros): Considerando que o público engloba usuários idosos, a interface deve ser resiliente a erros operacionais. A meta é garantir que interações acidentais, como cliques múltiplos na submissão de formulários, sejam bloqueadas em 100% dos casos.

2. Metodologia de Medição e Ferramentas

2.1 Aferi a qualidade do produto utilizando as métricas de Densidade de Defeitos (por módulo de interface) e Taxa de Sucesso de Execução dos cenários.

2.2 Para a execução prática, adotei o framework corporativo de automação Robot Framework integrado à biblioteca Selenium. Esta escolha estratégica permite a extração de logs auditáveis (report.html) que servem como evidência da estabilidade do código.

3. Viabilidade: Ambiente Acadêmico vs. Cenário Profissional

3.1 Em uma infraestrutura corporativa Cloud, eu integraria aos processos os Testes de Eficiência de Desempenho (Carga e Estresse) utilizando ferramentas como Apache JMeter.

3.2 Tendo em vista as restrições do ambiente da disciplina, limitei o escopo analítico à execução dos Testes Funcionais e de Interface (UI) em ambiente local, garantindo a homologação absoluta das regras de negócio antes de prever escalonamento de servidores.