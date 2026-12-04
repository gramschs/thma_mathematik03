---
authors:
  - name: Simone Gramsch
---

# 14.4 Periodische Erregung (Vertiefung)

```{admonition} Vertiefung
:class: advanced
Dieses Kapitel ist eine Vertiefung. Es ist optional und kein Prüfungsstoff der
CA-Tests.
```

Am Ende von Kapitel 12.3 haben wir angekündigt, dass wir mit den Fourierreihen
auch Störfunktionen behandeln können, die periodisch, aber keine reinen
Sinusfunktionen sind. Das lösen wir jetzt ein. Als Störfunktion nehmen wir die
Rechteckfunktion, die regelmäßig ein- und ausschaltet, und zerlegen sie in ihre
Schwingungen. Im Maschinenbau regen etwa Kolbenmaschinen und Pumpen die Bauteile
in ihrer Umgebung periodisch, aber nicht sinusförmig an. Man spricht dann von
einer periodischen Erregung.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können eine lineare DGL 2. Ordnung mit periodischer Störfunktion
  lösen, indem Sie die Störfunktion in ihre Fourierreihe zerlegen und das
  **Superpositionsprinzip** nutzen.
* [ ] Sie können erkennen, welche Schwingung einer periodischen Störfunktion
  eine **Resonanz** auslöst.
* [ ] Sie wissen, dass bei abklingenden homogenen Lösungen für große $t$ nur eine
  periodische Lösung übrig bleibt, der **eingeschwungene Zustand**.
```

## Wie antwortet eine DGL auf eine Fourierreihe?

Weil die Störfunktion von der Zeit abhängt, schreiben wir die DGL jetzt mit der
Variablen $t$, und $y'$ ist die Ableitung nach $t$. Wir betrachten

\begin{equation*}
y'' + 3y' + 2y = f(t)
\end{equation*}

mit der Rechteckfunktion $f$, die auf $[-\pi, 0)$ den Wert $0$ und auf
$[0, \pi)$ den Wert $1$ hat. Die linke Seite kennen wir seit Kapitel 11, die
homogene Lösung ist $y_h = C_1e^{-t} + C_2e^{-2t}$. Für $f$ gibt es aber keinen
Ansatz in unserer Tabelle. Stattdessen setzen wir die Fourierreihe

\begin{equation*}
S_f(t) = \frac{1}{2} + \frac{2}{\pi}\left(\sin(t) + \frac{\sin(3t)}{3} +
\frac{\sin(5t)}{5} + \ldots\right)
\end{equation*}

ein, die bis auf die Sprungstellen mit $f$ übereinstimmt. Nach dem
Superpositionsprinzip dürfen wir für jeden Summanden der rechten
Seite eine eigene partikuläre Lösung suchen und diese mit denselben Faktoren
addieren. Für die Konstante $\frac{1}{2}$ ist $y_p = \frac{1}{4}$, denn dann ist
$2y_p = \frac{1}{2}$. Für $\sin(kt)$ setzen wir wie in Kapitel 12.2
$y_p = A\sin(kt) + B\cos(kt)$ an. Mit $y_p'' = -k^2\,y_p$ und
$y_p' = kA\cos(kt) - kB\sin(kt)$ ergibt sich

\begin{equation*}
y_p'' + 3y_p' + 2y_p = \big((2 - k^2)A - 3kB\big)\sin(kt) +
\big(3kA + (2 - k^2)B\big)\cos(kt) \stackrel{!}{=} \sin(kt).
\end{equation*}

Der Koeffizientenvergleich liefert ein lineares Gleichungssystem für $A$ und $B$
mit der Determinante $N_k = (2 - k^2)^2 + 9k^2$, die immer positiv ist. Seine
Lösung ist $A = \frac{2 - k^2}{N_k}$ und $B = -\frac{3k}{N_k}$. Für $k = 1$ ist
$N_1 = 10$, und wir erhalten $\frac{1}{10}\big(\sin(t) - 3\cos(t)\big)$, das
Zehntel der Lösung, die wir für die Störfunktion $10\sin(t)$ schon kennen. Für
$k = 3$ ist $N_3 = 49 + 81 = 130$. Insgesamt ergibt sich

\begin{equation*}
y_p(t) = \frac{1}{4} + \frac{2}{\pi}\left(\frac{\sin(t) - 3\cos(t)}{10} -
\frac{7\sin(3t) + 9\cos(3t)}{3 \cdot 130} + \ldots\right).
\end{equation*}

Dass wir unendlich viele partikuläre Lösungen auf diese Weise addieren dürfen,
zeigt man in der Analysis. Die Summanden werden hier sehr schnell klein, wie wir
im dritten Abschnitt sehen.

```{admonition} Wie lösen wir eine DGL mit periodischer Störfunktion?
:class: note
1. Die Fourierreihe der Störfunktion aufstellen.
2. Für jeden Summanden der Fourierreihe eine partikuläre Lösung mit dem Ansatz
   vom Typ der rechten Seite bestimmen und dabei auf den Resonanzfall achten.
3. Die partikulären Lösungen mit den Fourierkoeffizienten als Faktoren addieren
   und die homogene Lösung ergänzen.
```

## Welche Schwingung trifft die Resonanz?

Jetzt lassen wir die Dämpfung weg und betrachten wie in Kapitel 12.3 die DGL
$y'' + 9y = f(t)$ mit der Eigenkreisfrequenz $\omega_0 = 3$. Für die Konstante
ist $y_p = \frac{1}{18}$, und für $\sin(kt)$ mit $k \neq 3$ kennen wir die
partikuläre Lösung $\frac{\sin(kt)}{9 - k^2}$. Für $k = 3$ liegt der
Resonanzfall vor, und die partikuläre Lösung ist $-\frac{t}{6}\cos(3t)$.
Zusammen ergibt sich

\begin{equation*}
y_p(t) = \frac{1}{18} + \frac{2}{\pi}\left(\frac{\sin(t)}{8} -
\frac{t}{18}\cos(3t) - \frac{\sin(5t)}{80} - \frac{\sin(7t)}{280} - \ldots
\right).
\end{equation*}

Die Grundschwingung der Rechteckfunktion hat die Kreisfrequenz $1$ und liegt
weit von $\omega_0 = 3$ entfernt. *Trotzdem wachsen die Ausschläge über alle
Grenzen?* Ja, denn in der Rechteckfunktion steckt auch die Schwingung
$\frac{2}{3\pi}\sin(3t)$, und die trifft die Eigenkreisfrequenz genau. Der
Summand $-\frac{t}{9\pi}\cos(3t)$ wächst mit $t$.

Ganz anders verhält sich $y'' + 4y = f(t)$ mit $\omega_0 = 2$. Die Schwingung mit
$k = 2$ würde hier eine Resonanz auslösen. In der Rechteckfunktion kommt sie aber
nicht vor, denn $a_2$ und $b_2$ sind null. Alle Summanden haben die Form
$\frac{\sin(kt)}{4 - k^2}$ mit ungeradem $k$, und es ergibt sich die beschränkte
Lösung

\begin{equation*}
y_p(t) = \frac{1}{8} + \frac{2}{\pi}\left(\frac{\sin(t)}{3} -
\frac{\sin(3t)}{15} - \frac{\sin(5t)}{105} - \ldots\right).
\end{equation*}

Die Abbildung zeigt für beide DGL die Lösung mit $y(0) = 0$ und $y'(0) = 0$. Für
$y'' + 4y = f(t)$ können wir sie sogar direkt angeben. Auf $[0, \pi)$ ist
$f = 1$, und $y = \frac{1}{4}\big(1 - \cos(2t)\big)$ erfüllt dort
$y'' + 4y = \cos(2t) + 1 - \cos(2t) = 1$ mit $y(0) = 0$ und $y'(0) = 0$. Bei
$t = \pi$ ist wieder $y = 0$ und $y' = \frac{1}{2}\sin(2\pi) = 0$. Auf
$[\pi, 2\pi)$ ist $f = 0$, und die Lösung bleibt in Ruhe, bis die Störfunktion
wieder einschaltet. Die Ausschläge liegen also immer zwischen $0$ und
$\frac{1}{2}$.

```{figure} pics/rectangle_resonance.svg
---
name: rectangle_resonance
width: 100%
---
Darstellung der Lösungen von $y'' + 4y = f(t)$ und $y'' + 9y = f(t)$ mit
$y(0) = 0$, $y'(0) = 0$ für die Rechteckfunktion $f$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

```{admonition} Wann löst eine periodische Störfunktion eine Resonanz aus?
:class: note
Sei $g$ eine periodische Störfunktion mit der Kreisfrequenz $\omega$ und den
Fourierkoeffizienten $a_k$, $b_k$. Die DGL $y'' + \omega_0^2\,y = g(t)$ hat
unbeschränkt wachsende Lösungen, wenn $\omega_0 = k\omega$ für ein $k$ gilt, bei
dem $a_k$ oder $b_k$ nicht null ist. Ob die Grundschwingung nahe an
$\omega_0$ liegt, entscheidet also nicht allein.
```

## Was bleibt für große $t$ übrig?

Zurück zur gedämpften DGL $y'' + 3y' + 2y = f(t)$. Ihre allgemeine Lösung ist
$y = C_1e^{-t} + C_2e^{-2t} + y_p$. Die homogenen Lösungen klingen ab, schon bei
$t = 2\pi$ ist $e^{-t} \approx 0.0019$. Egal mit welchen Anfangswerten wir
starten, nach kurzer Zeit bleibt nur $y_p$ übrig. Diese Lösung ist periodisch mit
derselben Periode $2\pi$ wie die Störfunktion und heißt
**eingeschwungener Zustand**. Die Abbildung zeigt die Lösung mit $y(0) = 1$ und
$y'(0) = 0$. Nach etwa einer Periode ist sie von $y_p$ nicht mehr zu
unterscheiden.

```{figure} pics/steady_state.svg
---
name: steady_state
width: 100%
---
Darstellung der Rechteckfunktion $f$, der Lösung von
$y'' + 3y' + 2y = f(t)$ mit $y(0) = 1$, $y'(0) = 0$ und des eingeschwungenen
Zustands $y_p$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

*Warum sieht $y_p$ so viel glatter aus als $f$?* Die Schwingung $A\sin(kt) +
B\cos(kt)$ aus dem ersten Abschnitt hat die Amplitude
$\sqrt{A^2 + B^2} = \frac{1}{\sqrt{N_k}}$. Multipliziert mit dem
Fourierkoeffizienten $\frac{2}{k\pi}$ ergibt das die Amplituden $0.201$ für
$k = 1$, $0.0186$ für $k = 3$ und $0.0046$ für $k = 5$. In der Rechteckfunktion
ist die Schwingung mit $k = 3$ noch ein Drittel so stark wie die
Grundschwingung, in $y_p$ nur noch etwa ein Elftel. Weil
$N_k = k^4 + 5k^2 + 4$ wie $k^4$ wächst, werden die Koeffizienten von $y_p$ wie
$\frac{1}{k^3}$ kleiner statt wie $\frac{1}{k}$. Die DGL dämpft also hohe
Frequenzen besonders stark, und $y_p$ ist fast eine reine Schwingung um den
Mittelwert $\frac{1}{4}$. Tatsächlich liegt $y_p$ zwischen etwa $0.04$ und
$0.46$, also ungefähr bei $\frac{1}{4} \pm 0.2$.

## Zusammenfassung und Ausblick

Eine periodische Störfunktion zerlegen wir in ihre Fourierreihe und lösen die
DGL für jeden Summanden einzeln. Nach dem Superpositionsprinzip ergibt die Summe
eine partikuläre Lösung. Ohne Dämpfung löst jede Schwingung der Störfunktion,
deren Kreisfrequenz die Eigenkreisfrequenz trifft, eine Resonanz aus. Bei
$y'' + 9y$ war das die Schwingung mit $k = 3$, während $y'' + 4y$ beschränkt
blieb, weil die Rechteckfunktion keine Schwingung mit $k = 2$ enthält. Mit
Dämpfung bleibt für große $t$ nur der eingeschwungene Zustand übrig, und die
hohen Frequenzen werden stark gedämpft. Viele Signale in der Technik sind
allerdings gar nicht periodisch, etwa ein einzelner Stoß. Für sie wird aus der
Fourierreihe die Fouriertransformation, bei der die Summe über die
Kreisfrequenzen $k\omega$ zu einem Integral über alle Kreisfrequenzen wird. Ihr
und der verwandten Laplace-Transformation begegnen wir in der Regelungstechnik
und der Signalverarbeitung wieder.
