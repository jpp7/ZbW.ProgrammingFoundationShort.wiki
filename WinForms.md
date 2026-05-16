# WinForms – Cheatsheet (C#)

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Schnelle Beispiele für Windows Forms mit .NET. Das erste Beispiel ist als vollständiges Minimalprogramm kopierbar. Die
weiteren Snippets gehören in eine `Form`-Klasse oder in eine Methode einer `Form`.

## Projekt erstellen (CLI)

```bash
# .NET 8 Console + WinForms-DLL (Beispiel)
dotnet new winforms -n MyWinApp
cd MyWinApp
dotnet run
```

## Minimalbeispiel Form mit Button

```csharp
using System;
using System.Windows.Forms;

public class MainForm : Form
{
    private Button _button;
    private Label _label;

    public MainForm()
    {
        Text = "Hello WinForms";
        Width = 400;
        Height = 200;

        _button = new Button { Text = "Klick mich", Left = 20, Top = 20, Width = 100 };
        _label  = new Label  { Text = "Bereit", Left = 20, Top = 60, AutoSize = true };

        _button.Click += (s, e) => _label.Text = "Geklickt!";

        Controls.Add(_button);
        Controls.Add(_label);
    }

    [STAThread]
    public static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new MainForm());
    }
}
```

## TextBox + Events

```csharp
var txt = new TextBox { Left = 20, Top = 20, Width = 200 };
var lbl = new Label   { Left = 20, Top = 50, AutoSize = true };

txt.TextChanged += (s, e) => lbl.Text = $"Länge: {txt.Text.Length}";

Controls.Add(txt);
Controls.Add(lbl);
```

## Layout: FlowLayoutPanel

```csharp
var panel = new FlowLayoutPanel
{
    Dock = DockStyle.Fill,
    FlowDirection = FlowDirection.LeftToRight,
    WrapContents = false,
    AutoScroll = true
};

panel.Controls.Add(new Button { Text = "A" });
panel.Controls.Add(new Button { Text = "B" });
Controls.Add(panel);
```

## MessageBox & DialogResult

```csharp
var result = MessageBox.Show("Wirklich löschen?", "Bestätigung", MessageBoxButtons.YesNo, MessageBoxIcon.Question);
if (result == DialogResult.Yes)
{
    // löschen
}
```

## Timer

```csharp
var timer = new System.Windows.Forms.Timer { Interval = 1000 };
timer.Tick += (s, e) => Console.WriteLine("Tick");
timer.Start();
```

Tipps:

- Designer praktisch, aber Code‑Snippets helfen beim Verständnis.
- Verwende ApplicationConfiguration.Initialize() in .NET 6+.
