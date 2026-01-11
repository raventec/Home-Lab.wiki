How to find a container's persistent data
docker inspect --format '{{ json .Mounts }}' vaultwarden | python3 -m json.tool