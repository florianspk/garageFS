# Lancer
docker compose up -d

# Initialiser le cluster (première fois uniquement)
NODE_ID=$(docker exec garage ./garage node id | head -n1 | cut -d'@' -f1)
docker exec -it garage ./garage layout assign -z dc1 -c 1T $NODE_ID
docker exec -it garage ./garage layout show
docker exec -it garage ./garage layout apply --version 1
