# Tool Commands

Referência rápida dos comandos das ferramentas que uso no dia a dia. Cada guia
é direto ao ponto: o comando, um exemplo e o que ele faz.

## Conteúdo

| Ferramenta | Guias |
| --- | --- |
| [Docker](docker/README.md) | [Criação de contêineres](docker/criacao-de-conteineres.md): nome, rede, volume, iniciar com o sistema, excluir ao parar |

## Estrutura

```text
tool-commands/
├── docker/
│   ├── README.md                    # índice da ferramenta e abreviações
│   └── criacao-de-conteineres.md    # um arquivo por assunto
├── LICENSE
└── README.md
```

## Como adicionar um guia

1. Use (ou crie) a pasta da ferramenta: `docker/`, `git/`, `kubectl/`...
2. Crie um arquivo por assunto, com nome em português, minúsculo e com hífens
   (ex.: `criacao-de-conteineres.md`).
3. Liste o guia no `README.md` da pasta e na tabela acima.
4. Se os exemplos usarem abreviações do terminal, documente-as no `README.md` da pasta.

## Licença

[MIT](LICENSE)
