## SPECIFICHE
Contiene le specifiche del prodotto inserito. Per ogni istanza sono presenti le seguenti proprietà:
1. **id**: identifica in modo univoco ogni specifica di un determinato prodotto
2. **descrizione**: specifica del prodotto
3. **tipo**: se è un collegamento ad un file o a una scritta
4. **visibileA**:  garantisce il livello di visibilità di una specifica; per esempio solo il livello massimo (ruolo AMMINISTRATORE) può visualizzare la specifica relativa all'account administrator.
5. **fkProdotto**: chiave esterna  prodotto a cui è riferita la specifica

## PRODOTTO
Contiene i dati del prodotto. Per ogni istanza sono presenti le seguenti proprietà:
1. **idProdotto**: identifica in modo univoco un determinato prodotto
2. **cb**: codice a barre del prodotto formato da 15 caratteri in sistema esadecimale che verranno codificati con code128
3. **siglia**: nome del prodotto inserito
4. **timestamp**: 
5. **fkCategoria**:
6. **fkUtente**: 

