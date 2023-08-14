# Workflow de férias

## Setup

1. Criar um projeto .NET 6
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




