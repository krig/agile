# Övningar

## Lektion 9

---

Dagens första övning består i att gemensamt utforska
github och hur man kan använda git från VS Code.

Not: Det finns ett program som heter Github Desktop
som man kan ladda ner från Github, med det tillför
inte så mycket som VS Code eller github.com inte
redan har.

- Ladda ner och installera git

VS Code kommer tala om för er hur ni installerar git
om ni öppnar Source Control-fliken. Annars kan ni
gå till [git-scm.com](https://git-scm.com) och ladda
ner det där.

- Klona ett projekt från github

Taipy är ett verktyg för datavisualisering. Vi ska
inte lära oss använda Taipy idag. Däremot kan vi
klona projektet från Github och titta på källkoden
för att få lite insyn i hur det fungerar!

Projektet finns på denna URL: https://github.com/Avaiga/taipy

Är man inloggad på Github i VS Code kan man söka på
taipy i "Clone a repository..."-vyn och hitta det där.

- Se projektets historik

Man kan bläddra i ett projekts historik och se alla
ändringar som gjorts VS Code Source Control-vy.

- Titta på testerna

Taipy använder pytest, och testerna finns i katalogen
/tests. Titta till exempel på följande tester:

    tests/core/repository/test_json_encoder_decoder.py

- Continuous Integration

På projektets Github-sida finns en flik som heter Actions.

Det är här man kan se de automatiska test-körningarna och
byggen som görs när ändringar sker i projektet.

---

Nästa steg är att skapa ett eget projekt och knuffa upp
det på Github!

uv hjälper till med kommandot `uv init`.

- Skapa ett nytt projekt (kalla det t.ex. hello-world):

    uv init hello-world

- I Visual Studio Code, gå till Source Control-fliken och
  välj Open Folder. Välj mappen "hello-world" som uv precis
  skapat åt dig.

- Välj Source Control-fliken igen.

  Här kan du se de ändringar som gjorts (alla filer som uv
  skapade). Skriv ett kort meddelande i Message-rutan och
  tryck Commit.

  Meddelandet sammanfattar ändringarna som gjorts. I det
  här fallet räcker det med att skriva "Project created".

- Visual Studio Code frågar om du vill committa alla
  ändringar. Svara ja.

- Knappen "Commit" kommer bytas ut till "Publish Branch".

  Genom att trycka på den knappen kan vi publicera vårt
  projekt på Github. Här kan man välja om man vill göra
  projektet publikt (vem som helst kan se det på
  github.com) eller privat (bara de som är inbjudna kan
  se det).

  Publicera projektet. VS Code kommer visa två rutor:

  - Öppna projektet på Github i webbläsaren.
  - Hämta nya ändringar från Github automatiskt?

- Öppna projektet i webbläsaren och se att allt
  fungerade.
