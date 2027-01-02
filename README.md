# São Paulo: Shutoko Paulista

Mapa da cidade de São Paulo para o **Assetto Corsa**, por Lorenzo Leonardos: a Marginal Pinheiros inteira, as pontes, a Av. Europa e a Av. Paulista, com trânsito, radares nos lugares reais e um circuito fechado de 37,9 km.

**[Baixar a versão mais nova](https://github.com/lleonardos/AC-Sao-Paulo/releases/latest)** · [Jogar com trânsito, passo a passo](#jogar-com-trânsito-passo-a-passo) · [English](#english)

![Ponte Estaiada vista da Marginal Pinheiros, com trânsito, no fim da tarde](imagens/capa.jpg)

| ![Três carros na largada do circuito, com a Ponte Estaiada ao fundo](imagens/circuito.jpg)<br>Circuito na Marginal | ![Av. Paulista vista da pista, com a ciclovia no canteiro](imagens/paulista.jpg)<br>Av. Paulista |
|:---:|:---:|
| ![Av. Europa arborizada, com a linha dupla amarela](imagens/europa.jpg)<br>**Av. Europa** | ![Tabuleiro da Ponte Estaiada à noite, com os prédios acesos](imagens/estaiada_noite.jpg)<br>**Ponte Estaiada à noite** |

## O que tem

- Marginal Pinheiros dos dois lados, pista expressa e pista local, do Cebolão ao Socorro, com as alças e as pontes sobre o rio.
- Caminho até a Paulista: Ponte Cidade Jardim, Av. Cidade Jardim, Túnel Max Feffer, Av. Europa, R. Colômbia, R. Augusta e Av. Paulista.
- Trânsito com 19 modelos de veículos brasileiros, entre eles ônibus e táxis de São Paulo, semáforos funcionando e o trem da Linha 9.
- 57 radares fixos da CET, nos lugares e com os limites reais, e um aplicativo que mostra o próximo e salva a foto da multa.
- 51 pontos de partida, entre eles quatro postos de encontro de carros.
- Circuito fechado na Marginal, com boxes, para até 32 carros.
- Nenhum caminho sem saída: onde o mapa acaba, a avenida tem um retorno.

**Novo na 1.1.3:** iluminação noturna refeita com vídeos reais da Marginal como guia, luz embaixo de pontes e viadutos, prédios visíveis à noite, chuva com troca automática de pneu, trânsito com 19 modelos que dá passagem ao piscar do farol, foto da multa nos radares, eco nos túneis, som no trem e buzinas gravadas. A lista inteira está na [página de download](https://github.com/lleonardos/AC-Sao-Paulo/releases/latest).

## O que precisa

- Assetto Corsa, [Content Manager](https://acstuff.club/app/) e [Custom Shaders Patch](https://acstuff.club/patch/) (CSP). Sem o CSP, a pista não abre.
- 4 GB livres no disco, além do zip. Recomendado: 16 GB de memória e placa de vídeo de 8 GB.

A versão 1.1.3 foi testada no CSP 0.3.0-preview581, com o Pure e sem ele. Se for instalar o CSP agora, escolha a versão 0.3.1: nela uma montagem anterior da 1.1.3 abriu e teve a luz da noite conferida com o Pure. A iluminação noturna e a dos túneis foram refeitas depois e só foram vistas na preview581. As cores e as luzes foram acertadas com o Pure no ajuste de fábrica e conferidas com o filtro de imagem default e com o C13 AEGIS. A luz nova dos túneis só foi vista com o filtro default; com o C13 AEGIS, que já os deixava bem mais escuros de dia, eles devem ficar mais escuros ainda.

Sem o Pure, com o clima de fábrica do CSP, o mapa corta sozinho parte da luz dos postes à noite e da dos túneis de dia e de noite; no brilho geral da imagem ele não mexe. A rua à noite e os túneis ficam parecidos com os de quem tem o Pure (conferido no CSP 0.3.0-preview581 com o filtro default, ao lado de outra pista). Com outros climas, como o Sol, isso não foi calibrado e a imagem fica como antes.

**Vai jogar sem o Pure?** Escolha o filtro default em **Settings**, **Assetto Corsa**, **Video**. O C13 AEGIS é feito para o Pure: sem ele, a imagem à noite fica branca.

## Instalar

1. Baixe o zip do mapa, `SaoPaulo_Shutoko_Paulista`, na [página de download](https://github.com/lleonardos/AC-Sao-Paulo/releases/latest). Os arquivos "Source code" de lá não contêm o mapa.
2. Extraia o zip inteiro dentro da pasta do jogo, a que tem o `AssettoCorsa.exe`.
3. Confira se existe o arquivo `assettocorsa\content\tracks\sp_marginal_pinheiros\models.ini`.

Já tem uma versão anterior do mapa? Extraia por cima e aceite trocar os arquivos.

## Dirigir

No Content Manager, abra **Drive**, **Quick**:

- **Sozinho:** escolha a pista "São Paulo: Marginal Pinheiros, Europa e Paulista" e a sessão Practice. O aplicativo "Destinos SP" abre a tela para escolher de onde sair.
- **No circuito:** escolha o traçado "São Paulo: Circuito Marginal Pinheiros".
- **No trânsito:** siga o passo a passo abaixo.

O `LEIA-ME_SaoPaulo.txt`, dentro do zip, explica os outros ajustes e como remover o mapa.

## Controle de PS5 (DualSense)

O perfil de controle usado nos testes do mapa com o DualSense está em [`controles/ps5.ini`](controles/ps5.ini). Para usar:

1. Baixe o arquivo `ps5.ini` e copie para `Documentos\Assetto Corsa\cfg\controllers\savedsetups`.
2. No Content Manager, abra **Settings**, **Assetto Corsa**, **Controls** e carregue o perfil `ps5` na lista de perfis salvos.

O que cada botão faz nesse perfil:

| Botão | Função |
|---|---|
| Analógico esquerdo | Direção |
| R2 e L2 | Acelerador e freio |
| ✕ e □ | Subir e reduzir marcha |
| ○ | Freio de mão |
| △ | Buzina |
| Seta para cima | Faróis |
| Setas para os lados e para baixo | Olhar para os lados e para trás |
| Create | Trocar de câmera |

Piscar o farol fica na tecla G do teclado. Carregar o perfil troca os controles atuais do jogo: se quiser voltar depois, salve os seus antes, na mesma tela.

## Jogar com trânsito, passo a passo

### 1. Escolha o modo no Content Manager

Vá em **Drive** e **Quick** (1). Clique na foto da pista (2) e escolha "São Paulo: Marginal Pinheiros, Europa e Paulista"; o carro pode ser qualquer um. Abra **MORE** (3) e, em "Custom modes", escolha **São Paulo: trânsito livre** (4). Depois clique em **Go!** (5).

![Tela Quick do Content Manager com o menu MORE aberto e o modo São Paulo: trânsito livre destacado](imagens/passo1_modo.jpg)

O modo não está na lista? Extraia o zip inteiro na pasta do jogo, sem arrastar para o Content Manager, e confira se existe a pasta `assettocorsa\extension\lua\new-modes\sp_transito_livre`. O modo "Traffic", da mesma lista, não é o deste mapa.

### 2. Escolha de onde sair

A tela "Escolha o destino" abre no começo da sessão. São 51 lugares em quatro grupos: postos de encontro, outros postos, Marginal e pontes, e avenidas.

![Tela Escolha o destino, com a lista de postos, o mapa da cidade e a foto aérea das vagas](imagens/passo2_destino.jpg)

| | Teclado | Controle | Mouse |
|:---|:---|:---|:---|
| Mudar de lugar ou de grupo | setas | direcional | clique na lista, nas abas ou no mapa |
| Ir para o lugar | Enter | A (Xbox) ou X (PlayStation) | botão "Ir para lá" |
| Fechar a tela | Esc | B (Xbox) ou bolinha (PlayStation) | botão "Fechar" |
| Abrir de novo | B | R3 | botão "Menu", com o carro parado |

Com volante, ligue um botão em "Confirmar no volante", no rodapé dessa tela.

### 3. Ajuste o trânsito

Na mesma tela, clique em **Ajustes do trânsito**.

![Painel de ajustes do modo São Paulo: trânsito livre](imagens/passo3_ajustes.jpg)

- **Trânsito:** Madrugada, Leve, Normal, Intenso ou Hora do rush. Se o jogo ficar lento, use Madrugada ou Leve.
- **Dificuldade:** Tranquilo, Normal ou Difícil.
- **Chuva** e **Som do trânsito**. Com **Pneus de chuva automáticos** marcado, o modo troca o pneu quando o carro está parado e devolve o de antes quando a pista seca.
- **Voltar para a pista** põe o carro na rua mais perto, **Zerar corrida** recomeça os pontos e **Dirigir** fecha o painel.

Esses ajustes também aparecem na tela do passo 1, antes de entrar no jogo.

### 4. Dirija

Passar perto dos outros carros em velocidade soma pontos e aumenta o multiplicador. Bater zera a conta. O painel fica no canto de cima, à direita, com os pontos, o recorde e a velocidade média. Ao lado dele aparecem o limite e a distância do próximo radar: passar acima do limite dá multa.

Para pedir passagem, pisque o farol atrás de um carro. Se houver outro veículo ao lado dele, ele acelera de leve ou alivia para achar uma vaga. Sem um botão para piscar, dois toques rápidos no botão do farol também servem.

O aplicativo "Radares SP" salva uma foto a cada multa, em `Documentos\Assetto Corsa\screens\radares_sp`. Na janela dele, "ver a foto" abre a última e "pasta" abre a pasta. Ficam as 100 mais recentes.

![Carro na Marginal Pinheiros no meio do trânsito, com o painel de pontos e o aviso de radar ampliados](imagens/passo4_dirigindo.jpg)

## Servidor

O outro zip da página de download, `SaoPaulo_servidor`, é só para quem vai hospedar. Ele traz os arquivos para o [AssettoServer](https://github.com/compujuckel/AssettoServer), com trânsito na cidade e no circuito, e um passo a passo. Quem joga só precisa do zip do mapa.

> **Atenção:** esses arquivos ainda não rodaram num servidor de verdade. Faça um teste com duas pessoas antes de abrir ao público.

## O que ainda não está perfeito

- Em quatro cruzamentos e na Consolação, alguns carros do trânsito andam em cima da linha.
- O replay do jogo não grava o trânsito: nele, as ruas aparecem vazias.
- Pista molhada e pingos só existem na versão do CSP para apoiadores. Na pública, a chuva só escurece o céu.
- À noite, a pista ao lado de alguns viadutos ainda fica escura, e a luz dos postes da rua de cima ainda clareia demais alguns trechos dos túneis.
- Com o filtro default, o céu da noite fica preto e o tempo encoberto sai muito claro, como nas pistas originais do jogo.

Achou um defeito? Abra uma [Issue](https://github.com/lleonardos/AC-Sao-Paulo/issues) com o lugar e uma foto da tela.

## Fontes e licenças

- **Ruas:** © colaboradores do OpenStreetMap, licença [ODbL](https://www.openstreetmap.org/copyright). Os dados derivados do OpenStreetMap usados no mapa seguem a mesma licença; quem quiser recebê-los pode pedir na aba [Issues](https://github.com/lleonardos/AC-Sao-Paulo/issues).
- **Planta viária, relevo a laser, foto aérea, prédios e vagas da Zona Azul:** GeoSampa, Prefeitura de São Paulo, licença [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Dados recortados e modificados; as partes do mapa feitas com eles seguem a mesma licença.
- **Radares:** Companhia de Engenharia de Tráfego (CET), base [Fiscalização Eletrônica do Trânsito](https://dados.prefeitura.sp.gov.br/dataset/fiscalizacao-eletronica-do-transito), licença Creative Commons Atribuição. Sentido e ponto exato conferidos em fotos de rua.
- **Nomes de lojas:** © Overture Maps Foundation, com dados da Meta, Microsoft, Uberall e PinMeTo ([CDLA-Permissive 2.0](https://cdla.dev/permissive-2-0/)), da Foursquare ([Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), Copyright 2024 Foursquare Labs, Inc. All rights reserved; [aviso](https://opensource.foursquare.com/places-notice-txt)) e da AllThePlaces (CC0). Dados filtrados, renomeados e reposicionados.
- **Sons:** buzina de caminhão "Truck Horn", de Pierre SIBANARCO, [BigSoundBank](https://bigsoundbank.com) (som 2721), CC0; trem "subway train passing (seamless)", de msx2plus, [Freesound](https://freesound.org) (som 678348), CC0; buzina de moto: gravação fornecida por [eriktailsed-prog](https://github.com/eriktailsed-prog), sem outra origem declarada; eriktailsed-prog também propôs as buzinas gravadas e escreveu o som do trem. A buzina de caminhão foi recortada, e o volume das duas foi aumentado para acompanhar as outras. As buzinas de carro e de ônibus foram sintetizadas para o mapa.
- **Horizonte:** Copernicus DEM GLO-30, © DLR e.V. 2010-2014 e © Airbus Defence and Space GmbH 2014-2018, fornecido pelo COPERNICUS da União Europeia e ESA; contém dados Copernicus Sentinel-2 modificados; Google Open Buildings 2.5D Temporal, licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

A licença MIT deste repositório não se aplica a esses dados. Nomes e marcas são dos seus donos e aparecem só para retratar as ruas; o mapa não tem ligação com nenhum deles.

## English

A map of São Paulo, Brazil, for **Assetto Corsa**, by Lorenzo Leonardos: the whole Marginal Pinheiros expressway on both sides of the river, its bridges, Av. Europa and Av. Paulista. It has traffic with 19 Brazilian vehicle models and working traffic lights, 57 speed cameras in their real locations, 51 starting points, four car meet spots and a closed 37.9 km circuit for up to 32 cars.

**[Download the latest version](https://github.com/lleonardos/AC-Sao-Paulo/releases/latest)**

**New in 1.1.3:** night lighting redone with real footage of the Marginal as a guide, lights under bridges and viaducts, building walls visible at night, rain with automatic tyre change, 19 traffic models that move over when you flash your headlights, a photo of each speeding fine, tunnel echo, train sound and recorded horns. The full list is on the [download page](https://github.com/lleonardos/AC-Sao-Paulo/releases/latest).

1. You need [Content Manager](https://acstuff.club/app/) and [Custom Shaders Patch](https://acstuff.club/patch/) (CSP). The map does not load without CSP. Version 1.1.3 was tested on CSP 0.3.0-preview581, with and without Pure; if you are installing CSP now, pick 0.3.1: an earlier build of 1.1.3 loaded on it and had its night lighting checked with Pure. Night and tunnel lighting were redone later and have only been seen on preview581. Without Pure, on the stock CSP weather, the map by itself cuts part of the street lights at night and of the tunnel lights day and night; it does not touch the overall image brightness. Streets at night and tunnels look close to what Pure users get (checked on CSP 0.3.0-preview581 with the default filter, next to another track). Other weather scripts, such as Sol, were not calibrated and the image stays as before. Without Pure, pick the default image filter in **Settings**, **Assetto Corsa**, **Video**: C13 AEGIS is made for Pure, and without it the image turns white at night.
2. Extract the whole `SaoPaulo_Shutoko_Paulista` zip into the game folder, the one that contains `AssettoCorsa.exe`.
3. In Content Manager, open **Drive**, **Quick** and pick the São Paulo track.

**Driving in traffic** ([see the pictures](#jogar-com-trânsito-passo-a-passo)):

1. In **Drive**, **Quick**, pick the track, open **MORE** and, under "Custom modes", choose **São Paulo: trânsito livre**. Then click **Go!**
2. The "Escolha o destino" screen opens at the start. Pick one of the 51 places with the arrow keys, the D-pad or the mouse, then press Enter, A (Xbox), Cross (PlayStation) or the yellow button. Press B on the keyboard or R3 to open it again.
3. "Ajustes do trânsito" sets the amount of traffic, from "Madrugada" (very light) to "Hora do rush" (rush hour), plus difficulty, rain and sound.
4. Passing close to other cars at speed scores points. A crash resets the score.
5. Flash your headlights behind a car to ask it to move over. With another vehicle alongside, it speeds up slightly or eases off to find a gap. Without a flash button, two quick taps on the headlight button also work.
6. The "Radares SP" app saves a photo of each speeding fine in `Documents\Assetto Corsa\screens\radares_sp` and keeps the 100 most recent.

A controller profile for the PS5 DualSense is in [`controles/ps5.ini`](controles/ps5.ini): copy it to `Documents\Assetto Corsa\cfg\controllers\savedsetups` and load it in Content Manager under **Settings**, **Assetto Corsa**, **Controls**.

**Sounds:** truck horn "Truck Horn" by Pierre SIBANARCO, [BigSoundBank](https://bigsoundbank.com) (sound 2721), CC0. Motorbike horn: recording supplied by [eriktailsed-prog](https://github.com/eriktailsed-prog), no other origin stated. The truck horn was trimmed, and both were made louder to match the other horns. Train: "subway train passing (seamless)" by msx2plus, [Freesound](https://freesound.org) (sound 678348), CC0. eriktailsed-prog proposed the recorded horns and wrote the train sound. Car and bus horns were synthesised for this map.

`README_SaoPaulo.txt`, inside the zip, has the full instructions. The `SaoPaulo_servidor` zip is only for people hosting an AssettoServer; those files have not been run on a real server yet. Data sources and licences are listed above; data derived from OpenStreetMap is available on request in the [Issues](https://github.com/lleonardos/AC-Sao-Paulo/issues) tab.
