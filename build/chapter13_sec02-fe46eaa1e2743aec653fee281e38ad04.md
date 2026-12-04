---
authors:
  - name: Simone Gramsch
---

# 13.2 Trigonometrische Polynome

In Kapitel 13.1 haben wir die Rechteckfunktion kennengelernt, die mit der Periode
$2\pi$ zwischen $0$ und $1$ springt. Sinus und Kosinus sind dagegen glatt und
haben keine Sprünge. Trotzdem wollen wir die Rechteckfunktion aus ihnen
zusammensetzen. In diesem Kapitel untersuchen wir, welche Schwingungen dafür
in Frage kommen, und berechnen Integrale, die wir dafür brauchen. Im
Maschinenbau zerlegt die Schwingungsanalyse gemessene Schwingungen auf diese
Weise in Grund- und Oberschwingungen, etwa um Schäden an Lagern früh zu erkennen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie wissen, welche Sinus- und Kosinusfunktionen zu einer Periode $T$
  passen, und kennen die Begriffe **Grundschwingung** und **Oberschwingung**.
* [ ] Sie erkennen ein **trigonometrisches Polynom** und können es von einer
  **trigonometrischen Reihe** unterscheiden.
* [ ] Sie können den **Mittelwert** einer periodischen Funktion berechnen und
  grafisch deuten.
* [ ] Sie können Integrale über Produkte von Sinus- und Kosinusfunktionen mit
  der **Orthogonalität** bestimmen.
```

## Welche Schwingungen passen zur Periode $2\pi$?

Eine Summe von Schwingungen soll sich wie die Rechteckfunktion nach $2\pi$
wiederholen. Für $\sin(t)$ und $\cos(t)$ ist das klar. Auch $\sin(2t)$ und
$\cos(2t)$ passen, denn ihre Periode $\pi$ passt genau zweimal in $2\pi$.
Allgemein hat $\sin(kt)$ für eine natürliche Zahl $k$ die Periode
$\frac{2\pi}{k}$, und es gilt

\begin{equation*}
\sin\big(k(t + 2\pi)\big) = \sin(kt + 2k\pi) = \sin(kt).
\end{equation*}

Für $\cos(kt)$ gilt dasselbe. *Was ist mit $\sin(\frac{t}{2})$?* Hier ist
$\sin\big(\frac{t + 2\pi}{2}\big) = \sin\big(\frac{t}{2} + \pi\big) =
-\sin\big(\frac{t}{2}\big)$, und das passt nicht. Für die Periode $2\pi$ kommen
also eine Konstante sowie $\cos(kt)$ und $\sin(kt)$ mit $k = 1, 2, 3, \ldots$
in Frage.

Wir probieren das an der Rechteckfunktion aus. Die Funktion

\begin{equation*}
p_1(t) = \frac{1}{2} + \frac{2}{\pi}\sin(t)
\end{equation*}

schwingt um die Höhe $\frac{1}{2}$ und ist wie die Rechteckfunktion auf
$(0, \pi)$ groß und auf $(-\pi, 0)$ klein. Nehmen wir noch
$\frac{2}{3\pi}\sin(3t)$ dazu, so erhalten wir

\begin{equation*}
p_3(t) = \frac{1}{2} + \frac{2}{\pi}\sin(t) + \frac{2}{3\pi}\sin(3t).
\end{equation*}

Die Abbildung zeigt, dass $p_3$ an den Sprungstellen steiler ist als $p_1$ und
dazwischen flacher. An der Stelle $t = \frac{\pi}{2}$ ist $f = 1$, und es gilt
$p_1\big(\frac{\pi}{2}\big) \approx 1.137$ sowie
$p_3\big(\frac{\pi}{2}\big) = \frac{1}{2} + \frac{2}{\pi} - \frac{2}{3\pi}
\approx 0.924$. Woher die Zahlen $\frac{1}{2}$, $\frac{2}{\pi}$ und
$\frac{2}{3\pi}$ kommen, klären wir in Kapitel 13.3.

```{figure} pics/rectangle_trig_polynomials.svg
---
name: rectangle_trig_polynomials
width: 100%
---
Darstellung der Rechteckfunktion $f$ und der trigonometrischen Polynome $p_1$
und $p_3$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Bei einer anderen Periode $T$ ersetzen wir $t$ durch $\omega t$ mit der
Kreisfrequenz $\omega = \frac{2\pi}{T}$. Die passenden Schwingungen sind dann
$\cos(k\omega t)$ und $\sin(k\omega t)$, und ihre Kreisfrequenzen sind die
Vielfachen $\omega, 2\omega, 3\omega, \ldots$ von $\omega$.

```{admonition} Was ist ... ein trigonometrisches Polynom?
:class: note
Eine Funktion der Form

\begin{equation*}
p_n(t) = \frac{a_0}{2} + \sum_{k=1}^{n}
\big(a_k\cos(k\omega t) + b_k\sin(k\omega t)\big)
\end{equation*}

mit reellen Zahlen $a_0, a_1, \ldots, a_n, b_1, \ldots, b_n$, bei denen $a_n$
oder $b_n$ nicht null ist, heißt **trigonometrisches Polynom** vom Grad $n$. Es
ist periodisch mit $T = \frac{2\pi}{\omega}$. Der Summand für $k = 1$ heißt
**Grundschwingung**, die Summanden für $k \geq 2$ heißen
**Oberschwingungen**. Dabei ist der Summand für $k = 2$ die 1. Oberschwingung,
der für $k = 3$ die 2. Oberschwingung und so weiter. Mit unendlich vielen
Summanden heißt die Summe **trigonometrische Reihe**.
```

Warum wir $\frac{a_0}{2}$ statt einfach $a_0$ schreiben, sehen wir bei der
Berechnung der Koeffizienten. Für unser $p_3$ ist $T = 2\pi$ und $\omega = 1$. Die Koeffizienten lauten
$a_0 = 1$, $b_1 = \frac{2}{\pi}$ und $b_3 = \frac{2}{3\pi}$, alle anderen sind
null. Der Grad ist $3$, weil $b_3$ nicht null ist. Die Grundschwingung ist
$\frac{2}{\pi}\sin(t)$, die 1. Oberschwingung fehlt, und die 2. Oberschwingung
ist $\frac{2}{3\pi}\sin(3t)$. Jeder Summand wiederholt sich nach $2\pi$, also
gilt wie gewünscht $p_3(t + 2\pi) = p_3(t)$.

## Was ist der Mittelwert einer periodischen Funktion?

In der Abbildung schwingen $p_1$ und $p_3$ um die Höhe $\frac{1}{2}$. Auch die
Rechteckfunktion liegt im Mittel auf dieser Höhe, denn sie ist die Hälfte der
Zeit $0$ und die andere Hälfte $1$. Genauer verteilen wir die Fläche unter dem
Graphen auf einer Periode gleichmäßig auf die Periodenlänge. In Kapitel 13.1
haben wir $\int_{-\pi}^{\pi} f(t)\,dt = \pi$ berechnet. Teilen wir durch die
Periode $2\pi$, so erhalten wir $\frac{\pi}{2\pi} = \frac{1}{2}$.

```{admonition} Was ist ... der Mittelwert einer periodischen Funktion?
:class: note
Der **Mittelwert** einer periodischen Funktion $f$ mit Periode $T$ ist

\begin{equation*}
m = \frac{1}{T}\int_{-T/2}^{T/2} f(t)\,dt = \frac{1}{T}\int_{0}^{T} f(t)\,dt.
\end{equation*}

Das Rechteck mit der Höhe $m$ und der Breite $T$ hat dieselbe Fläche wie die
Fläche unter dem Graphen von $f$ auf einer Periode, wobei Flächen unter der
$t$-Achse negativ zählen.
```

Beide Integrale sind gleich, und das gilt für jedes Intervall der Länge $T$.
Verschieben wir das Intervall, so fällt an einem Ende ein Stück weg, und wegen
der Periodizität kommt am anderen Ende genau dasselbe Stück wieder dazu. Für
die Rechteckfunktion ist auch $\frac{1}{2\pi}\int_0^{2\pi} f(t)\,dt =
\frac{1}{2\pi}\int_0^{\pi} 1\,dt = \frac{1}{2}$.

*Welchen Mittelwert hat $p_3$?* Die Schwingungen $\sin(kt)$ sind ungerade, also
ist ihr Integral über $[-\pi, \pi]$ null. Für $\cos(kt)$ gilt das auch, denn
$\int_{-\pi}^{\pi}\cos(kt)\,dt = \big[\frac{\sin(kt)}{k}\big]_{-\pi}^{\pi} = 0$.
Damit bleibt nur die Konstante übrig:

\begin{equation*}
\frac{1}{2\pi}\int_{-\pi}^{\pi} p_3(t)\,dt
= \frac{1}{2\pi}\int_{-\pi}^{\pi}\frac{1}{2}\,dt + 0 + 0
= \frac{1}{2\pi} \cdot \frac{1}{2} \cdot 2\pi = \frac{1}{2}.
\end{equation*}

Das ist genau der Mittelwert der Rechteckfunktion. Allgemein haben alle
Schwingungen den Mittelwert null, und der Mittelwert jedes trigonometrischen
Polynoms ist sein konstanter Summand $\frac{a_0}{2}$.

## Welche Integrale über Produkte verschwinden?

Um die Koeffizienten aus der Funktion zu berechnen, werden wir gleich
mit einer Schwingung multiplizieren und über eine Periode integrieren. Dafür
brauchen wir Integrale über Produkte. Das erste Beispiel erledigt die Symmetrie.
Weil $\sin(2t)$ ungerade und $\cos(t)$ gerade ist, ist das
Produkt ungerade, und es gilt

\begin{equation*}
\int_{-\pi}^{\pi} \sin(2t)\cos(t)\,dt = 0.
\end{equation*}

Das Produkt $\cos(t)\cos(2t)$ ist dagegen gerade, und wir müssen rechnen. Aus
Mathematik 1 kennen wir die Formel
$\cos(\alpha)\cos(\beta) = \frac{1}{2}\big(\cos(\alpha - \beta) +
\cos(\alpha + \beta)\big)$. Sie macht aus dem Produkt eine Summe, deren
Summanden über eine Periode das Integral null haben:

\begin{equation*}
\int_{-\pi}^{\pi}\cos(t)\cos(2t)\,dt
= \frac{1}{2}\int_{-\pi}^{\pi}\big(\cos(t) + \cos(3t)\big)\,dt = 0.
\end{equation*}

Dabei haben wir $\cos(-t) = \cos(t)$ verwendet. Ganz anders ist es, wenn wir
eine Schwingung mit sich selbst multiplizieren. Mit $\alpha = \beta = t$ wird
aus der Formel $\cos^2(t) = \frac{1}{2}\big(1 + \cos(2t)\big)$, und es folgt

\begin{equation*}
\int_{-\pi}^{\pi}\cos^2(t)\,dt
= \frac{1}{2}\int_{-\pi}^{\pi}\big(1 + \cos(2t)\big)\,dt
= \frac{1}{2} \cdot 2\pi + 0 = \pi.
\end{equation*}

Dasselbe Muster gilt allgemein. Für natürliche Zahlen $k \neq m$ ist
$\cos(kt)\cos(mt) = \frac{1}{2}\big(\cos((k - m)t) + \cos((k + m)t)\big)$, und
beide Summanden haben über $[-\pi, \pi]$ das Integral null, weil $k - m$ und
$k + m$ ganze Zahlen ungleich null sind. Für $k = m$ wird der erste Summand
$\frac{1}{2}\cos(0) = \frac{1}{2}$, und das Integral ist $\pi$. Mit
$\sin(\alpha)\sin(\beta) = \frac{1}{2}\big(\cos(\alpha - \beta) -
\cos(\alpha + \beta)\big)$ ergibt sich dasselbe für zwei Sinusfunktionen.
Sinus mal Kosinus ist immer ungerade und hat das Integral null.

```{admonition} Was bedeutet ... Orthogonalität von Sinus und Kosinus?
:class: note
Sei $\omega = \frac{2\pi}{T}$. Für natürliche Zahlen $k, m \geq 1$ gilt

\begin{align*}
\int_{-T/2}^{T/2}\cos(k\omega t)\cos(m\omega t)\,dt
&= \int_{-T/2}^{T/2}\sin(k\omega t)\sin(m\omega t)\,dt
= \begin{cases} 0, & k \neq m, \\ \frac{T}{2}, & k = m, \end{cases} \\
\int_{-T/2}^{T/2}\sin(k\omega t)\cos(m\omega t)\,dt &= 0, \\
\int_{-T/2}^{T/2}\cos(k\omega t)\,dt &= \int_{-T/2}^{T/2}\sin(k\omega t)\,dt = 0.
\end{align*}

Diese Eigenschaft heißt **Orthogonalität** der Funktionen $\cos(k\omega t)$ und
$\sin(k\omega t)$. Statt über $[-\frac{T}{2}, \frac{T}{2}]$ dürfen wir über
jedes Intervall der Länge $T$ integrieren, etwa über $[0, T]$.
```

Der Name kommt aus der Vektorrechnung. Zwei Vektoren sind orthogonal, wenn ihr
Skalarprodukt null ist, und das Integral über das Produkt zweier Funktionen
spielt hier die Rolle des Skalarprodukts. Für $T = 2\pi$ und $\omega = 1$ ist
$\frac{T}{2} = \pi$, wie in unseren Beispielen. Wenden wir die Orthogonalität
auf $p_3$ an und multiplizieren mit $\sin(t)$, so verschwindet beim
Integrieren jeder Summand außer der Grundschwingung:

\begin{equation*}
\int_{-\pi}^{\pi} p_3(t)\sin(t)\,dt
= \frac{1}{2} \cdot 0 + \frac{2}{\pi} \cdot \pi + \frac{2}{3\pi} \cdot 0 = 2.
\end{equation*}

Teilen wir durch $\pi$, so erhalten wir genau den Koeffizienten
$b_1 = \frac{2}{\pi}$ zurück. *Funktioniert dieser Trick auch, wenn wir nur die
Rechteckfunktion kennen und die Koeffizienten noch suchen?*

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Orthogonalität des trigonometrischen Funktionensystems" von Angewandte Mathematik für Ingenieure
<iframe width="560" height="315" src="https://www.youtube.com/embed/00XyP1HlWD4"
title="Orthogonalität des trigonometrischen Funktionensystems, Integralrechnung (Folge 103)"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Zusammenfassung und Ausblick

Zur Periode $T$ passen eine Konstante sowie die Schwingungen $\cos(k\omega t)$
und $\sin(k\omega t)$ mit $\omega = \frac{2\pi}{T}$. Eine endliche Summe davon
ist ein trigonometrisches Polynom, eine unendliche eine trigonometrische Reihe.
Der Mittelwert einer periodischen Funktion ist die Fläche auf einer Periode
geteilt durch $T$, bei der Rechteckfunktion ist er $\frac{1}{2}$, und bei einem
trigonometrischen Polynom ist er $\frac{a_0}{2}$. Das Integral über das Produkt
zweier verschiedener Schwingungen ist null, das über das Quadrat einer
Schwingung ist $\frac{T}{2}$. Im nächsten Kapitel nutzen wir diese
Orthogonalität, um die Koeffizienten direkt aus einer Funktion zu berechnen,
und erfahren, woher die Zahlen in $p_3$ kommen.
