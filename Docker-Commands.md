**How to find a container's persistent data**<br>
docker inspect --format '{{ json .Mounts }}' vaultwarden | python3 -m json.tool