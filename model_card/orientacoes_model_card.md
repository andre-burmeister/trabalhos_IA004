# Model Card

## Orientações

Um Model Card não é um relatório técnico exaustivo, mas sim um documento conciso — tipicamente de uma a duas páginas — organizado em seções padronizadas. As nove seções canônicas, propostas por Mitchell et al. (2019) e detalhadas por Snowflake (2026), são:


### 1. Model Details / Detalhes do Modelo
Identificação e metadados do modelo

O que incluir nesta seção: informações básicas de identificação do modelo. O leitor precisa saber quem o criou, quando, em qual versão e como obter mais detalhes ou enviar perguntas. Sem esses metadados, é impossível rastrear o modelo ao longo do tempo ou conectar problemas de desempenho a uma versão específica.
- Pessoa ou organização responsável pelo desenvolvimento
- Data de criação ou publicação do modelo
- Versão do modelo e diferenças em relação a versões anteriores
- Tipo de modelo (ex.: rede neural convolucional, modelo de linguagem, regressão logística) e arquitetura resumida
- Informações sobre algoritmos de treinamento, parâmetros relevantes, restrições de fairness aplicadas e features utilizadas
- Referência a artigo, documentação técnica ou recurso para mais informações
- Detalhes de citação (como referenciar este modelo em trabalhos acadêmicos ou relatórios)
- Licença de uso
- Canal de contato para perguntas e comentários sobre o modelo

Atenção: esta seção não exige revelar informações proprietárias ou técnicas sigilosas. O objetivo é fornecer o mínimo necessário para que stakeholders compreendam o contexto de desenvolvimento.


### 2. Intended Use / 
Para que o modelo foi construído e para quem3.​ Factors — condições e grupos que influenciam o desempenho

#### O que incluir nesta seção
Uma descrição clara do que o modelo foi projetado para fazer, quem são os usuários pretendidos e, igualmente importante, quais usos estão fora do escopo pretendido. Esta seção ajuda a contextualizar toda a análise estatística apresentada no restante do card. Um modelo criado para classificar tickets de suporte técnico não é necessariamente adequado para decisões de elegibilidade ou respostas com validade legal.

#### Usos primários previstos
Descreva as tarefas e contextos para os quais o modelo foi desenvolvido. Seja específico quanto ao escopo: o modelo foi construído para uso geral ou para domínios específicos? Por exemplo: reconhecimento de plantas no mundo todo, ou apenas no bioma da Mata Atlântica? 

#### Usuários primários previstos
Indique o perfil de quem se espera que use o modelo: foi desenvolvido para entretenimento, para hobbyistas, para profissionais especializados ou para soluções corporativas? Isso ajuda os leitores a inferir o quão robusto o modelo deve ser a diferentes tipos de entrada. 

#### Usos fora do escopo
Descreva contextos que o modelo pode parecer cobrir, mas para os quais não foi projetado e não deve ser utilizado. Esta subseção é inspirada em rótulos de aviso em produtos de consumo. Exemplos: "não aplicável a textos com menos de 100 tokens" ou "use apenas com imagens em escala de cinza; para imagens coloridas, considere o modelo X". Identifique tecnologias com as quais este modelo pode ser confundido e ofereça alternativas quando possível.


### 3. Factors / Fatores
Condições e grupos que influenciam o desempenho

#### O que incluir nesta seção 
Identificação das condições e características que podem influenciar o desempenho do modelo. Idealmente, o Model Card apresenta um resumo do desempenho do modelo em relação a diferentes fatores relevantes. Os fatores podem ser de três tipos principais:
- Grupos: categorias populacionais com características compartilhadas — para modelos centrados em pessoas, incluem grupos demográficos, culturais ou fenotípicos como gênero, faixa etária, etnia, tipo de pele (escala de Fitzpatrick), orientação sexual e identidade de gênero. Para
modelos não centrados em pessoas, os segmentos podem ser clientes, regiões geográficas, categorias de produto, etc.
- Instrumentação: diferenças no equipamento ou no método de coleta dos dados de entrada — por exemplo, tipo de câmera e lente para modelos de visão computacional; microfone e ambiente acústico para modelos de voz; formato de documento para modelos de texto.
- Ambiente: condições contextuais que afetam o desempenho — por exemplo, iluminação e umidade para modelos de visão; dialeto ou vocabulário de domínio para modelos de linguagem; sazonalidade e região para modelos de previsão.

#### Fatores relevantes
Quais fatores são previsivelmente salientes para a variação do desempenho do modelo? Como foram
identificados?
Fatores de avaliação
Quais fatores foram efetivamente avaliados e reportados, e por quê? Se os fatores relevantes e os
fatores de avaliação diferem — por exemplo, porque não há dataset anotado por etnia disponível —,
explique a diferença e suas implicações.

### 4. Metrics / Métricas
Como o modelo é avaliado

#### O que incluir nesta seção:
as métricas utilizadas para avaliar o modelo, explicando por que foram escolhidas e como interpretá-las no contexto do uso pretendido. As métricas adequadas dependem do tipo de modelo. Em todos os casos, devem ser determinadas com base na estrutura do modelo e em seu uso previsto — não apenas por conveniência técnica.

#### Medidas de desempenho do modelo
Quais métricas de desempenho estão sendo reportadas e por que foram selecionadas em detrimento de outras? Para sistemas de classificação, considere reportar métricas derivadas da matriz de confusão: taxa de falsos positivos, taxa de falsos negativos, taxa de falsas descobertas e taxa de falsas omissões. Note que a paridade entre grupos nessas métricas corresponde a diferentes definições de fairness: por exemplo, taxas iguais de falsos negativos entre grupos equivalem ao critério de Igualdade de Oportunidade; taxas iguais de falsos positivos e falsos negativos equivalem ao critério de Igualdade de Chances. Para sistemas baseados em scores, inclua medidas de tendência central e dispersão.

#### Limiares de decisão
Se limiares de decisão são utilizados, quais são e por que foram escolhidos? O desempenho do modelo em relação a diferentes limiares deve ser discutido, pois os custos de diferentes tipos de erro variam conforme o contexto.

#### Abordagens para incerteza e variabilidade
Como as métricas são calculadas e estimadas? Inclua intervalos de confiança, desvio padrão, variância ou outras medidas de incerteza. Especifique como os valores foram obtidos — por exemplo: média de 5 execuções, validação cruzada com 10 folds, bootstrap com 95% de confiança.

### 5. Evaluation Data / Dados de avaliação
Dados usados no teste

#### O que incluir nesta seção:
descrição dos datasets utilizados para avaliar o modelo — de onde vieram, por que foram escolhidos, como foram pré-processados e se refletem o ambiente de implantação pretendido. Um modelo avaliado em dados limpos, balanceados ou sintéticos pode se comportar de forma muito diferente em produção, com valores ausentes, desbalanceamento de classes, rótulos ambíguos ou mudanças na distribuição.

#### Datasets
Quais datasets foram usados para avaliar o modelo? Inclua referências a documentação dos datasets (como Datasheets for Datasets) sempre que disponível. Os datasets de avaliação devem incluir conjuntos publicamente disponíveis para uso por terceiros, de modo a permitir benchmarking independente.

#### Motivação
Por que esses datasets foram escolhidos? Os datasets de avaliação devem ser representativos dos casos de uso típicos do modelo, bem como de cenários desafiadores e casos-limite. Por exemplo, se o modelo foi treinado em um contexto demograficamente homogêneo, pode ser valioso avaliá-lo também em um conjunto que inclua populações que o modelo provavelmente encontrará com menos frequência — crianças, idosos, pessoas de outras regiões —, para revelar problemas que avaliações rotineiras não detectariam.

#### Pré-processamento
Como os dados foram pré-processados para avaliação? Por exemplo: tokenização de sentenças, recorte de imagens, filtragem de exemplos sem faces. Inclua qualquer transformação aplicada antes da inferência.


### 6. Training Data / Dados de treinamento
Dados usados no treinamento

#### O que incluir nesta seção:
informações sobre os dados usados para treinar o modelo, espelhando tanto quanto possível o nível de detalhe da seção de Evaluation Data. Reconhece-se que, em muitos casos, não é viável fornecer todos os detalhes — os dados podem ser proprietários ou cobertos por acordo de não divulgação. Nesses casos, inclua pelo menos:
- Fonte e motivação para a escolha dos dados de treinamento
- Critérios de inclusão e exclusão de exemplos
- Etapas de pré-processamento aplicadas
- Distribuição dos dados entre os fatores relevantes identificados na seção 3 (grupos, ambientes, etc.) — mesmo que de forma aproximada
- Limitações conhecidas do conjunto de treinamento e como elas podem ter introduzido vieses no modelo

Se houver um Datasheet para o dataset de treinamento, referenciá-lo aqui é suficiente, em vez de duplicar o conteúdo. Para modelos de fundação (foundation models) ou modelos treinados em grandes coleções de dados, detalhe a composição do mix de treinamento, as datas de corte, as práticas de filtragem e as categorias de conteúdo excluídas. Para modelos ajustados (fine-tuned), distinga entre o modelo base e o ajustado e descreva como o fine-tuning altera o comportamento esperado.

### 7. Quantitative Analyses / Análise Quantitativa
Resultados desagregados por grupo e fator, incluindo análises de interpretabilidade

#### O que incluir nesta seção:
esta é a seção central do Model Card. Ela deve apresentar dois tipos de resultados: (a) resultados de desempenho desagregados pelos fatores definidos na seção 3, e (b) resultados de análises de interpretabilidade do modelo. Métricas agregadas podem parecer adequadasenquanto escondem variações significativas entre grupos, ambientes ou condições de dados. Inclua os valores dos intervalos de confiança sempre que possível.

#### 7a. Resultados de desempenho
#### Resultados unitários:
apresente o desempenho do modelo separadamente para cada fator avaliado. Por exemplo: acurácia por grupo etário, taxa de falsos positivos por gênero, BLEU score por língua ou F1 por categoria de produto.

#### Resultados interseccionais:
apresente o desempenho do modelo para combinações de dois ou mais fatores simultaneamente. A análise interseccional é essencial porque erros que afetam desproporcionalmente um grupo específico só se tornam visíveis quando dois fatores são cruzados — por exemplo, mulheres jovens versus homens idosos, ou falantes de inglês com sotaque específico em dispositivos de baixa qualidade.

A paridade entre grupos nas métricas reportadas corresponde a definições matemáticas de fairness amplamente utilizadas na literatura. Reportar a variação — com barras de erro ou intervalos de confiança — é obrigatório nesta análise.

#### 7b. Interpretação do modelo (opcional)
Esta seção é opcional e não entra na avaliação. A disciplina não abordou técnicas específicas de interpretabilidade e explicabilidade, como SHAP ou LIME. A ideia aqui é usar o que vocês já fizeram na EDA e na seleção de atributos para pensar sobre por que o modelo se comporta como se comporta.

Além das métricas de desempenho, vale perguntar quais atributos o modelo de fato usa e se isso combina com o que vocês observaram nos dados. Alguns insumos que vocês já têm:
- Retomar a EDA. As correlações com o target e os testes estatísticos mostraram quais atributos têm associação mais forte com a variável-alvo. Esses atributos também aparecem como relevantes no modelo final? Se não aparecem, há alguma explicação, como redundância com outro atributo, relação não linear ou interação entre atributos?
- Usar os resultados da seleção de atributos. Os rankings de métodos de filtragem (informação mútua, ReliefF), os coeficientes de modelos lineares regularizados (Lasso/Elastic Net, com atributos padronizados), as importâncias de árvores/Random Forest e a ordem de eliminação do RFE já mostram quais variáveis têm maior peso. Comparar os rankings entre métodos, e a estabilidade deles entre os folds da validação cruzada, ajuda a separar atributos importantes de forma consistente daqueles escolhidos por acaso.
- Análise de erros. Onde o modelo mais erra?
  - Na classificação, olhem a matriz de confusão e vejam se os erros se concentram na classe minoritária ou em certas faixas ou categorias de atributos.
  - Em regressão, examinem os resíduos em relação ao target e aos principais atributos.
  - Em ambos os casos, esses padrões se relacionam a algo que apareceu na EDA, como valores faltantes, outliers ou categorias raras?

#### Perguntas para orientar a discussão:
- Os atributos mais relevantes para o modelo fazem sentido no contexto do problema?
- Há sinais de que o modelo se apoia em correlações espúrias ou em atributos que não estariam disponíveis no momento da predição (vazamento)?
- Algum atributo pode estar funcionando como proxy de um atributo sensível, como CEP ou bairro, em vez de renda ou raça? A EDA mostra uma associação forte entre eles?
- Os erros do modelo afetam desproporcionalmente algum subgrupo dos dados?

Para quem quiser ir além (fora do escopo da disciplina): permutation importance (sklearn.inspection), SHAP e LIME são técnicas comuns para explicações globais e locais. Quem usar alguma delas deve descrever o método brevemente e citar a referência.


### 8. Ethical Considerations / Considerações éticas
Riscos, vieses e mitigações

#### O que incluir nesta seção:
demonstração das considerações éticas que orientaram o desenvolvimento do modelo, tornando explícitos os desafios éticos e as soluções adotadas. A análise ética nem sempre resulta em respostas precisas, mas o processo de reflexão ética é valioso para informar práticas responsáveis e próximos passos. Esta seção deve ser fundamentada no contexto real do modelo — não um parágrafo genérico de risco copiado de outro documento.

#### Dados sensíveis
O modelo utiliza dados sensíveis? Por exemplo: classes protegidas (raça, gênero, religião, condição de saúde), dados biométricos, histórico financeiro, localização ou comunicações privadas? Como esses dados são tratados e protegidos?

#### Impacto em vidas humanas
O modelo se destina a informar decisões sobre aspectos centrais da vida humana — saúde, segurança, emprego, educação, crédito, liberdade? Ou poderia ser usado de forma que afetasse essas dimensões? Quais são as consequências de erros do modelo para as pessoas envolvidas?

#### Mitigações adotadas
Quais estratégias de mitigação de risco foram aplicadas durante o desenvolvimento? Por exemplo: restrições de fairness no treinamento, revisão por conselho externo, testes com comunidades afetadas, mecanismos de auditoria.

#### Riscos e potenciais danos
Quais riscos podem estar presentes no uso do modelo? Tente identificar: os possíveis destinatários dos danos (quem pode ser prejudicado), a probabilidade de ocorrência e a magnitude do dano. Se esses elementos não puderem ser determinados, registre que foram considerados e permanecem incertos. Inclua casos de uso especialmente problemáticos que deveriam ser evitados.

#### Casos de uso conhecidamente problemáticos
Há casos de uso conhecidos que são especialmente arriscados ou eticamente questionáveis? Esta subseção conecta-se diretamente à seção de Intended Use e seus limites declarados.


### 9. Caveats and Recommendations / Recomendações e ressalvas
Orientações práticas para quem vai implantar o modelo

#### O que incluir nesta seção:
orientações práticas para quem vai implantar ou usar o modelo. Esta é a seção especialmente valiosa para usuários além da equipe de desenvolvimento. Uma ressalva como "não avaliado em documentos com mais de 20 páginas" ou "requer revisão humana para recomendações de encerramento de conta" dá às equipes downstream um limite concreto em torno do qual podem projetar.

Considere incluir:
- Limitações conhecidas não cobertas nas seções anteriores
- Grupos relevantes não representados no dataset de avaliação e implicações disso
- Perguntas em aberto que os resultados sugerem investigar
- Testes adicionais recomendados antes da implantação em contextos específicos
- Requisitos de monitoramento após implantação
- Necessidade de supervisão humana e em quais situações
- Contextos nos quais o uso é especialmente inadequado
- Gatilhos para retreinamento (por exemplo: deriva de distribuição detectada, queda de desempenho em produção, mudança no perfil da população-alvo)
- Características ideais de um dataset de avaliação para este modelo
- Recomendações de uso responsável para diferentes perfis de usuário

