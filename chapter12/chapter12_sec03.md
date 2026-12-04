---
authors:
  - name: Simone Gramsch
---

# 12.3 Resonanz

In Kapitel 12.2 haben wir partikuläre Lösungen mit dem Ansatz vom Typ der
rechten Seite bestimmt. Die Tabelle der Ansätze hatte allerdings
Voraussetzungen, und die waren in allen Beispielen erfüllt. In diesem Kapitel
sehen wir, was passiert, wenn ein Teil des Ansatzes schon die homogene DGL löst.
Wie bei den DGL 1. Ordnung hilft dann ein zusätzlicher Faktor $x$, und bei einer
Sinusfunktion als Störfunktion führt er auf Ausschläge, die immer größer
werden. Im Maschinenbau heißt dieses Phänomen Resonanz, hier in seiner
ungedämpften Form. Es tritt etwa auf,
wenn eine Welle mit ihrer kritischen Drehzahl rotiert.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie erkennen den **Resonanzfall**, in dem ein Teil des Ansatzes aus der
  Tabelle bereits eine Lösung der homogenen DGL ist.
* [ ] Sie können den Ansatz im Resonanzfall mit dem Faktor $x$ bei einer
  einfachen und mit dem Faktor $x^2$ bei einer doppelten Nullstelle ergänzen.
* [ ] Sie können diese Regel auf Exponentialfunktionen, Polynome sowie Sinus
  und Kosinus anwenden.
* [ ] Sie können erklären, warum die Lösungen von
  $y'' + \omega_0^2\,y = \sin(\omega_g x)$ für $\omega_g = \omega_0$ immer
  größere Ausschläge haben.
```

## Wann versagt der Standardansatz?

Wir kehren zur linken Seite $y'' + 3y' + 2y$ mit der homogenen Lösung
$y_h = C_1\,e^{-x} + C_2\,e^{-2x}$ zurück und wählen diesmal als Störfunktion
eine der beiden homogenen Lösungen:

\begin{equation*}
y'' + 3y' + 2y = e^{-x}.
\end{equation*}

Nach der Tabelle würden wir $y_p = A\,e^{-x}$ ansetzen. Die Voraussetzung ist
aber verletzt, denn $c = -1$ ist eine Nullstelle des charakteristischen
Polynoms $p(\lambda) = \lambda^2 + 3\lambda + 2$. Setzen wir trotzdem ein,
ergibt die linke Seite $p(-1)\,A\,e^{-x} = 0$, ganz gleich, wie wir $A$
wählen. Die rechte Seite $e^{-x}$ erreichen wir so nie. *Kommt uns das bekannt
vor?* In Kapitel 10.3 steckte bei $y' + 3y = e^{-3x}$ die Störfunktion ebenfalls
in der
homogenen Lösung, und dort hat ein zusätzlicher Faktor $x$ geholfen. Wir
versuchen deshalb $y_p = A\,x\,e^{-x}$. Mit der Produktregel ist

\begin{equation*}
y_p' = A\,(1 - x)\,e^{-x}, \qquad y_p'' = A\,(x - 2)\,e^{-x},
\end{equation*}

und eingesetzt ergibt sich

\begin{equation*}
y_p'' + 3y_p' + 2y_p = A\,\big((x - 2) + 3(1 - x) + 2x\big)\,e^{-x}
= A\,e^{-x} \stackrel{!}{=} e^{-x}.
\end{equation*}

Die Terme mit $x$ heben sich auf, und es bleibt $A = 1$. Die partikuläre Lösung
ist also $y_p = x\,e^{-x}$, und die allgemeine Lösung lautet
$y = C_1\,e^{-x} + C_2\,e^{-2x} + x\,e^{-x}$. *Warum heben sich die Terme mit
$x$ auf?* Die Rechnung kennen wir von der doppelten Nullstelle in Kapitel 11.3.
Dort haben wir gesehen, dass $x\,e^{cx}$ eingesetzt
$\big(p(c)\,x + (2c + a)\big)\,e^{cx}$ ergibt. Ist $c$ eine Nullstelle, fällt
der erste Summand weg, und es bleibt $(2c + a)\,e^{cx}$. Für unser Beispiel ist
$2 \cdot (-1) + 3 = 1$, und das ist genau der Faktor vor $A$. Bei einer
einfachen Nullstelle ist $2c + a \neq 0$, und der Ansatz führt immer zum Ziel.

```{admonition} Was ist ... der Resonanzfall?
:class: note
Ist ein Teil des Ansatzes aus der Tabelle für $y_p$ bereits eine Lösung der
homogenen DGL, sprechen wir vom **Resonanzfall**. Bei einer Störfunktion
$k\,e^{cx}$ ist das genau dann der Fall, wenn $c$ eine Nullstelle des
charakteristischen Polynoms ist. Ist $c$ eine einfache Nullstelle, verwenden
wir den Ansatz

\begin{equation*}
y_p = A\,x\,e^{cx}.
\end{equation*}
```

Der Faktor $x$ verändert das Verhalten der Lösung. Die Funktion $x\,e^{-x}$
steigt von null aus zunächst an und fällt erst nach $x = 1$ wieder ab, während
$e^{-x}$ von Anfang an fällt. Die Störfunktion treibt das System gerade in der
Form an, in der es ohnehin von selbst abklingen würde, und verstärkt dadurch
seine Antwort. Wegen des Faktors $e^{-x}$ geht $x\,e^{-x}$ für große $x$
trotzdem gegen null.

## Was ändert eine doppelte Nullstelle?

Bei einer doppelten Nullstelle reicht der Faktor $x$ nicht mehr. Wir
betrachten

\begin{equation*}
y'' + 2y' + y = 4\,e^{-x}.
\end{equation*}

Das charakteristische Polynom $p(\lambda) = (\lambda + 1)^2$ hat die doppelte
Nullstelle $-1$, und das Fundamentalsystem besteht aus $e^{-x}$ und
$x\,e^{-x}$. Beide Ansätze $A\,e^{-x}$ und $A\,x\,e^{-x}$ sind also schon
homogene Lösungen und ergeben eingesetzt null. Wir gehen einen Schritt weiter
und setzen $y_p = A\,x^2\,e^{-x}$ an. Mit

\begin{equation*}
y_p' = A\,(2x - x^2)\,e^{-x}, \qquad y_p'' = A\,(2 - 4x + x^2)\,e^{-x}
\end{equation*}

ergibt sich

\begin{equation*}
y_p'' + 2y_p' + y_p
= A\,\big((2 - 4x + x^2) + 2(2x - x^2) + x^2\big)\,e^{-x}
= 2A\,e^{-x} \stackrel{!}{=} 4\,e^{-x}.
\end{equation*}

Diesmal heben sich die Terme mit $x^2$ und mit $x$ auf, und aus $2A = 4$ folgt
$A = 2$. Die partikuläre Lösung ist $y_p = 2x^2\,e^{-x}$.

Dieselbe Regel steckt hinter der Voraussetzung $b \neq 0$ beim Polynom. Ein
Polynom können wir als Polynom mal $e^{0 \cdot x}$ lesen, und die Rolle von $c$
übernimmt dann die Zahl $0$. Für $b = 0$ ist $p(0) = b = 0$, und $0$ ist eine
Nullstelle. Bei $y'' + 2y' = 4x$ ist $p(\lambda) = \lambda\,(\lambda + 2)$, und
$0$ ist eine einfache Nullstelle. Wir multiplizieren den Polynomansatz deshalb
mit $x$ und setzen $y_p = x\,(A_1\,x + A_0) = A_1\,x^2 + A_0\,x$ an. Mit
$y_p' = 2A_1\,x + A_0$ und $y_p'' = 2A_1$ ist

\begin{equation*}
y_p'' + 2y_p' = 4A_1\,x + (2A_1 + 2A_0) \stackrel{!}{=} 4x.
\end{equation*}

Also ist $A_1 = 1$ und $A_0 = -1$, und es folgt $y_p = x^2 - x$. Zur Probe ist
$y_p' = 2x - 1$, $y_p'' = 2$ und $2 + 4x - 2 = 4x$. Ist auch $a = 0$, lautet die
DGL $y'' = g(x)$. Dann ist $0$ eine doppelte Nullstelle, der Ansatz bekommt den
Faktor $x^2$, und das passt dazu, dass zweimaliges Integrieren den Grad um zwei
erhöht.

```{admonition} Wie ändert sich der Ansatz im Resonanzfall?
:class: note
Wir prüfen, ob die folgende Zahl eine Nullstelle des charakteristischen
Polynoms $p(\lambda) = \lambda^2 + a\,\lambda + b$ ist:

* $c$ bei der Störfunktion $k\,e^{cx}$,
* $0$ bei einem Polynom,
* $i\,\omega_g$ bei $k_1\sin(\omega_g x) + k_2\cos(\omega_g x)$,
* $c + i\,\omega_g$ bei $e^{cx}$ mal Sinus oder Kosinus.

Ein Polynom als zusätzlicher Faktor ändert die Zahl nicht. Ist sie eine
einfache Nullstelle, multiplizieren wir den Ansatz aus der Tabelle mit $x$.
Ist sie eine doppelte Nullstelle, multiplizieren wir ihn mit $x^2$.
Bei einer Summe prüfen wir jeden Summanden einzeln.
```

Für $y'' + 3y' + 2y = e^{-x}$ ist $c = -1$ eine einfache Nullstelle, der Ansatz
ist also $A\,x\,e^{-x}$. Für $y'' + 2y' + y = 4\,e^{-x}$ ist $c = -1$ eine
doppelte Nullstelle, der Ansatz ist also $A\,x^2\,e^{-x}$. Beides passt zu
unseren Rechnungen. Bei einem Produkt müssen wir die gemeinsame Zahl prüfen.
Für $y'' + 2y' + 2y = e^{-x}\sin(x)$ ist $p(-1) = 1$ und $p(i) = 1 + 2i$, aber
$p(-1 + i) = -2i - 2 + 2i + 2 = 0$. Der Ansatz lautet deshalb
$y_p = x\,e^{-x}\,\big(A\sin(x) + B\cos(x)\big)$.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Resonanz bei inhomogener linearer DGL mit konstanten Koeffizienten erkennen" von Elektrotechnik leicht gemacht
<iframe width="927" height="593" src="https://www.youtube.com/embed/bdjqPnpMF64"
title="13. Resonanz bei inhomogener linearen DGL mit konstanten Koeffizienten erkennen"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Was passiert bei Sinus und Kosinus?

Jetzt kommen wir zum Resonanzfall, der dem Phänomen seinen Namen gegeben hat.
Wir betrachten die DGL

\begin{equation*}
y'' + 9y = \sin(\omega_g x)
\end{equation*}

mit einer Zahl $\omega_g > 0$. Ihre homogene Lösung kennen wir schon, sie lautet
$y_h = C_1\cos(3x) + C_2\sin(3x)$ mit $\omega_0 = 3$. Für $\omega_g \neq 3$ ist
die Voraussetzung der Tabelle erfüllt, und wir setzen
$y_p = A\sin(\omega_g x) + B\cos(\omega_g x)$ an. Zweimaliges Ableiten liefert
$y_p'' = -\omega_g^2\,y_p$, und eingesetzt ergibt sich

\begin{equation*}
y_p'' + 9y_p = (9 - \omega_g^2)\,\big(A\sin(\omega_g x) + B\cos(\omega_g x)\big)
\stackrel{!}{=} \sin(\omega_g x).
\end{equation*}

Der Koeffizientenvergleich liefert $B = 0$ und $A = \frac{1}{9 - \omega_g^2}$,
also

\begin{equation*}
y_p = \frac{1}{9 - \omega_g^2}\,\sin(\omega_g x).
\end{equation*}

Ebenso ergibt sich für $y'' + \omega_0^2\,y = \sin(\omega_g x)$ mit
$\omega_g \neq \omega_0$ allgemein
$y_p = \frac{1}{\omega_0^2 - \omega_g^2}\,\sin(\omega_g x)$. Die partikuläre
Lösung schwingt im Takt der Störfunktion, aber mit einem anderen Vorfaktor. Für
$\omega_g = 1$ ist er $\frac{1}{8}$, für $\omega_g = 2$
ist er $\frac{1}{5}$, für $\omega_g = 2.9$ ist er etwa $1.69$ und für
$\omega_g = 2.99$ schon etwa $16.7$. Für $\omega_g > 3$ ist er negativ, etwa
$-16.6$ für $\omega_g = 3.01$. Je näher $\omega_g$ an $\omega_0 = 3$ liegt,
desto größer wird also der Betrag des Vorfaktors, weil der Nenner gegen null
geht. *Was
passiert für $\omega_g = 3$?* Dann dürfen wir nicht durch $9 - \omega_g^2$
teilen. Die Zahl $3i$ ist eine Nullstelle von $p(\lambda) = \lambda^2 + 9$,
und wir sind im Resonanzfall. Komplexe Nullstellen einer quadratischen
Gleichung mit reellen Koeffizienten sind immer einfach, also multiplizieren wir
den Ansatz mit $x$:

\begin{equation*}
y_p = x\,\big(A\sin(3x) + B\cos(3x)\big).
\end{equation*}

Wir kürzen die Klammer mit $s(x)$ ab. Als homogene Lösung erfüllt sie
$s'' = -9s$. Mit der Produktregel ist $y_p' = s + x\,s'$ und
$y_p'' = 2s' + x\,s'' = 2s' - 9x\,s$. Der Term $-9x\,s$ hebt sich gegen
$9y_p = 9x\,s$ auf, und es bleibt

\begin{equation*}
y_p'' + 9y_p = 2s' = 6A\cos(3x) - 6B\sin(3x) \stackrel{!}{=} \sin(3x).
\end{equation*}

Der Koeffizientenvergleich liefert $A = 0$ und $B = -\frac{1}{6}$, also
$y_p = -\frac{x}{6}\cos(3x)$. Zum Vergleich lösen wir für $\omega_g = 2$ und
$\omega_g = 3$ das Anfangswertproblem mit $y(0) = 0$ und $y'(0) = 0$. Für
$\omega_g = 3$ ist $y = C_1\cos(3x) + C_2\sin(3x) - \frac{x}{6}\cos(3x)$. Aus
$y(0) = 0$ folgt $C_1 = 0$, und weil $-\frac{x}{6}\cos(3x)$ bei $x = 0$ die
Ableitung $-\frac{1}{6}$ hat, folgt aus $y'(0) = 0$ die Gleichung
$3C_2 - \frac{1}{6} = 0$, also $C_2 = \frac{1}{18}$. Für $\omega_g = 2$ ergibt
sich ebenso $C_1 = 0$ und $3C_2 + \frac{2}{5} = 0$. Die speziellen Lösungen
lauten

\begin{equation*}
y = \frac{1}{5}\sin(2x) - \frac{2}{15}\sin(3x)
\quad\text{für}\quad \omega_g = 2, \qquad
y = \frac{1}{18}\sin(3x) - \frac{x}{6}\cos(3x)
\quad\text{für}\quad \omega_g = 3.
\end{equation*}

Zur Probe ist in beiden Fällen $y(0) = 0$. Die Ableitungen bei $x = 0$ sind
$\frac{2}{5} - \frac{6}{15} = 0$ und $\frac{3}{18} - \frac{1}{6} = 0$. Die
Abbildung zeigt den Unterschied. Für $\omega_g = 2$ bleiben die Ausschläge
beschränkt, denn sie sind höchstens $\frac{1}{5} + \frac{2}{15} = \frac{1}{3}$.
Für $\omega_g = 3$ wachsen sie dagegen mit dem Faktor $\frac{x}{6}$ über alle
Grenzen.

```{figure} pics/resonance_growth.svg
---
name: resonance_growth
---
Darstellung der speziellen Lösungen von $y'' + 9y = \sin(\omega_g x)$ mit
$y(0) = 0$, $y'(0) = 0$ für $\omega_g = 2$ und $\omega_g = 3$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

*Warum wachsen die Ausschläge hier, während $x\,e^{-x}$ im ersten Abschnitt
wieder abgeklungen ist?* Dort hat der Faktor $e^{-x}$ das Wachstum von $x$
gebremst. Bei $y'' + 9y$ ist $\alpha = 0$, die homogenen Lösungen klingen also
nicht ab, und nichts bremst den Faktor $x$. Die Störfunktion schwingt genau im
Takt der homogenen Lösungen und schiebt die Lösung bei jeder Schwingung ein
Stück weiter an. Dieses unbeschränkte Wachstum der Ausschläge ist die Resonanz
ohne Dämpfung. Bei einer DGL mit $a \neq 0$ ist $i\,\omega_g$ für
$\omega_g > 0$ dagegen nie eine Nullstelle von $p$, und der Resonanzfall des
Ansatzes tritt bei Sinus und Kosinus nicht auf. Die Ausschläge bleiben dann
beschränkt. Liegt $\omega_g$ nahe an der Eigenfrequenz und ist die Dämpfung
klein, können sie trotzdem sehr groß werden. Auch das heißt in der
Schwingungslehre Resonanz.

## Zusammenfassung und Ausblick

Ist ein Teil des Ansatzes aus der Tabelle schon eine Lösung der homogenen DGL,
liegt der Resonanzfall vor. Wir prüfen, ob $c$, $0$ oder $i\,\omega_g$ eine
Nullstelle des charakteristischen Polynoms ist, und multiplizieren den Ansatz
bei einer einfachen Nullstelle mit $x$ und bei einer doppelten mit $x^2$. So
ergibt sich $x\,e^{-x}$ für $y'' + 3y' + 2y = e^{-x}$ und $2x^2\,e^{-x}$ für
$y'' + 2y' + y = 4\,e^{-x}$. Bei $y'' + 9y = \sin(\omega_g x)$ wächst der
Betrag des Vorfaktors von $y_p$, je näher $\omega_g$ an $\omega_0 = 3$ liegt,
und für $\omega_g = 3$ wachsen die Ausschläge mit $-\frac{x}{6}\cos(3x)$
über alle Grenzen. Damit sind die linearen DGL 2. Ordnung abgeschlossen. In
Kapitel 13 zerlegen wir periodische Funktionen in Summen von Sinus- und
Kosinusfunktionen, den Fourierreihen. Mit dem Superpositionsprinzip können wir
dann auch Störfunktionen behandeln, die periodisch, aber keine reinen
Sinusfunktionen sind.
