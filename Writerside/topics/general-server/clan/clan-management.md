# Clan-Verwaltung

## Mitgliederverwaltung {id="member-management"}

> Das Hinzufügen oder Entfernen von Mitgliedern kann ausschließlich von Offizieren, Anführern oder
> dem Clan-Besitzer vorgenommen werden!
>
{style="note"}

{type="medium"}
Mitglieder einladen {id="invite-member"}
: Mitglieder können mit dem Befehl `/clan invite <player>` in den Clan eingeladen werden.

Einladung annehmen oder ablehnen {id="accept-deny-invite"}
: Eine Einladung nimmst du mit `/clan accept <Clan>` an und lehnst sie mit `/clan deny <Clan>` ab.

Einladungen blockieren {id="block-invites"}
: Mit dem Befehl `/settings` öffnest du das Einstellungsmenü, in dem du unter dem Punkt „Clan“ einstellen kannst, ob du Clan-Einladungen erhalten möchtest oder nicht.

Mitglieder entfernen {id="remove-member"}
: Mitglieder können mit dem Befehl `/clan kick <player>` aus dem Clan entfernt werden.

## Rollenverteilung {id="role-distribution"}

Clan-Mitgliedern können unterschiedliche Rollen zugewiesen werden. So können sie beispielsweise zum
Offizier oder Anführer befördert werden. Eine Übersicht der Rechte findest du in der folgenden
Tabelle:

<table style="both">
<tr><td width="256">Funktion</td><td>Offizier</td><td>Anführer</td><td>Besitzer</td></tr>
<tr><td>Spieler einladen</td><td>✅</td><td>✅</td><td>✅</td></tr>
<tr><td>Mitglieder entfernen</td><td>✅</td><td>✅</td><td>✅</td></tr>
<tr><td>Mitglieder befördern</td><td>❌</td><td>✅</td><td>✅</td></tr>
<tr><td>Mitglieder herabstufen</td><td>❌</td><td>✅</td><td>✅</td></tr>
<tr><td>Clan auflösen</td><td>❌</td><td>❌</td><td>✅</td></tr>
</table>

{type="medium"}
Beförderung eines Mitglieds {id="promote-member"}
: Mitglieder können mit dem Befehl `/clan promote <player>` auf die nächsthöhere Rolle befördert
werden.

Herabstufung eines Mitglieds {id="demote-member"}
: Mitglieder können mit dem Befehl `/clan demote <player>` auf die nächstniedrigere Rolle
herabgestuft werden.

## Clanauflösung {id="clan-dissolution"}

Mit dem Befehl `/clan delete` kann der Clan-Besitzer seinen Clan auflösen.

> Nach Eingabe des Befehls muss die Auflösung im Chat manuell bestätigt werden.
> Sobald die Bestätigung erfolgt, wird der Clan **unwiderruflich** gelöscht und alle Mitglieder
> entfernt.
>
{style="warning" title="Achtung"}

> Ein Clan mit mehr als 50 Mitgliedern kann nicht aufgelöst werden.
>
{style="note"}
