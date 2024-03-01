O Docker é uma plataforma de código aberto que permite a criação, o envio e a execução de aplicativos em contêineres. Um contêiner é uma unidade leve e portátil que encapsula o código, suas dependências e as configurações necessárias para executar um aplicativo. A função principal do Docker é facilitar a criação, distribuição e execução consistente de aplicativos em diferentes ambientes, desde o desenvolvimento até a produção.

# Realizando a implantação da API do Monitor Bot!

**Criando um contêiner usando Docker:**
```
$ docker build -t apibot-monitor:tag . 
```
**Para executar o contêiner:**
```
$ docker run -e TZ=America/Sao_Paulo -p 8000:8000 user/name_image:tag
```
**Exemplo do Dockerfile para o projeto:**
```
#It instructs Docker Engine to use official python:3.10 as the base image
FROM python:3.10

#It creates a working directory(app) for the Docker image and container
WORKDIR /app

#It copies the framework and the dependencies for the FastAPI application into the working directory
COPY requirements.txt .

#It will install the framework and the dependencies in the `requirements.txt` file.
RUN pip install -r requirements.txt

RUN python -m spacy download pt_core_news_sm

#It will copy the remaining files and the source code from the host `fast-api` folder to the `app` container working directory
COPY . .

#It will expose the FastAPI application on port `8000` inside the container
EXPOSE 8000

#It is the command that will start and run the FastAPI application container
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```