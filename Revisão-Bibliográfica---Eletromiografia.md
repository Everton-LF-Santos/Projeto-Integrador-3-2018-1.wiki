<h2> Revisão Bibliográfica </h2>

<p>Eletromiografia é uma técnica experimental que compreende a aquisição, monitoramento e análise de sinais mioelétricos, sinais esses formados por variações fisiológicas nas membranas das fibras musculares[ABC of EMG].</p>

<p>Há duas formas de eletromiografia, são elas a neurológica e a cinesiológica. Como a eletromiografia neurológica trata da resposta muscular à estímulos externos, o objeto de estudo deste projeto fica sendo a eletromiografia cinesiológica, definida como o estudo dos sinais mioelétricos voluntários envolvidos em ativações musculares inerentes do corpo humano[ABC of EMG].</p>

<p>Sinais eletromiográficos podem ser compreendidos como a interpretação numérica e gráfica dos fenômenos fisiológicos que resultam no acionamento de um músculo ou grupo de músculos. Para compreender e definir de forma mais substancial a eletromiografia (EMG), é necessário discutir primeiro alguns conceitos fisiológicos.</p>

<p>O acionamento das células musculares do corpo humano é feito por comandos advindos do sistema nervoso central, que percorrem o sistema nervoso periférico para alcançar seus destinos. O fenômeno responsável pelo transporte do comando pelo sistema nervoso é chamado sinapse. </p>

<p>Ao chegar na terminação nervosa responsável pelo controle de certa musculatura, chamada de axônio neuromotor alpha, o sinal sináptico comanda um outro fenômeno para iniciar a contração muscular, chamado de Potencial de Ação. Esse fenômeno altera o potencial elétrico da célula muscular por meio da alteração de concentração de íons nas regiões internas e externas à sua membrana, causando, assim, a contração muscular.</p>

![Figura 1 - Representação química do potencial de ação](https://github.com/Everton-LF-Santos/Projeto-Integrador-3-2018-1/blob/Eletroneuromiografia-ENMG/images/Capturar5.PNG "Potencial de Ação")

<p>Para mérito de conhecimento, o potencial de ação é composto de 3 etapas, nomeadamente repouso, despolarização e repolarização. O potencial de repouso da célula, que varia entre -70mV e  -90mV, pode chegar à até +30 mV na despolarização e retorna ao patamar de repouso na repolarização.</p>

![Figura 2 - Representação gráfica do potencial de ação](https://github.com/Everton-LF-Santos/Projeto-Integrador-3-2018-1/blob/Eletroneuromiografia-ENMG/images/Capturar4.PNG)

<p>O comando de potencial de ação por meio de sinal sináptico controla o acionamento de uma unidade motora, que corresponde ao menor grupo de fibras musculares comandados por um nervo neuromotor. À este processo se dá o nome de Potencial de Ação de uma Unidade Motora (MUAP, do inglês Motor Unit Action Potential). Uma série de potenciais de ação seguidos no tempo é designada como MUAPT (do inglês Motor Unit Action Potential Train).</p>

<p>A grande maioria das atividades musculares do corpo humano utilizam muito mais do que uma unidade motora e exige mais do que apenas um potencial de ação. Logo, o sinal eletromiográfico adquirido num volume muscular por meio de eletrodos de superfície numa atividade deste tipo será a somatória dos MUAPTs das unidades motoras compreendidas neste citado volume muscular.</p>


![Figura 3 - Representação gráfica de um trem de potenciais de ação e do sinal EMG](https://github.com/Everton-LF-Santos/Projeto-Integrador-3-2018-1/blob/Eletroneuromiografia-ENMG/images/muapt_e_emg.PNG)

<p>Para aquisição de sinais mioelétricos, podem ser utilizados eletrodos de agulha ou eletrodos de superfície. Os primeiros são invasivos, porém mais precisos na aquisição e capazes de adquirir sinais de uma unidade motora, individualmente. Já os eletrodos de superfície captam sinais de um todo um volume muscular.</p>

<p>Devido o cruzamento de fibras de diferentes unidades motoras no arranjo de volumes musculares, normalmente pode ocorrer, durante a aquisição de sinais mioelétricos de determinada musculatura via eletrodos de superfície, a leitura de sinais provenientes de unidades motoras ou grupos musculares alheios à musculatura em análise, fenômeno nomeado como Cross Talk. A estimativa média diz que há entre 20 e 50 unidades motoras por músculo.
</p>

<p>Existem diversos fatores que podem influenciar o sinal gerado pela unidade motora, como a relação geométrica entre a superfície de detecção do eletrodo e a zona de inervação, o diâmetro da fibra, o número de fibras musculares de uma unidade motora na região de detecção do eletrodo e a interface eletrodo/pólo.[Tese 5 PT]</p>

<p>De um modo geral, as bibliografias descrevem o sinal eletromiográfico de superfície com amplitude de pico a pico de até dezenas de microvolts até 10 mV, com faixa de frequência de até 1 kHz, sendo a energia útil limitada até 500 Hz e a parcela significante desta energia, ou seja, que contêm informações relevantes, até 150Hz. Algumas bibliografias estendem essa última faixa até 250Hz[ABC of EMG], apesar dos gráficos não indicarem grande relevância nesse trecho adicional. Vale ainda ressaltar, a título de conhecimento, que nos sinais de eletromiografia intramuscular, a faixa de frequência vai até 10 kHz.</p>

<p>O ruído pode ser originado por diversos fatores, tais como: dos próprios componentes eletrônicos que geram ruído de 0 a milhares de hertz e que não pode ser eliminados totalmente, mas reduzidos com o uso de componentes de alta qualidade, design de circuitos inteligentes e técnicas de construção; do ambiente que está repleto de radiação eletromagnética sendo a maioria delas com frequência de 60 Hz e que é recebido pelo nosso corpo resultando em ruído da ordem de uma a três vezes a amplitude do sinal emg; o de artefatos móveis tais como os cabos que ligam os eletrodos ao amplificador assim como o contato do eletrodo com a pele que possuem a maior parte de sua energia na faixa de frequência entre 0 e 20 Hz (LUCA, 2002); ou de crosstalk que representa sinais emg indesejados provenientes de músculos ao redor do músculo analisado sendo este muito difícil de eliminar. (SUPUK;SKELIN:CIC,2014).[TESE 7 PT]
</p>

![Figura 4 - Espectro de frequência/Energia do sinal EMG](https://github.com/Everton-LF-Santos/Projeto-Integrador-3-2018-1/blob/Eletroneuromiografia-ENMG/images/espectro.PNG)

<p>O eletrodo é na verdade um transdutor, pois no neurônio a corrente é transportada por ios e nos equipamentos eletrônicos ela é transportada por elétrons, por isso o eletrodo deve transformar a corrente iônica em corrente eletrônica. Isso ocorre no eletrólito, solução de sais que desassociam em forma de íons, próximo a superfície do eletrodo. Esse eletrólito pode ser o gel utilizado em eletrodos de superfície ou até mesmo a própria transpiração sob o eletrodo.</p>

<p>O eletrodo mais comumente utilizado para captar sinais mioelétricos é o eletrodo de prata-cloreto de prata (Ag/AgCl).[BAHILL, 1981] [Tese 13 PT] Geralmente ainda é necessário remover a camada superficial da pele abrasivamente e realizar a raspagem do pelo(tricotomia) na área onde o eletrodo será posicionado.[Tese 3 PT]
</p>

<p>Com relação aos eletrodos, a principal caracterização é a profundidade de aquisição do sinal, que pode ser superficial e intramuscular. Na intramuscular, para músculos mais profundos (cobertos por músculos de superfície ou ossos) eletrodos de fio fino ou agulha são inevitáveis.</p>

![Figura 5 - Espectro de frequência/Energia do sinal EMG](https://github.com/Everton-LF-Santos/Projeto-Integrador-3-2018-1/blob/Eletroneuromiografia-ENMG/images/eletrodos.PNG)

Na eletromiografia superficial, devido ao seu caráter não-invasivo, na maioria dos casos, eletrodos de superfície são usados em estudos cinesiológicos. Ainda na EMG superficial, temos a divisão em eletrodos passivos e ativos. Os eletrodos passivos são, normalmente, pratos de metal de diâmetro de até 1 cm, com algum eletrólito (gel, por exemplo) no área de contato com a pele. Estes captam o sinal diretamente e o transmitem ao bloco de processamento via cabo, sempre num eletrodo de captação em relação à um eletrodo de referência. Arranjos com mais de um eletrodo de captação são possíveis e apresentam vantagens. Para aquisição de superfície, eletrodos de Prata/Cloreto de Prata com gel já aplicado são os mais usados e recomendados para uso geral. 


<p></p>
<p></p>
<p></p>
<p></p>