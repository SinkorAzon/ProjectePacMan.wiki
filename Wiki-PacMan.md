# Contingut del Joc Pac-Man  

## Pantalla Principal.  
![image](https://user-images.githubusercontent.com/71662908/110127114-80ed5980-7dc5-11eb-93c3-896fa4903345.png)  

La pagina conte:  

* Incorpora un formulari on es obligatori introduir el nom del jugador, ja que si no es introdueix ens apareixerà un missatge informatiu del problema i no ens permet accedir al joc. Aquest formulari conte dos caixes de text per el nom del jugador i el email i un selector unic per la dificultat.  

* Incorpora un boto que mostra la informació del nostre dispositiu.  

* Incorpora un boto per iniciar el joc. Només inicia si es compleix el requisit d'introduir el nom de jugador. També desa les dades del jugador mitjançant localStorage quan es prem el boto.


## Pantalla del Joc.  
![image](https://user-images.githubusercontent.com/71662908/110128246-e130cb00-7dc6-11eb-9918-1c8196dc51cc.png)

La pagina conte:  

* Incorpora un boto per tornar a la pagina principal.  

* Incorpora un boto per reiniciar el joc.  

* Incorpora un boto que ens mostra la informació del joc i funcionalitats.  

* Incorpora el mapa del joc.  


## Funcionalitat del joc.  
![image](https://user-images.githubusercontent.com/71662908/110128734-6f0cb600-7dc7-11eb-93f6-7a1e0e05618e.png)

El que es mostra al mapa es:
* Punts blancs que ens donem 10 punts.
* Boles grogues que ens donen 100 punts.
* Cireres que ens donem 250 punts, 1 vida i 10 segons més de joc.
* Fantasmes. Si el pacman toca a un fantasma perd totes les vides (Game Over). 
* Les roques que el pacman no pot atravesar i si colisione amb un roca perd una vida 

El que es mostra a la part inferior del mapa es:  
* La puntuació que anem aconseguint. Iniciem amb 0 punts.
* Les vides que tenim. Iniciem amb 10 - Mode Easy, 5 - Mode Standard, 3 - Mode Hard i 1 Mode Hell (Aixo depen de la dificultat).
* La dificultat escollida a la pagina principal.
* El temps restant que tenim per finalitzar el joc.  

Per guanyar la partida cal menjar tot que es mostra al mapa. El tipus de menjar que es mostra al joc son els punts blancs que ens donen 10 punts, les boles grans que ens donen 100 punts i les cireres que ens donen 250 punts, una vida i 10 segons mes de joc.

Per perdre t'has de quedar sense vides, sense temps o haver-se estrellat amb un dels fantasmes. 







