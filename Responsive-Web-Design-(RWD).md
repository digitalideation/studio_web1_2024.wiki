## Einleitung

Was bis vor einigen Jahren noch als «Feature» angesehen werden konnte, ist heute in den meisten Fällen eine Selbstverständlichkeit geworden. Ist eine Website auf einem Smartphone nicht oder nur umständlich bedienbar, löst das im besten Fall ein Stirnrunzeln aus oder sie wird, vermutlich die Regel, schleunigst wieder geschlossen und nach einer Alternative gesucht. 

Responsive Design im Zusammenhang mit der Gestaltung von Inhalten im Webkontext ist weit mehr als eine «Anpassung» von Layouts und Stylings auf unterschiedliche Ausgabeformate. Viel mehr geht es dabei darum, den Umgang mit der Formatlosigkeit zu erlernen. Oder um es mit den Worten von Boris Périsset auszudrücken:

--

> ### Wir müssen lernen, den Inhalt mit unseren Designangaben in Wasser zu verwandeln. So kann der Inhalt in beliebige Gefässe fliessen und sieht immer gut aus.

Boris Périsset, [Webdesign Essentials](https://www.webdesign-essentials.ch/)

--

[![be-water-my-friend](https://github.com/user-attachments/assets/dcb1780a-b9c2-4acc-b735-b0074fe46182)](https://youtu.be/cJMwBwFj5nQ?si=Zncqn_iDlJCzy99Q)

## Warum?

Die Aussage, dass heute sämtliche Inhalte im Web auf allen verfügbaren Geräten zugänglich sein soll, wäre zu kurz gegriffen. In erster Linie geht es darum zu verstehen, an wen wir unser Produkt richten bzw., wer unsere Benutzer sind, was diese im Sinn haben und wie wir ihren Bedürfnissen und Erwartungen gerecht werden können. Dabei kommt es in der Praxis durchaus vor, dass für gewisse Applikationen kaum Zugriffe von einem Smartphone oder Tablet aus zu erwarten sind. Umgekehrt gibt es wiederum solche, die sich insbesondere an kleine, mobile Ausgabegeräte fokussieren. 

In den meisten Fällen aber müssen wir uns aus Gründen der User Experience (UX) vom Gedanken an fixe Formate lösen und versuchen, das Design an unsere Inhalte auszurichten und diese als dynamisches, fluides Element zu betrachten, welches es darzustellen und interpretierbar zu machen gilt.

## Wie?

![1 HTML-File für alle Devices](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5c6f082f1d1c7681498f0b9a_Responsive-Design.svg)

### 1 HTML-File für alle Devices

Es ist undenkbar, für alle erdenklichen Devices und Ausgabeformate verschiedene Versionen der Code-Base anzulegen. Nicht nur in finanzieller Hinsicht sondern auch aus Gründen des Unterhalts. Die definierte HTML-Struktur (HTML-DOM) soll sich auf allen Devices durchziehen. Ändert die HTML-Struktur, muss dies mit CSS-Grid oder Javascript überbrückt werden.

### Referenzwerte
Das Format im Webdesign ist flexibel. Wir wissen dennoch zwei wichtige Aspekte.

**Die flexible Breite**

Die Breite wird durch den jeweiligen Device definiert. Da wir nicht alle Device-breiten kennen, müssen wir auf die Breite mit prozentualen Proportionen reagieren. Die Breite ist der dominante Teil, die Höhe reagiert auf die Breite und verdrängt den Inhalt nach unten.

**Die flexible Höhe**

Die Höhe wird durch den Inhalt sowie die gegebene Breite definiert. Webseiten bauen auf unserer Lese-Logik auf. Statt zu blättern wird alles untereinander gereiht oder dann weiter verlinkt.

![Flexible Breite und Höhe](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5c6f089d1d1c76663b8f0bac_Format-Identita%CC%88t.svg)

### Prozentuale Verhältnisse
Da wir die Flussbreite nicht kennen, müssen wir in proportionalen Verhältnissen denken statt in fixen Grössen. Relative Werte sind das A und O für eine responsive Designlogik und werden meist in einer prozentualen Form wieder gegeben. Entweder von Null bis Hundert oder dann von Null bis Eins (mit Kommas).

![Prozentuale Werte 1](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5f5fd55483240a4e76227f3f_prozent-wert.svg)
![Prozentuale Werte 2](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5c6f08ca0151457cbfbc64cd_responsive.svg)

Ein Element nimmt sich 0-100 % des Platzes, in dem es eingebettet ist. Wichtig dabei zu merken ist Folgendes: Es ist wie beim Parent-Child Prinzip.

**Parent basiert:** Der Parent ist dabei das Ganze und darin sind die Child-Elemente, die sich ihren Platz nehmen. Nicht immer ist der «Parent», also die 100 % klar ersichtlich.

**Layout basierter Wert:** In den meisten Fällen ist der Prozentwert in der Abhängigkeit der HTML-Verschachtelung. Also ein Layout basierter Wert.

Er kann aber auch durchaus eine Schriftgrösse oder eine andere Abhängigkeit sein.

### View-Width (`vw`) und View-Height (`vh`)

![Viewport](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5f5fd38e2dfd344dbb07f08f_vw-vh-wert.svg)

Damit sich der Wert vom Layout basiertem Prozent unterscheidet, wird die Prozentzahl als `0-100vw` oder `vh` angegeben.

Insbesondere der `vw`-Wert (dominante Breite) ist spannend fürs responsive Design, da er dramatisch auf die Grössenunterschiede des Viewports reagiert. Zu merken ist auch, dass alle relativen Werte an unzähligen Stellen eingefügt werden können. z. B. `10vw` als Höhenabstand zwischen zwei Elementen.

### Relation zur Schriftgrösse (`em`/`rem`)

Die Werte `em` und `rem` (root em) sind ebenfalls relative Werte und beziehen sich auf die definierte Schriftgrösse (`font-size`) des Eltern-Elements (`em`) bzw. der im Root (`html`) definierten Standard Schriftgrösse (`rem`)

![fontsize-relation](https://cdn.prod.website-files.com/5a33efbe8f4b940001466e6d/5f5fda3d2dfd3456180c4101_em-wert.svg)

Der `em`-Wert kann und soll nicht nur als Schriftgrösse herhalten. So kann die Schriftgrösse als Referenz auch für Abstände (z.B. Margin und Paddings), Distanzen von relativ positionierten Elementen oder anderen Layout bedingten Abhängigkeiten mit der Schriftgrösse genutzt werden.

## Quellen:
- [Web Design Essentials](https://www.webdesign-essentials.ch/) (Boris Périsset, ehrenamtliches Web-Projekt)
- [The fundamentals of responsive web design](https://99designs.com/blog/tips/responsive-web-design-key-tips-and-approaches/) (Tristan Le Breton, 99designs Blog)