# Criação de contêineres

Como criar um contêiner com nome, rede, volume, início automático junto com o
sistema e exclusão automática ao parar.

> Os exemplos usam as [abreviações](README.md#abreviações) do meu terminal:
> `dc` = `docker container`, `dn` = `docker network`, `dv` = `docker volume`,
> `dco` = `docker compose`. Sem elas, troque `dc run` por `docker run`.

## Sumário

- [Estrutura do comando](#estrutura-do-comando)
- [Nomear o contêiner](#nomear-o-contêiner)
- [Redes](#redes)
- [Volumes](#volumes)
- [Iniciar junto com o sistema](#iniciar-junto-com-o-sistema)
- [Excluir o contêiner ao parar](#excluir-o-contêiner-ao-parar)
- [Exemplo completo](#exemplo-completo)
- [Conferir o resultado](#conferir-o-resultado)
- [Conselhos](#conselhos)
- [O mesmo exemplo com Docker Compose](#o-mesmo-exemplo-com-docker-compose)

## Estrutura do comando

```bash
dc run [opções] imagem[:tag] [comando]
```

- `dc run` **cria e inicia** o contêiner. `dc create` só cria; depois use `dc start <nome>`.
- As opções vêm **antes** da imagem. O que vem depois dela é o comando executado dentro do contêiner.

Opções que aparecem nos exemplos:

| Opção | O que faz |
| --- | --- |
| `-d` | Roda em segundo plano, sem prender o terminal. |
| `-it` | Abre um terminal interativo dentro do contêiner. |
| `-p 8080:80` | Publica a porta: `porta do computador:porta do contêiner`. |
| `-e CHAVE=valor` | Define uma variável de ambiente. |

## Nomear o contêiner

```bash
dc run -d --name web nginx:1.27
```

`--name web` dá o nome `web` ao contêiner. Sem ele, o Docker sorteia um nome
(ex.: `quirky_turing`). Use o nome em todos os outros comandos: `dc logs web`,
`dc stop web`, `dc exec -it web bash`.

- O nome é único. Para reaproveitar, remova o antigo: `dc rm -f web`.
- Para renomear: `dc rename web site`.

## Redes

### Criar uma rede

```bash
dn create minha-rede
```

Cria uma rede `bridge`. Contêineres na mesma rede se encontram **pelo nome**
(ex.: a API acessa o banco em `banco:5432`).

### Criar o contêiner já em uma rede existente

```bash
dc run -d --name web --network minha-rede nginx:1.27
```

`--network minha-rede` conecta o contêiner à rede assim que ele é criado.

### Criar a rede junto com o contêiner

O `dc run` **não cria redes**. Se a rede não existir, ele falha com
`network minha-rede not found`. Crie antes, de forma segura para repetir:

```bash
dn inspect minha-rede &>/dev/null || dn create minha-rede
dc run -d --name web --network minha-rede nginx:1.27
```

A primeira linha só cria a rede se ela ainda não existir. Quem cria rede
automaticamente é o [Docker Compose](#o-mesmo-exemplo-com-docker-compose).

### Conectar ou desconectar um contêiner que já existe

```bash
dn connect minha-rede web
dn disconnect minha-rede web
```

Um contêiner pode estar em várias redes ao mesmo tempo.

## Volumes

### Criar um volume

```bash
dv create site
```

Cria um volume nomeado: os dados ficam guardados pelo Docker e sobrevivem à
remoção do contêiner.

### Criar o contêiner usando um volume existente

```bash
dc run -d --name web -v site:/usr/share/nginx/html nginx:1.27
```

`-v <volume>:<caminho no contêiner>` monta o volume `site` na pasta
`/usr/share/nginx/html`. A forma mais explícita, com o mesmo resultado:

```bash
dc run -d --name web --mount type=volume,source=site,target=/usr/share/nginx/html nginx:1.27
```

### Criar o volume junto com o contêiner

Diferente da rede, o volume **é criado automaticamente**: se o nome usado no
`-v` (ou no `--mount type=volume`) não existir, o Docker cria na hora.

```bash
dc run -d --name web -v site-novo:/usr/share/nginx/html nginx:1.27
```

Cuidado: um nome digitado errado também cria um volume novo e vazio, sem aviso.
Confira com `dv ls`.

### Montar uma pasta do computador (bind mount)

```bash
dc run -d --name web -v "$(pwd)/site":/usr/share/nginx/html:ro nginx:1.27
```

Se o lado esquerdo for um **caminho** (começa com `/`), é uma pasta do
computador; se for um **nome**, é um volume. O `:ro` deixa a montagem somente
leitura.

- Com `-v`, uma pasta que não existe é criada (pertencendo ao root).
- Com `--mount type=bind`, a pasta precisa existir, senão dá erro.

## Iniciar junto com o sistema

```bash
dc run -d --name web --restart unless-stopped nginx:1.27
```

`--restart` define quando o Docker religa o contêiner, inclusive ao ligar o
computador:

| Política | Comportamento |
| --- | --- |
| `no` | Padrão. Nunca religa sozinho. |
| `on-failure[:N]` | Religa só se o contêiner sair com erro (código diferente de 0), até `N` vezes. |
| `always` | Sempre religa. Se você parou com `dc stop`, ele volta quando o Docker reiniciar (ex.: no boot). |
| `unless-stopped` | Igual ao `always`, mas se você parou com `dc stop`, continua parado. |

O serviço do Docker também precisa iniciar com o sistema:

```bash
sudo systemctl enable docker.service containerd.service
```

Para mudar a política de um contêiner que já existe, sem recriar:

```bash
dc update --restart unless-stopped web
```

## Excluir o contêiner ao parar

```bash
dc run --rm -it rockylinux:9 bash
```

`--rm` remove o contêiner assim que ele para. Ideal para testes e comandos
pontuais, como:

```bash
dc run --rm rockylinux:9 cat /etc/os-release
```

- Volumes anônimos são apagados junto; volumes nomeados (`-v nome:/caminho`) são mantidos.
- Não combina com `--restart`: o Docker recusa com
  `conflicting options: cannot specify both --restart and --rm`.

## Exemplo completo

Um banco PostgreSQL com nome, rede, volume e início automático, e um contêiner
temporário que o acessa pelo nome:

```bash
dn create app-net
dv create pg-dados

dc run -d \
  --name banco \
  --network app-net \
  -v pg-dados:/var/lib/postgresql \
  -e POSTGRES_PASSWORD=troque-esta-senha \
  --restart unless-stopped \
  postgres:18

dc run --rm --network app-net postgres:18 pg_isready -h banco
```

O último comando cria um contêiner descartável na mesma rede, testa a conexão
com `banco` e se apaga. Resposta esperada: `banco:5432 - accepting connections`.

## Conferir o resultado

```bash
dc ls -a                                    # contêineres, inclusive os parados
dn ls                                       # redes
dv ls                                       # volumes

dc inspect -f '{{.HostConfig.RestartPolicy.Name}}' banco                          # política de restart
dc inspect -f '{{range $rede, $_ := .NetworkSettings.Networks}}{{$rede}} {{end}}' banco   # redes do contêiner
dc inspect -f '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{println}}{{end}}' banco    # volumes montados
dn inspect -f '{{range .Containers}}{{.Name}} {{end}}' app-net                     # contêineres na rede
```

## Conselhos

- **Sempre use `--name`.** O nome é o endereço do contêiner na rede e facilita `logs`, `exec` e `stop`.
- **Crie uma rede por projeto.** Na rede padrão (`bridge`), os contêineres não se encontram pelo nome.
- **Prefira volumes nomeados.** São fáceis de achar, reaproveitar e fazer backup; os anônimos ganham um nome aleatório.
- **Use `unless-stopped` para serviços.** Ele religa no boot, mas respeita quando você para o contêiner de propósito.
- **Use `--rm` em tudo que é temporário.** Evita acumular contêineres parados; para limpar os antigos: `dc prune`.
- **Fixe a tag da imagem.** Use `postgres:18`, não `postgres` (`latest`). Exemplo real: na versão 18 o
  ponto de montagem dos dados mudou de `/var/lib/postgresql/data` para `/var/lib/postgresql`, e quem usava `latest`
  foi pego de surpresa.
- **Não deixe senhas no histórico.** Use `--env-file .env` (e mantenha o `.env` fora do Git) ou comece o
  comando com um espaço: com `HISTCONTROL=ignoreboth` (padrão do `.bashrc` no Debian), ele não é salvo.
- **O comando ficou grande? Use Docker Compose.** O mesmo contêiner vira um arquivo versionável, e o
  Compose cria a rede e o volume sozinho.

## O mesmo exemplo com Docker Compose

`compose.yaml`:

```yaml
services:
  banco:
    image: postgres:18
    container_name: banco
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: troque-esta-senha
    volumes:
      - pg-dados:/var/lib/postgresql
    networks:
      - app-net

volumes:
  pg-dados:

networks:
  app-net:
```

```bash
dco up -d      # cria rede, volume e contêiner
dco down       # remove contêiner e rede (o volume fica; com -v, apaga também)
```

- O Compose prefixa os nomes com o da pasta (ex.: `meuprojeto_pg-dados`).
- Para usar uma rede ou volume que **já existe**, declare `external: true`:

```yaml
volumes:
  pg-dados:
    external: true
```
