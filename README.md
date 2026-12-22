# ProjetoRestaurante

Sistema desktop para organizar o atendimento de um restaurante, do cadastro das mesas ao preparo dos pedidos.

## Funcionalidades

- Cadastrar e excluir mesas.
- Cadastrar, editar e excluir produtos.
- Adicionar produtos ao carrinho, ajustar quantidades e finalizar pedidos.
- Consultar pedidos na cozinha e marcar o preparo como concluído.

## Stack

C# e .NET 9, Blazor com Photino.Blazor 3.2.0 e Entity Framework Core 9.0.0 com SQLite.

## Como rodar

Use um ambiente gráfico com o SDK do .NET 9 e as dependências nativas do Photino. No Windows, verifique se o WebView2 Runtime está instalado.

Na raiz do repositório, instale a ferramenta do Entity Framework se ainda não tiver a versão 9.

```sh
dotnet tool install --global dotnet-ef --version 9.0.0
```

Aplique as migrações para preparar o arquivo local `restaurante.db` e inicie o aplicativo.

```sh
dotnet ef database update
dotnet run
```

## Status

A versão atual usa um banco local. A migração inicial está em [Data/Migrations](Data/Migrations).
