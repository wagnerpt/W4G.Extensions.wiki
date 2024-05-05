Devolve o objeto serializado em uma string no formato JSON.

```csharp
string ToJson()
string ToJson(Formatting formatting)
string ToJson(params JsonConverter[] converters)
string ToJson(Formatting formatting, params JsonConverter[] converters)
string ToJson(JsonSerializerSettings settings)
string ToJson(Type? type, JsonSerializerSettings? settings)
string ToJson(Formatting formatting, JsonSerializerSettings settings)
string ToJson(Type? type, Formatting formatting, JsonSerializerSettings? settings)
```

## Extends
Todos objetos.

## Exemplos de Utilização

```csharp
using W4G.Extensions;
class Program
{
    static void Main()
    {
        var value = new { nome = "João", sobrenome = "Silva", endereco= new { rua = "Rua Um", numero = "2", cep = "00001-001" };
        Console.WriteLine(value.ToJson());
    }
}
```

Output:
```json
{"nome":"João","sobrenome":"Silva","endereco":{"rua":"Rua Um","numero":"2","cep":"00001-001"}}
```