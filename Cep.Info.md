Retorna se o valor informado é um número de CEP válido.

```csharp
bool CepIsValid()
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
        Console.WriteLine(value.CepIsValid());
    }
}
```

Output:
```bash
true
```