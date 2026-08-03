# Momenta — pagine per GitHub Pages

Contiene le due pagine che servono ad App Store Connect:
- `index.html` → **Privacy Policy**
- `support.html` → **Supporto**

Il repo git è già inizializzato con un primo commit. Devi solo creare il repo su GitHub, fare push e attivare Pages.

---

## Opzione A — con GitHub CLI (`gh`) — la più veloce
Dalla cartella `store/gh-pages`:

```bash
gh repo create momenta --public --source=. --remote=origin --push
```

Poi attiva Pages:
```bash
gh api -X POST repos/{owner}/momenta/pages -f "source[branch]=main" -f "source[path]=/"
```

## Opzione B — a mano (senza `gh`)
1. Crea un repo **pubblico** su GitHub chiamato `momenta` (senza README).
2. Dalla cartella `store/gh-pages`:
```bash
git remote add origin https://github.com/TUO_USERNAME/momenta.git
git branch -M main
git push -u origin main
```
3. Su GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.

---

## Gli URL che otterrai (da incollare in App Store Connect)
Sostituisci `TUO_USERNAME`:

- **Privacy Policy URL:** `https://TUO_USERNAME.github.io/momenta/`
- **Support URL:** `https://TUO_USERNAME.github.io/momenta/support.html`

> La pubblicazione di Pages richiede 1–2 minuti la prima volta. Se vuoi un nome più "brandizzato" puoi anche usare un dominio tuo (Pages → Custom domain), ma non è necessario per pubblicare l'app.
