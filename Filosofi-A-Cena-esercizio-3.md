<h1> I filosofi a cena </h1>
<p> <i> I filosofi a cena </i> è un esercizio molto conosciuto nell'ambito informatico, questo compito illustra il <b> problema della concorrenza</b> e <b>sincronizzazione dei processi.</b> Il problema è: ci sono 5 filosofi attorno a un tavolo e per mangiare hanno bisogno di 2 forchette, in questo tavolo ci sono 5 forchette quindi ogni filosofo ha la forchetta sia a destra sia a sinistra. La questione è di sincronizzare i filosofi ,che in questo caso sono "thread", in modo tale da non entrare in conflitto con le forchette e fare in modo che quando uno mangia quello al suo fianco aspetta e pensa. </p> <br>
<a href='https://postimg.org/image/lu8hfwmxn/' target='_blank'><img src='https://s9.postimg.org/56gzdes67/IC338850.png' border='0' alt='IC338850'/><br /><a target='_blank' href='https://postimage.io/index.php?lang=italian'></a><br />
<p>Lo scopo di quest esercizio è di capire attraverso questo codice <a href="https://github.com/Prof-Matteo-Palitto-JCMaxwell/MultiThreading/blob/master/FilosofiACena.java">"filosofi a cena" </a> i concetti dei seguenti metodi:<br>
<ul>
<li> <b>Wait()</b>; </li>
<li> <b>Notify()</b>; </li>
<li> <b>NotifyAll()</b>; </li>
</ul>
e il concetto di <b>Enum</b>, che non è un metodo ma una variabile.
</p>
<h3> ENUM () </h3>
<p> Partiamo col spiegare l'unica variabile. Enum significa enumerator e viene usato per dichiarare un'enumerazione. E' pensato per poter assumere solo un determinato set di valori scelti ovviamente dallo sviluppatore. <br>
Analizziamo il nostro codice:
<hr>
   public enum Azione {
<br>
<dir>PENSA(0),  
<br>
vuolePRENDEREforchette(1),  
<br>
ASPETTAforchette (2), 
<br>
MANGIA (3), 
<br>
seNEandatoVIA (4);
<br>
}
</dir>
<hr>
Come possiamo notare enum in questo caso può assumere 5 valori, che sono: PENSA(0), vuolePRENDEREforchette(1), ASPETTAforchette(2), MANGIA(3), seNEandatoVIA(4). Perchè è molto utile enum? Perchè durante la compilazione del codice avviene un controllo sulla validità degli input, se invece usassimo le stringhe non verrebe segnalato nessun errore ma il codice non funziona. Quindi nei casi in cui nei programmi ci sono delle variabili costanti è bene usare Enum invece che string onde evitare errori di sintassi che si provocherebbero usando string. Questo è uno dei motivi per cui conviene usare enum. </p>
<h3> WAIT () </h3>
Passiamo ora a spiegare il concetto del metodo Wait(). Questo metodo lo troviamo in questo pezzo di codice: <br>
<hr>
public synchronized void aspettaFORCHETTE() {
<br>
<dir>try {
<dir>wait(); 
<br>} catch (InterruptedException ex) {
<br>Logger.getLogger(Tavola.class.getName()).log(Level.SEVERE, null, ex);
<br>}
</dir>}
</dir>
<hr>
Wait() si usa quando si vuol far uscire dal monitor, o meglio di far rilasciare il possesso di quel derminato metodo in cui è invocato wait(), un thread e dunque lo si mette in stato di attesa. Quindi il thread che accede al metodo aspettaFORCHETTE entra in stato di wait() fino a quando non ritornerà "in fila" attraverso notify() o notifyAll().
<h3> NOTIFY() e NOTIFYALL() </h3>
Il metodo notify() serve per rimettere in fila il primo thread in stato di wait(). Mentre notifyall() fa la stessa cosa di notify() ma a differenza che rimette in coda tutti i threads per competere di nuovo per la risorsa richeista.
Esempio del codice: 
<hr>
<dir>public synchronized void posaFORCHETTE (int Sinistra) {
<br><dir>int Destra = Sinistra + 1;        
<br>if (Destra == posti) {
<br><dir>Destra = 0;
<br></dir>}
<br>forchetta[Sinistra] = true; 
<br>forchetta[Destra] = true; 
<br>notifyAll();
<br>}
<br></dir></dir>}
<hr>
In questo caso notifyAll() invia una notifica a tutti i threads che in attesa che un thread ha riposato le forhcette quindi sono di nuovo disponibili e si possono rimettere in coda per "competerle".
<br><b> NOTA BENE </b>: in questi metodi vi è necessariamente l'ultilizzo di synchronized(che abbiamo visto nel TicTacToe Esercizio2).