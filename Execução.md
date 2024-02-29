O processo de execução do Monitor Bot via SSH envolve uma série de etapas que permitem iniciar e executar o bot com sucesso. Essas etapas incluem acessar o servidor remotamente via SSH, navegar até o diretório do DiscordBot, ativar o ambiente virtual (virtual environment) apropriado e, finalmente, iniciar a execução do bot através do arquivo ```main.py```.

## **Acesso via SSH**

Primeiro, é necessário acessar o servidor onde o DiscordBot está hospedado via SSH. Use o seguinte comando, substituindo seu_usuario pelo nome de usuário 
correto e seu_servidor pelo endereço IP ou nome de domínio do servidor:

* ```
   ssh seu_usuario@seu_servidor
  ```

Você pode ser solicitado a inserir a senha do usuário para se autenticar no servidor.

## **Navegar até o Diretório do Monitor Bot**

Após acessar o servidor via SSH, navegue até o diretório onde o DiscordBot está localizado. Use o comando cd para se deslocar entre os diretórios. Por exemplo, se o DiscordBot estiver localizado na pasta "DiscordBot", digite o seguinte comando:

* ```
   cd DiscordBot
  ```

## **Ativar o Ambiente Virtual**

É recomendável utilizar um ambiente virtual para isolar as dependências do Monitor Bot e evitar conflitos com outras bibliotecas ou projetos. Ative o ambiente virtual executando o seguinte comando:

* ```
   source venv/bin/activate
  ```

Lembrando que o nome do ambiente virtual (venv no exemplo acima) pode variar dependendo das configurações do seu projeto.

## **Iniciar a Execução do Bot**

Finalmente, inicie a execução do DiscordBot utilizando o Python e o arquivo main.py. Execute o seguinte comando:

* ```
   python main.py
  ```

O DiscordBot agora deve iniciar e começar a interagir com o servidor do Discord de acordo com a lógica implementada no arquivo main.py

O processo de execução do DiscordBot via SSH envolve acessar o servidor remotamente, navegar até o diretório do projeto, ativar o ambiente virtual e iniciar a execução do bot através do arquivo main.py. Esses passos garantem que o DiscordBot funcione corretamente e possa interagir com os servidores do Discord de acordo com a implementação específica do projeto. Certifique-se de adaptar os comandos e nomes de diretórios de acordo com a sua configuração e ambiente.
