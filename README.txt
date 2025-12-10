<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Form studenti</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Gestione studenti (max 3)</h1>

  <form id="formStudente" action="">
    <table>
      <tr>
        <td><label for="nome">Nome</label></td>
        <td><input type="text" id="nome" name="nome"></td>
      </tr>
      <tr>
        <td><label for="cognome">Cognome</label></td>
        <td><input type="text" id="cognome" name="cognome"></td>
      </tr>
      <tr>
        <td><label for="sesso">Sesso</label></td>
        <td>
          <select id="sesso" name="sesso">
            <option value="">--seleziona--</option>
            <option value="M">Maschio</option>
            <option value="F">Femmina</option>
            <option value="Altro">Altro</option>
          </select>
        </td>
      </tr>
      <tr>
        <td colspan="2" style="text-align:center;">
          <input type="button" id="btnInvio" value="Invio">
          <input type="reset" id="btnReset" value="Reset">
        </td>
      </tr>
    </table>
  </form>

  <hr>

  <div>
    <label for="cognomeRicerca">Cerca / elimina per cognome:</label>
    <input type="text" id="cognomeRicerca" placeholder="Inserisci cognome">
    <input type="button" id="btnMostra" value="Mostra studente">
    <input type="button" id="btnElimina" value="Elimina studente">
  </div>

  <hr>

  <div>
    <button id="btnMostraTutti">Mostra tutti gli studenti</button>
  </div>

  <h2>Output</h2>
  <div id="output" aria-live="polite"></div>

  <script src="script.js"></script>
</body>
</html>


------------

body {
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 20px auto;
  line-height: 1.4;
}
table { width: 100%; }
td { padding: 6px; vertical-align: middle; }
#output {
  border: 1px solid #ccc;
  padding: 10px;
  min-height: 80px;
  background: #fafafa;
}
button, input[type="button"], input[type="reset"] {
  margin: 4px;
  padding: 6px 10px;
}

----------

// script.js

// array che contiene gli studenti (oggetti). Variabile globale semplice.
let studenti = [];

// funzioni esposte subito al caricamento della pagina
window.onload = function() {
  // collego i bottoni alle funzioni
  let btnInvio = document.getElementById('btnInvio');
  btnInvio.addEventListener('click', aggiungiStudente);

  let btnMostra = document.getElementById('btnMostra');
  btnMostra.addEventListener('click', mostraStudentePerCognome);

  let btnElimina = document.getElementById('btnElimina');
  btnElimina.addEventListener('click', eliminaStudentePerCognome);

  let btnMostraTutti = document.getElementById('btnMostraTutti');
  btnMostraTutti.addEventListener('click', mostraTuttiStudenti);

  // mostra stato iniziale
  aggiornaOutput("Nessuno studente inserito ancora.");
};

// aggiunge uno studente (fino a 3)
function aggiungiStudente() {
  // prendo i valori quando servono
  let nome = document.getElementById('nome').value.trim();
  let cognome = document.getElementById('cognome').value.trim();
  let sesso = document.getElementById('sesso').value;

  // semplici controlli
  if (nome === "" || cognome === "" || sesso === "") {
    alert("Compila tutti i campi (nome, cognome, sesso).");
    return;
  }

  // limite a 3 persone
  if (studenti.length >= 3) {
    alert("Puoi inserire al massimo 3 studenti.");
    return;
  }

  // creo l'oggetto studente quando serve
  let studente = {
    nome: nome,
    cognome: cognome,
    sesso: sesso
  };

  // aggiungo all'array
  studenti.push(studente);

  // messaggio di conferma e aggiorno output
  aggiornaOutput("Studente aggiunto: " + nome + " " + cognome + " (" + sesso + ").");

  // pulisco il form (reset riga)
  document.getElementById('formStudente').reset();
}

// mostra uno studente cercando per cognome (case-insensitive)
function mostraStudentePerCognome() {
  let ricerca = document.getElementById('cognomeRicerca').value.trim();
  if (ricerca === "") {
    alert("Inserisci il cognome da cercare.");
    return;
  }

  // cerco tutti i corrispondenti (potrebbero esserci omonimi)
  let risultati = studenti.filter(function(s) {
    return s.cognome.toLowerCase() === ricerca.toLowerCase();
  });

  if (risultati.length === 0) {
    aggiornaOutput("Nessuno studente trovato con cognome: " + ricerca);
    return;
  }

  // costruisco il testo
  let testo = "Risultati per cognome '" + ricerca + "':<br>";
  for (let i = 0; i < risultati.length; i++) {
    let s = risultati[i];
    testo += (i+1) + ") " + s.nome + " " + s.cognome + " - Sesso: " + s.sesso + "<br>";
  }
  aggiornaOutput(testo);
}

// elimina il primo studente che ha quel cognome (case-insensitive)
function eliminaStudentePerCognome() {
  let ricerca = document.getElementById('cognomeRicerca').value.trim();
  if (ricerca === "") {
    alert("Inserisci il cognome da eliminare.");
    return;
  }

  // trovo l'indice del primo che corrisponde
  let indice = -1;
  for (let i = 0; i < studenti.length; i++) {
    if (studenti[i].cognome.toLowerCase() === ricerca.toLowerCase()) {
      indice = i;
      break;
    }
  }

  if (indice === -1) {
    aggiornaOutput("Nessuno studente trovato con cognome: " + ricerca);
    return;
  }

  // rimuovo dallo array
  let rimosso = studenti.splice(indice, 1)[0]; // splice ritorna un array
  aggiornaOutput("Studente eliminato: " + rimosso.nome + " " + rimosso.cognome);
}

// mostra tutti gli studenti presenti
function mostraTuttiStudenti() {
  if (studenti.length === 0) {
    aggiornaOutput("Nessuno studente inserito.");
    return;
  }
  let testo = "Elenco studenti (" + studenti.length + "):<br>";
  for (let i = 0; i < studenti.length; i++) {
    let s = studenti[i];
    testo += (i+1) + ") " + s.nome + " " + s.cognome + " - Sesso: " + s.sesso + "<br>";
  }
  aggiornaOutput(testo);
}

// funzione di utilità per aggiornare l'area di output
function aggiornaOutput(html) {
  let out = document.getElementById('output');
  out.innerHTML = html;
}
