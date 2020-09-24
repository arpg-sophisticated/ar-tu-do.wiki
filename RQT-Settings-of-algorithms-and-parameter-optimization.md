During testing we raised the number of parameters that can be adjusted at runtime drastically. For information how to change them, please have a look at [[ General usage ]].

It is possible to save and load settings with that tool. We placed some working ones from our test sessions in the ```rqt``` directory of the project. Additionally you'll get some more configurations and information how good they were from the file ```rqt-results.ods``` in the ```doc``` directory.

<img src="images/rqt.png" width="1000"/>

In the following we'll give you an overview about the parameters:

\begin{itemize}
\item Wallfollowing-Algorithmus
    \begin{itemize}
        \item \texttt{usable\_laser\_range}: Genutzter LiDAR-Sichtbereich in Grad
        \item \texttt{usable\_laser\_range\_wall\_detection}: Genutzter LiDAR-Sichtbereich in Grad, in dem die Trennung zwischen den beiden Wänden erkannt werden kann
        \item \texttt{max\_laser\_range}: Maximale Distanz bis zu der der LiDAR-Punkte genutzt werden
        \item \texttt{target\_method}: Umschalten zwischen Lenkalgorithmen (0: Immer in der Mitte der Strecke fahren, 1: Kreistangenten benutzen, 2: Die am weitest entfernte Zielposition suchen mit der das Auto an den Wänden mit einem Sicherheitabstand vorbeikommt)
        \item \texttt{use\_voxel}: Wechsel zwischen Benutzung der LiDAR-Punktwolke oder der Voxel-Methode
        \item \texttt{use\_obstacle\_avoidance}: Eine simple Lösung zur langsamen Hindernisumfahrung
        \item \texttt{safety\_wall\_distance}: Sicherheitsabstand in Metern für die Kreistangenten-Methode und dem Suchen der am weitest entfernte Zielposition der das Auto an den Wänden mit einem Sicherheitabstand vorbeikommt
        \item \texttt{max\_predicted\_distance}: Maximale Distanz in Metern, die für den nahsten Streckenmittelpunkt verwendet wird
        \item \texttt{emergency\_slowdown}: Verlangsamt das Auto in einer unerwartet scharfen Kurve besonders
        \item \texttt{advanced\_trajector}: Distanz in Metern, in der das Auto in einer Rechtskurve auf die linke Seite der Strecke fährt und vice versa
        \item \texttt{advanced\_trajector\_distance}: Distanz in Anteil von der halben Streckenbreite, die das Auto in einer Rechtskurve auf die linke Seite der Strecke fährt und vice versa
        \item \texttt{radius\_curve\_entry\_proportion}: Maximales Verhältnis der Kurvenradien bis ein Kurveneingang detektiert wird
        \item \texttt{max\_speed}: Maximal erlaubte Geschwindigkeit
        \item \texttt{min\_possible\_steering\_angle}: Minimal möglicher Lenkwinkel in Anteil am Maximalen Lenkwinkel, der immer möglich sein muss
        \item \texttt{max\_steering\_angle}: Maximal möglicher Lenkwinkel in Grad, den das Auto aufgrund seiner Hardwaregegebenheiten einschlagen kann
        \item \texttt{brake\_safety\_margin}: Abstand in Metern vor einem Kurveneingang, bei dem das Auto die Zielgeschwindigkeit für die Kurve erreicht haben muss
        \item \texttt{pid\_p}: p-Wert des PID-Controllers
        \item \texttt{pid\_d}: d-Wert des PID-Controllers
        \item \texttt{pid\_i}: i-Wert des PID-Controllers
        \item \texttt{anti\_windup}: Anti windup des PID-Controllers in Sekunden
    \end{itemize}
    \item Physikalische Parameter
        \begin{itemize}
            \item \texttt{dynamic\_friction}: Gleitreibungskoeffizient der Reifen auf dem Boden der Strecke
        \end{itemize}
    \item Boxing \begin{itemize}
        \item \texttt{voxel\_size}: Größe der Voxel in $m$
        \item \texttt{lidar\_point\_percentage}: Prozentualer Anteil der LiDAR Punkte die tatsächlich verwendet werden
        \item \texttt{filter\_by\_min\_score\_enabled}: Score Filter ein-/ausschalten
        \item \texttt{filter\_by\_min\_score}: Score Schwellwert für Score Filter
        \item \texttt{sor\_enabled}: Statistische Ausreißerentfernung aktivieren
        \item \texttt{enable\_colors}: Auswertung von Farbinformationen ein-/ausschalten
        \item \texttt{adjacent\_voxels}: Bei Auswertung von Farbinformationen auch diagnoal liegende Voxel beachten
        \item \texttt{color\_levels}: Menge an verschiedenen Werte für je R, G, B auf die quantisiert wird
        \item \texttt{color\_samples}: Menge an Punkten die aus der Farbwolke beachtet werden
    \end{itemize}
    
    \item Voxel Classifier \begin{itemize}
        \item \texttt{cluster\_minimum\_points}: Minimale Anzahl von Nachbarpunkten, damit ein Punkt als Kernpunkt gilt.
        \item \texttt{cluster\_epsilon}: Minimaler Abstand zwischen Punkten, damit diese als Nachbarn gelten
        \item \texttt{color\_weight}: Gewichtung für Farbwerte bei Abstandsberechnung
    \end{itemize}
    
    \item Wall Detection \begin{itemize}
        \item \texttt{wall\_search\_radius}: Abstand nach vorne in dem das Auto nach Wänden links und rechts sucht
        \item \texttt{use\_prediction\_for\_walls}: Kreisregression verwenden um Clusterwaisen zu Wänden dazuzuzählen
        \item \texttt{use\_prediction\_for\_obstacles}: Kreisregression verwenden um Cluster nicht als Hindernisse zu zählen
        \item \texttt{regression\_minimum\_score}: Minimale Anzahl an Voxel in der Nähe einer Wand, damit dieses Cluster zu einer wand regressiert wird
        \item \texttt{minimum\_confidence}: Minimaler Konfidenzwert\\ ($1 - left\_score/right\_score$) um zu entscheiden ob dieses Cluster zu einer Wand regressiert wird
    \end{itemize} 
\end{itemize}

