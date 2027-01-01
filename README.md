# jeedom_sonoffdiy

Fork de [sigalou/jeedom_sonoffdiy](https://github.com/sigalou/jeedom_sonoffdiy) (dernière version d'origine : avril 2022).

## Change logs

### Janvier 2027
- L'ancien réglage « toutes les 5 minutes » est conservé lors de la mise à jour.
- Un équipement qui ne répond pas ne bloque plus le rafraîchissement des autres (abandon après 5 s).
- Compatibilité PHP 8 (Debian 12) : envoi des commandes et démon.

### Mars 2024
- Lecture automatique de l'état toutes les 5, 10, 15 ou 60 minutes, au choix par équipement.
- Message d'erreur plus précis quand un équipement est injoignable.

### Janvier 2023
- MiniR3 : état à la mise sous tension, mode pulse et état de fin de pulse.
- MiniR2 et MiniR3 : fonctionnement sans device ID.
- L'état est mis à jour immédiatement après une commande.
