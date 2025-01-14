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
        var value = "01.001-001";
        var dados = value.CepInfo()
        Console.WriteLine(dados.Logradouro);
    }
}
```

Output:
```bash
Praça da Sé
```