# Prise de RDV SunStair

Page de réservation de 15 minutes, ouverte par le QR code de la feuille d'audit.

- Les créneaux et les RDV sont gardés dans Supabase (voir `rdv/README.md` dans l'outil SunStair Audit).
- `config.js` contient seulement l'adresse du projet et la clé publique, faite pour être publique.
- Le réveil quotidien (`.github/workflows/reveil.yml`) empêche Supabase gratuit de se mettre en pause.
