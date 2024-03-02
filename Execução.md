# Teste local

## Pré-requisitos

* **Python**

  Certifique-se de ter o Python instalado em sua máquina. Você pode baixar e instalar a versão mais recente do Python em python.org.

* **FastAPI**

  Você precisará instalar o FastAPI e o uvicorn (um servidor ASGI) para executar o backend da aplicação. Você pode instalá-los usando o pip, o 
  gerenciador de pacotes do Python. Abra um terminal e execute o seguinte comando:
  
  ```pip install fastapi uvicorn```

* **Firebase**

  Para integrar com Firebase, você precisará do SDK Firebase para Python. Instale-o usando o pip:

  ```pip install firebase-admin```

# Configuração do Projeto

## Clone o Repositório:

Clone o repositório do projeto do GitHub para a sua máquina usando o Git. Abra um terminal e execute o seguinte comando:

bash
Copy code
git clone <URL_DO_REPOSITÓRIO>
Configuração do Firebase:

Acesse o console do Firebase (https://console.firebase.google.com/).
Crie um novo projeto ou selecione um existente.
Vá para as configurações do projeto e role até encontrar as configurações do SDK.
Baixe o arquivo JSON de configuração.
Coloque esse arquivo na pasta do projeto.
Configuração do Backend:

Navegue até a pasta do backend do projeto.

Abra um terminal na pasta do backend.

Execute o servidor FastAPI usando o Uvicorn com o seguinte comando:

css
Copy code
uvicorn main:app --reload
O servidor estará agora em execução.

Configuração do Frontend:

Navegue até a pasta do frontend do projeto.
Siga as instruções fornecidas no README ou no arquivo de configuração do frontend para configurar e executar o frontend.
Observações:
Certifique-se de que o MongoDB está configurado corretamente para o backend, conforme mencionado nas instruções originais.
Verifique a estrutura do projeto e os requisitos específicos conforme mencionado nos arquivos README ou na documentação fornecida no repositório do projeto.
Seguindo esses passos, você será capaz de executar o projeto Python com FastAPI e integração com Firebase em sua máquina local.

## **Acesso via SSH**

O processo de execução do Monitor Bot via SSH envolve uma série de etapas que permitem iniciar e executar o bot com sucesso. Essas etapas incluem acessar o servidor remotamente via SSH, navegar até o diretório do DiscordBot, ativar o ambiente virtual (virtual environment) apropriado e, finalmente, iniciar a execução do bot através do arquivo ```main.py```.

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