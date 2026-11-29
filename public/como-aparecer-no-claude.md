# Como aparecer no Claude

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/como-aparecer-no-claude/

Para a sua marca aparecer no Claude, assistente da Anthropic, o site precisa estar liberado para três robôs: o ClaudeBot, que coleta páginas para o treino; o Claude-SearchBot, que analisa páginas para as respostas com busca; e o Claude-User, que visita uma página quando um usuário pede. A Anthropic diz que bloquear o Claude-SearchBot pode reduzir a visibilidade do site nas respostas com busca.

## Como o Claude encontra informação sobre a sua marca

O Claude responde com o que aprendeu no treino e, quando a busca na web está ligada, com o que encontra na hora. O ClaudeBot alimenta o treino; o Claude-SearchBot e o Claude-User alimentam a busca. A diferença entre as duas medições está em [treino e busca](https://minhamarcanaia.com.br/treino-e-busca/).

A Anthropic diz que os seus robôs respeitam as diretivas do robots.txt e que aceita a extensão Crawl-delay, que pede ao robô um intervalo entre uma visita e outra. Ela publica a lista de endereços IP dos seus robôs e avisa que bloquear por IP pode não funcionar de forma confiável como forma de sair.

## Quais robôs o Claude usa

| Robô | Para que serve, segundo a Anthropic | O que fazer |
|---|---|---|
| ClaudeBot | Robô de treino | Liberar se a marca quer estar no conhecimento dos próximos modelos |
| Claude-SearchBot | Analisa páginas para melhorar as respostas com busca | Liberar. Bloquear pode reduzir a visibilidade na busca |
| Claude-User | Visita páginas por pedido de um usuário | Liberar. Bloquear pode reduzir a visibilidade na busca pedida pelo usuário |

A Anthropic também descreve um sinal de preferência contra o uso em treino, baseado num rascunho do IETF. Regras do robots.txt que citam o ClaudeBot pelo nome têm prioridade sobre esse sinal geral.

## Passo a passo para a sua marca aparecer no Claude

1. Libere ClaudeBot, Claude-SearchBot e Claude-User no robots.txt. Se o servidor for pequeno, use Crawl-delay em vez de bloquear. Modelo em [robots.txt para IAs](https://minhamarcanaia.com.br/robots-txt-para-ias/).
2. Confira o firewall e a CDN: uma regra genérica contra robôs pode barrar o Claude-SearchBot mesmo com o robots.txt liberado.
3. Escreva cada página como uma resposta completa a uma pergunta, com o título nas palavras de quem pergunta.
4. Use o mesmo nome para a mesma coisa em todo o site: marca, princípio ativo ou modelo do produto, e empresa. Variações confundem a ligação entre as páginas.
5. Coloque a fonte dentro da frase, como "segundo a bula registrada na Anvisa", para o trecho continuar verdadeiro quando for citado sozinho.
6. Atualize a data visível quando o conteúdo mudar de verdade. Data trocada sem mudança no texto não ajuda.
7. Meça antes e depois, separando as respostas com e sem busca: [como medir a sua marca nas IAs](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Como saber se a sua marca aparece no Claude

Faça as perguntas do seu cliente ao Claude com a busca ligada e desligada, sem citar a marca, e repita cada pergunta. No registro de acesso do servidor, procure ClaudeBot, Claude-SearchBot e Claude-User e veja quais páginas cada um leu. Confira os endereços IP pela lista publicada pela Anthropic, porque qualquer robô pode usar o nome de outro.

## Erros que tiram a sua marca do Claude

- Bloquear todos os robôs da Anthropic para evitar o treino. Isso também tira o site da busca; para recusar só o treino, bloqueie só o ClaudeBot.
- Bloquear por IP no lugar do robots.txt, o que a própria Anthropic diz que pode não funcionar de forma estável.
- Páginas longas sem subtítulos, em que a resposta à pergunta fica no meio de um bloco de texto.

## Medicamentos isentos de prescrição no Claude

Em perguntas de saúde, as respostas das IAs costumam citar princípios ativos e sugerir procurar um profissional. Para um medicamento isento de prescrição, ajuda ter uma página clara com marca, princípio ativo, indicação conforme a bula e registro. Ver [medicamentos isentos de prescrição nas IAs](https://minhamarcanaia.com.br/medicamentos-isentos-de-prescricao-nas-ias/).

## Perguntas frequentes sobre o Claude

### Posso recusar o treino e continuar na busca do Claude?

Sim. Bloqueie só o ClaudeBot no robots.txt e deixe o Claude-SearchBot e o Claude-User liberados.

### O Claude respeita o robots.txt?

A Anthropic diz que os seus robôs respeitam as diretivas do robots.txt e aceitam Crawl-delay.

## Fontes

- [Anthropic. Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), consultada em 29/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
