# Início

O Elsa Workflow é uma engine para a criação de workflows, eles podem ser criados por meio de código ou por meio de uma interface gráfica disponível através de pacotes adicionais.

## Elsa Core

Para iniciar qualquer projeto com Elsa o mínimo necessário é o pacote ``Elsa.Core``, ele provém a estrutura básica da engine.
Essa engine pode ser acessada por meio de uma interface gráfica, linha de comando ou diretamente por código.

## Interface gráfica

O Elsa Workflow possui uma interface gráfica pela qual é possível criar, editar, monitorar e gerenciar os workflows.

Essa interface por ser instalada em um projeto Elsa utilizando o pacote `Elsa.Designer.Components.Web`

## .NET API

Para que o .NET seja capaz de manipular o Elsa é necessário instalar ao projeto a API do Elsa utilizando o pacote `Elsa.Server.Api`


## Pacotes do Elsa Workflow

Existem ainda vários pacotes que adicionam funcionalidades ao Elsa, que são acessíveis pela interface gráfica.

### Envio de email

`Elsa.Activities.Email` é o pacote utilizado para enviar emails por meio do Elsa Workflow.

Ele deve ser instalado no projeto e configurado no arquivo Program.cs para ser acessível, esse pacote depende de um servidor de email Smtp e é declarado seguindo o modelo:

![Config elsa email](images/image.png)

### Chamadas Http

O Elsa workflow é capaz de receber e requisitar chamadas http e para isso precisa do pacote `Elsa.Activities.Http`

### Temporizadores

`Elsa.Activities.Temporal.Quartz`

### Persistência no SQLite

`Elsa.Persistence.EntityFramework.Sqlite`

