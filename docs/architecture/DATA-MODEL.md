# Data Model

## Relazioni principali

Area di lavoro 1:N Progetti
Progetto 1:N Attività
Attività N:N Attività tramite dipendenze
Attività 1:N Sottotask tramite self-relation
Progetto 1:N Riunioni e decisioni
Richiesta 0..1:1 Progetto generato

## Regole

- Ogni attività operativa deve appartenere a un progetto.
- Ogni progetto deve avere owner, stato, priorità e periodo.
- Ogni richiesta deve essere valutata prima della conversione.
- Le informazioni riservate devono vivere in pagine con permessi reali.
