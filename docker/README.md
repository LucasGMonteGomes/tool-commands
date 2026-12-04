# Docker

Referências rápidas de comandos do Docker.

| Guia | Assuntos |
| --- | --- |
| [Criação de contêineres](criacao-de-conteineres.md) | nome, rede, volume, iniciar com o sistema, excluir ao parar |

## Abreviações

Os exemplos usam as funções do meu Bash (`shell/bash/lucas-terminal.bash`, no
repositório de dotfiles):

| Abreviação | Comando completo |
| --- | --- |
| `dc` | `docker container` |
| `dco` | `docker compose` |
| `di` | `docker image` |
| `dn` | `docker network` |
| `dv` | `docker volume` |
| `ds` | `docker system` |

Assim, `dc run ...` é o mesmo que `docker container run ...` (ou só `docker run ...`).

Para usar as mesmas abreviações em outro Bash, adicione ao `~/.bashrc`:

```bash
if command -v docker >/dev/null 2>&1; then
  dc()  { docker container "$@"; }
  dco() { docker compose "$@"; }
  di()  { docker image "$@"; }
  dn()  { docker network "$@"; }
  dv()  { docker volume "$@"; }
  ds()  { docker system "$@"; }
fi
```
