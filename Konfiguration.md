Nachdem der _extensions_ Ordner im _wp-content_ Verzeichnis der WordPress Installation liegt kann die Konfiguration des Newsletter Plug-Ins beginnen. An dieser Stelle wird vorausgesetzt, dass Sie das Newsletter Plug-In bereits in dessen Grundeinstellungen konfiguriert haben. Gemeint ist damit, dass Sie die Absender E-Mail-Adresse hinterlegt und/oder die SMTP Einstellungen getätigt haben. Im Weiteren wird hier nur die Abstimmung mit der Vorlage erläutert.

## Listen erstellen
### Anmeldeformular Felder

![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/Newsletter-CreateLists.png)

Bleiben Sie im Reiter _Main profile fields_ und definieren Sie **Email**
> Field label (Feldwert)
```
E-Mail
```
> Error message (Fehlermeldung)
```
Bitte gib deine E-Mail-Adresse ein.
```

Definieren Sie **Name or first name**
> Field label (Feldwert)
```
Vorname
```
> When to show (Wann sichtbar)
```
Even in subscription forms (also auch im Widget)
```
> Rules (gemeint ist ob der Wert optional ist oder nicht. Die Abonnenten sollen aber mit Vornamen in der E-Mail angesprochen werden, deshalb wird dieser Wert benötigt)
```
Required (Benötigt)
```
> Error message (Fehlermeldung)
```
Bitte gib deinen Vornamen ein.
```

![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/Newsletter-CreateLists-Fields1.png)

Die Werte bei **Sex/Gender** werden in dieser Konfiguration nicht benötigt. Es ist aber auch möglich das Geschlecht zu erheben.

Definieren Sie **Button labels**
> Subscribe button
```
Jetzt anmelden
```
> Save button
```
Speichern
```

Definieren Sie **Privacy check box**
> Enabled?
```
Yes (Ja, dies ist in Deutschland Pflicht)
```
> Label
```
Deine Daten werden von BÜNDNIS 90/DIE GRÜNEN Musterverband und nur für den Newsletterversand verarbeitet. Sie werden nicht an Dritte weitergegeben. Lies bitte mehr in unseren Datenschutzverpflichtungen.
```
> Privacy URL. Link zur Datenschutzerklärung / Impressum.
```
Beispiel:
http://gruene-bad-salzuflen.de/service/impressum/
```
> Error message
```
Bitte akzeptiere den Datenschutzhinweis.
```

Klicken Sie am Ende der Seite auf Speichern.

![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/Newsletter-CreateLists-Fields2.png)

## Einstellungen
### Generelle Einstellungen
Begeben Sie sich in den Reiter _Erweiterte Einstellungen_.

Aktivieren Sie **Enable access to blog editors?** um Redakteuren zu erlauben Newsletter zu schreiben.

Unter Custom CSS müssen Sie gegebenenfalls das CSS für Ihre Homepage anpassen.
```
.tnp-subscription label {
    display: inline;
}

.tnp-widget label {
    display: inline;
}

.tnp-widget input[type=text], .tnp-widget input[type=email] {
    padding: 10px 0px;
}

/* ALTE VERSION */
.newsletter table {
    border-collapse: separate;
    border-spacing: 0 5px;
}

.newsletter .newsletter-email {
    width: 100%;
}

.newsletter .newsletter-firstname {
    width: 100%;
}
```

Klicken Sie am Ende der Seite auf Speichern.

![](https://raw.githubusercontent.com/wiki/GREENS-BadSalzuflen/GREENS-NewsletterTheme/img/Newsletter-Settings.png)

### Unternehmensinformation
Bleiben Sie zunächst im Reiter _Generelle Einstellungen_ und definieren Sie den **Titel**
> Ersetzten Sie Musterverband durch Ihren Orts- oder Kreisverband mit Namen
```
Newsletter BÜNDNIS 90/DIE GRÜNEN Musterverband
```

Definieren Sie den **Blog or company name**
> Ersetzten Sie Musterverband durch Ihren Orts- oder Kreisverband mit Namen
```
BÜNDNIS 90/DIE GRÜNEN Musterverband
```

Definieren Sie die **Adresse**
> Ersetzen Sie die Platzhalter mit Ihren Angaben.
> Achten Sie auf das Komma, dies wird benötigt um im Layout einen Zeilenumbruch zu erzeugen
```
Straße Hausnummer, PLZ Stadt
```

Begeben Sie sich in den Reiter _Sozial_.

Wenn vorhanden, geben Sie unter Facebook und Twitter Ihre Links/URLs an.
Andere Dienste werden zurzeit nicht unterstützt.

Klicken Sie am Ende der Seite auf Speichern.

## Listen erstellen
### Anmeldung
Begeben Sie sich in den Reiter _Subscription_ (Abonnement).

Ändern Sie den Text zu **Error page content**
> Dieser Text ist nur eine Vorlage
```
<p>Es tut uns leid, dieses Abonnement kann leider nicht abgeschlossen werden. Diese E-Mail-Adresse ist gesperrt oder bereits abonniert. Sie sollten sich mit dem Webseitenbetreiber in Verbindung setzen, um diese E-Mail-Adresse zu entsperren. Vielen Dank!</p>
```

Wechseln Sie zu dem Reiter _Confirmation_ (Bestätigung).

Ändern Sie den Text zu **Confirmation required message**
> Dieser Text ist nur eine Vorlage
```
<p>Du hast dich erfolgreich für den Newsletter angemeldet. Du wirst in wenigen Minuten eine Bestätigungs-E-Mail erhalten. Bitte folge dem Link in der E-Mail, um das Abonnement zu bestätigen. Falls die E-Mail nicht im Briefkasten erscheint, prüfe den Spam-Ordner.</p>
```

Ändern Sie den Text zu **Confirmation email**
> Titel
```
Bitte bestätige das Abonnement - {blog_title} Newsletter
```
> Nachricht
> ```
> <p>Es wurde eine Newsletter-Abo-Anfrage für diese E-Mail-Adresse empfangen.
> <a href="{subscription_confirm_url}"><strong>Bitte bestätige das Abo, indem du hier klickst</strong></a>.
> Wenn du nicht auf den Link klicken kannst, verwenden bitte den folgenden Link:</p>
> 
> <p>{subscription_confirm_url}</p>
> 
> <p>Wenn diese Anfrage nicht von dir kam, dann ignoriere diese Nachricht.</p>
> ```

Begeben Sie sich in den Reiter _Welcome_ (Willkommen).

Ändern Sie den Text zu **Welcome message**
> Dieser Text ist nur eine Vorlage
```
<p>Dein Abonnement wurde bestätigt!</p>
```

Ändern Sie den Text zu **Welcome email**
> Titel
```
Willkommen an Bord, {name}
```
> Nachricht
> ```
> <p>Diese Nachricht bestätigt dein Abonnement für den {blog_title} Newsletter.</p>
> 
> <p>Um dein Abonnement zu anpassen, <a href='{profile_url}'>klicke hier</a>.</p>
> ```

Wechseln Sie zu dem Reiter _Profile_ (Profil).
Ändern Sie den Text zu **Welcome email**
> Dieser Text ist nur eine Vorlage
> ```
> <p>Ändere deine Abonnement-Einstellungen, um das zu erhalten, was dich am meisten interessiert.</p>
>     <p>Wenn du deine E-Mail-Adresse änderst, wird dir eine Bestätigungs-E-Mail gesendet, um die neue Adresse zu aktivieren.</p>
> </p>
> {profile_form}
> <p>Um dein Abonnement zu kündigen, <a href='{unsubscription_confirm_url}'>klicke hier</a>.</p>
> ```

Ändern Sie den Text zu **Other messages: email changed notice**
> Dieser Text ist nur eine Vorlage
```
Deine E-Mail-Adresse wurde geändert, eine Aktivierungs-E-Mail wurde gesendet. Bitte folge den Anweisungen, um die neue Adresse zu aktivieren.
```

Ändern Sie den Text zu **Other messages: generic error**
> Dieser Text ist nur eine Vorlage
```
Deine E-Mail-Adresse ist nicht gültig oder bereits von einem anderen Abonnenten verwendet oder ein anderer generischer Fehler wurde gefunden. Überprüfen deine Daten oder kontaktiere den Betreiber der Website.
```

Klicken Sie am Ende der Seite auf Speichern.

### Abmeldung
Ändern Sie den Text zu **Abmelde Nachricht**
> Dieser Text ist nur eine Vorlage
```
<p>Bitte bestätige, dass du dich vom Newsletter abmelden möchtest, indem du <a href='{unsubscription_confirm_url}'>hier klickst</a>.</p>
```

Ändern Sie den Text zu **Goodbye-Nachricht**
> Dieser Text ist nur eine Vorlage
```
<p>Dein Newsletter-Abo wurde gekündigt.</p>
```

Ändern Sie den Text zu **Goodbye-E-Mail**
> Titel
```
Auf Wiedersehen!
```
> Nachricht
> ```
> <p>Diese Nachricht bestätigt, dass du dich vom {blog_title} Newsletter abgemeldet hast.</p>
> 
> <p>Du kannst dich jederzeit wieder anmelden.</p>
> ```

Ändern Sie den Text zu **Unsubscription error**
> Dieser Text ist nur eine Vorlage
```
<p>Der/die Abonnent*in wurde nicht gefunden, er/sie wurde wahrscheinlich schon entfernt. Es sind keine weiteren Maßnahmen erforderlich. Vielen Dank.</p>
```

Klicken Sie am Ende der Seite auf Speichern.

### Nachrichten Vorlage
Aktivieren Sie **Enabled?** um eine angepasste Vorlage zu verwenden.

Die Standardvorlage finden Sie [hier](https://github.com/GREENS-BadSalzuflen/GREENS-NewsletterTheme/blob/master/simple.html), sowie eine bereits [angepasste Variante](https://github.com/GREENS-BadSalzuflen/GREENS-NewsletterTheme/blob/master/simple-BS.html).

Bearbeiten Sie die Vorlage und kopieren Sie diese entsprechend in das Feld **Email template**.

Klicken Sie am Ende der Seite auf Speichern.