# Geänderte Vanilla-Mechaniken

## Spawn limits {id="spawn-limits" collapsible="true"}

**Spawn Limit:** Die Anzahl an Mobs, die natürlich spawnen können.

<table style="both" id="spawn-limits-def">
    <tr>
        <td>Kategorie</td>
        <td>Vanilla</td>
        <td>Community-Server</td>
        <td>Beschreibung</td>
    </tr>
    <tr id="spawn-limits-ambient">
        <td>Ambient</td>
        <td><math>15</math></td>
        <td><math>4</math></td>
        <td>Die Konstante, die verwendet wird, um zu bestimmen, wie viele Umgebungsmobs pro Welt natürlich gespawnt werden sollen.</td>
    </tr>
    <tr id="spawn-limits-axolotl">
        <td>Axolotl</td>
        <td><math>5</math></td>
        <td><math>3</math></td>
        <td>Die Konstante, die verwendet wird, um zu bestimmen, wie viele Axolotl pro Welt natürlich gespawnt werden sollen.</td>
    </tr>
    <tr id="spawn-limits-monster">
        <td>Monster</td>
        <td><math>70</math></td>
        <td><math>25</math></td>
        <td>Die Konstante, die verwendet wird, um zu bestimmen, wie viele Monster pro Welt natürlich gespawnt werden sollen.</td>
    </tr>
    <tr id="spawn-limits-water-ambient">
        <td>Wasser Ambient</td>
        <td><math>20</math></td>
        <td><math>10</math></td>
        <td>Die Konstante, die verwendet wird, um zu bestimmen, wie viele Wasser-Ambient-Mobs pro Welt natürlich gespawnt werden sollen.</td>
    </tr>
</table>

## Ticks-Per-Einstellungen {id="ticks-per-settings" collapsible="true"}

**Ticks-Per:** Bestimmt, wie oft bestimmte Ereignisse pro Spiel-Tick passieren.

<table style="both" id="ticks-per-settings-def" sticky-header="true">
    <tr>
        <td>Einstellung</td>
        <td>Vanilla</td>
        <td>Community-Server</td>
        <td>Beschreibung</td>
    </tr>
    <tr id="ticks-per-ambient-spawn">
        <td>Ambient Spawn</td>
        <td><math>1</math></td>
        <td><math>400</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Umgebungsmobs zu spawnen.</td>
    </tr>
    <tr id="ticks-per-animal-spawn">
        <td>Tiere Spawn</td>
        <td><math>400</math></td>
        <td><math>300</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Tiere zu spawnen.</td>
    </tr>
    <tr id="ticks-per-axolotl-spawn">
        <td>Axolotl Spawn</td>
        <td><math>1</math></td>
        <td><math>400</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Axolotl zu spawnen.</td>
    </tr>
    <tr id="ticks-per-monster-spawn">
        <td>Monster Spawn</td>
        <td><math>1</math></td>
        <td><math>10</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Monster zu spawnen.</td>
    </tr>
    <tr id="ticks-per-water-ambient-spawn">
        <td>Wasser Ambient Spawn</td>
        <td><math>1</math></td>
        <td><math>200</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Wasser-Ambient-Mobs zu spawnen.</td>
    </tr>
    <tr id="ticks-per-water-spawn">
        <td>Wasser Spawn</td>
        <td><math>1</math></td>
        <td><math>100</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Wasser-Mobs zu spawnen.</td>
    </tr>
    <tr id="ticks-per-water-underground-spawn">
        <td>Wasser Untergrund Spawn</td>
        <td><math>1</math></td>
        <td><math>200</math></td>
        <td>Anzahl der Ticks zwischen jedem Versuch, Wasser-Untergrund-Mobs zu spawnen.</td>
    </tr>
    <tr id="ticks-per-hopper-check">
        <td>Trichter Check</td>
        <td><math>1</math></td>
        <td><math>4</math></td>
        <td>Die Anzahl der Ticks, die zwischen den Überprüfungen vergehen, um Gegenstände aus oder in einen Trichter zu ziehen.</td>
    </tr>
    <tr id="ticks-per-hopper-transfer">
        <td>Trichter Transfer</td>
        <td><math>1</math></td>
        <td><math>8</math></td>
        <td>Die Anzahl der Ticks, die zwischen den Bewegungen von Gegenständen in einem Trichter vergehen.</td>
    </tr>
    <tr id="ticks-per-container-update">
        <td>Container Update</td>
        <td><math>1</math></td>
        <td><math>3</math></td>
        <td>Die Anzahl der Ticks, die zwischen den Aktualisierungen von Containern und Inventaren vergehen.</td>
    </tr>
    <tr id="ticks-per-grass-spread">
        <td>Verbreitung von Gras</td>
        <td><math>1</math></td>
        <td><math>4</math></td>
        <td>Die Anzahl der Ticks, die zwischen den Versuchen vergehen, Gras zu verbreiten.</td>
    </tr>
    <tr id="ticks-per-mob-spawner">
        <td>Mob Spawner</td>
        <td><math>1</math></td>
        <td><math>2</math></td>
        <td>Die Anzahl der Ticks, die zwischen den Versuchen vergehen, Monster aus einem Mob-Spawner zu spawnen.</td>
    </tr>
</table>

## Welt-Einstellungen {id="world-settings" collapsible="true"}

### Entity activation range {id="entity-activation-range" collapsible="true"}

**Entity Activation Range:** Bestimmt die Distanz (in Blöcken), in der Entitäten aktiv sind.

<table style="both" id="entity-activation-range-def">
    <tr>
        <td>Einstellung</td>
        <td>Vanilla</td>
        <td>Community-Server</td>
        <td>Beschreibung</td>
    </tr>
    <tr id="entity-activation-range-animals">
        <td>Tiere</td>
        <td><math>32</math></td>
        <td><math>16</math></td>
        <td>Die Entfernung, in der Tiere aktiv sind.</td>
    </tr>
    <tr id="entity-activation-range-monsters">
        <td>Monster</td>
        <td><math>32</math></td>
        <td><math>24</math></td>
        <td>Die Entfernung, in der Monster aktiv sind.</td>
    </tr>
    <tr id="entity-activation-range-misc">
        <td>Sonstige</td>
        <td><math>16</math></td>
        <td><math>8</math></td>
        <td>Die Entfernung, in der sonstige Entitäten aktiv sind.</td>
    </tr>
</table>

### Verschmelzungsradius {id="merge-radius" collapsible="true"}

**Verschmelzungsradius:** Bestimmt die Distanz (in Blöcken), in der mehrere Entitäten zu einer
verschmelzen.

<table style="both" id="merge-radius-def">
    <tr>
        <td>Einstellung</td>
        <td>Vanilla</td>
        <td>Community-Server</td>
        <td>Beschreibung</td>
    </tr>
    <tr id="merge-radius-item">
        <td>Items</td>
        <td><math>2.5</math></td>
        <td><math>3.5</math></td>
        <td>Der Radius, in dem mehrere kleinere Stacks von Items zu einem größeren verschmelzen.</td>
    </tr>
    <tr id="merge-radius-xp">
        <td>XP</td>
        <td><math>3</math></td>
        <td><math>5</math></td>
        <td>Der Radius, in dem mehrere kleinere Stacks von XP zu einem größeren verschmelzen.</td>
    </tr>
</table>

## DAB (Distance Activation Brain) {id="dab" collapsible="true"}

DAB (Distance Activation Brain) ist eine fortschrittliche Serveroptimierung, die speziell dafür
entwickelt wurde, die
Leistung von Minecraft-Servern zu verbessern. Diese Funktion beeinflusst, wie häufig die
„Gehirn-Ticks“ von bestimmten
Entitäten ausgeführt werden. Gehirn-Ticks sind für die Ausführung der KI und für Verhaltensmuster
von Entitäten wie
z. B. das Bewegen, Angreifen oder Essen verantwortlich. Diese Ticks sind jedoch sehr
ressourcenintensiv und werden daher durch DAB effizienter gestaltet.

<table style="both">
    <tr>
        <td>Einstellung</td>
        <td>Wert</td>
        <td>Beschreibung</td>
    </tr>
    <tr>
        <td>Startdistanz</td>
        <td><math>12</math> Blöcke</td>
        <td>Definiert die Distanz in Blöcken, bis zu der DAB <format style="bold">nicht</format> aktiv ist. Das bedeutet, dass Entitäten,
        die sich näher als <math>12</math> Blöcke an einem Spieler befinden, normal agieren und ihre Gehirn-Ticks nicht durch
        DAB beeinflusst werden.</td>
    </tr>
    <tr>
        <td>Maximale Tick-Frequenz</td>
        <td><math>20</math> Ticks</td>
        <td>Legt die maximale Tick-Frequenz fest. Egal, wie die Berechnung ausfällt, eine Entität wird nicht seltener als
        einmal alle <math>20</math> Ticks (entspricht etwa einer Sekunde im Spiel) aktualisiert. Dies stellt sicher, dass Entitäten
        auch in weiterer Entfernung eine grundlegende Aktivität beibehalten.</td>
    </tr>
    <tr>
        <td>Aktivierungsdistanz-Modifikator</td>
        <td><math>8.0</math></td>
        <td>Dieser Wert steuert, wie die Entfernung zum Spieler die Tick-Frequenz der Entität beeinflusst. Je höher der Wert,
        desto schneller werden die Gehirn-Ticks ausgeführt.</td>
    </tr>
</table>

## Despawn-Regeln {id="despawn-rules" collapsible="true"}

### Despawn-Regeln für Items {id="item-despawn-rules" collapsible="true"}

**Item Despawn Rules:** Bestimmt, wann Items despawnen.

<table style="both" sticky-header="true">
    <tr>
        <td>Item</td>
        <td>Vanilla</td>
        <td>Community-Server</td>
    </tr>
    <!-- Arrow -->
    <tr>
        <td>Pfeil</td>
        <td><math>1{.}200</math> (<math>1</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- acacia_leaves, birch_leaves, dark_oak_leaves, jungle_leaves, oak_leaves -->
    <tr>
        <td>Blätter</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Andesite -->
    <tr>
        <td>Andesit</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Bamboo -->
    <tr>
        <td>Bambus</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Cactus -->
    <tr>
        <td>Kaktus</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Cobblestone -->
    <tr>
        <td>Cobblestone</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Diorite -->
    <tr>
        <td>Diorit</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Dirt -->
    <tr>
        <td>Dreck</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Golden Sword -->
    <tr>
        <td>Goldenes Schwert</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Granite -->
    <tr>
        <td>Granit</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Grass -->
    <tr>
        <td>Gras</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Gravel -->
    <tr>
        <td>Kies</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>2{.}400</math> (<math>2</math> min)</td>
    </tr>
    <!-- Kelp -->
    <tr>
        <td>Seetang</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Melon Slice -->
    <tr>
        <td>Wassermelone</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Netherrack -->
    <tr>
        <td>Netherrack</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Pumpkin -->
    <tr>
        <td>Kürbis</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Red Sand -->
    <tr>
        <td>Roter Sand</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Sand -->
    <tr>
        <td>Sand</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>2{.}400</math> (<math>2</math> min)</td>
    </tr>
    <!-- Scaffolding -->
    <tr>
        <td>Gerüst</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>900</math> (<math>45</math> s)</td>
    </tr>
    <!-- Sugar Cane -->
    <tr>
        <td>Zuckerrohr</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>800</math> (<math>40</math> s)</td>
    </tr>
    <!-- Twisting Vines -->
    <tr>
        <td>Verdrehte Ranken</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
    <!-- Weeping Vines -->
    <tr>
        <td>Weinende Ranken</td>
        <td><math>6{.}000</math> (<math>5</math> min)</td>
        <td><math>600</math> (<math>30</math> s)</td>
    </tr>
</table>

### Despawn-Regeln für Entitäten {id="entity-despawn-rules" collapsible="true"}

**Entity Despawn Rules:** Bestimmt, wann Entitäten despawnen.

<table style="both">
    <tr>
        <td>Kategorie</td>
        <td>Vanilla Soft</td>
        <td>Vanilla Hard</td>
        <td>Community-Server Soft</td>
        <td>Community-Server Hard</td>
    </tr>
    <tr>
        <td>Ambient</td>
        <td><math>32</math></td>
        <td><math>128</math></td>
        <td><math>28</math></td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Axolotl</td>
        <td><math>32</math></td>
        <td><math>128</math></td>
        <td><math>28</math></td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Monster</td>
        <td><math>32</math></td>
        <td><math>128</math></td>
        <td><math>28</math></td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Wasser Kreatur</td>
        <td><math>32</math></td>
        <td><math>128</math></td>
        <td><math>28</math></td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Kreatur</td>
        <td>N/A</td>
        <td><math>128</math></td>
        <td>N/A</td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Untergrund Wasser Kreatur</td>
        <td>N/A</td>
        <td><math>128</math></td>
        <td>N/A</td>
        <td><math>72</math></td>
    </tr>
    <tr>
        <td>Wasser Ambient</td>
        <td><math>32</math></td>
        <td>N/A</td>
        <td><math>28</math></td>
        <td>N/A</td>
    </tr>
    <tr>
        <td>Sonstige</td>
        <td>N/A</td>
        <td><math>128</math></td>
        <td>N/A</td>
        <td><math>72</math></td>
    </tr>
</table>

#### Soft Despawn Range {id="soft-despawn-range"}

Die „Soft Despawn Range“ bezeichnet die Distanz in Blöcken um einen Spieler herum, außerhalb derer
verschiedene
Entitätstypen (für jeden Typ individuell festgelegt) zufällig zum Verschwinden ausgewählt werden
können.
Diese Regel gilt nur horizontal.

**In einfacheren Worten:** Wenn eine Entität – wie ein Monster, Tier oder eine andere Kreatur – sich
außerhalb dieser festgelegten Distanz zum Spieler befindet, kann sie zufällig despawnen.

#### Hard Despawn Range {id="hard-despawn-range"}

Die „Hard Despawn Range“ bezeichnet die Distanz in Blöcken um einen Spieler herum, außerhalb derer
verschiedene
Entitätstypen (für jeden Typ individuell festgelegt) auf jeden Fall despawnen.
Diese Regel gilt nur horizontal.

**In einfacheren Worten:** Wenn eine Entität – wie ein Monster, Tier oder eine andere Kreatur – sich
außerhalb dieser festgelegten Distanz zum Spieler befindet, wird sie auf jeden Fall despawnen.

## Angelbare Gegenstände {id="additionally-fishing-loot" collapsible="true"}

<include from="util.md" element-id="additionally-fishing-loot"/>

## Kompostierbare Items {id="compostable-items" collapsible="true"}

<include from="util.md" element-id="compostable-items"/>

## Vermehrung der Hilfsgeister {id="allay-breeding" collapsible="true"}

[Hilfsgeister](https://de.minecraft.wiki/w/Hilfsgeist) sind auf dem Survival-Server nicht
durch [Amethystscherben](https://de.minecraft.wiki/w/Amethystscherbe) vermehrbar.
Du kannst sie dennoch in [Plünderer-Außenposten](https://de.minecraft.wiki/w/Plünderer-Außenposten)
finden.

## Alternate-Current-Redstone-Implementierung {id="alternate-current" collapsible="true"}

Der Server verwendet
die [Alternate-Current-Redstone-Implementierung ![logo](https://i.imgur.com/Xn4Ya2P.png){border-effect="rounded"}](https://github.com/SpaceWalkerRS/alternate-current/blob/main/README.md "Alternate Current Redstone-Implementierung"),
um die Leistung von Redstone-Systemen zu verbessern.

### Alternate Current {id="alternate-current-i"}

„Alternate Current“ ist eine effiziente, nicht ortsabhängige Redstone-Staub-Implementierung. Der
Hauptfokus liegt
darauf, die durch Redstone-Staub verursachte Verzögerung zu verringern, indem Leistungsberechnungen
optimiert und die
Anzahl an Form- und Block-Updates reduziert werden. Diese Implementierung macht die
Update-Reihenfolge von
Redstone-Staubnetzwerken vorhersehbar und intuitiv, anstatt positionsabhängig und chaotisch zu sein.

### Leistungsverbesserung

Die Leistungsbeiträge (MSPT) von Redstone-Staub sind mit „Alternate Current“ bis zu $20$ Mal
niedriger als in Vanilla,
bei gleichzeitiger Beibehaltung hoher Vanilla-Parität. Durch die geringe Anzahl an
Code-Modifikationen ist es eine
einfach einzubindende Alternative zum Vanilla-Redstone-Staub.

### Funktionsweise

„Alternate Current“ verwendet einen Algorithmus, der folgende Ziele verfolgt:

- Minimierung der Häufigkeit, mit der eine Leitung ihre Umgebung überprüft, um ihren Leistungspegel
  zu bestimmen.
- Minimierung der Anzahl von Block- und Form-Updates.
- Ausgabe von Block- und Form-Updates in einer deterministischen, nicht ortsabhängigen Reihenfolge.

Im Gegensatz zu Vanilla, wo eine Redstone-Leitung ihre Leistungsstufe isoliert berechnet, baut
„Alternate Current“ ein
Netzwerk verbundener Leitungen auf und verbreitet von dort aus die Energie. Dadurch werden weniger
häufige und weniger
redundante Updates erzeugt.