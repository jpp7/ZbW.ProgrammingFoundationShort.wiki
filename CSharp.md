# Cheatsheet: C# Basics

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Kurzer Überblick über häufige Grundbausteine. Alle Snippets sind direkt kopierbar. Für List usw. wird der Namespace
System.Collections.Generic benötigt.

```csharp
using System;
using System.Collections.Generic;
```

**Variablen**

```csharp
int count = 0;
string name = "Ada";
bool ok = true;
```

**if / else**

```csharp
if (count > 0)
{
    // ...
}
else
{
    // ...
}
```

**Schleifen**

```csharp
for (int i = 0; i < 10; i++)
{
}

while (count > 0)
{
    count--;
}

foreach (var x in new[] { 1, 2, 3 })
{
}
```

**Methoden**

```csharp
int Add(int a, int b)
{
    return a + b;
}
```

**Listen**

```csharp
var list = new List<string>();
list.Add("A");
```

**Dictionary**

```csharp
var dict = new Dictionary<string, int>();
dict["Ada"] = 36;
int age = dict["Ada"];
```

**Klasse**

```csharp
public class Person
{
    public string Name { get; set; }
}
```
