[README.md](https://github.com/user-attachments/files/31262800/README.md)
# 🌱 Rinascita 58

**App per il percorso di calisthenics progressivo** pensata per chi riprende l'attività fisica dopo i 50 anni.  
Basata su una scheda di 8 settimane (estendibile) con esercizi a corpo libero, timer, metronomo e diario automatico.

---

## 🎯 Caratteristiche principali

- **8 settimane di programmazione** (con possibilità di aggiungere nuove settimane)
- **Allenamenti A e B** alternati (3 sedute a settimana)
- **Timer di recupero** con preset 60″, 90″, 120″ e avvio/stop manuale
- **Metronomo integrato** regolabile in BPM e volume per mantenere il ritmo
- **Caricamento immagini** per ogni esercizio (utile per avere i riferimenti visivi dal PDF)
- **Diario automatico** – completando tutti gli esercizi e fermando il timer, la seduta viene segnata automaticamente
- **Modifica delle serie** – puoi aumentare o diminuire il numero di serie per ogni esercizio
- **Aggiungi / Elimina settimane** – flessibilità per proseguire oltre le 8 settimane
- **Salvataggio locale** – tutti i progressi (esercizi svolti, diario, immagini, numero di serie) vengono salvati nel browser (localStorage)

---

## 📱 Come usare l'app

1. **Scegli la settimana** (pulsanti numerati) e l'allenamento **A** o **B**.
2. **Segui gli esercizi**: per ogni esercizio vedi il nome, le ripetizioni e il numero di serie.
   - Clicca sul **cerchio** per segnare l'esercizio come completato.
   - Usa i pulsanti **+** e **−** per modificare il numero di serie.
   - Clicca su **📖** per aprire il pannello tecnico: qui trovi la descrizione, i cue, la progressione e la possibilità di **caricare un'immagine** dimostrativa.
3. **Timer di recupero** – premi 60″, 90″ o 120″ per avviare il conto alla rovescia, oppure usa “▶ Avvia” per avviare/fermare manualmente. Il timer ti avvisa con una vibrazione allo scadere.
4. **Metronomo** – imposta i BPM e il volume, poi premi “▶ Avvia” per sentire un click ritmico che ti aiuta a mantenere il tempo durante gli esercizi.
5. **Diario** – quando hai completato **tutti gli esercizi** della sessione, premi **“Stop”** sul timer: la prima seduta libera della settimana verrà segnata automaticamente nel diario. Puoi anche segnare manualmente le sedute cliccando sui cerchi nella sezione “Diario rapido”.

---

## 🖼️ Personalizzazione delle immagini

Ogni esercizio può avere un'immagine di riferimento (es. uno screenshot del tuo PDF).  
Per caricarla:
- Apri il pannello tecnico dell'esercizio (clicca su **📖**).
- Nella sezione “Immagine”, clicca su **Scegli file** e seleziona l'immagine dal tuo computer.
- Premi **Carica**: l'immagine viene salvata nel browser e sarà visibile ogni volta che aprirai quel pannello.
- Per rimuoverla, usa il pulsante **Rimuovi**.

---

## 🧩 Modifica delle settimane

- **Aggiungi una settimana** – clicca su “+ Aggiungi” per creare una nuova settimana che copia gli esercizi dell'ultima settimana esistente.
- **Elimina l'ultima settimana** – clicca su “🗑️ Elimina” per rimuovere l'ultima settimana (dopo una conferma). Non è possibile eliminare l'unica settimana rimasta.

---

## 🛠️ Tecnologie utilizzate

- **HTML5**, **CSS3** e **JavaScript** puro (nessuna libreria esterna)
- **localStorage** per il salvataggio dei dati (esercizi completati, diario, immagini, settimane personalizzate)
- **Web Audio API** per il metronomo
- **GitHub Pages** per l'hosting gratuito

---

## 🚀 Pubblicazione su GitHub Pages

1. Carica il file `index.html` (e opzionalmente il `README.md`) nel tuo repository GitHub.
2. Vai su **Settings** → **Pages**.
3. Seleziona il branch `main` e salva.
4. L'app sarà disponibile all'indirizzo:  
   `https://tuo-username.github.io/nome-repository/`

---

## 📄 Licenza

Questo progetto è rilasciato sotto licenza **MIT** – sei libero di usarlo, modificarlo e condividerlo.

---

## 🙏 Riferimenti

La scheda di allenamento originale è basata su linee guida NHS, ACE Fitness, FitCraft, Core Exercise Solutions e Zing Coach.  
L'app è stata sviluppata come strumento personale per facilitare il percorso di allenamento.

---

**Buon allenamento! 💪🌱**
