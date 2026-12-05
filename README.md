# API Calendário de Feriados BH

API em ASP.NET Core que retorna os feriados de Belo Horizonte por ano, incluindo feriados nacionais, estaduais e municipais, fixos e móveis.

## Tecnologias

- .NET 10 / ASP.NET Core
- Entity Framework Core + SQLite
- OpenAPI + Scalar (documentação da API em desenvolvimento)

## O que a API faz

- Retorna os feriados de um ano, com nome, data, descrição, tipo e se o feriado é fixo
- Se o ano não for informado, usa o ano atual
- Recalcula os feriados móveis a cada ano a partir da data da Páscoa: Carnaval, Segunda de Carnaval, Quarta de Cinzas, Quinta e Sexta-Feira Santa e Corpus Christi

Exemplo:

```http
GET /api/Holiday?ano=2026
```

```http
GET /api/Holiday
```

Resposta:

```json
[
  {
    "id": 1,
    "name": "Confraternização Universal",
    "date": "2026-01-01",
    "descricao": "Ano Novo",
    "tipo": 0,
    "eFixo": true
  }
]
```

O campo `tipo` segue o enum `HolidayType`:

| Valor | Tipo |
| ----- | ---- |
| 0 | Nacional |
| 1 | Estadual |
| 2 | Municipal |
| 3 | Desconhecido |

## Como os dados funcionam

Na primeira execução, a API cria o banco SQLite e importa os feriados do arquivo `HolidayApi/Data/feriados.ics`, pelo `DatabaseSeeder` e pelo `IcsParser`. Se o banco já tiver feriados, a importação não é repetida.

- **Feriados fixos:** a data usa o mês e o dia cadastrados, com o ano consultado.
- **Feriados móveis:** a data é recalculada para o ano consultado, a partir da Páscoa (`Helpers/CalcularPascoa.cs`).

## Estrutura do projeto

```
.
└── HolidayApi/
    ├── Controllers/
    │   └── HolidayController.cs   # GET /api/Holiday?ano=
    ├── Services/
    │   ├── HolidayService.cs
    │   └── Interfaces/
    │       └── IHolidayService.cs
    ├── Data/
    │   ├── HolidayDbContext.cs
    │   ├── DatabaseSeeder.cs      # Importa feriados.ics na primeira execução
    │   ├── IcsParser.cs
    │   └── feriados.ics
    ├── Helpers/
    │   └── CalcularPascoa.cs      # Páscoa, Carnaval, Corpus Christi e outros
    ├── Models/
    │   └── HolidayModel.cs         # Id, Name, Date, Descricao, Tipo, EFixo
    ├── Enums/
    │   └── HolidayType.cs
    ├── Program.cs
    ├── appsettings.json
    └── HolidayApi.csproj
```

## Banco de dados

SQLite, com Entity Framework Core.

A connection string está em `HolidayApi/appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=FeriadosBH.db"
}
```

## Como rodar

Pré-requisito: [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
cd HolidayApi
dotnet restore
dotnet run
```

Em ambiente de desenvolvimento, a documentação da API fica disponível em:

- Scalar: `/scalar`
- OpenAPI: `/openapi`

## Endpoints

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET | `/api/Holiday?ano=2026` | Lista os feriados do ano informado |
| GET | `/api/Holiday` | Lista os feriados do ano atual |

## Autor

Geraldo Carlos Montes Silva — [github.com/zerotoonecarlos-a11y](https://github.com/zerotoonecarlos-a11y)
