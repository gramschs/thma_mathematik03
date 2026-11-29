---
authors:
  - name: Simone Gramsch
---

# 12.2 Die partikuläre Lösung: Ansatz vom Typ der rechten Seite

```{admonition} Dieses Kapitel wird gerade überarbeitet
:class: warning
Das Skript wird gerade an den neuen Zeitplan angepasst. Dieses Kapitel ist
rechtzeitig vor der zugehörigen Vorlesung fertig überarbeitet. Bis dahin können
sich Aufbau und Inhalt noch ändern.
```

In Kapitel 10 haben wir gelernt, wie man die allgemeine Lösung der homogenen
ODE 2. Ordnung vollständig bestimmt. Was noch fehlt, ist die partikuläre Lösung
$y_p$ der inhomogenen Gleichung $y'' + ay' + by = g(x)$: Erst sie macht die
Gesamtlösung vollständig. Wir betrachten dazu ein Feder-Masse-Dämpfer-System,
das in der Strukturdynamik und im Maschinenbau zu den wichtigsten Modellen
überhaupt gehört, und fragen: *Wie reagiert ein gedämpftes Maschinenelement
auf eine äußere Kraft, die nach einem Stoß exponentiell abklingt?*

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie verstehen, warum ein **Ansatz vom Typ der rechten Seite** funktioniert:
  Ableitungen von Polynomen, Exponentialfunktionen und trigonometrischen
  Funktionen bleiben strukturgleich.
* [ ] Sie kennen die **Ansatztabelle** für die drei Standardfälle (Polynom,
  Exponential, sin/cos) und können den passenden Ansatz zur gegebenen
  Störfunktion $g(t)$ ablesen.
* [ ] Sie können die unbekannten Koeffizienten eines Ansatzes durch
  **Einsetzen und Koeffizientenvergleich** bestimmen und das Ergebnis
  durch Einsetzen in die ODE verifizieren.
* [ ] Sie können die **allgemeine Lösung**
  $$y_{\text{allgemein}} = y_h + y_p$$
  einer inhomogenen linearen ODE 2. Ordnung vollständig zusammensetzen.
```

## Warum „vom Typ der rechten Seite"?

Ein Maschinenelement der Masse $m = 2~\text{kg}$ ist über eine Feder mit
Steifigkeit $k = 4~\text{N/m}$ und einen Dämpfer mit Dämpfungskonstante
$d = 6~\text{N\,s/m}$ am Maschinengestell befestigt.

```{figure} pics/chap11_masse_feder_daempfungssytem.svg
---
name: chap11_masse_feder_daempfungssytem
---
Feder-Masse-Dämpfer-System
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Nach einem kurzen Stoß, etwa durch ein auftreffendes Werkzeug, wirkt auf das
Element eine Kraft, die exponentiell abklingt: $F(t) = 10\,e^{-3t}~\text{N}$.

```{figure} pics/chap11_sec01_fig02.svg
---
name: chap11_sec01_fig02
---
Exponentiell wirkende Kraft, z.B. durch Stoß
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Das ist ein typisches Szenario in der Strukturdynamik: Der Impuls ist kurz und
intensiv, klingt aber rasch ab, während das System noch lange weiterschwingt.

Aus dem zweiten Newtonschen Gesetz $ma = F_{\text{ges}}$ folgt mit den drei
wirkenden Kräften (Federkraft $-ky$, Dämpferkraft $-d\dot{y}$, äußere
Stoßkraft $F(t)$):

\begin{equation*}
m\,y'' + d\,y' + k\,y = F(t).
\end{equation*}

Division durch $m = 2$ liefert die Standardform:

\begin{equation*}
y'' + 3\,y' + 2\,y = 5\,e^{-3t}.
\end{equation*}

Aus Abschnitt 10.3 kennen wir bereits die homogene Lösung dieser Gleichung.
Die charakteristische Gleichung $\lambda^2 + 3\lambda + 2 = 0$ hat die
Eigenwerte $\lambda_1 = -1$ und $\lambda_2 = -2$, also

\begin{equation*}
y_h(t) = C_1\,e^{-t} + C_2\,e^{-2t}
\end{equation*}

mit $C_1, C_2\in\mathbb{R}$. Was noch fehlt, ist $y_p$. *Welche Funktion können
wir ansetzen, sodass nach dem Einsetzen auf der linken Seite genau $5\,e^{-3t}$
herauskommt?* Die entscheidende Beobachtung ist diese: Leiten wir $e^{-3t}$ ab,
erhalten wir $-3\,e^{-3t}$. Leiten wir nochmals ab, erhalten wir $9\,e^{-3t}$.
In jedem Fall bleibt die Funktionsstruktur $e^{-3t}$ erhalten, nur der Vorfaktor
ändert sich. Wenn wir also $y_p = A\,e^{-3t}$ ansetzen und in die ODE einsetzen,
entstehen auf der linken Seite ausschließlich Terme vom Typ $e^{-3t}$. Wir
können den Koeffizienten $A$ dann so wählen, dass die rechte Seite genau
getroffen wird.

Dasselbe Prinzip gilt für Polynome und für trigonometrische Funktionen.
Die Ableitung eines Polynoms vom Grad $n$ ist wieder ein Polynom, und die
Ableitungen von $\sin(\omega t)$ und $\cos(\omega t)$ wechseln zwar zwischen
Sinus und Kosinus, verlassen aber nie diese Funktionsklasse. In allen drei
Fällen bleibt die Struktur bei der Differentiation erhalten. Das ist der Grund,
warum der Ansatz funktioniert.

```{figure} pics/chap11_sec01_fig03.svg
---
name: chap11_sec01_fig03
---
Darstellung eines Polynoms, einer Exponentialfunktion und einer Sinusfunktion (blau) sowie ihrer Ableitungen (rot); in allen drei Fällen bleibt die Funktionsklasse bei der Ableitung erhalten.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

```{admonition} Was ist ... ein Ansatz vom Typ der rechten Seite?
:class: note
Gegeben sei die inhomogene lineare ODE $y'' + ay' + by = g(x)$ mit
konstanten Koeffizienten $a, b \in \mathbb{R}$. Ein **Ansatz vom Typ der
rechten Seite** ist eine Funktion $y_p$, die dieselbe Funktionsstruktur wie
die Störfunktion $g(x)$ besitzt, jedoch mit zunächst unbekannten
Koeffizienten. Die Koeffizienten werden durch Einsetzen in die ODE und
anschließenden Koeffizientenvergleich bestimmt.
```

Für unser Feder-Masse-Dämpfer-System mit $g(t) = 5\,e^{-3t}$ lautet der
Ansatz demnach:

\begin{equation*}
y_p(t) = A\,e^{-3t}, \quad A \in \mathbb{R} \text{ zunächst unbekannt.}
\end{equation*}

Wie wir $A$ konkret berechnen, zeigt der übernächste Abschnitt.

## Welchen Ansatz wähle ich für welche Störfunktion?

In der Praxis treten drei Grundtypen von Störfunktionen auf, die zusammen fast
alle technisch relevanten Fälle abdecken. Die folgende Tabelle gibt für jeden
Typ den passenden Ansatz und ein Beispiel aus dem Maschinenbau.

```{figure} pics/chap11_sec01_fig04.svg
---
name: chap11_sec01_fig04
---
Darstellung der drei Standardtypen von Störfunktionen im Ansatzverfahren: Polynom (links), exponentiell abklingende Funktion (Mitte) und sinusförmige Schwingung (rechts). 
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

| Störfunktion $g(t)$ | Ansatz $y_p$ | Beispiel im Maschinenbau |
| --- | --- | --- |
| Polynom $p_n(t)$ vom Grad $n$ | Polynom vom Grad $n$ mit unbekannten Koeffizienten | linear ansteigende Drucklast auf ein Strukturbauteil |
| $e^{\alpha t}$ | $A\,e^{\alpha t}$ | exponentiell abklingende Stoßkraft |
| $\sin(\omega t)$ oder $\cos(\omega t)$ | $A\sin(\omega t) + B\cos(\omega t)$ | periodische Unwuchtkraft in einer rotierenden Welle |

Beim Polynomansatz ist zu beachten, dass der Ansatz stets alle Terme bis zum
Grad $n$ enthalten muss, auch wenn einzelne Terme in $g(t)$ fehlen. Warum das
nötig ist, zeigt sich beim Einsetzen: Die Ableitungen eines Polynoms vom Grad
$n$ erzeugen Terme aller niedrigeren Grade, und ohne diese Flexibilität kann
der Koeffizientenvergleich nicht aufgehen.

*Was passiert, wenn der gewählte Ansatz $y_p$ zufällig schon eine Lösung der
homogenen ODE ist?* Dann verschwindet er beim Einsetzen auf der linken Seite
vollständig, und wir erhalten $0 = g(t)$. Das ist widersprüchlich und bedeutet,
dass der Standardansatz scheitert. Dieser Fall tritt genau dann auf, wenn der
Parameter $\alpha$ der Störfunktion $e^{\alpha t}$ mit einem der Eigenwerte
der charakteristischen Gleichung übereinstimmt. Er heißt **Resonanzfall** und
erfordert eine Modifikation des Ansatzes, die Abschnitt 11.2 genau untersucht.

Für unser laufendes Beispiel gilt: Die Eigenwerte sind $\lambda_1 = -1$ und
$\lambda_2 = -2$. Der Exponent der Störfunktion ist $\alpha = -3$. Da
$-3 \neq -1$ und $-3 \neq -2$, liegt kein Resonanzfall vor. Wir dürfen also
direkt mit dem Standardansatz $y_p = A\,e^{-3t}$ rechnen.

## Wie bestimme ich die unbekannten Koeffizienten?

Wir setzen den Ansatz $y_p(t) = A\,e^{-3t}$ in die ODE
$y'' + 3y' + 2y = 5\,e^{-3t}$ ein. Dazu berechnen wir zunächst die
Ableitungen:

\begin{align*}
y_p(t)   &= A\,e^{-3t}, \\
y_p'(t)  &= -3A\,e^{-3t}, \\
y_p''(t) &= 9A\,e^{-3t}.
\end{align*}

Einsetzen in die linke Seite der ODE liefert:

\begin{align*}
y_p'' + 3\,y_p' + 2\,y_p
&= 9A\,e^{-3t} + 3\cdot(-3A)\,e^{-3t} + 2A\,e^{-3t} \\
&= (9A - 9A + 2A)\,e^{-3t} \\
&= 2A\,e^{-3t}.
\end{align*}

Damit die ODE erfüllt ist, muss dieser Ausdruck gleich der rechten Seite
$5\,e^{-3t}$ sein. Der **Koeffizientenvergleich** ergibt:

\begin{equation*}
2A\,e^{-3t} \stackrel{!}{=} 5\,e^{-3t}
\qquad \Rightarrow \qquad
2A = 5
\qquad \Rightarrow \qquad
A = \frac{5}{2}.
\end{equation*}

Die partikuläre Lösung lautet damit:

\begin{equation*}
y_p(t) = \frac{5}{2}\,e^{-3t}.
\end{equation*}

Wir verifizieren das Ergebnis durch direktes Einsetzen in die ODE:

\begin{equation*}
y_p'' + 3\,y_p' + 2\,y_p
= \frac{5}{2}\bigl(9 - 9 + 2\bigr)\,e^{-3t}
= \frac{5}{2} \cdot 2\,e^{-3t}
= 5\,e^{-3t}. \quad \checkmark
\end{equation*}

Die allgemeine Lösung der inhomogenen ODE ist nun vollständig:

% <!-- markdownlint-disable -->

\begin{equation*}
y_{\text{allgemein}}(t)
= \underbrace{C_1\,e^{-t} + C_2\,e^{-2t}}_{y_h} +
  \underbrace{\frac{5}{2}\,e^{-3t}}_{y_p}.
\end{equation*}

% <!-- markdownlint-enable -->

```{figure} pics/chap11_sec01_fig05.svg
---
name: chap11_sec01_fig05
---
Überlagerung des homogenen (transienten) Anteils $y_h(t)$, des partikulären
(erzwungenen) Anteils $y_p(t)$ und der Gesamtlösung $y(t) = y_h(t) + y_p(t)$
für das Feder-Masse-Dämpfer-System. (Quelle: eigene Abbildung; Lizenz [CC BY-SA
4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Der homogene Anteil $y_h$ beschreibt das freie Abklingverhalten des Systems
aus beliebigen Anfangszuständen heraus. In der Strukturdynamik nennt man ihn
den **transienten Anteil** der Lösung. Der partikuläre Anteil $y_p$ beschreibt
den vom Stoß erzwungenen Beitrag: Er klingt ebenfalls exponentiell ab, und zwar
mit dem Abfall $e^{-3t}$, der von der äußeren Kraft vorgegeben ist. Dieser
Teil heißt **erzwungener Anteil**, weil er unabhängig von den
Anfangsbedingungen ist und allein durch die Störfunktion bestimmt wird. Die
freien Konstanten $C_1$ und $C_2$ hängen von der Anfangsauslenkung und der
Anfangsgeschwindigkeit des Maschinenelements ab und werden in Abschnitt 11.2
aus konkreten Anfangsbedingungen berechnet.

```{admonition} Lernkontrolle
:class: tip
[![Logo](../logos/quiz_play_badge.svg)](https://gramschs.github.io/thma_mathematik03_assets/interactive/chapter11/chap11_sec01_quiz.html)
```

```{dropdown} Video "Spezielle Lösung inhom. lin. DGL 2. Ordnung" von Prof. Hielscher
<iframe width="966" height="613"
src="https://www.youtube.com/embed/Vnv4itD5euc?list=PLlvMVb7Fec1LGxUqOpbsCwdgUZHp1It07"
title="Spezielle Lösung der inhomogenen linearen DGL 2. Ordnung mit konstanten Koeffizienten"
frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media;gyroscope;
picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin"
allowfullscreen></iframe>
```

## Zusammenfassung und Ausblick

Der Ansatz vom Typ der rechten Seite liefert $y_p$ für die drei Standardfälle
(Polynom, Exponential, sin/cos) auf systematische Weise: Man setzt eine
Funktion derselben Struktur wie $g(t)$ an, bestimmt die unbekannten
Koeffizienten durch Einsetzen und Koeffizientenvergleich und verifiziert das
Ergebnis. Zusammen mit der homogenen Lösung aus Kapitel 10 ist die allgemeine
Lösung der inhomogenen ODE damit vollständig.

Zwei Fragen bleiben noch offen. Erstens: Was tun, wenn der Exponent $\alpha$
der Störfunktion mit einem Eigenwert der homogenen ODE übereinstimmt und der
Standardansatz scheitert? Zweitens: Wie legen wir aus der allgemeinen Lösung
durch konkrete Anfangsbedingungen die Konstanten $C_1$ und $C_2$ fest? Beide
Fragen beantwortet Abschnitt 11.2. In der Technischen Mechanik ist genau das
die Standardaufgabe bei jedem Schwingungsproblem mit äußerer Anregung: Die
Bewegung eines Bauteils wird aus vorgegebener Anfangslage und
Anfangsgeschwindigkeit vollständig vorhergesagt.
