# Singularidade

Um filme interativo de 2min22 que comprime os 300 mil anos da espécie humana em um único dia e acelera até um buraco negro. Imagem e som são gerados ao vivo no navegador.

Melhor com fones, no escuro.

## Rodar

É um único `index.html`, sem build e sem dependências para instalar. Abra o arquivo no navegador ou sirva a pasta:

```bash
npx serve .
```

Precisa de um navegador com WebGL. As fontes (Inter Tight e Newsreader) vêm do Google Fonts; sem internet, o filme usa as fontes do sistema.

## Controles

| Ação | Como |
| --- | --- |
| Pausar ou continuar | Barra de espaço ou botão |
| Mudar de ponto | Barra de progresso |
| Ligar ou desligar o som | Botão de som |
| Tela cheia | Botão de tela cheia |
| Mexer nas partículas | Cursor ou dedo |

O filme pausa sozinho quando a aba perde o foco.

## A linha do tempo

Com 300 mil anos em 24 horas, cada segundo do relógio vale cerca de 3,5 anos. As datas são aproximadas.

| Filme | Relógio | Cena |
| --- | --- | --- |
| 0:08 | manhã | Fogo na savana |
| 0:23 | 23:02 | Agricultura |
| 0:33 | 23:35 | Escrita |
| 0:42 | 23:57 | Imprensa |
| 0:50 | 23:59:18 | Luz elétrica |
| 0:57 | 23:59:50 | Web |
| 1:04 | 23:59:58 | Máquinas que respondem |
| 1:10 | 23:59:59,9… | Aceleração |
| 1:27 | 23:59:59,999… | Buraco negro |
| 1:53 | 00:00:00 | Depois |

## Como funciona

- **Partículas:** 52 mil pontos em WebGL puro (26 mil em telas pequenas). Cada cena é um conjunto de posições, e o vertex shader interpola de uma para a outra.
- **Buraco negro:** um fragment shader integra a trajetória de cada raio de luz na métrica de Schwarzschild. O disco de acreção tem brilho Doppler aproximado, com ajuste artístico.
- **Som:** Web Audio, sem arquivos de áudio. O tom que parece subir para sempre é um glissando de Shepard-Risset.
- **Desempenho:** a resolução do buraco negro cai automaticamente se os quadros atrasarem.

## Onde mexer

Tudo fica no `<script>` do `index.html`:

| Constante | O que define |
| --- | --- |
| `K` | Cenas: início, forma, cores, câmera, tamanho e brilho |
| `CAP` | Legendas: início, fim e texto |
| `WD` | Palavras da aceleração |
| `CK` | Relação entre o tempo do filme e o relógio |
| `S` | Formas das partículas |
| `N` | Quantidade de partículas |
| `END` | Duração total; ajuste também o `max` do controle `#seek` |

## Deploy

Serve em qualquer hospedagem estática.

**Vercel**

```bash
npx vercel --prod
```

**Netlify:** arraste a pasta para <https://app.netlify.com/drop>.

**GitHub Pages:** suba os arquivos na raiz do repositório e ative o Pages nas configurações.

**Docker**

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
```

```bash
docker build -t singularidade .
docker run -p 8080:80 singularidade
```

## Acessibilidade

O filme tem aceleração visual intensa, sem luz estroboscópica. Com "reduzir movimento" ativado no sistema, o túnel e as palavras ficam mais lentos e a câmera não gira na queda.
