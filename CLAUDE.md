# Apex — zasady pracy

WPF / .NET 8 (C#). Desktopowa tablica notatek Markdown (`.md` + plik `.apex` z układem w JSON).
Prace są zwykle drobnymi poprawkami: rób dokładnie to, o co proszono, bez refaktorów przy okazji.

## Oszczędzaj tokeny
- Nie czytaj całych dużych plików. Najpierw `Grep` (z `-n`), potem `Read` z `offset`/`limit` na ten fragment.
  Duże pliki: `Views/BoardView.xaml.cs` (~3200 linii), `Services/ExportService.cs` (~900), `Views/NoteViewer.xaml.cs`, `Services/MarkdownRenderer.cs`.
- Pomijaj `bin/`, `obj/`, `publish/`, `.vs/`, `ProjectSample*`, `project_tree.txt`, `compass_skeleton.txt`.
- Bez eksploracji „na wszelki wypadek” i bez podsumowań tego, co już wiadomo. Odpowiedzi krótkie, po polsku.

## Mapa kodu
- `Models/` — `ApexProject` (plik `.apex`), `NoteCard`, `ImageCard`, `TitleCard`, `Relation`, `Category`.
- `Services/FileService.cs` — wczytywanie/zapis projektu, ścieżki, `ResolveImagePath` (szukanie obrazków: folder notatki → foldery wyżej → `.images/`).
- `Services/MarkdownRenderer.cs` — Markdown → FlowDocument (podgląd notatki).
- `Services/ExportService.cs` — eksport do jednego pliku HTML; cały JS/CSS strony jest w surowym stringu `$$"""` (interpolacja `{{x}}`, pojedyncze `{}` są dosłowne).
- `Views/BoardView.xaml.cs` — tablica: karty, relacje, menu kontekstowe, `FocusCard`, `FitAllCards`, `GoToStartView`.
- `MainWindow.xaml.cs` — spina widoki, obsługa `[[linków]]`.

## Build
`dotnet build` (Debug). Na komputerze bez .NET SDK nie da się zbudować — wtedy powiedz to wprost, nie zgaduj.

## Dane użytkownika
Projekt roadmapy modów leży w `ROAD MAP/` (osobne repo, ma własne `AGENTS.md`). Nie edytuj go z tego repo, chyba że użytkownik poprosi.
