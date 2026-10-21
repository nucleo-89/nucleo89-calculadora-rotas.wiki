# NÚCLEO 89 --- Documentação Completa

**Calculadora Operacional de Rotas • Versão 4**

-   Aplicativo: https://nucleo-89.github.io/nucleo89-calculadora-rotas/
-   Repositório: https://github.com/nucleo-89/nucleo89-calculadora-rotas

> Esta documentação descreve a interface v4 analisada no código-fonte.
> Confira os campos da versão publicada, pois funcionalidades e valores
> padrão podem mudar.

## Índice

-   [Apresentação](#apresentao)
-   [Acesso e organização da
    interface](#acesso-e-organizao-da-interface)
-   [Como preencher uma rota ---
    Identificação](#como-preencher-uma-rota-identificao)
-   [Distância, tempo e pagamento](#distncia-tempo-e-pagamento)
-   [Entregas e produtividade](#entregas-e-produtividade)
-   [Combustível](#combustvel)
-   [Desgaste e demais custos do
    veículo](#desgaste-e-demais-custos-do-veculo)
-   [Detalhes para relatório](#detalhes-para-relatrio)
-   [Indicadores e fórmulas](#indicadores-e-frmulas)
-   [Como interpretar os resultados](#-como-interpretar-os-resultados)
-   [Avisos automáticos e
    conferências](#-avisos-automticos-e-conferncias)
-   [Histórico local: salvar, carregar e
    excluir](#-histrico-local-salvar-carregar-e-excluir)
-   [Backup e restauração JSON](#-backup-e-restaurao-json)
-   [Exportações e relatórios](#-exportaes-e-relatrios)
-   [Painel de Ganhos](#-painel-de-ganhos)
-   [Privacidade, armazenamento e boas
    práticas](#-privacidade-armazenamento-e-boas-prticas)
-   [Limites importantes](#-limites-importantes)
-   [Perguntas frequentes e solução de
    problemas](#-perguntas-frequentes-e-soluo-de-problemas)
-   [Sugestão de organização da Wiki do
    GitHub](#-sugesto-de-organizao-da-wiki-do-github)

## 1. Apresentação

O NÚCLEO 89 é uma calculadora operacional para registrar rotas de
entrega, estimar custos do veículo e acompanhar indicadores de
produtividade. Foi pensado para entregadores que precisam olhar além do
valor bruto recebido e entender quanto uma rota pode deixar depois dos
custos informados.

A ferramenta funciona no navegador e foi projetada para uso local. O
histórico é armazenado no perfil do navegador/dispositivo; os registros
não são enviados a um servidor externo pela lógica da calculadora. Por
isso, o usuário deve manter backups regulares.

Esta documentação descreve a interface v4 analisada no código-fonte.
Valores padrão e opções podem mudar em versões futuras; confira sempre
os campos que aparecem na versão instalada.

## 2. Acesso e organização da interface

Aplicativo publicado:
https://nucleo-89.github.io/nucleo89-calculadora-rotas/

Repositório do projeto:
https://github.com/nucleo-89/nucleo89-calculadora-rotas

A interface possui duas abas principais: "Calculadora Operacional" e
"Painel de Ganhos". A primeira serve para preencher, calcular, revisar,
salvar e exportar uma rota individual. A segunda consolida rotas que já
foram salvas no histórico local.

O aplicativo pode ser instalado como PWA quando o navegador e o
dispositivo oferecem suporte. A instalação cria um atalho e pode
facilitar o acesso, mas não substitui o backup dos dados.

## 3. Como preencher uma rota --- Identificação

### Data da rota

Data à qual o trabalho deve ser atribuído. O aplicativo preenche a data
local atual quando o campo está vazio.

### Plataforma / empresa

Nome da plataforma, contratante ou operação, por exemplo Mercado Envios
Extra, Shopee, Amazon ou operação própria. Ajuda a comparar rotas de
origens diferentes.

### Identificação / código da rota

Código exibido pela plataforma ou uma identificação criada pelo
motorista. É útil para localizar e comparar o registro depois.

### Motorista

Campo opcional para identificar quem realizou a rota, especialmente se o
mesmo dispositivo for usado para registrar trabalhos de mais de uma
pessoa.

### Veículo

Identificação do veículo utilizado. Pode incluir modelo, motorização ou
placa parcial, se isso for útil. Evite registrar dados pessoais
desnecessários.

### Observações gerais

Anotações livres sobre contexto que ajude a interpretar os números:
chuva, trânsito, espera, dificuldade de acesso, falha no aplicativo,
desvio ou outro fato relevante.

## 4. Distância, tempo e pagamento

### Hodômetro inicial (km)

Leitura do odômetro no começo da operação. Opcional, mas útil para
conferir a distância real percorrida.

### Hodômetro final (km)

Leitura do odômetro ao terminar. Se os dois hodômetros estiverem
preenchidos e o final for maior ou igual ao inicial, a distância é
calculada como final menos inicial e atualiza o campo de distância.

### Distância total rodada (km)

Total de quilômetros percorridos na rota, idealmente incluindo
deslocamento até o ponto de coleta, trecho de entregas, retornos e
deslocamentos relacionados ao trabalho, conforme o critério escolhido.
Se usar hodômetros, confira se a leitura representa o período que deseja
medir.

### Tempo total da rota (horas)

Duração total usada nos indicadores por hora. Informe em horas decimais:
por exemplo, 4,5 equivale a 4 horas e 30 minutos. Não digite minutos
como se fossem horas.

### Motor ligado com veículo parado (horas)

Tempo estimado em que o motor ficou ligado sem o veículo se deslocar,
como espera em fila ou parada. Esse valor é usado para estimar
combustível em marcha lenta. Não inclua tempo com motor desligado.

### Remuneração bruta da rota (R\$)

Pagamento base da rota antes dos custos cadastrados. Informe apenas o
valor que corresponde à remuneração da rota.

### Bônus / adicionais recebidos (R\$)

Valores adicionais efetivamente recebidos e relacionados à rota. O
aplicativo soma esse campo à remuneração base para formar a receita
usada nos cálculos.

### Pedágio, estacionamento e outros gastos (R\$)

Despesas reais da rota que não são calculadas por quilômetro, como
pedágio e estacionamento. Não repita aqui valores já registrados em
outro campo.

## 5. Entregas e produtividade

### Quantidade de paradas previstas

Número de paradas planejadas/previstas para a rota. É o denominador do
indicador "custo por parada prevista". Defina um critério estável para
todas as rotas.

### Quantidade de pacotes atribuídos à rota

Volume de pacotes originalmente associado à rota. O custo por pacote
atribuído divide o custo total por este número, independentemente de
quantos foram entregues.

### Pacotes entregues com sucesso

Quantidade de pacotes cuja entrega foi concluída com sucesso. É usada na
taxa de sucesso, pacotes entregues por hora e resultado por pacote
entregue.

### Insucessos / entregas não concluídas

Número de entregas que não foram concluídas segundo o critério adotado.
Pode incluir destinatário ausente, endereço incorreto ou acesso
impedido. Registre os motivos em detalhes quando necessário.

### Pacotes devolvidos / retornados ao ponto

Quantidade de pacotes devolvidos ou levados de volta ao ponto de apoio.
Pode se sobrepor a outras contagens conforme a operação; use um critério
claro e não some categorias sobrepostas como se fossem eventos
independentes.

### Tentativas de entrega

Número de tentativas realizadas, incluindo novas tentativas se esse for
o critério definido. Como uma mesma encomenda pode ter mais de uma
tentativa, tentativas não são necessariamente iguais a pacotes.

### Coletas / retiradas realizadas

Quantidade de coletas ou retiradas executadas durante a operação. É um
dado de contexto operacional; não altera diretamente os indicadores
financeiros principais da calculadora.

### Ocorrências registradas

Quantidade de ocorrências relevantes. Exemplos: endereço incorreto,
cliente ausente, pacote danificado ou acesso bloqueado. Descreva o
contexto na área de detalhes.

### Paradas efetivamente realizadas

Número de destinos/paradas atendidos ou tentados segundo um critério
consistente. É usado para calcular paradas por hora. Uma parada pode
envolver mais de um pacote.

### Paradas extras / não previstas

Paradas fora do planejamento original, como retorno, deslocamento
adicional ou outra exigência operacional. Use as observações para
explicar o motivo. O campo é registrado no relatório, mas não entra
diretamente na fórmula financeira atual.

## 6. Combustível

### Preço pago por litro (R\$/L)

Preço por litro efetivamente pago. Se abastecer com preços diferentes,
use uma média representativa ou faça uma estimativa coerente para a
rota.

### Consumo rodando (km/L)

Média de quilômetros por litro durante o deslocamento. Quanto maior o
valor, menor o combustível estimado para a mesma distância. Use uma
média realista para o veículo e as condições da operação.

### Consumo em marcha lenta (L/h)

Estimativa de litros consumidos por hora com o motor ligado e o veículo
parado. É multiplicado pelo tempo de marcha lenta informado.

### Outros gastos com combustível (R\$)

Despesa adicional real relacionada a combustível que não esteja
contemplada pelas estimativas de deslocamento e marcha lenta. Evite
duplicar combustível já estimado.

### Gasto real de combustível na rota (R\$)

Campo opcional de comparação. O valor real é mostrado ao lado da
estimativa e a diferença é informada, mas o gasto real não é somado
novamente ao custo total. Use-o para avaliar a qualidade da estimativa.

## 7. Desgaste e demais custos do veículo

### Manutenção e reparos (R\$/km)

Provisão média por quilômetro para manutenção e reparos. O custo
calculado é a taxa informada multiplicada pela distância da rota.

### Pneus e alinhamento (R\$/km)

Provisão média por quilômetro para pneus, alinhamento e serviços
relacionados. É multiplicada pela distância.

### Depreciação / reserva para troca (R\$/km)

Valor reservado por quilômetro para representar perda de valor e/ou
renovação futura do veículo. É uma provisão escolhida pelo usuário, não
uma avaliação automática do veículo.

### Outros custos variáveis (R\$/km)

Outros custos que variam com a distância e não estejam cobertos nos
campos anteriores. Informe uma taxa por quilômetro.

### Custos fixos rateados nesta rota (R\$)

Parcela dos custos fixos atribuída a esta rota, como parte de seguro,
licenciamento ou outros custos periódicos. O usuário deve decidir um
método coerente de rateio.

### Alimentação, telefone e outras despesas de trabalho (R\$)

Despesas de trabalho atribuídas à rota, como alimentação e dados móveis.
Preencha apenas o que deseja incluir na análise.

### INSS / impostos / contribuições atribuídos à rota (R\$)

Valor de contribuição ou tributo que o usuário decidiu alocar a esta
rota. O aplicativo não calcula automaticamente obrigação tributária,
alíquota ou regularidade fiscal.

## 8. Detalhes para relatório

### Horário de início e horário de término

Horários de relógio usados para conferir a duração. Se o término for
depois da meia-noite, a calculadora considera a virada do dia. A duração
derivada dos horários é uma conferência; o campo de horas continua sendo
a base dos indicadores por hora.

### Condição / contexto da rota

Lista de contexto: Não informado, Normal, Chuva, Trânsito intenso, Chuva
e trânsito intenso, Problemas no veículo, Problemas no aplicativo ou
Outro. Escolha a opção que melhor representa a rota.

### Detalhes dos insucessos / ocorrências

Campo de texto para explicar motivos, quantidades ou situações
específicas. Não substitui o registro numérico dos campos de
produtividade.

### Informações adicionais

Anotações complementares que não se encaixam nos demais campos.

Esses campos ajudam a transformar os números em um registro operacional
interpretável. Um relatório com contexto é mais útil do que uma lista de
valores sem explicação.

## 9. Indicadores e fórmulas

### Receita considerada

`Remuneração bruta + bônus/adicionais.`

### Combustível em movimento (litros)

`Distância (km) ÷ consumo rodando (km/L). Se o consumo informado for zero, a calculadora não estima combustível em movimento.`

### Combustível em marcha lenta (litros)

`Horas de motor ligado parado × consumo em marcha lenta (L/h).`

### Custo de combustível estimado

`(Litros em movimento + litros em marcha lenta) × preço por litro + outros gastos com combustível.`

### Custos por quilômetro

`Cada taxa (manutenção, pneus, depreciação e outros custos variáveis) × distância percorrida.`

### Custo total estimado

`Combustível estimado + custos variáveis por km + custos fixos rateados + pedágios/estacionamento/outros gastos + despesas de trabalho + contribuições/tributos informados.`

### Resultado após custos informados

`Receita considerada − custo total estimado.`

### Custo por km

`Custo total estimado ÷ quilômetros. Se a distância for zero, a interface mostra zero.`

### Resultado líquido por hora

`Resultado após custos informados ÷ horas totais, quando as horas forem maiores que zero.`

### Litros estimados totais

`Litros estimados em movimento + litros estimados em marcha lenta.`

### Custo por pacote atribuído

`Custo total estimado ÷ pacotes atribuídos, quando houver pacotes atribuídos.`

### Pacotes entregues por hora

`Pacotes entregues com sucesso ÷ horas totais.`

### Taxa de sucesso dos pacotes

`Pacotes entregues com sucesso ÷ pacotes atribuídos × 100. Pode passar de 100% se os dados de entregues excederem os atribuídos; o aplicativo sinaliza para conferência.`

### Custo por parada prevista

`Custo total estimado ÷ paradas previstas.`

### Paradas por hora

`Paradas efetivamente realizadas ÷ horas totais.`

### Percentual da receita consumido

`Custo total estimado ÷ receita considerada × 100, quando a receita for maior que zero.`

### Resultado por pacote entregue

`Resultado após custos informados ÷ pacotes entregues com sucesso.`

## 10. Como interpretar os resultados

Resultado positivo significa que a receita informada supera os custos
cadastrados. Não significa necessariamente lucro contábil: custos não
preenchidos, tempo não remunerado, obrigações, financiamento,
imprevistos e outras despesas podem não estar representados.

Resultado negativo significa que, com os números informados, os custos
estimados superam a receita. Antes de concluir, revise distância,
consumo, taxa por quilômetro, despesas fixas e possíveis duplicações.

Custo por pacote atribuído e resultado por pacote entregue respondem a
perguntas diferentes. O primeiro distribui o custo por todo o volume
recebido; o segundo distribui o saldo estimado apenas pelos pacotes
entregues com sucesso.

A taxa de sucesso é um indicador matemático, não uma nota oficial da
plataforma. Ela pode exceder 100% quando os dados de entregues superam
os pacotes atribuídos; isso não é limitado artificialmente e gera aviso
para revisar os registros.

Compare rotas com critérios consistentes. Se numa rota você contar uma
parada por endereço e em outra por pacote, os indicadores deixam de ser
comparáveis.

## 11. Avisos automáticos e conferências

A calculadora pode mostrar avisos quando: o hodômetro final é menor que
o inicial; o tempo de motor parado supera a duração total; os horários
de início/término não combinam com a duração informada; entregues
excedem pacotes atribuídos; entregues mais insucessos superam os
atribuídos; tentativas são menores que entregas; o consumo em km/L está
zerado com distância positiva; ou foi preenchido gasto real de
combustível para comparação.

Avisos não significam necessariamente que os dados estão errados. Podem
indicar diferenças de critério, tentativas repetidas, mudança de dia,
divergência da plataforma ou um campo que precisa ser conferido.

## 12. Histórico local: salvar, carregar e excluir

## 13. Preencha os campos da rota e confira os resultados.

## 14. Clique em "Salvar rota no histórico" para guardar o registro neste
    navegador/perfil.

## 15. Use a lista "Rotas salvas" para selecionar uma rota.

## 16. Clique em "Carregar selecionada" para recuperar seus dados no
    formulário.

## 17. Use "Excluir selecionada" somente quando realmente quiser remover a
    rota selecionada do histórico.

O histórico utiliza o armazenamento local do navegador. Ele não é uma
conta online e não sincroniza automaticamente entre celular e
computador. Limpar dados do site/navegador, usar outro perfil ou
desinstalar/reconfigurar o navegador pode tornar os registros
indisponíveis.

## 13. Backup e restauração JSON

O backup JSON é uma cópia dos registros do histórico em formato de
dados. Ele é diferente de um relatório CSV ou TXT: foi feito para
preservar e restaurar rotas no aplicativo.

Exportar: clique em "Exportar backup JSON" e guarde o arquivo em local
seguro, preferencialmente também fora do dispositivo.

Importar: clique em "Importar backup JSON", escolha o arquivo de backup
e aguarde a confirmação do aplicativo.

Faça backups periódicos e antes de limpar dados do navegador, trocar de
aparelho ou realizar manutenção. Se houver erro de memória ou falha de
carregamento no celular, feche o navegador/app, reinicie o dispositivo
se necessário e tente novamente com uma cópia do arquivo. Preserve o
backup original.

A importação não deve ser tratada como substituta de manter cópias
separadas. Se um backup for importante, faça uma segunda cópia antes de
importar ou alterar os dados.

## 14. Exportações e relatórios

### Exportar relatório CSV

Gera uma tabela que pode ser aberta em planilhas. Útil para filtrar,
comparar e fazer análises adicionais.

### Exportar relatório TXT

Gera um relatório textual da rota com campos e indicadores.

### Copiar resumo

Copia o resumo textual para colar em mensagens, anotações ou documentos.

### Imprimir / salvar PDF

Abre o fluxo de impressão do navegador; normalmente é possível escolher
"Salvar como PDF". O resultado depende das opções de impressão do
navegador.

### Restaurar exemplos

Recarrega os valores de exemplo da interface. Confira os dados antes de
salvar para não confundir um exemplo com uma rota real.

O CSV é um relatório de leitura/análise; o JSON é o backup destinado a
preservar e restaurar o histórico. Não use um CSV como se fosse arquivo
de backup.

## 15. Painel de Ganhos

O painel consolida as rotas salvas no histórico local. Rotas apenas
preenchidas na calculadora, mas não salvas, não entram nos totais.

### Período mensal

Seleciona o mês a analisar. Por padrão, o painel usa o mês atual.

### Considerar todo o histórico

Quando ativado, inclui todos os registros disponíveis, em vez de filtrar
apenas o mês selecionado.

Indicadores do painel: receita bruta total, custos
registrados/estimados, saldo após custos, distância, horas de rota,
entregas concluídas, saldo médio por hora e saldo médio por quilômetro.

A tabela mostra até 30 rotas mais recentes no período, mas os totais
consideram todas as rotas filtradas. O botão de atualizar recalcula os
dados; o botão de exportação gera um CSV do período/histórico
selecionado.

O painel recalcula os custos com os dados salvos. Assim como na
calculadora individual, valores não preenchidos não são presumidos, e o
saldo deve ser entendido como estimativa operacional.

## 16. Privacidade, armazenamento e boas práticas

O código analisado calcula os indicadores no navegador e usa o
armazenamento local do navegador para o histórico. Isso significa que os
dados dependem do dispositivo e do perfil em que foram registrados; não
há sincronização automática na nuvem pela lógica descrita.

Boas práticas: faça backup JSON regular; mantenha uma cópia fora do
telefone/computador; não registre informações pessoais de clientes que
não sejam necessárias; confira os valores antes de salvar; use o mesmo
critério de contagem entre rotas; atualize as provisões por km quando
sua realidade mudar.

O modo PWA/offline depende do navegador, da instalação e do cache. Uma
atualização do aplicativo pode levar algum tempo para aparecer em uma
instalação já aberta; se algo parecer desatualizado, feche e reabra o
app e verifique a versão publicada.

## 17. Limites importantes

O NÚCLEO 89 é uma ferramenta de apoio operacional. Não é sistema
contábil, fiscal, folha de pagamento ou calculadora oficial de
remuneração de plataforma. Não determina se uma rota é legalmente
rentável, nem substitui registros oficiais, notas, comprovantes ou
orientação profissional.

A qualidade do resultado depende dos dados e das provisões escolhidas. O
custo de manutenção por km, pneus, depreciação e custos fixos deve ser
revisto periodicamente. Um resultado positivo não garante que todos os
custos foram cobertos.

A calculadora não adivinha o consumo real, não verifica automaticamente
extratos de pagamento e não confirma a exatidão dos dados da plataforma.
O usuário é responsável por revisar entradas e guardar documentos de
suporte.

## 18. Perguntas frequentes e solução de problemas

### Por que minhas rotas não aparecem no outro dispositivo?

O histórico é local ao navegador/perfil. Exporte o backup JSON em um
dispositivo e importe no outro.

### Por que o custo de combustível não bate com o abastecimento?

A estimativa depende de km, consumo rodando, tempo em marcha lenta,
consumo em marcha lenta, preço por litro e outros gastos. Preencha
"gasto real" para comparar e ajuste as estimativas com base em dados
confiáveis.

### O gasto real de combustível aumenta o custo total?

Não. Ele é usado para comparação com a estimativa e não é somado
novamente, evitando duplicação.

### Por que a taxa de sucesso passa de 100%?

O número de entregues é maior que o número de pacotes atribuídos. Revise
os critérios e registros; a ferramenta não limita artificialmente o
percentual.

### O que fazer se o navegador mostrar falta de memória?

Preserve o backup JSON, feche a aplicação, tente novamente e reinicie o
dispositivo se necessário. Evite apagar dados do navegador antes de
exportar o histórico.

### O painel está vazio. Por quê?

Verifique se salvou as rotas no histórico e se o mês selecionado
corresponde às datas dos registros. Experimente "Considerar todo o
histórico".

### Posso confiar no saldo como lucro final?

Não automaticamente. É um saldo operacional estimado com os custos
cadastrados; despesas ausentes e obrigações podem alterar o resultado.

## 19. Sugestão de organização da Wiki do GitHub

A Wiki do GitHub normalmente é organizada em páginas Markdown, não como
um PDF único que se transforma automaticamente em página. O PDF pode ser
anexado/guardado como manual para leitura, mas para que a Wiki tenha
páginas navegáveis é melhor copiar o conteúdo Markdown para páginas
separadas.

Estrutura sugerida: Home; Guia de início rápido; Identificação da rota;
Distância, tempo e pagamento; Entregas e produtividade; Combustível e
custos do veículo; Indicadores e fórmulas; Histórico e backup; Painel de
Ganhos; Privacidade e solução de problemas; Limitações e
responsabilidade.

Repositório: https://github.com/nucleo-89/nucleo89-calculadora-rotas

Licença do código indicada no próprio aplicativo: MIT. Consulte o
arquivo LICENSE.txt no repositório para os termos completos. A
documentação não substitui a licença do software.