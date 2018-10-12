# **App "Core"**
All'interno dell'app "Core" sono definiti i modelli di dato utilizzati trasversalmente da tutte le App

## **Tabella "Lingua"**
Lista delle lingue utilizzate per le traduzioni 

Campo | Tipo | Descrizione 
----  |----  |----
 id | Char(2),pk | Due caratteri che identificano la lingua (es: IT, EN, DE...) 
lingua | Char(20) | Nome in italiano (es: italiano, inglese, tedesco)
originale | Char(20) | Nome in lingua originale (es: italiano, english, deutsche)

# **App "Moduli"**
Gestisce la definizione dei moduli funzionali che compongono le macchine.
I moduli sono raggruppati in tipologie, come ad esempio orientatore, sollevamento, canale.
Questo permette una semplificazione nella gestione della configurazione macchina: si opera aggiungendo un modulo selezionandolo da una lista in base alla tipologia.
Ogni modulo è composto da una lista di Sigle che indicano il mnome funzionale del componente elettrico.


Campo | Tipo | Descrizione
----|----|----
id | Char(20),pk | Nome mnemonico  
descrizione | Char(60) | Descrizione del modulo
tipo | ->(TipoModulo) | Tipo del modulo
opzione | Boolean | se a True indica che si tratta di un'opzione per modulo 
