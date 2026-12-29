# Film Junky Union — Movie Review Sentiment Analysis

**Natural Language Processing | Machine Learning | Text Classification | Python**

## English Summary

Academic Data Science project developed during the TripleTen program, focused on automatically classifying IMDb movie reviews as positive or negative.

The project explores text preprocessing, TF-IDF vectorization, Logistic Regression and LightGBM, achieving an F1-score of 0.88 on the test dataset, exceeding the minimum requirement of 0.85.

The original academic implementation is preserved to demonstrate my learning journey and technical evolution.

---

## 1. Contexto do projeto

A Film Junky Union é uma comunidade fictícia de entusiastas de cinema que busca automatizar a identificação de resenhas negativas de filmes.

O desafio consiste em desenvolver um modelo de classificação de textos capaz de identificar automaticamente o sentimento das avaliações, utilizando técnicas de Processamento de Linguagem Natural (PLN) e Machine Learning.

## 2. Objetivos

- Realizar análise exploratória dos dados.
- Avaliar a distribuição das classes.
- Aplicar técnicas de pré-processamento textual.
- Transformar textos em representações numéricas.
- Desenvolver e comparar modelos de classificação.
- Alcançar um F1-score mínimo de 0,85 no conjunto de teste.
- Identificar o modelo mais adequado ao problema de negócio.

## 3. Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- spaCy
- TF-IDF
- Scikit-learn
- LightGBM
- Jupyter Notebook

## 4. Base de dados

O projeto utiliza uma base de resenhas de filmes do IMDb.

| Indicador | Quantidade |
|---|---:|
| Total de resenhas | 47.331 |
| Resenhas negativas | 23.715 |
| Resenhas positivas | 23.616 |
| Classes | 2 |

A distribuição praticamente equilibrada entre as classes dispensou a necessidade de técnicas adicionais de balanceamento.

## 5. Metodologia

1. Importação e exploração dos dados.
2. Análise da distribuição das classes.
3. Normalização e limpeza dos textos.
4. Processamento textual com NLTK e spaCy.
5. Vetorização dos textos utilizando TF-IDF.
6. Treinamento de um modelo baseline.
7. Treinamento dos modelos de classificação.
8. Avaliação e comparação dos resultados.
9. Testes com resenhas elaboradas manualmente.
10. Seleção do modelo final.

## 6. Resultados

A principal métrica utilizada foi o F1-score.

| Modelo | F1-score — Teste |
|---|---:|
| NLTK + TF-IDF + Logistic Regression | 0,88 |
| spaCy + TF-IDF + Logistic Regression | 0,88 |
| spaCy + TF-IDF + LightGBM | 0,85 |

Todos os três modelos atingiram o desempenho mínimo estabelecido pelo projeto.

A Regressão Logística com NLTK e TF-IDF foi recomendada por apresentar desempenho equivalente à alternativa com spaCy, utilizando um pré-processamento mais simples e rápido.

O BERT foi considerado como alternativa, mas não foi executado devido ao custo computacional e ao seu caráter opcional no projeto acadêmico.

Os resultados apresentados correspondem aos valores registrados no notebook original.

## 7. Testes com novas resenhas

Foram elaboradas oito resenhas para avaliar o comportamento dos modelos diante de diferentes situações:

- Resenhas claramente positivas.
- Resenhas claramente negativas.
- Resenhas com sentimentos ambíguos.
- Textos contendo opiniões positivas e negativas simultaneamente.

Os testes complementares permitiram observar diferenças no comportamento dos classificadores diante de exemplos não pertencentes à base original.

## 8. Aplicações de negócio

As técnicas exploradas neste projeto podem ser adaptadas para diferentes contextos empresariais:

- Análise de avaliações de clientes.
- Monitoramento da reputação de marcas.
- Classificação de feedbacks em marketplaces.
- Customer Experience Analytics.
- Monitoramento de satisfação dos consumidores.
- Triagem de reclamações.
- Apoio à tomada de decisão comercial.

## 9. Contexto acadêmico e evolução profissional

Este projeto foi desenvolvido durante o Sprint 15 da minha formação em Data Science & Artificial Intelligence pela TripleTen.

O conteúdo original foi preservado com o objetivo de documentar minha trajetória de aprendizado e demonstrar a evolução das minhas competências técnicas e analíticas ao longo da formação.

As metodologias, decisões e implementações refletem o estágio de conhecimento que possuía naquele momento.

O notebook também preserva os feedbacks técnicos recebidos durante a avaliação acadêmica.

## 10. Aprendizados e oportunidades de melhoria

O projeto permitiu desenvolver competências relacionadas a:

- Processamento de Linguagem Natural.
- Representação numérica de textos.
- Classificação supervisionada.
- Avaliação de modelos de Machine Learning.
- Análise de sentimentos.
- Equilíbrio entre desempenho e complexidade computacional.

Como possibilidades de evolução futura, destacam-se:

- Experimentação com modelos baseados em Transformers.
- Otimização de hiperparâmetros.
- Análise sistemática dos erros de classificação.
- Avaliação de diferentes limiares de decisão.
- Implementação de pipelines de processamento textual.
- Disponibilização do modelo por meio de uma API.

Essas possibilidades não alteram a implementação acadêmica original.

## 11. Reprodução do projeto

A execução do notebook requer um ambiente Python com as bibliotecas utilizadas no projeto, os recursos linguísticos do NLTK e do spaCy e acesso ao dataset original disponibilizado durante o curso.

Os caminhos dos arquivos podem precisar de ajustes conforme o ambiente de execução.

A redistribuição do dataset está condicionada às permissões de sua fonte original.

## 12. Continuidade do portfólio

A evolução das competências desenvolvidas durante a formação pode ser observada no meu projeto final de Data Science:

[Olist — Customer Dissatisfaction Prediction](https://github.com/rogerichinose/olist-customer-dissatisfaction-prediction)

## 13. Autor

**Roger Ichinose**

Data Science | Machine Learning | Data Analytics | E-commerce & Business Analytics

- [GitHub](https://github.com/rogerichinose)
- [LinkedIn](https://www.linkedin.com/in/roger-ichinose-27752923/)

---

Academic Project — TripleTen | Sprint 15
