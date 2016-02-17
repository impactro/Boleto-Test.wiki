# Espécies de Documento
Por padrão a *Especie* de cada nova instancia de *BoletoInfo* é sempre *DM (cuja o valor é 1)*, caso seja necessário especificar outro tipo de documento apenas use um dos elementos do enumerador conforme o exemplo abaixo:

```CS
BoletoInfo Boleto = new BoletoInfo();
Boleto.Especie = Especies.DS;
```

[[Veja um exemplo em C#, Windows Forms|https://github.com/impactro/Boleto-Windows-Form/blob/master/frmBasico.cs#L106]]

Veja a lista completa de opções, usada pela maioria dos bancos

Enumerador | Descrição | Valor (int)
---|---|---
DM | Duplicata Mercantil | 1
NP | Nota Promissória | 2
NS | Nota de Seguro | 3
ME | Mensalidade Escolar | 4
RC | Recibo | 5
CT | Contrato | 6
CS | Consessionaria de Seguro | 7
DS | Duplicata de Serviço | 8
LC | Letra de Cambio | 9
ND | Nota de Debitos | 13
DD | Documeto de Dívida | 15
EC | Encargo Condominiais | 16
CPS | Conta de Prestação de Serviços | 17
DV | Diversos | 99|

Observação: apenas o HSBC, exige que os boletos sejam 'DM'