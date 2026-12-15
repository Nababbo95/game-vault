# Game Vault

Archivio retrogaming personale, offline-first. I dati (ROM, salvataggi, copertine) restano nel browser tramite IndexedDB. Nessun account.

Questa repository contiene il progetto web (TanStack Start). **Non include un APK Android**: in questo ambiente non c'è l'SDK Android e GitHub da qui non accetta il caricamento di file binari nelle Release.

## Avvio locale

```bash
npm install
npm run dev
```

L'app ascolta sulla porta 8080.

## Cosa c'è

- Libreria, scheda gioco, player con sandbox HTML
- Shop, statistiche, backup/merge, controller
- Emulazione web (EmulatorJS) quando il core è configurato
- Azahar / 3DS resta fuori dal browser

Sorgenti dell'app in `src/lib/vault` e `src/components/vault`.
