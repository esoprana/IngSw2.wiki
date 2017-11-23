# Progetto Ingegneria del software 2
Topic: Bots+UI to assist students  (API: API.AI or similar)

[![Waffle.io - Columns and their card count](https://badge.waffle.io/esoprana/IngSw2.svg?columns=all)](https://waffle.io/esoprana/IngSw2)

## Visione
### Scopo
Spesso le informazioni riguardanti avvisi, orari, eventi riguardanti l'università sono divise tra loro e raggruppate non per corso ma per dipartimento. A causa di questo è necessario guardare più risorse e spesso le informazioni lette non sono rilevanti al proprio corso. Lo scopo di questo progetto è creare un bot e un sito che aggregano queste informazioni e le filtrano per ottenere un unico punto dove ottenere tutte le informazioni già filtrate in base al corso seguito.

### Mockups
#### Sito

[Desktop site mockup](https://drive.google.com/open?id=0B5dyeCuM8NSSZG5aLUc4YzRpS0U)

[Mobile site mockup](https://drive.google.com/open?id=0B5dyeCuM8NSSTEZkVWhkR0ljRE0)

#### Telegram bot
[Video](https://drive.google.com/file/d/0B5dyeCuM8NSSOVlXMnV6eElDcmc/view?usp=sharing)

### Content for final demo
#### Sito
* Il form deve permettere di filtrare le materie/corsi ai quali si è interessati.
* Durante la selezione delle categorie(dipartimento, corso, anno) all'interno del sito le categorie sottostanti non rilevanti verrano escluse(es: verranno esclusi i corsi di fisica una volta selezionato il dipartimento di informatica)
* Una volta selezionate le materie/corsi verranno visualizzate solo le informazioni pertinenti
* Il sito deve poter aggiornare la maggiorparte del contenuto senza richiedere di ricaricare la pagina

#### Telegram bot
* Memorizzazione delle informazioni dell'utente(dipartimento,corso,anno)
* Visualizzazione dell'orario, degli esami e degli eventi promossi dal dipertimento sotto richiesta(es: "Che orario ho domani?")

### Tecnologie usate
1. Api.ai
2. Telegram
3. nodejs

### Acceptance strategy
Per ridurre al minimo i rischi dovuti a problemi improvvisi ci impegnamo a:
1. Incontrarci per discutere dei vari problemi avuti durante l'implementazione
2. Utilizzare gruppi per poter comunicare continuamente riguardo allo stato del progetto
3. Utilizzare stumenti quali bug tracker e waffle.io per essere tutti informati delle problematiche e quindi poter aiutarci nel minor tempo possibile

## Componenti/Architettura
1. Backend nodejs diviso in "moduli"(a cui può essere delegata la risposta) per ottenere i dati necessari quali eventi, avvisi, orari, esami/sessioni.
2. Frontend web in nodejs
3. Frontend con bot telegram con l'utilizzo di api.ai e nodejs

## Organizzazione
**Branching strategy:** GitFlow

**Metodi di comunicazione:**
1. Gruppi di whatsapp/telegram
2. Incontri
3. Utilizzo di bug tracker, waffle.io e wiki di GitHub per mantenere le informazioni riguardanti il progetto

**Divisione compiti:** 

_Inizialmente:_
* Enrico Soprana, Marco Civettini -> Backend
* Jan Oradini -> Telegram bot
* Daniel Truzzi -> Sito 

_Una volta completato il backend:_
* Enrico Soprana, Jan Oradini -> Telegram bot
* Marco Civettini, Daniel Truzzi -> Sito

### User stories
#### Backend

_User story 1_

Possibile richiedere attraverso l'interfaccia dell'API informazioni riguardanti l'orario e le sessioni/esami

_User story 2_

Possibile richiedere attraverso l'interfaccia dell'API informazioni riguardanti l'orario, le sessioni/esami, gli avvisi e gli eventi promossi dal dipartimento

#### Sito
_User story_
Procedimento:
1. L'utente seleziona dalla sidebar di sinistra attraverso il form le materie seguite
2. La pagina si aggiorna automaticamente una volta selezionata la materia per riflettere il cambiamento nei "filtri"

#### Telegram bot

**Release 1**

Possono essere richieste esplicitamente informazioni sull'orario e sugli esami/sessioni senza la possibilità di aggiungere o rimuovere corsi.

_User story 1_

Procedimento:
1. L'utente apre la chat con il bot facendo partire la conversazione
2. Il bot richiede il dipartimento di appartenenza
3. Il bot una volta ricevuta la risposta chiede il corso di appartenenza visualizzando unicamente quelli del dipartimento selezionato
4. Il bot chiede l'anno nel quale si è con il percorso
5. Ora l'utente può chiedere informazioni normalmente in linguaggio naturale interpretato da api.ai

**Release 2**

Visualizzate informazioni su orario, esami/sessioni, avvisi e eventi sia sotto richiesta esplicita, sia a causa di un cambiamento nella pagina da cui il bot ricava le informazioni.  

_User story 2_

Procedimento:
1. L'utente chiede di rimuovere/aggiungere un corso/materia
2. Il bot chiede quale corso e successivamente la rimuove/aggiunge dalla/alla lista di corsi seguiti dall'utente
3. Alla prossima richiesta dall'utente non verranno visualizzate/verranno visualizzate informazioni riguardanti il corso rimosso/aggiunto

_User story 3_

Procedimento:
1. Avviene un cambiamento rilevante nella pagina degli avvisi/eventi
2. L'utente viene informato del cambiamento

### Componenti del gruppo:
1. Marco Civettini
2. Jan Oradini
3. Enrico Soprana
4. Daniel Truzzi