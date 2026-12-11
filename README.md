# Maurício Antonelli de Oliveira

Engenheiro de software · IA aplicada · Processamento de linguagem natural em português

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--5883--5362-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0009-5883-5362)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25092860-1682D4)](https://doi.org/10.5281/zenodo.25092860)

## Sobre

Engenheiro de software com trajetória em backend e sistemas distribuídos, incluindo infraestrutura de mercado financeiro em ambiente regulado, e hoje atuando com arquitetura de sistemas e liderança técnica. Pesquiso modelos de linguagem e recuperação aumentada por geração (RAG) aplicados a textos em português brasileiro, com foco em avaliação rigorosa e reprodutível.

## Pesquisa

**[Resumidor Automático de Textos Científicos em Português](https://github.com/mauantonelli/resumidor-llm)**
Iniciação científica no IFSP Campus São Carlos, com orientação do Prof. Rodrigo Elias Bianchi.

- Comparação de LLMs open-source (GPT-2, DistilGPT-2, BERTimbau e PTT5) na sumarização de artigos científicos reais do SciELO Brasil
- Avaliação com ROUGE e similaridade semântica, com intervalos de confiança de 95% por bootstrap
- Chunking hierárquico (map-reduce) para artigos maiores que a janela de contexto
- Assistente de perguntas e respostas com RAG (BERTimbau e FAISS) sobre documentos institucionais

Principal achado: o idioma do pré-treino domina o desempenho, com ROUGE-1 em torno de 0,04 nos modelos em inglês contra cerca de 0,20 nos modelos em português.

## Publicações

- ANTONELLI DE OLIVEIRA, M.; BIANCHI, R. E. *Resumidor Automático de Textos Científicos em Português com Modelos de Linguagem Open-Source*. Relatório de Iniciação Científica, IFSP. Zenodo, 2026. DOI: [10.5281/zenodo.25092860](https://doi.org/10.5281/zenodo.25092860)

## Formação

- **Tecnólogo em Análise e Desenvolvimento de Sistemas**, IFSP Campus São Carlos (2022 a 2026)
- **Iniciação Científica (PIVICT)**, IFSP Campus São Carlos

## Outros projetos

- **[kairo-db](https://github.com/mauantonelli/kairo-db)**: modelagem e banco de dados PostgreSQL de um sistema de gestão de projetos com Kanban e Gantt
- **[tc1-teste](https://github.com/mauantonelli/tc1-teste)**: testes automatizados de interface web com Selenium, JUnit 5 e Page Object Model

## Tecnologias

| Área | Ferramentas |
|---|---|
| Linguagens | Python, Go, Rust, Java, SQL |
| IA e PLN | PyTorch, Hugging Face Transformers, LangChain, FAISS, LLMs, RAG |
| Dados e mensageria | PostgreSQL, Cassandra, Kafka, RabbitMQ |
| Nuvem | AWS (S3, Lambda, Glue, Athena) |
