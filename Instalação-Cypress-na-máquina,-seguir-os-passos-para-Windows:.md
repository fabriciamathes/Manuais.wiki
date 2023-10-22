## Ao retornar erro de proxy, realizar a instalação assim:
1. Para realizar download direto para versões antigas, realizar via URL passando a versão desejada https://download.cypress.io/desktop/11.2.0

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/e02f8526-11d2-4f82-96f9-4beb258df579)

2. Depois acessar o "CMD" e digitar o comando: 
> - npm install cypress@11.2.0; 
> - caso com o install dê erro, execurar direto o npm run cypress no terminal do VsCode; 


3. Obs: se a instalação do cypress ocorreu com sucesso, será criada a pasta da versão no diretório: C:\Users\fabricia_mathes\AppData\Local\Cypress\Cache
![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/fa787a76-c119-4a2c-916a-8d22d579bd33)

4. Mensagem de erro

SSL certificate problem: self signed certificate in certificate chain

> 1. Como solucionar
> Execute o comando abaixo:
> - npm set strict-ssl false

***


## Criar projeto do zero:
![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/eb250eef-a842-4ffc-9fa7-c31052db9c04)


***
## Estrutura teste nos arquivos com a extensão .cy.js
![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/8640974d-d8c6-43f3-b9ef-7cd03b346fc7)

**Hooks**: são pré-condições que devem ser executadas antes ou depois de cada teste. 
> - before() e beforeEach()
> - after() e afterEach()

**Modifiers**: pode ser adicionado a qualquer caso de teste (it) ou a uma suíte de testes (describe)
> - Only: executa apenas aquele teste
> - Skip: pula a execução do teste

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/d8839f7c-0db4-464f-8a28-822be1168da0)

### Principais comandos do Cypress
Para facilitar o uso do framework, listarei agora alguns dos principais comandos do Cypress.

1. Para encontrar elementos em tela:
> - **GET**: cy.get(‘[data-cy=name]’)
> - **CONTAINS**: cy.contains(“Cadastrar”)

2. Para interagir com elementos de tela:
> - **Type**: utilizado para escrever
> cy.get(‘[data-cy=name]’).type(“Joaozinho”);
> - **Click**: utilizado para clicar no elemento selecionado
> cy.get(locators.CADASTRO.btnCadastrar).click()
> - **Selecionar**: utilizado para selecionar um elemento
> cy.get(Loc.CADASTRO.campoUF).select(“RS”);
> - **Check/Uncheck**: utilizado para aplicar o check
> cy.get(‘[type=”checkbox”]’).check()

3. Asserções para nossos testes:

> - **Should**
> cy.get(locators.MENU.nomeUsuarioLogado).should(“contain.text”, “Joaozinho”);
> - **Expect**
> expect(response.body).has.property(“id”);

## Seletores:
Comandos utilizados na prática:

[beforeEach](https://www.educative.io/answers/what-are-before-and-beforeeach-hooks-in-cypress) - Utilizado para executar antes de um conjunto de testes. 

[cy.get](https://docs.cypress.io/api/commands/get#Syntax) - "Este comando é responsável por selecionar o elemento da tela no qual executamos uma ação. Funcionamento semelhante ao de levar o cursor do mouse em cima do que queremos."

cy.visit - "O comando visit é utilizado para acessar endereços virtuais. Com ele acessamos o site em que iremos realizar os testes."

[cy.intercept](https://dev-to.translate.goog/natanlbispo/cypress-trocando-cy-route-por-cy-intecept-mfa?_x_tr_sl=pt&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=sc) - "[...] o comando pode interceptar solicitações e respostas a chamadas feitas pela API, bem como suporte a solicitações de pesquisa, carregamentos de páginas e carregamentos de recursos."

[cy.fixture](https://docs.cypress.io/api/commands/fixture) - Carregar um conjunto fixo de dados localizado no diretório fixture.

[selectFile](https://blog.saeloun.com/2022/02/11/cypress-9.3.0-added-a-selectfile-command.html) - "[...]comando para selecionar arquivos em um elemento de entrada HTML5 e simular arrastar arquivos para o navegador."

location - obtém a localização do objeto da página atual. Pode passar propriedades como argumento
ex: cy.location('host') - obtém o host do objeto

then - permite ter acesso ao que o comando fornece, possibilitando alinhar mais comandos Cypress.

expect - verifica se o resultado é o esperado

click - "O comando click é utilizado para realizar a ação de clicar em um elemento da página e, para isso, deve ser utilizado em conjunto com o comando GET ou outro comando de mesma função."

wait - Serve para aguardar alguns milissegundos ou aguardar a resposta de uma requisição referenciada por alias (possibilitando acessar o resultado dessa requisição), antes de passar para o próximo comando.

should - "Should é um comando utilizado para fazer asserções na página. Este é normalmente o último comando a ser utilizado no cenário e serve para validar se o teste passou ou reprovou."

readFile -  O comando readFile serve para ler um arquivo e verificar sua existência. Por default, cy.readFile() verifica se o arquivo existe e falha se ele não existir. O comando continua tentando ler o arquivo caso ele não exista inicialmente, tentando até o arquivo existir ou retornar time out.

eq – seleciona uma posição em uma lista de elementos

contains – retorna o elemento que contém o texto

Atividade:  Defina o comando, descreva 1 exemplo insira as referências.

[siblings](https://docs.cypress.io/api/commands/siblings) - Obtenha elementos DOM irmãos

cy.get(“[data-testid=active]”).contains('Pessoa').siblings().children('ul')

parent - busca um nível acima da árvore DOM (o pai do elemento "ancora")

cy.get(“[data-testid=active]”).parent()
cy.get(“[data-testid=active]”).parent(“ul”) - obtém o elemento específico retornando à primeira ocorrência

parents - busca vários níveis acima da árvore DOM e retorna uma lista (os pais do elemento "ancora")

cy.get(“[data-testid=active]”).parents()
cy.get(“[data-testid=active]”).parents(“ul”) - obtém o elemento específico retornando todas as ocorrências











































