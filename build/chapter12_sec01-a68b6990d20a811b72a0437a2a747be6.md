---
authors:
  - name: Simone Gramsch
---

# 12.1 Komplexe Nullstellen

In Kapitel 11.3 hat uns die charakteristische Gleichung in zwei Fällen ein
Fundamentalsystem geliefert, bei zwei verschiedenen reellen Nullstellen und bei
einer doppelten. Alle Lösungen, die wir dabei gefunden haben, klingen ab oder
wachsen, aber keine von ihnen schwingt. Offen ist der Fall einer negativen
Diskriminante, in dem die quadratische Gleichung keine reelle Lösung hat. In
diesem Kapitel rechnen wir dort mit komplexen Zahlen und gewinnen daraus reelle
Lösungen mit Kosinus und Sinus. Im Maschinenbau beschreiben sie Systeme, die
nach einer Störung hin und her schwingen, etwa eine angestoßene Blattfeder.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können für eine negative Diskriminante die **konjugiert komplexen**
  Nullstellen $\lambda_{1,2} = -\alpha \pm i\,\omega_0$ der charakteristischen
  Gleichung berechnen.
* [ ] Sie können mit der **eulerschen Formel** $e^{i\varphi} = \cos(\varphi) +
  i\sin(\varphi)$ eine komplexe Exponentialfunktion in Kosinus und Sinus
  zerlegen.
* [ ] Sie können für $D < 0$ das reelle Fundamentalsystem
  $e^{-\alpha x}\cos(\omega_0 x)$, $e^{-\alpha x}\sin(\omega_0 x)$ angeben und
  damit ein Anfangswertproblem lösen.
* [ ] Sie können anhand der Diskriminante entscheiden, welches
  Fundamentalsystem zu einer homogenen DGL gehört.
```

## Was passiert bei negativer Diskriminante?

Als durchgehendes Beispiel betrachten wir in diesem Kapitel die homogene DGL

\begin{equation*}
y'' + 2y' + 5y = 0.
\end{equation*}

Der Exponentialansatz $y = e^{\lambda x}$ führt wie bisher auf die
charakteristische Gleichung $\lambda^2 + 2\lambda + 5 = 0$. Mit $a = 2$ und
$b = 5$ ist die Diskriminante $D = \frac{a^2}{4} - b = 1 - 5 = -4$, also
negativ. *Ist hier Schluss?* In den reellen Zahlen schon, denn keine reelle
Zahl hat ein negatives Quadrat. Aus Mathematik 1 kennen wir aber die komplexen
Zahlen. Die imaginäre Einheit $i$ ist durch $i^2 = -1$ festgelegt, und damit
hat auch $-4$ eine Wurzel, nämlich $2i$, denn $(2i)^2 = 4i^2 = -4$. Die
$pq$-Formel liefert

\begin{equation*}
\lambda_{1,2} = -1 \pm \sqrt{-4} = -1 \pm 2i.
\end{equation*}

Eine komplexe Zahl $z = p + i\,q$ mit reellen Zahlen $p$ und $q$ hat den
Realteil $p$ und den Imaginärteil $q$. Unsere beiden Nullstellen haben denselben
Realteil $-1$ und die Imaginärteile $2$ und $-2$. Zwei komplexe Zahlen, die sich
nur im Vorzeichen des Imaginärteils unterscheiden, heißen **konjugiert
komplex**. Bei einer quadratischen Gleichung mit reellen Koeffizienten treten
komplexe Nullstellen immer als konjugiert komplexes Paar auf, denn sie
entstehen durch das $\pm$ vor derselben Wurzel. Allgemein ist für $D < 0$

\begin{equation*}
\lambda_{1,2} = -\frac{a}{2} \pm i\,\sqrt{b - \frac{a^2}{4}}
= -\alpha \pm i\,\omega_0
\quad\text{mit}\quad
\alpha = \frac{a}{2}, \quad \omega_0 = \sqrt{b - \frac{a^2}{4}}.
\end{equation*}

Unter der Wurzel steht $-D > 0$, deshalb ist $\omega_0$ eine positive reelle
Zahl. Für unser Beispiel ist $\alpha = 1$ und $\omega_0 = \sqrt{5 - 1} = 2$.

Formal liefert der Exponentialansatz damit die beiden Funktionen
$e^{(-1 + 2i)\,x}$ und $e^{(-1 - 2i)\,x}$. *Aber was bedeutet eine
Exponentialfunktion mit komplexem Exponenten?* Mit dem Potenzgesetz zerlegen wir
sie in $e^{-x} \cdot e^{\pm 2ix}$. Der erste Faktor ist eine gewöhnliche reelle
Funktion. Für den zweiten Faktor brauchen wir eine Formel, die wir ebenfalls
aus Mathematik 1 kennen.

```{admonition} Was ist ... die eulersche Formel?
:class: note
Für jede reelle Zahl $\varphi$ gilt die **eulersche Formel**

\begin{equation*}
e^{i\varphi} = \cos(\varphi) + i\sin(\varphi).
\end{equation*}

Weil der Kosinus gerade und der Sinus ungerade ist, folgt daraus
$e^{-i\varphi} = \cos(\varphi) - i\sin(\varphi)$.
```

Wir setzen $\varphi = 2x$ ein und erhalten für die beiden Funktionen aus dem
Exponentialansatz

\begin{equation*}
e^{(-1 \pm 2i)\,x} = e^{-x}\,\big(\cos(2x) \pm i\sin(2x)\big).
\end{equation*}

Ihr Realteil ist $e^{-x}\cos(2x)$, ihr Imaginärteil $\pm e^{-x}\sin(2x)$. Damit
können wir auch prüfen, ob die Ableitungsregel $\big(e^{\lambda x}\big)' =
\lambda\,e^{\lambda x}$ für komplexe $\lambda$ gilt, auf der der
Exponentialansatz beruht. Leiten wir $e^{2ix} = \cos(2x) + i\sin(2x)$ ab, so
ergibt sich $-2\sin(2x) + 2i\cos(2x) = 2i\,\big(\cos(2x) + i\sin(2x)\big) =
2i\,e^{2ix}$. Die Regel gilt also, und beide Funktionen lösen die DGL. Allerdings
nehmen sie komplexe Werte an, und eine Auslenkung oder eine Temperatur ist immer
eine reelle Zahl.

## Wie wird aus komplexen Lösungen ein reelles Fundamentalsystem?

Wir kürzen die beiden komplexen Lösungen mit $u = e^{(-1 + 2i)\,x}$ und
$v = e^{(-1 - 2i)\,x}$ ab. Sie unterscheiden sich nur im Vorzeichen vor
$i\,e^{-x}\sin(2x)$. Addieren wir sie, fällt der Sinus weg, und subtrahieren
wir sie, fällt der Kosinus weg:

\begin{equation*}
u + v = 2\,e^{-x}\cos(2x), \qquad u - v = 2i\,e^{-x}\sin(2x).
\end{equation*}

Das Superpositionsprinzip gilt auch für komplexe Konstanten, denn ein
konstanter Faktor bleibt beim Ableiten erhalten, ob er reell ist oder nicht.
Deshalb sind auch

\begin{equation*}
y_1 = \frac{1}{2}\,(u + v) = e^{-x}\cos(2x)
\quad\text{und}\quad
y_2 = \frac{1}{2i}\,(u - v) = e^{-x}\sin(2x)
\end{equation*}

Lösungen der DGL, und diese beiden sind reell. Zur Sicherheit prüfen wir $y_1$
ohne komplexe Zahlen. Mit der Produktregel ist

\begin{equation*}
y_1' = e^{-x}\,\big({-\cos(2x)} - 2\sin(2x)\big), \qquad
y_1'' = e^{-x}\,\big({-3\cos(2x)} + 4\sin(2x)\big),
\end{equation*}

und in $y_1'' + 2y_1' + 5y_1$ heben sich die Kosinusterme wegen $-3 - 2 + 5 = 0$
und die Sinusterme wegen $4 - 4 = 0$ auf. Mit
$y_2' = e^{-x}\,\big(2\cos(2x) - \sin(2x)\big)$ ist die Wronski-Determinante

\begin{align*}
W(y_1, y_2)
&= e^{-2x}\,\Big(\cos(2x)\,\big(2\cos(2x) - \sin(2x)\big) +
\sin(2x)\,\big(\cos(2x) + 2\sin(2x)\big)\Big) \\
&= 2\,e^{-2x}\,\big(\cos^2(2x) + \sin^2(2x)\big) = 2\,e^{-2x} \neq 0.
\end{align*}

Die beiden reellen Lösungen sind also linear unabhängig und bilden ein
Fundamentalsystem. Im Sinne der linearen Algebra haben wir nur die Basis
gewechselt. Die neuen Lösungen $y_1$ und $y_2$ sind Linearkombinationen der
alten Lösungen $u$ und $v$, allerdings mit den komplexen Koeffizienten
$\frac{1}{2}$ und $\frac{1}{2i}$. Dieselbe Rechnung gelingt für beliebige
Koeffizienten mit negativer Diskriminante.

```{admonition} Welches Fundamentalsystem gehört zu komplexen Nullstellen?
:class: note
Hat die charakteristische Gleichung die konjugiert komplexen Nullstellen
$\lambda_{1,2} = -\alpha \pm i\,\omega_0$ mit $\alpha = \frac{a}{2}$ und
$\omega_0 = \sqrt{b - \frac{a^2}{4}}$, also $D < 0$, so bilden
$e^{-\alpha x}\cos(\omega_0 x)$ und $e^{-\alpha x}\sin(\omega_0 x)$ ein
Fundamentalsystem. Die allgemeine Lösung der homogenen DGL lautet

\begin{equation*}
y_h = e^{-\alpha x}\,\big(C_1\cos(\omega_0 x) + C_2\sin(\omega_0 x)\big),
\qquad C_1, C_2 \in \mathbb{R}.
\end{equation*}
```

Die Wronski-Determinante ist allgemein $\omega_0\,e^{-2\alpha x}$, und sie ist
wegen $\omega_0 > 0$ nirgends null. Für unser Beispiel lösen wir das
Anfangswertproblem mit $y(0) = 1$ und $y'(0) = 0$, also mit denselben
Anfangswerten wie bei $y'' + 3y' + 2y = 0$. Aus
$y = e^{-x}\,\big(C_1\cos(2x) + C_2\sin(2x)\big)$ folgt mit der Produktregel

\begin{equation*}
y' = e^{-x}\,\big((2C_2 - C_1)\cos(2x) - (2C_1 + C_2)\sin(2x)\big).
\end{equation*}

Bei $x = 0$ ist $\cos(0) = 1$ und $\sin(0) = 0$. Die Anfangswerte liefern also
$C_1 = 1$ und $2C_2 - C_1 = 0$, und damit ist $C_2 = \frac{1}{2}$. Die spezielle
Lösung lautet

\begin{equation*}
y = e^{-x}\,\Big(\cos(2x) + \frac{1}{2}\sin(2x)\Big).
\end{equation*}

Zur Probe ist $y(0) = 1$ und $y'(0) = 2 \cdot \frac{1}{2} - 1 = 0$. Auch die
DGL $y'' + 9y = 0$ aus Kapitel 8.2 können wir jetzt lösen, ohne zu raten. Mit
$a = 0$ und $b = 9$ lautet die charakteristische Gleichung $\lambda^2 + 9 = 0$,
und ihre Nullstellen sind $\lambda_{1,2} = \pm 3i$. Es ist also $\alpha = 0$ und
$\omega_0 = 3$, der Faktor $e^{-\alpha x}$ ist konstant eins, und das
Fundamentalsystem besteht aus $\cos(3x)$ und $\sin(3x)$.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Homogene Differentialgleichung 2. Ordnung, komplexe Nullstellen" von lernflix
<iframe width="927" height="521" src="https://www.youtube.com/embed/HbHhHP9domY"
title="Wie löse ich eine homogene Differentialgleichung 2. Ordnung? | komplexe homogene Lösung | DGL"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

```{dropdown} Video "Allgemeine Lösung der homogenen linearen DGL 2. Ordnung (Teil 2)" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/kAshQrZljU4?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Allgemeine Lösungen der homogenen linearen DGL 2. Ordnung mit konstanten Koeffizienten - Teil 2"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Welches Fundamentalsystem gehört zu welcher Diskriminante?

Damit haben wir für jedes Vorzeichen der Diskriminante ein Fundamentalsystem
gefunden. Für den Vergleich der drei Fälle stellen wir jeweils dieselben
Anfangswerte $y(0) = 1$ und $y'(0) = 0$. Für $y'' + 3y' + 2y = 0$ mit $D > 0$
ergab sich $2e^{-x} - e^{-2x}$, für $y'' + 2y' + y = 0$ mit $D = 0$ ergab sich
$(1 + x)\,e^{-x}$, und für unser Beispiel mit $D < 0$ haben wir gerade
$e^{-x}\,\big(\cos(2x) + \frac{1}{2}\sin(2x)\big)$ berechnet. Die Abbildung
zeigt die drei speziellen Lösungen.

```{figure} pics/solutions_three_cases.svg
---
name: solutions_three_cases
---
Darstellung der speziellen Lösungen mit $y(0) = 1$, $y'(0) = 0$ für
$D > 0$, $D = 0$ und $D < 0$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Die ersten beiden Lösungen fallen vom Startwert $1$ auf null ab, ohne das
Vorzeichen zu wechseln. Die dritte Lösung dagegen pendelt um die Null hin und
her, und ihre Ausschläge werden immer kleiner. *Woran liegt das?* Der Faktor
$\cos(2x) + \frac{1}{2}\sin(2x)$ wechselt immer wieder das Vorzeichen, und der
Faktor $e^{-x}$ drückt die Ausschläge zusammen. Allgemein legt $\omega_0$ fest,
wie schnell die Lösung schwingt, und $\alpha$ legt fest, wie schnell die
Ausschläge kleiner werden. Ist $\alpha > 0$, klingt die Schwingung ab, ist
$\alpha = 0$ wie bei $y'' + 9y = 0$, bleiben die Ausschläge gleich groß, und ist
$\alpha < 0$, wachsen sie. Weil hier Lösungen schwingen, heißt der Fall $D < 0$
in der Schwingungslehre **Schwingfall**.

% <!-- markdownlint-disable MD013 -->

```{admonition} Welches Fundamentalsystem gehört zu welcher Diskriminante?
:class: note
Für die homogene DGL $y'' + a\,y' + b\,y = 0$ mit der Diskriminante
$D = \frac{a^2}{4} - b$ der charakteristischen Gleichung gilt:

| Diskriminante | Nullstellen | Fundamentalsystem |
| --- | --- | --- |
| $D > 0$ | $\lambda_1 \neq \lambda_2$ reell | $e^{\lambda_1 x}$, $e^{\lambda_2 x}$ |
| $D = 0$ | $\lambda = -\frac{a}{2}$ doppelt | $e^{\lambda x}$, $x\,e^{\lambda x}$ |
| $D < 0$ | $-\alpha \pm i\,\omega_0$ | $e^{-\alpha x}\cos(\omega_0 x)$, $e^{-\alpha x}\sin(\omega_0 x)$ |
```

% <!-- markdownlint-enable MD013 -->

Als Anwendung bestimmen wir das Fundamentalsystem von $y'' - 4y' + 13y = 0$.
Hier ist $a = -4$ und $b = 13$, also $D = 4 - 13 = -9 < 0$, und wir sind im
Schwingfall. Mit $\alpha = \frac{a}{2} = -2$ und $\omega_0 = \sqrt{9} = 3$ sind
die Nullstellen $\lambda_{1,2} = 2 \pm 3i$, und das Fundamentalsystem besteht
aus $e^{2x}\cos(3x)$ und $e^{2x}\sin(3x)$. Zur Probe setzen wir $2 + 3i$ in die
charakteristische Gleichung ein. Mit $(2 + 3i)^2 = 4 + 12i - 9 = -5 + 12i$ ist
$-5 + 12i - 8 - 12i + 13 = 0$. Weil $\alpha$ negativ ist, schwingen diese
Lösungen mit immer größeren Ausschlägen.

Zum Schluss lösen wir eine Ankündigung aus Kapitel 6.2 ein. Zu
$y'' + 2y' + 5y = 0$ gehört wie bei den reellen Nullstellen die Matrix

\begin{equation*}
\mathbf{A} = \begin{pmatrix} 0 & 1 \\ -5 & -2 \end{pmatrix}
\end{equation*}

mit dem charakteristischen Polynom $\lambda^2 + 2\lambda + 5$. Sie hat also
keine reellen Eigenwerte, sondern die komplexen Eigenwerte $-1 \pm 2i$. Auch
eine Drehung hatte keine reellen Eigenwerte, und das passt zusammen. Bei einer
Schwingung dreht sich der Vektor $(y, y')^{\top}$ immer wieder um den Ursprung,
und wegen des Faktors $e^{-x}$ geht seine Länge auf lange Sicht gegen null.
Zwischendurch kann sie aber auch kurz zunehmen. Komplexe Eigenwerte stehen
also für Drehungen, und bei einer DGL stehen sie für Schwingungen.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Lineare DGL 2. Ordnung, Fallunterscheidung" von Mathe mit Nina
<iframe width="927" height="521" src="https://www.youtube.com/embed/MZxec3G6AUI"
title="Lineare DGL 2. Ordnung - homogene Lösung Fallunterscheidung - schnell und einfach erklärt"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Zusammenfassung und Ausblick

Ist die Diskriminante negativ, hat die charakteristische Gleichung die
konjugiert komplexen Nullstellen $-\alpha \pm i\,\omega_0$. Mit der eulerschen
Formel zerlegen wir die komplexen Lösungen in Real- und Imaginärteil, und
Summe und Differenz liefern das reelle Fundamentalsystem
$e^{-\alpha x}\cos(\omega_0 x)$, $e^{-\alpha x}\sin(\omega_0 x)$. Für
$y'' + 2y' + 5y = 0$ mit $y(0) = 1$, $y'(0) = 0$ ist die Lösung
$e^{-x}\,\big(\cos(2x) + \frac{1}{2}\sin(2x)\big)$, eine Schwingung mit
abnehmenden Ausschlägen. Damit können wir jede homogene lineare DGL 2. Ordnung
mit konstanten Koeffizienten lösen. In Kapitel 12.2 kommt eine Störfunktion
hinzu, und wir übertragen den Ansatz vom Typ der rechten Seite auf die DGL
2. Ordnung. Spannend wird es in Kapitel 12.3, wenn die Störfunktion selbst wie
$\cos(\omega_0 x)$ oder $\sin(\omega_0 x)$ schwingt.
