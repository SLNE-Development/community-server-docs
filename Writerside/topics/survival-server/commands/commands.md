# Befehle

Folgende Befehle kannst du auf dem Server verwenden:
{id="commands"}

## Chat und Textnachrichten {id="survival-server-chat-commands"}

{type="medium"}
`/msg <player> <message>` {id="msg"}
:   Schickt eine Privatnachricht an den angegebenen Spieler.

    Die Privatnachrichten können über das Einstellungsmenü in der [Lobby](how-to-join.md "%click-more-info%") deaktiviert werden.

`/ignore add <player>` {id="ignore"}
:   Blockiert den angegebenen Spieler im Chat.

    Mit `/ignore remove <player>` gibst du den Spieler wieder frei. Mit `/ignore list` siehst du alle Spieler, die du blockiert hast.

## Informationen {id="survival-server-information-commands"}

{type="medium"}
`/playtime` {id="playtime"}
:   Zeigt die aktuelle <tooltip term="Spielstunde">Spielzeit</tooltip> auf dem Server an.

`/balance <currency>` {id="balance"}
:   Zeigt den aktuellen Kontostand der angegebenen Währung an.

## Köpfe {id="survival-server-head-commands"}

{type="medium"}
`/phead <player>` {id="phead"}
:   Gibt dir den Kopf des angegebenen Spielers.

`/heads` {id="heads"}
:   Öffnet ein Menü, aus dem du Köpfe bekommen kannst. Siehe auch [Köpfe](armorstand.md).

## Grundstücke {id="survival-server-plot-commands"}

<deflist type="medium">
    <def title="/pwho" id="pwho">
        <title><code>/pwho</code></title>
        <p>Zeigt an, auf welchem Grundstück du dich gerade befindest.</p>
    </def>
    <def title="/unstuck" id="unstuck">
        <title><code>/unstuck</code></title>
        <p>Befreit dich, falls du auf einem fremden Grundstück feststeckst.</p>
        <warning>
            Dieser Befehl ist dafür gedacht, dich aus einem fremden Grundstück zu befreien,
            wenn du feststecken solltest. Jeglicher Missbrauch dieses Befehls wird Folgen haben und
            kann zum <format style="bold">Ausschluss vom Server</format> führen.
        </warning>
    </def>
    <def title="/protect" id="protect">
        <title><code>/protect</code></title>
        <p>
            Öffnet ein Menü, um Grundstücke zu erstellen, den Visualisierungsmodus zu aktivieren oder um dir
            eine Liste aller Grundstücke anzuzeigen, die in deinem Besitz sind.
        </p>
    </def>
</deflist>

## ChestProtect {id="survival-server-chestprotect-commands"}

{type="medium"}
`/chestprotect` {id="chestprotect"}
:   Öffnet das Hauptmenü von ChestProtect.

`/lock` {id="lock"}
:   Sperrt eine Kiste nach anschließendem Anklicken.

`/unlock` {id="unlock"}
:   Entsperrt eine Kiste nach anschließendem Anklicken.

`/trust <player>` {id="trust"}
:   Fügt den angegebenen Spieler zu deiner Sicherung hinzu, nachdem du die Kiste angeklickt hast.

`/untrust <player>` {id="untrust"}
:   Entfernt den angegebenen Spieler aus der Sicherung, nachdem du die Kiste angeklickt hast.

## Positionen {id="survival-server-position-commands"}

{type="medium"}
`/lay` {id="lay"}
:   Mit diesem Befehl kannst du dich auf den Boden legen.

`/crawl` {id="crawl"}
:   Mit diesem Befehl kannst du auf dem Boden krabbeln.

`/bellyflop` {id="bellyflop"}
:   Mit diesem Befehl kannst du dich auf den Boden legen.

`/sit` {id="sit"}
:   Mit diesem Befehl kannst du dich hinsetzen.

    Du kannst dich auch auf Treppen setzen, indem du mit einer leeren Hand auf die Treppe klickst.

`/sit toggle [on|off]` {id="toggle-sit"}
:   Mit diesem Befehl kannst du das automatische Hinsetzen auf Treppen durch Anklicken mit der
leeren
Hand deaktivieren oder aktivieren.
