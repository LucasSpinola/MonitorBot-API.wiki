# Teste local

## Pré-requisitos

* **Python**

  Certifique-se de ter o Python instalado em sua máquina. Você pode baixar e instalar a versão mais recente do Python em [python.org](https://www.python.org).

* **FastAPI**

  Você precisará instalar o FastAPI e o uvicorn (um servidor ASGI) para executar o backend da aplicação. Você pode instalá-los usando o pip, o 
  gerenciador de pacotes do Python. Abra um terminal e execute o seguinte comando:
  
  ```
   pip install fastapi uvicorn
  ```

  ou veja a versão mais recente do fastapi em https://fastapi.tiangolo.com/#check-it
* **Firebase**

  Para integrar com Firebase, você precisará do SDK Firebase para Python. Instale-o usando o pip:

  ```
   pip install firebase-admin
  ```

# Configuração do Projeto

## Clone o Repositório

Clone o repositório do projeto do GitHub para a sua máquina usando o Git. Abra um terminal e execute o seguinte comando:

  ```
   pip install firebase-admin](https://github.com/LucasSpinola/orivaldo-api.git
  ```

* Configuração do Firebase:

  * Acesse o console do Firebase (https://console.firebase.google.com/).
  * Crie um novo projeto ou selecione um existente.
  * Vá para as configurações do projeto e role até encontrar as configurações do SDK.
  * Baixe o arquivo JSON de configuração.
  * Coloque esse arquivo na pasta do projeto.

* Configuração do Backend:

  * Navegue até a pasta do backend do projeto.
  * Abra um terminal na pasta do backend.
  * Execute o servidor FastAPI usando o Uvicorn com o seguinte comando:
  
   ```
    uvicorn main:app --reload
   ```
  
  O servidor estará agora em execução.

* Configuração do Frontend:

  * Navegue até a pasta do frontend do projeto.
  * Siga as instruções fornecidas no README ou no arquivo de configuração do frontend para configurar e executar o frontend.
  * Observações:
  * Certifique-se de que o MongoDB está configurado corretamente para o backend, conforme mencionado nas instruções originais.
  * Verifique a estrutura do projeto e os requisitos específicos conforme mencionado nos arquivos README ou na documentação fornecida no repositório 
  * do projeto.
  * Seguindo esses passos, você será capaz de executar o projeto Python com FastAPI e integração com Firebase em sua máquina local.

# Inicializar no servidor

## **Acesso via SSH**

O processo de execução do Monitor Bot via SSH envolve uma série de etapas que permitem iniciar e executar o bot com sucesso. Essas etapas incluem acessar o servidor remotamente via SSH, navegar até o diretório do DiscordBot, ativar o ambiente virtual (virtual environment) apropriado e, finalmente, iniciar a execução do bot através do arquivo ```main.py```.

Primeiro, é necessário acessar o servidor onde o DiscordBot está hospedado via SSH. Use o seguinte comando, substituindo seu_usuario pelo nome de usuário 
correto e seu_servidor pelo endereço IP ou nome de domínio do servidor:

* ```
   ssh seu_usuario@seu_servidor
  ```

Você pode ser solicitado a inserir a senha do usuário para se autenticar no servidor.

## **Download da imagem no servidor**

Após acessar o servidor via SSH, navegue até o diretório onde será instalada a imagem, use o comando cd para se deslocar entre os diretórios. Por exemplo, então digite o seguinte comando:

* ```
   docker pull username/nome-projeto:tag
  ```

## **Rodar a imagem virtual**

É recomendável utilizar um ambiente virtual para isolar as dependências do Monitor Bot e evitar conflitos com outras bibliotecas ou projetos. Ative o ambiente virtual executando o seguinte comando:

* ```
   $ docker run -e TZ=America/Sao_Paulo -p 8000:8000 user/name_image:tag
  ```


O processo de execução da FastApi via SSH envolve acessar o servidor remotamente, navegar até o diretório do projeto e iniciar a execução do Docker. Esses passos garantem que a API funcione corretamente e possa interagir com os servidores do Discord de acordo com a implementação específica do projeto. Certifique-se de adaptar os comandos e nomes de diretórios de acordo com a sua configuração e ambiente.