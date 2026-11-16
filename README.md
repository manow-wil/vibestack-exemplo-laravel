# Exemplo Laravel para o Vibestack

Esqueleto oficial do Laravel, sem alterações. O Vibestack detecta Laravel pelo `composer.json` e cria
sozinho `APP_KEY` e `NIXPACKS_PHP_ROOT_DIR=/app/public`.

O Laravel guarda sessão e cache no banco de dados por padrão. Sem banco, crie estas variáveis antes de publicar:

```
SESSION_DRIVER=file
CACHE_STORE=file
```

## Versão do PHP
Este exemplo pede PHP 8.4 no `composer.json`. Motivo: o build instala as dependências com
`composer install --ignore-platform-reqs` e, sem `composer.lock`, o Composer escolhe pacotes recentes
(como `symfony/http-foundation` 8.1) que exigem PHP 8.4. Num projeto real, envie o `composer.lock`.
