---
authors:
  - name: Simone Gramsch
---

# 7.2 Symmetrische Matrizen und Spektralsatz

In Kapitel 7.1 haben wir eine Matrix diagonalisiert und dafür die Inverse
$\mathbf{V}^{-1}$ ausgerechnet. Bei der $3\times 3$-Matrix aus Kapitel 6.3
standen die Eigenvektoren dagegen senkrecht aufeinander, und nach Kapitel 5.2
ist die Inverse einer Matrix mit orthonormalen Spalten einfach ihre
Transponierte. In diesem Kapitel zeigen wir, dass das an der Symmetrie der
Matrix liegt, und lösen damit das Versprechen aus Kapitel 5.2 ein: Für jede
symmetrische Matrix gibt es eine Orthonormalbasis, in der die Abbildung nur
streckt. Im Maschinenbau sind zum Beispiel der Spannungstensor und der
Trägheitstensor symmetrische Matrizen.

## Lernziele

```{admonition} Lernziele
:class: attention
* [ ] Sie können begründen, warum Eigenvektoren einer symmetrischen Matrix zu
  verschiedenen Eigenwerten senkrecht aufeinander stehen.
* [ ] Sie kennen den **Spektralsatz** und wissen, dass genau die symmetrischen
  Matrizen eine Orthonormalbasis aus Eigenvektoren haben.
* [ ] Sie können eine symmetrische Matrix mit einer orthogonalen Matrix
  $\mathbf{Q}$ **orthogonal diagonalisieren**, sodass
  $\mathbf{Q}^{\top}\mathbf{A}\mathbf{Q} = \mathbf{D}$ gilt.
* [ ] Sie können bei einem mehrfachen Eigenwert mit dem
  **Gram-Schmidt-Verfahren** senkrecht aufeinander stehende Eigenvektoren
  bestimmen.
```

## Warum stehen die Eigenvektoren senkrecht aufeinander?

Wir beginnen mit der Matrix

\begin{equation*}
\mathbf{A} = \begin{pmatrix} 6 & 2 \\ 2 & 3 \end{pmatrix}.
\end{equation*}

Links unten und rechts oben steht derselbe Eintrag, es gilt also
$\mathbf{A}^{\top} = \mathbf{A}$, und nach Kapitel 2.1 ist $\mathbf{A}$
symmetrisch. Wie in Kapitel 6.2 stellen wir das charakteristische Polynom
$p(\lambda) = (6 - \lambda)(3 - \lambda) - 2\cdot 2 = \lambda^2 - 9\lambda + 14$
auf und lösen $p(\lambda) = 0$ mit der $pq$-Formel:

\begin{equation*}
\lambda_{1,2} = \frac{9}{2} \pm \sqrt{\frac{81}{4} - 14}
= \frac{9}{2} \pm \sqrt{\frac{25}{4}} = \frac{9}{2} \pm \frac{5}{2}.
\end{equation*}

Die Eigenwerte sind also $\lambda_1 = 7$ und $\lambda_2 = 2$. Für die
Eigenvektoren ziehen wir sie von der Diagonalen ab:

\begin{equation*}
\mathbf{A} - 7\mathbf{E} = \begin{pmatrix} -1 & 2 \\ 2 & -4 \end{pmatrix},
\qquad
\mathbf{A} - 2\mathbf{E} = \begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix}.
\end{equation*}

Mit dem Trick aus Kapitel 6.3 vertauschen wir die Einträge einer Zeile und
ändern bei einem das Vorzeichen. Aus der Zeile $(-1, 2)$ wird so
$\vec{v}_1 = (2, 1)^{\top}$, und aus der Zeile $(2, 1)$ wird
$\vec{v}_2 = (1, -2)^{\top}$. Zur Probe rechnen wir
$\mathbf{A}\vec{v}_1 = (14, 7)^{\top} = 7\,\vec{v}_1$ und
$\mathbf{A}\vec{v}_2 = (2, -4)^{\top} = 2\,\vec{v}_2$ nach. Das Skalarprodukt
der beiden Eigenvektoren ist $\vec{v}_1\cdot\vec{v}_2 = 2 - 2 = 0$, sie stehen
also senkrecht aufeinander. Bei der Matrix aus Kapitel 7.1 war das nicht so,
denn dort hatten die Eigenvektoren nach Kapitel 6.3 das Skalarprodukt $-1$.

*Woran liegt der Unterschied?* Wie in Kapitel 5.2 schreiben wir das
Skalarprodukt als $\vec{x}\cdot\vec{y} = \vec{x}^{\top}\vec{y}$ und nutzen die
Regel $(\mathbf{A}\vec{x})^{\top} = \vec{x}^{\top}\mathbf{A}^{\top}$ aus
Kapitel 2.1. Wegen $\mathbf{A}^{\top} = \mathbf{A}$ gilt dann für alle Vektoren
$\vec{x}$ und $\vec{y}$

\begin{equation*}
(\mathbf{A}\vec{x})\cdot\vec{y}
= (\mathbf{A}\vec{x})^{\top}\vec{y}
= \vec{x}^{\top}\mathbf{A}^{\top}\vec{y}
= \vec{x}^{\top}\mathbf{A}\,\vec{y}
= \vec{x}\cdot(\mathbf{A}\vec{y}).
\end{equation*}

Bei einer symmetrischen Matrix dürfen wir die Matrix im Skalarprodukt also von
einem Vektor auf den anderen verschieben. Für $\vec{x} = \vec{e}_1$ und
$\vec{y} = \vec{e}_2$ steht links $(6, 2)^{\top}\cdot\vec{e}_2 = 2$ und rechts
$\vec{e}_1\cdot(2, 3)^{\top} = 2$. Das sind genau die Einträge links unten und
rechts oben in $\mathbf{A}$, und dass sie übereinstimmen, ist die Symmetrie.
Bei der Matrix aus Kapitel 7.1 stehen an diesen Stellen die Einträge $2$ und
$1$, und dort gilt die Regel nicht.

Setzen wir jetzt die Eigenvektoren ein, wird die linke Seite zu
$(\mathbf{A}\vec{v}_1)\cdot\vec{v}_2 = 7\,\vec{v}_1\cdot\vec{v}_2$ und die
rechte zu $\vec{v}_1\cdot(\mathbf{A}\vec{v}_2) = 2\,\vec{v}_1\cdot\vec{v}_2$.
Beide sind gleich, und $7\,\vec{v}_1\cdot\vec{v}_2 = 2\,\vec{v}_1\cdot\vec{v}_2$
geht nur, wenn $\vec{v}_1\cdot\vec{v}_2 = 0$ ist. Das Skalarprodukt hätten wir
also gar nicht ausrechnen müssen. Dasselbe Argument funktioniert für jede
symmetrische Matrix und je zwei verschiedene Eigenwerte.

```{admonition} Warum stehen die Eigenvektoren einer symmetrischen Matrix senkrecht aufeinander?
:class: note
Für eine symmetrische Matrix $\mathbf{M}$ und alle Vektoren $\vec{x}$ und
$\vec{y}$ gilt

\begin{equation*}
(\mathbf{M}\vec{x})\cdot\vec{y} = \vec{x}\cdot(\mathbf{M}\vec{y}).
\end{equation*}

Sind $\vec{v}_1$ und $\vec{v}_2$ Eigenvektoren von $\mathbf{M}$ zu
verschiedenen Eigenwerten $\lambda_1 \neq \lambda_2$, folgt daraus
$(\lambda_1 - \lambda_2)\,\vec{v}_1\cdot\vec{v}_2 = 0$ und damit
$\vec{v}_1\cdot\vec{v}_2 = 0$. Eigenvektoren einer symmetrischen Matrix zu
verschiedenen Eigenwerten stehen also senkrecht aufeinander.
```

Mit dieser Eigenschaft prüfen wir die symmetrische Matrix aus Kapitel 6.2 und
6.3,

\begin{equation*}
\mathbf{B} = \begin{pmatrix} 7 & -2 & 0 \\ -2 & 6 & -2 \\ 0 & -2 & 5 \end{pmatrix}.
\end{equation*}

Sie hat die drei verschiedenen Eigenwerte $3$, $6$ und $9$, und zum Eigenwert
$3$ haben wir in Kapitel 6.3 den Eigenvektor $\vec{b}_1 = (1, 2, 2)^{\top}$
berechnet. Genauso erhalten wir zu $6$ und $9$ zum Beispiel
$\vec{b}_2 = (2, 1, -2)^{\top}$ und $\vec{b}_3 = (2, -2, 1)^{\top}$, und zur
Probe rechnen wir $\mathbf{B}\vec{b}_2 = (12, 6, -12)^{\top} = 6\,\vec{b}_2$ und
$\mathbf{B}\vec{b}_3 = (18, -18, 9)^{\top} = 9\,\vec{b}_3$ nach. Die drei
Skalarprodukte $\vec{b}_1\cdot\vec{b}_2 = 2 + 2 - 4$,
$\vec{b}_1\cdot\vec{b}_3 = 2 - 4 + 2$ und $\vec{b}_2\cdot\vec{b}_3 = 4 - 2 - 2$
sind alle $0$, wie es die Symmetrie verlangt. Im Raum hätten wir uns den
dritten Eigenvektor sogar sparen können. Er muss auf $\vec{b}_1$ und
$\vec{b}_2$ senkrecht stehen, zeigt also nach Kapitel 3.4 in Richtung des
Vektorprodukts, und tatsächlich ist
$\vec{b}_1 \times \vec{b}_2 = (-6, 6, -3)^{\top} = -3\,\vec{b}_3$.

## Wie vereinfacht sich die Diagonalisierung?

Wie in Kapitel 7.1 schreiben wir die Eigenvektoren von $\mathbf{A}$ als Spalten
in eine Matrix. Weil sie senkrecht aufeinander stehen, fehlt für eine
orthogonale Matrix im Sinne von Kapitel 5.2 nur noch die Länge $1$. Beide
Eigenvektoren haben die Länge $\sqrt{4 + 1} = \sqrt{5}$, und wir teilen sie
durch diese Länge. Statt $\vec{v}_2$ nehmen wir dabei den Gegenvektor
$(-1, 2)^{\top}$, der nach Kapitel 6.3 ebenfalls ein Eigenvektor zum
Eigenwert $2$ ist. Den Grund dafür sehen wir gleich. Mit den Eigenwerten in
derselben Reihenfolge erhalten wir

\begin{equation*}
\mathbf{Q} = \frac{1}{\sqrt{5}}\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix},
\qquad
\mathbf{D} = \text{diag}(7, 2) = \begin{pmatrix} 7 & 0 \\ 0 & 2 \end{pmatrix}.
\end{equation*}

Die Spalten von $\mathbf{Q}$ sind orthonormal, also ist $\mathbf{Q}$ orthogonal
und hat nach Kapitel 5.2 die Inverse $\mathbf{Q}^{-1} = \mathbf{Q}^{\top}$.
Statt $\mathbf{V}^{-1}\mathbf{A}\mathbf{V} = \mathbf{D}$ wie in Kapitel 7.1
schreiben wir deshalb $\mathbf{Q}^{\top}\mathbf{A}\mathbf{Q} = \mathbf{D}$, und
eine Inverse müssen wir gar nicht berechnen. Zur Probe rechnen wir nach:

\begin{align*}
\mathbf{Q}^{\top}\mathbf{A}\mathbf{Q}
&= \frac{1}{5}\begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix}
\begin{pmatrix} 6 & 2 \\ 2 & 3 \end{pmatrix}
\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}
= \frac{1}{5}\begin{pmatrix} 2 & 1 \\ -1 & 2 \end{pmatrix}
\begin{pmatrix} 14 & -2 \\ 7 & 4 \end{pmatrix} \\
&= \frac{1}{5}\begin{pmatrix} 35 & 0 \\ 0 & 10 \end{pmatrix}
= \begin{pmatrix} 7 & 0 \\ 0 & 2 \end{pmatrix}.
\end{align*}

Der Vorfaktor $\frac{1}{5}$ fasst die beiden Faktoren $\frac{1}{\sqrt{5}}$ aus
$\mathbf{Q}^{\top}$ und $\mathbf{Q}$ zusammen. *Warum haben wir den Gegenvektor
genommen?* Nach Kapitel 5.4 ist jede orthogonale $2\times 2$-Matrix eine
Drehung oder eine Spiegelung. Mit $\det(\mathbf{Q}) = \frac{4 + 1}{5} = 1$ ist
$\mathbf{Q}$ die Drehmatrix $\mathbf{R}(\varphi)$ mit
$\cos\varphi = \frac{2}{\sqrt{5}}$ und $\sin\varphi = \frac{1}{\sqrt{5}}$, also
mit $\varphi \approx 26.57^\circ$. Mit $\vec{v}_2$ selbst hätten wir die
Determinante $-1$ und eine Spiegelung erhalten. In der Basis aus Eigenvektoren
streckt $\mathbf{A}$ also entlang zweier senkrechter Achsen, die gegenüber den
Koordinatenachsen um $26.57^\circ$ gedreht sind.

*Klappt das bei jeder symmetrischen Matrix?* In Kapitel 7.1 sind zwei Dinge
schiefgegangen. Bei der Drehung hatte das charakteristische Polynom keine
reelle Nullstelle, und bei der Scherung fehlte ein Eigenvektor. Keine der
beiden Matrizen ist symmetrisch. Für eine beliebige symmetrische
$2\times 2$-Matrix

\begin{equation*}
\mathbf{M} = \begin{pmatrix} a & b \\ b & c \end{pmatrix}
\end{equation*}

ist $p(\lambda) = (a - \lambda)(c - \lambda) - b^2 = \lambda^2 - (a + c)\lambda + ac - b^2$,
und unter der Wurzel der $pq$-Formel steht

\begin{equation*}
\frac{(a + c)^2}{4} - (ac - b^2) = \frac{(a - c)^2}{4} + b^2.
\end{equation*}

Eine Summe von Quadraten ist nie negativ, also hat jede symmetrische
$2\times 2$-Matrix reelle Eigenwerte. Für $\mathbf{A}$ ergibt sich
$\frac{9}{4} + 4 = \frac{25}{4}$, genau wie oben. Für größere symmetrische
Matrizen gilt das ebenfalls, und auch Eigenvektoren fehlen dort nie. Den
Beweis dafür lassen wir weg.

```{admonition} Was besagt der Spektralsatz?
:class: note
Der **Spektralsatz** besagt: Ist $\mathbf{M}$ eine symmetrische
$n\times n$-Matrix, so gilt

1. Das charakteristische Polynom zerfällt vollständig in Linearfaktoren, alle
   Eigenwerte sind also reell.
2. Für jeden Eigenwert ist $d_\lambda = m_\lambda$.
3. Es gibt eine Orthonormalbasis des $\mathbb{R}^n$ aus Eigenvektoren.

Schreiben wir diese Eigenvektoren als Spalten in die orthogonale Matrix
$\mathbf{Q}$ und die Eigenwerte in derselben Reihenfolge in die
Diagonalmatrix $\mathbf{D}$, so ist

\begin{equation*}
\mathbf{Q}^{\top}\mathbf{M}\mathbf{Q} = \mathbf{D}
\qquad\text{und}\qquad
\mathbf{M} = \mathbf{Q}\mathbf{D}\mathbf{Q}^{\top}.
\end{equation*}

Eine Matrix mit dieser Eigenschaft heißt **orthogonal diagonalisierbar**.
```

Nach dem Kriterium aus Kapitel 7.1 folgt aus den ersten beiden Aussagen, dass
jede symmetrische Matrix diagonalisierbar ist. Für $\mathbf{B}$ aus dem ersten
Abschnitt haben alle drei Eigenvektoren die Länge $\sqrt{1 + 4 + 4} = 3$, und
mit den normierten Eigenvektoren ist diesmal

\begin{equation*}
\mathbf{Q} = \frac{1}{3}\begin{pmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{pmatrix},
\qquad
\mathbf{D} = \text{diag}(3, 6, 9).
\end{equation*}

Zur Probe setzen wir $\mathbf{B}$ aus seinen Eigenwerten und Eigenvektoren
wieder zusammen. Nach Kapitel 7.1 multipliziert $\mathbf{Q}\mathbf{D}$ die
Spalten von $\mathbf{Q}$ mit $3$, $6$ und $9$, und in den Zeilen von
$\mathbf{Q}^{\top}$ stehen die Eigenvektoren:

\begin{equation*}
\mathbf{Q}\mathbf{D}\mathbf{Q}^{\top}
= \frac{1}{9}\begin{pmatrix} 3 & 12 & 18 \\ 6 & 6 & -18 \\ 6 & -12 & 9 \end{pmatrix}
\begin{pmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{pmatrix}
= \frac{1}{9}\begin{pmatrix} 63 & -18 & 0 \\ -18 & 54 & -18 \\ 0 & -18 & 45 \end{pmatrix}
= \mathbf{B}.
\end{equation*}

*Gibt es auch Matrizen, die nicht symmetrisch und trotzdem orthogonal
diagonalisierbar sind?* Nein. Ist $\mathbf{M} = \mathbf{Q}\mathbf{D}\mathbf{Q}^{\top}$
mit einer orthogonalen Matrix $\mathbf{Q}$, so folgt mit der Regel
$(\mathbf{X}\mathbf{Y})^{\top} = \mathbf{Y}^{\top}\mathbf{X}^{\top}$ aus
Kapitel 2.1, zweimal angewendet,
$\mathbf{M}^{\top} = \mathbf{Q}\mathbf{D}^{\top}\mathbf{Q}^{\top} = \mathbf{M}$,
denn eine Diagonalmatrix ist symmetrisch. Die Matrix aus Kapitel 7.1 erfüllt
zwar $d_\lambda = m_\lambda$ und ist diagonalisierbar, aber weil sie nicht
symmetrisch ist, gibt es keine Orthonormalbasis aus ihren Eigenvektoren. Dort
kommen wir um $\mathbf{V}^{-1}$ also nicht herum.

## Was tun bei mehrfachen Eigenwerten?

Die Eigenschaft aus dem ersten Abschnitt gilt nur für Eigenvektoren zu
verschiedenen Eigenwerten. *Was passiert, wenn ein Eigenwert doppelt ist?* Wir
nehmen die symmetrische Matrix aus Kapitel 6.4,

\begin{equation*}
\mathbf{C} = \begin{pmatrix} 5 & -1 & 2 \\ -1 & 5 & 2 \\ 2 & 2 & 2 \end{pmatrix},
\end{equation*}

mit dem doppelten Eigenwert $6$ und dem einfachen Eigenwert $0$. In Kapitel
6.4 haben wir ihre Eigenräume berechnet:

% <!-- markdownlint-disable -->

\begin{equation*}
\text{Eig}_{\mathbf{C}}(6)
= \left\langle \begin{pmatrix} -1 \\ 1 \\ 0 \end{pmatrix},
\begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix} \right\rangle,
\qquad
\text{Eig}_{\mathbf{C}}(0)
= \left\langle \begin{pmatrix} 1 \\ 1 \\ -2 \end{pmatrix} \right\rangle.
\end{equation*}

% <!-- markdownlint-enable -->

Wir nennen die drei Vektoren der Reihe nach $\vec{c}_1$, $\vec{c}_2$ und
$\vec{c}_3$. Wie es die Symmetrie verlangt, steht $\vec{c}_3$ auf den beiden
anderen senkrecht, denn $\vec{c}_3\cdot\vec{c}_1 = -1 + 1 + 0 = 0$ und
$\vec{c}_3\cdot\vec{c}_2 = 2 + 0 - 2 = 0$. Dagegen ist
$\vec{c}_1\cdot\vec{c}_2 = -2 + 0 + 0 = -2$. Das ist kein Widerspruch, denn
$\vec{c}_1$ und $\vec{c}_2$ gehören zum selben Eigenwert. Nach Kapitel 6.3 ist
aber jeder Vektor $\vec{v} \neq \vec{0}$ in der Ebene
$\text{Eig}_{\mathbf{C}}(6)$ ein Eigenvektor zum Eigenwert $6$, und wir dürfen
uns dort zwei andere aussuchen, die senkrecht aufeinander stehen.

Genau das leistet das Gram-Schmidt-Verfahren aus Kapitel 5.3. Wir übernehmen
$\vec{w}_1 = \vec{c}_1$ und ziehen von $\vec{c}_2$ seine Projektion auf
$\vec{w}_1$ ab:

\begin{equation*}
\vec{w}_2 = \vec{c}_2 - \frac{\vec{c}_2\cdot\vec{w}_1}{\vec{w}_1\cdot\vec{w}_1}\,\vec{w}_1
= \begin{pmatrix} 2 \\ 0 \\ 1 \end{pmatrix} -
\frac{-2}{2}\begin{pmatrix} -1 \\ 1 \\ 0 \end{pmatrix}
= \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}.
\end{equation*}

Nach Kapitel 5.3 liegt $\vec{w}_2$ in derselben Ebene wie $\vec{c}_1$ und
$\vec{c}_2$ und ist damit wieder ein Eigenvektor zum Eigenwert $6$. Zur Probe
rechnen wir $\mathbf{C}\vec{w}_2 = (6, 6, 6)^{\top} = 6\,\vec{w}_2$ und
$\vec{w}_2\cdot\vec{w}_1 = -1 + 1 + 0 = 0$ nach. Auf $\vec{c}_3$ steht
$\vec{w}_2$ wegen $1 + 1 - 2 = 0$ ebenfalls senkrecht, und das musste so sein,
denn $\vec{c}_3$ gehört zu einem anderen Eigenwert.

```{admonition} Wie diagonalisieren wir eine symmetrische Matrix orthogonal?
:class: note
Für eine symmetrische Matrix $\mathbf{M}$ gehen wir in vier Schritten vor:

1. Wir berechnen die Eigenwerte als Nullstellen des charakteristischen
   Polynoms.
2. Zu jedem Eigenwert bestimmen wir eine Basis seines Eigenraums.
3. Hat ein Eigenraum mehr als einen Basisvektor, machen wir diese mit dem
   Gram-Schmidt-Verfahren senkrecht zueinander. Eigenvektoren zu
   verschiedenen Eigenwerten stehen schon senkrecht aufeinander.
4. Wir normieren alle Eigenvektoren, schreiben sie als Spalten in
   $\mathbf{Q}$ und die Eigenwerte in derselben Reihenfolge in $\mathbf{D}$.

Dann ist $\mathbf{Q}$ orthogonal, und es gilt
$\mathbf{Q}^{\top}\mathbf{M}\mathbf{Q} = \mathbf{D}$.
```

Für $\mathbf{C}$ haben wir die ersten drei Schritte schon erledigt. Im vierten
Schritt teilen wir $\vec{w}_1$, $\vec{w}_2$ und $\vec{c}_3$ durch ihre Längen
$\sqrt{2}$, $\sqrt{3}$ und $\sqrt{6}$ und erhalten

\begin{equation*}
\mathbf{Q} = \begin{pmatrix}
-\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{3}} & \frac{1}{\sqrt{6}} \\
\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{3}} & \frac{1}{\sqrt{6}} \\
0 & \frac{1}{\sqrt{3}} & -\frac{2}{\sqrt{6}}
\end{pmatrix},
\qquad
\mathbf{D} = \text{diag}(6, 6, 0).
\end{equation*}

Die Spalten haben die Länge $1$ und stehen nach den Skalarprodukten von oben
paarweise senkrecht aufeinander, also ist $\mathbf{Q}^{\top}\mathbf{Q} = \mathbf{E}$.
Weil jede Spalte ein Eigenvektor ist, gilt wie in Kapitel 7.1 Spalte für
Spalte $\mathbf{C}\mathbf{Q} = \mathbf{Q}\mathbf{D}$, und Multiplizieren mit
$\mathbf{Q}^{\top}$ von links ergibt $\mathbf{Q}^{\top}\mathbf{C}\mathbf{Q} = \mathbf{D}$.
Gegenüber der Matrix $\mathbf{V}$ aus Kapitel 7.1 haben wir also nur den
Eigenvektor $(2, 0, 1)^{\top}$ durch $(1, 1, 1)^{\top}$ ersetzt und alle
Spalten normiert.

*Können wir so auch die Eigenvektoren der Matrix aus Kapitel 7.1 senkrecht
zueinander machen?* Das Gram-Schmidt-Verfahren macht aus $(1, 1)^{\top}$ und
$(1, -2)^{\top}$ den Vektor
$(1, -2)^{\top} - \frac{-1}{2}\,(1, 1)^{\top} = (\frac{3}{2}, -\frac{3}{2})^{\top}$,
also ein Vielfaches von $(1, -1)^{\top}$. Diesen Vektor bildet die Matrix aber
auf $(3, -1)^{\top}$ ab, und das ist kein Vielfaches. Das Verfahren mischt die
Vektoren, und nach Kapitel 6.1 ist eine Mischung von Eigenvektoren zu
verschiedenen Eigenwerten kein Eigenvektor mehr. Deshalb wenden wir es nur
innerhalb eines Eigenraums an.

## Zusammenfassung und Ausblick

Bei einer symmetrischen Matrix dürfen wir die Matrix im Skalarprodukt von
einem Vektor auf den anderen verschieben, und daraus folgt, dass Eigenvektoren
zu verschiedenen Eigenwerten senkrecht aufeinander stehen. Der Spektralsatz
garantiert außerdem reelle Eigenwerte und eine Orthonormalbasis aus
Eigenvektoren, sodass $\mathbf{Q}^{\top}\mathbf{M}\mathbf{Q} = \mathbf{D}$ ohne
jede Inverse gilt. Bei einem mehrfachen Eigenwert machen wir die Eigenvektoren
seines Eigenraums mit dem Gram-Schmidt-Verfahren senkrecht zueinander.
Umgekehrt sind nur symmetrische Matrizen orthogonal diagonalisierbar. In der
Vertiefung in Kapitel 7.3 sehen wir, wozu die Drehung um $26.57^\circ$ gut
ist, die wir für $\mathbf{A}$ gefunden haben. Mit ihr drehen wir eine schräg
liegende Ellipse so, dass wir ihre Achsen direkt ablesen können.
