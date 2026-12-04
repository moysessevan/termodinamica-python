# Códigos: Termodinâmica Aplicada com Python e CoolProp

Bem-vindo ao repositório de códigos do livro *"Termodinâmica Aplicada com Python e CoolProp: Resolução de problemas e simulação de processos para Engenharia de Alimentos"*.

Este repositório contém os Jupyter Notebooks (`.ipynb`) apresentados ao longo da obra, focados na transição das tabelas termodinâmicas tradicionais para o ambiente computacional, facilitando o cálculo de propriedades, a construção de diagramas e a simulação de processos.

---

## 📂 Estrutura do Repositório

### Introdução — Como Usar Este Livro
Notebook introdutório para testar o ambiente de execução no Google Colab antes de iniciar os capítulos.

- **[`exemplo_codigo.ipynb`](exemplo_codigo.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/exemplo_codigo.ipynb)
  - *Descrição:* Exemplo prático de execução de células, instalação do CoolProp e visualização de resultados no Google Colab.

### Capítulo 1 — O Ambiente de Trabalho e Conceitos Fundamentais
Este capítulo introduz o uso do Python e da biblioteca CoolProp para cálculos termodinâmicos iniciais e operações básicas.

- **[`cod_1_1_variaveis_operacoes_si.ipynb`](cod_1_1_variaveis_operacoes_si.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_1_1_variaveis_operacoes_si.ipynb)
  - *Descrição:* Declaração de variáveis, operações aritméticas básicas e formatação de saída no Sistema Internacional (SI).
- **[`cod_1_2_funcao_loop_temperaturas.ipynb`](cod_1_2_funcao_loop_temperaturas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_1_2_funcao_loop_temperaturas.ipynb)
  - *Descrição:* Função personalizada e laço de repetição (`for`) para conversão de escalas de temperatura.
- **[`cod_1_3_gas_ideal_isotermas.ipynb`](cod_1_3_gas_ideal_isotermas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_1_3_gas_ideal_isotermas.ipynb)
  - *Descrição:* Cálculo vetorizado (NumPy), tabulação e plotagem do diagrama $P\text{-}\hat{V}$ de isotermas de gás ideal.
- **[`cod_1_4_propriedades_agua_coolprop.ipynb`](cod_1_4_propriedades_agua_coolprop.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_1_4_propriedades_agua_coolprop.ipynb)
  - *Descrição:* Consulta de propriedades da água líquida e determinação da temperatura de ebulição a vácuo utilizando a função `PropsSI` do CoolProp.

### Capítulo 2 — Mudança de Fase e Diagramas Termodinâmicos
Este capítulo aborda o comportamento de fluidos puros sob mudança de fase, cálculo de título e a construção de diagramas termodinâmicos essenciais.

- **[`cod_2_1_diagnostico_fase_saturacao.ipynb`](cod_2_1_diagnostico_fase_saturacao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_2_1_diagnostico_fase_saturacao.ipynb)
  - *Descrição:* Diagnóstico automático de fase (`PhaseSI`) e determinação do calor latente de vaporização do fluido R134a.
- **[`cod_2_2_calculo_titulo_mistura.ipynb`](cod_2_2_calculo_titulo_mistura.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_2_2_calculo_titulo_mistura.ipynb)
  - *Descrição:* Verificação da região bifásica e cálculo inverso do título de vapor ($x$).
- **[`cod_2_3_diagrama_Tv_agua.ipynb`](cod_2_3_diagrama_Tv_agua.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_2_3_diagrama_Tv_agua.ipynb)
  - *Descrição:* Construção computacional do diagrama de fases $T\text{-}\hat{V}$ (domo de saturação) para a água.
- **[`cod_2_4_diagrama_Ph_r134a.ipynb`](cod_2_4_diagrama_Ph_r134a.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_2_4_diagrama_Ph_r134a.ipynb)
  - *Descrição:* Construção computacional do diagrama frigorífico $P\text{-}\hat{H}$ para o fluido refrigerante R134a.

### Capítulo 3 — Energia e a Primeira Lei em Sistemas Fechados
Este capítulo explora os balanços de energia para sistemas sem fluxo de massa, incluindo cálculo de trabalho de fronteira, calorimetria e ciclos termodinâmicos fechados.

- **[`cod_3_1_trabalho_politropico_pv.ipynb`](cod_3_1_trabalho_politropico_pv.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_1_trabalho_politropico_pv.ipynb)
  - *Descrição:* Cálculo de trabalho de fronteira em trajetórias politrópicas e diagrama $P\text{-}V$.
- **[`cod_3_2_aquecimento_isobarico_agua.ipynb`](cod_3_2_aquecimento_isobarico_agua.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_2_aquecimento_isobarico_agua.ipynb)
  - *Descrição:* Balanço da Primeira Lei em aquecimento isobárico da água com mudança de fase.
- **[`cod_3_3_resfriamento_isocorico_autoclave.ipynb`](cod_3_3_resfriamento_isocorico_autoclave.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_3_resfriamento_isocorico_autoclave.ipynb)
  - *Descrição:* Resfriamento isocórico de vapor de água em autoclave rígida.
- **[`cod_3_4_calorimetria_equilibrio_fsolve.ipynb`](cod_3_4_calorimetria_equilibrio_fsolve.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_4_calorimetria_equilibrio_fsolve.ipynb)
  - *Descrição:* Calorimetria e cálculo de temperatura de equilíbrio térmico com a função `fsolve` do SciPy.
- **[`cod_3_5_ciclo_fechado_pandas.ipynb`](cod_3_5_ciclo_fechado_pandas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_5_ciclo_fechado_pandas.ipynb)
  - *Descrição:* Análise energética de ciclo fechado de gás ideal em três etapas utilizando tabulação com Pandas.
- **[`cod_3_6_pasteurizador_batelada_agitacao.ipynb`](cod_3_6_pasteurizador_batelada_agitacao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_6_pasteurizador_batelada_agitacao.ipynb)
  - *Descrição:* Balanço de energia em pasteurizador de leite em batelada considerando os efeitos de agitação mecânica.
- **[`cod_3_7_expansao_livre_nitrogenio.ipynb`](cod_3_7_expansao_livre_nitrogenio.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_3_7_expansao_livre_nitrogenio.ipynb)
  - *Descrição:* Expansão livre de nitrogênio real no vácuo versus expansão contra a pressão atmosférica.

### Capítulo 4 — Análise de Energia em Volumes de Controle
Este capítulo aplica os balanços de massa e energia da Primeira Lei em regime permanente e transiente para equipamentos de fluxo contínuo e processos industriais.

- **[`cod_4_1_bocal_convergente_vapor.ipynb`](cod_4_1_bocal_convergente_vapor.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_1_bocal_convergente_vapor.ipynb)
  - *Descrição:* Balanço de energia em regime permanente para determinação da velocidade de saída de vapor em um bocal convergente.
- **[`cod_4_2_turbina_vapor_nao_adiabatica.ipynb`](cod_4_2_turbina_vapor_nao_adiabatica.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_2_turbina_vapor_nao_adiabatica.ipynb)
  - *Descrição:* Análise energética e cálculo de potência gerada em uma turbina a vapor não adiabática com perdas térmicas.
- **[`cod_4_3_bombeamento_lavagem_industrial.ipynb`](cod_4_3_bombeamento_lavagem_industrial.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_3_bombeamento_lavagem_industrial.ipynb)
  - *Descrição:* Dimensionamento energético e cálculo de potência de bombeamento em sistema de lavagem industrial.
- **[`cod_4_4_valvula_estrangulamento_r134a.ipynb`](cod_4_4_valvula_estrangulamento_r134a.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_4_valvula_estrangulamento_r134a.ipynb)
  - *Descrição:* Expansão isoentálpica e determinação do título após passagem do fluido refrigerante R134a por uma válvula de estrangulamento.
- **[`cod_4_5_dessuperaquecedor_mistura.ipynb`](cod_4_5_dessuperaquecedor_mistura.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_5_dessuperaquecedor_mistura.ipynb)
  - *Descrição:* Balanço de massa e energia em câmara de mistura (dessuperaquecedor) por injeção direta de água líquida.
- **[`cod_4_6_pasteurizador_placas_parametrico.ipynb`](cod_4_6_pasteurizador_placas_parametrico.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_6_pasteurizador_placas_parametrico.ipynb)
  - *Descrição:* Modelagem e análise paramétrica da troca térmica em um pasteurizador a placas para processamento de alimentos.
- **[`cod_4_7_transiente_enchimento_tanque_brentq.ipynb`](cod_4_7_transiente_enchimento_tanque_brentq.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_4_7_transiente_enchimento_tanque_brentq.ipynb)
  - *Descrição:* Balanço de energia em regime transiente durante o enchimento de um tanque rígido utilizando o método numérico `brentq` do SciPy.

### Capítulo 5 — A Segunda Lei da Termodinâmica e Entropia
Este capítulo introduz os limites impostos pela Segunda Lei, o cálculo de geração de entropia e a avaliação de eficiências isentrópicas em equipamentos reais.

- **[`cod_5_0_consulta_entropia_coolprop.ipynb`](cod_5_0_consulta_entropia_coolprop.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_0_consulta_entropia_coolprop.ipynb)
  - *Descrição:* Consulta de entropia específica e variação entrópica de substâncias puras utilizando o CoolProp.
- **[`cod_5_1_refrigerador_bomba_carnot.ipynb`](cod_5_1_refrigerador_bomba_carnot.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_1_refrigerador_bomba_carnot.ipynb)
  - *Descrição:* Cálculo do coeficiente de desempenho (COP) máximo para refrigeradores e bombas de calor operando segundo o ciclo de Carnot.
- **[`cod_5_2_convergencia_estatistica_entropia.ipynb`](cod_5_2_convergencia_estatistica_entropia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_2_convergencia_estatistica_entropia.ipynb)
  - *Descrição:* Simulação computacional da convergência estatística e interpretação probabilística da entropia.
- **[`cod_5_3_geracao_entropia_mistura_solido.ipynb`](cod_5_3_geracao_entropia_mistura_solido.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_3_geracao_entropia_mistura_solido.ipynb)
  - *Descrição:* Cálculo da entropia gerada na transferência de calor e equilíbrio térmico envolvendo sólido e líquido.
- **[`cod_5_4_geracao_entropia_trocador.ipynb`](cod_5_4_geracao_entropia_trocador.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_4_geracao_entropia_trocador.ipynb)
  - *Descrição:* Balanço de entropia e quantificação de irreversibilidades em um trocador de calor de correntes contínuas.
- **[`cod_5_5_turbina_eficiencia_isentropica.ipynb`](cod_5_5_turbina_eficiencia_isentropica.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_5_turbina_eficiencia_isentropica.ipynb)
  - *Descrição:* Determinação do estado real de saída, potência e eficiência isentrópica de uma turbina a vapor.
- **[`cod_5_6_compressor_amonia_isentropico.ipynb`](cod_5_6_compressor_amonia_isentropico.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_6_compressor_amonia_isentropico.ipynb)
  - *Descrição:* Modelagem de compressão isentrópica e real em um compressor de amônia ($\text{NH}_3$).
- **[`cod_5_7_bomba_real_incompressivel.ipynb`](cod_5_7_bomba_real_incompressivel.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_7_bomba_real_incompressivel.ipynb)
  - *Descrição:* Análise da potência requerida e eficiência isentrópica em bombeamento real de fluidos incompressíveis.
- **[`cod_5_8_analise_parametrica_compressor_r134a.ipynb`](cod_5_8_analise_parametrica_compressor_r134a.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_5_8_analise_parametrica_compressor_r134a.ipynb)
  - *Descrição:* Análise paramétrica da temperatura de descarga, potência e geração de entropia em compressor com R134a.

### Capítulo 6 — Exergia e Eficiência Exergética
Este capítulo aprofunda a avaliação da qualidade da energia por meio de balanços exergéticos, destruição de exergia e análises termoeconômicas aplicadas a processos alimentícios.

- **[`cod_6_0_funcao_exergia_coolprop.ipynb`](cod_6_0_funcao_exergia_coolprop.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_0_funcao_exergia_coolprop.ipynb)
  - *Descrição:* Implementação de função reutilizável em Python para cálculo de exergia física de fluxo em relação ao estado morto com CoolProp.
- **[`cod_6_1_potencial_trabalho_vapor.ipynb`](cod_6_1_potencial_trabalho_vapor.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_1_potencial_trabalho_vapor.ipynb)
  - *Descrição:* Avaliação do potencial máximo de trabalho (exergia) de correntes de vapor d'água em diferentes condições operacionais.
- **[`cod_6_2_exergia_valvula_redutora.ipynb`](cod_6_2_exergia_valvula_redutora.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_2_exergia_valvula_redutora.ipynb)
  - *Descrição:* Quantificação da destruição de exergia em uma válvula redutora de pressão operando com vapor.
- **[`cod_6_3_turbina_vapor_exergia.ipynb`](cod_6_3_turbina_vapor_exergia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_3_turbina_vapor_exergia.ipynb)
  - *Descrição:* Balanço exergético e cálculo da eficiência de Segunda Lei de uma turbina a vapor.
- **[`cod_6_4_compressor_amonia_exergia.ipynb`](cod_6_4_compressor_amonia_exergia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_4_compressor_amonia_exergia.ipynb)
  - *Descrição:* Balanço de exergia e diagnóstico de irreversibilidades em um compressor de amônia.
- **[`cod_6_5_pasteurizador_leite_exergia.ipynb`](cod_6_5_pasteurizador_leite_exergia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_5_pasteurizador_leite_exergia.ipynb)
  - *Descrição:* Análise exergética completa e eficiência de Segunda Lei aplicadas a um pasteurizador de leite.
- **[`cod_6_6_analise_parametrica_exergia.ipynb`](cod_6_6_analise_parametrica_exergia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_6_analise_parametrica_exergia.ipynb)
  - *Descrição:* Estudo paramétrico da influência de variáveis operacionais sobre a destruição de exergia e a eficiência exergética.
- **[`cod_6_7_termoeconomia_valvula_turbina.ipynb`](cod_6_7_termoeconomia_valvula_turbina.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_6_7_termoeconomia_valvula_turbina.ipynb)
  - *Descrição:* Comparação termoeconômica entre a redução de pressão via válvula de estrangulamento e a recuperação energética via turbina.

### Capítulo 7 — Ciclos de Potência, Cogeração e Refrigeração
Este capítulo modela ciclos termodinâmicos completos voltados à geração de vapor, cogeração industrial, refrigeração frigorífica e bombas de calor.

- **[`cod_7_1_ciclo_rankine_ideal_real.ipynb`](cod_7_1_ciclo_rankine_ideal_real.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_1_ciclo_rankine_ideal_real.ipynb)
  - *Descrição:* Simulação e comparação de desempenho entre o ciclo Rankine ideal e o ciclo Rankine real com irreversibilidades.
- **[`cod_7_2_cogeracao_contrapressao.ipynb`](cod_7_2_cogeracao_contrapressao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_2_cogeracao_contrapressao.ipynb)
  - *Descrição:* Modelagem de sistema de cogeração com turbina de contrapressão para atendimento simultâneo de potência elétrica e vapor de processo.
- **[`cod_7_3_camara_frigorifica_amonia.ipynb`](cod_7_3_camara_frigorifica_amonia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_3_camara_frigorifica_amonia.ipynb)
  - *Descrição:* Dimensionamento termodinâmico de um ciclo de refrigeração por compressão de vapor com amônia para câmara frigorífica.
- **[`cod_7_4_selecao_refrigerantes_pandas.ipynb`](cod_7_4_selecao_refrigerantes_pandas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_4_selecao_refrigerantes_pandas.ipynb)
  - *Descrição:* Avaliação comparativa de diferentes fluidos refrigerantes sob as mesmas condições operacionais com tabulação em Pandas.
- **[`cod_7_5_analise_parametrica_condensacao.ipynb`](cod_7_5_analise_parametrica_condensacao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_5_analise_parametrica_condensacao.ipynb)
  - *Descrição:* Análise paramétrica do impacto da temperatura de condensação sobre a potência de compressão e o COP frigorífico.
- **[`cod_7_6_diagrama_lnP_H_r134a.ipynb`](cod_7_6_diagrama_lnP_H_r134a.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_6_diagrama_lnP_H_r134a.ipynb)
  - *Descrição:* Sobreposição de um ciclo de refrigeração completo no diagrama $\ln P\text{-}\hat{H}$ do fluido R134a.
- **[`cod_7_7_bomba_calor_pasteurizacao.ipynb`](cod_7_7_bomba_calor_pasteurizacao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_7_7_bomba_calor_pasteurizacao.ipynb)
  - *Descrição:* Modelagem de bomba de calor industrial integrada ao aquecimento e resfriamento em processo de pasteurização.

### Capítulo 8 — Relações Termodinâmicas e Equações de Estado
Este capítulo trata das propriedades de fluidos reais, verificação numérica das relações de Maxwell, equações de estado cúbicas e propriedades residuais.

- **[`cod_8_1_relacoes_maxwell_coolprop.ipynb`](cod_8_1_relacoes_maxwell_coolprop.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_1_relacoes_maxwell_coolprop.ipynb)
  - *Descrição:* Verificação numérica das relações de Maxwell a partir de derivadas parciais calculadas com o CoolProp.
- **[`cod_8_2_isoterma_subcritica_vdw.ipynb`](cod_8_2_isoterma_subcritica_vdw.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_2_isoterma_subcritica_vdw.ipynb)
  - *Descrição:* Traçado de isotermas subcríticas e análise das raízes volumétricas pela equação de estado de Van der Waals.
- **[`cod_8_3_peng_robinson_co2_supercritico.ipynb`](cod_8_3_peng_robinson_co2_supercritico.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_3_peng_robinson_co2_supercritico.ipynb)
  - *Descrição:* Implementação da equação de Peng-Robinson para modelagem de $\text{CO}_2$ em condições supercríticas.
- **[`cod_8_4_comparacao_modelos_fator_z.ipynb`](cod_8_4_comparacao_modelos_fator_z.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_4_comparacao_modelos_fator_z.ipynb)
  - *Descrição:* Comparação do fator de compressibilidade ($Z$) obtido por diferentes equações de estado frente aos dados de referência do CoolProp.
- **[`cod_8_5_funcoes_residuais_peng_robinson.ipynb`](cod_8_5_funcoes_residuais_peng_robinson.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_5_funcoes_residuais_peng_robinson.ipynb)
  - *Descrição:* Cálculo de entalpia e entropia residuais para gases reais a partir da equação de estado de Peng-Robinson.
- **[`cod_8_6_compressor_isentropico_pr.ipynb`](cod_8_6_compressor_isentropico_pr.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_6_compressor_isentropico_pr.ipynb)
  - *Descrição:* Simulação de compressor isentrópico para gás real combinando propriedades de gás ideal e funções residuais de Peng-Robinson.
- **[`cod_8_7_curva_inversao_joule_thomson.ipynb`](cod_8_7_curva_inversao_joule_thomson.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_8_7_curva_inversao_joule_thomson.ipynb)
  - *Descrição:* Cálculo do coeficiente de Joule-Thomson e construção computacional da curva de inversão.

### Capítulo 9 — Misturas Gasosas e Psicrometria
Este capítulo aborda o comportamento de misturas de gases ideais e a psicrometria aplicada a secagem, climatização e resfriamento evaporativo na indústria de alimentos.

- **[`cod_9_1_mistura_gasosa_map.ipynb`](cod_9_1_mistura_gasosa_map.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_1_mistura_gasosa_map.ipynb)
  - *Descrição:* Cálculo de propriedades mássicas, molares e pressões parciais em misturas gasosas para embalagens com atmosfera modificada (MAP).
- **[`cod_9_2_mistura_adiabatica_entropia.ipynb`](cod_9_2_mistura_adiabatica_entropia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_2_mistura_adiabatica_entropia.ipynb)
  - *Descrição:* Balanço energético e cálculo da geração de entropia na mistura adiabática de correntes gasosas.
- **[`cod_9_3_propriedades_psicrometricas_hapsi.ipynb`](cod_9_3_propriedades_psicrometricas_hapsi.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_3_propriedades_psicrometricas_hapsi.ipynb)
  - *Descrição:* Consulta de propriedades psicrométricas do ar úmido utilizando a função `HAPropsSI` do CoolProp.
- **[`cod_9_4_carta_psicrometrica_python.ipynb`](cod_9_4_carta_psicrometrica_python.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_4_carta_psicrometrica_python.ipynb)
  - *Descrição:* Construção computacional da carta psicrométrica completa em Python com isolinhas de umidade relativa, entalpia e bulbo úmido.
- **[`cod_9_5_resfriamento_desumidificacao.ipynb`](cod_9_5_resfriamento_desumidificacao.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_5_resfriamento_desumidificacao.ipynb)
  - *Descrição:* Modelagem psicrométrica de processos de resfriamento com condensação e desumidificação do ar.
- **[`cod_9_6_secador_convectivo_frutas.ipynb`](cod_9_6_secador_convectivo_frutas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_6_secador_convectivo_frutas.ipynb)
  - *Descrição:* Balanços de massa, água e energia em um secador convectivo de frutas com representação na carta psicrométrica.
- **[`cod_9_7_torre_resfriamento_evaporativa.ipynb`](cod_9_7_torre_resfriamento_evaporativa.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_9_7_torre_resfriamento_evaporativa.ipynb)
  - *Descrição:* Balanço psicrométrico e determinação da vazão de água de reposição em torre de resfriamento evaporativa.

### Capítulo 10 — Equilíbrio de Fases e Equilíbrio Químico
Este capítulo explora o equilíbrio líquido-vapor (ELV), equilíbrio líquido-líquido (ELL), propriedades coligativas e equilíbrio químico em sistemas reacionais.

- **[`cod_10_1_diagramas_pxy_txy_ideais.ipynb`](cod_10_1_diagramas_pxy_txy_ideais.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_1_diagramas_pxy_txy_ideais.ipynb)
  - *Descrição:* Construção dos diagramas de equilíbrio líquido-vapor $P\text{-}x\text{-}y$ e $T\text{-}x\text{-}y$ para misturas binárias ideais (Lei de Raoult).
- **[`cod_10_2_elv_etanol_agua_azeotropo.ipynb`](cod_10_2_elv_etanol_agua_azeotropo.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_2_elv_etanol_agua_azeotropo.ipynb)
  - *Descrição:* Modelagem não ideal do equilíbrio líquido-vapor do sistema etanol-água e identificação do ponto azeotrópico.
- **[`cod_10_3_flash_isotermico_rachford_rice.ipynb`](cod_10_3_flash_isotermico_rachford_rice.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_3_flash_isotermico_rachford_rice.ipynb)
  - *Descrição:* Resolução numérica de destilação flash isotérmica por meio da equação de Rachford-Rice.
- **[`cod_10_4_ajuste_parametros_van_laar.ipynb`](cod_10_4_ajuste_parametros_van_laar.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_4_ajuste_parametros_van_laar.ipynb)
  - *Descrição:* Regressão não linear e ajuste de parâmetros do modelo de coeficiente de atividade de Van Laar a dados experimentais.
- **[`cod_10_5_equilibrio_liquido_liquido_margules.ipynb`](cod_10_5_equilibrio_liquido_liquido_margules.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_5_equilibrio_liquido_liquido_margules.ipynb)
  - *Descrição:* Cálculo de equilíbrio líquido-líquido (ELL) e análise de miscibilidade utilizando o modelo de Margules.
- **[`cod_10_6_equilibrio_quimico_amonia.ipynb`](cod_10_6_equilibrio_quimico_amonia.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_6_equilibrio_quimico_amonia.ipynb)
  - *Descrição:* Cálculo da constante de equilíbrio e da extensão de reação em função da temperatura e pressão na síntese de amônia.
- **[`cod_10_7_crioscopia_solucoes_aquosas.ipynb`](cod_10_7_crioscopia_solucoes_aquosas.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/cod_10_7_crioscopia_solucoes_aquosas.ipynb)
  - *Descrição:* Modelagem termodinâmica do abaixamento crioscópico em soluções aquosas aplicadas a alimentos.

### Apêndice G — Métodos Numéricos e Validação
Material complementar dedicado à verificação de convergência e validação numérica dos algoritmos utilizados na obra.

- **[`ap_g_validacao_numerica.ipynb`](ap_g_validacao_numerica.ipynb)** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moysessevan/termodinamica-python/blob/main/ap_g_validacao_numerica.ipynb)
  - *Descrição:* Rotinas de validação numérica, verificação de tolerâncias e precisão computacional dos métodos aplicados ao longo do livro.

---

## 🚀 Como Utilizar

Todos os arquivos deste repositório estão no formato Jupyter Notebook (`.ipynb`).

A forma mais simples e recomendada de executá-los é utilizando o **Google Colab**:
1. Clique diretamente no botão **"Open in Colab"** ao lado do notebook desejado na lista acima.
2. Execute as células sequencialmente (a instalação do `CoolProp` já está configurada nos notebooks quando necessária).
3. Como alternativa, você pode baixar os arquivos e abri-los localmente utilizando o Jupyter Notebook ou o VS Code, garantindo a instalação das dependências necessárias com o comando:

```bash
pip install CoolProp numpy pandas matplotlib scipy
