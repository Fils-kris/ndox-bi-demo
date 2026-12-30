# Audio wolof

`wolof/` contient les clips enregistrés par l'équipe (copie de `Assistant Vocal/enregistrements_wolof`).
`src/lib/voice.ts` choisit et enchaîne les clips selon l'état du point, avec les mêmes règles que la borne.
Si un clip ne peut pas être lu, l'écran IVR utilise la synthèse vocale du navigateur (texte français).
