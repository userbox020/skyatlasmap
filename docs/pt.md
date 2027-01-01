# SkyAtlas Map: um guia do céu na palma da mão

[Voltar à página inicial do projeto](../README.md)

Sua localização e o horário determinam **o que está acima do horizonte**. Os sensores do celular indicam **para onde você está apontando**. Você também pode explorar o céu no modo manual, sem bússola nem câmera.

> **Cuidado com o Sol:** Nunca olhe diretamente para o Sol. Nunca aponte binóculos, telescópio ou câmera para ele sem proteção solar adequada, feita para o instrumento em uso. Nunca use o Sol para alinhar o mapa. A imagem sobreposta em realidade aumentada (RA) não protege os olhos.

## 1. Primeiros passos no celular

Abra o [SkyAtlas Map](https://skyatlasmap.web.app/) e toque em **Abrir mapa do céu**. Para ativar o rastreamento automático, permita o acesso à localização e aos sensores de movimento. Aponte a parte de trás do celular para o céu e compare as estrelas brilhantes com as que aparecem na tela.

Você pode continuar no navegador ou tocar em **Instalar app** na página inicial. Se o navegador não oferecer a instalação automaticamente:

- **Android:** No Chrome, abra o menu **⋮** e escolha **Instalar e criar atalho**, **Instalar app** ou **Adicionar à tela inicial**, dependendo da versão. Confirme a instalação.
- **iPhone:** No Safari, toque em **Compartilhar → Adicionar à Tela de Início**. Ative **Abrir como App da Web** se essa opção aparecer e toque em **Adicionar**.

**Confira o nome do local.** Se Greenwich aparecer com a indicação *Local de exemplo*, essa não é uma localização obtida pelo GPS. Toque no nome para escolher **Usar minha localização**, buscar uma cidade ou digitar as coordenadas em graus decimais. Use valores positivos para norte e leste e negativos para sul e oeste. No computador, você pode salvar um local no próprio dispositivo.

No celular, o símbolo **≈** indica a cidade cadastrada mais próxima, em um raio de 30 km da localização detectada automaticamente. O mapa usa a posição medida, não o centro da cidade.

O mapa usa a altitude informada pelo celular quando disponível. Essa medida aproximada em relação ao elipsoide WGS84 pode diferir da altitude em relação ao nível médio do mar. Sem esse dado, o mapa usa 0 m, mesmo quando aparece **≈**. Se você escolher uma cidade, o mapa usa a altitude aproximada do GeoNames ou uma estimativa do modelo digital de elevação (DEM), conforme os dados disponíveis.

Toque de novo no nome do local para inserir ou corrigir a altitude em metros. Você pode usar valores negativos ou deixar o campo em branco para indicar 0 m. Depois, aplique as alterações ao mapa.

## 2. Encontre um objeto e acompanhe sua posição

Arraste o mapa para explorar no modo manual. Toque em **Bússola** para retomar o rastreamento. No teclado, use as setas e mantenha **Shift** pressionado para fazer movimentos menores. Ajuste o zoom com o gesto de pinça, a rolagem ou os botões **+ / −**. Para restaurar o zoom, toque no valor exibido ou pressione **0**.

Experimente **Buscar → M31** (Galáxia de Andrômeda, também conhecida como **NGC 224**). A busca aceita nomes, números de estrelas do catálogo Hipparcos (HIP), números do catálogo Messier (M) e designações do catálogo NGC.

1. Abra um resultado ou toque em um símbolo no mapa para ver a direção, a altura e, quando disponíveis, os dados de brilho ou distância.
2. Toque no marcador para salvar o objeto em **Favoritos** neste dispositivo. Se quiser, entre na sua conta para sincronizar os favoritos quando o recurso estiver disponível.
3. Escolha **Localizar no céu**. No modo manual, o mapa se volta para o alvo. Com o rastreamento ativo, siga o indicador de direção. Se a altura for negativa, o objeto está abaixo do horizonte.

Os ângulos exibidos se referem **ao alvo selecionado**. Toque em **Limpar alvo** para ver a direção em que o celular está apontado.

## 3. Planeje a noite ou mude o horário do mapa

Abra **Observar → O céu de hoje → Destaques**. Confira o horário de observação. Durante o dia, o planejador mostra como estará o céu uma hora depois de o Sol descer até −12°. Se o Sol atingir seu ponto mais baixo antes desse horário, o planejador usa esse momento. Ele sugere até seis alvos a pelo menos 10° acima do horizonte: planetas, estrelas com nome próprio e, quando o céu está mais escuro, objetos do céu profundo. Em cada grupo, os objetos mais altos e brilhantes têm prioridade.

- **Viagem no tempo:** Em **Observar**, avance uma hora e escolha **Aplicar ao mapa** para ver como M31 se desloca. Os horários seguem **o fuso horário do seu dispositivo**, mesmo para cidades distantes. Toque em **Agora** para voltar à hora atual.
- **Minha noite:** Escolha o equipamento e a duração. Se quiser, dê preferência aos favoritos. Depois, confira as paradas no mapa. Os **Passeios guiados** só incluem paradas a pelo menos 15° acima do horizonte e ajustam o horário do mapa a cada etapa.
- **Próximos eventos:** Selecione um horário para ver uma prévia ou toque no sino para criar um lembrete. Os alertas só funcionam com o app aberto e podem atrasar em segundo plano. Para recebê-los com o app fechado, importe o arquivo `.ics` na sua agenda.
- **Assistente do céu:** Pergunte “Onde está Júpiter?”. As respostas usam o local e o horário exibidos no mapa quando você abre o assistente. As perguntas digitadas e os cálculos ficam no dispositivo. As explicações por IA são opcionais, podem exigir o download de um arquivo grande e podem conter erros.

## 4. Como uma posição no catálogo vira uma direção no céu

A **ascensão reta (AR)** e a **declinação** são como a longitude e a latitude no céu. A AR aumenta para leste. Como 24 horas equivalem a 360°, 6 horas equivalem a 90°. A declinação varia de −90° a +90° em relação ao equador celeste.

As posições das estrelas, das linhas das constelações e dos objetos do céu profundo são dadas em graus no sistema de referência **J2000**. O Astronomy Engine converte essas direções para o local e o horário da observação. O cálculo leva em conta a rotação da Terra e os movimentos lentos de seu eixo (precessão e nutação). O mapa não projeta o movimento de cada estrela pelo espaço, o que limita a precisão em intervalos de séculos.

O mapa usa a altitude do local em metros para calcular as posições a partir do seu ponto de observação. Não leva em conta o relevo nem os prédios que bloqueiam a visão do horizonte.

A **altura** de um astro é um ângulo: 0° no horizonte geométrico e 90° no ponto diretamente acima da sua cabeça. O **azimute** aumenta a partir do norte verdadeiro em direção ao leste: leste a 90°, sul a 180° e oeste a 270°.

**Exemplo de cálculo:** Imagine que você esteja a 40° de latitude norte e que, na data da observação, uma estrela tenha AR de 6 h e declinação de +10°. Quando a hora sideral local (a AR que passa pelo seu meridiano) chega a 6 h, o ângulo horário da estrela é 6 h − 6 h = 0. Nessa passagem superior pelo meridiano, a estrela está exatamente ao sul, com azimute de **180°** e altura de **90° − |40° − 10°| = 60°**.

Se decompusermos uma direção em três componentes (leste, norte e para cima), a altura será `atan2(cima, √(leste² + norte²))` e o azimute será `atan2(leste, norte)`. Converta os dois ângulos para graus e ajuste o azimute para o intervalo de 0° a 360°. No ponto diretamente acima da sua cabeça, o azimute é indefinido.

## 5. Por que a imagem do mapa é diferente da imagem da câmera

Assim como uma câmera, o mapa projeta as direções em uma tela plana. Para calcular a distância horizontal em relação ao centro, multiplique a escala focal pela razão `direita / frente` entre as componentes da direção. Na visão normal do mapa, dobrar o zoom dobra essa distância e reduz a porção do céu que aparece na tela.

Em **Ajustes do céu → Perspectiva com bússola**, a opção **Natural** começa com zoom de 2,25× e a opção **Ampla**, com 1×. A opção **Personalizada** usa a medida do lado menor da tela e a distância dos seus olhos até ela. Os campos de visão simulados de binóculos e telescópio começam em 7° e 1,5°, respectivamente. As simulações mostram o enquadramento, não os detalhes que um instrumento específico permite distinguir.

A **Câmera RA** sobrepõe as posições previstas ao vídeo ao vivo. Ela não identifica estrelas na imagem. O app usa o campo de visão da câmera e leva em conta o recorte da imagem. Se as posições coincidirem no centro, mas os símbolos ficarem muito afastados uns dos outros perto das bordas, aumente o **Campo de visão da câmera**. Desative a RA para usar o zoom do mapa e simular instrumentos ópticos.

## 6. Bússola, movimento e norte verdadeiro

O navegador informa a orientação do celular. O SkyAtlas Map calcula para onde a câmera traseira aponta, levando em conta a inclinação do aparelho e a rotação da tela. A suavização se adapta ao movimento para reduzir as oscilações da imagem. No Android, se a leitura do norte travar durante um giro, a opção **Bússola + movimento** pode combinar o movimento relativo com uma leitura anterior do norte. O giroscópio consegue acompanhar um giro, mas não determina o norte sozinho e pode acumular desvios.

Em **Referência da bússola → Automática**, o app considera magnéticas as direções indicadas pela bússola do WebKit e as leituras absolutas do Chromium no Android. Para estimar o norte verdadeiro, o app soma a declinação magnética local à leitura magnética. Por exemplo, uma leitura magnética de 85° mais uma declinação de 5° para leste resulta em um azimute verdadeiro de 90°. O modelo WMM2025 usa a data real, não a da viagem no tempo. Ele se limita ao período de 2025 a 2029 e a regiões onde a componente horizontal do campo magnético é suficientemente forte. Escolha **Norte verdadeiro** se o dispositivo já fizer essa correção.

**Para alinhar o mapa:** Toque em **Agora**, defina o local de observação e ative a **Bússola**. Em **Ajustes do céu → Calibração de direção**, escolha a Lua ou uma estrela brilhante da lista e toque em **Mirar no mapa**. Centralize o *objeto real*, mantenha o celular firme e toque em **Alinhar**. O novo ajuste substitui a correção de direção anterior. Ele não resolve problemas de sensor travado ou de escala incorreta da câmera.

## 7. Entenda a previsão do tempo e o índice de observação

Abra **Clima → Ver previsão** para solicitar ao Open-Meteo a previsão para três dias. A solicitação envia a latitude e a longitude arredondadas para 0,1°. O app mantém os resultados na memória e os reutiliza por até uma hora. Toque em um horário para comparar as condições. O índice usa a previsão da hora mais próxima se a diferença for de até 30 minutos. Caso contrário, o cálculo não inclui dados do tempo.

**O índice indica o potencial de observação, não a chance percentual de céu limpo.** Para calculá-lo, multiplique os fatores abaixo entre si e por 100 e arredonde o resultado. Limite cada razão ao intervalo de 0 a 1.

- **Escuridão:** Divida por 18° o número de graus que o Sol está abaixo do horizonte e eleve o resultado ao quadrado. À luz do dia, o fator é zero. A −9°, é 0,25. A −18° ou menos, é 1.
- **Lua:** Multiplique a fração iluminada da Lua pela raiz quadrada do seno da altura lunar. Se a Lua estiver abaixo do horizonte, use zero. Arredonde o impacto para o ponto percentual mais próximo. O fator é `1 − 0,65 × impacto`, com o impacto expresso como fração.
- **Luz artificial:** Quando houver dados disponíveis, multiplique por `1 − 0,75 × índice de luz local`. Esse índice varia de 0 a 1. As imagens de 2016 do projeto Black Marble da NASA fornecem uma estimativa indireta, não uma medição atual nem uma classificação na escala de Bortle.
- **Tempo:** Multiplique pela fração do céu sem nuvens e por `1 − 0,6 × probabilidade de chuva`. Se a visibilidade for inferior a 15 km, multiplique o índice pela visibilidade dividida por 15 km. A umidade de 75% a 100% reduz o índice em até 20%, e o vento de 15 a 50 km/h, em até 30%. As duas reduções são lineares.

Por exemplo, com escuridão total, Lua abaixo do horizonte, sem redução por luz artificial, 20% de nebulosidade, 10% de chance de chuva e nenhuma outra redução, o índice é **100 × 0,80 × 0,94 = 75,2 → 75**.

Em **Melhores horários para observar**, o app seleciona até três horários com os maiores índices nas próximas 24 horas a partir de agora e os lista em ordem cronológica. A altura do Sol deve ser de −12° ou menos, o índice deve ser de pelo menos 20 e tanto a nebulosidade quanto a chance de chuva devem ficar abaixo de 100%.

## 8. O que as previsões podem indicar

**Estrelas e céu profundo.** Quanto menor a magnitude, mais brilhante é o objeto. Aumentar o zoom revela estrelas de brilho mais fraco. A luz do dia, o luar e a camada mais espessa de atmosfera que a luz atravessa perto do horizonte reduzem o contraste. A magnitude 3,4 de M31 corresponde à soma da luz espalhada por toda a galáxia. Por isso, espere ver uma mancha tênue. O D3-Celestial, de Olaf Frohn, fornece dados de estrelas e constelações. O HYG v4.1, de David Nash, acrescenta estrelas e distâncias. Os dados das cidades vêm do GeoNames.

**Planetas e Lua.** O Astronomy Engine calcula as posições para a data escolhida do ponto de vista do seu local de observação, não do centro da Terra. Essa diferença de posição aparente, chamada paralaxe, é especialmente importante no caso da Lua, que está perto de nós. A porcentagem de iluminação indica a fração iluminada do disco lunar. As alturas no mapa não incluem a refração atmosférica. Já os horários do nascer e do pôr do Sol e da Lua levam em conta a borda superior de cada astro e uma correção atmosférica. Morros e prédios não entram no cálculo.

**Eventos.** As sugestões de chuvas de meteoros levam em conta o pico anual previsto, a escuridão do céu e a altura do radiante, a direção de onde os meteoros parecem vir. Elas não preveem meteoros individuais. As conjunções planetárias da lista correspondem ao momento em que os planetas têm a mesma longitude eclíptica e uma separação angular de até 6°. Esse não é necessariamente o instante de maior aproximação aparente. A busca por eclipses solares considera o seu local de observação. Para eclipses lunares, o app verifica se a Lua está acima do seu horizonte no momento do máximo do eclipse.

**Satélites.** A exibição dos satélites vem ativada por padrão. Você pode ativá-la ou desativá-la em **Observar**. Abra **O céu de hoje → Passagens da ISS** para planejar uma observação da Estação Espacial Internacional (ISS). O Satellite.js usa dados orbitais do CelesTrak para calcular posições no futuro ou no passado. Se a diferença em relação ao horário de referência da órbita passar de 48 horas, o app sinaliza que os dados estão desatualizados. Se passar de sete dias, o app não mostra as posições. A busca por passagens da ISS cobre até 72 horas. A estação precisa estar totalmente iluminada pelo Sol e a pelo menos 10° acima do horizonte, com o Sol pelo menos 6° abaixo do seu horizonte. Não há garantia de brilho suficiente para vê-la.

**Cometas, asteroides e Ceres.** No período de 2025 a 2031 (UTC), o mapa usa dados de posição e velocidade do NASA/JPL Horizons para estimar as posições entre os instantes de cada amostra. Em **Atualizações orbitais**, você pode obter estimativas recentes do Miriade do IMCCE sem enviar sua localização. No próprio dispositivo, o mapa ajusta as posições calculadas em relação ao centro da Terra para o seu local de observação. O marcador indica a direção prevista, não o brilho do cometa nem o comprimento da cauda.

## 9. Uso sem internet, privacidade e solução de problemas

Antes de viajar, abra o mapa com acesso à internet e teste o modo avião. O mapa armazenado em cache e os cálculos do próprio app podem funcionar sem conexão. Para carregar fotos e texturas dos globos pela primeira vez, talvez seja necessário estar online. Para atualizar a previsão do tempo, baixar dados orbitais ou sincronizar os favoritos, é preciso ter acesso à internet.

O compartilhamento de dados de uso é opcional. A busca por voz pode enviar áudio ao serviço de reconhecimento de fala do navegador. A opção **Observar → Captura** exporta o mapa sem a imagem da câmera, o nome do local ou as notas do diário.

- **O mapa não corresponde ao céu?** Confira o local e o relógio do dispositivo e toque em **Agora**. Compare a posição de um objeto brilhante bem acima do horizonte com a que aparece no mapa.
- **O rastreamento travou?** Toque em **Limpar alvo** e ative **Diagnóstico do mapa em tempo real**. Segure o celular na vertical, apontado para o horizonte. Gire o corpo e o celular juntos um quarto de volta para a direita, sem mudar a inclinação do aparelho. O azimute deve aumentar cerca de 90° (de 320° para 50°, por exemplo). Não basta virar a tela para o modo paisagem. Se a variação estiver correta, mas houver um desvio constante, pode ser preciso alinhar o mapa. Se o azimute mudar pouco, pode haver um problema no sensor. Afaste-se de objetos metálicos e capas magnéticas, confira as permissões de acesso aos sensores de movimento e desligue e ligue a **Bússola**.
- **Câmera indisponível?** Confira a permissão de acesso à câmera e feche outros apps que a estejam usando. O modo manual funciona mesmo sem acesso aos sensores.

[Fazer uma pergunta](https://github.com/userbox020/skyatlasmap/issues/new?template=question-pt.yml) ou [relatar um problema](https://github.com/userbox020/skyatlasmap/issues/new?template=bug-pt.yml). É preciso entrar no GitHub para publicar. As mensagens são **públicas**. Informe o modelo do dispositivo, o navegador e os passos para reproduzir o problema. Nunca compartilhe coordenadas nem informações privadas, inclusive em capturas de tela.
