# 🧁 Bolos de pote: controle de custos

Dashboard com o custo e a sugestão de preço dos bolos de pote.
Site: https://jlsanches-dev.github.io/bolo-de-pote/

Ao abrir, cada pessoa escolhe o seu perfil (sem senha).

## Arquivos

| Arquivo | O que tem |
|---|---|
| `index.html` | o dashboard |
| `compras.csv` | itens das notas fiscais (um item por linha). Itens com `de_quem = terceiro` são de outra pessoa e ficam fora das contas |
| `receitas.csv` | ingredientes de cada sabor e quantos potes a receita rende |
| `embalagens.csv` | potinhos e outras embalagens, por pote |
| `custos_fixos.csv` | outros custos divididos por potes (ex.: saco de confeitar) |
| `perfis.csv` | quem aparece na tela "Quem é você?". Só o João cria ou tira perfis |

Os CSVs usam `;` como separador e vírgula nos decimais.
Para mudar um dado, edite o CSV aqui no GitHub (ícone de lápis) e salve: o site se atualiza em 1 ou 2 minutos.

> Este repositório é público: qualquer pessoa com o link vê os custos.
> As fotos das notas fiscais não ficam aqui.
