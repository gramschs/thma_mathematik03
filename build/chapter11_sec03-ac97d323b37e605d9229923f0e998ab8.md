---
authors:
  - name: Simone Gramsch
---

# 11.3 Die charakteristische Gleichung

In Kapitel 11.2 haben wir gesehen, dass zwei linear unabhängige Lösungen alle
Lösungen einer homogenen linearen DGL 2. Ordnung erzeugen. Die beiden Lösungen
$e^{-x}$ und $e^{-2x}$ von $y'' + 3y' + 2y = 0$ waren uns dabei aber vorgegeben.
In diesem Kapitel finden wir sie selbst, und zwar mit demselben Ansatz, der in
Kapitel 9.3 die DGL 1. Ordnung gelöst hat. Er führt auf eine quadratische
Gleichung, deren Nullstellen das Fundamentalsystem festlegen. Im Maschinenbau
entscheiden diese Nullstellen darüber, ob ein System nach einer Störung
schwingt, langsam in seine Ruhelage zurückkriecht oder sich immer weiter von
ihr entfernt.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können mit dem **Exponentialansatz** $y = e^{\lambda x}$ die
  **charakteristische Gleichung** $\lambda^2 + a\,\lambda + b = 0$ einer
  homogenen linearen DGL 2. Ordnung aufstellen.
* [ ] Sie können die Nullstellen der charakteristischen Gleichung berechnen
  und anhand der Diskriminante $D = \frac{a^2}{4} - b$ die Fälle unterscheiden.
* [ ] Sie können für zwei verschiedene reelle Nullstellen $\lambda_1$,
  $\lambda_2$ das Fundamentalsystem $e^{\lambda_1 x}$, $e^{\lambda_2 x}$
  angeben.
* [ ] Sie können für eine doppelte Nullstelle $\lambda$ das Fundamentalsystem
  $e^{\lambda x}$, $x\,e^{\lambda x}$ angeben.
* [ ] Sie können in beiden Fällen ein Anfangswertproblem lösen.
```

## Wie führt der Exponentialansatz auf eine quadratische Gleichung?

Die homogene DGL $y' + a\,y = 0$ hat die Lösung $e^{-ax}$. Der Grund ist,
dass die Ableitung einer Exponentialfunktion ein Vielfaches der Funktion selbst
ist. Das gilt auch für die zweite Ableitung,
und deshalb setzen wir für $y'' + 3y' + 2y = 0$ eine Exponentialfunktion
$y = e^{\lambda x}$ an, deren Exponent $\lambda$ noch offen ist. Mit
$y' = \lambda\,e^{\lambda x}$ und $y'' = \lambda^2\,e^{\lambda x}$ wird die
linke Seite der DGL zu

\begin{equation*}
\lambda^2\,e^{\lambda x} + 3\lambda\,e^{\lambda x} + 2\,e^{\lambda x}
= \big(\lambda^2 + 3\lambda + 2\big)\,e^{\lambda x}.
\end{equation*}

Die Exponentialfunktion wird nie null. Das Produkt ist also genau dann für alle
$x$ null, wenn die Klammer null ist:

\begin{equation*}
\lambda^2 + 3\lambda + 2 = 0
\quad\Rightarrow\quad
(\lambda + 1)(\lambda + 2) = 0
\quad\Rightarrow\quad
\lambda_1 = -1, \quad \lambda_2 = -2.
\end{equation*}

Damit ist das Rätsel gelöst. Die beiden Lösungen $e^{-x}$ und
$e^{-2x}$ sind genau die Exponentialfunktionen, deren Exponenten die
quadratische Gleichung erfüllen. Aus der DGL ist eine Gleichung für eine Zahl
geworden, die wir mit der Schulmathematik lösen können.

```{admonition} Was ist ... die charakteristische Gleichung?
:class: note
Setzen wir $y = e^{\lambda x}$ in die homogene DGL $y'' + a\,y' + b\,y = 0$ ein,
erhalten wir $\big(\lambda^2 + a\,\lambda + b\big)\,e^{\lambda x} = 0$. Die
Gleichung

\begin{equation*}
\lambda^2 + a\,\lambda + b = 0
\end{equation*}

heißt **charakteristische Gleichung** der DGL, ihre linke Seite
$p(\lambda) = \lambda^2 + a\,\lambda + b$ heißt **charakteristisches Polynom**.
Die Funktion $e^{\lambda x}$ ist genau dann eine Lösung der DGL, wenn
$p(\lambda) = 0$ ist.
```

Die charakteristische Gleichung lesen wir direkt an der DGL ab. Aus $y''$ wird
$\lambda^2$, aus $y'$ wird $\lambda$, und aus $y$ wird die Zahl $1$. Den Term
mit $y$ dürfen wir dabei nicht vergessen, denn er liefert die Konstante $b$.
Bei einer inhomogenen DGL stellen wir die charakteristische Gleichung für die
zugehörige homogene DGL auf. Für $y'' + 3y' + 2y = 4$ ist das wieder
$\lambda^2 + 3\lambda + 2 = 0$, die Störfunktion kommt darin nicht vor.

Der Name erinnert an Kapitel 6.2, und das ist kein Zufall. Fassen wir $y$ und
$y'$ zu einem Vektor zusammen, so beschreibt die DGL, wie sich dieser Vektor
ändert. Die Ableitung von $y$ ist $y'$, und die Ableitung von $y'$ ist nach der
DGL $y'' = -2y - 3y'$. Beides zusammen ist das Produkt der Matrix

\begin{equation*}
\mathbf{A} = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix}
\end{equation*}

mit dem Vektor $(y, y')^{\top}$. Ihr charakteristisches Polynom ist
$\det(\mathbf{A} - \lambda\mathbf{E}) = (-\lambda)(-3 - \lambda) + 2 =
\lambda^2 + 3\lambda + 2$, also genau das Polynom der DGL. Deshalb heißen die
Nullstellen $\lambda_1$ und $\lambda_2$ auch Eigenwerte der DGL, genauer sind
es die Eigenwerte der Matrix $\mathbf{A}$. Sogar die
Eigenvektoren tauchen auf. Zum Eigenwert $-1$ gehört $(1, -1)^{\top}$, und das
sind die Werte $y(0) = 1$ und $y'(0) = -1$ der Lösung $e^{-x}$. Mehr dazu sehen
wir in Vorlesungen, die Systeme von DGL behandeln, etwa in der
Regelungstechnik.

Für beliebige Koeffizienten lösen wir die charakteristische Gleichung mit der
$pq$-Formel. Mit der Diskriminante $D = \frac{a^2}{4} - b$ ergibt sich

\begin{equation*}
\lambda_{1,2} = -\frac{a}{2} \pm \sqrt{D}.
\end{equation*}

Für unser Beispiel ist $D = \frac{9}{4} - 2 = \frac{1}{4}$, also
$\lambda_{1,2} = -\frac{3}{2} \pm \frac{1}{2}$, und das sind wieder $-1$ und
$-2$. Je nach Vorzeichen von $D$ gibt es drei Fälle. Für $D > 0$ gibt es zwei
verschiedene reelle Nullstellen, für $D = 0$ eine doppelte. Für $D < 0$ gibt es
keine reelle Nullstelle, etwa bei $y'' + 9y = 0$ mit $\lambda^2 = -9$. Diesen
Fall heben wir uns für die Schwingungen auf.

## Was liefern zwei verschiedene reelle Nullstellen?

Ist $D > 0$, erhalten wir zwei verschiedene reelle Nullstellen
$\lambda_1 \neq \lambda_2$ und damit zwei Lösungen $e^{\lambda_1 x}$ und
$e^{\lambda_2 x}$. *Bilden sie immer ein Fundamentalsystem?* Wir prüfen das mit
der Wronski-Determinante:

\begin{equation*}
W\big(e^{\lambda_1 x}, e^{\lambda_2 x}\big)
= e^{\lambda_1 x} \cdot \lambda_2\,e^{\lambda_2 x} -
e^{\lambda_2 x} \cdot \lambda_1\,e^{\lambda_1 x}
= (\lambda_2 - \lambda_1)\,e^{(\lambda_1 + \lambda_2)\,x}.
\end{equation*}

Der erste Faktor ist ungleich null, weil die Nullstellen verschieden sind, und
der zweite ist als Exponentialfunktion positiv. Die beiden Lösungen sind also
immer linear unabhängig. Für unser Beispiel ergibt die Formel
$W = (-2 + 1)\,e^{-3x} = -e^{-3x}$, wie wir es schon direkt ausgerechnet
haben.

```{admonition} Welches Fundamentalsystem gehört zu zwei reellen Nullstellen?
:class: note
Hat die charakteristische Gleichung zwei verschiedene reelle Nullstellen
$\lambda_1 \neq \lambda_2$, also $D > 0$, so bilden $e^{\lambda_1 x}$ und
$e^{\lambda_2 x}$ ein Fundamentalsystem. Die allgemeine Lösung der homogenen
DGL lautet

\begin{equation*}
y_h = C_1\,e^{\lambda_1 x} + C_2\,e^{\lambda_2 x}, \qquad
C_1, C_2 \in \mathbb{R}.
\end{equation*}
```

Als zweites Beispiel lösen wir das Anfangswertproblem

\begin{equation*}
2y'' - 2y' - 4y = 0, \qquad y(0) = 3, \qquad y'(0) = 0.
\end{equation*}

Vor $y''$ steht die Zahl $2$, die charakteristische Gleichung lautet also
zunächst $2\lambda^2 - 2\lambda - 4 = 0$. Teilen durch $2$ ändert die
Nullstellen nicht und ergibt $\lambda^2 - \lambda - 2 = 0$ mit $a = -1$ und
$b = -2$. Die Diskriminante ist $D = \frac{1}{4} + 2 = \frac{9}{4} > 0$, und
die Nullstellen sind $\lambda_{1,2} = \frac{1}{2} \pm \frac{3}{2}$, also
$\lambda_1 = 2$ und $\lambda_2 = -1$. Die allgemeine Lösung lautet

\begin{equation*}
y = C_1\,e^{2x} + C_2\,e^{-x}, \qquad C_1, C_2 \in \mathbb{R}.
\end{equation*}

Mit $y' = 2C_1\,e^{2x} - C_2\,e^{-x}$ führen die Anfangswerte auf das
Gleichungssystem $C_1 + C_2 = 3$ und $2C_1 - C_2 = 0$. Addieren ergibt
$3C_1 = 3$, also $C_1 = 1$ und $C_2 = 2$. Die spezielle Lösung ist

\begin{equation*}
y = e^{2x} + 2e^{-x}.
\end{equation*}

Zur Probe ist $y(0) = 1 + 2 = 3$ und $y'(0) = 2 - 2 = 0$. Mit
$y' = 2e^{2x} - 2e^{-x}$ und $y'' = 4e^{2x} + 2e^{-x}$ ist außerdem
$2y'' - 2y' - 4y = (8 - 4 - 4)\,e^{2x} + (4 + 4 - 8)\,e^{-x} = 0$. Anders als in
unserem durchgehenden Beispiel wächst diese Lösung über alle Grenzen, weil die
Nullstelle $\lambda_1 = 2$ positiv ist. Sind dagegen beide Nullstellen negativ
wie bei $y'' + 3y' + 2y = 0$, klingt jede Lösung ab, ohne zu schwingen. In der
Schwingungslehre heißt dieser Fall **Kriechfall**.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Allgemeine Lösung der homogenen linearen DGL 2. Ordnung" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/ofiDXMH428k?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Allgemeine Lösung der homogenen linearen DGL 2. Ordnung mit konstanten Koeffizienten"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Was tun bei einer doppelten Nullstelle?

Wir ändern unser Beispiel ein wenig und betrachten $y'' + 2y' + y = 0$. Die
charakteristische Gleichung lautet

\begin{equation*}
\lambda^2 + 2\lambda + 1 = (\lambda + 1)^2 = 0,
\end{equation*}

die Diskriminante ist $D = 1 - 1 = 0$, und es gibt nur die doppelte Nullstelle
$\lambda = -1$. Der Exponentialansatz liefert damit nur die eine Lösung
$e^{-x}$. Für ein Fundamentalsystem brauchen wir aber zwei linear unabhängige
Lösungen. *Woher bekommen wir die zweite?* Eine ähnliche Lage kennen wir vom
Resonanzfall bei den DGL 1. Ordnung. Bei $y' + 3y = e^{-3x}$ steckte die
Störfunktion schon in der homogenen Lösung, und der Ansatz $C\,e^{-3x}$
versagte. Geholfen hat ein zusätzlicher
Faktor $x$. Wir probieren das auch hier und setzen $y = x\,e^{-x}$ an. Mit der
Produktregel ist

\begin{equation*}
y' = (1 - x)\,e^{-x}, \qquad y'' = (x - 2)\,e^{-x},
\end{equation*}

und eingesetzt ergibt sich

\begin{equation*}
y'' + 2y' + y = \big((x - 2) + 2(1 - x) + x\big)\,e^{-x} = 0.
\end{equation*}

Die Funktion $x\,e^{-x}$ ist also tatsächlich eine Lösung. *Klappt das bei jeder
doppelten Nullstelle?* Eine doppelte Nullstelle gibt es nur für
$D = 0$, und sie ist dann $\lambda = -\frac{a}{2}$, also $2\lambda + a = 0$.
Für $y = x\,e^{\lambda x}$ ist $y' = (1 + \lambda x)\,e^{\lambda x}$ und
$y'' = (2\lambda + \lambda^2 x)\,e^{\lambda x}$. Sortieren wir nach Termen mit
und ohne $x$, wird die linke Seite der DGL zu

% <!-- markdownlint-disable -->

\begin{equation*}
y'' + a\,y' + b\,y
= \Big(\underbrace{\big(\lambda^2 + a\,\lambda + b\big)}_{=\,0}\,x
+ \underbrace{(2\lambda + a)}_{=\,0}\Big)\,e^{\lambda x} = 0.
\end{equation*}

% <!-- markdownlint-enable -->

Die erste Klammer ist null, weil $\lambda$ die charakteristische Gleichung
löst, die zweite, weil $\lambda$ doppelte Nullstelle ist. Die
Wronski-Determinante der beiden Lösungen ist

\begin{equation*}
W\big(e^{\lambda x}, x\,e^{\lambda x}\big)
= e^{\lambda x} \cdot (1 + \lambda x)\,e^{\lambda x} -
x\,e^{\lambda x} \cdot \lambda\,e^{\lambda x}
= e^{2\lambda x} \neq 0,
\end{equation*}

sie sind also linear unabhängig.

```{admonition} Welches Fundamentalsystem gehört zu einer doppelten Nullstelle?
:class: note
Hat die charakteristische Gleichung die doppelte Nullstelle
$\lambda = -\frac{a}{2}$, also $D = 0$, so bilden $e^{\lambda x}$ und
$x\,e^{\lambda x}$ ein Fundamentalsystem. Die allgemeine Lösung der homogenen
DGL lautet

\begin{equation*}
y_h = C_1\,e^{\lambda x} + C_2\,x\,e^{\lambda x}
= (C_1 + C_2\,x)\,e^{\lambda x}, \qquad C_1, C_2 \in \mathbb{R}.
\end{equation*}
```

Für $y'' + 2y' + y = 0$ ist die allgemeine Lösung also
$y = (C_1 + C_2\,x)\,e^{-x}$. Wir stellen dieselben Anfangswerte wie beim
durchgehenden Beispiel, nämlich $y(0) = 1$ und $y'(0) = 0$. Die Ableitung ist
$y' = (C_2 - C_1 - C_2\,x)\,e^{-x}$, und bei $x = 0$ erhalten wir $C_1 = 1$ und
$C_2 - C_1 = 0$, also $C_2 = 1$. Die spezielle Lösung lautet

\begin{equation*}
y = (1 + x)\,e^{-x}.
\end{equation*}

Zur Probe ist $y(0) = 1$, und mit $y' = -x\,e^{-x}$ ist $y'(0) = 0$. Auch diese
Lösung fällt vom Startwert $1$ auf null ab, ohne zu schwingen. Allgemein klingt
bei $\lambda < 0$ jede Lösung $(C_1 + C_2\,x)\,e^{\lambda x}$ ab, weil die
Exponentialfunktion schneller gegen null geht, als der Faktor $C_1 + C_2\,x$
wächst, und sie wechselt höchstens einmal das Vorzeichen. Ist $\lambda < 0$,
klingen also alle Lösungen ab, liegt der Fall $D = 0$ genau an der Grenze zu
den Schwingungen und heißt in der Schwingungslehre **aperiodischer
Grenzfall**. Die folgende Tabelle fasst die
Fälle zusammen.

% <!-- markdownlint-disable MD013 -->

| Diskriminante $D = \frac{a^2}{4} - b$ | Nullstellen | Fundamentalsystem | Beispiel |
| --- | --- | --- | --- |
| $D > 0$ | $\lambda_1 \neq \lambda_2$ reell | $e^{\lambda_1 x}$, $e^{\lambda_2 x}$ | $y'' + 3y' + 2y = 0$: $e^{-x}$, $e^{-2x}$ |
| $D = 0$ | $\lambda = -\frac{a}{2}$ doppelt | $e^{\lambda x}$, $x\,e^{\lambda x}$ | $y'' + 2y' + y = 0$: $e^{-x}$, $x\,e^{-x}$ |
| $D < 0$ | keine reellen | folgt bei den Schwingungen | $y'' + 9y = 0$ |

% <!-- markdownlint-enable MD013 -->

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Homogene Differentialgleichung 2. Ordnung, doppelte Nullstelle" von lernflix
<iframe width="927" height="521"
src="https://www.youtube.com/embed/d8DJ4UkQMnQ?list=PLjVetqThgyWUzbQ8KdoaCGLwT7F2LUIVA"
title="Wie löse ich eine homogene Differentialgleichung 2.Ordnung? | doppelte homogene Lösung | DGL"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Zusammenfassung und Ausblick

Der Exponentialansatz $y = e^{\lambda x}$ verwandelt die homogene DGL
$y'' + a\,y' + b\,y = 0$ in die charakteristische Gleichung
$\lambda^2 + a\,\lambda + b = 0$, deren Polynom wir als charakteristisches
Polynom einer Matrix wiedererkennen. Bei zwei verschiedenen
reellen Nullstellen bilden $e^{\lambda_1 x}$ und $e^{\lambda_2 x}$ ein
Fundamentalsystem, bei einer doppelten Nullstelle $e^{\lambda x}$ und
$x\,e^{\lambda x}$. Für $y'' + 3y' + 2y = 0$ haben wir so die Lösungen
$e^{-x}$ und $e^{-2x}$ hergeleitet, und für
$y'' + 2y' + y = 0$ mit $y(0) = 1$, $y'(0) = 0$ ergibt sich $(1 + x)\,e^{-x}$.
Offen ist der Fall $D < 0$, etwa bei $y'' + 2y' + 5y = 0$. In Kapitel 12.1
rechnen wir dort mit komplexen Nullstellen $\lambda = -1 \pm 2i$ und erhalten
reelle Lösungen, die schwingen. Damit lösen wir dann auch $y'' + 9y = 0$, ohne
raten zu müssen.
