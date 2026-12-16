# Contêiner com PostgreSQL

## Image Pull:

```bash
dc pull postgres: [tag] [version]
```

## Contêiner Run:

```bash
dc run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres
```

## Acessar Contêiner:
```bash
dc exec -it <NOME_OU_ID_DO_CONTAINER> psql -U <USUARIO> -d <NOME_DO_BANCO>
```

## Comandos SQL dentro do Contêiner:
- \d [nome da tabela] : Visaualizar estrutura da tabela;
- SELECT * FROM [nome da tabela]; : Visualizar tabela; 