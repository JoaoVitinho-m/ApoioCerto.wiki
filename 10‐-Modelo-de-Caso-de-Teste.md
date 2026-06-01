### [ID] - [Nomenclatura Técnica do Teste]
* **Objetivo da Validação:** [Ex: Homologar a recusa de senhas fora do padrão de segurança]
* **Técnica de Modelagem:** [Ex: Análise de Valor de Borda]
* **Pré-condições Sistêmicas:** [Ex: Serviço de banco de dados ativo na porta 3306]

#### Parâmetros de Entrada 
* [Ex: `user/usuario` = "admin@apoiocerto.com.br", `password/senha` = "UCB@123"]

#### Procedimento de Execução
1. Instanciar o navegador via WebDriver na rota "/login".
2. Injetar as variáveis nos respectivos elementos DOM.
3. Disparar a ação de "Submit".

#### Resultado Esperado
* [Ex: O sistema deve interceptar a requisição, exibir a div de erro "Senha fora do padrão" e manter a sessão inativa.]