---
authors:
  - name: Simone Gramsch
---

# 13.1 Periodische Funktionen

In Kapitel 12.3 haben wir die DGL $y'' + 9y = \sin(\omega_g x)$ gelöst. Ihre
Störfunktion wiederholt sich nach einem festen Abstand immer wieder, sie ist
periodisch. Viele periodische Vorgänge sind aber keine reine Sinusfunktion,
etwa ein Signal, das regelmäßig ein- und ausgeschaltet wird. In diesem und den
folgenden Kapiteln lernen wir, solche Funktionen aus Sinus- und
Kosinusfunktionen zusammenzusetzen. Im Maschinenbau treten periodische
Funktionen überall dort auf, wo sich etwas dreht oder hin und her bewegt, etwa
bei Wellen, Kolben und Zahnrädern.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können prüfen, ob eine Funktion **periodisch** ist, und ihre
  **Periode** angeben.
* [ ] Sie können **Amplitude**, Periode und **Kreisfrequenz** einer Funktion
  $A\sin(\omega t + \varphi)$ ablesen und mit $T = \frac{2\pi}{\omega}$
  umrechnen.
* [ ] Sie können eine auf einem Intervall gegebene Funktion **periodisch
  fortsetzen** und ihre Werte an beliebigen Stellen bestimmen.
* [ ] Sie können entscheiden, ob eine Funktion **gerade**, **ungerade** oder
  keines von beiden ist.
* [ ] Sie können Integrale über symmetrische Intervalle mit Hilfe der Symmetrie
  vereinfachen.
```

## Wann wiederholt sich eine Funktion?

Periodische Funktionen beschreiben meistens Vorgänge, die in der Zeit ablaufen.
Deshalb nennen wir die Variable ab jetzt $t$ statt $x$. Den Graphen von
$\sin(t)$ kennen wir: Nach $2\pi$ wiederholt er sich, denn es gilt
$\sin(t + 2\pi) = \sin(t)$ für alle $t$. Bei $\sin(2t)$ geht es schneller.
Verschieben wir $t$ um $\pi$, so ist

\begin{equation*}
\sin\big(2(t + \pi)\big) = \sin(2t + 2\pi) = \sin(2t).
\end{equation*}

Der Graph von $\sin(2t)$ wiederholt sich also schon nach $\pi$. Natürlich
wiederholt er sich dann auch nach $2\pi$, $3\pi$ und jedem anderen Vielfachen
von $\pi$, aber $\pi$ ist der kleinste solche Abstand.

```{admonition} Was ist ... eine periodische Funktion?
:class: note
Eine Funktion $f: \mathbb{R} \to \mathbb{R}$ heißt **periodisch**, wenn es eine
Zahl $T > 0$ gibt mit

\begin{equation*}
f(t + T) = f(t) \quad \text{für alle } t \in \mathbb{R}.
\end{equation*}

Die kleinste solche Zahl $T$ heißt **Periode** von $f$. Mit $T$ gilt auch
$f(t + nT) = f(t)$ für alle ganzen Zahlen $n \in \mathbb{Z}$.
```

Was passiert, wenn wir zwei periodische Funktionen addieren? Wir betrachten
$f(t) = \sin(2t) + \cos(t)$. Der erste Summand wiederholt sich nach $\pi$, der
zweite erst nach $2\pi$. Nach $2\pi$ sind beide wieder am Anfang, also ist
$f(t + 2\pi) = f(t)$ und $f$ ist periodisch. *Reicht vielleicht schon $\pi$?*
Wir setzen ein und erhalten
$f(t + \pi) = \sin(2t + 2\pi) + \cos(t + \pi) = \sin(2t) - \cos(t)$. Das stimmt
nicht für alle $t$ mit $f(t)$ überein, etwa ist $f(0) = 1$, aber
$f(\pi) = -1$. Die Periode von $f$ ist also $2\pi$. Eine Funktion wie
$t^2 + 1$ ist dagegen nicht periodisch, denn sie wächst für große $t$ über alle
Grenzen und kann ihre Werte nicht wiederholen.

Eine Sinusfunktion beschreiben wir durch drei Kenngrößen. Die Funktion
$f(t) = 3\sin(2t)$ schwankt zwischen $-3$ und $3$, ihr größter Ausschlag ist
also $3$. Ihre Periode ist $\pi$, wie wir eben gesehen haben. Auf einem
Intervall der Länge $2\pi$ führt sie deshalb genau zwei volle Schwingungen aus,
und das ist der Faktor $2$ vor dem $t$. Allgemein wächst das Argument von
$\sin(\omega t)$ um $2\pi$, wenn $t$ um $\frac{2\pi}{\omega}$ wächst.

```{admonition} Was sind ... Amplitude und Kreisfrequenz?
:class: note
Für $A > 0$ und $\omega > 0$ hat die Funktion

\begin{equation*}
f(t) = A\sin(\omega t + \varphi)
\end{equation*}

die **Amplitude** $A$ und die Periode $T = \frac{2\pi}{\omega}$. Die Zahl
$\omega = \frac{2\pi}{T}$ heißt **Kreisfrequenz**. Sie gibt an, wie viele
Schwingungen in ein Intervall der Länge $2\pi$ passen. Die Zahl $\varphi$
verschiebt den Graphen nach links oder rechts und ändert weder Amplitude noch
Periode. Dasselbe gilt für $A\cos(\omega t + \varphi)$. Auch bei jeder anderen
periodischen Funktion mit Periode $T$ nennen wir $\omega = \frac{2\pi}{T}$ ihre
Kreisfrequenz.
```

Für $f(t) = 3\sin(2t)$ lesen wir die Amplitude $A = 3$ und die Kreisfrequenz
$\omega = 2$ ab. Die Periode ist $T = \frac{2\pi}{2} = \pi$. Zur Probe setzen wir
ein und erhalten $f(t + \pi) = 3\sin(2t + 2\pi) = 3\sin(2t) = f(t)$. Die
Abbildung zeigt die Amplitude als größten Ausschlag und die Periode als Abstand
zweier benachbarter Maxima. Jetzt können wir auch die Zahlen aus Kapitel 12
deuten. Die homogenen Lösungen $\cos(3x)$ und $\sin(3x)$ von $y'' + 9y = 0$
haben die Kreisfrequenz $\omega_0 = 3$, und die Störfunktion
$\sin(\omega_g x)$ hat die Kreisfrequenz $\omega_g$. Die Resonanz mit immer
größeren Ausschlägen trat genau dann auf, wenn beide Kreisfrequenzen gleich
waren.

```{figure} pics/sine_amplitude_period.svg
---
name: sine_amplitude_period
---
Darstellung von $f(t) = 3\sin(2t)$ mit Amplitude und Periode.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

## Wie setzen wir eine Funktion periodisch fort?

Oft kennen wir eine Funktion nur auf einem Intervall und wissen, dass sie sich
danach wiederholt. Als Beispiel nehmen wir ein Signal, das abwechselnd für die
Dauer $\pi$ aus- und eingeschaltet ist. Auf dem Intervall $[-\pi, \pi)$ der
Länge $2\pi$ beschreiben wir es durch

\begin{equation*}
f(t) = \begin{cases} 0, & -\pi \leq t < 0, \\ 1, & \phantom{-}0 \leq t < \pi.
\end{cases}
\end{equation*}

Außerhalb dieses Intervalls soll sich das Muster mit der Periode $T = 2\pi$
wiederholen, also $f(t + 2\pi) = f(t)$. Diese Funktion nennen wir die
**Rechteckfunktion**. Sie begleitet uns durch das ganze Kapitel.

*Welchen Wert hat $f$ an der Stelle $t = 7$?* Die Stelle liegt nicht in
$[-\pi, \pi)$, denn $\pi \approx 3.14$. Wir ziehen deshalb die Periode ab und
erhalten $7 - 2\pi \approx 0.72$. Diese Zahl liegt in $[0, \pi)$, also ist
$f(7) = f(7 - 2\pi) = 1$. Bei $t = 10$ müssen wir zweimal abziehen. Nach dem
ersten Mal ist $10 - 2\pi \approx 3.72$, und das ist noch größer als $\pi$.
Nach dem zweiten Mal ist $10 - 4\pi \approx -2.57$, und diese Zahl liegt in
$[-\pi, 0)$. Also ist $f(10) = 0$. Bei negativen Stellen addieren wir die
Periode, etwa ist $-4 + 2\pi \approx 2.28$ und damit $f(-4) = 1$.

```{admonition} Was ist ... die periodische Fortsetzung?
:class: note
Sei $g$ eine Funktion auf einem Intervall $[a, a + T)$ der Länge $T > 0$. Die
**periodische Fortsetzung** von $g$ ist die Funktion

\begin{equation*}
f(t) = g(t - nT),
\end{equation*}

bei der wir die ganze Zahl $n$ so wählen, dass $t - nT$ in $[a, a + T)$ liegt.
Sie stimmt auf $[a, a + T)$ mit $g$ überein und erfüllt $f(t + T) = f(t)$ für
alle $t$. Kurz schreiben wir dafür $f(t + nT) = f(t)$ mit $n \in \mathbb{Z}$.
```

Bei der Rechteckfunktion ist $a = -\pi$ und $T = 2\pi$, und für $t = 10$ haben
wir oben $n = 2$ gewählt. *Warum ist das Intervall rechts offen?* Nehmen wir
den Rand $\pi$ dazu und setzen dort wie auf $[0, \pi)$ den Wert $1$, so
widerspricht das der Periodizität. Aus $f(\pi) = f(\pi - 2\pi) = f(-\pi)$ folgt
nämlich $f(\pi) = 0$. Mit einem halboffenen Intervall bekommt jede Stelle genau
einen Wert. In der Abbildung markiert ein voller Punkt einen Wert, der dazugehört,
und ein leerer Punkt einen, der nicht dazugehört.

```{figure} pics/rectangle_continuation.svg
---
name: rectangle_continuation
width: 100%
---
Darstellung der periodisch fortgesetzten Rechteckfunktion mit dem
Grundintervall $[-\pi, \pi)$ und der Stelle $t = 7$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

## Wann ist eine Funktion gerade oder ungerade?

Der Graph von $\cos(t)$ ist spiegelsymmetrisch zur $y$-Achse, denn es gilt
$\cos(-t) = \cos(t)$. Dasselbe gilt für $t^2$. Der Graph von $\sin(t)$ ist
dagegen punktsymmetrisch zum Ursprung, denn es gilt $\sin(-t) = -\sin(t)$.
Dasselbe gilt für $t^3$. Weil die Beispiele $t^2$ und $t^3$ gerade und ungerade
Exponenten haben, tragen diese Symmetrien die folgenden Namen.

```{admonition} Was sind ... gerade und ungerade Funktionen?
:class: note
Eine Funktion $f$ heißt **gerade**, wenn $f(-t) = f(t)$ für alle $t$ gilt. Ihr
Graph ist spiegelsymmetrisch zur $y$-Achse.

Eine Funktion $f$ heißt **ungerade**, wenn $f(-t) = -f(t)$ für alle $t$ gilt.
Ihr Graph ist punktsymmetrisch zum Ursprung.
```

Für eine ungerade Funktion folgt aus $f(-0) = -f(0)$ sofort $f(0) = 0$. Bei
Produkten verhalten sich die Symmetrien wie Vorzeichen. Für $f(t) = t^2\sin(t)$
ist zum Beispiel

\begin{equation*}
f(-t) = (-t)^2\sin(-t) = -t^2\sin(t) = -f(t).
\end{equation*}

Das Produkt einer geraden und einer ungeraden Funktion ist also ungerade, so wie
das Produkt von $+1$ und $-1$ negativ ist. Ebenso ist das Produkt zweier gerader
oder zweier ungerader Funktionen gerade, etwa $t \cdot \sin(t)$. Diese Regeln
brauchen wir gleich beim Integrieren.

*Was nützt uns die Symmetrie beim Integrieren?* Bei einer ungeraden Funktion
liegt die Fläche links der $y$-Achse genau gespiegelt unter der $t$-Achse, wenn
sie rechts darüber liegt, und umgekehrt. Über ein symmetrisches Intervall
$[-a, a]$ heben sich beide Teile auf. Bei einer geraden Funktion sind beide
Teile gleich, und wir können das halbe Intervall verdoppeln.

```{admonition} Wie hilft Symmetrie beim Integrieren?
:class: note
Für $a > 0$ gilt

\begin{equation*}
\int_{-a}^{a} f(t)\,dt = 0, \quad \text{wenn } f \text{ ungerade ist}, \qquad
\int_{-a}^{a} f(t)\,dt = 2\int_{0}^{a} f(t)\,dt, \quad \text{wenn } f
\text{ gerade ist}.
\end{equation*}
```

Damit ist $\int_{-\pi}^{\pi} t^2\sin(t)\,dt = 0$, ganz ohne zweimalige partielle
Integration. Für die gerade Funktion $t^2$ ist
$\int_{-1}^{1} t^2\,dt = 2\int_0^1 t^2\,dt = 2 \cdot \frac{1}{3} = \frac{2}{3}$,
und das bestätigt die direkte Rechnung
$\big[\frac{t^3}{3}\big]_{-1}^{1} = \frac{1}{3} + \frac{1}{3}$.

Und die Rechteckfunktion? Es ist $f(-1) = 0$, aber $f(1) = 1$. Damit gilt weder
$f(-1) = f(1)$ noch $f(-1) = -f(1)$, und $f$ ist weder gerade noch ungerade.
Verschieben wir den Graphen aber um $\frac{1}{2}$ nach unten, so nimmt
$h(t) = f(t) - \frac{1}{2}$ auf $(-\pi, 0)$ den Wert $-\frac{1}{2}$ und auf
$(0, \pi)$ den Wert $\frac{1}{2}$ an. Außerhalb der Sprungstellen
$0, \pm\pi, \pm 2\pi, \ldots$ gilt also $h(-t) = -h(t)$. An den Sprungstellen
selbst stimmt das nicht, denn $h(0) = \frac{1}{2}$ ist nicht null. Einzelne
Punkte ändern aber kein Integral, und deshalb dürfen wir $h$ beim Integrieren
wie eine ungerade Funktion behandeln. Es folgt

\begin{equation*}
\int_{-\pi}^{\pi} f(t)\,dt
= \int_{-\pi}^{\pi} \frac{1}{2}\,dt + \int_{-\pi}^{\pi} h(t)\,dt
= \pi + 0 = \pi.
\end{equation*}

Die direkte Rechnung bestätigt das, denn $f$ ist nur auf $[0, \pi)$ von null
verschieden, und dort ist $\int_0^{\pi} 1\,dt = \pi$.

## Zusammenfassung und Ausblick

Eine periodische Funktion wiederholt sich nach ihrer Periode $T$. Bei
$A\sin(\omega t + \varphi)$ lesen wir die Amplitude $A$ und die Kreisfrequenz
$\omega$ ab, und es gilt $T = \frac{2\pi}{\omega}$. Eine Funktion auf einem
Intervall der Länge $T$ setzen wir periodisch fort, indem wir das Muster immer
wieder aneinanderhängen. Gerade und ungerade Funktionen erkennen wir an
$f(-t) = \pm f(t)$, und über symmetrische Intervalle vereinfacht die Symmetrie
das Integrieren. Die Rechteckfunktion ist weder gerade noch ungerade, wird es
aber nach einer Verschiebung um $\frac{1}{2}$ bis auf die Sprungstellen. Im
nächsten Kapitel setzen wir
Sinus- und Kosinusfunktionen mit verschiedenen Kreisfrequenzen zusammen. *Kann
eine Summe glatter Schwingungen eine Funktion mit Sprüngen wie die
Rechteckfunktion annähern?*
