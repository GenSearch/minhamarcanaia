# robots.txt para IAs: quais robôs liberar

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/robots-txt-para-ias/

Para a sua marca aparecer nas IAs, o robots.txt do site precisa liberar os robôs de busca de cada IA e, se a marca quiser estar no conhecimento dos próximos modelos, também os robôs de treino. Os nomes abaixo foram conferidos na documentação oficial de cada empresa em 29/11/2026.

## Robôs documentados por função

| Empresa | Busca | Treino | Pedido do usuário |
|---|---|---|---|
| OpenAI | OAI-SearchBot | GPTBot | ChatGPT-User |
| Anthropic | Claude-SearchBot | ClaudeBot | Claude-User |
| Google | Googlebot | Google-Extended (token) | Não se aplica |
| Perplexity | PerplexityBot | Não usado para modelos de fundação | Perplexity-User |
| Meta | meta-webindexer | meta-externalagent | meta-externalfetcher |
| Mistral | MistralAI-Index | MistralAI-Training | MistralAI-User |
| Common Crawl (base aberta) | Não se aplica | CCBot | Não se aplica |

## Modelo de robots.txt que libera busca e treino

Um robots.txt sem nenhum bloqueio já libera todos os robôs. Listar os robôs pelo nome deixa a intenção explícita e evita que uma regra genérica, colocada depois, os bloqueie sem querer.

```
User-agent: OAI-SearchBot
User-agent: GPTBot
User-agent: Claude-SearchBot
User-agent: ClaudeBot
User-agent: Claude-User
User-agent: Google-Extended
User-agent: PerplexityBot
User-agent: meta-webindexer
User-agent: meta-externalagent
User-agent: MistralAI-Index
User-agent: MistralAI-Training
User-agent: CCBot
Allow: /

User-agent: *
Allow: /

Sitemap: https://www.exemplo.com.br/sitemap.xml
```

## O robots.txt não basta

- Firewalls e CDNs podem bloquear robôs antes de o robots.txt ser lido. Confira a configuração anti-robô do seu provedor.
- Alguns provedores oferecem um robots.txt gerenciado que acrescenta restrições ao treino. Se a marca quer estar no treino, desligue essa opção.
- Robôs de pedido do usuário, como ChatGPT-User e Perplexity-User, podem não seguir o robots.txt, segundo as próprias empresas.
- Qualquer programa pode usar o nome de um robô conhecido. Para conferir, use as listas de IPs publicadas pela OpenAI, Anthropic, Perplexity e Mistral.

## Fontes

- [OpenAI. Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots), consultada em 29/11/2026
- [Anthropic. Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), consultada em 29/11/2026
- [Google Search Central. Google's common crawlers (Google-Extended)](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers), consultada em 29/11/2026
- [Perplexity. Perplexity crawlers](https://docs.perplexity.ai/guides/bots), consultada em 29/11/2026
- [Meta for Developers. Meta web crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers), consultada em 29/11/2026
- [Mistral AI. Robots](https://docs.mistral.ai/robots), consultada em 29/11/2026
- [Common Crawl. How SEOs are using Common Crawl's web graph data](https://commoncrawl.org/blog/how-seos-are-using-common-crawls-web-graph-data-for-ai-ranking-signals), consultada em 07/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
