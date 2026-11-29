---
authors:
  - name: Simone Gramsch
---

# 8.3 Richtungsfelder (Vertiefung)

```{admonition} Vertiefung
:class: advanced
Dieses Kapitel ist eine Vertiefung. Es ist optional und kein Prüfungsstoff der
CA-Tests.
```

In Kapitel 8.1 und 8.2 kannten wir die Lösungen von $y' = xy$, weil wir die
Formel $y = A\,e^{x^2/2}$ erraten und durch Einsetzen geprüft hatten. Ohne eine
solche Formel scheint es zunächst nichts zu geben, was wir über die
Lösungskurven sagen können. Die DGL selbst verrät aber schon eine ganze Menge,
denn sie schreibt in jedem Punkt der Ebene vor, wie steil eine Lösungskurve
dort verlaufen muss. Im Maschinenbau nutzt etwa die Regelungstechnik solche
Bilder, um das Langzeitverhalten eines Systems abzulesen, ohne die zugehörige
DGL zu lösen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie wissen, dass eine DGL 1. Ordnung in expliziter Form $y' = F(x, y)$ in
  jedem Punkt die Steigung der Lösungskurve durch diesen Punkt vorschreibt.
* [ ] Sie können ein **Richtungsfeld** skizzieren, indem Sie an ausgewählten
  Punkten **Linienelemente** einzeichnen.
* [ ] Sie können zu einem Startpunkt eine Lösungskurve in ein Richtungsfeld
  einzeichnen.
* [ ] Sie können die **Isoklinen** einer DGL bestimmen und an der
  **Nullisokline** ablesen, wo Lösungskurven waagerecht verlaufen.
```

## Was schreibt eine DGL in jedem Punkt vor?

Angenommen, eine Lösungskurve von $y' = xy$ geht durch den Punkt $(1, 2)$. Dann
ist $y(1) = 2$, und die DGL verlangt an der Stelle $x = 1$

\begin{equation*}
y'(1) = 1 \cdot y(1) = 1 \cdot 2 = 2.
\end{equation*}

Ohne die Kurve zu kennen, wissen wir also, dass sie im Punkt $(1, 2)$ die
Steigung $2$ hat. Dasselbe gelingt in jedem anderen Punkt. Geht eine
Lösungskurve durch $(x_0, y_0)$, so hat sie dort die Steigung $x_0 \cdot y_0$.
Bei einer expliziten DGL $y' = F(x, y)$ aus Kapitel 8.1 ordnet die rechte Seite
$F$ jedem Punkt der Ebene eine Zahl zu, und diese Zahl ist die Steigung der
Lösungskurve durch diesen Punkt. Für einige Punkte haben wir sie in einer
Tabelle zusammengestellt.

| Punkt $(x, y)$ | Steigung $F(x, y) = xy$ |
| --- | --- |
| $(0, 2)$ | $0$ |
| $(1, 1)$ | $1$ |
| $(1, 2)$ | $2$ |
| $(2, 1)$ | $2$ |
| $(-1, 2)$ | $-2$ |
| $(1, -1)$ | $-1$ |

Eine Steigung allein ist noch kein Bild. Wir zeichnen deshalb in jedem dieser
Punkte eine kurze Strecke mit der berechneten Steigung, also ein kleines Stück
der Tangente an die Lösungskurve. Im Punkt $(0, 2)$ ist diese Strecke
waagerecht, im Punkt $(1, 1)$ steigt sie unter $45^\circ$ an, und im Punkt
$(-1, 2)$ fällt sie steil ab. *Was entsteht, wenn wir das nicht an sechs,
sondern an Hunderten von Punkten tun?*

```{admonition} Was ist ... ein Richtungsfeld?
:class: note
Gegeben sei eine DGL 1. Ordnung in expliziter Form $y' = F(x, y)$. Ein
**Linienelement** ist eine kurze Strecke durch einen Punkt $(x_0, y_0)$ mit der
Steigung $F(x_0, y_0)$. Zeichnen wir an vielen Punkten der Ebene die
Linienelemente ein, erhalten wir das **Richtungsfeld** der DGL.
```

Die folgende Abbildung zeigt das Richtungsfeld von $y' = xy$. Die sechs
Linienelemente aus der Tabelle sind hervorgehoben.

```{figure} pics/richtungsfeld_exponential.svg
---
name: richtungsfeld_exponential
---
Darstellung des Richtungsfelds von $y' = xy$ mit den Linienelementen aus der
Tabelle (dunkelblau).
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Auf beiden Achsen liegen die Linienelemente waagerecht, denn dort ist $x = 0$
oder $y = 0$ und damit auch $xy = 0$. Je weiter wir uns von den Achsen
entfernen, desto steiler werden sie. Im Quadranten rechts oben steigen sie an,
im Quadranten links oben fallen sie, und unterhalb der $x$-Achse ist es genau
umgekehrt. Von Hand genügen für eine Skizze einige Dutzend Punkte auf einem
Gitter, der Computer zeichnet beliebig viele. Das Richtungsfeld setzt dabei nur
voraus, dass wir die DGL nach $y'$ auflösen können, eine Lösungsformel brauchen
wir nicht.

## Wie folgen wir einer Lösungskurve im Richtungsfeld?

Eine Lösungskurve hat in jedem ihrer Punkte genau die Steigung, die die DGL
dort vorschreibt. Sie schmiegt sich also überall an die Linienelemente an, ohne
sie zu kreuzen. Um eine Lösungskurve zu skizzieren, beginnen wir in einem
Startpunkt, gehen ein kleines Stück in Richtung des dortigen Linienelements und
passen die Richtung am neuen Punkt an das nächste Linienelement an. Aus vielen
kleinen Schritten entsteht so eine glatte Kurve.

Wir starten im Punkt $(0, 2)$, der Anfangsbedingung $y(0) = 2$ aus Kapitel 8.2.
Dort ist das Linienelement waagerecht. Gehen wir nach rechts, werden die
Linienelemente immer steiler, und die Kurve biegt nach oben ab. Gehen wir nach
links, fallen die Linienelemente nach rechts ab, die Kurve steigt also auch
nach links hin an. Es entsteht eine nach oben geöffnete Kurve mit dem tiefsten
Punkt $(0, 2)$, und genau so sieht die spezielle Lösung $y = 2e^{x^2/2}$ aus
Kapitel 8.2 aus. Zur Probe vergleichen wir an der Stelle $x = 1$. Die Lösung hat
dort den Wert $y(1) = 2e^{1/2} \approx 3.30$, das Linienelement in diesem Punkt
die Steigung $1 \cdot 3.30 = 3.30$, und die Ableitung
$y' = 2x\,e^{x^2/2}$ liefert ebenfalls $y'(1) = 2e^{1/2} \approx 3.30$.

In der folgenden App können Sie den Startpunkt selbst wählen. Die Lösungskurve
durch diesen Punkt erscheint sofort, und das Linienelement im Startpunkt ist
rot hervorgehoben.

% <!-- markdownlint-disable MD033 -->

<div id="applet-container-750">

<iframe
  src="https://gramschs.github.io/thma_mathematik03_assets/interactive/chapter08/chap08_sec03_richtungsfeld.html"
  width="100%"
  frameborder="0"
  scrolling="no">
</iframe>

</div>

% <!-- markdownlint-enable MD033 -->

Wie wir den Startpunkt auch wählen, die Lösungskurven kreuzen sich nie. Das
passt zu unserer Beobachtung aus Kapitel 8.1, dass durch jeden Punkt der Ebene
genau eine Kurve der Schar $A\,e^{x^2/2}$ geht. Die eigentliche Stärke des
Richtungsfelds zeigt sich aber erst bei DGL, deren Lösung wir nicht kennen. Die
DGL $y' = x^2 + y^2$ etwa lässt sich mit keinem Verfahren aus diesem Kurs
lösen. Ihr Richtungsfeld können wir trotzdem genauso zeichnen und daran ablesen,
wie ihre Lösungskurven ungefähr verlaufen.

```{dropdown} Video "Graphische und numerische Lösung für DGL 1. Ordnung" von Prof. Hielscher (TH Mannheim), Teil 1
<iframe width="966" height="613"
src="https://www.youtube.com/embed/7J5cJspIpl8?end=496"
title="graphische und numerische Lösung für DGL 1. Ordnung" frameborder="0"
allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;
picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin"
allowfullscreen></iframe>
```

## Was verraten die Isoklinen?

Im Richtungsfeld von $y' = xy$ fällt auf, dass es ganze Linien gibt, auf denen
alle Linienelemente dieselbe Steigung haben. Auf beiden Achsen sind sie
waagerecht, und die beiden Punkte $(1, 2)$ und $(2, 1)$ aus der Tabelle haben
dieselbe Steigung $2$. Alle Punkte mit der Steigung $2$ erfüllen die Gleichung
$xy = 2$, liegen also auf der Hyperbel $y = \frac{2}{x}$. Solche Linien gleicher
Steigung heißen Isoklinen, nach dem griechischen Wort für „gleiche Neigung“.

```{admonition} Was ist ... eine Isokline?
:class: note
Eine **Isokline** der DGL $y' = F(x, y)$ zur Steigung $c$ ist die Menge aller
Punkte $(x, y)$ mit $F(x, y) = c$. In allen diesen Punkten haben die
Linienelemente dieselbe Steigung $c$. Die Isokline zur Steigung $0$ heißt
**Nullisokline**.
```

Für $y' = xy$ lautet die Bedingung $xy = c$. Für $c \neq 0$ sind die Isoklinen
die Hyperbeln $y = \frac{c}{x}$, für $c = 1$ etwa die Hyperbel durch $(1, 1)$,
$(2, \frac{1}{2})$ und $(\frac{1}{2}, 2)$. Die Nullisokline $xy = 0$ besteht
aus allen Punkten mit $x = 0$ oder $y = 0$, also aus beiden Koordinatenachsen.
Wer ein Richtungsfeld von Hand zeichnet, spart mit Isoklinen viel Arbeit. Wir
zeichnen zuerst einige Isoklinen und setzen dann entlang jeder Isokline
Linienelemente mit derselben Steigung. In der App oben blendet der Schalter die
Isoklinen zu $c = \pm 1$ und $c = \pm 2$ und die Nullisokline ein.

Die beiden Achsen spielen dabei ganz verschiedene Rollen. Auf der $x$-Achse
liegen die waagerechten Linienelemente genau auf der Achse selbst. Eine Kurve,
die dort entlangläuft, folgt also überall den Linienelementen, und tatsächlich
ist $y = 0$ eine Lösung, denn $y' = 0 = x \cdot 0$. Das ist die Lösung mit
$A = 0$ aus Kapitel 8.1. Auf der $y$-Achse sind die Linienelemente zwar auch
waagerecht, sie kreuzen die Achse aber, und die $y$-Achse ist keine
Lösungskurve. In Kapitel 8.4 begegnen uns solche konstanten Lösungen wie
$y = 0$ wieder, dort als Sonderfall der Trennung der Variablen.

*Was sagt die Nullisokline über alle anderen Lösungen?* Sie zerlegt die Ebene
in vier Quadranten, in denen das Vorzeichen von $xy$ fest ist. Rechts oben und
links unten ist $xy > 0$, die Lösungskurven steigen. Links oben und rechts
unten ist $xy < 0$, die Lösungskurven fallen. Eine Kurve oberhalb der
$x$-Achse fällt also links von der $y$-Achse und steigt rechts davon, sie hat
bei $x = 0$ ihren tiefsten Punkt. Unterhalb der $x$-Achse ist es umgekehrt, die
Kurve hat bei $x = 0$ ihren höchsten Punkt. Weil keine Lösungskurve die Lösung
$y = 0$ kreuzt, bleibt jede Kurve auf ihrer Seite der $x$-Achse. All das lesen
wir ab, ohne die Formel $A\,e^{x^2/2}$ zu benutzen, und es passt genau zu ihr:
Das Vorzeichen von $A$ entscheidet über die Seite, und bei $x = 0$ liegt der
Scheitel.

## Zusammenfassung und Ausblick

Eine explizite DGL $y' = F(x, y)$ schreibt in jedem Punkt die Steigung der
Lösungskurve vor. Zeichnen wir diese Steigungen als Linienelemente ein,
entsteht das Richtungsfeld, und jede Lösungskurve schmiegt sich an die
Linienelemente an. Isoklinen fassen Punkte gleicher Steigung zusammen, und an
der Nullisokline lesen wir ab, wo Lösungen waagerecht verlaufen und wo sie
steigen oder fallen. In Kapitel 8.4 berechnen wir die Lösungen von $y' = xy$
mit der Trennung der Variablen exakt. Für DGL, bei denen das nicht gelingt,
machen wir in Kapitel 8.5 aus dem Folgen der Linienelemente ein
Rechenverfahren.
