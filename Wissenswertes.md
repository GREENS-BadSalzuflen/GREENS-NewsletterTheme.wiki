Es gibt einige Besonderheiten die beachtet werden sollten.

## Links im Footer (Fußzeile)
In der Fußzeile sind zwei Links: Termine und Impressum.
Leider war es nicht möglich ohne Modifikation des Newsletter Plugins diese Einstellung in die GUI zu integrieren.
Daher müssen Sie diese Links, falls sie abweichen anpassen.

Standardwerte:
```
Termine: http://example.com/termine/
Impressum: http://example.com/service/impressum/
```

Diese Werte können Sie in der [footer.php](https://github.com/GREENS-BadSalzuflen/GREENS-NewsletterTheme/blob/master/extensions/newsletter/emails/themes/b90-green-2015/footer.php#L196) anpassen.

## Autor Profilbild
Wenn verfügbar wird das Profilbild von Gravatar.com für deinen Benutzer verwendet. Falls dies nicht gewünscht oder zu umständlich ist wird, sofern kein Bild auf Gravatar.com gefunden wurde ein Standardverzeichnis ausgewählt. In diesem Standardverzeichnis müssen Sie die Bilder in einer wohldefinierten Namensgebung ablegen.

**Pfad**
```
<root>/newsletter/img/
```
Wobei `<root>` das Verzeichnis ist, in welchem es auch den _wp-content_ Ordner gibt.

**Dateiname**
```
<WordPress Benutzername>-80x80.jpg

Beispiel:
sklatte-80x80.jpg
```

Den Benutzernamen können Sie hier einsehen:
![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/UserProfile1.png)

## Autor Bio
Das Theme verwendet automatisch Ihre biographischen Angaben. Diese können Sie hier ändern oder aber auch im Newsletter temporär deaktivieren:
![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/UserProfile2.png)