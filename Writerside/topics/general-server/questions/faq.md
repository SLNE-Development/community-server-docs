# Häufige Fragen

<show-structure for="chapter" depth="1"/>

<p id="faq">Wähle eine Frage aus, um die zugehörige Antwort anzuzeigen.</p>

## Einrichtung und Installation {id="setup-installation"}

<deflist collapsible="true" default-state="collapsed">

<def title="Wie verknüpfe ich meinen Twitch-Account mit Discord?" id="link-twitch">

1. Klicke in Discord auf Benutzereinstellungen.
2. Klicke auf den Punkt „Verknüpfungen“.
3. Klicke auf das „Twitch-Symbol“.
4. Logge dich mit deinem Twitch-Account ein und warte, bis diese Meldung erscheint: `Connected your Twitch to Discord`.
   Der Vorgang kann einige Minuten dauern.

Achte bitte darauf, dass deine verknüpften Accounts auch **öffentlich einsehbar** sind!

</def>

<def title="Wie installiere ich das offizielle Server-Modpack?" id="install-official-server-modpack">

<include from="util.md" element-id="mod-pack"/>

1. **Modrinth installieren**
    - Lade die [Modrinth App](https://modrinth.com/app) herunter.
    - Installiere die App.
    - Öffne die Modrinth App.
2. **Melde dich bei Modrinth mit deinem Microsoft-Konto an**
3. **Modpack installieren**
    - Klicke auf die Suchleiste und suche nach `CastCrafter Survival Server`.
    - Klicke auf `Installieren`.
    - Starte das Modpack.

**Wir wünschen dir viel Spaß auf dem Server!**

</def>

<def title="Wie installiere ich den Sprachchat?" id="install-voicechat">

1. **Modrinth installieren**
    - Lade die [Modrinth App](https://modrinth.com/app) herunter.
    - Installiere die App.
    - Öffne die Modrinth App.
2. **Melde dich bei Modrinth mit deinem Microsoft-Konto an**
3. **Modifikation installieren**
    - Öffne die Modrinth App.
    - Erstelle ein neues Profil:
        - Loader-Version: Fabric
        - Minecraft-Version: [%required_game_version%](%required_game_version_link%)
    - Klicke im Profil auf `Inhalte installieren`.
    - Suche im Suchfeld nach `Simple Voice Chat`.
    - Klicke auf `Installieren`.
4. **Starte das Profil**

> Sobald du den Sprachchat auf dem Netzwerk verwendest, bestätigst du, dass du
> die [Regeln für den Sprachchat](rules.md) gelesen und akzeptiert hast.
>
{style="note" title="Regeln für die Verwendung des Sprachchats auf dem Netzwerk"}

**Wir wünschen dir viel Spaß bei der Nutzung!**

</def>

</deflist>

## Support und Fehlerbehebung {id="support-troubleshooting"}

<deflist collapsible="true" default-state="collapsed">

<def title="Wie teile ich meinen Log?" id="how-to-share-log">

Es gibt verschiedene Webseiten, auf denen du Log-Dateien hochladen und anschließend einen Link dazu posten kannst.
**Bitte poste den Log nie als lange Nachricht in einen Chat!**

- [Pastebin](https://pastebin.com)
- [GitHub](https://gist.github.com)
- [Paste](https://paste.ee)
- [mclo.gs](https://mclo.gs)

<p id="find-minecraft-log"><b>Wie finde ich den Log?</b></p>

<tabs>

<tab title="CurseForge" id="minecraft-log-curseforge">

In CurseForge machst du einen Rechtsklick auf das Modpack-Profil, dann auf `Ordner öffnen`. Dort findest du den Ordner
`logs`.
Darin befindet sich eine Datei namens `latest.log`. Diese solltest du auf einer der oben genannten Seiten hochladen.

</tab>

<tab title="Modrinth App" id="minecraft-log-modrinth-app">

In der Modrinth-App wählst du dein Modpack-Profil aus. Klicke nun auf der linken Seite auf `Logs`,
wähle `Latest Log` aus dem Dropdown-Menü und klicke auf `Share`.
Du erhältst nun einen Link, den du posten kannst.

</tab>

<tab title="GD Launcher" id="minecraft-log-gd-launcher">

Im GD Launcher machst du einen Rechtsklick auf das Modpack-Profil, dann auf `Open Folder`. Dort findest du den Ordner
`logs`.
Darin befindet sich eine Datei namens `latest.log`. Diese solltest du auf einer der oben genannten Seiten hochladen.

</tab>

<tab title="MultiMC" id="minecraft-log-multimc">

In MultiMC klickst du auf `Instanz Bearbeiten`, dann auf `Andere Logs`, wählst oben `logs/latest.log` und klickst dann
auf `Hochladen`.
Du erhältst nun einen Link, den du posten kannst. Alternativ kannst du auch direkt im Tab `Minecraft Log` oben rechts
auf `Hochladen` klicken.

</tab>

<tab title="FTB App" id="minecraft-log-ftb-app">

In der FTB App klickst du dein Modpack-Profil an, dort oben rechts auf `Settings`, anschließend unten links auf
`Open Folder`.
Dort findest du den Ordner `logs`. Darin befindet sich eine Datei namens `latest.log`. Diese solltest du auf einer der
oben genannten Seiten hochladen.

</tab>

<tab title="Andere Launcher" id="minecraft-log-other-launcher">

In deinem `.minecraft`-Ordner findest du den Ordner `logs`.
Darin befindet sich eine Datei namens `latest.log`. Diese solltest du auf einer der oben genannten Seiten hochladen.
</tab>

</tabs>

**Wichtig**

- Der Log ist nicht der Crash-Report.
- Wenn du den Log als eine lange Chatnachricht sendest, brauchst du keine Hilfe zu erwarten!
- Ohne Log brauchst du keine Hilfe zu erwarten. Wenn du jedoch Probleme hast, den Log zu finden, wird dir gerne
  geholfen.
- Bitte verändere den Log nicht!

</def>

<def title="Wie teile ich meinen Crash-Report?" id="how-to-share-crash-report">

Es gibt verschiedene Webseiten, auf denen du Crash-Reports hochladen und anschließend einen Link dazu posten kannst.
**Bitte poste den Crash-Report nie als lange Nachricht in einen Chat!**

- [Pastebin](https://pastebin.com)
- [GitHub](https://gist.github.com)
- [Paste](https://paste.ee)
- [mclo.gs](https://mclo.gs)

<p id="find-minecraft-crash-report"><b>Wie finde ich den Crash-Report?</b></p>

<tabs>

<tab title="CurseForge" id="minecraft-crash-curseforge">

In CurseForge machst du einen Rechtsklick auf das Modpack-Profil und klickst auf `Ordner öffnen`.
Dort findest du den Ordner `crash-reports`.
Darin befinden sich mehrere Dateien, z. B. `crash-2026-03-22_16.25.54-client.txt`. Nimm die **neueste** Datei. Du erkennst sie am Datum und an der Uhrzeit im Dateinamen.

</tab>

<tab title="Modrinth App" id="minecraft-crash-modrinth-app">

In der Modrinth-App wählst du dein Modpack-Profil aus. Klicke oben rechts auf die drei Punkte und dann auf `Ordner öffnen`.
Dort findest du den Ordner `crash-reports`.
Darin befinden sich mehrere Dateien, z. B. `crash-2026-03-22_16.25.54-client.txt`. Nimm die **neueste** Datei (am
Datum und an der Uhrzeit im Dateinamen erkennbar) und lade diese auf einer der oben genannten Seiten hoch.

</tab>

<tab title="GD Launcher" id="minecraft-crash-gd-launcher">

Im GD Launcher machst du einen Rechtsklick auf das Modpack-Profil, dann auf `Open Folder`. Dort findest du den Ordner
`crash-reports`.
Darin befinden sich mehrere Dateien, z. B. `crash-2026-03-22_16.25.54-client.txt`. Nimm die **neueste** Datei und lade
diese auf einer der oben genannten Seiten hoch.

</tab>

<tab title="MultiMC" id="minecraft-crash-multimc">

In MultiMC klickst du auf `Instanz Bearbeiten`, dann auf `Andere Logs`, wählst die **neueste** Datei aus dem Ordner
`crash-reports` und klickst dann auf `Hochladen`.
Du erhältst nun einen Link, den du posten kannst.

</tab>

<tab title="FTB App" id="minecraft-crash-ftb-app">

In der FTB App klickst du dein Modpack-Profil an, dort oben rechts auf `Settings`, anschließend unten links auf
`Open Folder`.
Dort findest du den Ordner `crash-reports`. Darin befinden sich mehrere Dateien, z. B.
`crash-2026-03-22_16.25.54-client.txt`. Nimm die **neueste** Datei und lade diese auf einer der oben genannten Seiten
hoch.

</tab>

<tab title="Andere Launcher" id="minecraft-crash-other-launcher">

In deinem Profil-Ordner (z. B. `Fabric 1.21.11`) findest du den Ordner `crash-reports`.
Darin befinden sich mehrere Dateien, z. B. `crash-2026-03-22_16.25.54-client.txt`. Nimm die **neueste** Datei und lade
diese auf einer der oben genannten Seiten hoch.

Der genaue Pfad zum `crash-reports`-Ordner hängt vom verwendeten Launcher ab. Suche innerhalb deines
Modpack-/Instanz-Ordners nach einem Ordner namens `crash-reports`.
</tab>

</tabs>

**Wichtig**

- Der Crash-Report ist nicht der Log.
- Poste den Crash-Report bitte nicht als lange Chatnachricht, sondern teile ihn als Link.
- Ohne Crash-Report kann dir nicht gezielt geholfen werden. Wenn du Probleme hast, den Crash-Report zu finden,
  hilft dir das Team gerne.
- Nimm immer die **neueste** Datei aus dem `crash-reports`-Ordner.
- Bitte verändere den Crash-Report nicht!

</def>

<def title="Was tue ich, wenn ein Spieler mich betrügt oder beklaut?" id="player-scam">

Erstelle dafür ein Ticket auf unserer Support-Seite. Alles Weitere erfährst du unter
[Support und Erstattungen](support.md "%click-more-info%").

</def>

<def title="Wie gehe ich vor, wenn ich einen Bug entdecke?" id="bugreport">

Öffne hierzu ein [Bugreport-Ticket](support.md#bugreport-ticket "%click-more-info%").

> Ein absichtliches Ausnutzen eines dir bekannten Bugs oder Missbrauch wird als Exploit angesehen und wird mit einem
> Ausschluss vom Server bestraft!
> {style="warning"}

</def>

<def title="Was kann ich tun, wenn ich zu Unrecht gebannt wurde?" id="false-ban">

Wenn du denkst, dir ist mit einem Ausschluss vom Server Unrecht getan, erstelle
einen [Entbannungsantrag](support.md#unban-ticket)!

</def>

</deflist>

## Spielmechaniken {id="game-mechanics"}

<deflist collapsible="true" default-state="collapsed">

<def title="Wieso gibt es keine Villager?" id="why-no-villager">

Siehe [Besonderheiten](specials.md#no-villagers "Klicke hier für mehr Informationen").

</def>

<def title="Wieso sind Elytren im End deaktiviert?" id="why-no-elytra-in-end">

Diese Änderung ist für uns in mehrerlei Hinsicht sinnvoll.
Es gestaltet das „Ende des Spiels“ anspruchsvoller, erhält
den Wert von Elytren und anderen Items aus dem End, die vorher einfach verschenkt wurden, und es verbessert die
Performance und spart uns einiges an Festplattenspeicher.

Das End ist die einzige Dimension, die nicht vorher generiert wird, und es generiert somit bei einem Überflug
massenhaft neue Chunks.

</def>

<def title="Wieso gibt es keine Teleportation?" id="why-no-teleportation">

Auf dem Survival-Server funktioniert die Fortbewegung noch altmodisch wie in Vanilla-Minecraft. Es gibt keine
Möglichkeit der Teleportation. Längere Strecken legst du z. B. über die von der Community erbauten
Nether-Highways zurück.

Mit `/hub` kannst du den Survival-Server jederzeit verlassen und in die
[Lobby](how-to-join.md "%click-more-info%") wechseln. Das ist jedoch keine Abkürzung: Wenn du wieder auf den
Survival-Server gehst, landest du genau dort, wo du ihn verlassen hast.

</def>

<def title="Ist der Seed des Servers öffentlich?" id="server-seed">

Nein, der Seed ist nicht öffentlich.

</def>

</deflist>

## Events und Ränge {id="events-ranks"}

<deflist collapsible="true" default-state="collapsed">

<def title="Wann findet wieder ein Event statt?" id="next-event">

Auf dem Survival-Server finden regelmäßige [Mining-Events](survival-events.md#mining-event)
und [Angel-Events](survival-events.md#fishing-event) statt.

Wenn ein größeres Event stattfindet, wirst du im [Discord](%dc_link%)
unter [%com_updates_channel_display%](%com_updates_channel%) darüber informiert.

</def>

<def title="Hast du als Veteran Vorteile?" id="veteran-info">

Als Dankeschön für die vielen Stunden Spielzeit erhalten Veteranen einen bevorzugten Platz in der
Warteschlange und haben somit die Möglichkeit, schneller auf den Server zu gelangen, wenn ein Platz
frei wird.

Den Rang hast du erhalten, wenn du auf dem letzten Server mindestens $550$ Spielstunden hattest.

</def>

</deflist>

## Bauen und Gestaltung {id="building-design"}

<deflist collapsible="true" default-state="collapsed">

<def title="Kann ich Lichtblöcke und unsichtbare Rahmen bekommen?" id="lightblocks-and-invisible-itemframes">

Für alle Baubegeisterten bieten wir die Möglichkeit, Lichtblöcke und unsichtbare Rahmen auch im Survival zu
erhalten und auch zu verwenden.
Wie du die Gegenstände bekommst, erfährst
du [hier](light-blocks-and-invisible-item-frames-and-globe-banner-pattern.md "%click-more-info%").

</def>

<def title="Kann ich Rüstungsständer anpassen?" id="modify-armorstands">

[Rüstungsständer können mithilfe eines Feuersteins angepasst werden](armorstand.md "%click-more-info%").
Damit kannst du den Rüstungsständern zum Beispiel Arme geben und alle Körperteile separat rotieren. Durch diese
Funktionen sind deiner Kreativität beim Bauen keine Grenzen mehr gesetzt.

</def>

</deflist>
