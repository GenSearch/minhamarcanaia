# Como aparecer na Meta AI

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/como-aparecer-na-meta-ai/

Para a sua marca aparecer na Meta AI, o assistente da Meta presente no WhatsApp, no Instagram e no Facebook, o site precisa estar liberado para o meta-webindexer, o robô que, segundo a Meta, melhora os resultados de busca da Meta AI e permite citar e linkar o conteúdo nas respostas. O treino dos modelos usa outro robô, o meta-externalagent.

## Como a Meta AI encontra informação sobre a sua marca

A Meta separa os seus robôs por função: um para a busca da Meta AI, um para treino e produtos, um para visitas pedidas por usuários e um para as prévias de link. No Brasil, onde o WhatsApp é tão usado, a Meta AI é uma porta de entrada importante.

## Quais robôs a Meta AI usa

| Robô | Para que serve, segundo a Meta | O que fazer |
|---|---|---|
| meta-webindexer | Melhora a busca da Meta AI e permite citar e linkar o conteúdo | Liberar |
| meta-externalagent | Treino de modelos de fundação e melhoria de produtos | Liberar se a marca quer estar no treino |
| meta-externalfetcher | Busca links a pedido do usuário; pode ignorar o robots.txt | Não bloquear no firewall |
| facebookexternalhit | Monta a prévia (título, descrição, imagem) quando o link é compartilhado | Liberar e cuidar das tags de compartilhamento |

A Meta diz que os robôs podem guardar o robots.txt em memória por até 24 horas e não publica a lista de endereços IP.

## Passo a passo para a sua marca aparecer na Meta AI

1. Libere meta-webindexer e meta-externalagent no robots.txt. Modelo em [robots.txt para IAs](https://minhamarcanaia.com.br/robots-txt-para-ias/).
2. Cuide do título e da descrição de compartilhamento (as tags Open Graph): é o que aparece quando o link circula no WhatsApp.
3. Escreva respostas curtas e claras no topo da página. Conversas no celular pedem resposta direta.
4. Mantenha os perfis da marca no Instagram e no Facebook com as mesmas informações do site: nome, o que é, quem fabrica, site oficial.
5. Meça com perguntas na Meta AI, sem citar a marca, repetidas: [como medir a sua marca nas IAs](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Como saber se a sua marca aparece na Meta AI

Faça as perguntas do seu cliente na Meta AI, no WhatsApp ou no app da Meta AI, e anote se a marca aparece e se há link. No registro de acesso do servidor, procure meta-webindexer e meta-externalfetcher.

## Erros que tiram a sua marca da Meta AI

- Bloquear todos os robôs da Meta para evitar o treino. Para recusar só o treino, bloqueie só o meta-externalagent.
- Informações diferentes no site e nas redes sociais da marca.

## Medicamentos isentos de prescrição na Meta AI

Dúvidas sobre sintomas comuns chegam ao WhatsApp. Para uma marca de medicamento isento de prescrição, a página com a indicação conforme a bula e o alerta de procurar um profissional é a base. Ver [medicamentos isentos de prescrição nas IAs](https://minhamarcanaia.com.br/medicamentos-isentos-de-prescricao-nas-ias/).

## Perguntas frequentes sobre a Meta AI

### Qual robô da Meta é o de treino?

Segundo a Meta, o meta-externalagent. A busca da Meta AI usa o meta-webindexer.

### A Meta publica os IPs dos robôs?

Não. A página da Meta recomenda permitir por IP como forma mais segura, mas não lista os endereços.

## Fontes

- [Meta for Developers. Meta web crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers), consultada em 29/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
