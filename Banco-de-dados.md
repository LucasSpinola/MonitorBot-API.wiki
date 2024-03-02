o Firebase Realtime Database é um banco de dados em tempo real baseado em nuvem que oferece sincronização automática e recursos poderosos para o desenvolvimento de aplicativos móveis e da web interativos e colaborativos. Ele ajuda os desenvolvedores a criar experiências de usuário mais dinâmicas e envolventes, permitindo que os dados sejam compartilhados e atualizados em tempo real entre todos os dispositivos e usuários conectados.

# Inicializando
  * ```
    {DB_FIRE}rtdb.firebaseio.com
    ```

# Nas configurações do seu serviceAccountKey.json
  * ```
    firebaseConfig = {
        apiKey: "",
        authDomain: "",
        databaseURL: "",
        projectId: "",
        storageBucket: "",
        messagingSenderId: "",
        appId: "",
        measurementId: ""
     };
    ```

# Coleções de Documentos

## Alunos

É responsável por armazenar os dados dos alunos. Os dados incluem informações como o nome do aluno, seu ID único, a turma a que pertence, os resultados dos minitestes que ele realizou, o número de matrícula e sua frequência nas aulas, é usada para rastrear o desempenho acadêmico e a participação dos alunos durante as atividades.
  * ```
    {DB_FIRE}/alunos
    ```

**Representação alunos Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "nome": "Augusto dos Santos",
                        "matricula": 20230076970,
                        "id_discord": "0649804861",
                        "turma": "LOP",
                        "sub_turma": "02A"
 
                     }
               } 
	}
    ```
## Miniteste

Os minitestes consistem em perguntas e suas respostas associadas, cada pergunta possui opções de resposta sendo elas (A, B, C e D), e as respostas corretas estão definidas entre essas opções. Sendo usado para armazenar o conteúdo dos minitestes, que podem ser usados ​​para avaliar o conhecimento dos alunos em um formato de teste breve.
  * ```
    {URL_FB}/minitestes
    ```

**Representação miniteste Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "pergunta": "O que é uma variável, no contexto de uma linguagem de programação?",
                        "teste": "T1",
                        "resposta":
                          { "A" : "A)Uma função." },
                          { "B" : "B)Um contador."},
                          { "B" : "C)Uma pessoa que varia (inconstante)."},
                          { "B" : "D)Um espaço de memória para armazenar um determinado tipo de dado."}
		   
                     }
               } 
	}
    ```
## Perguntas

São armazenadas perguntas juntamente com suas respostas associadas, essas perguntas e respostas são usadas como entrada para um motor de processamento de linguagem natural(NLP). Utilizado para alimentar um sistema de IA que é capaz de processar as perguntas feitas em linguagem natural e fornecer respostas relevantes com base nas informações contidas aqui.
  * ```
    {URL_FB}/perguntas
    ```

**Representação perguntas Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "pergunta": "como criar uma árvore de decisão?",
                        "resposta": "Este vídeo apresenta uma explicação sobre exercícios com IFs para implementar
                                     uma árvore de decisão. Ver vídeo https://www.youtube.com/watch?v=XNI4ct1W73o"
                     }
               } 
	}
    ```
## Logs

Os logs das perguntas não respondidas corretamente são mantidos nessa URL. Isso significa que, quando as perguntas feitas aos sistemas não recebem respostas corretas ou adequadas, essas interações são registradas como logs nesta URL. Isso pode ajudar a identificar padrões de erro ou áreas de melhoria no sistema.
  * ```
    {URL_FB}/logs
    ```

**Representação logs Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "pergunta": "Horário de atendimento do professor?",
                        "data": "1910-10-03",
                        "id_discord": "777777777",
                     }
               } 
	}
    ```

## Turmas consolidadas

Armazena informações sobre as turmas existentes no sistema, contém detalhes sobre cada turma, como identificação da turma, lista de alunos inscritos e outros dados relevantes relacionados à gestão e organização.
  * ```
    {URL_FB}/consolidadas
    ```

## Permissão

São mantidos os registros dos usuários que têm permissão de acesso ao banco de dados e aos comandos do Monitor Bot. Isso indica que é utilizado para controlar e gerenciar as autorizações de acesso à plataforma ou sistema, garantindo que apenas os usuários autorizados tenham permissão para executar ações específicas.
  * ```
    {URL_FB}/permissão
    ```

**Representação permissão Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "cargo": "Professor",
                        "id": "446132132164",
                        "nome": "Orivaldo Santana"
                     }
               } 
	}
    ```

## Presenças

São mantidos os registros dos usuários que realizam as atividades propostas pelo Monitor Bot. Assim guardando suas respostas a os minitestes, narrativo e presença.
  * ```
    {URL_FB}/presencas/{turma}/
    ```

**Representação presença Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "frequencia": {
                           "2024-03-02": "P"
                           "2024-03-04": "F"
                         },
                         "miniteste": {
                            "T1": "A",
                            "T2": "D"
                         },
                         "narrativo": {
                            "resposta": "trocando o pneu do carro com chave",
                            "resultado": "A sua resposta pode ser melhorada.",
                            "similaridade": 0.77
                         },
                         "matricula": "7575757",
                         "nome": "Alphonse Elric",
                         "sub_turma": "02A",
                     }
               } 
	}
    ```

## Turma

Armazena informações das turmas criadas no banco de dados, contém detalhes sobre cada turma, como identificação da turma, professor, id do professor e periodo outros dados relevantes relacionados à gestão e organização.
  * ```
    {URL_FB}/turmas
    ```

**Representação turma Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "docente": "Orivaldo",
                        "id_docente": "77777777",
                        "periodo": "2024-1"
                     }
               } 
	}
    ```

## Unidades

Armazena informações das unidades criadas no banco de dados, contendo as datas agendadas para aulas dos alunos. Essas datas são armazenadas com as informações de data, hora de início e hora de término de cada aula. Isso permite que o sistema gerencie e acompanhe o calendário das aulas de forma eficiente.
  * ```
    {URL_FB}/unidades
    ```

**Representação unidades Json.** 
 * ```
	{
		"-NZTNtjTBZUz0VMJrwvz" {
                    {
                        "Data": "2024-03-04",
                        "HoraFinal": "12:20:00",
                        "HoraInicial": "10:40:00"
                     },
                 "-NZTNtjTBZUz0VMJzmwt" {
                    {
                        "Data": "2024-03-08",
                        "HoraFinal": "12:20:00",
                        "HoraInicial": "10:40:00"
                     }
               } 
	}
    ```