# Como aparecer no Gemini

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/como-aparecer-no-gemini/

Para a sua marca aparecer no Gemini, o site precisa estar no índice da Busca do Google, porque é desse índice que o Gemini tira o conteúdo que usa para fundamentar as respostas na hora da pergunta. O token Google-Extended, no robots.txt, controla se o conteúdo pode ser usado para treinar os modelos Gemini e para essa fundamentação nos apps Gemini; segundo o Google, ele não afeta a presença do site na Busca.

## Como o Gemini encontra informação sobre a sua marca

O Gemini tem duas fontes: o que os modelos aprenderam no treino e o conteúdo do índice da Busca do Google entregue ao modelo na hora da pergunta, o que o Google chama de grounding (fundamentação). As duas passam pelo mesmo controle, o Google-Extended.

O Gemini dos apps e as AI Overviews da Busca são produtos diferentes. As AI Overviews e o Modo IA têm página própria: [como aparecer nas AI Overviews e no Modo IA](https://minhamarcanaia.com.br/como-aparecer-no-ai-overview-do-google/).

## Quais robôs e controles o Gemini usa

| Robô ou token | Para que serve, segundo o Google | O que fazer |
|---|---|---|
| Googlebot | Rastreia a web para o índice da Busca | Liberar. Sem índice, não há o que fundamentar |
| Google-Extended | Token do robots.txt: treino dos modelos Gemini e fundamentação nos apps Gemini e na API Vertex AI | Não bloquear, se a marca quer estar no Gemini |
| Google-CloudVertexBot | Rastreios pedidos pelo dono do site para agentes da Vertex AI; não afeta a Busca | Só para quem usa a Vertex AI |

O Google diz que o Google-Extended não interfere na inclusão do site na Busca e não é sinal de ranking. O Google também anunciou que pretende aceitar no início de 2027 um sinal padronizado de preferência sobre treino de IA (AIPREF).

## Passo a passo para a sua marca aparecer no Gemini

1. Cadastre o site no Google Search Console, envie o sitemap.xml e confira se as páginas importantes estão indexadas.
2. Não bloqueie o Google-Extended. Bloquear tira o conteúdo do treino e da fundamentação nos apps Gemini. Modelo de arquivo em [robots.txt para IAs](https://minhamarcanaia.com.br/robots-txt-para-ias/).
3. Escreva páginas que respondem a uma pergunta por vez, com o título nas palavras de quem busca. É o que a Busca e o Gemini recortam.
4. Use nomes completos e estáveis: marca, o que ela é e quem fabrica, na mesma forma em todas as páginas.
5. Publique fatos em texto, e não só em imagem ou PDF: tabelas em HTML, datas e números com fonte.
6. Ganhe menções em sites de terceiros reconhecidos no seu setor. A fundamentação vem do índice da Busca, em que a reputação do site pesa.
7. Meça no app Gemini com perguntas sem a marca e repita: [como medir a sua marca nas IAs](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Como saber se a sua marca aparece no Gemini

Faça no app Gemini as perguntas do seu cliente, sem citar a marca, várias vezes. Quando a resposta mostrar fontes, anote quais páginas foram usadas. No Search Console, veja se as páginas que deveriam fundamentar a resposta estão indexadas e com trecho exibido.

## Erros que tiram a sua marca do Gemini

- Bloquear o Google-Extended achando que isso só afeta o treino. Segundo o Google, ele também controla a fundamentação nos apps Gemini.
- Deixar páginas importantes com noindex ou fora do sitemap.
- Conteúdo montado só por JavaScript ou atrás de login.

## Medicamentos isentos de prescrição no Gemini

Como o Gemini se apoia no índice da Busca, uma marca de medicamento isento de prescrição com páginas claras, bula em texto e fontes oficiais tem mais chance de ser usada como fundamento. Ver [medicamentos isentos de prescrição nas IAs](https://minhamarcanaia.com.br/medicamentos-isentos-de-prescricao-nas-ias/).

## Perguntas frequentes sobre o Gemini

### Bloquear o Google-Extended tira a minha marca da Busca do Google?

Não. O Google diz que o Google-Extended não afeta a inclusão do site na Busca. Ele controla o treino dos modelos Gemini e a fundamentação nos apps Gemini e na Vertex AI.

### Preciso de dados estruturados especiais para o Gemini?

O Google diz que não há marcação especial exigida para as funções de IA da Busca. Os dados estruturados continuam úteis para o Google entender a página.

## Fontes

- [Google Search Central. Google's common crawlers (Google-Extended)](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers), consultada em 29/11/2026
- [Google Search Central. AI features and your website](https://developers.google.com/search/docs/appearance/ai-features), consultada em 29/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
