# lancer le projet
## générer la clef jwt
cd server
./initialise.sh
## sur composant de production
make start
make log
make stop
## sur composant en cours de dev dans le noyaux semapps
### prerequis
avoir cloné semapps à coté (même rep racine)
### commandes
make start-dev
make log
make stop-dev

# probleme courant
## verrouille de repertoire
le répertoire ./data se verrouille/corompus (probleme de droit) en passant du mode dev au mode normal => rm -rf ./data
idem pour les répertoires nodes_module du client =>rm -rf ./cient/nodes_module
## 2 volumes pour 2 front vers le même code source
deux fronts en parallele : parfois des conflits de npm install qui travaille sur le meme répertoire => relancer