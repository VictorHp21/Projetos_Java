# Tron

Recriação do jogo Tron (arcade de 1982) em Java, usando Swing. Você controla uma moto azul dentro de uma arena e precisa fazer três motos laranjas, controladas pelo computador, baterem nos rastros, nas paredes ou umas nas outras, sem bater você mesmo.

O programa abre numa tela inicial com música e, ao clicar em PLAY, começa a partida. Há cronômetro, pontuação, recorde da sessão e efeito de explosão quando uma moto é destruída.

## Como jogar

Clique em PLAY na tela inicial. A moto azul começa embaixo, no centro, indo para cima. As laranjas começam no topo, indo para baixo.

As motos andam sozinhas, uma casa por vez, e deixam um rastro que vai sumindo atrás delas (o rastro guarda só as últimas 20 posições). Você só escolhe a direção.

Uma moto é destruída quando:

- sai da arena;
- encosta no rastro de uma moto de outra cor;
- ocupa a mesma casa que outra moto (batida de frente).

Se você destruir as três laranjas, vence. Se a azul for destruída, você perde, inclusive quando isso acontece junto com a última laranja.

### Controles

| Tecla | Ação |
|---|---|
| Setas ou W A S D | Muda a direção da moto |
| ENTER | Começa uma nova partida (depois do fim de jogo) |

Não é possível dar meia-volta: pedir a direção contrária à atual é ignorado.

### Pontuação

- 100 pontos por moto laranja destruída.
- 10 pontos por segundo sobrevivido.
- Se duas laranjas são destruídas no mesmo instante, os pontos dessas mortes dobram (400 no total). Com três, triplicam (900).
- 500 pontos de bônus pela vitória.

O recorde fica guardado enquanto o programa estiver aberto. Ao reiniciar a partida, a música também volta ao começo.

As laranjas têm comportamentos diferentes, inspirados nos fantasmas do Pac-Man: uma vai direto em você, outra tenta cortar o seu caminho e a terceira tenta fechar uma pinça junto com a primeira.

## Requisitos

- JDK 14 ou superior (o código usa `switch` com seta). Recomendo o 17 ou mais recente.
- Uma IDE como o IntelliJ IDEA, ou o `javac` e o `java` pela linha de comando.
- Placa de som, se quiser ouvir a música e as explosões.

## Clonando o projeto

```
git clone <url-do-repositorio>
cd <pasta-do-projeto>
```

## Executando

### Pelo IntelliJ IDEA

1. Abra a pasta do projeto (File > Open).
2. Confira se a pasta `Imagens e sons` está dentro de uma pasta marcada como Sources Root ou Resources Root (botão direito na pasta > Mark Directory as). O jogo carrega imagens e sons pelo classpath, então essa pasta precisa estar na raiz dele.
3. Execute a classe `Principal.Main`.

### Pela linha de comando

Os comandos abaixo assumem que o código está em `src` e que a pasta `Imagens e sons` está dentro dela. Ajuste os caminhos se a sua estrutura for outra.

No Windows (cmd):

```
dir /s /b src\*.java > fontes.txt
javac -encoding UTF-8 -d out @fontes.txt
xcopy "src\Imagens e sons" "out\Imagens e sons" /E /I
java -cp out Principal.Main
```

No Linux ou macOS:

```
javac -encoding UTF-8 -d out $(find src -name "*.java")
cp -r "src/Imagens e sons" out/
java -cp out Principal.Main
```

O `-encoding UTF-8` evita que os acentos (como em "VOCÊ PERDEU") saiam errados.

## Arquivos de imagem e som

Tudo fica na pasta `Imagens e sons`:

| Arquivo | Uso | Obrigatório |
|---|---|---|
| `tronBakcground.gif` | Fundo animado do menu | Sim |
| `tronAudio.wav` | Música de fundo | Sim |
| `fundo.png` | Arena do jogo | Sim |
| `moto_azul_cima.png`, `moto_azul_baixo.png`, `moto_azul_esquerda.png`, `moto_azul_direita.png` | Moto do jogador | Sim |
| `moto_laranja_cima.png`, `moto_laranja_baixo.png`, `moto_laranja_esquerda.png`, `moto_laranja_direita.png` | Motos inimigas | Sim |
| `explosao.wav` | Som da explosão | Não (sem ele, o jogo fica sem esse som) |
| `fonte.ttf` | Fonte de fliperama para o HUD | Não (sem ela, usa uma fonte padrão) |

Os nomes precisam ser idênticos aos usados no código, inclusive a grafia de `tronBakcground.gif`. A música precisa estar em WAV, porque o Java Sound não lê MP3 sem bibliotecas extras.

## Estrutura

```
Principal   Main, TelaInicial, PainelMenu
Config      Config, Musica
Entities    JogoTron, Moto, InimigoIA, InterrupcaoTeclado,
            GeradorExplosao, ParticulaExplosao, EfeitoSonoro,
            Cronometro, Pontuacao, HudTron
```

## Como funciona por dentro

- O loop do jogo roda em uma thread própria (`loop-tron`). A interface do Swing roda na EDT, e as duas compartilham os mesmos dados (motos, rastros, partículas, pontuação). Esse acesso é protegido por um `Semaphore` com uma permissão, usado como mutex.
- O cronômetro e o texto "INSERT COIN" piscante usam `javax.swing.Timer`.
- A música e o som de explosão usam `Clip`, do Java Sound.
- A colisão compara posições exatas: todas as motos andam em uma grade, então basta perguntar se a cabeça de uma moto coincide com algum ponto do rastro de outra.

## Ajustes

Quase todas as medidas saem da classe `Config`. Para mudar o tamanho da tela, altere `CELULA` (24 resulta em uma arena de 720 x 720). Outros valores que vale experimentar:

- `TAMANHO_MAX_RASTRO` em `Moto`: tamanho do rastro.
- `CHANCE_ERRO` em `InimigoIA`: dificuldade das laranjas (0 deixa a IA sem erros).
- `INTERVALO_PASSO` em `JogoTron`: velocidade das motos (menor é mais rápido).


Print tela inicial:


<img src="src/Imagens%20e%20sons/imgTron.png" alt="Projeto Tron" width="500">


Print jogo:




<img src="src/Imagens%20e%20sons/imgJogo.png" alt="Projeto Tron" width="500">