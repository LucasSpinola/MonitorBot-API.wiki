o Firebase Realtime Database é um banco de dados em tempo real baseado em nuvem que oferece sincronização automática e recursos poderosos para o desenvolvimento de aplicativos móveis e da web interativos e colaborativos. Ele ajuda os desenvolvedores a criar experiências de usuário mais dinâmicas e envolventes, permitindo que os dados sejam compartilhados e atualizados em tempo real entre todos os dispositivos e usuários conectados.

# Inicializando
  * ```
    {DB_FIRE}rtdb.firebaseio.com
    ```

# Nas configurações do seu banco use o serviceAccountKey.json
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
                        "id": "0649804861",
                        "turma": "02A",
                        "frequencia":
                          { "data" : "1" }
 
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
                          { "A" : "Uma função." },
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