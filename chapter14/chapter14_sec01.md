---
authors:
  - name: Simone Gramsch
---

# 14.1 Kosinus- und Sinusreihen

In Kapitel 13.4 haben wir für die Rampe alle Fourierkoeffizienten einzeln
ausgerechnet, die Kosinus- und die Sinuskoeffizienten. Bei der Rechteckfunktion
hat uns dagegen die Symmetrie schon vor der Rechnung verraten, dass alle $a_k$
mit $k \geq 1$ null sind. In diesem Kapitel machen wir die Symmetrie zur
Methode und sparen damit die Hälfte der Rechnung. Im Maschinenbau entwickelt man
etwa die Durchbiegung eines Balkens, der nur zwischen zwei Lagern gegeben ist, in
eine reine Sinusreihe.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie wissen, dass eine gerade Funktion eine **Kosinusreihe** und eine
  ungerade Funktion eine **Sinusreihe** hat.
* [ ] Sie können die Fourierkoeffizienten gerader und ungerader Funktionen mit
  einem Integral über eine halbe Periode berechnen.
* [ ] Sie können eine auf einer halben Periode gegebene Funktion **gerade** oder
  **ungerade fortsetzen** und die Fortsetzungen skizzieren.
* [ ] Sie können aus bekannten Fourierreihen die Fourierreihe einer Summe oder
  eines Vielfachen angeben.
```

## Welche Koeffizienten verschwinden bei Symmetrie?

Als erstes Beispiel nehmen wir das Dreieck

\begin{equation*}
d(t) = |t|, \quad -\pi \leq t < \pi, \qquad d(t + 2\pi) = d(t).
\end{equation*}

Auf $[-\pi, 0)$ fällt $d$ von $\pi$ auf $0$ ab, auf $[0, \pi)$ steigt $d$ wieder
auf $\pi$ an. Periodisch fortgesetzt ergibt sich eine Zickzacklinie zwischen $0$
und $\pi$, die überall stetig ist, aber bei $0, \pm\pi, \pm 2\pi, \ldots$ einen
Knick hat. *Ist $d$ gerade?* Für $-\pi < t < \pi$ gilt
$d(-t) = |-t| = |t| = d(t)$, und durch die periodische Fortsetzung gilt das auch
für alle anderen $t$. Das Dreieck ist also gerade.

Jetzt nutzen wir die Regeln aus Kapitel 13.1. Das Produkt $d(t)\sin(kt)$ ist
gerade mal ungerade, also ungerade, und sein Integral über $[-\pi, \pi]$ ist
null. Damit gilt $b_k = 0$ für alle $k$, ohne dass wir ein einziges Integral
ausrechnen. Das Produkt $d(t)\cos(kt)$ ist dagegen gerade mal gerade, also
gerade, und wir dürfen das Integral über die rechte Hälfte verdoppeln. Weil
dort $|t| = t$ ist, folgt

\begin{equation*}
a_k = \frac{1}{\pi}\int_{-\pi}^{\pi} |t|\cos(kt)\,dt
= \frac{2}{\pi}\int_{0}^{\pi} t\cos(kt)\,dt.
\end{equation*}

Dieses Integral kennen wir von der Rampe. Dort stand der Vorfaktor
$\frac{1}{\pi}$, und es ergab sich $\frac{(-1)^k - 1}{\pi k^2}$. Hier steht der
doppelte Vorfaktor, also ist

\begin{equation*}
a_k = \frac{2\big((-1)^k - 1\big)}{\pi k^2}
= \begin{cases} 0, & k \text{ gerade}, \\ -\dfrac{4}{\pi k^2}, & k
\text{ ungerade}. \end{cases}
\end{equation*}

Für $a_0$ verdoppeln wir ebenso und erhalten
$a_0 = \frac{2}{\pi}\int_0^{\pi} t\,dt = \frac{2}{\pi} \cdot \frac{\pi^2}{2} =
\pi$. Der Mittelwert $\frac{a_0}{2} = \frac{\pi}{2}$ liegt genau in der Mitte
zwischen $0$ und $\pi$, wie es der Graph erwarten lässt. Die Fourierreihe des
Dreiecks enthält nur Kosinusschwingungen:

\begin{equation*}
S_d(t) = \frac{\pi}{2} - \frac{4}{\pi}\sum_{j=1}^{\infty}
\frac{\cos\big((2j - 1)t\big)}{(2j - 1)^2}
= \frac{\pi}{2} - \frac{4}{\pi}\left(\cos(t) + \frac{\cos(3t)}{9} +
\frac{\cos(5t)}{25} + \ldots\right).
\end{equation*}

Als zweites Beispiel nehmen wir den Sägezahn

\begin{equation*}
s(t) = t, \quad -\pi \leq t < \pi, \qquad s(t + 2\pi) = s(t).
\end{equation*}

Er steigt auf $[-\pi, \pi)$ von $-\pi$ bis fast $\pi$ an und springt bei
$t = \pi$ zurück auf $-\pi$. Für $-\pi < t < \pi$ gilt $s(-t) = -t = -s(t)$. Nur
an den Sprungstellen $\pm\pi, \pm 3\pi, \ldots$ stimmt das nicht, denn dort ist
$s = -\pi$ auf beiden Seiten. Wie bei der Rechteckfunktion ändern einzelne Punkte
aber kein Integral, und wir dürfen $s$ beim Integrieren als ungerade behandeln.
Jetzt ist $s(t)\cos(kt)$ ungerade, also $a_k = 0$ für alle $k$, einschließlich
$a_0$. Das Produkt $s(t)\sin(kt)$ ist ungerade mal ungerade, also gerade. Mit der
Stammfunktion von $t\sin(kt)$ aus dem letzten Kapitel ergibt sich

\begin{equation*}
b_k = \frac{2}{\pi}\int_{0}^{\pi} t\sin(kt)\,dt
= \frac{2}{\pi}\left[-\frac{t\cos(kt)}{k} + \frac{\sin(kt)}{k^2}
\right]_{0}^{\pi}
= \frac{2}{\pi} \cdot \left(-\frac{\pi\,(-1)^k}{k}\right)
= \frac{2\,(-1)^{k+1}}{k}.
\end{equation*}

Also ist $b_1 = 2$, $b_2 = -1$, $b_3 = \frac{2}{3}$ und so weiter mit wechselndem
Vorzeichen, und die Fourierreihe enthält nur Sinusschwingungen:

\begin{equation*}
S_s(t) = 2\sum_{k=1}^{\infty} \frac{(-1)^{k+1}}{k}\sin(kt)
= 2\left(\sin(t) - \frac{\sin(2t)}{2} + \frac{\sin(3t)}{3} - \ldots\right).
\end{equation*}

In beiden Beispielen ist die Hälfte der Koeffizienten weggefallen, und die
andere Hälfte haben wir mit einem Integral über eine halbe Periode berechnet.
Bei einer beliebigen Periode $T$ wird dabei aus dem Vorfaktor $\frac{2}{T}$ durch
das Verdoppeln der Vorfaktor $\frac{4}{T}$.

```{admonition} Was sind ... Kosinus- und Sinusreihen?
:class: note
Sei $f$ eine periodische Funktion mit Periode $T$ und $\omega = \frac{2\pi}{T}$.

Ist $f$ **gerade**, so gilt $b_k = 0$ für alle $k$ und

\begin{equation*}
a_k = \frac{4}{T}\int_{0}^{T/2} f(t)\cos(k\omega t)\,dt,
\quad k = 0, 1, 2, \ldots
\end{equation*}

Die Fourierreihe $S_f(t) = \frac{a_0}{2} + \sum_{k=1}^{\infty} a_k\cos(k\omega t)$
heißt dann **Kosinusreihe**.

Ist $f$ **ungerade**, so gilt $a_k = 0$ für alle $k$ und

\begin{equation*}
b_k = \frac{4}{T}\int_{0}^{T/2} f(t)\sin(k\omega t)\,dt,
\quad k = 1, 2, 3, \ldots
\end{equation*}

Die Fourierreihe $S_f(t) = \sum_{k=1}^{\infty} b_k\sin(k\omega t)$ heißt dann
**Sinusreihe**. Einzelne Punkte, an denen die Symmetrie verletzt ist, spielen
keine Rolle.
```

Für unsere beiden Beispiele ist $T = 2\pi$ und $\frac{4}{T} = \frac{2}{\pi}$,
genau der Vorfaktor, mit dem wir gerechnet haben. *Stimmen die Reihen?* An der
Stelle $t = \frac{\pi}{2}$ ist $s = \frac{\pi}{2}$. Dort sind die Summanden mit
geradem $k$ null, und die übrigen wechseln das Vorzeichen. Mit der Leibniz-Reihe,
die wir schon bei der Rechteckfunktion verwendet haben, ergibt sich

\begin{equation*}
S_s\left(\frac{\pi}{2}\right) = 2\left(1 - \frac{1}{3} + \frac{1}{5} - \ldots
\right) = 2 \cdot \frac{\pi}{4} = \frac{\pi}{2}.
\end{equation*}

Beim Dreieck prüfen wir die Stelle $t = 0$ mit $d(0) = 0$. Dort sind alle
Kosinusschwingungen $1$, und mit der Summe der Kehrwerte der ungeraden
Quadratzahlen, die wir bei der Rampe benutzt haben, folgt
$S_d(0) = \frac{\pi}{2} - \frac{4}{\pi} \cdot \frac{\pi^2}{8} = 0$. Beide Reihen
bestehen die Probe. Steht im Integranden statt $t$ eine höhere Potenz wie $t^2$,
integrieren wir mehrfach partiell und wählen dabei jedes Mal $u$ als die Potenz
von $t$, bis sie verschwunden ist.

## Wie setzen wir eine Funktion gerade oder ungerade fort?

Vergleichen wir das Dreieck $d$, den Sägezahn $s$ und die Rampe $g$ auf dem
Intervall $[0, \pi)$, so fällt etwas auf: Alle drei Funktionen sind dort gleich
$t$. Erst auf $[-\pi, 0)$ unterscheiden sie sich. Dort ist $d(t) = -t$,
$s(t) = t$ und $g(t) = 0$. Oft kennen wir eine Funktion tatsächlich nur auf
einer halben Periode, etwa weil sie einen Vorgang beschreibt, der nur zwischen
zwei Stellen stattfindet. Für eine Fourierreihe brauchen wir aber eine Funktion
auf einer ganzen Periode. *Wie ergänzen wir die fehlende Hälfte?*

Wir dürfen sie frei wählen. Spiegeln wir die Funktion $t$ auf $[0, \pi)$ an der
$y$-Achse, so entsteht das Dreieck. Spiegeln wir sie am Ursprung, so entsteht
der Sägezahn. Wir können das Stück auf $[0, \pi)$ aber auch einfach wie die
Rechteckfunktion periodisch fortsetzen, diesmal mit der Periode $\pi$. Die
Abbildung zeigt alle drei Möglichkeiten.

```{figure} pics/even_odd_continuation.svg
---
name: even_odd_continuation
width: 100%
---
Darstellung der geraden, der ungeraden und der periodischen Fortsetzung der
Funktion $t$ auf $[0, \pi)$.
(Quelle: eigene Abbildung; Lizenz [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0))
```

Die ersten beiden Fortsetzungen sind gerade bzw. ungerade und haben deshalb
eine Kosinus- bzw. eine Sinusreihe. Die dritte hat die Periode $\pi$, also die
Kreisfrequenz $\omega = 2$, und ist weder gerade noch ungerade.

```{admonition} Was sind ... die gerade und die ungerade Fortsetzung?
:class: note
Sei $f$ auf dem Intervall $[0, \frac{T}{2})$ gegeben. Setzen wir
$f(-t) = f(t)$ für $0 < t < \frac{T}{2}$ und setzen das Ergebnis mit der Periode
$T$ fort, so erhalten wir die **gerade Fortsetzung** von $f$. Setzen wir
stattdessen $f(-t) = -f(t)$, so erhalten wir die **ungerade Fortsetzung**.

Die gerade Fortsetzung hat eine Kosinusreihe, die ungerade Fortsetzung eine
Sinusreihe. An allen Stellen in $(0, \frac{T}{2})$, an denen $f$ stetig ist,
stellen beide Reihen dieselbe Funktion $f$ dar.
```

Für unsere Funktion $t$ auf $[0, \pi)$ ist $T = 2\pi$. Die gerade Fortsetzung ist
das Dreieck, die ungerade der Sägezahn, und für $0 < t < \pi$ gilt deshalb

\begin{equation*}
t = \frac{\pi}{2} - \frac{4}{\pi}\left(\cos(t) + \frac{\cos(3t)}{9} + \ldots
\right) = 2\left(\sin(t) - \frac{\sin(2t)}{2} + \frac{\sin(3t)}{3} - \ldots
\right).
\end{equation*}

Dieselbe Funktion hat also zwei ganz verschiedene Reihen. An der Stelle
$t = \frac{\pi}{2}$ sehen wir das besonders schön. Alle Kosinusschwingungen mit
ungeradem $k$ sind dort null, und die Kosinusreihe liefert sofort den Wert
$\frac{\pi}{2}$. Für die Sinusreihe brauchten wir dafür die Leibniz-Reihe. Weil
wir nur eine halbe Periode vorgeben und die andere Hälfte selbst wählen, spricht
man auch von einer Halbbereichsentwicklung. Welche Fortsetzung wir nehmen, hängt
von der Anwendung ab. Ein Unterschied fällt aber schon jetzt auf: Das Dreieck
ist stetig, und seine Koeffizienten werden wie $\frac{1}{k^2}$ kleiner. Der
Sägezahn springt bei $t = \pi$, und seine Koeffizienten werden nur wie
$\frac{1}{k}$ kleiner.

## Wie rechnen wir mit Fourierreihen?

Die Rampe $g$ hatte sowohl Kosinus- als auch Sinuskoeffizienten, denn sie ist
weder gerade noch ungerade. Wir bilden jetzt die halbe Summe von Dreieck und
Sägezahn. Für $0 \leq t < \pi$ ergibt sich $\frac{1}{2}(t + t) = t$, und für
$-\pi \leq t < 0$ ergibt sich $\frac{1}{2}(-t + t) = 0$. Das ist genau die
Rampe, also gilt

\begin{equation*}
g = \frac{1}{2}\,d + \frac{1}{2}\,s.
\end{equation*}

Die Fourierkoeffizienten sind Integrale. Das Integral einer Summe ist die Summe
der Integrale, und konstante Faktoren dürfen wir vor das Integral ziehen. Die
Koeffizienten von $g$ sind also die halbe Summe der Koeffizienten von $d$ und
$s$. Weil $s$ keine Kosinus- und $d$ keine Sinuskoeffizienten hat, folgt

\begin{equation*}
a_0 = \frac{1}{2} \cdot \pi = \frac{\pi}{2}, \qquad
a_k = \frac{1}{2} \cdot \frac{2\big((-1)^k - 1\big)}{\pi k^2}
= \frac{(-1)^k - 1}{\pi k^2}, \qquad
b_k = \frac{1}{2} \cdot \frac{2\,(-1)^{k+1}}{k} = \frac{(-1)^{k+1}}{k}.
\end{equation*}

Das sind genau die Koeffizienten, die wir für die Rampe mit partieller
Integration berechnet haben. Jetzt verstehen wir auch, woher sie kommen. Die
Kosinusschwingungen der Rampe stammen vom geraden Anteil $\frac{1}{2}\,d$, die
Sinusschwingungen vom ungeraden Anteil $\frac{1}{2}\,s$. Auf diese Weise lässt
sich jede Funktion $f$ in einen geraden Anteil $\frac{1}{2}\big(f(t) +
f(-t)\big)$ und einen ungeraden Anteil $\frac{1}{2}\big(f(t) - f(-t)\big)$
zerlegen. Für die Rampe ergibt das bis auf die Sprungstellen genau
$\frac{1}{2}\,d$ und $\frac{1}{2}\,s$.

```{admonition} Wie rechnen wir mit Fourierreihen?
:class: note
Haben $u$ und $v$ dieselbe Periode $T$ und die Fourierkoeffizienten $a_k$, $b_k$
bzw. $\tilde{a}_k$, $\tilde{b}_k$, so hat $\alpha u + \beta v$ für reelle Zahlen
$\alpha$ und $\beta$ die Fourierkoeffizienten

\begin{equation*}
\alpha a_k + \beta \tilde{a}_k \quad\text{und}\quad
\alpha b_k + \beta \tilde{b}_k.
\end{equation*}

Eine Konstante $c$ hat $a_0 = 2c$, alle anderen Koeffizienten sind null. Addieren
wir zu $u$ eine Konstante $c$, ändert sich also nur $a_0$, und zwar um $2c$.
```

Die Zuordnung von einer Funktion zu ihren Fourierkoeffizienten ist also linear,
so wie die Abbildungen in Kapitel 4.2. Als zweite Anwendung nehmen wir die
Rechteckfunktion $f$ mit den Werten $0$ und $1$ und bilden $q = 2f - 1$. Diese
Funktion hat auf $[-\pi, 0)$ den Wert $-1$ und auf $[0, \pi)$ den Wert $1$. Von
$f$ kennen wir $a_0 = 1$, $a_k = 0$ und $b_k = \frac{2}{k\pi}$ für ungerades $k$.
Der Faktor $2$ verdoppelt alle Koeffizienten, und die Konstante $-1$ ändert nur
$a_0$ um $-2$. Damit hat $q$ die Koeffizienten $a_0 = 2 - 2 = 0$, $a_k = 0$ und
$b_k = \frac{4}{k\pi}$ für ungerades $k$:

\begin{equation*}
S_q(t) = \frac{4}{\pi}\left(\sin(t) + \frac{\sin(3t)}{3} + \frac{\sin(5t)}{5} +
\ldots\right).
\end{equation*}

Zur Probe prüfen wir die Symmetrie. Bis auf die Sprungstellen ist $q$ ungerade,
also muss eine reine Sinusreihe herauskommen, und der Mittelwert $\frac{a_0}{2}$
muss null sein. Beides stimmt. Wir haben keine einzige neue Integration
gebraucht.

## Zusammenfassung und Ausblick

Gerade Funktionen haben eine Kosinusreihe, ungerade Funktionen eine Sinusreihe,
und die verbleibenden Koeffizienten berechnen wir mit dem Vorfaktor $\frac{4}{T}$
über eine halbe Periode. Für das Dreieck ergab sich
$a_k = -\frac{4}{\pi k^2}$ für ungerades $k$ und für den Sägezahn
$b_k = \frac{2(-1)^{k+1}}{k}$. Ist eine Funktion nur auf einer halben Periode
gegeben, können wir sie gerade oder ungerade fortsetzen. Weil die Koeffizienten
linear von der Funktion abhängen, setzen sich die Koeffizienten der Rampe aus
denen von Dreieck und Sägezahn zusammen. Offen ist noch, warum die Koeffizienten
des Sägezahns so viel langsamer kleiner werden als die des Dreiecks. *Und gegen
welchen Wert konvergiert die Sinusreihe an der Sprungstelle $t = \pi$?* Beiden
Fragen gehen wir in Kapitel 14.2 nach.
