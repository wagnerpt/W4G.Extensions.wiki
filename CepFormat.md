Formata um número de CEP válido com a máscara 00000-000.

```csharp
string CepFormat()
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
        var value = "01001001";
        Console.WriteLine(value.CepFormat());
    }
}
```

Output:
```bash
01001-001
```