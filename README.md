# Sinais

Mostrador interativo para o **Amazfit Bip 6**. Cinco símbolos em volta de uma ampulheta, cada um com uma medida sua. Toque em um deles: o relógio vibra, o efeito toma a tela e o número aparece grande.

![Mostrador, tela apagada e os cinco efeitos](capa.png)

*Os números das imagens são de exemplo.*

## Os sinais

| Sinal | Elemento | O que mostra | Efeito |
|---|---|---|---|
| Vermelho | Fogo | Batimentos por minuto | Fogo na tela |
| Verde | Água | Horas de sono | Explosão verde |
| Roxo | Ampulheta | Bateria do relógio | Raios saindo do meio |
| Azul | Ar | Temperatura e condição do tempo | Vento soprando |
| Amarelo | Terra | Passos do dia | Escudo de vidro |

## Os efeitos

| Fogo | Explosão | Raios |
|---|---|---|
| ![Fogo na tela](fogo.gif) | ![Explosão verde](explosao.gif) | ![Raios saindo do meio](raios.gif) |

| Vento | Escudo de vidro |
|---|---|
| ![Vento soprando](vento.gif) | ![Escudo de vidro](escudo.gif) |

## Como usar

- **Só olhar:** os cinco valores ficam embaixo dos símbolos.
- **Tocar em um símbolo** abre o efeito e o número grande.
- **Tocar de novo** fecha. Sem toque, ele fecha sozinho em 8 segundos.
- Com a **tela apagada**, ficam só a hora e o contorno dos símbolos, para poupar bateria. Para isso, a opção de tela sempre ligada precisa estar ativada no relógio.
- `--` no lugar de um número significa que o relógio ainda não tem aquela medida.
- O clima vem do celular pelo app Zepp. Se aparecer `--`, confira a conexão e a permissão de localização do app.

## Como instalar

Não precisa de computador, só do app Zepp conectado ao relógio.

1. Salve a imagem `qrcode-sinais.png` na galeria do celular.
2. No app Zepp, abra **Perfil > Configurações > Sobre** e toque 7 vezes no ícone da Zepp.
3. Volte ao **Perfil**, abra o **Bip 6** e desça até **Modo desenvolvedor**.
4. Abra o leitor de QR code, toque no botão da galeria e escolha a imagem.
5. Confirme a instalação. São cerca de 7 MB, então pode demorar um pouco.

![QR code de instalação](qrcode-sinais.png)

O QR code só funciona com este repositório **público** e com o nome **Sinais**.

## O que é cada arquivo

| Arquivo | Para que serve |
|---|---|
| `sinais-1.zip` | O mostrador pronto. É ele que o QR code baixa. Não mude o nome nem apague. |
| `qrcode-sinais.png` | QR code de instalação |
| `sinais-codigo.zip` | Código-fonte: o programa, as imagens, os testes e um guia para modificar |
| `capa.png` | Imagem do topo desta página |
| `fogo.gif`, `explosao.gif`, `raios.gif`, `vento.gif`, `escudo.gif` | Animações dos efeitos |

## Versões

- **1.0.0**: primeira versão.

## Detalhes técnicos

- Feito em JavaScript para o Zepp OS, com tela de 390 x 450 pixels.
- Os efeitos são sequências de imagens: 169 quadros no total. O mostrador ocupa cerca de 31 MB no relógio.
- Feito para o Amazfit Bip 6. Não funciona em outros modelos.
- Símbolos e números desenhados para este projeto. Fonte dos textos: Chakra Petch, de licença livre (OFL).
