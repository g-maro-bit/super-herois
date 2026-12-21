# Super Heróis de Blocos

Jogo 3D de navegador, no estilo blocos de montar, com três heróis numa cidade grande:

- **Escaravelho** (vermelho, besouro branco no peito): super pulo.
- **Capitão Azul** (azul, capa e botas vermelhas): voa enquanto segura PULAR.
- **Ave Noturna** (preto, ave branca de asas abertas no peito): o mais rápido, plana no ar.

Missão: salvar as pessoas que pedem SOCORRO nos telhados e na rua e levá-las até os pontos de RESGATE verdes. A seta sobre o herói mostra o caminho.

**Jogar (GitHub Pages):** https://g-maro-bit.github.io/super-herois/

## Controles

- **Celular/tablet:** arraste na metade esquerda da tela para andar e na metade direita para girar a câmera; botões PULAR e PODER à direita.
- **Teclado:** setas ou WASD para andar, espaço para pular, E para o poder, F para entrar/sair de carro ou moto, 1/2/3 para trocar de herói.
- **Celular:** botão PODER fica acima do PULAR (segure).

## Versões

Cada versão fica numa pasta própria, todas jogáveis ao mesmo tempo. A página inicial (`index.html`) abre direto na versão mais nova (hoje a `v11/`); as outras continuam no endereço da pasta. O jogo pode ser instalado como aplicativo no tablet (menu do Chrome → Instalar app).

| Pasta | O que mudou |
|---|---|
| `v1/` | Primeira versão: três heróis numa cidade pequena, peças douradas |
| `v2/` | Cidade ~20× maior em área, ruas em grade, resgate de pessoas |
| `v3/` | Cidade 3× maior, horizonte pintado, barreiras policiais, botão Reiniciar, um herói por vez, voo sem tremer |
| `v4/` | Cidade "sem fim": cenário continua além do isolamento da polícia e some na neblina; prédios agrupados por cor (mais leve) |
| `v5/` | Minimapa (toque amplia), 10 lojas com interior (3 bancos, 4 restaurantes, motos, supercarros, livraria), pedestres nas calçadas, botão PODER: teia do Escaravelho, laser do Capitão Azul, corda-gancho da Ave Noturna |
| `v6/` | Câmera giratória: arrastar o dedo na metade direita da tela (ou o mouse) gira a câmera; o joystick anda na direção da câmera |
| `v7/` | Estética realista (asfalto com faixas, calçadas, gramados, prédios de vidro/tijolo/concreto, postes, árvores, nuvens), 60 carros andando, ciclo de dia e noite de 4 min com janelas acesas, estrelas e luz dos postes; botão ☀️/🌙 pula para o dia ou a noite |
| `v8/` | Trânsito com regras (preferência nos cruzamentos, distância do veículo da frente, para para heróis e pedestres), 16 motos com piloto, 31 carros e 14 motos estacionados; o herói entra e dirige (botão DIRIGIR/PILOTAR, tecla F) e pode levar a pessoa resgatada no veículo |
| `v9/` | Crimes: assaltos aos 3 bancos a cada ~1 min (alarme, ícone 🚨 no mapa, seta vermelha); carro de fuga pelas ruas; parar com teia (Escaravelho), laser (Capitão Azul), corda (Ave Noturna) ou batendo com um veículo; ladrões fogem a pé e são presos ao encostar ou com o poder; polícia chega; contador de presos |
| `v10/` | Vidas: 5 corações por herói (meio coração por queda de mais de ~17 de altura, fogo, soco de ladrão, atropelamento pelo carro de fuga ou batida forte); ao zerar, volta à nova Praça da Cidade (chafariz, bancos, flores); restaurantes recuperam a vida (pegar no balcão, levar à mesa, comer); Capitão Azul mergulha inclinado ao descer |
| `v11/` | **Cidade real**: personagens humanos de verdade (modelos 3D CC0 da Quaternius) em escala real com prédios, árvores e carros; novo personagem **Ladrão**: pega a arma no chão, rende pessoas na rua, elas levantam as mãos, entregam o dinheiro e fogem |

Para criar uma versão nova: copie a pasta mais recente (ex.: `v4/` → `v5/`), altere e adicione um botão em `index.html`.

## Para quem mexe no código

- Site estático, sem build. Cada versão é um único `index.html` com HTML, CSS e JavaScript.
- Three.js r128 está em `vendor/three.min.js` (licença em `vendor/three.LICENSE`).
- Para testar localmente: `python3 -m http.server` na raiz e abrir `http://localhost:8000/`.


## Créditos

Personagens humanos da `v11/` em diante: Quaternius (https://quaternius.com), licença CC0 1.0 (domínio público). Arquivos em `models/`, com o texto da licença em `models/CC0-1.0.txt`.
