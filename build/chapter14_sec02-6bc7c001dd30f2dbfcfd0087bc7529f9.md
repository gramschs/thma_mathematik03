---
authors:
  - name: Simone Gramsch
---

# 14.2 Konvergenz und Gibbssches Phänomen

Bei der Rechteckfunktion und der Rampe hat die Fourierreihe an den Sprungstellen
genau die Mitte des Sprungs getroffen, und die Partialsummen sind kurz vor und
hinter jedem Sprung über die Funktion hinausgeschossen. In Kapitel 14.1 kam eine
dritte Beobachtung hinzu: Die Koeffizienten des Dreiecks werden wie
$\frac{1}{k^2}$ kleiner, die des Sägezahns nur wie $\frac{1}{k}$. In diesem
Kapitel klären wir alle drei Beobachtungen. Im Maschinenbau begegnen sie uns
etwa in der Messtechnik, denn Signale mit steilen Flanken enthalten besonders
viele hohe Frequenzen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können angeben, gegen welchen Wert eine Fourierreihe an
  **Stetigkeitsstellen** und an **Sprungstellen** konvergiert.
* [ ] Sie können am Graphen einer Funktion abschätzen, ob ihre
  Fourierkoeffizienten wie $\frac{1}{k}$ oder wie $\frac{1}{k^2}$ kleiner
  werden.
* [ ] Sie können das **Gibbssche Phänomen** beschreiben und die Höhe des
  Überschwingers abschätzen.
```

## Gegen welchen Wert konvergiert die Fourierreihe?

Wir sammeln, was wir bisher an Sprungstellen beobachtet haben. Die
Rechteckfunktion $f$ springt bei $t = 0$ von $0$ auf $1$, und ihre Fourierreihe
hat dort den Wert $S_f(0) = \frac{1}{2}$. Die Rampe $g$ springt bei $t = \pi$
von fast $\pi$ auf $0$, und es gilt $S_g(\pi) = \frac{\pi}{2}$. Der Sägezahn $s$
springt bei $t = \pi$ von fast $\pi$ auf $-\pi$. Dort sind alle Schwingungen
$\sin(k\pi)$ null, also ist $S_s(\pi) = 0$. In allen drei Fällen trifft die
Reihe genau die Mitte des Sprungs. An allen anderen Stellen, an denen wir eine
Probe gemacht haben, lieferte die Reihe dagegen den Funktionswert, etwa
$S_s(\frac{\pi}{2}) = \frac{\pi}{2}$ und $S_d(0) = 0$.

Der Funktionswert an der Sprungstelle selbst spielt keine Rolle. Es ist
$f(0) = 1$ und $s(\pi) = -\pi$, die Reihen liefern aber $\frac{1}{2}$ und $0$.
Das ist auch kein Wunder, denn die Koeffizienten sind Integrale, und ein
einzelner Funktionswert ändert kein Integral. *Aber warum gerade die Mitte?*
Beim Sägezahn sehen wir es so: Gehen wir von $t = \pi$ um ein Stück $\tau$ nach
links, ist $s(\pi - \tau) = \pi - \tau$. Gehen wir um dasselbe Stück nach rechts,
ist $s(\pi + \tau) = -\pi + \tau$, also genau das Negative. Der Graph ist
punktsymmetrisch zum Punkt $(\pi, 0)$. Dasselbe gilt für jede Schwingung
$\sin(kt)$, und deshalb muss auch ihre Summe durch den Punkt $(\pi, 0)$ laufen.
Bei der Rechteckfunktion ist $f - \frac{1}{2}$ bis auf die Sprungstellen
punktsymmetrisch zum Ursprung, und ihre Reihe aus reinen Sinusschwingungen ist
bei $t = 0$ null. Die Reihe von $f$ landet also bei $\frac{1}{2}$. Dass die
Mitte des Sprungs auch ohne solche Symmetrien herauskommt, zeigt man in der
Analysis.

```{admonition} Gegen welchen Wert konvergiert eine Fourierreihe?
:class: note
Sei $f$ eine periodische Funktion, deren Periode in endlich viele Stücke
zerfällt, auf denen $f$ stetig differenzierbar ist und an deren Rändern die
einseitigen Grenzwerte existieren. Dann konvergiert die Fourierreihe $S_f(t)$
für jedes $t$, und zwar

* an jeder Stetigkeitsstelle $t$ gegen den Funktionswert $f(t)$,
* an jeder Sprungstelle $t_0$ gegen die Mitte des Sprungs
  $\frac{1}{2}\big(f(t_0-) + f(t_0+)\big)$.

Dabei ist $f(t_0-)$ der linksseitige und $f(t_0+)$ der rechtsseitige Grenzwert
von $f$ an der Stelle $t_0$.
```

Für die Rampe an der Stelle $t_0 = \pi$ ist $g(\pi-) = \pi$, denn von links
steigt $g$ bis an $\pi$ heran, und $g(\pi+) = 0$. Die Mitte ist
$\frac{1}{2}(\pi + 0) = \frac{\pi}{2}$, und das ist genau der Wert, den wir mit
der Reihe ausgerechnet haben. Das Dreieck $d$ ist überall stetig, also gilt
$S_d(t) = d(t)$ für alle $t$. Wir prüfen das noch an der Stelle $t = \pi$, an der
$d(\pi) = \pi$ ist. Dort ist $\cos\big((2j - 1)\pi\big) = -1$, und mit der Summe
$\frac{\pi^2}{8}$ der Kehrwerte der ungeraden Quadratzahlen folgt

\begin{equation*}
S_d(\pi) = \frac{\pi}{2} + \frac{4}{\pi}\left(1 + \frac{1}{9} + \frac{1}{25} +
\ldots\right) = \frac{\pi}{2} + \frac{4}{\pi} \cdot \frac{\pi^2}{8} = \pi.
\end{equation*}

## Wie schnell werden die Koeffizienten kleiner?

Die Fourierkoeffizienten messen, wie stark die einzelnen Schwingungen in einer
Funktion stecken. Nach ihrer Formel ist $\frac{a_k}{2}$ der Mittelwert von
$f(t)\cos(k\omega t)$ über eine Periode, und ebenso ist $\frac{b_k}{2}$ der
Mittelwert von $f(t)\sin(k\omega t)$. Vergleichen wir die Koeffizienten unserer
Beispiele, so zeigt sich ein Muster. Die Rechteckfunktion $q$ mit den Werten
$\pm 1$ hat $b_k = \frac{4}{k\pi}$ für ungerades $k$, der Sägezahn hat
$|b_k| = \frac{2}{k}$, und beide springen. Das Dreieck hat
$|a_k| = \frac{4}{\pi k^2}$ für ungerades $k$ und ist stetig, hat aber Knicke.
Die Funktion $\sin(t)$ hat überhaupt keine Sprünge und Knicke, und bei ihr ist
$b_1 = 1$ und alle anderen Koeffizienten sind null. Die Abbildung vergleicht $q$
und $d$. Beide beginnen mit demselben Wert $\frac{4}{\pi}$, aber schon bei
$k = 3$ ist der Koeffizient von $q$ dreimal so groß wie der von $d$, bei $k = 9$
neunmal so groß.

```{figure} pics/coefficient_decay.svg
---
name: coefficient_decay
---
Darstellung der Beträge der Fourierkoeffizienten der Rechteckfunktion $q$ und
des Dreiecks $d$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

*Warum hängt das Abklingen mit Sprüngen und Knicken zusammen?* Leiten wir das
Dreieck ab, so erhalten wir auf $(-\pi, 0)$ die Steigung $-1$ und auf $(0, \pi)$
die Steigung $1$. Bis auf die Knickstellen ist also $d' = q$. Dasselbe sehen wir
an den Reihen. Leiten wir die Kosinusreihe des Dreiecks Summand für Summand ab,
so wird aus $-\frac{4}{\pi k^2}\cos(kt)$ der Summand $\frac{4}{\pi k}\sin(kt)$,
und das ist genau die Sinusreihe von $q$. Ableiten multipliziert jeden
Koeffizienten mit $k$. Der Knick des Dreiecks wird dabei zum Sprung von $q$, und
aus $\frac{1}{k^2}$ wird $\frac{1}{k}$. Umgekehrt teilt Integrieren durch $k$,
und jede Glättung lässt die Koeffizienten schneller abklingen.

% <!-- markdownlint-disable MD013 -->

```{admonition} Wie schnell werden die Fourierkoeffizienten kleiner?
:class: note
| Die Funktion ... | Die Koeffizienten werden ... | Beispiel |
| --- | --- | --- |
| hat Sprünge | wie $\frac{1}{k}$ kleiner | Rechteckfunktion, Sägezahn |
| ist stetig, hat aber Knicke | wie $\frac{1}{k^2}$ kleiner | Dreieck |
| ist beliebig oft differenzierbar | schneller als jede Potenz von $\frac{1}{k}$ kleiner | $\sin(t)$ |
```

% <!-- markdownlint-enable MD013 -->

Damit klärt sich auch, warum bei der Rampe die Kosinuskoeffizienten wie
$\frac{1}{k^2}$ und die Sinuskoeffizienten wie $\frac{1}{k}$ kleiner werden. Die
Rampe ist die halbe Summe aus dem stetigen Dreieck und dem springenden Sägezahn.
Der Sprung steckt ganz im ungeraden Anteil, und nur die Sinuskoeffizienten
bekommen ihn zu spüren. Den Extremfall bilden die trigonometrischen Polynome, bei
denen ab einem bestimmten $k$ alle Koeffizienten null sind. Nicht jede Summe
periodischer Funktionen ist aber ein trigonometrisches Polynom. Dreieck und
Sägezahn sind periodisch, und ihre Summe hat unendlich viele Koeffizienten, die
nicht null sind. Für die Praxis heißt das: Je glatter eine Funktion ist, desto
weniger Summanden braucht ihre Fourierreihe für eine gute Näherung.

## Was ist das Gibbssche Phänomen?

Bei der Rechteckfunktion $f$ mit den Werten $0$ und $1$ haben die Partialsummen
kurz hinter dem Sprung bei $t = 0$ den Wert $1$ deutlich überschritten. Rechnen
wir nach, so liegt das Maximum von $p_5$ bei etwa $1.094$, das von $p_{15}$ bei
etwa $1.090$ und das von $p_{45}$ bei etwa $1.090$. *Wird der Überschwinger mit
mehr Summanden nicht kleiner?* Seine Höhe bleibt tatsächlich fast gleich. Er
rückt aber immer näher an die Sprungstelle heran, von $t \approx 0.52$ bei $p_5$
über $t \approx 0.20$ bei $p_{15}$ bis $t \approx 0.07$ bei $p_{45}$, und wird
dabei schmaler. Für $n \to \infty$ nähern sich die Maxima dem Wert $1.0895$. Bei
der Sprunghöhe $1$ sind das etwa $9\,\%$. Kurz vor dem Sprung schießen die
Partialsummen ebenso weit nach unten, bis etwa $-0.09$.

```{figure} pics/gibbs_overshoot.svg
---
name: gibbs_overshoot
---
Darstellung der Rechteckfunktion $f$ und der Partialsummen $p_{15}$ und
$p_{45}$ in der Nähe der Sprungstelle $t = 0$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Dieses Verhalten ist kein Rechenfehler, sondern tritt an jeder Sprungstelle auf.
Eine Partialsumme ist eine endliche Summe stetiger Funktionen und damit selbst
stetig. Sie kann den Sprung deshalb nicht nachbilden, sondern muss steil von
einem Wert zum anderen laufen. Dass sie dabei über das Ziel hinausschießt, folgt
aber nicht schon aus der Stetigkeit. Es ist eine Besonderheit der
Fourier-Partialsummen.

```{admonition} Was ist ... das Gibbssche Phänomen?
:class: note
An einer Sprungstelle der Höhe $\Delta$ schießen die Partialsummen $p_n$ der
Fourierreihe für großes $n$ auf beiden Seiten um etwa $0.09 \cdot \Delta$ über
die Funktion hinaus. Mit wachsendem $n$ rückt der Überschwinger näher an die
Sprungstelle heran und wird schmaler, aber nicht niedriger. Dieses Verhalten
heißt **Gibbssches Phänomen**.
```

Beim Sägezahn ist die Sprunghöhe $\Delta = 2\pi$, denn er springt bei $t = \pi$
von fast $\pi$ auf $-\pi$. Der Überschwinger beträgt also etwa
$0.09 \cdot 2\pi \approx 0.57$, und die Partialsummen erreichen kurz vor der
Sprungstelle Werte bis etwa $\pi + 0.57 \approx 3.7$. Die Rechnung bestätigt das:
Das Maximum von $p_{15}$ liegt bei $3.51$, das von $p_{45}$ bei $3.64$, und die
Maxima nähern sich mit wachsendem $n$ dem Wert $3.70$. Das Dreieck hat keine
Sprünge und deshalb auch keinen Überschwinger.

*Widerspricht der Überschwinger nicht der Konvergenz gegen die Funktion?* Nein,
denn wir halten bei der Konvergenz die Stelle $t$ fest. Für ein festes $t > 0$
rückt der Überschwinger mit wachsendem $n$ irgendwann links an $t$ vorbei auf die
Sprungstelle zu, und danach nähern sich die Werte $p_n(t)$ dem Funktionswert
$f(t) = 1$. In der Nähe der Sprungstelle gibt es aber für jedes $n$ eine Stelle,
an der der Fehler etwa $0.09$ beträgt.

## Zusammenfassung und Ausblick

An Stetigkeitsstellen konvergiert die Fourierreihe gegen den Funktionswert, an
Sprungstellen gegen die Mitte des Sprungs. Wie schnell die Koeffizienten kleiner
werden, hängt von der Glattheit ab. Bei Sprüngen werden sie wie $\frac{1}{k}$
kleiner, bei Knicken wie $\frac{1}{k^2}$, denn Ableiten multipliziert die
Koeffizienten mit $k$. An Sprungstellen schießen die Partialsummen um etwa
$9\,\%$ der Sprunghöhe über, und dieser Überschwinger verschwindet auch für sehr
viele Summanden nicht. Damit kennen wir die wichtigsten Eigenschaften der
Fourierreihen. In den beiden Vertiefungen schreiben wir die Fourierreihe mit der
eulerschen Formel aus Kapitel 12.1 komplex auf und setzen eine periodische
Störfunktion in eine DGL 2. Ordnung ein. *Welche ihrer Schwingungen kann dann
eine Resonanz auslösen?*
