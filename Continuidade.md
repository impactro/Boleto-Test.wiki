# História do Boleto ASP

Eu comecei a desenvolver esse componente aproximadamente 2003 em .Net 1.1, comecei fazendo para o Banco do Brasil, depois Itau, e ao fazer o Bradesco refatorei o código, entendi como funcionava o campo livre, e comecei a criar os outros bancos, e dai tudo foi evoluindo naturalmente.

Depois eu refiz o componente em ASP 3 Clássico, e em junho de 2005, criei o site e comecei a comercializar a DLL fechada ou os fontes.

Boleto sem registro sempre foi o foco do componente, mas nos 6 últimos anos para cá vem crescendo muito a demanda de registros, e tenho feito alguns, mas agora há uma obrigatoriedade da febraban de que todos os boletos devem ser registrados, e todos os sistemas de cobrança devem ser migrados até o final de 2016. [Veja mais](http://www.febraban.org.br/Acervo1.asp?id_texto=2660&id_pagina=85&palavra=)

O componente nasceu compatível com VB6, por isso não uso muito recursos e chamadas que só funcionam em .Net, e há clientes que ainda usam .Net 2.0 por isso não costumo usar muito os recursos mais novos do C#, mesmo Generics, Templates evito usar, mas toda a classe de tratamento de remessa Reg<T> e Layout é quase ilegível para quem é iniciante.

## Fim da compatibilidade

Sempre tentei manter o máximo de compatibilidade com versões anteriores, mas a partir de agora, fevereiro de 2016, não será mais possível, inclusive não dá nem para garantir que os arquivos gerados em versão anterior serão iguais a novas versões, por isso que fiz esse projeto de teste, para que junto com quem quiser colaborar eu possa tentar garantir uma melhor compatibilidade, mas sei que ao implantar mais tipos de registros opcionais, ou tratar condições que anteriormente eu não tratava, logico que o arquivo será gerado diferente, e passarei a ter um novo modelo de teste.