# 👁️ Inspeção de Qualidade com Visão Computacional

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)
![Projeto](https://img.shields.io/badge/projeto-TCA-blue)
![Área](https://img.shields.io/badge/área-visão%20computacional-6f42c1)

> **Proposta inicial de TCA para a Duckstronics International**, com estudo de aplicação no posto de higienização da Flextronics.

A proposta é desenvolver um sistema de inspeção visual apoiado por câmera e visão computacional. Durante a passagem de cada unidade pelo posto, o sistema deverá analisar as imagens em tempo real e apresentar uma classificação de **aprovada** ou **reprovada**, conforme critérios de qualidade definidos com a operação.

## 🚧 Status do projeto

**Em desenvolvimento — fase inicial de levantamento e definição.**

O problema e a ideia da solução estão sendo estruturados. Critérios de aprovação, conjunto de imagens, arquitetura do modelo, integração com a linha e métricas de desempenho ainda precisam ser definidos e validados. Os benefícios descritos neste README são objetivos esperados, não resultados já comprovados.

## 🏭 Contexto e problema

O levantamento inicial com lideranças da operação apontou a higienização como um dos postos com maior dificuldade e impacto no fluxo da linha:

- A higienização é uma etapa importante para que as unidades possam seguir no processo.
- Algumas unidades retornam ao posto duas ou três vezes; parte delas chega bastante suja e exige novo trabalho.
- O padrão de duas pessoas pode não ser suficiente nos momentos de maior volume ou maior complexidade.
- O setor concentra relatos de falhas e rejeitos, e o acúmulo na higienização pode contribuir para gargalos.
- A inspeção visual do TQC depende da avaliação humana e pode variar de acordo com as condições da inspeção.
- Quando operadores de outros postos são deslocados para apoiar a higienização, o balanceamento do restante da linha também pode ser afetado.

Uma pesquisa inicial com operadores também investigou a percepção sobre a inspeção visual como uma das dificuldades do processo. Esse levantamento ajuda a orientar o problema, mas não substitui a definição de critérios técnicos nem a medição do desempenho atual.

## 💡 Proposta de solução

Integrar uma câmera à operação e processar suas imagens com um algoritmo de visão computacional e aprendizado profundo. O sistema deverá:

1. Capturar imagens da unidade durante a inspeção.
2. Analisar características visuais relacionadas aos critérios de qualidade.
3. Exibir em tempo real o resultado **APROVADA** ou **REPROVADA**.
4. Apoiar a tomada de decisão no posto e a identificação de unidades que precisam de nova inspeção ou higienização.

A classificação dependerá de critérios claros e de imagens representativas de unidades aprovadas e reprovadas. A solução será avaliada antes de qualquer uso operacional.

## 🔄 Fluxo conceitual

~~~mermaid
flowchart LR
    A[Unidade no posto] --> B[Câmera]
    B --> C[Captura de imagem]
    C --> D[Análise com OpenCV]
    D --> E[Modelo de aprendizado profundo]
    E --> F{Classificação}
    F --> G[APROVADA]
    F --> H[REPROVADA]
    G --> I[Resultado exibido em tempo real]
    H --> I
~~~

## 🧰 Tecnologias e componentes previstos

| Tecnologia ou componente | Papel previsto | Situação |
| --- | --- | --- |
| **Visão computacional** | Analisar visualmente as unidades no posto | Conceito central |
| **OpenCV** | Apoiar a captura e o processamento de imagens da câmera | Previsto |
| **Aprendizado profundo (Deep Learning)** | Classificar as imagens de acordo com critérios de qualidade | Previsto; arquitetura a definir |
| **Câmera** | Capturar imagens da unidade na linha | Requisitos a definir |
| **Infraestrutura AGI** | Ambiente de IA indicado para o projeto | Integração e componentes a detalhar |
| **Linguagem e framework do modelo** | Implementação do processamento e treinamento | Em definição; Python é uma possibilidade a avaliar |

Frameworks específicos de treinamento, hardware, iluminação, posicionamento da câmera e interface do resultado serão definidos durante o desenvolvimento.

## 🎯 Objetivos esperados

- Tornar a inspeção visual mais consistente.
- Reduzir a dependência exclusiva da avaliação manual.
- Ajudar a identificar falhas relacionadas à higienização antes que a unidade avance no processo.
- Contribuir para diminuir retrabalho, rejeitos e acúmulo no posto.
- Apoiar o balanceamento da linha com informações mais objetivas sobre o fluxo.

Esses pontos são **metas do projeto**. A confirmação de qualquer melhoria dependerá de testes e comparação com o processo atual.

## 🛠️ Etapas iniciais

1. **Definir os critérios de qualidade** para classificar uma unidade como aprovada ou reprovada.
2. **Mapear o processo de inspeção** e os pontos adequados para posicionar a câmera.
3. **Planejar a coleta e a rotulagem das imagens**, incluindo exemplos representativos de cada condição.
4. **Desenvolver um protótipo** de captura e análise de imagem.
5. **Treinar e avaliar o modelo** com dados separados para treinamento e validação.
6. **Testar a análise em tempo real** e ajustar câmera, iluminação e processamento.
7. **Comparar o protótipo com a inspeção atual** em um piloto controlado.

## 📏 Como avaliar a proposta

As métricas finais serão definidas com a operação e a orientação acadêmica. Entre as medidas a considerar estão:

- Precisão geral e desempenho por classe.
- Falsas aprovações e falsas reprovações.
- Tempo de resposta da análise.
- Tempo de ciclo e volume processado no posto.
- Retrabalho e rejeitos antes e depois de um piloto.

Para inspeção de qualidade, a taxa de falsas aprovações merece atenção especial: uma unidade com falha classificada como aprovada pode seguir adiante sem a correção necessária.

## 📌 Escopo inicial

Este README registra a motivação e a proposta inicial do TCA. Decisões sobre dados, critérios de inspeção, arquitetura, integração e validação serão acrescentadas conforme o projeto evoluir.

---

**Projeto em desenvolvimento.** A proposta busca investigar como visão computacional pode apoiar uma inspeção de qualidade mais consistente no posto de higienização.

