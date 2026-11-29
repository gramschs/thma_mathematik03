---
authors:
  - name: Simone Gramsch
---

# 9.4 Der Aufbau der allgemeinen Lösung

In Kapitel 9.3 haben wir die homogene DGL $y' + 2y = 0$ gelöst und die Schar
$y_h = A\,e^{-2x}$ erhalten. Gesucht sind aber die Lösungen der inhomogenen DGL
$y' + 2y = 4$, mit der wir in Kapitel 9.2 begonnen haben. In diesem Kapitel
sehen wir, dass ihr nur noch eine einzige Lösung fehlt und dass sich alle
übrigen Lösungen daraus mit der homogenen Lösung zusammensetzen. Dieser Aufbau
ist derselbe wie bei den linearen Gleichungssystemen aus Kapitel 4.4. Im
Maschinenbau entspricht die zusätzliche Lösung oft einem Gleichgewicht, etwa
der Endtemperatur, auf die sich ein gleichmäßig beheiztes Bauteil einstellt.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie wissen, dass die homogene Lösung allein keine inhomogene DGL löst.
* [ ] Sie wissen, dass sich die **allgemeine Lösung** einer inhomogenen
  linearen DGL als $y = y_h + y_p$ aus der homogenen Lösung und einer
  **partikulären Lösung** zusammensetzt, und können das begründen.
* [ ] Sie können die Begriffe partikuläre Lösung und spezielle Lösung
  unterscheiden.
* [ ] Sie können für $y' + a\,y = b$ mit Konstanten $a \neq 0$ und $b$ die
  **Gleichgewichtslösung** angeben und damit ein Anfangswertproblem lösen.
```

## Warum reicht die homogene Lösung nicht aus?

Wir setzen die homogene Lösung $y_h = A\,e^{-2x}$ in die inhomogene DGL
$y' + 2y = 4$ ein. Auf der linken Seite steht

\begin{equation*}
y_h' + 2y_h = -2A\,e^{-2x} + 2A\,e^{-2x} = 0,
\end{equation*}

und zwar für jede Wahl von $A$. Rechts steht aber $4$. Das ist kein Zufall,
denn die homogene Lösung ist gerade so gebaut, dass die linke Seite
verschwindet. Keine Funktion aus der Schar $A\,e^{-2x}$ löst deshalb die
inhomogene DGL. Wir brauchen zusätzlich eine Funktion, die auf der linken Seite
die $4$ erzeugt.

*Welche Funktion ist dafür am einfachsten?* Wir probieren eine Konstante
$y = c$. Ihre Ableitung ist null, und die DGL verlangt $0 + 2c = 4$, also
$c = 2$. Zur Probe setzen wir $y = 2$ ein und erhalten $0 + 2 \cdot 2 = 4$.
Damit haben wir eine Lösung gefunden, allerdings nur eine einzige. Nach
Kapitel 8.1 enthält die allgemeine Lösung einer DGL 1. Ordnung eine frei
wählbare Konstante, und die fehlt bei $y = 2$. Wir versuchen deshalb die Summe
aus beiden Teilen, also $y = A\,e^{-2x} + 2$. Mit $y' = -2A\,e^{-2x}$ ist

\begin{equation*}
y' + 2y = -2A\,e^{-2x} + 2A\,e^{-2x} + 4 = 4.
\end{equation*}

Die Summe löst die inhomogene DGL also für jedes $A$. Der Grund ist die
Linearität aus Kapitel 9.2. Die linke Seite einer linearen DGL verhält sich bei
Summen wie eine lineare Abbildung aus Kapitel 4.2, sie macht aus der Summe
zweier Funktionen die Summe der Ergebnisse. Die homogene Lösung liefert dabei
den Anteil $0$, die Konstante $2$ den Anteil $4$. Dasselbe gilt für jede
lineare DGL $y' + f(x)\,y = g(x)$. Ist $y_h$ eine Lösung der zugehörigen
homogenen DGL und $y_p$ eine Lösung der inhomogenen DGL, dann ist

% <!-- markdownlint-disable -->

\begin{equation*}
(y_h + y_p)' + f(x)\,(y_h + y_p)
= \underbrace{y_h' + f(x)\,y_h}_{=\,0} +
\underbrace{y_p' + f(x)\,y_p}_{=\,g(x)}
= g(x).
\end{equation*}

% <!-- markdownlint-enable -->

Das ist das Superpositionsprinzip, das wir in Kapitel 4.2 für lineare
Abbildungen kennengelernt haben: Wir setzen die Lösung aus einfacheren
Teillösungen zusammen.

## Warum unterscheiden sich zwei Lösungen nur um eine homogene Lösung?

Wir wissen jetzt, dass jede Funktion $A\,e^{-2x} + 2$ die DGL $y' + 2y = 4$
löst. *Gibt es vielleicht noch weitere Lösungen, die nicht in dieser Schar
stecken?* Um das zu klären, nehmen wir irgendeine Lösung $y$ und betrachten
ihren Abstand $d = y - 2$ zur bekannten Lösung $2$. Für diese Differenz gilt

\begin{equation*}
d' + 2d = (y' + 2y) - (0 + 2 \cdot 2) = 4 - 4 = 0.
\end{equation*}

Die Differenz löst also die homogene DGL, und nach Kapitel 9.3 ist sie deshalb
von der Form $d = A\,e^{-2x}$. Damit ist $y = A\,e^{-2x} + 2$, und weitere
Lösungen gibt es nicht. Dasselbe Argument funktioniert für zwei beliebige
Lösungen $y_1$ und $y_2$ einer linearen DGL $y' + f(x)\,y = g(x)$, denn

\begin{equation*}
(y_2 - y_1)' + f(x)\,(y_2 - y_1)
= \big(y_2' + f(x)\,y_2\big) - \big(y_1' + f(x)\,y_1\big)
= g(x) - g(x) = 0.
\end{equation*}

Die Differenz zweier Lösungen der inhomogenen DGL ist eine Lösung der homogenen
DGL. Genau so haben wir in Kapitel 4.4 argumentiert: Lösen $\vec{x}$ und
$\vec{y}$ das Gleichungssystem $\mathbf{M}\vec{x} = \vec{r}$, dann liegt ihre
Differenz im Kern von $\mathbf{M}$. Die folgende Tabelle stellt beide
Situationen nebeneinander.

% <!-- markdownlint-disable MD013 -->

| | lineares Gleichungssystem | lineare DGL 1. Ordnung |
| --- | --- | --- |
| inhomogen | $\mathbf{M}\vec{x} = \vec{r}$ | $y' + f(x)\,y = g(x)$ |
| homogen | $\mathbf{M}\vec{x} = \vec{0}$ | $y' + f(x)\,y = 0$ |
| alle Lösungen der homogenen Gleichung | $\text{Kern}(\mathbf{M})$ | $y_h$ |
| eine Lösung der inhomogenen Gleichung | $\vec{x}_p$ | $y_p$ |
| alle Lösungen der inhomogenen Gleichung | $\vec{x}_p + \text{Kern}(\mathbf{M})$ | $y_h + y_p$ |

% <!-- markdownlint-enable MD013 -->

```{admonition} Wie ist die Lösung einer inhomogenen linearen DGL aufgebaut?
:class: note
Ist $y_p$ eine Lösung der inhomogenen linearen DGL $y' + f(x)\,y = g(x)$ und
$y_h$ die allgemeine Lösung der zugehörigen homogenen DGL $y' + f(x)\,y = 0$,
dann ist

\begin{equation*}
y_{\text{allgemein}} = y_h + y_p
\end{equation*}

die **allgemeine Lösung** der inhomogenen DGL. Die einzelne Lösung $y_p$ heißt
**partikuläre Lösung**.
```

Für unser Beispiel ist $y_h = A\,e^{-2x}$ und $y_p = 2$, die allgemeine Lösung
lautet also $y_{\text{allgemein}} = A\,e^{-2x} + 2$ mit $A \in \mathbb{R}$. In
Kapitel 8.2 haben wir angekündigt, dass das Wort partikulär hier eine
bestimmte Rolle bekommt. Die partikuläre Lösung $y_p = 2$ ist selbst eine
spezielle Lösung, nämlich die zur Anfangsbedingung $y(0) = 2$ mit $A = 0$.
Sie ist aber nicht die einzige, die wir als Baustein verwenden könnten. Auch
$2 + 5e^{-2x}$ löst die DGL, denn die Ableitung $-10e^{-2x}$ und das Doppelte
$4 + 10e^{-2x}$ ergeben zusammen $4$. Mit diesem $y_p$ erhalten wir
$A\,e^{-2x} + 2 + 5e^{-2x} = (A + 5)\,e^{-2x} + 2$, also wegen der beliebigen
Konstanten dieselbe Schar. Eine partikuläre Lösung ist also irgendeine
spezielle Lösung, die wir als Baustein für die allgemeine Lösung verwenden,
und wir wählen dafür die einfachste.

## Wie finden wir bei konstanter rechter Seite eine erste Lösung?

Die Konstante $y_p = 2$ haben wir durch einen einfachen Versuch gefunden. Das
klappt bei jeder DGL $y' + a\,y = b$ mit Konstanten $a \neq 0$ und $b$. Für
eine Konstante $y = c$ ist $y' = 0$, die DGL verlangt also $a\,c = b$, und
daraus folgt $c = \frac{b}{a}$. Eine solche konstante Lösung heißt auch
Gleichgewicht, denn wer bei $y = \frac{b}{a}$ startet, bleibt dort für immer.

```{admonition} Was ist ... eine Gleichgewichtslösung?
:class: note
Die lineare DGL $y' + a\,y = b$ mit Konstanten $a \neq 0$ und $b$ hat die
konstante Lösung $y_p = \frac{b}{a}$. Wir nennen sie **Gleichgewichtslösung**.
Die allgemeine Lösung ist

\begin{equation*}
y = A\,e^{-ax} + \frac{b}{a}, \qquad A \in \mathbb{R}.
\end{equation*}
```

Für $y' + 2y = 4$ ist $a = 2$ und $b = 4$, also $y_p = \frac{4}{2} = 2$ wie
oben. Ist $a$ positiv, strebt der Anteil $A\,e^{-ax}$ für wachsendes $x$ gegen
null. Alle Lösungen nähern sich dann der Gleichgewichtslösung, egal wo sie
starten, wie die folgende Abbildung zeigt.

```{figure} pics/kurvenschar_gleichgewicht.svg
---
name: kurvenschar_gleichgewicht
---
Darstellung einiger Lösungen von $y' + 2y = 4$, die sich alle der
Gleichgewichtslösung $y = 2$ nähern.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Hervorgehoben ist die Lösung des Anfangswertproblems mit $y(0) = 0$. Die
Anfangsbedingung setzen wir in die allgemeine Lösung ein, also in die Summe
$y_h + y_p$ und nicht in $y_h$ allein. Aus $y(0) = A + 2 = 0$ folgt $A = -2$,
und die spezielle Lösung ist

\begin{equation*}
y = 2 - 2e^{-2x}.
\end{equation*}

Zur Probe ist $y(0) = 2 - 2 = 0$, und mit $y' = 4e^{-2x}$ ergibt sich
$y' + 2y = 4e^{-2x} + 4 - 4e^{-2x} = 4$. Hätten wir die Bedingung nur auf $y_h$
angewendet, wäre $A = 0$ herausgekommen, und die Funktion $y = 2$ erfüllt die
Anfangsbedingung $y(0) = 0$ nicht. Ist $a$ negativ, entfernen sich die Lösungen
dagegen vom Gleichgewicht. Bei $y' - y = 1$ ist $y_p = -1$ und
$y = A\,e^{x} - 1$, und für $A \neq 0$ wächst der Abstand zu $-1$
exponentiell. Für $a = 0$ gibt es bei $b \neq 0$ gar keine konstante Lösung,
dann ist $y' = b$, und wir integrieren direkt wie in Kapitel 8.1.

Ist die rechte Seite nicht konstant, hilft eine Konstante nicht weiter. Bei
$y' = x + y$ aus Kapitel 8.4, also $y' - y = x$, ergibt $y = c$ die Gleichung
$-c = x$, und die kann nicht für alle $x$ gelten. Die homogene Lösung ist nach
Kapitel 9.3 mit $a = -1$ die Schar $A\,e^{x}$. Eine partikuläre Lösung ist
$y_p = -x - 1$, denn $y_p' = -1$ und $x + y_p = x - x - 1 = -1$. Damit ist
$y = A\,e^{x} - x - 1$ die allgemeine Lösung. Wie wir auf $-x - 1$ kommen, ohne
es vorher zu kennen, zeigt Kapitel 10.3. Für eine DGL wie
$y' + \frac{1}{x}\,y = x$ mit variablem Koeffizienten wird das Raten noch
schwieriger. Kapitel 10.1 stellt deshalb mit der Variation der Konstanten ein
Verfahren vor, das immer eine partikuläre Lösung liefert.

## Zusammenfassung und Ausblick

Die homogene Lösung allein löst keine inhomogene DGL, sie liefert auf der
linken Seite immer null. Wegen der Linearität ist aber die Summe aus homogener
Lösung und einer partikulären Lösung wieder eine Lösung, und weil sich zwei
Lösungen nur um eine homogene Lösung unterscheiden, erhalten wir so alle
Lösungen: $y_{\text{allgemein}} = y_h + y_p$. Bei $y' + a\,y = b$ mit $a \neq 0$
ist die Gleichgewichtslösung $\frac{b}{a}$ eine partikuläre Lösung, und die
Anfangsbedingung legt danach die Konstante in der Summe fest. Für
$y' + 2y = 4$ ist die allgemeine Lösung $A\,e^{-2x} + 2$, und mit $y(0) = 0$
ergibt sich $2 - 2e^{-2x}$. In Kapitel 10 lernen wir, wie wir eine partikuläre
Lösung auch bei nicht konstanter Störfunktion und variablen Koeffizienten
finden. Derselbe Aufbau $y_h + y_p$ begegnet uns in Kapitel 11 wieder, dann bei
linearen DGL 2. Ordnung.
