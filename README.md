# 🏛️ LATINUM — Quiz interattivo di Latino

Quiz interattivo per il **III Liceo delle Scienze Umane**, con **oltre 400 domande** suddivise in sezioni tematiche. Funziona direttamente nel browser, senza installazioni.

🔗 **Demo live:** `https://TUO-USERNAME.github.io/latinum-quiz/`

---

## 📚 Sezioni

| Categoria | Sottosezioni |
|-----------|-------------|
| **Declinazioni** | I · II · III · IV · V |
| **Complementi** | — |
| **Verbi Attivi e Passivi** | Indicativo (att./pass.) · Congiuntivo (att./pass.) · Infinito (att./pass.) · Participio (att./pass.) · Gerundio |
| **Verbi Deponenti** | — |
| **Costrutti** | Prop. Finale · Prop. Infinitiva · Prop. Relativa · Cum Narrativo · Ablativo Assoluto · Perifrastica att./pass. |

---

## 🚀 Pubblicazione su GitHub Pages

### Metodo semplice (solo `index.html`)

Il repository contiene un unico file `index.html` — **nessun build, nessuna dipendenza**.

1. **Crea un repository pubblico** su GitHub (es. `latinum-quiz`)

2. **Carica `index.html`** (e questo `README.md`) nel repository:
   - Via interfaccia web: *Add file → Upload files*
   - Oppure da terminale:
     ```bash
     git init
     git add index.html README.md
     git commit -m "primo commit"
     git branch -M main
     git remote add origin https://github.com/TUO-USERNAME/latinum-quiz.git
     git push -u origin main
     ```

3. **Attiva GitHub Pages:**
   - Vai su **Settings → Pages**
   - In *Source* seleziona **Deploy from a branch**
   - Scegli branch `main`, cartella `/ (root)`
   - Clicca **Save**

4. Dopo circa 1 minuto il sito è online su:
   ```
   https://TUO-USERNAME.github.io/latinum-quiz/
   ```

---

## ✨ Funzionalità

- 20 domande randomizzate per ogni sezione (estratte da un pool più ampio)
- Opzioni rimescolate ad ogni partenza
- Feedback immediato con spiegazione dopo ogni risposta
- Bottoni **← Indietro** e **Avanti →** per navigare
- Barra di progressione
- Schermata finale con punteggio e giudizio
- Layout responsive per desktop e mobile

---

## 🛠️ Tecnologie

- [React 18](https://react.dev/) via CDN
- [Babel Standalone](https://babeljs.io/docs/babel-standalone) per la trasformazione JSX nel browser
- Nessun framework CSS — stili inline puri
- **Zero dipendenze da installare**

---

## 📄 Licenza

Uso libero per scopi didattici.
