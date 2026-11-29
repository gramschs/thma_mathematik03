---
authors:
  - name: Simone Gramsch
---

# 11.2 Fundamentalsystem und Wronski-Determinante

In Kapitel 11.1 haben wir die Lösungen $y = C_1\,e^{-x} + C_2\,e^{-2x} + 2$ der
DGL $y'' + 3y' + 2y = 4$ gefunden und die Frage offen gelassen, ob das wirklich
alle Lösungen sind. In diesem Kapitel sehen wir, dass nicht jedes Paar von
Lösungen alle Lösungen erzeugt, und lernen einen Test kennen, der das
entscheidet. Der Test ist eine Determinante, wie wir sie in Kapitel 8.2 schon
beim Anfangswertproblem für $y'' + 9y = 0$ berechnet haben. Im Maschinenbau
steckt dahinter die Frage, ob sich jede freie Bewegung eines schwingfähigen
Systems aus zwei Grundbewegungen zusammensetzen lässt.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können erklären, warum zwei Lösungen wie $e^{-x}$ und $3e^{-x}$ nicht
  alle Lösungen der homogenen DGL erzeugen.
* [ ] Sie wissen, wann zwei Funktionen linear unabhängig sind.
* [ ] Sie können mit der **Wronski-Determinante** prüfen, ob zwei Lösungen
  einer homogenen linearen DGL 2. Ordnung linear unabhängig sind.
* [ ] Sie wissen, was ein **Fundamentalsystem** ist, und können damit die
  allgemeine Lösung der homogenen DGL angeben.
```

## Wann erzeugen zwei Lösungen alle Lösungen?

Wir bleiben bei der homogenen DGL $y'' + 3y' + 2y = 0$ aus Kapitel 11.1. Neben
$y_1 = e^{-x}$ ist nach dem Superpositionsprinzip auch $y_2 = 3e^{-x}$ eine
Lösung, denn sie ist ein Vielfaches von $y_1$. Bilden wir mit diesen beiden
Lösungen die Linearkombination, erhalten wir

\begin{equation*}
C_1\,e^{-x} + C_2 \cdot 3e^{-x} = (C_1 + 3C_2)\,e^{-x}.
\end{equation*}

Auf den ersten Blick stehen da zwei Konstanten. Sie treten aber nur in der
Kombination $C_1 + 3C_2$ auf, und die Schar besteht nur aus den Vielfachen von
$e^{-x}$. *Fehlen dadurch Lösungen?* Wir versuchen, das Anfangswertproblem
$y(0) = 1$, $y'(0) = 0$ aus Kapitel 11.1 zu lösen. Einsetzen von $x = 0$ in die
Schar und in ihre Ableitung $-(C_1 + 3C_2)\,e^{-x}$ ergibt das
Gleichungssystem

\begin{align*}
C_1 + 3C_2 &= 1, \\
-C_1 - 3C_2 &= 0.
\end{align*}

Addieren wir beide Gleichungen, erhalten wir $0 = 1$, einen Widerspruch. Das
Gleichungssystem ist also nicht lösbar. Die Koeffizientenmatrix hat die
Determinante $1 \cdot (-3) - 3 \cdot (-1) = 0$, und nach Kapitel 2.4 und 3.1
ist ein solches System nicht für jede rechte Seite lösbar. Dabei hat das
Anfangswertproblem durchaus eine Lösung, nämlich $2e^{-x} - e^{-2x}$ aus Kapitel
11.1. Sie fehlt in der Schar, weil das Paar $e^{-x}$ und $3e^{-x}$ im Grunde
nur eine einzige Grundlösung enthält.

Dasselbe Problem kennen wir von Vektoren aus Kapitel 4.3. Zwei Vektoren, von
denen einer ein Vielfaches des anderen ist, spannen keine Ebene auf, sondern
nur eine Gerade. Bei Funktionen übertragen wir den Begriff der linearen
Unabhängigkeit wörtlich. An die Stelle des Nullvektors tritt die
Nullfunktion, und die Gleichung muss für alle $x$ gelten.

```{admonition} Was bedeutet ... linear unabhängig bei Funktionen?
:class: note
Zwei Funktionen $y_1$ und $y_2$ auf einem Intervall $I$ heißen linear
unabhängig, wenn die Gleichung

\begin{equation*}
C_1\,y_1(x) + C_2\,y_2(x) = 0 \quad \text{für alle } x \in I
\end{equation*}

nur für $C_1 = C_2 = 0$ erfüllt ist. Andernfalls heißen sie linear abhängig.
Zwei Funktionen sind genau dann linear abhängig, wenn eine von ihnen ein
Vielfaches der anderen ist.
```

Für $e^{-x}$ und $3e^{-x}$ ist $3 \cdot e^{-x} + (-1) \cdot 3e^{-x} = 0$ für
alle $x$, mit Konstanten ungleich null. Die beiden Funktionen sind also linear
abhängig. Für $e^{-x}$ und $e^{-2x}$ nehmen wir an, dass
$C_1\,e^{-x} + C_2\,e^{-2x} = 0$ für alle $x$ gilt. Multiplizieren wir mit
$e^{2x}$, wird daraus $C_1\,e^{x} + C_2 = 0$ für alle $x$. Weil $e^x$ nicht
konstant ist, geht das nur mit $C_1 = 0$, und dann ist auch $C_2 = 0$. Die
beiden Funktionen sind also linear unabhängig. Dass es auf alle $x$ ankommt,
sehen wir an der Stelle $x = 0$. Dort ist $1 \cdot e^{0} + (-1) \cdot e^{0} = 0$,
aber schon bei $x = 1$ ist $e^{-1} - e^{-2} \neq 0$.

## Wie prüft die Wronski-Determinante die Unabhängigkeit?

Bei $e^{-x}$ und $e^{-2x}$ hat ein Trick geholfen. *Gibt es auch einen Test,
der ohne Trick auskommt?* Angenommen, es gilt $C_1\,y_1(x) + C_2\,y_2(x) = 0$
für alle $x$. Dann dürfen wir beide Seiten ableiten und erhalten
$C_1\,y_1'(x) + C_2\,y_2'(x) = 0$ für alle $x$. An jeder festen Stelle $x$
haben wir damit ein lineares Gleichungssystem für $C_1$ und $C_2$ mit der
Koeffizientenmatrix

\begin{equation*}
\begin{pmatrix} y_1(x) & y_2(x) \\ y_1'(x) & y_2'(x) \end{pmatrix}.
\end{equation*}

In der ersten Zeile stehen die Funktionswerte, in der zweiten die Ableitungen.
Bei $x = 0$ ist das genau die Matrix $\mathbf{A}$, die wir in Kapitel 11.1 für
das Anfangswertproblem aufgestellt haben. Ist ihre Determinante an irgendeiner
Stelle ungleich null, hat das homogene Gleichungssystem dort nach Kapitel 4.3
nur die Lösung $C_1 = C_2 = 0$, und die Funktionen sind linear unabhängig.

```{admonition} Was ist ... die Wronski-Determinante?
:class: note
Für zwei differenzierbare Funktionen $y_1$ und $y_2$ heißt

\begin{equation*}
W(y_1, y_2)(x)
= \det\begin{pmatrix} y_1(x) & y_2(x) \\ y_1'(x) & y_2'(x) \end{pmatrix}
= y_1(x)\,y_2'(x) - y_2(x)\,y_1'(x)
\end{equation*}

die **Wronski-Determinante** von $y_1$ und $y_2$. Sind $y_1$ und $y_2$ Lösungen
derselben homogenen DGL $y'' + a\,y' + b\,y = 0$, so ist $W$ entweder an keiner
Stelle null oder an jeder Stelle. Im ersten Fall sind $y_1$ und $y_2$ linear
unabhängig, im zweiten linear abhängig.
```

Für $y_1 = e^{-x}$ und $y_2 = e^{-2x}$ mit den Ableitungen $y_1' = -e^{-x}$ und
$y_2' = -2e^{-2x}$ ist

\begin{equation*}
W(e^{-x}, e^{-2x})
= e^{-x} \cdot \big(-2e^{-2x}\big) - e^{-2x} \cdot \big(-e^{-x}\big)
= -2e^{-3x} + e^{-3x} = -e^{-3x}.
\end{equation*}

Die Exponentialfunktion wird nie null, also ist $W$ an keiner Stelle null, und
die beiden Lösungen sind linear unabhängig. Bei $x = 0$ ergibt sich $W = -1$,
das ist die Determinante von $\mathbf{A}$ aus Kapitel 11.1. Für das Paar
$e^{-x}$ und $3e^{-x}$ ist dagegen

\begin{equation*}
W(e^{-x}, 3e^{-x})
= e^{-x} \cdot \big(-3e^{-x}\big) - 3e^{-x} \cdot \big(-e^{-x}\big) = 0
\end{equation*}

an jeder Stelle, wie es für linear abhängige Lösungen sein muss. Weil bei
Lösungen derselben DGL eine einzige Stelle genügt, rechnen wir in der Praxis
meist bei $x = 0$, wo die Exponentialfunktionen den Wert $1$ haben.

Auch das Versprechen aus Kapitel 8.2 können wir jetzt einlösen. Für die Lösungen
$\cos(3x)$ und $\sin(3x)$ von $y'' + 9y = 0$ ist

\begin{equation*}
W\big(\cos(3x), \sin(3x)\big)
= \cos(3x) \cdot 3\cos(3x) - \sin(3x) \cdot \big(-3\sin(3x)\big)
= 3\big(\cos^2(3x) + \sin^2(3x)\big) = 3.
\end{equation*}

Das ist die Determinante $3$ des Gleichungssystems, mit dem wir in Kapitel 8.2
die Konstanten aus $y(0)$ und $y'(0)$ bestimmt haben. Die Aussage über
Nullstellen in der Definition gilt übrigens nur für Lösungen einer solchen DGL.
Bei beliebigen Funktionen folgt aus $W \neq 0$ an einer Stelle zwar die lineare
Unabhängigkeit, aus $W = 0$ aber nicht die Abhängigkeit. Wir wenden den Test
deshalb immer auf Lösungen der DGL an.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Wronskideterminante" von Mathe ohne Magie
<iframe width="927" height="521" src="https://www.youtube.com/embed/Uu7R8RYbe3U"
title="Wronskideterminante" frameborder="0" allow="accelerometer; autoplay;
clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Was ist ein Fundamentalsystem?

Jetzt können wir die Frage aus Kapitel 11.1 beantworten. Wir nehmen irgendeine
Lösung $y$ der homogenen DGL $y'' + 3y' + 2y = 0$ und notieren ihre Werte
$y(0)$ und $y'(0)$. Weil die Wronski-Determinante von $e^{-x}$ und $e^{-2x}$
bei $x = 0$ ungleich null ist, finden wir nach Kapitel 11.1 Konstanten $C_1$
und $C_2$, sodass $C_1\,e^{-x} + C_2\,e^{-2x}$ dieselben Anfangswerte hat.
Damit lösen $y$ und $C_1\,e^{-x} + C_2\,e^{-2x}$ dasselbe Anfangswertproblem.
Ein Anfangswertproblem für eine lineare DGL 2. Ordnung mit konstanten
Koeffizienten hat aber genau eine Lösung. Diesen Satz beweisen wir nicht, er
entspricht der Beobachtung aus Kapitel 8.2, dass durch jeden Punkt mit jeder
Steigung genau eine Lösungskurve geht. Also ist $y = C_1\,e^{-x} + C_2\,e^{-2x}$,
und die Schar enthält tatsächlich alle Lösungen.

```{admonition} Was ist ... ein Fundamentalsystem?
:class: note
Zwei linear unabhängige Lösungen $y_1$ und $y_2$ der homogenen DGL
$y'' + a\,y' + b\,y = 0$ bilden ein **Fundamentalsystem**. Die allgemeine
Lösung der homogenen DGL ist dann

\begin{equation*}
y_h = C_1\,y_1 + C_2\,y_2, \qquad C_1, C_2 \in \mathbb{R},
\end{equation*}

und sie enthält alle Lösungen. Ob zwei Lösungen ein Fundamentalsystem bilden,
prüfen wir mit der Wronski-Determinante an einer einzigen Stelle.
```

Für unser Beispiel bilden $e^{-x}$ und $e^{-2x}$ ein Fundamentalsystem, und
$y_h = C_1\,e^{-x} + C_2\,e^{-2x}$ enthält alle Lösungen der homogenen DGL. Mit
dem Argument aus Kapitel 9.4 folgt, dass $y = C_1\,e^{-x} + C_2\,e^{-2x} + 2$
alle Lösungen der inhomogenen DGL $y'' + 3y' + 2y = 4$ enthält. Denn ist $y$
irgendeine Lösung, so löst die Differenz $y - 2$ die homogene DGL und steckt
deshalb in $y_h$. Ebenso bilden $\cos(3x)$ und $\sin(3x)$ wegen $W = 3$ ein
Fundamentalsystem von $y'' + 9y = 0$. Die Schar aus Kapitel 8.1 enthält also
auch dort alle Lösungen.

*Warum heißt das Paar System und nicht einfach Lösungspaar?* Die Lösungen der
homogenen DGL verhalten sich wie die Vektoren im Kern einer Matrix aus Kapitel
4.3. Summen und Vielfache von Lösungen sind wieder Lösungen, und jede Lösung
lässt sich auf genau eine Weise aus $y_1$ und $y_2$ zusammensetzen. Ein
Fundamentalsystem ist also eine Basis der Lösungen im Sinne von Kapitel 5.1,
und die Lösungsmenge hat die Dimension $2$. Die Konstanten $C_1$ und $C_2$ sind
die Koordinaten einer Lösung bezüglich dieser Basis. Die spezielle Lösung
$2e^{-x} - e^{-2x}$ aus Kapitel 11.1 hat bezüglich $e^{-x}$ und $e^{-2x}$ die
Koordinaten $2$ und $-1$.

Wie bei Vektoren gibt es mehr als eine Basis. Auch die beiden Lösungen
$e^{-x} + e^{-2x}$ und $e^{-x} - e^{-2x}$ bilden ein Fundamentalsystem, denn
mit den Ableitungen $-e^{-x} - 2e^{-2x}$ und $-e^{-x} + 2e^{-2x}$ ist

\begin{align*}
W &= \big(e^{-x} + e^{-2x}\big)\big(-e^{-x} + 2e^{-2x}\big) -
  \big(e^{-x} - e^{-2x}\big)\big(-e^{-x} - 2e^{-2x}\big) \\
  &= \big(-e^{-2x} + e^{-3x} + 2e^{-4x}\big) -
  \big(-e^{-2x} - e^{-3x} + 2e^{-4x}\big) = 2e^{-3x}.
\end{align*}

Bezüglich dieser Basis hat $2e^{-x} - e^{-2x}$ andere Koordinaten. Aus
$C_1\,(e^{-x} + e^{-2x}) + C_2\,(e^{-x} - e^{-2x}) = 2e^{-x} - e^{-2x}$ folgt
durch Vergleich der Vorfaktoren $C_1 + C_2 = 2$ und $C_1 - C_2 = -1$, also
$C_1 = \frac{1}{2}$ und $C_2 = \frac{3}{2}$. Zur Probe ist
$\frac{1}{2}\,(e^{-x} + e^{-2x}) + \frac{3}{2}\,(e^{-x} - e^{-2x}) =
2e^{-x} - e^{-2x}$. Welches Fundamentalsystem wir wählen, ist Geschmackssache.
Meist nehmen wir das mit den einfachsten Funktionen.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Allgemeine Eigenschaften der homogenen linearen DGL 2. Ordnung" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/w9iyXBIQRiA?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Allgemeine Eigenschaften der homogenen linearen DGL 2. Ordnung mit konstanten Koeffizienten"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Zusammenfassung und Ausblick

Zwei Lösungen einer homogenen linearen DGL 2. Ordnung erzeugen nur dann alle
Lösungen, wenn sie linear unabhängig sind. Das prüfen wir mit der
Wronski-Determinante $W(y_1, y_2) = y_1\,y_2' - y_2\,y_1'$, die bei Lösungen
derselben DGL entweder nirgends oder überall null ist. Für $e^{-x}$ und
$e^{-2x}$ ist $W = -e^{-3x} \neq 0$, die beiden Lösungen bilden also ein
Fundamentalsystem, und $y = C_1\,e^{-x} + C_2\,e^{-2x} + 2$ enthält alle
Lösungen von $y'' + 3y' + 2y = 4$. Ein Fundamentalsystem ist eine Basis der
Lösungen, und wie bei Vektoren gibt es viele davon. Bisher sind uns die
Fundamentalsysteme allerdings vorgegeben worden. In Kapitel 11.3 sehen wir, wie
ein Exponentialansatz die DGL in eine quadratische Gleichung verwandelt, aus
deren Nullstellen wir das Fundamentalsystem direkt ablesen.
