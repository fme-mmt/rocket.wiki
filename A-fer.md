### Dia 14/10

 * Visita Manel Soria.

 * Reproduir `heat_of_comb(self,T)` i `adiabatic_flame_temp` del paquet `thermopy` usant una matriu provident del `pandas` i `numpy`

 * Afegir coses de com es calcula _l'entalpia de formació estàndard_.

### Dia 21/10

* Càlcul de les propietats dels compostos a partir dels coeficients `burcat`.

He fet un nou commit (`0a7912182456d586f7ab7f6829ae9cab470126bf`) amb el `burcat.py` canviat. 
Les instruccions d'instal·lació les trobareu al comentari d'aquest commit.

### Dia 28/10
* Comprovar que el nou càlcul `burcat.Mixture.go` per l'exemple 4 dóna el mateix valor d'energia de Gibbs que el `hsgmix`.

* Esquema de la **midterm presentation**


### Dia 4/11
**Midterm presentation**

* Preguntar a MS perquè l'exemple 4 no està balançat.
   - MS: No està clar que `H` sigui `H+`i `OH` sigui `OH-`. A la referència (quina?) surt això
   

* S'ha de complir que la suma d'atoms de cada element s'ha de mantenir?
   - Si. La manera més clara de fer-ho és mantenir totes les variables `n` com positives i deixar el          sistema lineal d'equacions igualats al àtoms inicial.


## Dia 11/11
* Provar amb sistema d'equacions no homogeni.
   - Veure http://stackoverflow.com/questions/11155721/positive-directional-derivative-for-linesearch
   - o mètode http://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.optimize.fmin_cobyla.html que admet tolerància en les restriccions.

## Dia 25/11
* Examinar el codi Matlab per veure perquè l'Energia de Gibbs dóna diferent del càlcul en Python.
