# Drum machine circular

Um toca-discos que é um sequenciador de bateria. Cada som ocupa uma faixa do disco e toca quando o ponto passa pela agulha. Roda direto no navegador, sem instalar nada.

![Disco preto com oito faixas coloridas sobre um fundo granulado, com os controles embaixo](screenshot.jpg)

## O que ela faz

- 8 faixas, cada uma com 2 a 32 passos por volta (polirritmia)
- Força por ponto: pontos maiores tocam mais forte
- Segunda agulha, com posição livre, volume e escolha das faixas que lê
- 9 grupos de sons: TR-707, TR-808, LinnDrum, CR-78, TR-505, Mini Pops, DMX, Buchla e PO-32
- Scratch na borda do disco, com o ritmo seguindo por trás, e freada ao parar
- Delay e reverb por faixa, com o delay preso ao BPM ou livre
- Gravação ao vivo no disco, gravação em WAV e ritmo compartilhado por link

## Como usar

| Ação | Como |
|---|---|
| Marcar ou apagar um ponto | clique no disco |
| Mudar a força | segure o ponto e arraste para cima ou para baixo |
| Tocar e parar | espaço |
| Tocar os sons | teclas 1 a 8 |
| Gravar no disco | R, depois 1 a 8 |
| Scratch | arraste a borda do disco |
| Mover a agulha 2 | arraste o botão dela, ou use o controle de posição |
| Desfazer e refazer | Ctrl+Z e Ctrl+Shift+Z |

O ritmo fica salvo no navegador. "Copiar link" gera um endereço que abre o mesmo ritmo em outro aparelho.

## Publicar no GitHub Pages

1. No repositório, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Escolha a branch **main** e a pasta **/ (root)**, e salve.

Em alguns minutos a página abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Rodar no computador

Abrir o `index.html` com dois cliques não carrega os sons, porque o navegador bloqueia. Use um servidor local nesta pasta:

```
python3 -m http.server
```

Depois abra http://localhost:8000.

## Código

Tudo está em `index.html`, sem build nem dependências; só a fonte Inter vem do Google Fonts. Passos, agulhas, máquinas, faixas e cores são ajustados no início do script.

## Samples

Gravações das máquinas originais, em `sounds/`. Projeto sem vínculo com Roland, Linn, Korg, Oberheim, Buchla ou Teenage Engineering; os nomes só identificam a origem ou a inspiração de cada som.

| Máquina | Origem | Termos declarados |
|---|---|---|
| TR-707 | Francois Dion, via [@fluid-music/tr-707](https://www.npmjs.com/package/@fluid-music/tr-707) | domínio público, no README.txt do autor |
| TR-808 | Michael Fischer (Technopolis, 1994), via [@fluid-music/tr-808](https://www.npmjs.com/package/@fluid-music/tr-808) | gratuito, sem restrições no texto do autor |
| LinnDrum LM-2 | [oramics/sampled](https://github.com/oramics/sampled), de machines.hyperreal.org | listado como domínio público |
| CR-78 | [oramics/sampled](https://github.com/oramics/sampled), de boxedear.com | listado como domínio público |
| TR-505 | [oramics/sampled](https://github.com/oramics/sampled), de progsounds.com | listado como domínio público |
| Mini Pops | [voxlab no Freesound](https://freesound.org/people/voxlab/packs/37034/), a partir de gravações de schafferdavid (versão de prévia em alta qualidade, com silêncios cortados) | CC0 |

Os sons da Mini Pops marcados com * são recriados por síntese.

DMX, Buchla e PO-32 não usam samples: são recriações por síntese, feitas no próprio `index.html` (objeto `SYNTHS`).
