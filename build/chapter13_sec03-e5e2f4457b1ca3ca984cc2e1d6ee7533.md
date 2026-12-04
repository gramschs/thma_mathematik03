---
authors:
  - name: Simone Gramsch
---

# 13.3 Fourierkoeffizienten

In Kapitel 13.2 hat das trigonometrische Polynom $p_3$ die Rechteckfunktion
schon recht gut angenähert. Außerdem haben wir gesehen, dass wir einen
Koeffizienten von $p_3$ zurückbekommen, wenn wir mit der passenden Schwingung
multiplizieren und über eine Periode integrieren. In diesem Kapitel drehen wir
den Spieß um: Wir kennen nur die Funktion und berechnen daraus die
Koeffizienten. Im Maschinenbau zerlegt man so gemessene Schwingungen in ihre
Frequenzanteile, um etwa die Ursache störender Vibrationen zu finden.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können nachvollziehen, wie die Formeln für die
  **Fourierkoeffizienten** aus der Orthogonalität folgen.
* [ ] Sie wissen, dass $\frac{a_0}{2}$ der Mittelwert der Funktion ist.
* [ ] Sie können die Fourierkoeffizienten einer stückweise konstanten Funktion
  berechnen und ihre **Fourierreihe** angeben.
* [ ] Sie können $\cos(k\pi) = (-1)^k$ nutzen, um nach geraden und ungeraden $k$
  zu unterscheiden.
* [ ] Sie können mit Hilfe der Symmetrie erkennen, welche Koeffizienten null
  sind.
```

## Wie filtern wir einen Koeffizienten heraus?

Wir beginnen mit einem trigonometrischen Polynom $p_n$ mit Periode $T$ und
Kreisfrequenz $\omega = \frac{2\pi}{T}$ und tun so, als würden wir seine
Koeffizienten nicht kennen. Dazu wählen wir eine natürliche Zahl $m \leq n$,
multiplizieren $p_n$ mit $\cos(m\omega t)$ und integrieren über eine Periode.
Nach der Orthogonalität aus Kapitel 13.2 ist jedes Integral null, außer dem
für den Summanden $a_m\cos(m\omega t)$:

\begin{align*}
\int_{-T/2}^{T/2} p_n(t)\cos(m\omega t)\,dt
&= \frac{a_0}{2}\underset{= 0}{\underbrace{\int_{-T/2}^{T/2}\cos(m\omega t)
\,dt}} + {} \\
&\quad \sum_{k=1}^{n} a_k\underset{= 0 \text{ für } k \neq m}{\underbrace{
\int_{-T/2}^{T/2}\cos(k\omega t)\cos(m\omega t)\,dt}} + {} \\
&\quad \sum_{k=1}^{n} b_k\underset{= 0}{\underbrace{\int_{-T/2}^{T/2}
\sin(k\omega t)\cos(m\omega t)\,dt}} \\
&= a_m \cdot \frac{T}{2}.
\end{align*}

Die Multiplikation mit $\cos(m\omega t)$ filtert also genau den Koeffizienten
$a_m$ heraus. Wir lösen nach $a_m$ auf und erhalten
$a_m = \frac{2}{T}\int_{-T/2}^{T/2} p_n(t)\cos(m\omega t)\,dt$. Ebenso liefert
die Multiplikation mit $\sin(m\omega t)$ die Formel
$b_m = \frac{2}{T}\int_{-T/2}^{T/2} p_n(t)\sin(m\omega t)\,dt$. Für die
Konstante integrieren wir $p_n$ einfach. Alle Schwingungen fallen weg, und es
bleibt

\begin{equation*}
\int_{-T/2}^{T/2} p_n(t)\,dt = \frac{a_0}{2} \cdot T
\quad \Rightarrow \quad
a_0 = \frac{2}{T}\int_{-T/2}^{T/2} p_n(t)\,dt.
\end{equation*}

Das ist dieselbe Formel wie für $a_m$ mit $m = 0$, denn $\cos(0) = 1$. Genau
deshalb schreiben wir $\frac{a_0}{2}$ statt $a_0$: So gilt eine einzige Formel
für alle $a_k$ einschließlich $k = 0$. Die Formeln enthalten nur noch die
Funktion selbst. Wir können sie also auch für eine Funktion $f$ verwenden, die
gar kein trigonometrisches Polynom ist.

```{admonition} Was sind ... Fourierkoeffizienten und die Fourierreihe?
:class: note
Sei $f$ eine periodische Funktion mit Periode $T$ und $\omega = \frac{2\pi}{T}$,
die auf einer Periode stückweise stetig ist. Die Zahlen

\begin{align*}
a_k &= \frac{2}{T}\int_{-T/2}^{T/2} f(t)\cos(k\omega t)\,dt,
\quad k = 0, 1, 2, \ldots \\
b_k &= \frac{2}{T}\int_{-T/2}^{T/2} f(t)\sin(k\omega t)\,dt,
\quad k = 1, 2, 3, \ldots
\end{align*}

heißen **Fourierkoeffizienten** von $f$. Die trigonometrische Reihe

\begin{equation*}
S_f(t) = \frac{a_0}{2} + \sum_{k=1}^{\infty}
\big(a_k\cos(k\omega t) + b_k\sin(k\omega t)\big)
\end{equation*}

heißt **Fourierreihe** von $f$. Bricht man sie nach dem Summanden mit $k = n$
ab, erhält man ihre $n$-te **Partialsumme** $p_n$.
```

Wie beim Mittelwert dürfen wir über jedes Intervall der Länge $T$ integrieren.
Wenden wir die Formeln auf $p_3$ aus Kapitel 13.2 an, so erhalten wir genau
seine Koeffizienten zurück, etwa
$b_3 = \frac{1}{\pi}\int_{-\pi}^{\pi} p_3(t)\sin(3t)\,dt = \frac{1}{\pi} \cdot
\frac{2}{3\pi} \cdot \pi = \frac{2}{3\pi}$. Für eine beliebige Funktion $f$
kann man außerdem zeigen, dass $p_n$ mit diesen Koeffizienten die Funktion
bestmöglich annähert. Das Integral über $(f - p_n)^2$ ist dann kleiner als bei
jeder anderen Wahl der Koeffizienten. Der Koeffizient $a_k$ misst also, wie
stark die Schwingung $\cos(k\omega t)$ in $f$ steckt, und $b_k$ dasselbe für
$\sin(k\omega t)$.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Fourierreihen: Was das ist und wie man sie bestimmt" von Mathematik mit Thomas Blankenheim
<iframe width="560" height="315" src="https://www.youtube.com/embed/u3V7C8bR4d8"
title="Fourierreihen: Was das ist und wie man sie bestimmt"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Was verrät uns $a_0$?

Vergleichen wir die Formel für $a_0$ mit dem Mittelwert aus Kapitel 13.2, so
sehen wir

\begin{equation*}
\frac{a_0}{2} = \frac{1}{T}\int_{-T/2}^{T/2} f(t)\,dt = m.
\end{equation*}

Der konstante Summand der Fourierreihe ist also der Mittelwert von $f$. Das
passt zu unserer Beobachtung, dass alle Schwingungen den Mittelwert null haben.
Den Mittelwert muss deshalb die Konstante allein beisteuern. In der Praxis ist
das eine nützliche Kontrolle, denn den Mittelwert können wir oft schon am
Graphen ablesen.

Für die Rechteckfunktion ist $T = 2\pi$ und $\omega = 1$, und der Vorfaktor
$\frac{2}{T}$ wird zu $\frac{1}{\pi}$. Weil $f$ auf $[-\pi, 0)$ null ist,
bleibt nur das Integral über $[0, \pi)$ übrig:

\begin{equation*}
a_0 = \frac{1}{\pi}\int_{-\pi}^{\pi} f(t)\,dt
= \frac{1}{\pi}\int_{0}^{\pi} 1\,dt = \frac{1}{\pi} \cdot \pi = 1.
\end{equation*}

Also ist $\frac{a_0}{2} = \frac{1}{2}$, und das ist der Mittelwert, den wir am
Graphen abgelesen und in Kapitel 13.2 berechnet haben. Es ist auch die
Konstante, mit der $p_1$ und $p_3$ beginnen. Eine Funktion, die die halbe Zeit
den Wert $1$ und die halbe Zeit den Wert $0$ hat, liegt im Mittel bei
$\frac{1}{2}$.

## Wie sieht die Fourierreihe der Rechteckfunktion aus?

Bei den übrigen Koeffizienten setzen wir Vielfache von $\pi$ in Sinus und
Kosinus ein. Der Sinus ist bei allen Vielfachen von $\pi$ null. Der Kosinus ist
bei geraden Vielfachen $1$ und bei ungeraden $-1$, etwa ist $\cos(2\pi) = 1$
und $\cos(3\pi) = -1$. Beides fassen wir zusammen.

```{admonition} Welche Werte haben Sinus und Kosinus bei Vielfachen von $\pi$?
:class: note
Für jede ganze Zahl $k$ gilt

\begin{equation*}
\sin(k\pi) = 0, \qquad \cos(k\pi) = (-1)^k
= \begin{cases} 1, & k \text{ gerade}, \\ -1, & k \text{ ungerade}.
\end{cases}
\end{equation*}
```

Für $k \geq 1$ ist damit

\begin{equation*}
a_k = \frac{1}{\pi}\int_{0}^{\pi}\cos(kt)\,dt
= \frac{1}{\pi}\left[\frac{\sin(kt)}{k}\right]_{0}^{\pi}
= \frac{1}{k\pi}\big(\sin(k\pi) - \sin(0)\big) = 0.
\end{equation*}

*Ist das Zufall?* Nein, und die Symmetrie aus Kapitel 13.1 verrät uns den
Grund. Dort haben wir $f = \frac{1}{2} + h$ geschrieben, wobei $h$ beim
Integrieren ungerade ist. Das Integral von $\frac{1}{2}\cos(kt)$ ist nach der
Orthogonalität null, und $h(t)\cos(kt)$ ist ungerade mal gerade, also ungerade.
Alle $a_k$ mit $k \geq 1$ mussten also verschwinden. Für die Sinuskoeffizienten
erhalten wir

\begin{equation*}
b_k = \frac{1}{\pi}\int_{0}^{\pi}\sin(kt)\,dt
= \frac{1}{\pi}\left[-\frac{\cos(kt)}{k}\right]_{0}^{\pi}
= \frac{1}{k\pi}\big(\cos(0) - \cos(k\pi)\big)
= \frac{1 - (-1)^k}{k\pi}.
\end{equation*}

Für gerades $k$ ist der Zähler $1 - 1 = 0$, für ungerades $k$ ist er
$1 + 1 = 2$. Damit ist $b_k = \frac{2}{k\pi}$ für ungerades $k$ und $b_k = 0$
für gerades $k$. Insbesondere ist $b_1 = \frac{2}{\pi}$ und
$b_3 = \frac{2}{3\pi}$, und das sind genau die Zahlen aus $p_3$. In der
Fourierreihe bleiben nur die Sinusschwingungen mit ungeradem $k$ übrig:

\begin{equation*}
S_f(t) = \frac{1}{2} + \frac{2}{\pi}\left(\sin(t) + \frac{\sin(3t)}{3} +
\frac{\sin(5t)}{5} + \ldots\right).
\end{equation*}

Die ungeraden Zahlen schreiben wir als $2j - 1$ mit $j = 1, 2, 3, \ldots$ und
erhalten die Summenschreibweise

\begin{equation*}
S_f(t) = \frac{1}{2} + \frac{2}{\pi}\sum_{j=1}^{\infty}
\frac{\sin\big((2j - 1)t\big)}{2j - 1}.
\end{equation*}

*Stimmt das Ergebnis?* Wir prüfen es an der Stelle $t = \frac{\pi}{2}$, an der
$f = 1$ ist. Dort ist $\sin\big(\frac{\pi}{2}\big) = 1$,
$\sin\big(\frac{3\pi}{2}\big) = -1$, $\sin\big(\frac{5\pi}{2}\big) = 1$ und so
weiter. Die Partialsummen sind $p_1 \approx 1.137$, $p_3 \approx 0.924$ und
$p_5 \approx 1.052$, sie pendeln also um den richtigen Wert $1$. Für die ganze
Reihe ergibt sich

\begin{equation*}
S_f\left(\frac{\pi}{2}\right)
= \frac{1}{2} + \frac{2}{\pi}\left(1 - \frac{1}{3} + \frac{1}{5} -
\frac{1}{7} + \ldots\right)
= \frac{1}{2} + \frac{2}{\pi} \cdot \frac{\pi}{4} = 1.
\end{equation*}

Dabei haben wir verwendet, dass die Reihe $1 - \frac{1}{3} + \frac{1}{5} -
\ldots$ den Wert $\frac{\pi}{4}$ hat. Das ist die Leibniz-Reihe, die man in der
Analysis herleitet. Die Abbildung zeigt, dass sich die Partialsummen der
Rechteckfunktion mit wachsendem $n$ immer besser anschmiegen. An der
Sprungstelle $t = 0$ fällt aber etwas auf: Dort sind alle Sinusschwingungen
null, und es gilt $S_f(0) = \frac{1}{2}$, obwohl $f(0) = 1$ ist. Die Reihe
trifft genau die Mitte zwischen den Werten $0$ und $1$ links und rechts vom
Sprung. Außerdem schießen die Partialsummen kurz vor und nach jedem Sprung
über die Rechteckfunktion hinaus.

```{figure} pics/rectangle_partial_sums.svg
---
name: rectangle_partial_sums
width: 100%
---
Darstellung der Rechteckfunktion $f$ und der Partialsummen $p_5$ und $p_{15}$
ihrer Fourierreihe.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

## Zusammenfassung und Ausblick

Multiplizieren wir eine periodische Funktion mit $\cos(k\omega t)$ oder
$\sin(k\omega t)$ und integrieren über eine Periode, so filtert die
Orthogonalität die Fourierkoeffizienten $a_k$ und $b_k$ heraus. Der konstante
Summand $\frac{a_0}{2}$ ist der Mittelwert. Für die Rechteckfunktion ergab sich
$a_0 = 1$, $a_k = 0$ und $b_k = \frac{2}{k\pi}$ für ungerades $k$, und damit
haben wir die Zahlen aus $p_3$ erklärt. Bisher mussten wir nur Sinus und
Kosinus integrieren, weil $f$ stückweise konstant ist. Im nächsten Kapitel
steht ein $t$ im Integranden, und wir brauchen die partielle Integration.
Warum die Fourierreihe an einer Sprungstelle die Mitte trifft und warum die
Partialsummen überschießen, untersuchen wir in Kapitel 14.2.
