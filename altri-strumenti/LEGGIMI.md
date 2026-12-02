# Provare l'agente con altri strumenti

La demo è pensata per **Claude Code** e **claude.ai**: per quelli segui [COME_PROVARE.md](../COME_PROVARE.md) e ignora questa cartella.

Se vuoi provarla con un altro agente AI (per esempio **Codex / ChatGPT**, Cursor, GitHub Copilot, Gemini CLI), qui trovi le stesse istruzioni nel formato che leggono questi strumenti:

- `AGENTS.md` · chi è l'agente e le regole che valgono sempre (stesso contenuto di `CLAUDE.md`)
- `skills/case-study-immedia/SKILL.md` · il percorso del case (stesso contenuto di `.claude/skills/case-study-immedia/SKILL.md`)

## Come usarle
Gli strumenti cercano questi file in posti precisi, quindi prima di partire spostali così:

1. Copia `AGENTS.md` nella **cartella principale** dell'agente (accanto a `CLAUDE.md`).
2. Crea nella cartella principale la cartella `.agents/skills/` (con il punto davanti) e copiaci dentro la cartella `case-study-immedia`. Il percorso finale è `.agents/skills/case-study-immedia/SKILL.md`.
3. Apri la cartella principale con lo strumento e scrivi: `Il progetto A29 è chiuso, prepariamo il case`.

Se lo strumento non supporta le skill, scrivi invece: `Leggi AGENTS.md e .agents/skills/case-study-immedia/SKILL.md, poi: il progetto A29 è chiuso, prepariamo il case`.

## Da sapere
- L'agente è stato **testato solo con Claude**. Con altri strumenti il comportamento può essere diverso: se lo provi, racconta nel canale del gruppo cosa hai visto.
- Queste copie vengono aggiornate insieme ai file di Claude. Scaricale sempre da GitHub.
