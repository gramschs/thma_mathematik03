---
authors:
  - name: Simone Gramsch
---

# 14.3 Die komplexe Fourierreihe (Vertiefung)

```{admonition} Vertiefung
:class: advanced
Dieses Kapitel ist eine Vertiefung. Es ist optional und kein Prüfungsstoff der
CA-Tests.
```

Bisher gehören zu jeder Kreisfrequenz $k\omega$ einer Fourierreihe zwei
Koeffizienten, nämlich $a_k$ und $b_k$. In Kapitel 12.1 hat uns die eulersche
Formel geholfen, Kosinus und Sinus in einer einzigen komplexen
Exponentialfunktion zusammenzufassen. Dasselbe machen wir jetzt mit der
Fourierreihe und erhalten einen einzigen Koeffizienten pro Frequenz. Im
Maschinenbau zeigen Messgeräte zur Schwingungsdiagnose genau diese Darstellung,
und die schnelle Fouriertransformation (FFT), mit der sie rechnen, arbeitet
durchweg komplex.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können $\cos(\varphi)$ und $\sin(\varphi)$ mit der eulerschen Formel
  durch $e^{i\varphi}$ und $e^{-i\varphi}$ ausdrücken.
* [ ] Sie kennen die **komplexe Fourierreihe** und die Formel für die
  **komplexen Fourierkoeffizienten** $c_k$.
* [ ] Sie können zwischen den Koeffizienten $a_k$, $b_k$ und $c_k$ umrechnen.
* [ ] Sie können das **Amplitudenspektrum** einer periodischen Funktion aus den
  Beträgen $|c_k|$ aufstellen und deuten.
```

## Wie kommt die komplexe Exponentialfunktion in die Fourierreihe?

Die eulersche Formel $e^{i\varphi} = \cos(\varphi) + i\sin(\varphi)$ gilt für
jede reelle Zahl $\varphi$, also auch für $-\varphi$. Weil der Kosinus gerade und
der Sinus ungerade ist, folgt $e^{-i\varphi} = \cos(\varphi) - i\sin(\varphi)$.
Addieren wir beide Gleichungen, fällt der Sinus heraus. Subtrahieren wir sie,
fällt der Kosinus heraus. Es ergibt sich

\begin{equation*}
\cos(\varphi) = \frac{e^{i\varphi} + e^{-i\varphi}}{2}, \qquad
\sin(\varphi) = \frac{e^{i\varphi} - e^{-i\varphi}}{2i}.
\end{equation*}

Das wenden wir auf die erste Schwingung der Rechteckfunktion $f$ mit den Werten
$0$ und $1$ an. Mit $b_1 = \frac{2}{\pi}$ und $\frac{1}{i} = -i$ erhalten wir

\begin{equation*}
\frac{2}{\pi}\sin(t) = \frac{2}{\pi} \cdot \frac{e^{it} - e^{-it}}{2i}
= -\frac{i}{\pi}\,e^{it} + \frac{i}{\pi}\,e^{-it}.
\end{equation*}

Die reelle Schwingung zerfällt in zwei komplexe Exponentialfunktionen mit den
Kreisfrequenzen $1$ und $-1$, und vor jeder steht eine einzige komplexe Zahl.
Genauso zerlegen wir einen beliebigen Summanden der Fourierreihe:

\begin{align*}
a_k\cos(k\omega t) + b_k\sin(k\omega t)
&= \frac{a_k}{2}\big(e^{ik\omega t} + e^{-ik\omega t}\big) +
\frac{b_k}{2i}\big(e^{ik\omega t} - e^{-ik\omega t}\big) \\
&= \frac{a_k - i\,b_k}{2}\,e^{ik\omega t} +
\frac{a_k + i\,b_k}{2}\,e^{-ik\omega t}.
\end{align*}

Die Zahlen vor den Exponentialfunktionen nennen wir $c_k = \frac{a_k - i\,b_k}{2}$
und $c_{-k} = \frac{a_k + i\,b_k}{2}$, und für den Mittelwert setzen wir
$c_0 = \frac{a_0}{2}$. Lassen wir den Index $k$ von $-\infty$ bis $\infty$
laufen, passt die ganze Fourierreihe in eine einzige Summe.

```{admonition} Was ist ... die komplexe Fourierreihe?
:class: note
Sei $f$ eine periodische Funktion mit Periode $T$ und $\omega = \frac{2\pi}{T}$.
Die Reihe

\begin{equation*}
S_f(t) = \sum_{k=-\infty}^{\infty} c_k\,e^{ik\omega t}
\end{equation*}

mit $c_0 = \frac{a_0}{2}$, $c_k = \frac{a_k - i\,b_k}{2}$ und
$c_{-k} = \frac{a_k + i\,b_k}{2}$ für $k \geq 1$ heißt **komplexe Fourierreihe**
von $f$. Die Zahlen $c_k$ heißen **komplexe Fourierkoeffizienten**. Für eine
reellwertige Funktion ist $c_{-k}$ die konjugiert komplexe Zahl zu $c_k$. Die
Summanden zu $k$ und $-k$ fassen wir dabei immer zusammen, summieren also von
$-n$ bis $n$ und lassen dann $n$ gegen unendlich gehen.
```

Für die Rechteckfunktion ist $a_0 = 1$, $a_k = 0$ und $b_k = \frac{2}{k\pi}$ für
ungerades $k$. Damit ist $c_0 = \frac{1}{2}$, und für ungerades $k \geq 1$ gilt
$c_k = -\frac{i}{k\pi}$ und $c_{-k} = \frac{i}{k\pi}$. Für $k = 1$ sind das genau
die Zahlen $-\frac{i}{\pi}$ und $\frac{i}{\pi}$ aus unserer Zerlegung von
$\frac{2}{\pi}\sin(t)$. Die negativen Kreisfrequenzen sind dabei reine
Buchhaltung. Erst das Paar aus $c_k\,e^{ik\omega t}$ und $c_{-k}\,e^{-ik\omega t}$
ergibt zusammen eine reelle Schwingung.

## Wie berechnen wir die komplexen Koeffizienten?

Bisher haben wir die $c_k$ aus den reellen Koeffizienten gewonnen. Wir können
sie aber auch direkt berechnen. Setzen wir die Formeln für $a_k$ und $b_k$ in
$c_k = \frac{a_k - i\,b_k}{2}$ ein, so entsteht unter dem Integral der Ausdruck
$\cos(k\omega t) - i\sin(k\omega t)$, und das ist nach der eulerschen Formel
$e^{-ik\omega t}$:

\begin{equation*}
c_k = \frac{1}{2} \cdot \frac{2}{T}\int_{-T/2}^{T/2} f(t)\big(\cos(k\omega t) -
i\sin(k\omega t)\big)\,dt = \frac{1}{T}\int_{-T/2}^{T/2} f(t)\,e^{-ik\omega t}\,dt.
\end{equation*}

Dieselbe Formel gilt für $k = 0$, denn dann ist $e^{0} = 1$, und es kommt der
Mittelwert $\frac{a_0}{2}$ heraus. Sie gilt auch für negative $k$, denn mit $-k$
statt $k$ wechselt nur der Sinus sein Vorzeichen, und es entsteht
$\frac{a_k + i\,b_k}{2}$. Eine einzige Formel ersetzt also die beiden Formeln für
$a_k$ und $b_k$.

```{admonition} Wie berechnen wir die komplexen Fourierkoeffizienten?
:class: note
Für jede ganze Zahl $k$ gilt

\begin{equation*}
c_k = \frac{1}{T}\int_{-T/2}^{T/2} f(t)\,e^{-ik\omega t}\,dt.
\end{equation*}

Wie bei den reellen Koeffizienten dürfen wir über jedes Intervall der Länge $T$
integrieren. Umgekehrt gilt für $k \geq 1$

\begin{equation*}
a_k = c_k + c_{-k}, \qquad b_k = i\,\big(c_k - c_{-k}\big).
\end{equation*}
```

Wir berechnen die Koeffizienten der Rechteckfunktion jetzt direkt. Weil $f$ auf
$[-\pi, 0)$ null ist, bleibt für $k \neq 0$ nur das Integral über $[0, \pi)$. Die
Ableitung von $e^{-ikt}$ ist $-ik\,e^{-ikt}$, so wie wir es für komplexe
Exponenten bei der eulerschen Formel nachgeprüft haben. Also ist
$\frac{e^{-ikt}}{-ik}$ eine Stammfunktion, und es folgt

\begin{equation*}
c_k = \frac{1}{2\pi}\int_{0}^{\pi} e^{-ikt}\,dt
= \frac{1}{2\pi}\left[\frac{e^{-ikt}}{-ik}\right]_{0}^{\pi}
= \frac{1 - e^{-ik\pi}}{2\pi i k}.
\end{equation*}

Nach der eulerschen Formel ist
$e^{-ik\pi} = \cos(k\pi) - i\sin(k\pi) = (-1)^k$. Für gerades $k \neq 0$ ist der
Zähler also null. Für ungerades $k$ ist er $2$, und mit $\frac{1}{i} = -i$
ergibt sich $c_k = \frac{2}{2\pi i k} = -\frac{i}{k\pi}$. Das gilt auch für
negative ungerade $k$, etwa $c_{-1} = -\frac{i}{-\pi} = \frac{i}{\pi}$. Für
$k = 0$ dürfen wir nicht durch $k$ teilen und rechnen direkt
$c_0 = \frac{1}{2\pi}\int_0^{\pi} 1\,dt = \frac{1}{2}$. Das sind genau die Werte,
die wir aus den reellen Koeffizienten erhalten haben. Zur Probe rechnen wir auch
zurück. Es ist $a_k = c_k + c_{-k} = -\frac{i}{k\pi} + \frac{i}{k\pi} = 0$ und
$b_k = i\big(-\frac{i}{k\pi} - \frac{i}{k\pi}\big) = -\frac{2i^2}{k\pi} =
\frac{2}{k\pi}$ für ungerades $k$.

Bei einer anderen Periode ändert sich nur $\omega$. Hat eine Funktion etwa die
Periode $T = 3$, so ist $\omega = \frac{2\pi}{3}$, und wir integrieren
$\frac{1}{3}\,f(t)\,e^{-2\pi i k t/3}$ über ein Intervall der Länge $3$, zum
Beispiel über $[0, 3)$.

## Was zeigt das Amplitudenspektrum?

Eine einzelne Schwingung $a_k\cos(k\omega t) + b_k\sin(k\omega t)$ lässt sich
als $A_k\sin(k\omega t + \varphi_k)$ mit einer Amplitude $A_k$ und einer
Verschiebung $\varphi_k$ schreiben. Nach dem Additionstheorem ist
$A_k\sin(k\omega t + \varphi_k) = A_k\cos(\varphi_k)\sin(k\omega t) +
A_k\sin(\varphi_k)\cos(k\omega t)$. Der Vergleich liefert
$b_k = A_k\cos(\varphi_k)$ und $a_k = A_k\sin(\varphi_k)$, und mit dem
trigonometrischen Pythagoras folgt $A_k = \sqrt{a_k^2 + b_k^2}$. Das ist genau
das Doppelte des Betrags von $c_k = \frac{a_k - i\,b_k}{2}$, also
$A_k = 2\,|c_k|$.

Bei der Rampe ist $a_1 = -\frac{2}{\pi}$ und $b_1 = 1$. Ihre
Grundschwingung hat also die Amplitude
$A_1 = \sqrt{\frac{4}{\pi^2} + 1} \approx 1.19$ und ist damit etwas stärker, als
$b_1 = 1$ allein vermuten lässt. Mit $|c_1| \approx 0.59$ enthält der Betrag
eines einzigen komplexen Koeffizienten diese Information schon vollständig.
Deshalb trägt man die Beträge $|c_k|$ in einem Diagramm auf.

```{admonition} Was ist ... das Amplitudenspektrum?
:class: note
Das **Amplitudenspektrum** einer periodischen Funktion ist die Darstellung der
Beträge $|c_k|$ über $k \in \mathbb{Z}$ oder über den Kreisfrequenzen
$k\omega$. Für eine reellwertige Funktion ist $|c_{-k}| = |c_k|$, und das
Spektrum ist symmetrisch zu $k = 0$. Für $k \geq 1$ ist die Amplitude der
Schwingung mit der Kreisfrequenz $k\omega$ gleich $A_k = 2\,|c_k|$, weil sie
sich auf die beiden Linien bei $k$ und $-k$ verteilt.
```

Für die Rechteckfunktion ist $|c_0| = \frac{1}{2}$ und
$|c_k| = \frac{1}{|k|\pi}$ für ungerades $k$. Alle anderen Linien sind null. Das
Spektrum zeigt auf einen Blick, dass die Rechteckfunktion nur Schwingungen mit
ungeraden Vielfachen der Grundkreisfrequenz enthält. Ihre Höhen fallen wie
$\frac{1}{k}$ ab, wie es für eine Funktion mit Sprüngen nach Kapitel 14.2 sein
muss. Die Grundschwingung hat die Amplitude $A_1 = \frac{2}{\pi} \approx 0.64$,
die Schwingung mit $k = 3$ nur noch ein Drittel davon.

```{figure} pics/amplitude_spectrum.svg
---
name: amplitude_spectrum
---
Darstellung des Amplitudenspektrums der Rechteckfunktion $f$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

## Zusammenfassung und Ausblick

Mit der eulerschen Formel zerfällt jede Schwingung der Fourierreihe in zwei
komplexe Exponentialfunktionen mit den Kreisfrequenzen $k\omega$ und $-k\omega$.
Daraus entsteht die komplexe Fourierreihe mit einem einzigen Koeffizienten
$c_k$ pro Frequenz und der einzigen Formel
$c_k = \frac{1}{T}\int f(t)\,e^{-ik\omega t}\,dt$. Für die Rechteckfunktion ergab
sich $c_0 = \frac{1}{2}$ und $c_k = -\frac{i}{k\pi}$ für ungerades $k$. Die
Beträge $|c_k|$ bilden das Amplitudenspektrum. In der Regelungstechnik
begegnen wir der komplexen Exponentialfunktion wieder, wenn wir untersuchen,
wie ein System auf Schwingungen verschiedener Frequenz antwortet. Genau diese
Frage stellen wir im nächsten Kapitel für eine DGL 2. Ordnung mit der
Rechteckfunktion als Störfunktion.
