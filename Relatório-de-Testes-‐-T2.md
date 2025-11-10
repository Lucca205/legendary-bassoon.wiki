Relatório de Testes Automatizados — T2 (OrangeHRM)

1. Objetivo
Este relatório tem como objetivo documentar o plano de testes e a execução dos testes automatizados desenvolvidos com Selenium WebDriver e PHPUnit, simulando o fluxo de cadastro e login de usuário inspirado no sistema OrangeHRM.



2. Escopo dos Testes
Os testes têm foco em validação funcional de sistema (E2E), simulando o comportamento do usuário em uma aplicação web.

| ID | Caso de Teste | Descrição | Resultado Esperado |
|----|----------------|------------|--------------------|
| CT-01 | Cadastro de Usuário | Verificar se o sistema permite cadastrar um novo usuário preenchendo nome, e-mail e senha válidos. | Exibição da tela de login após o envio do formulário. |
| CT-02 | Login de Usuário | Validar se o sistema autentica corretamente um usuário previamente cadastrado. | Exibição da tela “Dashboard” com mensagem “Bem-vindo”. |
| CT-03 | Fluxo Completo | Executar o fluxo completo de cadastro + login + acesso ao dashboard. | O teste finaliza com sucesso e gera prints das telas. |


 3. Ferramentas Utilizadas
- Linguagem: PHP 8.2  
- Gerenciador de dependências: Composer  
- Framework de teste: PHPUnit  
- Automação de interface: Selenium WebDriver  
- Driver de navegador: ChromeDriver (modo headless)  
- Sistema base: OrangeHRM (analisado conceitualmente)



4. Plano de Teste
1. Preparar ambiente local (PHP + Composer + ChromeDriver)  
2. Configurar servidor local com páginas simuladas (`register.html`, `login.html`, `dashboard.html`)  
3. Implementar o teste automatizado em `tests/e2e/SeleniumLoginRegisterTest.php`  
4. Rodar os testes via PHPUnit:  
   ```bash
   ./vendor/bin/phpunit --filter SeleniumLoginRegisterTest

5. Conclusão

O teste automatizado foi executado com sucesso, demonstrando o domínio da automação de testes de sistema com Selenium.
O fluxo de cadastro e login foi validado end-to-end, gerando evidências visuais e resultado positivo em console.
O sistema OrangeHRM foi utilizado como base de análise e inspiração para o caso de uso testado. O uso de IA's foi realizado em diversos momentos, principalmente para auxiliar na rodagem dos testes