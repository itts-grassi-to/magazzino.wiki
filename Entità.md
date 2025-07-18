## SPECIFICHE
Contiene le specifiche del prodotto inserito. Per ogni istanza sono presenti le seguenti proprietà:
1. **id**: identifica in modo univoco ogni specifica di un determinato prodotto
2. **descrizione**: specifica del prodotto
3. **tipo**: se è un collegamento ad un file o a una scritta
4. **visibileA**:  garantisce il livello di visibilità di una specifica; per esempio solo il livello massimo (ruolo AMMINISTRATORE) può visualizzare la specifica relativa all'account administrator.
5. **fkProdotto**: chiave esterna  prodotto a cui è riferita la specifica

## CATEGORIE
Contiene le categorie (per esempio _ferramenta, computer, pannelli solari_, etc) di appartenenza dei prodotti. Per ogni istanza sono presenti le seguenti proprietà:
1. **idCategoria**: identifica in modo univoco la categoria
2. **descrizione**:  etichetta della categoria (per esempio _ferramenta, computer, pannelli solari_, etc)

## PRODOTTO
Contiene i dati del prodotto. Per ogni istanza sono presenti le seguenti proprietà:
1. **idProdotto**: identifica in modo univoco un determinato prodotto
2. **cb**: codice a barre del prodotto formato da 15 caratteri in sistema esadecimale che verranno codificati con code128
3. **siglia**: nome del prodotto inserito
4. **timestamp**: timestamp dell'inserimento del prodotto 
5. **quantita**: quantità del prodotto
6. **um**: unita di misura del prodotto
7. **stato**: indica se il prodotto è disponibile, non disponibile, evaso
8. **fkCategoria**: codice della categoria del prodotto
9. **fkUtente**: codice dell'utente che ha inserito il prodotto

## ASSET_OLDER
Contiene i dati dei luoghi o delle persone a cui viene assegnato un prodotto. Per ogni istanza sono presenti le seguenti proprietà:
1. **idAsset**: identifica in modo univoco l'asset
2. **sigla**: identifica in modo univoco dove o a chi il prodotto sarà assegnato. Per esempio se un computer dovrà essere assegnato all'aula I23 la sigla sarà **I23*. Se il computer verrà assegnato ad uno studente la sigla puotrà essere la sua matricola o la sua email istituzionale
3. **descrizione**: tutte le informazioni che possono servire in una ricerca dell'asset older (per esempio nome e cognome dell'alunno  

## ASSEGNARE
L'associazione assegnare diventerà una tabella che oltre al timestamp conterrà le chiavi esterne del prodotto, dell'asset older, dell'utente assegnatore. Conterrà i seguenti campi:
1. **fkProdotto**: chiave esterna del prodotto
2. **fkAsset**: chiave esterna dell'asset
3. **fkUtente**: chiave esterna dell'utente assegnatore
4. **dataAssegnazione**: timestamp dell'assegnazione
5. **idAssegnare**: un campo che farà da chiave primaria e permetterà di conservare lo storico dei movimenti: l'ultimo inserimento sarà quello attuale
