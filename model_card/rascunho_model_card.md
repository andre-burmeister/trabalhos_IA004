# Model Card (Rascunho)

## 1. Model Details / Detalhes do Modelo
Identificação e metadados do modelo

Este modelo foi desenvolvido por [André Bracht Burmeister](https://www.linkedin.com/in/andre-burmeister/), como parte da avaliação da cadeira **IA004 - Aprendizado de Máquina Supervisionado: Algoritmos e Metodologia** do **Curso de Especialização em Inteligência Artificial Avançada** da **Universidade Federal do Rio Grande do Sul (UFRGS)** (Professora responsável: [Profa. Mariana Recamonde Mendoza](https://www.inf.ufrgs.br/site/docente/mariana-recamonde-mendoza/)). A versão 1.0 do modelo, descrita neste documento, foi desenvolvida entre 13 e 25 de dezembro de 2026 em sua versão 1.0.

O modelo foi desenvolvido com base em uma campanha de marqueting de um banco português (não identificado para fins de proteção de dados), cujos dados foram coletados e publicados no dataset "Bank Marketing", na UCI Machine Learning Repository [doi.org/10.24432/C5K306](https://doi.org/10.24432/C5K306). Esses dados são a versão pública dos dados analisados por Moro, Cortez e Rita (2014) em [*A Data-Driven Approach to Predict the Success of Bank Telemarketing*](https://www.sciencedirect.com/science/article/abs/pii/S016792361400061X) ([https://doi.org/10.1016/j.dss.2014.03.001](https://doi.org/10.1016/j.dss.2014.03.001)). Nesta campanha, foram feitas ligações para vários contatos telefônicos com o objetivo de convencer o cliente a aderir a um produto financeiro do banco. O objetivo do modelo é prever, a partir de dados numéricos e categóricos (incluindo dados do cliente, dados sobre as ligações passadas, e dados econômicos de portugal e da europa), se as ligações para aquele contato resultarão na adesão do cliente ou não.

Para isso, o modelo utiliza o **Gradient Boosting**, técnica dde aprendizado de máquina que escolhe um ensamble de árvores de decisão usando gradientes descendentes. O modelo em questão utiliza o desvio binomial como função de perda, com taxa de aprendizado de $0,1$, e $100$ estágios de boosting, onde cada uma dessas 100 árvores de decisão tem um máximo de três níveis de profundidade e utiliza uma fatia aleatória de 75% dos dados de treino disponíveis. Como o modelo é voltado para estratégias de marqueting telefônico, não foi aplicada nenhuma restrição de *fairness*.

O dataset utilizado foi o Bank Marketing, da UCI Machine Learning Repository (arquivo `bank-additional-full.csv`; [doi.org/10.24432/C5K306](https://doi.org/10.24432/C5K306)). É a versão pública dos dados analisados por Moro, Cortez e Rita (2014) em *A Data-Driven Approach to Predict the Success of Bank Telemarketing*. 

O modelo utiliza 15 features:
- `age` — idade do cliente; numérico discreto, de 17 a 98;
- `campaign` — quantas vezes o cliente foi contatado nesta campanha, incluindo esta ligação; numérico discreto, de 1 a 56;
- `pdays` — dias desde o contato de uma campanha anterior; numérico discreto, de 0 a 999. No `bank-additional-names.txt`, 999 significa que não houve contato anterior. Na base, a maior parte dessas linhas de fato nunca foi contatada (`previous` = 0 e `poutcome` = `nonexistent`). Um grupo menor já tinha contato anterior, com `poutcome` = `failure`, e o número de dias não foi guardado. Não é o mesmo que `unknown`;
- `previous` — número de contatos antes desta campanha; numérico discreto, de 0 a 7;
- `euribor3m` — taxa Euribor de 3 meses (Euro Interbank Offered Rate), referência diária do mercado interbancário da zona do euro. Não é uma média de todos os juros da União Europeia; numérico contínuo, de 0,634 a 5,045;
- `nr.employed` — pessoas empregadas em Portugal, em milhares, trimestral (cerca de 5,0 a 5,2 milhões). Não é o quadro de funcionários do banco; numérico contínuo, de 4963,6 a 5228,1.
- `job_retired` - Se o cliente é aposentado (parte da coluna categórica `job`).
- `job_student` - Se a ocupação principal do cliente é ser estudante (parte da coluna categórica `job`).
- `marital_single` - Se o cliente é solteiro sem ter sido casado anteriormente (parte da coluna categórica `marital`)
- `education_basic.6y` - Se o cliente parou os estudos após apenas 6 anos na eduação básica (parte da coluna `education`).
- `education_university.degree` - Se o nível de estudo completo mais alto do cliente é a graduação (parte da coluna `education`).
- `month_apr`- Se o mês do contato com o cliente é abril (parte da coluna `month`).

Para enviar perguntas ou obter detalhes além dos contidos neste documento, contatar o criador pelo [linkedin](https://www.linkedin.com/in/andre-burmeister/) ou pelo email [andre.b.burmeister@gmail.com](andre.b.burmeister@gmail.com).

#### TODO:
- Como referenciar este modelo em trabalhos acadêmicos ou relatórios
- Detalhes de citação (como referenciar este modelo em trabalhos acadêmicos ou relatórios)
- Licença de uso

## 2. Intended Use / Uso principal
Para que o modelo foi construído e para quem

Este modelo foi construído com intuito primariamente experimental, no âmbito da avaliação da cadeira **IA004**. O uso previsto é estimar, a partir dos dados da campanha de telemarketing descrita na seção 1, se as ligações para um contato resultarão na adesão do cliente ao produto financeiro específico dessa campanha. O escopo é restrito a essa tarefa e a esse produto financeiro.

Os usuários previstos são estudantes de machine learning, ou executivos, gerentes, analistas de dados e funcionários de telemarketing do banco em questão. Trata-se de uma solução corporativa, destinada a apoiar decisões internas da campanha, e não a uso por clientes, pelo público em geral ou por profissionais de outros setores.

O modelo não é aplicável automaticamente a outros produtos financeiros do mesmo banco, a produtos de bancos diferentes nem a campanhas em outros países. Futuramente, o mesmo pipeline poderá ser utilizado para outros produtos financeiros do mesmo banco, desde que seja retreinado e reavaliado com dados da nova campanha. Até lá, o modelo descrito neste documento permanece restrito ao produto e ao contexto para os quais foi treinado.

## 3. Factors / Fatores
Condições e grupos que influenciam o desempenho

Os fatores 

O treinamento e avaliação do modelo se restringiu a dados entre os anos de 2008 e 2010, nos quais o mundo passava por uma das mais graves crises econômicas do século XI. Não há garantia de que o modelo se sairá bem se testado em dados mais recentes. Além de o modelo ter sido treinado apenas em um momento específico da história, as rápidas mudanças nos meios de comunicação, (i.e. a crescente adesão às redes sociais e ao marqueting digital) tornam ainda mais difícil a assertividade do modelo em dados atuais.

#### Fatores relevantes
Dentre os fatores mais previsivelmente relevantes, estão:
1. O estado da economia, representado por indicadores econômicos como a taxa de juros, e a taxa de emprego.
2. Histórico de ligações de marketing do banco para esse contato:
    - Número de vezes que o cliente (contato) já foi contatado nesta campanha (`campaign`) ou antes da campanha (`previous`).
    - Dias desde o contato de uma campanha anterior (`pdays`);
3. Estado da vida financeira do cliente, que espera-se ser relacionado com a sua idade (`age`), seu estado civil (`marital`), seu nível educacional (`education`), sua ocupação (`job`) e se o cliente possúi um financiamento imobiliário (`housing`).


#### Fatores de avaliação
Mesmo alguns fatores sendo previsivelmente mais relevantes, os fatores utilizados no modelo foram escolhidos usando o Minimum Redundancy Maximum Relevance (mRMR) com Mutual Information Quotient (MIQ). Esse método resultou nos 15 seguintes fatores:
- `age` — idade do cliente; numérico discreto, de 17 a 98;
- `campaign` — quantas vezes o cliente foi contatado nesta campanha, incluindo esta ligação; numérico discreto, de 1 a 56;
- `pdays` — dias desde o contato de uma campanha anterior; numérico discreto, de 0 a 999. No `bank-additional-names.txt`, 999 significa que não houve contato anterior. Na base, a maior parte dessas linhas de fato nunca foi contatada (`previous` = 0 e `poutcome` = `nonexistent`). Um grupo menor já tinha contato anterior, com `poutcome` = `failure`, e o número de dias não foi guardado. Não é o mesmo que `unknown`;
- `previous` — número de contatos antes desta campanha; numérico discreto, de 0 a 7;
- `euribor3m` — taxa Euribor de 3 meses (Euro Interbank Offered Rate), referência diária do mercado interbancário da zona do euro. Não é uma média de todos os juros da União Europeia; numérico contínuo, de 0,634 a 5,045;
- `nr.employed` — pessoas empregadas em Portugal, em milhares, trimestral (cerca de 5,0 a 5,2 milhões). Não é o quadro de funcionários do banco; numérico contínuo, de 4963,6 a 5228,1.
- `job_retired` - Se o cliente é aposentado (parte da coluna categórica `job`).
- `job_student` - Se a ocupação principal do cliente é ser estudante (parte da coluna categórica `job`).
- `marital_single` - Se o cliente é solteiro sem ter sido casado anteriormente (parte da coluna categórica `marital`)
- `education_basic.6y` - Se o cliente parou os estudos após apenas 6 anos na eduação básica (parte da coluna `education`).
- `education_university.degree` - Se o nível de estudo completo mais alto do cliente é a graduação (parte da coluna `education`).
- `month_apr`- Se o mês do contato com o cliente é abril (parte da coluna `month`).

Note que alguns fatores previsivelmente relevantes não entraram, como `housing`, `emp.var.rate` (variação da taxa de emprego), `cons.price.idx` (ínidice de preços ao consumidor) e `cons.conf.idx`(índice de confiança do consumidor). Isso pode ter acontecido, pois muitos fatores podem estar correlacionados, e o método mRMR remove fatores redundantes.

## 4. Metrics / Métricas
Como o modelo é avaliado

#### O que incluir nesta seção:
as métricas utilizadas para avaliar o modelo, explicando por que foram escolhidas e como interpretá-las no contexto do uso pretendido. As métricas adequadas dependem do tipo de modelo. Em todos os casos, devem ser determinadas com base na estrutura do modelo e em seu uso previsto — não apenas por conveniência técnica.

#### Medidas de desempenho do modelo
Quais métricas de desempenho estão sendo reportadas e por que foram selecionadas em detrimento de outras? Para sistemas de classificação, considere reportar métricas derivadas da matriz de confusão: taxa de falsos positivos, taxa de falsos negativos, taxa de falsas descobertas e taxa de falsas omissões. Note que a paridade entre grupos nessas métricas corresponde a diferentes definições de fairness: por exemplo, taxas iguais de falsos negativos entre grupos equivalem ao critério de Igualdade de Oportunidade; taxas iguais de falsos positivos e falsos negativos equivalem ao critério de Igualdade de Chances. Para sistemas baseados em scores, inclua medidas de tendência central e dispersão.

#### Limiares de decisão
Se limiares de decisão são utilizados, quais são e por que foram escolhidos? O desempenho do modelo em relação a diferentes limiares deve ser discutido, pois os custos de diferentes tipos de erro variam conforme o contexto.

#### Abordagens para incerteza e variabilidade
Como as métricas são calculadas e estimadas? Inclua intervalos de confiança, desvio padrão, variância ou outras medidas de incerteza. Especifique como os valores foram obtidos — por exemplo: média de 5 execuções, validação cruzada com 10 folds, bootstrap com 95% de confiança.

## 5. Evaluation Data / Dados de avaliação
Dados usados no teste

#### O que incluir nesta seção:
descrição dos datasets utilizados para avaliar o modelo — de onde vieram, por que foram escolhidos, como foram pré-processados e se refletem o ambiente de implantação pretendido. Um modelo avaliado em dados limpos, balanceados ou sintéticos pode se comportar de forma muito diferente em produção, com valores ausentes, desbalanceamento de classes, rótulos ambíguos ou mudanças na distribuição.

#### Datasets
Quais datasets foram usados para avaliar o modelo? Inclua referências a documentação dos datasets (como Datasheets for Datasets) sempre que disponível. Os datasets de avaliação devem incluir conjuntos publicamente disponíveis para uso por terceiros, de modo a permitir benchmarking independente.

#### Motivação
Por que esses datasets foram escolhidos? Os datasets de avaliação devem ser representativos dos casos de uso típicos do modelo, bem como de cenários desafiadores e casos-limite. Por exemplo, se o modelo foi treinado em um contexto demograficamente homogêneo, pode ser valioso avaliá-lo também em um conjunto que inclua populações que o modelo provavelmente encontrará com menos frequência — crianças, idosos, pessoas de outras regiões —, para revelar problemas que avaliações rotineiras não detectariam.

#### Pré-processamento
Como os dados foram pré-processados para avaliação? Por exemplo: tokenização de sentenças, recorte de imagens, filtragem de exemplos sem faces. Inclua qualquer transformação aplicada antes da inferência.


## 6. Training Data / Dados de treinamento
Dados usados no treinamento

#### O que incluir nesta seção:
informações sobre os dados usados para treinar o modelo, espelhando tanto quanto possível o nível de detalhe da seção de Evaluation Data. Reconhece-se que, em muitos casos, não é viável fornecer todos os detalhes — os dados podem ser proprietários ou cobertos por acordo de não divulgação. Nesses casos, inclua pelo menos:
- Fonte e motivação para a escolha dos dados de treinamento
- Critérios de inclusão e exclusão de exemplos
- Etapas de pré-processamento aplicadas
- Distribuição dos dados entre os fatores relevantes identificados na seção 3 (grupos, ambientes, etc.) — mesmo que de forma aproximada
- Limitações conhecidas do conjunto de treinamento e como elas podem ter introduzido vieses no modelo

Se houver um Datasheet para o dataset de treinamento, referenciá-lo aqui é suficiente, em vez de duplicar o conteúdo. Para modelos de fundação (foundation models) ou modelos treinados em grandes coleções de dados, detalhe a composição do mix de treinamento, as datas de corte, as práticas de filtragem e as categorias de conteúdo excluídas. Para modelos ajustados (fine-tuned), distinga entre o modelo base e o ajustado e descreva como o fine-tuning altera o comportamento esperado.

## 7. Quantitative Analyses / Análise Quantitativa
Resultados desagregados por grupo e fator, incluindo análises de interpretabilidade

#### O que incluir nesta seção:
esta é a seção central do Model Card. Ela deve apresentar dois tipos de resultados: (a) resultados de desempenho desagregados pelos fatores definidos na seção 3, e (b) resultados de análises de interpretabilidade do modelo. Métricas agregadas podem parecer adequadasenquanto escondem variações significativas entre grupos, ambientes ou condições de dados. Inclua os valores dos intervalos de confiança sempre que possível.

### 7a. Resultados de desempenho
#### Resultados unitários:
apresente o desempenho do modelo separadamente para cada fator avaliado. Por exemplo: acurácia por grupo etário, taxa de falsos positivos por gênero, BLEU score por língua ou F1 por categoria de produto.

#### Resultados interseccionais:
apresente o desempenho do modelo para combinações de dois ou mais fatores simultaneamente. A análise interseccional é essencial porque erros que afetam desproporcionalmente um grupo específico só se tornam visíveis quando dois fatores são cruzados — por exemplo, mulheres jovens versus homens idosos, ou falantes de inglês com sotaque específico em dispositivos de baixa qualidade.

A paridade entre grupos nas métricas reportadas corresponde a definições matemáticas de fairness amplamente utilizadas na literatura. Reportar a variação — com barras de erro ou intervalos de confiança — é obrigatório nesta análise.

### 7b. Interpretação do modelo (opcional)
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


## 8. Ethical Considerations / Considerações éticas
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


## 9. Caveats and Recommendations / Recomendações e ressalvas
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

