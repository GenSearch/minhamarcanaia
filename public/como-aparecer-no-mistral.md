# Como aparecer no Mistral

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/como-aparecer-no-mistral/

Para a sua marca aparecer no assistente da Mistral AI, o site precisa estar liberado para o MistralAI-Index, o robô que rastreia a web para a busca da Mistral. Segundo a Mistral, o conteúdo coletado por esse robô não é usado em treino de IA generativa. O treino tem robô próprio, o MistralAI-Training.

## Como o Mistral encontra informação sobre a sua marca

A Mistral AI, empresa francesa, separa os seus robôs em três funções: índice de busca, visitas pedidas por usuários e treino. A separação deixa o dono do site escolher: estar na busca sem entrar no treino, ou estar nos dois.

## Quais robôs o Mistral usa

| Robô | Para que serve, segundo a Mistral | O que fazer |
|---|---|---|
| MistralAI-Index | Índice da busca da Mistral; não é usado em treino | Liberar |
| MistralAI-User | Visita uma página quando o usuário pede e inclui o link da fonte | Liberar |
| MistralAI-Training | Monta conjuntos de dados para treinar modelos | Liberar se a marca quer estar no treino |

A Mistral publica a lista de IPs do MistralAI-Index e do MistralAI-User.

## Passo a passo para a sua marca aparecer no Mistral

1. Libere os três robôs no robots.txt, ou só os dois de busca se não quiser entrar no treino. Modelo em [robots.txt para IAs](https://minhamarcanaia.com.br/robots-txt-para-ias/).
2. Confira o firewall pela lista de IPs publicada.
3. Escreva uma pergunta por página, com a resposta no topo e fatos com fonte.
4. Meça com perguntas sem a marca, repetidas: [como medir a sua marca nas IAs](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Como saber se a sua marca aparece no Mistral

Faça as perguntas do seu cliente no assistente da Mistral e anote a marca e as fontes citadas. No registro de acesso, procure MistralAI-Index e MistralAI-User.

## Erros que tiram a sua marca do Mistral

- Bloquear o MistralAI-Index junto com o robô de treino. Para recusar só o treino, bloqueie só o MistralAI-Training.
- Firewall que barra os IPs publicados pela Mistral.
- Página que responde à pergunta só no fim, depois de introduções longas.

## Medicamentos isentos de prescrição no Mistral

A Mistral é usada sobretudo por empresas e desenvolvedores, e os seus modelos também rodam dentro de outros produtos. Uma página clara sobre a marca de medicamento isento de prescrição, com a indicação conforme a bula e o registro, serve a todos esses usos. Ver [medicamentos isentos de prescrição nas IAs](https://minhamarcanaia.com.br/medicamentos-isentos-de-prescricao-nas-ias/).

## Perguntas frequentes sobre o Mistral

### Posso ficar na busca do Mistral sem entrar no treino?

Sim. Libere o MistralAI-Index e o MistralAI-User e bloqueie só o MistralAI-Training.

### A Mistral publica os IPs dos robôs?

Sim, para o MistralAI-Index e o MistralAI-User. Na consulta de 29/11/2026, não havia lista para o MistralAI-Training.

## Fontes

- [Mistral AI. Robots](https://docs.mistral.ai/robots), consultada em 29/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
