# C# – Schleifen und if (Cheatsheet)

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Kompakter Überblick über Kontrollstrukturen. Beispiele sind direkt kopierbar.

## if / else if / else

```csharp
int x = 10;
if (x > 10)
{
    Console.WriteLine("grösser als 10");
}
else if (x == 10)
{
    Console.WriteLine("genau 10");
}
else
{
    Console.WriteLine("kleiner als 10");
}
```

## switch / pattern matching

```csharp
object obj = 3.14;

switch (obj)
{
    case int i when i > 0:
        Console.WriteLine($"positive int: {i}");
        break;
    case double d:
        Console.WriteLine($"double: {d:F2}");
        break;
    case null:
        Console.WriteLine("null");
        break;
    default:
        Console.WriteLine("etwas anderes");
        break;
}
```

## while / do-while

```csharp
int count = 0;
while (count < 3)
{
    Console.WriteLine(count);
    count++;
}

do
{
    Console.WriteLine(count);
    count--;
} while (count > 0);
```

## for

```csharp
for (int i = 0; i < 5; i++)
{
    Console.Write(i + " ");
}
```

## foreach

```csharp
var numbers = new List<int> { 1, 2, 3 };
foreach (var n in numbers)
{
    Console.WriteLine(n);
}
```

## break / continue / return

```csharp
for (int i = 0; i < 10; i++)
{
    if (i == 3)
    {
        continue;  // überspringen
    }

    if (i == 7)
    {
        break;     // Schleife beenden
    }

    Console.WriteLine(i);
}

int FindIndexOrMinus1(IEnumerable<int> items, int target)
{
    int index = 0;
    foreach (var n in items)
    {
        if (n == target)
        {
            return index;
        }

        index++;
    }
    return -1;
}
```

## Bedingungen: logische Operatoren

```csharp
bool a = true;
bool b = false;

bool und      = a && b; // false
bool oder     = a || b; // true
bool nichtA   = !a;     // false
bool xor      = a ^ b;  // true
```
