# Como aparecer no ChatGPT

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/como-aparecer-no-chatgpt/

Para a sua marca aparecer no ChatGPT, ela precisa estar em dois lugares: no que o modelo aprendeu no treino e no que a busca do ChatGPT encontra na hora da pergunta. Na busca, o ChatGPT usa o robô OAI-SearchBot, e a OpenAI diz que sites que bloqueiam esse robô não aparecem nas respostas com busca do ChatGPT. No treino, o robô da OpenAI é o GPTBot.

## Como o ChatGPT encontra informação sobre a sua marca

O ChatGPT responde de duas formas. Na primeira, usa só o que o modelo aprendeu no treino; o que entra no treino só aparece quando a OpenAI lança um modelo novo, o que leva meses. Na segunda, o ChatGPT busca na web e cita as páginas que encontrou. As duas formas são explicadas em [treino e busca](https://minhamarcanaia.com.br/treino-e-busca/).

As duas formas se alimentam. Num estudo de 2026 com mais de 150 mil respostas, quando a marca já estava no conhecimento do modelo, o ChatGPT escreveu o nome dela na própria consulta de busca em 67% das vezes, contra 11% quando não estava (Chen e Koudas, 2026).

Na busca, a posição conta muito: no mesmo estudo, o ChatGPT citou 43,8% das páginas que apareciam em 1º lugar na busca que ele mesmo fez, e 3,5% das que estavam entre o 11º e o 20º lugar.

## Quais robôs o ChatGPT usa

| Robô | Para que serve, segundo a OpenAI | O que fazer |
|---|---|---|
| OAI-SearchBot | Busca do ChatGPT | Liberar. Sem ele, o site não aparece nas respostas com busca |
| GPTBot | Treino dos modelos | Liberar se a marca quer estar no conhecimento dos próximos modelos |
| ChatGPT-User | Visita uma página quando um usuário pede; as regras do robots.txt podem não se aplicar | Não bloquear no firewall |
| OAI-AdsBot | Confere páginas de anúncios enviadas ao ChatGPT; não é usado em treino | Só importa para quem anuncia |

A OpenAI publica a lista de endereços IP de cada robô e diz que uma mudança no robots.txt pode levar cerca de 24 horas para valer na busca.

## Passo a passo para a sua marca aparecer no ChatGPT

1. Libere o OAI-SearchBot e o GPTBot no robots.txt e confira se o firewall ou a CDN do site não bloqueiam esses robôs. Modelo de arquivo em [robots.txt para IAs](https://minhamarcanaia.com.br/robots-txt-para-ias/).
2. Garanta que o texto da página esteja no HTML que o servidor entrega, e não só depois que um script roda no navegador. Teste: desligue o JavaScript e veja se o texto continua lá.
3. Faça uma página para cada pergunta importante. O título usa as palavras de quem pergunta, e o primeiro parágrafo já responde.
4. Escreva frases que se sustentam sozinhas, com o nome completo da marca, o que ela é e de quem é. A busca do ChatGPT recorta trechos, e um trecho sem sujeito não ajuda a marca.
5. Dê fatos específicos e com fonte: número de registro, data, composição, endereço oficial. Num experimento da Ahrefs, as IAs repetiram o detalhe falso quando a fonte oficial era vaga.
6. Mantenha um sitemap.xml atualizado e links internos entre as páginas do mesmo tema.
7. Busque menções em sites de terceiros com boa reputação no seu setor, como imprensa e associações. As IAs com busca citam mais fontes independentes do que a página da própria marca.
8. Meça antes e depois, com perguntas que não citam a marca. O método está em [como medir a sua marca nas IAs](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Como saber se a sua marca aparece no ChatGPT

Pergunte ao ChatGPT o que o seu cliente perguntaria, sem citar a marca, e repita a mesma pergunta várias vezes: as respostas mudam de uma vez para outra. Separe as respostas com busca das respostas sem busca, porque medem coisas diferentes. No registro de acesso do servidor, conte as visitas do OAI-SearchBot e do ChatGPT-User por página: elas mostram o que o ChatGPT está lendo.

## Erros que tiram a sua marca do ChatGPT

- Bloquear o OAI-SearchBot sem querer, por uma regra genérica contra robôs no robots.txt ou na CDN.
- Deixar a informação mais importante só em PDF escaneado, em imagem sem texto ou em página que exige login.
- Escrever de forma vaga, sem o fato que a pessoa procura. Se o site oficial não diz, a IA completa com o que encontrar em outro lugar.
- Publicar páginas em massa sem revisão. Isso é tratado como abuso por buscadores; ver [o que não fazer em GEO](https://minhamarcanaia.com.br/o-que-nao-fazer-em-geo/).

## Medicamentos isentos de prescrição no ChatGPT

Quando alguém pergunta ao ChatGPT qual remédio tomar para um sintoma comum, a resposta costuma listar princípios ativos e marcas. Para um medicamento isento de prescrição, aparecer ali depende das mesmas regras desta página, com o cuidado extra das normas de comunicação de medicamentos. Ver [medicamentos isentos de prescrição nas IAs](https://minhamarcanaia.com.br/medicamentos-isentos-de-prescricao-nas-ias/).

## Perguntas frequentes sobre o ChatGPT

### Bloquear o GPTBot tira a minha marca do ChatGPT?

Não das respostas com busca. O GPTBot é o robô de treino; a busca do ChatGPT usa o OAI-SearchBot. Bloquear o GPTBot indica que o conteúdo do site não deve ser usado no treino dos modelos da OpenAI.

### Quanto tempo leva para a minha marca aparecer no ChatGPT?

Na busca, a OpenAI diz que uma mudança no robots.txt leva cerca de 24 horas, e a página ainda precisa ser encontrada e escolhida. No treino, só quando um modelo novo for lançado, em geral meses depois.

### Dá para pagar para aparecer na resposta do ChatGPT?

A OpenAI tem um robô próprio para conferir páginas de anúncios enviadas ao ChatGPT, o que indica um espaço de anúncio separado. A resposta orgânica depende da busca e do treino descritos nesta página.

## Fontes

- [OpenAI. Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots), consultada em 29/11/2026
- [Chen, M. e Koudas, N. What drives AI citations? Content, retrieval and model knowledge in GEO. arXiv, 2026](https://arxiv.org/html/2610.15033v1), consultada em 07/11/2026
- [Ahrefs. Experimento com uma marca inventada e oito IAs (10/12/2025)](https://ahrefs.com/blog/ai-vs-made-up-brand-experiment/), consultada em 22/11/2026
- [Google Search Central. Core update e novas políticas de spam (março de 2024)](https://developers.google.com/search/blog/2024/03/core-update-spam-policies), consultada em 07/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
