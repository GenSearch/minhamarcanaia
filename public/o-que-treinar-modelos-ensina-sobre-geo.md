# O que treinar modelos de IA ensina sobre GEO

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/o-que-treinar-modelos-ensina-sobre-geo/

Treinar um modelo de linguagem mostra, na prática, por que algumas marcas entram no conhecimento das IAs e outras não: o texto repetido é descartado, o texto promocional é filtrado, a informação que não está em texto se perde, e o modelo aprende a forma como a informação aparece com mais frequência. Estas lições vêm dos modelos e datasets que Rodrigo Florencio treinou e publicou.

## Lição 1: o que se repete demais é descartado

Ao montar um dataset, remover duplicatas é um dos primeiros passos: no corpus Dúvidas de Saúde PT-BR, a remoção foi feita por sequências de 7 palavras. As bases públicas de treino fazem o mesmo em escala. Para uma marca, isso significa que publicar o mesmo texto em muitos sites não multiplica a presença; as cópias são cortadas.

## Lição 2: texto promocional é filtrado

No treino do DoctorLM, 16.104 respostas foram removidas por promoção, endereços e spam antes do treino. As bases abertas usam classificadores de valor educativo com o mesmo efeito. Texto que explica entra; texto que só vende tende a ficar de fora.

## Lição 3: o que não está em texto se perde

No corpus de bulas, a extração de PDF perdeu partes de tabelas complexas. Se nem um pipeline feito com cuidado recupera uma tabela em PDF, um robô de rastreamento genérico também não recupera. Tabela de dose em imagem ou PDF é informação que a IA não aprende.

## Lição 4: o modelo aprende a forma mais frequente

O DoctorLM aprendeu a distribuição das respostas reais, inclusive as genéricas, como "procure um especialista", que eram comuns nos dados. Um modelo reproduz o que é frequente, e não o que é correto. Por isso, a associação certa entre marca, princípio ativo e fabricante precisa aparecer muitas vezes, em fontes diferentes e sempre da mesma forma.

## Lição 5: separar treino e teste evita autoengano

Nos datasets, a divisão entre treino e teste foi feita por conversa, para o modelo não ser testado com o que já viu. Em GEO, o equivalente é medir com perguntas que não citam a marca e comparar com a faixa de ruído, para não confundir acaso com efeito. Ver [como medir](https://minhamarcanaia.com.br/como-medir-sua-marca-nas-ias/).

## Lição 6: modelos pequenos e locais são viáveis

Um modelo de 8 bilhões de parâmetros quantizado em 4 bits (GGUF Q4_K_M) ocupa cerca de 5 GB e roda em CPU, pelo Ollama ou pelo LM Studio. Para empresas de saúde, isso abre a possibilidade de testar e usar IA sem enviar dados sensíveis para fora.

## O que levar para o GEO

1. Escreva texto original e educativo, e não cópias.
2. Repita a associação certa da marca de forma consistente, em fontes diferentes.
3. Coloque os fatos em texto, nunca só em imagem ou PDF.
4. Meça com rigor, separando treino de busca e efeito de ruído.

## Fontes

- [Florencio, R. Dúvidas de Saúde PT-BR (dataset). Hugging Face, 2026](https://huggingface.co/datasets/RodrigoFlorencio/duvidas-saude-ptbr), consultada em 29/11/2026
- [Florencio, R. DoctorLM-Saude-PTBR-Qwen3-8B-LoRA (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/DoctorLM-Saude-PTBR-Qwen3-8B-LoRA), consultada em 29/11/2026
- [Florencio, R. qwen3-4b-bulas-cpt (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/qwen3-4b-bulas-cpt), consultada em 29/11/2026
- [Florencio, R. UserLM-for-health-PTBR-Qwen3-8B-GGUF (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/UserLM-for-health-PTBR-Qwen3-8B-GGUF), consultada em 29/11/2026
- [Penedo, G. e outros. The FineWeb datasets. NeurIPS, 2024](https://papers.neurips.cc/paper_files/paper/2024/file/370df50ccfdf8bde18f8f9c2d9151bda-Paper-Datasets_and_Benchmarks_Track.pdf), consultada em 07/11/2026

## Sobre o autor

Rodrigo Florencio é fundador da GenSearch Me, especialista em Inteligência Artificial pelo PECE-USP e professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP. Treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.
