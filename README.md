# 🐾 Pet Caramelo — Dashboard Comercial no Power BI

Esse projeto nasceu de uma ideia simples: e se existisse uma pet shop que vendesse para toda a América Latina? A partir daí, criei uma base de dados fictícia e construí um dashboard completo no Power BI para analisar o desempenho comercial dessa empresa.

Foi um dos primeiros projetos que desenvolvi na área de dados, e aprendi muito durante o processo — desde modelar as tabelas até criar as métricas em DAX e montar as visualizações de um jeito que fizesse sentido para quem fosse ler.

---

## 🧩 Como os dados estão organizados

O modelo é composto por 6 tabelas que se relacionam entre si:

| Tabela | O que tem dentro |
|---|---|
| `Vendas` | Registros de cada venda: produto, representante, localização, data, unidades e descontos |
| `Produto` | Lista de produtos com preço de varejo e custo padrão |
| `Categorias` | Classificação dos produtos (Especial ou Genérica) |
| `SubCategorias` | Subdivisão por tamanho |
| `Geografia` | Cidades e países onde a pet shop atua |
| `RepresentanteVendas` | Os representantes responsáveis pelas vendas |

---

## 📊 O que o dashboard mostra

- Receita bruta total e YTD (acumulado do ano)
- Desempenho por produto — quais vendem mais e geram mais receita
- Distribuição geográfica das vendas pela América Latina
- Análise de descontos e impacto na margem
- Performance por representante de vendas

---

## 💡 Alguns achados interessantes

- A **Escova** foi o produto campeão, responsável por 25,7% de toda a receita
- A margem bruta ficou em 48,4% — saudável, mas o desconto médio de 31,5% chama atenção
- O **Uruguai** teve o menor market share entre os 7 países ativos
- Dá para perceber sazonalidade em alguns meses com picos de vendas bem expressivos

---

## 🛠️ Ferramentas que usei

- **Power BI Desktop** — para construir todo o dashboard
- **Power Query** — para tratar e transformar os dados antes de carregar
- **DAX** — para criar as métricas (YTD, participação %, margem bruta)
- **Excel** — fonte original dos dados

---

## 📁 O que tem nesse repositório

```
📦 pet-caramelo
 ┣ 📊 PetCaramelo.pbix
 ┣ 📂 dados/
 ┃ ┣ 📄 Vendas.xlsx
 ┃ ┣ 📄 Produto.xlsx
 ┃ ┣ 📄 Categorias.xlsx
 ┃ ┣ 📄 SubCategorias.xlsx
 ┃ ┣ 📄 Geografia.xlsx
 ┃ ┗ 📄 RepresentanteVendas.xlsx
 ┗ 📄 README.md
```

---

Feito por Victor Bandeira — [LinkedIn](https://www.linkedin.com/in/victor-bandeira-448b1a206/) | [GitHub](https://github.com/Bandeira1)
