# Rodrigo Florencio

Por Rodrigo Florencio, GenSearch Me. Atualizado em 29/11/2026. Versão HTML: https://minhamarcanaia.com.br/rodrigo-florencio/

Rodrigo Florencio é fundador da GenSearch Me e especialista em IA e GEO (Generative Engine Optimization), com mais de 10 anos de experiência em marketing digital e SEO e mais de 7 anos em publicidade para a indústria farmacêutica. É especialista em Inteligência Artificial pelo PECE-USP, professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP e treina e publica modelos e datasets de IA em português para a saúde no Hugging Face.

## Trabalho atual

Na GenSearch Me, Rodrigo Florencio coordena o monitoramento semanal do que os modelos de IA respondem sobre marcas de saúde, separando o que vem do treino do que vem da busca, e os projetos de conteúdo para corrigir e posicionar essas marcas dentro das regras de comunicação do setor. Ver [GenSearch Me](https://minhamarcanaia.com.br/gensearch-me/).

## Formação e docência

- Especialista em Inteligência Artificial pelo PECE-USP.
- Professor convidado no MBA de Inteligência Artificial Aplicada a Negócios da FAAP.

## Treinamento de modelos de IA

Rodrigo Florencio treina modelos de linguagem de código aberto para tarefas de saúde em português, com as técnicas mais usadas hoje para adaptar modelos com poucos recursos:

- **Pré-treino continuado (continued pretraining):** adaptação do Qwen3-4B-Base ao texto de bulas de medicamentos brasileiras, no formato da Anvisa.
- **Ajuste fino supervisionado (SFT) com LoRA:** adaptadores de baixo custo sobre os modelos Qwen3-4B-Base e Qwen3-8B-Base, treinados com a biblioteca TRL.
- **QLoRA em 4 bits (NF4):** treino com o modelo-base quantizado, para caber numa única GPU de 24 GB.
- **Avaliação:** perda e acurácia de token em dados separados, métricas por classe e revisão humana das saídas.

## Construção de datasets

Os modelos partem de datasets montados por ele, com cuidados de qualidade e privacidade:

- **Dúvidas de Saúde PT-BR:** 33.957 dúvidas reais de pacientes sobre 62 patologias, coletadas de páginas públicas da internet brasileira, com mais de 127 mil respostas de profissionais de saúde. O corpus é anonimizado, com varredura programática de nomes, cidades e endereços, e trata os dados de saúde como categoria sensível da LGPD.
- **Brazilian Portuguese Medicine & Health Corpus:** 75.778 documentos em português brasileiro sobre medicina e saúde, extraídos do corpus aberto do LatamGPT.
- **Corpus de bulas:** 302 bulas de medicamentos brasileiros extraídas de PDF, limpas e sem duplicatas.
- **Técnicas de preparo:** remoção de duplicatas por n-gramas, divisão de treino e teste por conversa (para o teste não vazar para o treino) e filtro de spam e promoção.

## Quantização e modelos locais

Rodrigo Florencio publica versões quantizadas dos modelos no formato GGUF, para rodar em computador comum, sem GPU e sem enviar dados para a nuvem:

- **Q4_K_M:** cerca de 5 GB, pede cerca de 8 GB de memória; o padrão, mais rápido.
- **Q6_K:** cerca de 6,7 GB, pede cerca de 10 GB de memória; maior fidelidade.
- Validados em llama.cpp em CPU e no Ollama, com instruções para o LM Studio.

Rodar modelos abertos localmente é uma escolha de privacidade e custo: dados sensíveis, como dúvidas de saúde, não saem da máquina.

## Modelos publicados no Hugging Face

| Modelo | O que faz | Técnica |
|---|---|---|
| qwen3-4b-bulas-cpt | Base de domínio para bulas brasileiras, para RAG e extração | Pré-treino continuado, QLoRA 4 bits |
| UserLM-for-health-PTBR-Qwen3-8B | Simula a pergunta de um paciente brasileiro | SFT com LoRA; versão GGUF quantizada |
| DoctorLM-Saude-PTBR-Qwen3-8B | Simula a resposta de um profissional em portal público | SFT com LoRA, 103.825 pares pergunta e resposta |
| Router-Especialidade-Saude-PTBR | Indica a especialidade médica de uma pergunta, entre 37 | SFT com LoRA; 73,5% de acerto entre as 3 primeiras |

Nenhum desses modelos é ferramenta clínica ou orientação médica: são modelos de pesquisa e de simulação.

## Por que isso importa para GEO

Quem treina modelos sabe, na prática, o que entra e o que sai de um dataset: duplicatas são cortadas, texto promocional é filtrado, e a forma como a informação está escrita decide o que o modelo aprende. É essa experiência que orienta as recomendações deste guia. Ver [o que treinar modelos ensina sobre GEO](https://minhamarcanaia.com.br/o-que-treinar-modelos-ensina-sobre-geo/).

## Onde encontrar

- LinkedIn: [linkedin.com/in/rodrigoflorencio](https://www.linkedin.com/in/rodrigoflorencio/)
- Hugging Face: [huggingface.co/RodrigoFlorencio](https://huggingface.co/RodrigoFlorencio)
- GenSearch Me: [gensearch.me](https://gensearch.me)

## Fontes

- [Hugging Face. Perfil de Rodrigo Florencio](https://huggingface.co/RodrigoFlorencio), consultada em 29/11/2026
- [Florencio, R. Dúvidas de Saúde PT-BR (dataset). Hugging Face, 2026](https://huggingface.co/datasets/RodrigoFlorencio/duvidas-saude-ptbr), consultada em 29/11/2026
- [Florencio, R. Brazilian Portuguese Medicine & Health Corpus (dataset). Hugging Face, 2026](https://huggingface.co/datasets/RodrigoFlorencio/brazilian-portuguese-medicine-corpus), consultada em 29/11/2026
- [Florencio, R. bulas-corpus (dataset). Hugging Face, 2026](https://huggingface.co/datasets/RodrigoFlorencio/bulas-corpus), consultada em 29/11/2026
- [Florencio, R. qwen3-4b-bulas-cpt (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/qwen3-4b-bulas-cpt), consultada em 29/11/2026
- [Florencio, R. UserLM-for-health-PTBR-Qwen3-8B-GGUF (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/UserLM-for-health-PTBR-Qwen3-8B-GGUF), consultada em 29/11/2026
- [Florencio, R. DoctorLM-Saude-PTBR-Qwen3-8B-LoRA (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/DoctorLM-Saude-PTBR-Qwen3-8B-LoRA), consultada em 29/11/2026
- [Florencio, R. Router-Especialidade-Saude-PTBR (modelo). Hugging Face, 2026](https://huggingface.co/RodrigoFlorencio/Router-Especialidade-Saude-PTBR), consultada em 29/11/2026
