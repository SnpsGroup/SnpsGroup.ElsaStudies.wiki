# Workflow de férias

## Setup

1. Criar um projeto utilizando o modelo MVC do .NET 6 `dotnet new mvc -n "ElsaStudies.Server.Dashboard"`
2. Instalar os pacotes necessários para o funcionamento

```c#
<PackageReference Include="Elsa.Activities.Email" Version="2.12.0" />
<PackageReference Include="Elsa.Activities.Http" Version="2.12.0" />
<PackageReference Include="Elsa.Activities.Temporal.Quartz" Version="2.12.0" />
<PackageReference Include="Elsa.Core" Version="2.12.0" />
<PackageReference Include="Elsa.Designer.Components.Web" Version="2.12.0" />
<PackageReference Include="Elsa.Persistence.EntityFramework.Sqlite" Version="2.12.0" />
<PackageReference Include="Elsa.Server.Api" Version="2.12.0" />
```

3. Preparar o servidor Smtp local
   
```docker run -p 3000:80 -p 2525:25 rnwood/smtp4dev:linux-amd64-3.1.0-ci0856 ```

4. Arquivo appsettings.Development.json (apontar para as portas corretas)

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Elsa": {
    "Server": {
      "BaseUrl": "https://localhost:7127"
    },
    "Smtp": {
      "Host": "localhost",
      "Port": "2525",
      "DefaultSender": "noreply@acme.com"
    }
  }
}
```

5. Configurar os pacotes instalados no Program.cs

```c#
using Elsa;
using Elsa.Persistence.EntityFramework.Core.Extensions;
using Elsa.Persistence.EntityFramework.Sqlite;

//Restante do código

var elsaSection = builder.Configuration.GetSection("Elsa");

builder
  .Services
    .AddElsa(elsa => elsa
      .UseEntityFrameworkPersistence(ef => ef.UseSqlite())
      .AddConsoleActivities()
      .AddHttpActivities(elsaSection.GetSection("Server").Bind)
      .AddEmailActivities(elsaSection.GetSection("Smtp").Bind)
      .AddQuartzTemporalActivities()
      .AddWorkflowsFrom<Startup>()
    )
    .AddElsaApiEndpoints();
``` 

6. Para os endpoints do Workflow serem acessíveis por aplicações externas é necessário configurar o CORS no arquivo Program.cs

```c#
builder
  .Services
    .AddCors(optios => optios
      .AddDefaultPolicy(policy => policy
        .AllowAnyOrigin()
        .AllowAnyMethod()
        .AllowAnyHeader()));

//Restante do código

app.UseCors();
```

## Criar interface gráfica

Usando o comando indicado no item 1 da sessão anterior para criar a aplicação o modelo criado proverá uma estrutura básica já contendo um algumas páginas.

Para criar a interface gráfica basta adicionar as bibliotecas e utilizar os componentes Elsa substituindo a view Home, editando o seu Index.cshtml com o seguinte código:

```html
<link rel="icon" type="image/png" sizes="32x32" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/images/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/images/favicon-16x16.png">
<link rel="stylesheet" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/assets/fonts/inter/inter.css">
<link rel="stylesheet" href="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/elsa-workflows-studio.css">

<script src="/_content/Elsa.Designer.Components.Web/monaco-editor/min/vs/loader.js"></script>
<script type="module" src="/_content/Elsa.Designer.Components.Web/elsa-workflows-studio/elsa-workflows-studio.esm.js"></script>


<elsa-studio-root server-url="https://localhost:7127" monaco-lib-path="_content/Elsa.Designer.Components.Web/monaco-editor/min">
    <elsa-studio-dashboard></elsa-studio-dashboard>
</elsa-studio-root>

```
## Workflow

Com todos os passos completos com exito a interface do Elsa deve estar disponível no endereço da aplicação, que deve ser o mesmo declarado no `appsettings.Development.json` neste projeto.

O Elsa oferece uma interface padrão contendo as seguintes opções:

![Elsa interface options](images/ElsaOptions.png) 

1. Na sessão Workflow Definitions crie um workflow
2. Ao clicar em start um menu irá se abrir com todas as atividades disponíveis para serem adicionadas ao workflow

### Início

Para iniciar esse workflow utilizei uma atividade "HTTP Endpoint", que cria um endpoint para receber uma requisição HTTP.

O corpo da requisição esperado pelo restante do workflow é o seguinte:

```json
{
"vacation": {
    "approverName": "Brendan Eich",
    "approverEmail": "brendan.eich@acme.com",
    "applicantName": "John Papa",
    "applicantEmail": "john.papa@acme.com",
    "dateBegin": "10-02-2023",
    "dateFinish": "10-20-2023"
    }
}
```

**Configuração da atividade**

1. Properties
   1. Configurar o endpoint para `/ferias` no campo path
   2. Utilizar o método POST, já que vamos receber um corpo
   3. Ativar a opção "Read Content", que habilita o Elsa a receber e propagar o corpo da requisição
   ![Begin Properties](images/BeginProperties.png)

2. Common
   1. Nomear a atividade utilizando o campo Name
  ![Begin Common](images/BeginCommon.png)

3. Clicar em "Save"

### Salvar variável

Criar uma nova atividade do tipo Set Variable após a atividade de início

**Configurações da atividade**

1. Properties
   1. Configurar o nome da variável no campo "Variable Name"
   2. Configurar o valor da variável utilizando a opção de Javascript para acessar o input da atividade
    ![Set Variable Properties](images/SetVariableProperties.png)
2. Salvar

### Email de aprovação

Criar uma atividade do tipo "SendEmail".

A atividade de email de aprovação vai gerar 3 diferentes saídas Success, Done e Unexpected Error.

**Configurações da atividade**

1. Properties
   1. Preencher o campo "From" utilizando Liquid, vamos acessar a variável criada anteriormente usando o comando `{{Variables.vacation.applicantEmail}}`
   2. Preencher o campo "To" utilizando Javascript, vamos acessar diretamente a saída da atividade do início usando o comando ``[`${activities.begin.Output().Body.vacation.applicantEmail}`]``, esse campo aceita um array de strings
   3. Preencher o campo "Subject" utilizando o Liquid, nesse caso é uma string misturando a variável criada anteriormente e uma string default
   4. Preencher o campo "Body" usando Liquid, esse campo aceita código html: (esse código contém dois botões para envio de sinais que serão utilizados no decorrer do workflow)
      ```html
      <!doctype html>
      <html lang="en">
        <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1">
          <title>Bootstrap demo</title>
          <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-4bw+/aepP/YC94hEpVNVgiZdgIC5+VKNBQNGCHeKRQN+PtmoHDEXuppvnDJzQIu9" crossorigin="anonymous">
        </head>
        <body>
          <h1>Solicitação de férias recebida de {{ Variables.vacation.applicantName }}</h1>

          <a href="{{ "Approve" | signal_url }}"><button type="button" class="btn btn-success m-2">Aprovar</button></a>
          <a href="{{ "Reject" | signal_url }}"><button type="button" class="btn btn-danger m-2">Rejeitar</button></a>
          <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-HwwvtgBNo3bZJJLYd8oVXjrBZt8cqVSpeBNS5n7C8IVInixGAoxmnlMuBnhbgrkm" crossorigin="anonymous"></script>
        </body>
      </html>
      ``` 
      ![Email Approver](images/EmailApprover.png)
2. Salvar

### Confirmação de envio do email

Criar uma atividade do tipo WriteHttpResponse relacionada as saídas Success e Done do email enviado.

**Configurações da atividade**

![Email Confirmation](images/EmailConfirmation.png)

### Feedback de erro no envio de email

Criar uma atividade do tipo WriteHttpResponse relacionada as saídas Success e Done do email enviado.

**Configurações da atividade**

![Email Error](images/EmailError.png)

### Fork

Criar uma atividade do tipo "Fork" ligada na saída da atividade de confirmação de email.

**Configurações da atividade**

Configurar 3 saídas diferentes uma para a aprovação, uma para desaprovação e uma para reenviar

![Fork](images/Fork.png)


### Sinal de desaprovação

Criar uma atividade do tipo "Signal Received" ligada na saída de Desaprovação do Fork

Essa atividade vai gerar um endpoint que foi configurado no html do email enviado no trecho ``{{ "Reject" | signal_url }}``

**Configurações da atividade**

- Configurar o campo "Signal" com o sinal esperado "Reject"

![Reject Signal](images/RejectSignal.png)

### Sinal de Aprovação

Criar uma atividade do tipo "Signal Received" ligada na saída de Aprovação do Fork

Essa atividade vai gerar um endpoint que foi configurado no html do email enviado no trecho ``{{ "Approve" | signal_url }}``

**Configurações da atividade**

- Configurar o campo "Signal" com o sinal esperado "Approve"

![Approve Signal](images/ApproveSignal.png)

### Email de aprovação

Criar uma atividade do tipo "SendEmail".

![Approve Email](images/ApproveEmail.png)

### Email de desaprovação

Criar uma atividade do tipo "SendEmail".

![Reject Email](images/RejectEmail.png)

### Finalização

Criar uma atividade do tipo "Join" unindo os caminhos do workflow e finalizando-o.

![Join](images/Join.png)




