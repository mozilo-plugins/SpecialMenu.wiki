# SpecialMenu
Menü-Zusatzfunktionen für moziloCMS

## Funktionalität
Das SpecialMenu Plugin bietet einige zusätzliche Funktionalitäten für ein Menü an, wie Auflistung aller Kategorien, Auflistung der Inhaltsseiten einer Kategorie oder Kategoriebedingte Inhaltsausgabe.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das SpecialMenu Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[SpecialMenu-master.zip](https://github.com/devmount-mozilo/SpecialMenu/archive/master.zip) [~25 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte SpecialMenu Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner SpecialMenu in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte SpecialMenu Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {SpecialMenu|main}

Fügt eine Liste aller Kategorien ein.

```
{SpecialMenu|if|<category>|<content>}
```

Fügt Inhalt abhängig von einer Kategorie ein.

1. Parameter `<category>`:
Kategorie, die aktiv sein muss
2. Parameter `<content>`:
Inhalt, welcher eingefügt wird, wenn die `<category>` aktiv ist

```
{SpecialMenu|ifnot|<category>|<content>}
```

Fügt Inhalt abhängig von einer Kategorie ein.

1. Parameter `<category>`:
Kategorie, die inaktiv sein muss
2. Parameter `<content>`:
Inhalt, welcher eingefügt wird, wenn die `<category>` nicht aktiv ist

```
{SpecialMenu|pages|<category>}
```

Fügt eine Liste der Seiten einer Kategorie ein.

1. Parameter `<category>`:
Die Kategorie, deren Seiten aufgelistet werden sollen.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Anzeigeoptionen
- _Die erste Kategorie verbergen_: Gibt in der Kategorieliste die erste Kategorie nicht mit aus.
- _Inhaltsseiten anzeigen, die den gleichen Namen haben wie ihre Kategorie_: Beachtet zur Kategorie gleichnamige Seiten.
- _versteckte Inhaltsseiten anzeigen_: Beachtet versteckte Inhaltsseiten.
- _Entwürfe anzeigen_: Beachtet Inhaltsseiten mit dem Status Entwurf.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>