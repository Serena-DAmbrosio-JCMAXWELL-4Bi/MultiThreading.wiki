<h1>TicTacToe ESERCIZIO 2</h1>
<p> In quest'esercizio si è appreso: 
<ul>
<li> L'utilizzo dei monitor. </li>
<i> cosa sono i monitor </i>
<p> I MONITORs sono degli oggetti che controllano come interagiscono tra di loro i Threads, inoltre mette a disposizione delle variabili ad altri oggetti che sono all'interno dei Threads. Di conseguenza i threads non entrano in conflitto. A livello informatico per utilizzare i monitor vi è la necessità di creare una classe monitor "Monitor" che contiene una variabile che salva l'ultimo thread. Per l'accesso alle variabili condivise dal Monitor si deve solo usare i metodi messi a disposizione dal Monitor. I metodi del Monitor hanno una parola-chiave : Synchronized. Questa parola permette di far usare lr variabili a un thread per volta.</p>
</ul>

<br>


<p>ESEMPIO DI CODICE ESEGUITO
run:
<br>
Main Thread iniziata...
<br>
<TIC> TIC: 10
<br>
<TOE> TOE: 10
<br>
<TAC> TAC: 10
<br>
<TOE> TOE: 9 --------
<br>
<TIC> TIC: 9
<br>
<TOE> TOE: 8
<br>
<TAC> TAC: 9
<br>
<TOE> TOE: 7 --------
<br>
<TIC> TIC: 8
<br>
<TOE> TOE: 6
<br>
<TAC> TAC: 8
<br>
<TOE> TOE: 5 --------
<br>
<TOE> TOE: 4
<br>
<TIC> TIC: 7
<br>
<TOE> TOE: 3
<br>
<TOE> TOE: 2
<br>
<TAC> TAC: 7
<br>
<TOE> TOE: 1 --------
<br>
<TIC> TIC: 6
<br>
<TAC> TAC: 6
<br>
<TIC> TIC: 5
<br>
<TAC> TAC: 5
<br>
<TIC> TIC: 4
<br>
<TAC> TAC: 4
<br>
<TIC> TIC: 3
<br>
<TAC> TAC: 3
<br>
<TIC> TIC: 2
<br>
<TAC> TAC: 2
<br>
<TIC> TIC: 1
<br>
<TAC> TAC: 1
<br>
Main Thread completata! tempo di esecuzione: 7460ms
<br>
Toe è capitato dopo di Tac: 4 volte;
<br>
BUILD SUCCESSFUL (total time: 7 seconds)
</p>

<h4> ESPERIMENTO : Cosa succede se si toglie il synchronized? </h4>
<p>
Main Thread iniziata...
<br>
<TIC> TIC: 10
<br>
<TAC> TAC: 10
<br>
<TOE> TOE: 10
<br>
<TIC> TIC: 9
<br>
<TAC> TAC: 9
<br>
<TIC> TIC: 8
<br>
<TOE> TOE: 9
<br>
<TIC> TIC: 7
<br>
<TAC> TAC: 8
<br>
<TOE> TOE: 8
<br>
<TIC> TIC: 6
<br>
<TOE> TOE: 7
<br>
<TAC> TAC: 7
<br>
<TAC> TAC: 6
<br>
<TIC> TIC: 5
<br>
<TAC> TAC: 5
<br>
<TOE> TOE: 6
<br>
<TAC> TAC: 4
<br>
<TIC> TIC: 4
<br>
<TAC> TAC: 3
<br>
<TOE> TOE: 5
<br>
<TIC> TIC: 3
<br>
<TIC> TIC: 2
<br>
<TOE> TOE: 4
<br>
<TAC> TAC: 2
<br>
<TOE> TOE: 3
<br>
<TAC> TAC: 1
<br>
<TIC> TIC: 1
<br>
<TOE> TOE: 2
<br>
<TOE> TOE: 1
<br>
Main Thread completata! tempo di esecuzione: 2873ms
<br>
Toe è capitato dopo di Tac: 0 volte;
<br>
Come si può notare se ti toglie la parola-chiave <i>synchronized</i> quel metodo non funziona bene in quanto non viene incrementato il punteggio e quindi ci sono dei problemi sulla variabile condivisa dai vari threads.</p>
<p><b>Ringrazio</b> Teodora Chirila e Gianmarco Rampulla per avermi aiutato con gli errori che mi sono usciti nel codice, che seppur banali non sono riuscita a capire da sola. Luca Ronca per la gestione della wiki. Nuovamente Gianmarco Rampulla e Alessandro Ampala per aver collaborato nella pullrequest dandomi risposte ai miei dubbi. </p> 