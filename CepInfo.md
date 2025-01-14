Retorna os dados de endereço de um número de CEP válido.

```csharp
Endereco CepInfo()
```
A classe Endereco devolvida pelo método tem os atributos:
``` csharp
string Cep
string Logradouro
string Complemento
string Bairro
string Localidade
string Uf
string Ibge
string Gia
string Ddd
string Siafi
``` 

## Extends
string.

## Exemplos de Utilização

```csharp
using W4G.Extensions.Locations;
class Program
{
    static void Main()
    {
        string cep = "01.001-001";
        var dados = value.CepInfo()
        Console.WriteLine($"Logradouro: {info.Logradouro}");
        Console.WriteLine($"Bairro: {info.Bairro}");
        Console.WriteLine($"Cidade: {info.Localidade}");
        Console.WriteLine($"Estado: {info.UF}");
        Console.WriteLine($"Região: {info.Regiao}");
        Console.WriteLine($"Código IBGE: {info.Ibge}");
        Console.WriteLine($"Código GIA: {info.Gia}");
        Console.WriteLine($"Código DDD: {info.Ddd}");
        Console.WriteLine($"Código SIAFI: {info.Siafi}");
    }
}
```

Output:
```bash
Logradouro: Praça da Sé
Bairro: Sé
Cidade: São Paulo
Estado: SP
Região: Sudeste
Código IBGE: 3550308
Código GIA: 1004
Código DDD: 11
Código SIAFI: 7107
```