---
authors:
  - name: Simone Gramsch
---

# 13.4 Fourierreihen mit partieller Integration

In Kapitel 13.3 haben wir die Fourierreihe der Rechteckfunktion berechnet. Weil
die Rechteckfunktion stückweise konstant ist, mussten wir nur Sinus und Kosinus
integrieren. Viele periodische Funktionen steigen aber auf einem Stück linear
an. Dann steht im Integranden ein Produkt wie $t\cos(kt)$, und wir brauchen die
partielle Integration aus Mathematik 1. Im Maschinenbau kommen linear
ansteigende Abschnitte etwa bei Nockenprofilen vor oder bei Vorschubbewegungen,
die nach jedem Arbeitsgang an den Anfang zurückspringen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können Integrale wie $\int t\cos(kt)\,dt$ und $\int t\sin(kt)\,dt$
  mit **partieller Integration** berechnen.
* [ ] Sie können die Fourierreihe einer stückweise linearen Funktion
  aufstellen.
* [ ] Sie können eine berechnete Fourierreihe an ausgewählten Stellen auf
  Plausibilität prüfen.
* [ ] Sie kennen die Schritte, mit denen Sie eine Fourierreihe berechnen.
```

## Wie integrieren wir $t\cos(kt)$?

Wir ersetzen bei der Rechteckfunktion die Stufe durch eine Rampe. Die Funktion

\begin{equation*}
g(t) = \begin{cases} 0, & -\pi \leq t < 0, \\ t, & \phantom{-}0 \leq t < \pi,
\end{cases}
\qquad g(t + 2\pi) = g(t),
\end{equation*}

ist auf $[-\pi, 0)$ null, steigt auf $[0, \pi)$ von $0$ bis fast $\pi$ an und
springt bei $t = \pi$ wieder auf $0$ zurück. Sie hat die Periode $T = 2\pi$
und die Kreisfrequenz $\omega = 1$. *Hilft uns wieder eine Symmetrie?* Es ist
$g(-1) = 0$, aber $g(1) = 1$, also ist $g$ weder gerade noch ungerade. Anders
als bei der Rechteckfunktion hilft auch keine Verschiebung nach unten, denn die
Rampe auf der rechten Seite ist kein Spiegelbild der Konstanten auf der linken.
Wir müssen also alle Koeffizienten ausrechnen.

Weil $g$ auf $[-\pi, 0)$ null ist, bleibt bei $a_k$ für $k \geq 1$ nur

\begin{equation*}
a_k = \frac{1}{\pi}\int_{0}^{\pi} t\cos(kt)\,dt.
\end{equation*}

Der Integrand ist ein Produkt aus $t$ und $\cos(kt)$. Bei der partiellen
Integration $\int u\,v'\,dt = u\,v - \int u'\,v\,dt$ wählen wir $u = t$, weil
die Ableitung $u' = 1$ den Faktor $t$ verschwinden lässt. Mit $v' = \cos(kt)$
ist $v = \frac{\sin(kt)}{k}$, und es folgt

\begin{equation*}
\int t\cos(kt)\,dt = \frac{t\sin(kt)}{k} - \int\frac{\sin(kt)}{k}\,dt
= \frac{t\sin(kt)}{k} + \frac{\cos(kt)}{k^2} + C.
\end{equation*}

Zur Probe leiten wir ab. Mit der Produktregel ergibt sich
$\frac{\sin(kt)}{k} + t\cos(kt) - \frac{\sin(kt)}{k} = t\cos(kt)$, wie
gewünscht. Genauso berechnen wir die Stammfunktion von $t\sin(kt)$.

```{admonition} Welche Stammfunktionen brauchen wir?
:class: note
Für $k \neq 0$ gilt

\begin{align*}
\int t\cos(kt)\,dt &= \frac{t\sin(kt)}{k} + \frac{\cos(kt)}{k^2} + C, \\
\int t\sin(kt)\,dt &= -\frac{t\cos(kt)}{k} + \frac{\sin(kt)}{k^2} + C.
\end{align*}
```

Wir setzen die Grenzen $0$ und $\pi$ ein und verwenden $\sin(k\pi) = 0$ und
$\cos(k\pi) = (-1)^k$. An der unteren Grenze bleibt nur
$\frac{\cos(0)}{k^2} = \frac{1}{k^2}$ übrig, und wir erhalten

\begin{equation*}
a_k = \frac{1}{\pi}\left[\frac{t\sin(kt)}{k} + \frac{\cos(kt)}{k^2}
\right]_{0}^{\pi}
= \frac{1}{\pi}\left(0 + \frac{(-1)^k}{k^2} - \frac{1}{k^2}\right)
= \frac{(-1)^k - 1}{\pi k^2}.
\end{equation*}

Für gerades $k$ ist der Zähler null. Für ungerades $k$ ist er $-2$, und es gilt
$a_k = -\frac{2}{\pi k^2}$. Insbesondere ist $a_1 = -\frac{2}{\pi}$ und
$a_3 = -\frac{2}{9\pi}$.

## Wie sieht die Fourierreihe der Rampe aus?

Es fehlen noch $a_0$ und die $b_k$. Für $a_0$ brauchen wir keine partielle
Integration:

\begin{equation*}
a_0 = \frac{1}{\pi}\int_{0}^{\pi} t\,dt = \frac{1}{\pi} \cdot \frac{\pi^2}{2}
= \frac{\pi}{2}.
\end{equation*}

Der Mittelwert ist also $\frac{a_0}{2} = \frac{\pi}{4}$. Das passt zum Graphen.
Auf der einen Hälfte der Periode ist $g$ null, und auf der anderen steigt $g$
gleichmäßig von $0$ bis $\pi$ und liegt dort im Mittel bei $\frac{\pi}{2}$.
Über die ganze Periode ergibt das $\frac{1}{2} \cdot \frac{\pi}{2} =
\frac{\pi}{4}$. Für die Sinuskoeffizienten verwenden wir die zweite
Stammfunktion. An der unteren Grenze ist alles null, und an der oberen bleibt
nur der erste Summand:

\begin{equation*}
b_k = \frac{1}{\pi}\left[-\frac{t\cos(kt)}{k} + \frac{\sin(kt)}{k^2}
\right]_{0}^{\pi}
= \frac{1}{\pi} \cdot \left(-\frac{\pi\,(-1)^k}{k}\right)
= \frac{(-1)^{k+1}}{k}.
\end{equation*}

Damit ist $b_1 = 1$, $b_2 = -\frac{1}{2}$, $b_3 = \frac{1}{3}$ und so weiter mit
wechselndem Vorzeichen. Diesmal sind Kosinus- und Sinuskoeffizienten von null
verschieden. Die Partialsumme $p_3$ enthält alle Summanden bis $k = 3$:

\begin{equation*}
p_3(t) = \frac{\pi}{4} - \frac{2}{\pi}\cos(t) + \sin(t) - \frac{1}{2}\sin(2t) -
\frac{2}{9\pi}\cos(3t) + \frac{1}{3}\sin(3t).
\end{equation*}

Die 1. Oberschwingung besteht hier nur aus dem Sinusanteil, weil $a_2 = 0$ ist.
Die ganze Fourierreihe schreiben wir wieder mit $2j - 1$ für die ungeraden
Zahlen:

\begin{equation*}
S_g(t) = \frac{\pi}{4} - \frac{2}{\pi}\sum_{j=1}^{\infty}
\frac{\cos\big((2j - 1)t\big)}{(2j - 1)^2} +
\sum_{k=1}^{\infty} \frac{(-1)^{k+1}}{k}\sin(kt).
\end{equation*}

```{figure} pics/ramp_partial_sums.svg
---
name: ramp_partial_sums
width: 100%
---
Darstellung der Rampe $g$ und der Partialsummen $p_3$ und $p_{15}$ ihrer
Fourierreihe.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

## Stimmt das Ergebnis?

Bei so vielen Vorzeichen lohnt sich eine Probe. An der Stelle $t = 0$ ist $g$
stetig mit $g(0) = 0$. Alle Sinusschwingungen sind dort null, und alle
Kosinusschwingungen sind $1$. Es bleibt

\begin{equation*}
S_g(0) = \frac{\pi}{4} - \frac{2}{\pi}\left(1 + \frac{1}{9} + \frac{1}{25} +
\ldots\right).
\end{equation*}

Die Partialsummen sind $p_1(0) \approx 0.149$, $p_3(0) \approx 0.078$,
$p_5(0) \approx 0.053$ und $p_{15}(0) \approx 0.020$. Sie nähern sich also dem
richtigen Wert $0$, wenn auch langsam. In der Analysis zeigt man, dass die
Summe der Kehrwerte aller ungeraden Quadratzahlen den Wert $\frac{\pi^2}{8}$
hat. Damit ist $S_g(0) = \frac{\pi}{4} - \frac{2}{\pi} \cdot \frac{\pi^2}{8} =
0$ genau. *Und an der Sprungstelle $t = \pi$?* Dort ist $\cos\big((2j - 1)\pi\big)
= -1$, und wir erhalten

\begin{equation*}
S_g(\pi) = \frac{\pi}{4} + \frac{2}{\pi} \cdot \frac{\pi^2}{8} = \frac{\pi}{2}.
\end{equation*}

Das ist wie bei der Rechteckfunktion die Mitte zwischen dem Wert $\pi$ links vom
Sprung und dem Wert $0$ rechts davon.

Ein Vergleich der Koeffizienten zeigt noch etwas. Die von null verschiedenen
Kosinuskoeffizienten $a_k = -\frac{2}{\pi k^2}$ werden wie $\frac{1}{k^2}$
kleiner, die Sinuskoeffizienten $b_k$ dagegen nur wie $\frac{1}{k}$, so wie bei
der Rechteckfunktion. Wie schnell die Koeffizienten abnehmen, hängt mit den
Sprüngen der Funktion zusammen. Diesem Zusammenhang gehen wir in Kapitel 14.2
nach. Unsere beiden Rechnungen folgen demselben Ablauf, den wir zum Schluss
zusammenfassen.

```{admonition} Wie berechnen wir eine Fourierreihe?
:class: note
1. Periode $T$ und Kreisfrequenz $\omega = \frac{2\pi}{T}$ bestimmen und die
   Funktion über einige Perioden skizzieren.
2. Symmetrie prüfen und überlegen, welche Koeffizienten null sein müssen.
3. $a_0$ berechnen und $\frac{a_0}{2}$ mit dem Mittelwert am Graphen
   vergleichen.
4. $a_k$ und $b_k$ berechnen: Integral an den Grenzen der Stücke aufteilen,
   bei einem Faktor $t$ partiell integrieren und die Grenzen einsetzen. An den
   Grenzen $\pm\frac{T}{2}$ helfen $\sin(k\pi) = 0$ und
   $\cos(k\pi) = (-1)^k$. Danach nach geraden und ungeraden $k$
   unterscheiden.
5. Fourierreihe aufschreiben und an einer Stelle, an der die Funktion stetig
   ist, eine Probe machen.
```

## Zusammenfassung und Ausblick

Steht im Integranden ein Faktor $t$, so berechnen wir die Fourierkoeffizienten
mit partieller Integration und wählen $u = t$. Für die Rampe ergab sich
$a_0 = \frac{\pi}{2}$, $a_k = -\frac{2}{\pi k^2}$ für ungerades $k$ und
$b_k = \frac{(-1)^{k+1}}{k}$. Die Probe bei $t = 0$ bestätigt das Ergebnis, und
an der Sprungstelle $t = \pi$ trifft die Reihe wieder die Mitte des Sprungs.
Damit können wir die Fourierreihe stückweise linearer Funktionen berechnen. In
Kapitel 14.1 machen wir die Symmetrie zur Methode. Wir sehen dort, dass gerade
Funktionen reine Kosinusreihen und ungerade Funktionen reine Sinusreihen haben,
und dass sich der Rechenaufwand dann halbiert.
