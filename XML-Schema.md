## info

## media-channels

## programme

## Categories (Genre)

* Es werden maximal die ersten 3 angegebenen Genre ausgewertet.
* Die ID ist für die Anzeige ausschlagebend 
* Der Name wird als Schlagwort in der Suche verwendet. 

`<code class="XML">`  
`<categories>`  
  `<category name="Reagge	" id="12"/>`  
  `<category name="Elektronika" id="2"/>`  
`</categories>`  
`</code>`  


## Transmit-times

mit "transmit-times" (plural mit s) beginnt der Bereich, der alle Sendezeiten einer Sendung/Redaktion beschreibt.
* es können mehrere Sendezeiten für eine Sendung angegeben werden.
* jede Sendezeit beginnt mit transmit-time (singluar ohne s)
* Rhytmusregeln werden in Sondersendung, täglich (daily), wochenbasiert (weekly) oder monatsorientiert (weekOfMonth) unterschieden.

*Recurrence* definiert den Unterschied zwischen *Sondersendung* und *Serie*
recurrence="false" ist eine Sondersendung 
recurrence="true" ist eine regelmäßigen Ausstrahlung (Serie).

*Rerun* definiert den Unterschied zwischen *Erstausstrahlung* und *Wiederholung*
 rerun="false" ist eine Erstausstrahlung
 rerun="true"  ist eine reine inhaltliche Wiederholung eines anderen Termins 

*Allgemeines*
* Nicht-wiederkehrende Sendungstermine überschreiben wiederkehrende Sendungstermine grundsätzlich
* Wiederkehrende Sendungstermine werden in ihrer Prio abgearbeitet, wenn alle Prios gleich sind gewinnt bei Kollisionen nur ein Termin
* Regeln werden NICHT auf Konsistenz geprüft dies muss schon bei der Sendeplanerstellung geschehen
