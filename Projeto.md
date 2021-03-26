## Formato da operação:  

`DD/MM/YYYY CV QTD TICKER PRECO NOTA`  

onde:  
DD/MM/YYYY = Data da operação  
CV = C ou V (Compra ou Venda)  
QTD = Quantidade  
TICKER = Código ou nome do ativo  
PRECO = Preço da unidade do ativo  
NOTA = Um comentário qualquer sobre a operação (opcional)  

## Arquivos de saída da aplicação (TXT)  

### preco_medio.txt  
Preço médio por ativo:  
> `TICKER PRECO` 1  
> ...  
> `TICKER PRECO` N  

Operações que compõe o preço médio de cada ativo:  
> `TICKER:`  
> Operação 1  
> ...  
> Operação N  

Ordenar por ticker em ordem alfabética. Cada ticker tem sua lista de operações de CV.

## Arquivos de saída da aplicação (PDF)  
...a definir...  

## Arquivos de saída da aplicação (Gráficos)  
...a definir...  
