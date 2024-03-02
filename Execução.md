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

