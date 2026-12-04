---
authors:
  - name: Simone Gramsch
---

# 12.2 Ansatz vom Typ der rechten Seite

Mit Kapitel 12.1 können wir die homogene Lösung jeder linearen DGL 2. Ordnung
mit konstanten Koeffizienten bestimmen. Für die allgemeine Lösung
$y = y_h + y_p$ fehlt uns noch eine partikuläre Lösung der inhomogenen DGL.
Bisher haben wir sie nur für eine konstante Störfunktion durch Probieren
gefunden. In diesem Kapitel übertragen wir den Ansatz vom Typ der rechten
Seite aus Kapitel 10.3 auf die DGL 2. Ordnung. Im Maschinenbau beschreibt die
Störfunktion meist eine äußere Kraft, die auf ein schwingungsfähiges System
wirkt, etwa die Unwucht eines Rotors.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können mit dem **Ansatz vom Typ der rechten Seite** eine partikuläre
  Lösung von $y'' + a\,y' + b\,y = g(x)$ bestimmen, wenn $g$ eine
  Exponentialfunktion, ein Polynom oder eine Kombination aus Sinus und Kosinus
  ist.
* [ ] Sie können die unbekannten Zahlen im Ansatz durch einen
  Koeffizientenvergleich als lineares Gleichungssystem bestimmen.
* [ ] Sie können den Ansatz für Summen und Produkte solcher Störfunktionen
  zusammensetzen.
* [ ] Sie können ein Anfangswertproblem mit Störfunktion lösen, indem Sie
  zuerst $y_h + y_p$ bilden und danach die Konstanten anpassen.
```

## Warum hat $y_p$ dieselbe Form wie die rechte Seite?

Für die DGL $y'' + 3y' + 2y = 4$ haben wir die partikuläre Lösung $y_p = 2$
gefunden, indem wir eine Konstante ausprobiert haben. Die Idee dahinter war
einfach: Die Ableitungen einer Konstanten sind null, und auf der linken Seite
bleibt wieder eine Konstante übrig. Als durchgehendes Beispiel behalten wir in
diesem Kapitel die linke Seite und ihre homogene Lösung
$y_h = C_1\,e^{-x} + C_2\,e^{-2x}$, ändern aber die Störfunktion. Wir beginnen
mit

\begin{equation*}
y'' + 3y' + 2y = 6\,e^{x}.
\end{equation*}

*Welche Funktion ergibt nach zweimaligem Ableiten und Addieren gerade
$6\,e^{x}$?* Die Ableitung von $e^{x}$ ist wieder $e^{x}$, deshalb liegt es
nahe, ein Vielfaches $y_p = A\,e^{x}$ anzusetzen. Die unbekannte Zahl im Ansatz
nennen wir $A$ und nicht $C$, damit wir sie nicht mit den Konstanten $C_1$ und
$C_2$ der homogenen Lösung verwechseln. Mit $y_p' = y_p'' = A\,e^{x}$ wird die
linke Seite zu

\begin{equation*}
A\,e^{x} + 3A\,e^{x} + 2A\,e^{x} = 6A\,e^{x} \stackrel{!}{=} 6\,e^{x}.
\end{equation*}

Also ist $A = 1$ und $y_p = e^{x}$. Der Faktor $6 = 1 + 3 + 2$ ist kein Zufall,
denn er entsteht, wenn wir $c = 1$ in das charakteristische Polynom
$p(\lambda) = \lambda^2 + 3\lambda + 2$ einsetzen. Allgemein ergibt der
Exponentialansatz $e^{cx}$ auf der linken Seite $(c^2 + a\,c + b)\,e^{cx}$, also
$p(c)\,e^{cx}$. Das haben wir bei der homogenen DGL schon genutzt, dort mussten
wir $c$ so wählen, dass $p(c) = 0$ ist. Bei der inhomogenen DGL ist es umgekehrt:
Ist $p(c) \neq 0$, dürfen wir durch $p(c)$ teilen.

```{admonition} Welche partikuläre Lösung gehört zu einer Exponentialfunktion?
:class: note
Ist $p(\lambda) = \lambda^2 + a\,\lambda + b$ das charakteristische Polynom der
DGL $y'' + a\,y' + b\,y = k\,e^{cx}$ mit Zahlen $k$ und $c$ und ist
$p(c) \neq 0$, so ist

\begin{equation*}
y_p = \frac{k}{p(c)}\,e^{cx}
\end{equation*}

eine partikuläre Lösung.
```

Für unser Beispiel ist $k = 6$, $c = 1$ und $p(1) = 6$, also $y_p = e^{x}$ wie
oben. Bei einer Sinusfunktion als Störfunktion müssen wir etwas mehr
nachdenken. Wir betrachten

\begin{equation*}
y'' + 3y' + 2y = 10\sin(x).
\end{equation*}

Die Ableitung von $\sin(x)$ ist $\cos(x)$, und die Ableitung von $\cos(x)$ ist
$-\sin(x)$. Weil die DGL auch $y'$ enthält, taucht auf der linken Seite also
ein Kosinus auf, selbst wenn wir nur einen Sinus ansetzen. Wie bei den DGL
erster Ordnung nehmen wir deshalb beide Funktionen in den Ansatz
$y_p = A\sin(x) + B\cos(x)$. Mit $y_p' = A\cos(x) - B\sin(x)$ und
$y_p'' = -A\sin(x) - B\cos(x)$ ergibt die linke Seite

\begin{equation*}
y_p'' + 3y_p' + 2y_p = (A - 3B)\sin(x) + (3A + B)\cos(x).
\end{equation*}

Das soll für alle $x$ gleich $10\sin(x) + 0\cdot\cos(x)$ sein. Der
Koeffizientenvergleich vor $\sin(x)$ und vor $\cos(x)$ liefert das lineare
Gleichungssystem

\begin{equation*}
\begin{pmatrix} 1 & -3 \\ 3 & 1 \end{pmatrix}
\begin{pmatrix} A \\ B \end{pmatrix} =
\begin{pmatrix} 10 \\ 0 \end{pmatrix}.
\end{equation*}

Die Determinante ist $1 + 9 = 10 \neq 0$, das System hat also genau eine
Lösung. Aus der zweiten Zeile folgt $B = -3A$, eingesetzt in die erste
$10A = 10$. Damit ist $A = 1$, $B = -3$ und $y_p = \sin(x) - 3\cos(x)$. Zur
Probe ist $y_p' = \cos(x) + 3\sin(x)$ und $y_p'' = -\sin(x) + 3\cos(x)$. Vor
$\sin(x)$ ergibt sich $-1 + 9 + 2 = 10$, vor $\cos(x)$ ergibt sich
$3 + 3 - 6 = 0$.

## Welcher Ansatz passt zu welcher Störfunktion?

Als dritten Typ betrachten wir ein Polynom als Störfunktion:

\begin{equation*}
y'' + 3y' + 2y = 4x^2.
\end{equation*}

Die Ableitungen eines Polynoms sind wieder Polynome, allerdings von kleinerem
Grad. Deshalb setzen wir ein Polynom vom selben Grad mit allen Potenzen an,
also $y_p = A_2\,x^2 + A_1\,x + A_0$, auch wenn in der Störfunktion nur $x^2$
vorkommt. Mit $y_p' = 2A_2\,x + A_1$ und $y_p'' = 2A_2$ ergibt die linke Seite,
nach Potenzen von $x$ sortiert,

\begin{equation*}
2A_2\,x^2 + (6A_2 + 2A_1)\,x + (2A_2 + 3A_1 + 2A_0) \stackrel{!}{=} 4x^2.
\end{equation*}

Der Koeffizientenvergleich vor $x^2$, vor $x$ und bei den Konstanten liefert
drei Gleichungen. Das Gleichungssystem hat Stufenform, und wir lösen es von
oben nach unten. Aus $2A_2 = 4$ folgt $A_2 = 2$, aus $12 + 2A_1 = 0$ folgt
$A_1 = -6$, und aus $4 - 18 + 2A_0 = 0$ folgt $A_0 = 7$. Die partikuläre Lösung
ist also $y_p = 2x^2 - 6x + 7$. Zur Probe ist $y_p' = 4x - 6$ und $y_p'' = 4$,
und es ergibt sich $4 + 12x - 18 + 4x^2 - 12x + 14 = 4x^2$. Auch die
Störfunktion $4$ vom Anfang ist ein Polynom, nämlich vom Grad $0$. Der Ansatz
ist dann eine Konstante $A_0$, und wir erhalten wie zuvor $y_p = 2$. Die
folgende Tabelle fasst die drei Typen zusammen.

% <!-- markdownlint-disable MD013 -->

```{admonition} Welcher Ansatz passt zu welcher Störfunktion?
:class: note
Für die DGL $y'' + a\,y' + b\,y = g(x)$ mit dem charakteristischen Polynom
$p(\lambda) = \lambda^2 + a\,\lambda + b$ finden wir eine partikuläre Lösung
mit dem folgenden Ansatz, sofern die Voraussetzung erfüllt ist. Die Zahlen
$A, B, A_0, A_1, \ldots$ bestimmen wir durch Einsetzen und
Koeffizientenvergleich.

| Störfunktion $g(x)$ | Ansatz für $y_p$ | Voraussetzung |
| --- | --- | --- |
| Polynom vom Grad $n$ | $A_n\,x^n + \ldots + A_1\,x + A_0$ | $b \neq 0$ |
| $k\,e^{cx}$ | $A\,e^{cx}$ | $p(c) \neq 0$ |
| $k_1\sin(\omega_g x) + k_2\cos(\omega_g x)$ | $A\sin(\omega_g x) + B\cos(\omega_g x)$ | $p(i\,\omega_g) \neq 0$ |

Der Ansatz für Sinus und Kosinus enthält immer beide Funktionen, auch wenn
$k_1$ oder $k_2$ null ist. Ist $g$ eine Summe solcher Funktionen, ist der
Ansatz die Summe der Ansätze. Ist $g$ ein Produkt mit dem Faktor $e^{cx}$,
multiplizieren wir den Ansatz für den anderen Faktor mit $e^{cx}$, etwa
$(A_1\,x + A_0)\,e^{cx}$ für $x\,e^{cx}$. Ist $g$ ein Polynom mal Sinus oder
Kosinus, bekommen Sinus und Kosinus je ein eigenes Polynom, etwa
$(A_1\,x + A_0)\sin(\omega_g x) + (B_1\,x + B_0)\cos(\omega_g x)$ für
$x\sin(\omega_g x)$. Bei $e^{cx}$ mal Sinus oder Kosinus lautet die
Voraussetzung $p(c + i\,\omega_g) \neq 0$.
```

% <!-- markdownlint-enable MD013 -->

Die Voraussetzungen sorgen dafür, dass kein Teil des Ansatzes schon eine Lösung
der homogenen DGL ist. Bei der Exponentialfunktion haben wir das an $p(c)$
gesehen. Beim Polynom ist für $b = 0$ jede Konstante eine homogene Lösung. Beim
Sinus ist $p(i\,\omega_g) = b - \omega_g^2 + i\,a\,\omega_g$, und für
$\omega_g > 0$ ist das genau dann null, wenn $a = 0$ und $b = \omega_g^2$ ist.
Für $y'' + 3y' + 2y$ sind alle drei Voraussetzungen erfüllt, denn $b = 2$, die
Nullstellen von $p$ sind $-1$ und $-2$, und $a = 3$ ist nicht null. Die anderen
Fälle heben wir uns für die Resonanz auf.

*Warum dürfen wir Summen einzeln behandeln?* Die linke Seite ist linear, und nach
dem Superpositionsprinzip aus Kapitel 4.2 ist das Bild einer Summe die Summe der
Bilder. Für $y'' + 3y' + 2y = 4 + 10\sin(x)$ müssen wir deshalb nichts neu
rechnen. Wir addieren die Lösungen der beiden Teilprobleme und erhalten
$y_p = 2 + \sin(x) - 3\cos(x)$. Bei einem Produkt wie $g(x) = 4x\,e^{-3x}$ setzen
wir dagegen $y_p = (A_1\,x + A_0)\,e^{-3x}$ an. Mit der Produktregel ist

\begin{equation*}
y_p' = (-3A_1\,x + A_1 - 3A_0)\,e^{-3x}, \qquad
y_p'' = (9A_1\,x - 6A_1 + 9A_0)\,e^{-3x}.
\end{equation*}

Eingesetzt ergibt sich vor $x\,e^{-3x}$ der Faktor $(9 - 9 + 2)\,A_1 = 2A_1$ und
vor $e^{-3x}$ der Faktor $-6A_1 + 9A_0 + 3A_1 - 9A_0 + 2A_0 = 2A_0 - 3A_1$. Der
Koeffizientenvergleich mit $4x\,e^{-3x}$ verlangt $2A_1 = 4$ und
$2A_0 - 3A_1 = 0$, also $A_1 = 2$ und $A_0 = 3$. Die partikuläre Lösung lautet
$y_p = (2x + 3)\,e^{-3x}$.

% <!-- markdownlint-disable MD013 -->

```{dropdown} Video "Spezielle Lösung der inhomogenen linearen DGL 2. Ordnung" von Prof. Hielscher (TH Mannheim)
<iframe width="927" height="588"
src="https://www.youtube.com/embed/Vnv4itD5euc?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Spezielle Lösung der inhomogenen linearen DGL 2. Ordnung mit konstanten Koeffizienten"
frameborder="0" allow="accelerometer; autoplay; clipboard-write;
encrypted-media; gyroscope; picture-in-picture; web-share"
referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

% <!-- markdownlint-enable MD013 -->

## Wie lösen wir ein Anfangswertproblem mit Störfunktion?

Wir lösen jetzt das Anfangswertproblem

\begin{equation*}
y'' + 3y' + 2y = 10\sin(x), \qquad y(0) = 0, \qquad y'(0) = 0.
\end{equation*}

Wie bei der konstanten Störfunktion kommt es auf die Reihenfolge an. Zuerst
setzen wir die allgemeine Lösung aus homogener und partikulärer Lösung
zusammen, und erst danach passen wir die Konstanten an die Anfangswerte an.
Die allgemeine Lösung ist

\begin{equation*}
y = C_1\,e^{-x} + C_2\,e^{-2x} + \sin(x) - 3\cos(x), \qquad
C_1, C_2 \in \mathbb{R},
\end{equation*}

und ihre Ableitung ist $y' = -C_1\,e^{-x} - 2C_2\,e^{-2x} + \cos(x) +
3\sin(x)$. Einsetzen von $x = 0$ ergibt das lineare Gleichungssystem

\begin{align*}
C_1 + C_2 - 3 &= 0, \\
-C_1 - 2C_2 + 1 &= 0.
\end{align*}

Die Koeffizientenmatrix ist dieselbe wie beim Anfangswertproblem für
$y'' + 3y' + 2y = 4$, denn sie hängt nur vom Fundamentalsystem ab. Die
partikuläre Lösung verändert nur die rechte Seite. Addieren wir beide
Gleichungen, folgt $-C_2 - 2 = 0$, also $C_2 = -2$ und $C_1 = 5$. Die spezielle
Lösung lautet

\begin{equation*}
y = 5\,e^{-x} - 2\,e^{-2x} + \sin(x) - 3\cos(x).
\end{equation*}

Zur Probe ist $y(0) = 5 - 2 - 3 = 0$ und $y'(0) = -5 + 4 + 1 = 0$. Dass die
DGL erfüllt ist, wissen wir schon, denn $y_h$ und $y_p$ haben wir einzeln
geprüft. *Wie verhält sich die Lösung für große $x$?* Die Exponentialfunktionen
$e^{-x}$ und $e^{-2x}$ werden beliebig klein, und übrig bleibt die partikuläre
Lösung $\sin(x) - 3\cos(x)$. Die Lösung schwingt also nach kurzer Zeit im Takt
der Störfunktion, ganz gleich, mit welchen Anfangswerten sie gestartet ist. Die
Abbildung zeigt, wie sich die spezielle Lösung an die partikuläre Lösung
anschmiegt.

```{figure} pics/forced_ivp.svg
---
name: forced_ivp
---
Darstellung der speziellen Lösung von $y'' + 3y' + 2y = 10\sin(x)$ mit
$y(0) = 0$, $y'(0) = 0$ und der partikulären Lösung $y_p = \sin(x) - 3\cos(x)$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Das Vorgehen funktioniert genauso, wenn die homogene DGL schwingt. Als zweites
Beispiel lösen wir

\begin{equation*}
y'' + 2y' + 5y = 8\,e^{x}, \qquad y(0) = 0, \qquad y'(0) = 0.
\end{equation*}

Die homogene Lösung kennen wir schon, sie ist
$y_h = e^{-x}\,\big(C_1\cos(2x) + C_2\sin(2x)\big)$. Für die partikuläre Lösung
ist $p(1) = 1 + 2 + 5 = 8 \neq 0$, also $y_p = \frac{8}{8}\,e^{x} = e^{x}$. Bei
$x = 0$ hat $y_h$ den Wert $C_1$ und die Ableitung $2C_2 - C_1$, und $y_p$ hat
den Wert $1$ und die Ableitung $1$. Die Anfangswerte liefern also $C_1 + 1 = 0$
und $2C_2 - C_1 + 1 = 0$. Damit ist $C_1 = -1$ und $C_2 = -1$, und die
spezielle Lösung lautet

\begin{equation*}
y = e^{x} - e^{-x}\,\big(\cos(2x) + \sin(2x)\big).
\end{equation*}

Zur Probe ist $y(0) = 1 - 1 = 0$. Die Ableitung von
$e^{-x}\,\big(\cos(2x) + \sin(2x)\big)$ ist
$e^{-x}\,\big(\cos(2x) - 3\sin(2x)\big)$ mit dem Wert $1$ bei $x = 0$, also ist
$y'(0) = 1 - 1 = 0$. Hier wächst die Lösung für große $x$ über alle Grenzen,
weil die Störfunktion $8\,e^{x}$ selbst wächst.

## Zusammenfassung und Ausblick

Ist die Störfunktion eine Exponentialfunktion, ein Polynom, eine Kombination
aus Sinus und Kosinus oder eine Summe oder ein Produkt davon, setzen wir $y_p$
mit derselben Bauart und unbekannten Zahlen an. Der Koeffizientenvergleich
führt auf ein lineares Gleichungssystem. Für $y'' + 3y' + 2y = 10\sin(x)$
ergibt sich so $y_p = \sin(x) - 3\cos(x)$, und mit $y(0) = 0$, $y'(0) = 0$ die
spezielle Lösung $5\,e^{-x} - 2\,e^{-2x} + \sin(x) - 3\cos(x)$. Die Konstanten
passen wir dabei immer erst nach dem Addieren von $y_p$ an. Offen ist, was
passiert, wenn die Voraussetzungen der Tabelle verletzt sind. In Kapitel 12.3
sehen wir, dass der Ansatz dann wie bei den DGL 1. Ordnung einen zusätzlichen
Faktor $x$ braucht und dass bei einer Sinusfunktion die Ausschläge immer größer
werden können.
