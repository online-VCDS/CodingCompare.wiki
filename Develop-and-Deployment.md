Coding Compare lässt sich mit kostenlosen Tools auf dem eigenen Rechner bauen.
Momentan ist es leider nur möglich Coding Compare aus Visual Studio 2022 heraus zu bauen. 
In den kommenden Monaten soll allerdings die Möglichkeit hinzugefügt werde, das Projekt auch aus der Kommandozeile heraus zu builden, oder gar in Docker laufen zu lassen.

## Bauen in Visual Studio 2022
### Vorbereitung
Zur Entwicklung des Projektes müssen zwei Tools installiert sein
1. [.NET Reference Assemblies 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48)
2. [Visual Studio 2022 Community](https://visualstudio.microsoft.com/de/downloads/)

Um den Buildprozess in Visual Studio anzustoßen muss das Projekt auf die eigene Festplatte gecloned werden - oder als `.zip` heruntergeladen werden und das `.sln`-File aus dem Top-Level-Directory in Visual Studio geöffnet werden.
Mit dem Build-Button aus Visual Studio könnt ihr dann eure eigene Version bauen!