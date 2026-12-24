# Sonstiges

<tabs>
<tab title="Befehle" id="plot-commands">

<deflist>
<def title="Besitzer herausfinden" id="plot-get-owner">

Um den Besitzer eines Grundstücks herauszufinden, nutze den Befehl `/pwho`, während du auf einem Grundstück stehst.

</def>
</deflist>

<deflist>
<def title="Feststecken" id="plot-unstuck">

Solltest du auf einem fremden Grundstück feststecken, kannst du `/unstuck` verwenden, um wieder
zum Spawn zu gelangen.
> Der Missbrauch dieses Befehls wird als Exploiting gewertet und bestraft!
>
{style="warning"}

</def>
</deflist>
</tab>

<tab title="Weiteres" id="plot-other">
<deflist>
<def title="Grundstücksnachrichten" id="plot-messages">  

Beim Betreten oder Verlassen eines Grundstücks bekommst du im Chat eine Nachricht.
Diese Funktion lässt sich jedoch ein- oder ausschalten.

1. Führe hierzu den Befehl `/protect` im Chat aus.
2. Klicke anschließend auf die Lederschuhe. ![toggle plotmessage](plot-toggle-plotmessage.png)

</def>
</deflist>

<deflist>
<def title="Grundstück verkaufen" id="plot-sell">

Wenn du ein Grundstück nicht mehr brauchst, kannst du es verkaufen.

1. Gib `/protect` im Chat ein und klicke auf **Meine Grundstücke**.
2. Wähle das Grundstück aus, das du verkaufen möchtest.
3. Klicke auf den **Smaragd** und bestätige den Verkauf mit **Verkaufen**.

Du erhältst **65 %** des Grundstückspreises zurück. Der Strukturzuschlag wird nicht erstattet.

> Der Verkauf kann nicht rückgängig gemacht werden.
>
{style="warning"}

</def>
</deflist>
</tab>

<tab title="Berechnung" id="plot-calculation">

<deflist>
<def title="Berechnung des Grundstücks" id="plot-price-calculation">

$$
p(d) = \max( 4, - \frac {d} {600} + \frac {37} {3} )
$$

Hierbei gilt:

- `p(d)` ist der berechnete Preis pro Block.
- `d` ist die Distanz vom Grundstück zum nächstgelegenen Spawn, gemessen in Blöcken.

Im **Nether** kostet jeder Block das **Doppelte**.

</def>
</deflist>

<deflist>
<def title="Strukturzuschlag" id="plot-structure-surcharge-info">

Liegt dein Grundstück auf einer Struktur, kommt zum Grundpreis ein Strukturzuschlag dazu. Wie er sich
zusammensetzt und was er je Struktur kostet, erfährst du unter [Strukturzuschlag](plot-structure-surcharge.md).

</def>
</deflist>

</tab>
</tabs>
