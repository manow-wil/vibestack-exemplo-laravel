# Exemplo Laravel para o Vibestack

Esqueleto oficial do Laravel, sem alterações. O Vibestack detecta Laravel pelo `composer.json` e cria
sozinho `APP_KEY` e `NIXPACKS_PHP_ROOT_DIR=/app/public`.

O Laravel guarda sessão e cache no banco de dados por padrão. Sem banco, crie estas variáveis antes de publicar:

```
SESSION_DRIVER=file
CACHE_STORE=file
```
