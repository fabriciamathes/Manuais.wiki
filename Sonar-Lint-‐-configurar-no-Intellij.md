## Instalação e Configuração do Sonar

1. Inicie o IntelliJ.
2. Na lupa, que fica no canto superior direito da tela, escreva “plugin”.
3. A opção Plugins irá aparecer. Clique nela e uma nova janela abrirá.
4. Nesta nova janela procure por sonarlint na opção Marketplace.
5. Instale o plugin.


***
## Utilizando o SonarQube
1. Para utilizar o Sonarlint, a primeira coisa a fazer é abrir seu componente no IntelliJ.
2. Com ele aberto, selecione-o, clicando com o botão esquerdo do mouse.
3. Na janela do Sonarlint clicar no botão com desenho das ferramentas à esquerda.
4. Na janela que abre, clique no botão “Search in list..”.
5. Pesquisar na lista que abriu o seu componente.
6. Selecione-o e dê ok até fechar todas as janelas.
7. Clicar com o botão direito do mouse no componente a inspecionar.
8. Ir na opção “Sonarlint” e “Analyze with Sonarlint”. Aguardar a análise.
9. As informações de Issues serão trazidas do servidor e aparecerão na janela do Sonarlint.


***
## Conectando com SonarQube da empresa


1. Para configurar a conexão com o servidor do sonarqube da **Empresa**, é preciso entrar na opção de configuração do Sonarlint.
- No canto esquerda da janela tem um botão com desenho de duas ferramentas.
- Clique nelas e abrirão as configurações do sonarlint.
- Marcar a opção “Enable binding to remote SonarQube server”.

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/14e6cda6-e6bb-46db-a8b7-a46ef9bc957e)

2. O botão “Configure the connection...” vai abrir como opção de seleção, clique nele.

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/49fbe417-df04-43a2-b10c-e64b2bfae1fb)

3. Após, selecione o sinal de mais “+”.
- Abrirá a janela para cadastramos o servidor do **Empresa**.

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/96da41ad-fbdf-4933-8e38-65a442478ddd)

4. Coloque um nome em “Configuration Name:”.
- Marque a opção sonarqube e indique a URL em “SonarQube URL:”, https://sonarqube.empresa.net/
-Clique em Next.

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/4aea7914-1aea-4fd6-8d62-ecba04c0f6c8)

5. Então, em “Authentication type:”, selecione “Token”.
- Selecione Create Token.
- O SonarQube irá abrir.
- Crie um token.
- Copie e cole o valor criado no campo indicado no Intellij.
- Clique em Next.

![image](https://github.com/fabriciamathes/Documenta-o/assets/50772126/82a10d70-2dd7-4232-83aa-25e9b6f20ad8)

6. Depois, dê ok nas janelas de configuração.