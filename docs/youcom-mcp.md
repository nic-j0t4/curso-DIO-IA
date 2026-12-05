# Conectar a busca do You.com (MCP)

A skill `web-search` usa a busca na web do Hermes. **Se o Hermes já pesquisa na web na sua instalação, você não precisa deste guia.** Ele serve para quando essa busca não está disponível: aí a busca do **You.com** entra por um servidor **MCP** (um jeito padrão de conectar ferramentas ao agente, explicado no [Glossário](glossary.md)), que oferece a ferramenta `you-search` sem que o agente precise rodar nenhum script.

Você conecta uma única vez. Depois, a ferramenta fica disponível em toda conversa.

## Opção recomendada para estudantes: gratuita, sem cadastro

O You.com oferece um endereço MCP gratuito (o *endpoint*) para experimentar, **sem chave e sem cadastro**:

```
https://api.you.com/mcp?profile=free
```

É o suficiente para a maioria das dúvidas de estudo, e é o caminho recomendado para começar. Ele oferece a ferramenta `you-search` (busca na web e notícias, com filtros de idioma, país e data).

## Como conectar no Hermes

O suporte a MCP já vem na instalação do Hermes. Registre o endereço no arquivo `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  you-com:
    url: "https://api.you.com/mcp?profile=free"
```

Abra uma sessão nova do Hermes na pasta do projeto para a ferramenta entrar na conversa. O detalhe dessa configuração está na documentação oficial: https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp

## Como saber que funcionou

Depois de conectar, a ferramenta `you-search` aparece na lista de ferramentas do agente. Peça algo atual, como *"qual a versão estável do Node hoje?"*, e veja se o agente pesquisa e responde citando fontes. Se ele pesquisar e citar as fontes, a skill `web-search` já está pronta para uso.

## Precisa de mais recursos?

Além da opção gratuita, o You.com oferece um plano com chave de API que libera recursos adicionais (como extração de conteúdo completo de página e pesquisa aprofundada) e limites maiores. A autenticação desse plano é feita pelo próprio You.com. Consulte a documentação oficial para o passo a passo atualizado:

- Plataforma e chaves: https://you.com/platform/api-keys
- Documentação da API/MCP: https://you.com/docs

