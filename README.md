# Calculadora de IMC

Aplicação web que calcula o Índice de Massa Corporal (IMC). O back-end é uma API em ASP.NET Core e o front-end é uma página em HTML, CSS e JavaScript, servida pelo próprio projeto.

## Funcionalidades

- Cálculo do IMC a partir da altura (m) e do peso (kg), aceitando vírgula ou ponto decimal
- Classificação do resultado
- Gráfico de velocímetro com o valor do IMC
- Tabela com as faixas de peso de cada classificação para a altura informada, destacando a sua
- Layout responsivo

## Tecnologias

- C# e .NET 9 (ASP.NET Core Web API)
- HTML, CSS e JavaScript
- [Bootstrap 5](https://getbootstrap.com/)
- [Apache ECharts](https://echarts.apache.org/)

## Como executar

Pré-requisitos: [.NET SDK 9](https://dotnet.microsoft.com/download/dotnet/9.0) e conexão com a internet (Bootstrap, ECharts e a fonte são carregados de CDNs).

```bash
git clone https://github.com/ArthurFelis/Calculadora-IMC.git
cd Calculadora-IMC
dotnet run
```

Depois, acesse <http://localhost:5251>.

## API

### `POST /api/imc/calcular`

Corpo da requisição:

```json
{
  "peso": 70,
  "altura": 1.75
}
```

Resposta `200 OK` (tabela abreviada):

```json
{
  "imc": 22.86,
  "classificacao": "Peso normal",
  "tabelaClassificacoes": [
    {
      "classificacao": "Peso normal",
      "pesoMinimo": 56.7,
      "pesoMaximo": 76.5,
      "cor": "#28a745"
    }
  ]
}
```

Se o peso ou a altura forem menores ou iguais a zero, a API retorna `400 Bad Request`.

## Classificação

| IMC | Classificação |
|---|---|
| Menor que 18,5 | Abaixo do peso |
| 18,5 a menos de 25 | Peso normal |
| 25 a menos de 30 | Sobrepeso |
| 30 a menos de 35 | Obesidade Grau I |
| 35 a menos de 40 | Obesidade Grau II |
| 40 ou mais | Obesidade Grau III |

> O IMC é apenas uma referência e não substitui a avaliação de um profissional de saúde.

## Estrutura do projeto

```
├── Controllers/
│   └── ImcController.cs         # Endpoint da API
├── Models/
│   └── ImcModel.cs              # Modelos de requisição e resposta
├── Services/
│   └── ImcCalculatorService.cs  # Cálculo e classificação
├── wwwroot/
│   ├── css/style.css
│   ├── js/script.js
│   └── index.html
└── Program.cs                   # Configuração da aplicação
```
