# Bancos Suportados
Na lista abaixo há a relação de todos os bancos suportados para a geração do boleto (exibição) seja em ASP.Net (HTML), ou Windows Form (Imagem BMP/PNG), alguns bancos já suportam a geração de arquivos de registro, e será listado os registros suportados.

Código | Banco | Retorno | Remessa
---|---|---|---|
001 | Banco do Brasil | CNAB400: 1 | CNAB400: 1
021 | Banestes
027 | Besc
033 | Banespa Santander | CNAB400: 1  | CNAB400: 1 / (CNAB240: P,Q :homologando)
041 | Barinsul
047 | Banese
047 | BRB | - | (CNAB400 homologando)
091 | UniCred | - | CNAB400: 1
104 | Caixa Económica Federal | CNAB240: T | CNAB400: P,Q
151 | Nossa Caixa
237 | Bradesco | CNAB400: 1 | CNAB400: 1,2
341 | Itaú | CNAB400: 1 | CNAB400: 1
347 | Sudameris
353 | Santander | CNAB400: 1 | CNAB400: 1
356 | Real
389 | Mercantil
399 | HSBC
409 | Unibanco
422 | Safra
745 | CitiBank
748 | Sicredi | CNAB400 | CNAB400: 1
756 | SICOOB | CNAB240: T | CNAB400: P,Q

Devido as inúmeras demandas e personalizações individuais de cada banco está cada vez mais complicado manter o projeto de forma simples garantindo a compatibilidade, por isso agora meu foco é a venda dos fontes, assim você pode se basear em qualquer um dos boletos já existente e implementar o que faltar e adaptar da forma que desejar.

Há muito trabalho ainda, mas o que tem atende mais 90% dos casos comuns dos principais bancos, e pretendo ao longo do ano de 2016 evoluir o projeto juntamente com esta Wiki