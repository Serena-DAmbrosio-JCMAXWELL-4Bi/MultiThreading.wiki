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
<p>ESEMPIO DI CODICE ESEGUITO</p>







![run cod](http://i64.tinypic.com/jfi0zo.png)
<p> In questo esercizio è sorto un problema, cioè che i Threads entrano in conflitto quando accedono alla stessa variabile, per ovviare a questo problema bisogna usare i MONITOR.</p>

<h4> Ringraziamenti </h4>
<p>Ringrazio Amhed Khattab che ha commentato, sulla pull request creata dal professore, scrivendo in che modo si 
genera il tempo random stabilito un range. Gianmarco Rampulla per aver anche lui commentato scrivendo come
si inseriscono le immagini sulla wiki e aver spiegato a cosa serve il metodo join, Stefano Cilenti il quale mi ha dato una mano per fare la condizione da verificare quando toe capiti dopo tac. </p> 