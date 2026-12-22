# Versuch EL-V3: Halbleiterdioden

## Inhaltsverzeichnis

| Abschnitt | Titel | Seite | 
| ----- | ----- | ----- | 
| **1** | **Einleitung** | **3** | 
| **2** | **Grundlagen der pn-Diode** | **4** | 
| 2.1 | pn-Übergang | 4 | 
| 2.2 | I-U-Kennlinie | 6 | 
| **3** | **Grundlagen der Solarzelle** | **10** | 
| **4** | **Messaufbau** | **13** | 
| **5** | **Vorbereitungsfragen** | **14** | 
| **6** | **Messaufgaben** | **16** | 
| **7** | **Auswertungsaufgaben** | **17** | 
|  | **Literatur** | **18** | 

## 1 Einleitung

Im folgenden Versuch sollen die Kennlinien einer Gleichrichter-Diode mit und ohne Serienwiderstand, einer Zenerdiode, einer Leichtdiode und eines Moduls aus fotovoltaischen Zellen analysiert und mit den idealen analytischen Kennlinien verglichen werden. Am Anfang dieses Praktikumsversuchs wird eine Vorbesprechung stattfinden. Während dieser Vorbesprechung sollten Sie in der Lage sein, die Vorbereitungsfragen aus Kapitel 5 sowie weitere Fragen zum Text selbstständig beantworten und den verwendeten Messaufbau erklären zu können. Die Teilnahme am Versuch kann Ihnen bei einer nicht ausreichenden Vorbereitung verweigert werden. Die vorliegende Praktikumsanleitung ist somit vor dem Versuchsbeginn vollständig zu lesen. Im zweiten Teil des Praktikumsversuchs werden die Messwerte für die einzelnen Bauelemente mittels einer von einem LabView-Programm gesteuerten Source-Measurement-Unit (SMU - Quellenmessgerät) von Keithley aufgenommen. Im letzten Teil erfolgt die Darstellung und Auswertung der Messwerte mithilfe des Programms Origin. In dieser Praktikumsanleitung werden zunächst die Grundlagen des pn-Übergangs für das Bauelement der Diode kurz wiederholt. Für eine ausführliche Aufarbeitung der Grundlagen sollten Sie Ihre alten Aufzeichnungen zu den Vorlesungen Elektronische Materialien (2. Semester) und Elektronische Bauelemente (3. Semester) oder auch die im Anhang angegebene Literatur nutzen. In Kapitel 3 wird die photovoltaische Zelle (Solarzelle) näher behandelt, da diese in den Vorlesungen nicht bzw. unzureichend thematisiert wird. Danach wird in Kapitel 4 der Versuchsaufbau erläutert, an den sich die Vorbereitungsfragen anschließen. Zuletzt folgt in den Kapiteln 6 und 7 eine Auflistung der von Ihnen durchzuführenden Messungen und anzufertigenden Auswertungen.

## 2 Grundlagen der pn-Diode

### 2.1 pn-Übergang

Wie der Name bereits sagt, bestehen pn-Dioden aus zwei angrenzenden, verschieden dotierten Halbleiterbereichen (HL), wobei als Halbleitermaterial häufig Silizium (Si) verwendet wird. Ein Bereich weist eine Löcherleitung (p-Dotierung) und der andere Bereich eine Elektronenleitung (n-Dotierung) auf. Eine p-Dotierung wird erreicht, indem in das Gitter des Halbleiters Akzeptoren eingebaut werden, also Fremdatome, die ein Elektron weniger auf der äußeren Sphäre besitzen als die Atome des Halbleiters. Bei Silizium lässt sich dies z. B. durch das Einbringen von Boratomen (B) erreichen. Bei einer p-Dotierung wird angenommen, dass die durch die Dotierung entstandenen frei beweglichen Löcher für den Ladungsträgertransport verantwortlich sind. Eine n-Dotierung liegt vor, wenn einzelne Atome des Halbleiters durch Donatoren ersetzt werden, also wenn die eingebauten Fremdatome ein Elektron mehr auf der äußeren Sphäre besitzen als die Atome des Halbleiters. Silizium lässt sich z. B. mit Phosphor (P) n-dotieren. Bei einer n-Dotierung wird angenommen, dass die durch die Dotierung entstandenen frei beweglichen Elektronen für den Ladungsträgertransport verantwortlich sind.

An der Grenzschicht zwischen den beiden Bereichen diffundieren die beweglichen Löcher in das n-Gebiet und die beweglichen Elektronen in das p-Gebiet. Es findet eine Rekombination mit den jeweiligen Majoritätsladungsträgern statt. Hierdurch hinterlassen die beweglichen Ladungsträger feste, ionisierte Atomrümpfe. Im p-Gebiet sind die Atomrümpfe negativ und im n-Gebiet positiv geladen. Ein internes elektrisches Feld baut sich auf, welches der Diffusion von Elektronen und Löchern entgegenwirkt. Es stellt sich ein Gleichgewichtszustand ein. Der Bereich, in dem die freien Ladungsträger verarmt sind, wird als Raumladungszone (RLZ) bezeichnet. Der Gleichgewichtszustand ohne angelegte äußere Spannung $U_F = 0\text{ V}$ ist in Abb. 2.1a als Querschnitt und in Abb. 2.1b im Bänderdiagramm veranschaulicht.

> **Abbildung 2.1: Schaltsymbol einer pn-Diode und der zugehörige Querschnitt für $U_F = 0\text{ V}$ (a) sowie das Bänderdiagramm eines pn-Übergangs für $U_F = 0\text{ V}$ (b) \[1\].**
>
> * **(a)** Schaltsymbol (mit Strom $I_F$ und Spannungen $U_F$, $U_D$) sowie Querschnitt aus p-HL (mit negativ ionisierten Akzeptorrümpfen der Weite $w_p$) und n-HL (mit positiv ionisierten Donatorrümpfen der Weite $w_n$), die zusammen die Raumladungszone (RLZ) bilden.
>
> * **(b)** Bänderdiagramm (Energie über Ort) mit Valenzbandkante $E_V$, Ferminiveau $E_F$, Leitungsbandkante $E_L$ und der inneren Potentialbarriere $eU_D$ über die RLZ.

Die Höhe der inneren Barriere beträgt $eU_D$ bei einem pn-Übergang ohne angelegte äußere Spannung $U_F$. Mit angelegter Spannung ändert sich die Barrierenhöhe wie folgt: $e(U_D - U_F)$. Die Diffusionsspannung $U_D$ hängt von der intrinsischen Ladungsträgerdichte $n_i$, der Akzeptordichte $N_A$ und der Donatordichte $N_D$ ab. Für einen abrupten pn-Übergang ergibt sich:

$$
U_D = \frac{k_B T}{e} \ln\left(\frac{N_A N_D}{n_i^2}\right) = U_T \ln\left(\frac{N_A N_D}{n_i^2}\right) \quad (2.1)
$$

Hierbei ist $k_B = 1,38\ \frac{\text{J}}{\text{s}}$ *(Anm.: im Original so gedruckt, physikalisch $\text{J/K}$)* die Boltzmann-Konstante, $T$ die absolute Temperatur in Kelvin und $e = 1,6 \cdot 10^{-19}\text{ C}$ die Elementarladung, welche zusammen die Temperaturspannung $U_T = \frac{k_B T}{e}$ beschreiben. Das Maximum des internen elektrischen Feldes $E_{\text{in}}$ liegt direkt am pn-Übergang und beträgt:

$$
E_{\text{in}} = \frac{-e N_D w_n}{\epsilon} = \frac{-e N_A w_p}{\epsilon} \quad (2.2)
$$

Das $\epsilon$ gibt die Permittivität des verwendeten Halbleiters an. Die Ausdehnung der RLZ in das n- bzw. p-dotierte Gebiet wird durch $w_n$ bzw. $w_p$ beschrieben und hängt wiederum von den gewählten Dotierungen und der äußeren Spannung $U_F$ ab:

$$
w_p = \left[ \frac{2\epsilon(U_D - U_F)}{e} \frac{N_D}{N_A} \frac{1}{N_A + N_D} \right]^{\frac{1}{2}} = \frac{N_D w_n}{N_A} \quad (2.3)
$$

$$
w_n = \left[ \frac{2\epsilon(U_D - U_F)}{e} \frac{N_A}{N_D} \frac{1}{N_A + N_D} \right]^{\frac{1}{2}} = \frac{N_A w_p}{N_D} \quad (2.4)
$$

Die gegenüberliegenden Enden der RLZ lassen sich gut als Platten eines Kondensators auffassen. Der Abstand zwischen den Platten entspricht der gesamten Weite $w$ der RLZ:

$$
w = w_p + w_n = \left[ \frac{2\epsilon(U_D - U_F)}{e} \frac{N_A + N_D}{N_A N_D} \right]^{\frac{1}{2}} \quad (2.5)
$$

Diese sogenannte Sperrschichtkapazität $C_{\text{SP}}$ lässt sich dann über die Formel des Plattenkondensators mit der Querschnittsfläche $A$ des pn-Übergangs ausdrücken:

$$
C_{\text{SP}} = \epsilon \frac{A}{w} = A \left[ \frac{2\epsilon e N_A N_D}{N_A + N_D} \right]^{\frac{1}{2}} \left[ 4(U_D - U_F) \right]^{-\frac{1}{2}} \quad (2.6)
$$

Allgemein ist eine Kapazität $C$ die durch eine Spannungsänderung $\partial U$ hervorgerufene Ladungsänderung $\partial Q$, sprich $C = \frac{\partial Q}{\partial U}$. Ändert sich die Spannung über dem pn-Übergang, so bedingt dies eine Änderung der injizierten Minoritätsladungsträger in das jeweilige Bahngebiet. Diese durch die Spannungsänderung hervorgerufene Ladungsänderung wird mittels der Diffusionskapazität $C_D$ berücksichtigt:

$$
C_D = \frac{\partial Q}{\partial U_F} = \frac{I_F \tau_T}{U_T} \approx g_D \tau_T \quad (2.7)
$$

Das $\tau_T$ gibt hier eine durchschnittliche Lebensdauer der überschüssigen Minoritätsladungsträger an. Der differentielle Leitwert $g_D$ der Diode berechnet sich wie folgt:

$$
g_D = \frac{\partial I_F}{\partial U_F} \approx \frac{I_F}{U_F} \quad (2.8)
$$

Aus den bisherigen Überlegungen ergeben sich für eine pn-Diode ein Großsignal- und ein Kleinsignalersatzschaltbild (vgl. Abb. 2.2a bzw. Abb. 2.2b). Der Serienwiderstand $R_S$ berücksichtigt die Bahnwiderstände im Halbleiter und die Kontaktwiderstände.

> **Abbildung 2.2: Großsignal- und Kleinsignalersatzschaltbild (Abb. 2.2a bzw. Abb. 2.2b) einer pn-Diode. Die in den Ersatzschaltbildern enthaltenen Elemente sind der Serienwiderstand $R_S$, der differentielle Leitwert $g_D$, die Sperrschichtkapazität $C_{\text{SP}}$ und die Diffusionskapazität $C_D$ \[2\] \[3\].**
>
> * **(a)** Großsignalersatzschaltbild: Reihenschaltung aus $R_S$ (mit Strom $I_F$ und Gesamtspannung $U$) und einer idealen Diode (mit Spannung $U_F$).
>
> * **(b)** Kleinsignalersatzschaltbild: Reihenschaltung aus $R_S$ (mit Kleinsignalstrom $i_F$ und Kleinsignalspannung $u$) und der Parallelschaltung aus $g_D$, $C_{\text{SP}}$ und $C_D$.

### 2.2 I-U-Kennlinie

Im Folgenden Abschnitt wird auf den Ladungsträgertransport durch die pn-Diode mit einer angelegten Spannung $U_F$ und die daraus resultierende I-U-Kennlinie eingegangen. Für die folgende Betrachtung werden einige Annahmen getroffen: Die Spannung $U_F$ fällt ausschließlich über der RLZ ab ($R_S = 0$); es findet keine Rekombination und Generation von Ladungsträgern innerhalb der RLZ statt; die Störung ist klein.

#### Flussbereich

Für $U_F > 0\text{ V}$ verringert sich die innere Barriere um $eU_F$ im Vergleich zu $U_F = 0\text{ V}$. Das innere elektrische Feld verkleinert sich ebenfalls und führt dazu, dass Elektronen vom n- in das p-Gebiet bzw. Löcher vom p- in das n-Gebiet injiziert werden. Die Minoritätsladungsträgerdichte im n- und p-Gebiet erhöht sich an den jeweiligen Rändern der RLZ, wodurch ein für den Ladungsträgertransport verantwortlicher Diffusionsstrom hervorgerufen wird. Die Summe vom Löcherdiffusionsstrom $I_{p,\text{Diff,max}}$ im n-Gebiet und dem Elektronendiffusionsstrom $I_{n,\text{Diff,max}}$ im p-Gebiet am Rand der RLZ ergibt den gesamten durch die pn-Diode fließenden Strom $I_F$. Die Diffusionsströme gehen mit größer werdendem Abstand zum jeweiligen Rand der RLZ in Feldströme $I_{p,\text{Feld}}$, $I_{n,\text{Feld}}$ (auch Driftströme genannt) über. Es lässt sich zeigen, dass für kleine Minoritätsladungsträgerdichtestörungen das benötigte elektrische Feld für den Driftstrom klein gegenüber dem maximalen elektrischen Feld innerhalb der RLZ ist. Wie in Abb. 2.3 zu sehen ist, addieren sich die Feld- und Diffusionsströme am gleichen Ort zum gesamten Strom $I_F$. Für $U_F > 0\text{ V}$ leitet die Diode.

> **Abbildung 2.3: Aufteilung der Diffusions- und Feldströme am pn-Übergang beim Betrieb der Diode in Vorwärtsrichtung \[4\].**
> *(Verlauf der Teilströme $I_n$ und $I_p$ entlang der Ortsachse $x$ um die Raumladungszone zwischen $-x_p$ und $x_n$, deren Summe stets den konstanten Gesamtstrom $I_D$ ergibt)*

#### Ideale Kennlinie

Die Kennlinie der idealen pn-Diode lässt sich durch die Shockley-Gleichung beschreiben:

$$
I_F = I_S \left[ \exp\left(\frac{U_F}{n U_T}\right) - 1 \right] \quad (2.9)
$$

Für die obige Gleichung gilt, dass $R_S = 0$ und somit $U = U_F$ ist. Der Idealitätsfaktor $n$ nimmt Zahlenwerte zwischen $1$ und $2$ an. Für $n \approx 1$ dominiert der Diffusionsstrom und bei $n \approx 2$ bestimmt der Rekombinationsstrom den Verlauf der Diodenkennlinie. Der Sperrsättigungsstrom $I_S$ hängt vom Dotierprofil des pn-Übergangs ab. Bei einem abrupten pn-Übergang lässt sich $I_S$ unter Vernachlässigung von Generation und Rekombination innerhalb der RLZ wie folgt ausdrücken:

$$
I_S = e A \left[ \frac{D_n n_{p0}}{L_n} + \frac{D_p p_{n0}}{L_p} \right] \quad (2.10)
$$

$I_S$ hängt somit von der Diffusionskonstante $D_n$ der Elektronen und $D_p$ der Löcher, der Minoritätsladungsträgerdichte $n_{p0}$ der Elektronen sowie $p_{n0}$ der Löcher im thermodynamischen Gleichgewicht und der Diffusionslänge $L_n$ der Elektronen in das p-Gebiet und $L_p$ der Löcher in das n-Gebiet ab. Die ideale Diodenkennlinie für $n = 1$ und $R_S = 0\ \Omega$ ist in Abb. 2.4 aufgetragen. In Gleichung 2.9 ist der Spannungsabfall über den Bahngebieten im Halbleiter und den Kontaktwiderständen nicht berücksichtigt ($R_S = 0$). Für $R_S > 0\ \Omega$ wird $U_F$ aus Gleichung 2.9 durch $U - I_F R_S$ ersetzt.

> **Abbildung 2.4: In Abb. 2.4a ist die I-U-Kennlinie einer idealen Diode für $I_S = 1\text{ nA}$ und $U_T = 26\text{ mV}$ aufgetragen. Eine vergrößerte Darstellung der Kennlinie um den Nullpunkt herum zeigt Abb. 2.4b.**
>
> * **(a)** Darstellung im Flussbereich ($U$ bis ca. $500\text{ mV}$, $I$ bis $200\text{ mA}$).
>
> * **(b)** Vergrößerte Darstellung um den Ursprung ($U$ von $-200\text{ mV}$ bis $50\text{ mV}$, $I$ von $-1.5\text{ nA}$ bis $3\text{ nA}$).

#### Vergleich von realer und idealer Kennlinie

Neben dem Serienwiderstand führen noch weitere Faktoren dazu, dass die gemessene reale I-U-Kennlinie nicht mit der idealen I-U-Kennlinie einer pn-Diode übereinstimmt. In Abb. 2.5 werden die reale und ideale Kennlinie einer pn-Diode verglichen. Im Flussbereich lassen sich bei der realen Kennlinie die Bereiche (a) bis (d) unterscheiden. Im Bereich (a) bestimmen vor allem der Generations- und Rekombinationsstrom den Verlauf der realen Kennlinie. Zum Teil lässt sich dies in Gleichung 2.9 mit dem Idealitätsfaktor $n \approx 2$ berücksichtigen. Eine gute Übereinstimmung zur Shockley-Gleichung mit dem Idealitätsfaktor $n \approx 1$ herrscht im Bereich (b). Darauf folgt der Hochinjektionsbereich (c), in dem die Konzentration der injizierten Minoritäten vergleichbar zur Majoritätsträgerkonzentration ist. Die in Gleichung 9 vernachlässigten Feldströme müssen in diesem Arbeitsbereich berücksichtigt werden. Der Serienwiderstand $R_S$ dominiert den Verlauf der Kennlinie im Bereich (d). Im Sperrbereich fließt ideal nur der Sperrsättigungsstrom $I_S$. In der Realität nähert sich der Strom nicht dem konstanten Wert $I_S$ an, sondern steigt betraglich mit größer werdender Sperrspannung $U_{\text{SP}} = -U_F$ an (Bereich (e) in Abb. 2.5). Für den Anstieg sind nicht zu vernachlässigende Generations- und Rekombinationsströme sowie Oberflächeneffekte verantwortlich.

> **Abbildung 2.5: Vergleich der idealen und realen Diodenkennlinie in halb-logarithmischer Auftragung \[5\].**
> *(Halb-logarithmisches Diagramm von $|J/J_0|$ über $q|V|/kT$ mit Kennzeichnung der Bereiche (a), (b), (c), (d) in Vorwärtsrichtung, (e) in Rückwärtsrichtung sowie „Junction breakdown“)*

#### Durchbruchsbereich

Im sogenannten Durchbruchsbereich fließt trotz einer angelegten Sperrspannung ($U_F < 0\text{ V}$) ein betragsmäßig signifikanter Strom $|I_F|$. Bei ausreichend großen Sperrspannungen $U_{\text{SP}}$ kommt es bedingt durch das hohe elektrische Feld zu einem Durchbruch des pn-Übergangs und der Strom $|I_F|$ steigt abrupt an. Der schnelle Anstieg von $|I_F|$ und die für den Durchbruch erforderliche Spannung $U_{\text{SP}}$ können zum Überschreiten der maximalen Verlustleistung der Diode führen, wodurch sich der pn-Übergang zu stark erwärmt und endgültig zerstört wird. Das Durchbruchverhalten von Zener-Dioden (Z-Dioden) lässt sich zur Spannungsstabilisierung einsetzen. Die Z-Dioden weisen einen speziell gestalteten pn-Übergang auf, so dass der Durchbruch bei einer bestimmten Sperrspannung $U_Z$ (auch Zenerspannung genannt) auftritt. Für den Durchbruch sind zwei verschiedene Mechanismen verantwortlich: der Zenereffekt (Zenereffect) und der Lawineneffekt (avalanche effect). Beim Zenereffekt tunneln Elektronen vom Valenzband des p-Halbleiters direkt in das Leitungsband des n-Halbleiters (vgl. Abb. 2.6a). Hierfür muss der pn-Übergang sehr hoch dotiert sein, damit das Valenz- und Leitungsband des jeweils gegenüber liegenden p- und n-Gebiets für eine Erhöhung der Tunnelwahrscheinlichkeit hinreichend nah beieinander liegen. Der Zenereffekt dominiert bei Z-Dioden mit $U_Z \le 6\text{ V}$ und weist einen negativen Temperaturkoeffizienten auf. Der Lawinendurchbruch bezeichnet den Prozess, in dem freie Elektronen durch das elektrische Feld innerhalb der RLZ so stark beschleunigt werden, dass diese freien Elektronen bei einem Zusammenstoß mit Gitteratomen weitere Elektronen aus den Atomrümpfen herauslösen (vgl. Abb. 2.6b). Die so zusätzlich gewonnenen freien Elektronen werden wiederum im elektrischen Feld innerhalb der RLZ beschleunigt und generieren bei ihrer Kollision mit weiteren Gitteratomen weitere neue freie Ladungsträger. Der Name Lawinendurchbruch kommt daher, dass sich die Anzahl der freien Elektronen lawinenartig selbst verstärkt, wie eine Lawine beim Herabrollen des Bergs immer größer wird. Der Lawinendurchbruch bestimmt das Verhalten von Z-Dioden mit $U_Z \ge 6\text{ V}$ und weist im Gegensatz zum Zenereffekt einen positiven Temperaturkoeffizienten auf. Folglich ist nicht bei allen käuflich zu erwerbenden Z-Dioden der Zenereffekt für das Durchbruchverhalten verantwortlich.

> **Abbildung 2.6: Darstellung des Zenereffekts (2.6a) und des Lawineneffekts (2.6b) im Bänderdiagramm des pn-Übergangs \[6\].**
>
> * **(a)** Zenereffekt: Tunneln von Elektronen durch die verbotene Zone der Breite $d$ vom Valenzband ins Leitungsband.
>
> * **(b)** Lawineneffekt: Stoßionisation durch heiße Elektronen und Löcher zwischen Leitungsbandkante $W_C$ und Valenzbandkante $W_V$.

## 3 Grundlagen der Solarzelle

Die Solarzelle ist unter den regenerativen Energiequellen ein Energielieferant für den zukünftigen Energiemix. Genutzt wird hierbei die Sonneneinstrahlung bestehend aus elektromagnetischen Wellen vom Ultravioletten bis zum Infraroten Bereich, um diese mit Hilfe des fotoelektrischen Effekts in elektrische Energie umzuwandeln. Der Wellenlängenbereich des Sonnenlichts reicht von $0,2\ \mu\text{m}$ bis $3\ \mu\text{m}$. Mit $E_{\text{PH}} = hf$ bzw. $E_{\text{PH}} = \frac{hc}{\lambda}$ lässt sich über das Plancksche Wirkungsquantum $h = 6,63 \cdot 10^{-34}\text{ J}\cdot\text{s}$ *(im Text $6,63 \cdot 10^{-34}\text{ JK}$)* jedem Photon mit der Frequenz $f$ bzw. der Wellenlänge $\lambda$ seine Energie $E_{\text{PH}}$ zuordnen. Bei einer mittleren Entfernung zwischen Sonne und Erde ist die Strahlungsintensität der Sonne im freien Raum durch die Solarkonstante mit ca. $1353\text{ W m}^{-2}$ gegeben. Durch die Absorption und Reflexionen innerhalb der Atmosphäre wird die Strahlung auf der Erdoberfläche reduziert. Dieser Effekt wird durch den Air-Mass-Quotienten (AM) berücksichtigt, wobei für $\text{AM} = 1,0$ die Lichtstrahlen senkrecht auf die Erdoberfläche auftreten und die Strahlungsintensität auf ca. $925\text{ W m}^{-2}$ abgeschwächt ist \[Sze85b\]. Für kleinere Einfallswinkel (wie z. B. im nördlichen Bereich) erhöht sich der AM-Quotient und die Strahlungsintensität nimmt weiter ab. Die Solarzelle besteht z.B. aus Silizium mit einem flachen pn-Übergang nahe der Oberfläche, wie es in Abb. 3.1a dargestellt ist. Die Vorderseite wird mittels eines ohmschen Kontakts in Form von Streifenleitungen mit Fingern und die Rückseite durch einen ganzflächigen ohmschen Kontakt kontaktiert. Eine Antireflexionsschicht (AR-Schicht) auf der vorderen Oberfläche dient der Erhöhung der Lichtabsorption. Wird nun die Solarzelle mit Licht bestrahlt, erzeugen Photonen mit einer Energie kleiner als die Bandlücke des verwendeten Halbleiters keinen Beitrag zum Spannungsausgang der Solarzelle. Nur Photonen mit einer Energie größer als die Bandlücke des Halbleiters erzeugen Ladungsträger in Form von Elektronen-Loch-Paaren. Durch das elektrische Feld innerhalb der RLZ werden die Ladungsträger voneinander getrennt, so dass zwischen der Vorder- und der Rückseite des Siliziumplättchens eine Ausgangsspannung entsteht. Energien größer als die Bandlücke werden als Wärme an das Kristallgitter abgegeben. Der gesamte Vorgang der Ladungsträgergeneration und der Ladungstrennung ist in Abb. 3.1b veranschaulicht.

> **Abbildung 3.1: Aufbau einer Solarzelle im Querschnitt (Abb. 3.1a). In Abb. 3.1b ist das zugehörige Bänderdiagramm des pn-Übergangs in einer Solarzelle von der Vorder- zur Rückseite abgebildet \[3\].**
>
> * **(a)** Querschnitt: Lichteinfall von oben auf Frontseitenkontakt und $\text{SiO}_2$-Schicht, darunter $n^+$-Schicht, Raumladungszone, $p$-Substrat, $p^+$-Schicht und Rückseitenkontakt.
>
> * **(b)** Bänderdiagramm: Anregung eines Elektron-Loch-Paares durch ein Photon der Energie $hf \ge E_g$ zwischen Valenzband $E_V$ und Leitungsband $E_L$ und anschließende Trennung im Feld der RLZ.

Ein einfaches Ersatzschaltbild besteht aus einer Stromquelle $I_{\text{PH}}$ parallel zur idealen Diode, einem Serienwiderstand $R_S$ und dem Lastwiderstand $R_L$ (vgl. Abb. 3.2). Der Fotostrom $I_{\text{PH}}$ beschreibt den durch die Photonen ideal hervorgerufenen Strom. $I_{\text{PH}}$ lässt sich für eine vorgegebene Air-Mass (z.B. $\text{AM} = 1$) aus dem Produkt der Elementarladung $e$ und der Anzahl der Photonen mit einer Energie $hf \ge E_g$ im Sonnenspektrum bestimmen. Die ideale Diode dient der Modellierung des pn-Übergangs. Der Serienwiderstand $R_S$ berücksichtigt die Bahnwiderstände im Halbleiter und die Kontaktwiderstände an der Vorder- und Rückseite der Solarzelle und soll zunächst mit $R_S = 0\ \Omega$ als ideal angenommen werden.

> **Abbildung 3.2: Einfaches Ersatzschaltbild einer Solarzelle \[3\].**
> *(Parallelschaltung aus Fotostromquelle $I_{\text{PH}}$ und idealer Diode mit Diodenstrom $I_F$ und Spannung $U_F$, über den Serienwiderstand $R_S$ verbunden mit dem Lastwiderstand $R_L$ bei Ausgangsspannung $U$ und Laststrom $I$)*

Für die Diode lässt sich die ideale I-U-Kennlinie durch die bereits erwähnte Shockley-Gleichung beschreiben. Für den Fall $R_S = 0\ \Omega$ gilt $U_F = U$. Löst man nun die Knotengleichung für das Ersatzschaltbild, erhält man die ideale I-U-Kennlinie für eine Solarzelle:

$$
I = I_S \left[ \exp\left(\frac{U}{n U_T}\right) - 1 \right] - I_{\text{PH}} \quad (3.1)
$$

Die berechnete ideale Kennlinie ist in Abb. 3.3 gezeichnet. Der Verlauf durch den vierten Quadranten zeigt, dass hier Leistung entnommen werden kann.

> **Abbildung 3.3: Ideale Kennlinie einer Solarzelle mit $R_S = 0\ \Omega$. Für die Berechnung wurden folgende Werte verwendet: $I_{\text{PH}} = 100\text{ mA}$, $I_S = 1\text{ nA}$, $n = 1$, $T = 300\text{ K}$.**

Normalerweise wird die Kennlinie einer Solarzelle wie in Abb. 3.4 gezeigt dargestellt. Dies kommt einer Spiegelung der Kennlinie an der Abszisse im Bild 3.3 gleich. Der Schnittpunkt mit der Ordinate im Bild 3.4a gibt den Kurzschlussstrom $I_{\text{SC}}$ an, der im Idealfall mit dem Strom $I_{\text{PH}}$ übereinstimmt. Die Leerlaufspannung $U_{\text{OC}}$ ergibt sich beim Schnittpunkt der Kennlinie mit der Abszisse. Die Ausgangsleistung ist gegeben durch $P = U I$ und erreicht einen maximalen Wert bei $P_M = U_M I_M$. Dies entspricht dem Betriebspunkt der maximalen Ausgangsleistung (maximum power point). Der Wirkungsgrad $\eta$ lässt sich aus dem Verhältnis der maximal abgegebenen Leistung $P_M$ zur zugeführten Leistung $P_{\text{IN}}$ berechnen:

$$
\eta = \frac{P_M}{P_{\text{IN}}} = \frac{U_M I_M}{P_{\text{IN}}} = \frac{\text{FF} \cdot I_{\text{PH}} U_{\text{OC}}}{P_{\text{IN}}} \approx \frac{I_{\text{PH}} \left[ U_{\text{OC}} - U_T \ln\left(1 + \frac{U_M}{U_T}\right) - U_T \right]}{P_{\text{IN}}} \quad (3.2)
$$

$\text{FF}$ wird als Füllfaktor bezeichnet und ist wie folgt definiert:

$$
\text{FF} = \frac{U_M I_M}{I_{\text{PH}} U_{\text{OC}}} \quad (3.3)
$$

Die Eingangsleistung $P_{\text{IN}}$ der Sonne entspricht dem Integral über alle Photonen im Sonnenspektrum. Der ideale Wirkungsgrad einer Siliziumsolarzelle beträgt bei $300\text{ K}$ ca. $28\%$.

> **Abbildung 3.4: Weitere Darstellung der idealen Kennlinie einer Solarzelle ($R_S = 0\ \Omega$) mit Kennzeichnung der maximalen Ausgangsleistung $P_M = I_M U_M$ (3.4a). Verschlechterung der maximalen Ausgangsleistung $P_M = I_M U_M$ durch Kontaktwiderstände, hier simuliert mit $R_S = 4\ \Omega$ (3.4b).**

Der ideale Wirkungsgrad lässt sich aufgrund vielfältiger Einflüsse bei einer realen Solarzelle nicht erreichen. Ein Hauptfaktor ist der durch die ohmschen Kontakte verursachte Serienwiderstand $R_S$. Abb. 3.4b verdeutlicht, dass ein Serienwiderstand von $4\ \Omega$ die maximale Ausgangsleistung $P_M = U_M I_M$ deutlich verringert. Der reale Serienwiderstand von Solarzellen liegt je nach Ausführung zwischen $0,4\ \Omega$ bis $0,7\ \Omega$. Ein weiterer Faktor ist die Ladungsträgerrekombination, die den Strom $I_{\text{PH}}$ verkleinert und die maximale Ausgangsleistung um bis zu $25\%$ reduzieren kann.

## 4 Messaufbau

Die Kennlinien der Dioden werden im Zwei-Punkt Messverfahren wie in Abb. 4.1 dargestellt aufgenommen. Die Dioden befinden sich in einem Kasten mit sieben Anschlüssen. Zum Aufnehmen der Kennlinien wird das Kabel (K2) mit der gewünschten Anschlussbuchse verbunden. Das Kabel (K1) verbindet die Kathode der verschiedenen Dioden mit der SMU und muss nicht umgesteckt werden. Die Kennlinien werden alle so aufgenommen, dass die Spannung als Quelle herausgegeben und der hervorgerufene Strom gemessen wird. Folgende Einstellungen sollten an der SMU manuell vorgenommen werden:

1. Integrationszeit (integration time) auf Mittel ($\text{medium} \equiv 4\text{ ms}$) stellen.

2. Filter auf „Aus“ (off) stellen.
   Der Filter gibt die Anzahl der Messungen an, aus denen der arithmetische Mittelwert für einen Messpunkt berechnet wird.

3. Supprimieren (suppress) ausschalten.
   Subtrahiert den beim Einschalten angezeigten Messwert von den nachfolgenden Messwerten.

Für die Beleuchtung des Solarmoduls steht eine Halogenlampe zur Verfügung. Die Intensität der Beleuchtung lässt sich mittels eines Transformators regeln.

**Verwendete Geräte:**

1. Source-Measurement-Unit (SMU) Keithley Model 236
   Maximale Ausgangswerte: $-100\text{ mA} < I < 100\text{ mA}$, $-110\text{ V} < V < 110\text{ V}$
   Beim Betrieb als Spannungsquelle bis $1,1\text{ V}$ beträgt die maximale Schrittweite $100\ \mu\text{V}$.

2. Transformator: DC Power Supply DF1730LCD
   **Achtung:** Die Lampe darf nur im Bereich $I < 1,7\text{ A}$ und $V < 12,6\text{ V}$ betrieben werden!

> **Abbildung 4.1: Messschaltung mit SMU (Keithley Model 236) und Dioden-Messbox.** *(Im Original fälschlicherweise beschriftet mit: „Aufbau und Orientierung des Aktors mit Torsionsaufhängung.“)*
> *(Schaltbild: SMU als Spannungsquelle $U$ und Strommesser $I$ angeschlossen an die Messbox mit den Anschlüssen für $D_1$ direkt, $D_1$ über $R_1$, $D_1$ über $R_2$, sowie $D_2$, $D_2'$ und $D_3$)*

## 5 Vorbereitungsfragen

### Vorbereitungsaufgabe 5.1

Allgemeine Fragen zum pn-Übergang:

1. Erklären Sie Anhand sequentieller Skizzen schrittweise, wie die Raumladungszone an einem pn-Übergang entsteht.

2. Zeichnen Sie das Bänderdiagramm für einen pn-Übergang. Achten Sie auf die vollständige Beschriftung des Diagramms und der relevanten Kenngrößen.

3. Zeichnen Sie das Schaltsymbol für eine Diode und kennzeichnen Sie die Kathode, Anode und elektrischen Größen.

### Vorbereitungsaufgabe 5.2

Fragen zur I-U-Kennlinie einer Diode:

1. Geben Sie die Shockley-Gleichung für die Beschreibung der I-U-Kennlinie einer Diode an und benennen Sie alle Größen.

2. Skizzieren sie qualitativ die I-U-Kennlinie mit linear skalierter Abszisse und
   (a) linear
   (b) logarithmisch
   skalierter Ordinate.

3. Wie lässt sich die Auswertung 7.2 der Messaufgabe 6.1.1 realisieren? Geben Sie hierzu eine Rechnung und einen Graphen zur Beschreibung Ihres Vorgehens an.

4. Wie ändert sich die I-U-Kennlinie der Diode unter Berücksichtigung eines Widerstandes in Serie zum pn-Übergang? Wie lässt sich mit dieser Überlegung die Auswertungsaufgabe 7.3 umsetzen? Bitte erläutern Sie zwei mögliche Vorgehensweisen mithilfe geeigneter Graphen.

### Vorbereitungsaufgabe 5.3

Fragen zur Solarzelle:

1. Zeichnen Sie ein einfaches Ersatzschaltbild für eine Fotodiode unter Berücksichtigung von Bahn- und Kontaktwiderständen mit Hilfe eines Serienwiderstandes $R_S$.

2. Schreiben Sie die Gleichung für die ideale I-U-Kennlinie einer Fotodiode für $R_S = 0$ auf.

3. Skizzieren sie qualitativ die I-U-Kennlinie einer Fotodiode:
   (a) mit $R_S = 0$ und im Dunkeln (ohne Beleuchtung).
   (b) mit $R_S = 0$ und im Hellen (mit Beleuchtung).
   (c) mit $R_S > 0$ und im Hellen (mit Beleuchtung).

4. Leiten Sie den Ausdruck für die maximale Leistung $P_M = U_M I_M$ der idealen Fotodiode her.
   **Hinweis:** Hierbei kann eine graphische Betrachtung der Leistungskennlinie hilfreich sein. Außerdem kann angenommen werden: $I_{\text{PH}} \gg I_S$, $\left(\frac{U_T}{U_M}\right)^2 \ll 1$.

## 6 Messaufgaben

### Messaufgabe 6.1

1. Nehmen Sie die I-U-Kennlinie der Diode $D_1$ ohne Serienwiderstand auf.

2. Nehmen Sie zusätzlich die I-U-Kennlinie der Diode $D_1$ ohne Serienwiderstand um den Nullpunkt herum auf.

3. Nehmen Sie die I-U-Kennlinie der Diode $D_1$ mit Serienwiderstand ($R_1$ oder $R_2$) auf.

### Messaufgabe 6.2

1. Nehmen Sie die Kennlinie der Diode $D_2$ auf. Wählen Sie dafür ein geeignetes Intervall.

2. Nehmen Sie die Kennlinie der Diode $D_2'$ auf. Bitte bis maximal $2\text{ V}$ messen.

### Messaufgabe 6.3

Nehmen Sie die Kennlinie des Solarmoduls

1. im Dunkeln und

2. mit künstlicher Beleuchtung auf. Geben Sie den eingestellten Strom und die Spannung der Spannungsquelle an.

## 7 Auswertungsaufgaben

**Allgemein:**

* Kennzeichnen Sie die markanten Punkte in den Kennlinien deutlich.

* Markieren Sie auch die verwendeten Messpunkte.

* Geben Sie die Schrittweite an.

* Falls Unstetigkeiten vorhanden sind, diese bitte erläutern.

### Auswertungsaufgabe 7.1

1. Tragen Sie mit der Hilfe von Origin die I-U-Kennlinien der Diode $D_1$ mit linearer Achsenskalierung auf.

2. Erstellen Sie auch eine I-U-Kennlinie um den Nullpunkt herum für die Diode $D_1$ ohne Serienwiderstand.

Was sehen Sie in den Kennlinien? Stimmen die Ergebnisse mit Ihren Erwartungen aus der Vorbereitung überein?

### Auswertungsaufgabe 7.2

Extrahieren Sie aus der I-U-Kennlinie der Diode $D_1$ ohne einen Serienwiderstand die Größen für den Sperrsättigungsstrom $I_S$ und den Idealitätsfaktor $n$. Welche Werte sind zu erwarten?

### Auswertungsaufgabe 7.3

Bestimmen und vergleichen Sie aus der I-U-Kennlinie der Diode $D_1$ mit einem Serienwiderstand die Größe von $R_S$ auf zwei unterschiedliche Vorgehensweisen. Welche Methode ist besser und warum?
**Hinweis:** Eine Methode ist über die Verhältnisse der Ströme (siehe Vorbesprechung) mit und ohne Serienwiderstand vorgegeben.

### Auswertungsaufgabe 7.4

Tragen Sie die Kennlinien der Dioden $D_2$ und $D_2'$ auf.

1. Wo liegen die Unterschiede zwischen den Kennlinien der Dioden $D_1$, $D_2$ und $D_2'$?

2. Um was für einen Diodentyp handelt es sich bei der Diode $D_2$? Welcher Effekt tritt auf? Wie funktioniert dieser Effekt?

3. Um was für einen Diodentyp handelt es sich bei der Diode $D_2'$? Warum steigt der Strom bei der Diode $D_2'$ erst später an als bei der Diode $D_2$? An welchem Wert in der Shockley-Gleichung könnte es liegen?

### Auswertungsaufgabe 7.5

1. Tragen Sie die I-U-Kennlinien des Solarmoduls in ein Diagramm auf:
   (a) im Dunkeln
   (b) mit künstlicher Beleuchtung

2. Wie groß ist $I_{\text{PH}}$?

3. Bestimmen Sie die maximale Leistung $P_M$ und die zugehörigen Werte für $I_M$ und $U_M$.

4. Bestimmen Sie die Leistung des Transformators. Recherchieren Sie den Wirkungsgrad herkömmlicher Halogenlampen? Wie viel Leistung kann maximal auf dem Solarmodul auftreffen? Beziehen Sie hierzu auch eine Abschätzung der Verluste durch die Geometrie des Messaufbaus mit ein.

5. Ermitteln Sie den Wirkungsgrad des Solarmoduls und vergleichen Sie diesen mit dem Wirkungsgrad kommerzieller Solarmodule. Wodurch lassen sich eventuelle Unterschiede erklären?

## Literatur

* **\[1\]** F. Thuselt, *Physik der Halbleiterbauelemente: Einführendes Lehrbuch für Ingenieure und Physiker*. Springer Spektrum Berlin, Heidelberg, 2018, ISBN: 9783662576380.

* **\[2\]** L. Stiny, „Die pn-Diode (Halbleiterdiode)“, ger, in *Schnelleinführung Elektronik*, Wiesbaden: Springer Fachmedien Wiesbaden, 2021, S. 35-51, ISBN: 3658334614.

* **\[3\]** M. Reisch, *Halbleiter-Bauelemente*, Ser. Springer-Lehrbuch. Springer, 2005, ISBN: 9783540213840.

* **\[4\]** H. Göbel, *Einführung in die Halbleiter-Schaltungstechnik*. Springer Vieweg Berlin, Heidelberg, 2019, ISBN: 9783662565636.

* **\[5\]** S. Sze, Y. Li und K. Ng, *Physics of Semiconductor Devices*. Wiley, 2021, ISBN: 9781119429111.

* **\[6\]** M. Reisch, *Elektronische Bauelemente*. Springer-Verlag Berlin Heidelberg, 2007, ISBN: 9783540340140.