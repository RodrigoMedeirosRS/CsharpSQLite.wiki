# Godot Engine + SQLite

This library is done entirely in C#, so you will need the Mono Version of Godot Engine. They can be found here: https://godotengine.org/download/

The library is compatible with this targets platforms export:
* Linux
* Windows
* Android

I don't have Mac, so i can't teste it into this platform. Sorry.

## Including into Your Project

1. Copy the entire folder System.Data.SQLite into you game project root folder
2. Open your game solution into Monodevelop or similar, and add the System.Data.SQLite.csproj to it
3. Go to your game project references and add a reference to System.Data.SQLite.csproj
4. Add a "using SQLite" to you CS file and be happy.

## Example:
Here is a script sample:

```c#
using System;
using System.Data;
using System.Data.SQLite.Tools;
using Godot;

namespace GodotSQLiteSharp
{
    public class Control : Node
    {
        private SQLiteConnection db;

        public partial class Stock
        {
            [PrimaryKey, AutoIncrement]
            public int Id { get; set; }
            public string Symbol { get; set; }
        }

        public override void _Ready()
        {
            try
            {
                db = new SQLiteConnection(ProjectSettings.GlobalizePath("user://teste.db"));
                db.CreateTable<Stock>();

                AddStock("TesteA");
                AddStock("TesteB");
                AddStock("TesteC");
            }
            catch (Exception ex)
            {
                GD.Print(ex.Message);
            }
        }

        public void AddStock(string symbol)
        {
            try
            {
                var stock = new Stock()
                {
                    Symbol = symbol
                };
                db.Insert(stock);
                GD.Print(stock.Symbol + " == " + stock.Id);
            }
            catch (Exception ex)
            {
                GD.Print(ex.Message);
            }
        }
    }
}
```