<h1>TicTacToe</h1>
<p> In quest'esercizio si è appreso: 
<ul>
<li> La definizione di Thread;</li>
<li> Creare i thread in java (grazie alla seguente riga di codice);</li>
 <i>Thread tic = new Thread (new TicTacToe("TIC"));</i>
<li> Generare numeri random compresi tra 100 e 400;</li>
 <i>int casuale=100+(int)(Math.random()*300);</i>
<li> thread.join();</li>
 <i>il quale permette di aspettare che un thread finisca per continuare con l'elaborazione</i>
<li> TimeUnit.MILLISECONDS.sleep().</li>
 <i>il quale permette di far fermare un thread momentaneamente.</i>
<li>L'utilizzo dei <b>monitor</b>. </li>
 
</ul>

<br>
<br>
<p>ESEMPIO DI CODICE ESEGUITO
run:
Main Thread iniziata...
<TIC> TIC: 10
<TOE> TOE: 10
<TAC> TAC: 10
<TOE> TOE: 9 <--------
<TIC> TIC: 9
<TOE> TOE: 8
<TAC> TAC: 9
<TOE> TOE: 7 <--------
<TIC> TIC: 8
<TOE> TOE: 6
<TAC> TAC: 8
<TOE> TOE: 5 <--------
<TOE> TOE: 4
<TIC> TIC: 7
<TOE> TOE: 3
<TOE> TOE: 2
<TAC> TAC: 7
<TOE> TOE: 1 <--------
<TIC> TIC: 6
<TAC> TAC: 6
<TIC> TIC: 5
<TAC> TAC: 5
<TIC> TIC: 4
<TAC> TAC: 4
<TIC> TIC: 3
<TAC> TAC: 3
<TIC> TIC: 2
<TAC> TAC: 2
<TIC> TIC: 1
<TAC> TAC: 1
Main Thread completata! tempo di esecuzione: 7460ms
Toe è capitato dopo di Tac: 4 volte;
BUILD SUCCESSFUL (total time: 7 seconds)
</p>


<h4> Ringraziamenti </h4>
<p>Ringrazio Teodora Chirila e Gianmarco Rampulla per avermi aiutato con gli errori che mi sono usciti nel codice, che seppur banali non sono riuscita a capire da sola. </p> 