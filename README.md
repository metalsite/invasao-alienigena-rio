# Invasão Alienígena no Rio de Janeiro

Jogo 3D de ficção científica, ação, exploração e sobrevivência que roda direto no navegador, sem instalação. Uma nave-mãe surge sobre o litoral carioca e você precisa atravessar a cidade, descobrir a origem da invasão e impedir a colheita da humanidade.

**Jogar:** https://metalsite.github.io/invasao-alienigena-rio/

## Campanha

1. **Primeiro Contato** — Copacabana e seu calçadão de ondas.
2. **Cidade em Colapso** — Lapa e os Arcos.
3. **Sinal Desconhecido** — Maracanã.
4. **Zona de Guerra** — Aterro do Flamengo, com forças militares.
5. **Território Hostil** — Floresta da Tijuca.
6. **O Ninho** — Baía de Guanabara e Ponte Rio–Niterói.
7. **Última Esperança** — Cristo Redentor, contra a Rainha da Colmeia.

Também há modo **Exploração Livre**. O cenário inclui ainda Ipanema/Arpoador, Pão de Açúcar e Urca (com bondinho), Centro histórico, Lagoa, nave-mãe, discos patrulhando, incêndios, destroços e estruturas alienígenas.

## Mecânicas

- 6 espécies inimigas com comportamentos próprios: patrulha, perseguição, flanqueio e ataques coordenados.
- 3 armas (fuzil, escopeta e plasma), granadas, kits médicos e escudo.
- Vida, munição e recarga, inventário e coleta de núcleos.
- Melhorias entre capítulos, pontos de controle e progressão de dificuldade.
- Documentos encontrados, resgates, cristais, diálogos de rádio e conquistas.
- HUD com minimapa, objetivo atual e indicadores de dano.
- Som sintetizado no navegador (sem arquivos de áudio externos).

## Controles

| Ação | Teclado/mouse | Toque |
| --- | --- | --- |
| Mover | W A S D / setas | Joystick virtual |
| Mirar | Mouse | Arrastar na tela |
| Atirar | Clique | Botão ATIRAR |
| Recarregar | R | Botão de recarga |
| Trocar de arma | 1 / 2 / 3 ou roda do mouse | Botão de arma |
| Granada | G | Botão de granada |
| Interagir | E | Botão de interação |
| Correr | Shift | — |
| Pausar | Esc / P | Botão Pausar |

Os controles exatos também aparecem na tela inicial e na pausa tática do jogo.

## Como executar localmente

É um site estático: basta abrir `index.html` em um navegador moderno ou servir a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Estrutura do repositório

```text
.
├── index.html   # jogo completo (HTML, CSS e JavaScript, com Three.js incorporado)
└── README.md    # este arquivo
```

O arquivo publicado é autocontido para funcionar no GitHub Pages sem etapa de build: cenários, inimigos, interface, áudio sintetizado e mecânicas vivem em módulos internos do `index.html`.

## Publicação (GitHub Pages)

- Repositório: `metalsite/invasao-alienigena-rio`
- Fonte: branch `main`, pasta raiz (`/`)
- Endereço: https://metalsite.github.io/invasao-alienigena-rio/

## Créditos e licenças

- **Three.js** — biblioteca WebGL de código aberto, licença MIT (https://threejs.org/).
- Cenários, modelos, texturas, sons e textos do jogo são originais e gerados por código; nenhum asset de terceiros com direitos reservados é redistribuído.
- Os locais do Rio de Janeiro são representações estilizadas e ficcionais, sem afiliação com a cidade ou com as instituições citadas.
