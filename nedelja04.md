U toku nedelje 4 dorađivano je kretanje kamere na miša. Problem je bio šta raditi kada se dođe do ivice ekrana, ali je kompromisno rešenje implementirano (ne sasvim elegantno, ali za sada tako ostaje, zbog vremenskog okvira).

Implementirano je pametno rešenje prikazivanja centralnog krstića, kao i štampanje imena u dnu ekrana (gluOrtho2D - ortogonalna projekcija i korišćenje glutBitmapCharacter). 

Dodata je rotirajuća, parametrizovana sfera na centru sobe.

**Slika 1.** Trenutno stanje projekta. 
![nedelja04](https://github.com/MATF-RG18/RG40-lonely-room/blob/master/screenshots/nedelja04.png)

Dalji plan:
* Ideja sa sferom je da se pucanjem kuglice u nju, njena boja promeni.  
* Smisliti kako ispaliti kuglicu.
* Istražiti osvetljenje i osvetliti zidove različitim osvetljenjem i sferu nekim drugim. 