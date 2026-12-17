# Brasil in Cena

Revista cultural digital sobre as cinco regiões do Brasil: território, manifestações culturais, culinária e notícias de cada região.

**Site:** https://znyderw.github.io/brasil_in_cena/

O projeto nasceu no Programa de Aprendizagem do Espro, em que a turma criou e geriu uma empresa simulada, a Brasil in Cena. Fui o gestor do setor de TI, responsável pelo site. Esta é a versão final, que reformulei como revista cultural.

## O que tem no site

- **Mapa interativo do Brasil** (D3.js + GeoJSON): passe o mouse ou clique em um estado para ver a região, os estados, as manifestações culturais e os sabores típicos.
- **Caderno das regiões:** uma página para cada região (Norte, Nordeste, Centro-Oeste, Sudeste e Sul) com história, cultura e culinária.
- **Mesa de escuta:** player com amostras de 30 segundos de cinco manifestações (Carimbó, Frevo, Congada, Fandango Caiçara e Cavalhadas), com volume normalizado e fade-out. Se o áudio não carregar, um sintetizador em Web Audio API toca no lugar.
- **Panorama cultural:** notícias das regiões, atualizadas todo mês por um workflow automático.
- **Página de QR Code** para projetar o site em apresentações.

## Tecnologias

- HTML, CSS e JavaScript puro, sem framework
- D3.js para o mapa
- Python para os scripts de dados
- GitHub Actions e GitHub Pages para automação e publicação

## Automações (GitHub Actions)

| Workflow | Quando roda | O que faz |
|---|---|---|
| `deploy.yml` | a cada push na `main` | publica o site no GitHub Pages |
| `monthly_panorama.yml` | todo dia 1º do mês | roda `scripts/sync_noticias.py`, atualiza `data/noticias.json` e `data/noticiasData.js` e faz commit |
| `qrcode.yml` | manual | gera o QR Code do site em SVG e PNG (biblioteca `segno`) e disponibiliza como artefato |

## Estrutura

```
index.html            página inicial (mapa, regiões, culturas, gastronomia, panorama)
regioes/              uma página por região
noticias.html         panorama cultural
qrcode.html           página de QR Code para apresentação
css/, assets/css/     estilos
js/                   mapa (brazilMap.js, regionMap.js) e interações (main.js)
data/                 conteúdo das regiões, notícias e GeoJSON dos estados
assets/img, audio/    imagens e áudios
scripts/              script Python de atualização das notícias
```

## Como rodar localmente

O site é estático. Basta servir a pasta:

```bash
python -m http.server 8000
```

Depois abra http://localhost:8000. No Windows também dá para usar o `server.ps1`.

Para atualizar as notícias manualmente:

```bash
python scripts/sync_noticias.py
```

## Licença

Todos os direitos reservados. Veja [LICENSE](LICENSE).
