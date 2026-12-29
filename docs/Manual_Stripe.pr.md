



# Stripe
  
Módulo para enviar registros ao Rocketbot Orchestrator e alertas para os e-mails configurados no processo.  

*Read this in other languages: [English](Manual_Stripe.md), [Português](Manual_Stripe.pr.md), [Español](Manual_Stripe.es.md)*
  
![banner](imgs/Banner_Stripe.png)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  


## Descrição do comando

### Acesso
  
Insira o ID de cliente do novo token e o segredo do cliente para obter o token de acesso
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do cliente do novo token||ID|
|Tempo de espera opcional (segundos)|Tempo máximo de espera pela resposta do Stripe, em segundos. Padrão 60 segundos.|60|

### Criar Fatura
  
Cria uma fatura para o cliente
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Dias até o vencimento|Dias que o cliente tem para pagar a fatura|1-1-2030|

### Enviar fatura
  
Enviar fatura ao cliente
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |

### Adicionar item
  
Adicionar um item à fatura
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Nome do item|Nome do item que será adicionado à fatura|item 1|
|Preço|Preço do item que será adicionado à fatura|200|
|Quantidade|Quantidade do item que será adicionado à fatura|5|
|Moeda|Moeda da fatura|currency|

### Adicionar cliente
  
Adicionar um destinatário à fatura
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Nome do cliente|Nome do cliente que será adicionado à fatura|John Doe|
|Email|Email do cliente que será adicionado à fatura|johndoe@mail.com|
|Endereço 1|Endereço 1 do cliente|Av. Evergreen|
|Endereço 2|Endereço 2 do cliente|742|
|Cidade|Cidade do cliente|Springfield|
|País|País do cliente|Estados Unidos|
|Estado|Estado do cliente|Oregon|
|Código postal|Código postal do cliente|1234|
|Telefone|Telefone do cliente|4155550123|
