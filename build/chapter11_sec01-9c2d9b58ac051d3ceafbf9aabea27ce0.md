---
authors:
  - name: Simone Gramsch
---

# 11.1 Lineare DGL 2. Ordnung

In Kapitel 10.4 haben wir den Teil über DGL 1. Ordnung abgeschlossen und
angekündigt, dass sich die homogene Lösung einer linearen DGL 2. Ordnung aus
zwei Funktionen zusammensetzt statt aus einer. In diesem Kapitel sehen wir,
warum das so ist und wie zwei Anfangswerte die beiden Konstanten festlegen.
Dabei hilft uns wieder die lineare Algebra, vom Superpositionsprinzip bis zu
den linearen Gleichungssystemen. Im Maschinenbau beschreiben lineare DGL
2. Ordnung vor allem Schwingungen, etwa die einer Masse an einer Feder oder
einer Welle, die sich elastisch verdreht.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie erkennen eine **lineare DGL 2. Ordnung mit konstanten
  Koeffizienten** 
  $$y'' + a\,y' + b\,y = g(x)$$ 
  und können die zugehörige homogene DGL angeben.
* [ ] Sie können mit dem Superpositionsprinzip begründen, warum jede
  Linearkombination $C_1\,y_1 + C_2\,y_2$ zweier Lösungen der homogenen DGL
  wieder eine Lösung ist.
* [ ] Sie wissen, dass die allgemeine Lösung einer linearen DGL 2. Ordnung zwei
  freie Konstanten enthält und als $y = y_h + y_p$ aufgebaut ist.
* [ ] Sie können die beiden Konstanten aus zwei Anfangswerten $y(x_0)$ und
  $y'(x_0)$ mit einem linearen Gleichungssystem bestimmen.
```

## Was macht eine DGL 2. Ordnung linear?

In Kapitel 9.2 haben wir lineare DGL beliebiger Ordnung kennengelernt. Eine
lineare DGL 2. Ordnung hat die Form $$y'' + f_1(x)\,y' + f_0(x)\,y = g(x),$$ in
der $y$, $y'$ und $y''$ nur einzeln und in der ersten Potenz vorkommen. Wir
beschränken uns ab jetzt auf konstante Koeffizienten und schreiben kürzer $a$
statt $a_1$ und $b$ statt $a_0$. Zwei solche DGL kennen wir schon aus Kapitel
8.1, nämlich $y'' + 9y = 0$ mit $a = 0$ und $b = 9$ sowie $y'' = -\sin(x)$ mit
$a = b = 0$ und der Störfunktion $-\sin(x)$. Als durchgehendes Beispiel
betrachten wir in diesem Kapitel die DGL

\begin{equation*}
y'' + 3y' + 2y = 4.
\end{equation*}

Die Koeffizienten sind $a = 3$ und $b = 2$, die Störfunktion ist die Konstante
$g(x) = 4$. Die DGL ist also inhomogen, und ersetzen wir die Störfunktion
durch null, erhalten wir die zugehörige homogene DGL $y'' + 3y' + 2y = 0$.

Wie in Kapitel 9.2 fassen wir die linke Seite als Vorschrift auf, die aus einer
Funktion $y$ eine neue Funktion macht:

\begin{equation*}
L(y) = y'' + 3y' + 2y.
\end{equation*}

Probieren wir die Funktion $y = e^{-x}$ aus. Ihre Ableitungen sind
$y' = -e^{-x}$ und $y'' = e^{-x}$, und damit ist

\begin{equation*}
L\big(e^{-x}\big) = e^{-x} - 3e^{-x} + 2e^{-x} = 0.
\end{equation*}

Die Funktion $e^{-x}$ löst also die homogene DGL. Woher wir sie kennen, ist im
Moment noch ein Rätsel, das wir erst in Kapitel 11.3 auflösen. Für die
inhomogene DGL ist sie dagegen keine Lösung, denn rechts müsste $4$ stehen. Wie
in Kapitel 9.4 liefert jede Lösung der homogenen DGL auf der linken Seite null
und kann die Störfunktion deshalb nicht erzeugen.

*Warum heißt die DGL linear?* Die Vorschrift $L$ verhält sich wie eine lineare
Abbildung aus Kapitel 4.2. Die Ableitung einer Summe ist die Summe der
Ableitungen, und ein konstanter Faktor bleibt beim Ableiten erhalten, auch
beim zweiten Ableiten. Deshalb gilt $L(y_1 + y_2) = L(y_1) + L(y_2)$ und
$L(\alpha\,y) = \alpha\,L(y)$ für alle zweimal differenzierbaren Funktionen.
Bei $y'' + y\,y' = 0$ ist das anders, denn dort werden $y$ und $y'$
miteinander multipliziert, und bei $y'' + \sin(y) = 0$ steckt $y$ im Sinus.
Beide DGL sind nichtlinear.

```{admonition} Was ist ... eine lineare DGL 2. Ordnung mit konstanten Koeffizienten?
:class: note
Eine DGL der Form

\begin{equation*}
y'' + a\,y' + b\,y = g(x)
\end{equation*}

mit Zahlen $a, b \in \mathbb{R}$ und einer stetigen Funktion $g$ auf einem
Intervall $I$ heißt **lineare DGL 2. Ordnung mit konstanten Koeffizienten**.
Sie ist homogen, wenn $g$ die Nullfunktion ist, sonst inhomogen. Die
zugehörige homogene DGL lautet $y'' + a\,y' + b\,y = 0$.
```

Steht vor $y''$ eine Zahl ungleich eins, teilen wir zuerst durch sie. Aus
$2y'' + 6y' + 4y = 8$ wird so unser Beispiel $y'' + 3y' + 2y = 4$, und die
Störfunktion ist $4$, nicht $8$. Fehlt ein Term, ist sein Koeffizient null. Die
DGL $y'' + 5y' = e^x$ hat also $a = 5$, $b = 0$ und die zugehörige homogene DGL
$y'' + 5y' = 0$.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Lineare DGL 2. Ordnung (Teil 1)" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/7XrIDsaySJA?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Lineare DGL 2. Ordnung mit konstanten Koeffizienten - Definition"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Warum lassen sich Lösungen addieren?

Die Funktion $e^{-x}$ ist nicht die einzige Lösung der homogenen DGL. Auch
$y = e^{-2x}$ passt, denn mit $y' = -2e^{-2x}$ und $y'' = 4e^{-2x}$ ist

\begin{equation*}
L\big(e^{-2x}\big) = 4e^{-2x} - 6e^{-2x} + 2e^{-2x} = 0.
\end{equation*}

*Was passiert, wenn wir die beiden Lösungen kombinieren?* Weil $L$ linear ist,
dürfen wir die beiden Teile einzeln einsetzen. Für beliebige Zahlen $C_1$ und
$C_2$ ergibt sich

\begin{equation*}
L\big(C_1\,e^{-x} + C_2\,e^{-2x}\big)
= C_1\,L\big(e^{-x}\big) + C_2\,L\big(e^{-2x}\big)
= C_1 \cdot 0 + C_2 \cdot 0 = 0.
\end{equation*}

Jede Linearkombination der beiden Lösungen ist also wieder eine Lösung der
homogenen DGL. Das ist das Superpositionsprinzip aus Kapitel 4.2, und es gilt
für jede homogene lineare DGL. Bei einer DGL 1. Ordnung hatten wir in Kapitel
9.3 nur eine einzige Grundlösung, deren Vielfache $A\,e^{-2x}$ alle Lösungen
bildeten. Jetzt haben wir zwei Grundlösungen und damit eine Schar mit zwei
frei wählbaren Konstanten. Das passt zu Kapitel 8.1, wo wir bei $y'' = -\sin(x)$
zweimal integriert und zwei Integrationskonstanten erhalten haben.

Für die inhomogene DGL fehlt uns noch eine partikuläre Lösung. Weil die
Störfunktion konstant ist, versuchen wir wie in Kapitel 9.4 eine Konstante
$y = c$. Beide Ableitungen sind null, und die DGL verlangt $2c = 4$, also
$c = 2$. Zur Probe ist $L(2) = 0 + 0 + 2 \cdot 2 = 4$. Wieder dürfen wir wegen
der Linearität die Teile einzeln einsetzen:

\begin{equation*}
L\big(C_1\,e^{-x} + C_2\,e^{-2x} + 2\big)
= \underbrace{L\big(C_1\,e^{-x} + C_2\,e^{-2x}\big)}_{=\,0} + L(2)
= 4.
\end{equation*}

Damit löst $y = C_1\,e^{-x} + C_2\,e^{-2x} + 2$ die inhomogene DGL für jede
Wahl der beiden Konstanten. Wie in Kapitel 9.4 ist die Differenz zweier
Lösungen der inhomogenen DGL eine Lösung der homogenen DGL, denn
$L(y_2 - y_1) = L(y_2) - L(y_1) = 4 - 4 = 0$. Der Aufbau der Lösung ist also
derselbe wie bei den DGL 1. Ordnung und bei den linearen Gleichungssystemen aus
Kapitel 4.4.

```{admonition} Wie ist die Lösung einer linearen DGL 2. Ordnung aufgebaut?
:class: note
Sind $y_1$ und $y_2$ Lösungen der homogenen DGL $y'' + a\,y' + b\,y = 0$, so
ist auch jede Linearkombination

\begin{equation*}
y_h = C_1\,y_1 + C_2\,y_2, \qquad C_1, C_2 \in \mathbb{R},
\end{equation*}

eine Lösung. Ist $y_p$ eine partikuläre Lösung der inhomogenen DGL
$y'' + a\,y' + b\,y = g(x)$, so löst $y = y_h + y_p$ die inhomogene DGL. Die
allgemeine Lösung einer linearen DGL 2. Ordnung enthält zwei freie Konstanten.
```

Für unser Beispiel ist $y_1 = e^{-x}$, $y_2 = e^{-2x}$ und $y_p = 2$, also

\begin{equation*}
y = C_1\,e^{-x} + C_2\,e^{-2x} + 2, \qquad C_1, C_2 \in \mathbb{R}.
\end{equation*}

Zur Probe leiten wir zweimal ab und erhalten
$y' = -C_1\,e^{-x} - 2C_2\,e^{-2x}$ sowie $y'' = C_1\,e^{-x} + 4C_2\,e^{-2x}$.
In $y'' + 3y' + 2y$ sammeln wir die Terme mit $C_1$, das ergibt
$(1 - 3 + 2)\,C_1\,e^{-x} = 0$, und die mit $C_2$, das ergibt
$(4 - 6 + 2)\,C_2\,e^{-2x} = 0$. Übrig bleibt $2 \cdot 2 = 4$. Eine Frage ist
allerdings noch offen. *Sind das wirklich alle Lösungen, oder gibt es Lösungen,
die sich nicht aus $e^{-x}$ und $e^{-2x}$ zusammensetzen lassen?* In Kapitel
11.2 sehen wir, dass es auf die Wahl der beiden Grundlösungen ankommt.

## Wie legen zwei Anfangswerte die Konstanten fest?

In Kapitel 8.2 haben wir für $y'' + 9y = 0$ gesehen, dass eine DGL 2. Ordnung
zwei Bedingungen braucht, um aus der Schar eine einzige Lösung auszuwählen.
Bei einem Anfangswertproblem geben wir den Funktionswert und die Steigung an
derselben Stelle vor. Wir beginnen mit der homogenen DGL und fordern

\begin{equation*}
y'' + 3y' + 2y = 0, \qquad y(0) = 1, \qquad y'(0) = 0.
\end{equation*}

Die Kurve soll also bei $x = 0$ den Wert $1$ und eine waagerechte Tangente
haben. Wir setzen $x = 0$ in $y_h = C_1\,e^{-x} + C_2\,e^{-2x}$ und in
$y_h' = -C_1\,e^{-x} - 2C_2\,e^{-2x}$ ein. Wegen $e^0 = 1$ entsteht das lineare
Gleichungssystem

\begin{align*}
C_1 + C_2 &= 1, \\
-C_1 - 2C_2 &= 0.
\end{align*}

Addieren wir beide Gleichungen, folgt $-C_2 = 1$, also $C_2 = -1$ und
$C_1 = 2$. Die spezielle Lösung lautet

\begin{equation*}
y = 2e^{-x} - e^{-2x}.
\end{equation*}

Zur Probe ist $y(0) = 2 - 1 = 1$, und mit $y' = -2e^{-x} + 2e^{-2x}$ ist
$y'(0) = -2 + 2 = 0$. In Matrixschreibweise wie in Kapitel 2.4 hat das
Gleichungssystem die Koeffizientenmatrix

\begin{equation*}
\mathbf{A} = \begin{pmatrix} 1 & 1 \\ -1 & -2 \end{pmatrix}.
\end{equation*}

Die erste Zeile enthält die Werte von $e^{-x}$ und $e^{-2x}$ bei $x = 0$, die
zweite Zeile ihre Ableitungen. Die Determinante ist
$\det(\mathbf{A}) = -2 + 1 = -1 \neq 0$, nach Kapitel 3.1 ist $\mathbf{A}$ also
invertierbar. Damit hat das Gleichungssystem für jeden Startwert $y(0)$ und
jede Startsteigung $y'(0)$ genau eine Lösung $C_1, C_2$. Die rechte Seite des
Gleichungssystems hängt von den Anfangswerten ab, die Matrix dagegen nur von
den beiden Grundlösungen.

Jetzt lösen wir ein Anfangswertproblem für die inhomogene DGL, und zwar

\begin{equation*}
y'' + 3y' + 2y = 4, \qquad y(0) = 0, \qquad y'(0) = 0.
\end{equation*}

Dabei kommt es auf die Reihenfolge an. Wir setzen erst die allgemeine Lösung
$y = C_1\,e^{-x} + C_2\,e^{-2x} + 2$ zusammen und passen danach die Konstanten
an. Würden wir die Konstanten schon in $y_h$ festlegen und erst dann $y_p$
addieren, wären die Anfangswerte nicht mehr erfüllt. Einsetzen von $x = 0$
ergibt

\begin{align*}
C_1 + C_2 + 2 &= 0, \\
-C_1 - 2C_2 &= 0.
\end{align*}

Die Matrix ist wieder $\mathbf{A}$, nur die rechte Seite hat sich geändert. Aus
der zweiten Gleichung folgt $C_1 = -2C_2$, eingesetzt in die erste
$-C_2 + 2 = 0$. Also ist $C_2 = 2$ und $C_1 = -4$, und die spezielle Lösung
lautet

\begin{equation*}
y = 2 - 4e^{-x} + 2e^{-2x}.
\end{equation*}

Zur Probe ist $y(0) = 2 - 4 + 2 = 0$, und mit $y' = 4e^{-x} - 4e^{-2x}$ ist
$y'(0) = 4 - 4 = 0$. Die folgende Abbildung zeigt beide speziellen Lösungen.
Die Lösung der homogenen DGL fällt vom Startwert $1$ auf null ab, die Lösung
der inhomogenen DGL steigt von null auf den Wert $2$. Für große $x$ werden
$e^{-x}$ und $e^{-2x}$ beliebig klein, und es bleibt die partikuläre Lösung
$y_p = 2$ übrig, genau wie bei der Gleichgewichtslösung in Kapitel 9.4.

```{figure} pics/awp_zweite_ordnung.svg
---
name: awp_zweite_ordnung
---
Darstellung der speziellen Lösungen von $y'' + 3y' + 2y = 0$ mit $y(0) = 1$,
$y'(0) = 0$ und von $y'' + 3y' + 2y = 4$ mit $y(0) = 0$, $y'(0) = 0$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Wie in Kapitel 8.2 können die beiden Bedingungen auch an verschiedenen Stellen
stehen, dann handelt es sich um ein Randwertproblem. Wir rechnen genauso,
setzen also die beiden Stellen in die allgemeine Lösung ein und lösen das
Gleichungssystem. Die Matrix enthält dann aber die Werte der Grundlösungen an
zwei verschiedenen Stellen, und ihre Determinante kann null sein. Ein
Randwertproblem hat deshalb nicht immer genau eine Lösung, ein
Anfangswertproblem dagegen schon, sofern die Determinante wie bei $\mathbf{A}$
ungleich null ist.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Lineare DGL 2. Ordnung (Teil 2)" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/4h2x8hwFmvs?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Lineare DGL 2. Ordnung mit konstanten Koeffizienten - zum AWP und zur Lösungsstrategie"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Zusammenfassung und Ausblick

Eine lineare DGL 2. Ordnung mit konstanten Koeffizienten hat die Form
$y'' + a\,y' + b\,y = g(x)$. Ihre linke Seite ist linear, deshalb ist jede
Linearkombination $C_1\,y_1 + C_2\,y_2$ zweier Lösungen der homogenen DGL
wieder eine Lösung, und die allgemeine Lösung der inhomogenen DGL ist wie in
Kapitel 9.4 als $y_h + y_p$ aufgebaut. Für $y'' + 3y' + 2y = 4$ ist sie
$C_1\,e^{-x} + C_2\,e^{-2x} + 2$. Zwei Anfangswerte führen auf ein lineares
Gleichungssystem für $C_1$ und $C_2$, das wir erst nach dem Addieren von $y_p$
lösen. Mit $y(0) = 0$ und $y'(0) = 0$ ergibt sich $2 - 4e^{-x} + 2e^{-2x}$. In
Kapitel 11.2 untersuchen wir die Determinante dieses Gleichungssystems genauer.
Sie entscheidet, ob zwei Lösungen alle Lösungen erzeugen. In Kapitel 11.3
lösen wir dann das Rätsel, woher die Grundlösungen $e^{-x}$ und $e^{-2x}$
kommen.
