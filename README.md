# Desafio 02 — Loja de Roupas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1IrRaYi4oBNx4jFMRbeXGrGbenkc6mIJ9#scrollTo=UkJHLTQPkYbE)

**Equipe:** Francielle dos Santos Silva  

## Perguntas
1. Em quais plataformas ocorrem maiores vendas?
4. Valor médio de vendas "com cupom" e "sem cupom"?
5. Qual a receita total por localidades?

## Principais conclusões
- A receita com valor mais expressivo ocorreu através da plataforma Instagram, com uma receita de R$ 31.297,44; seguido por vendas realizadas pelo Site da empresa foi de R$ 25.566,98; e por fim, as vendas através da plataforma Whatssap com uma receita total de R$ 16.949,25.
- O valor médio de pedidos com cupons foi de 192.29 e sem cupons de 167.83 itens pedidos. Considerando o teste Welt o valor p que avalia o nível de significância dos resultado foi igual á 0.0166.
- A capital São Luís obteve a maior receita no valor de R$44.885,58; a segunda maior receita ocorreu na cidade de São José de Ribamar, totalizando R$15.609,40 em vendas; a cidade de Paço do Lumiar atingiu o valor de R$10.258,48 em vendas, alcançando a terceira maior em receitas e a cidade de Raposa com apenas 19 pedidos, resultando em 3.060,22 de receita.

## Arquivos   
- `Francielle_projeto.ipynb` : notebook com a análise completa
- `dados/loja_roupas_online.csv` : base original, sem alterações
- `dados/loja_roupas_tratada.csv` : base depois da limpeza
- `requirements.txt` : bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver
Clique em `Francielle_projeto.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador
Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório: botão **Code → Download ZIP** (e descompacte), ou:
   ```
   git clone https://github.com/Francielle24/Desafio-2---Loja-de-Roupas
   ```
   2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:
   ```
   pip install -r requirements.txt
   ```
3. Abra o Jupyter:
   ```
   python -m jupyter lab
   ```
4. No navegador, clique em `Francielle_projeto.ipynb` e use **Run → Run All Cells**.

> O notebook precisa estar na mesma pasta que a pasta `dados/`. Se mover o arquivo `.ipynb` sozinho, ele não encontra os dados.

### No Google Colab (sem instalar nada)
1. Clique no botão **Abrir no Colab** no topo desta página.
2. No Colab, use **Ambiente de execução → Executar tudo**.

O notebook baixa os dados sozinho deste repositório, então não é preciso enviar nenhum arquivo.



  
