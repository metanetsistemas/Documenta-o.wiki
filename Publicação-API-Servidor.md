# Descrição
Par hospedar múltiplas APIs em um mesmo servidor IIS (Internet Information Services), você pode utilizar portas diferentes para cada API. Isso é feito durante a configuração de cada site no IIS, onde você associa cada site a uma porta específica.

- Sempre Adicionar o redirecionamento http na porta 80 e colocar a porta localhost como desejar 81,82,83... etc.
- Sempre adicionar o redirecionamento https na porta 443

Aqui estão os passos básicos para configurar múltiplas APIs no IIS utilizando portas diferentes:

1. ### Adicionar um Novo Site no IIS:
* Abra o Gerenciador do IIS.
* Clique com o botão direito em "Sites" e selecione "Adicionar Site...".
* Preencha as informações do site, como o nome do site, caminho físico para os arquivos da API e o nome do host (DNS).
* Na seção "Binding", você pode especificar a porta que deseja utilizar para essa API (por exemplo, 5000).
2. ### Configurar a Porta:
* Na janela de bindings, adicione uma nova binding ou edite uma existente para especificar a porta desejada.
* Certifique-se de que a porta especificada não esteja em uso por outro site no IIS.
3. ### Repetir o Processo para Outras APIs:
* Para cada API adicional, repita o processo acima, especificando uma porta diferente (por exemplo, 5001, 5002, 5003, etc.).
4. ### Configurar o Firewall e Roteamento:
* Certifique-se de que as portas utilizadas estejam abertas no firewall do servidor.
* Se necessário, configure o roteamento de DNS para direcionar os nomes de host (DNS) corretos para o servidor e porta apropriados.
## Exemplo de Configuração de Binding:
Para adicionar um site com uma porta específica:
* Nome do site: API1
* Caminho físico: C:\inetpub\wwwroot\API1
* Nome do host: api1.seudominio.com
* Porta: 5000

Para adicionar outro site:
* Nome do site: API2
* Caminho físico: C:\inetpub\wwwroot\API2
* Nome do host: api2.seudominio.com
* Porta: 5001

Essa configuração permite que cada API seja acessada através de seu próprio nome de host e porta específica, por exemplo:
* `http://api1.seudominio.com:5000`
* `http://api2.seudominio.com:5001`

Lembre-se de que, se você estiver utilizando certificados SSL (HTTPS), cada site também precisará de seu próprio certificado ou você precisará configurar um certificado wildcard que cubra todos os subdomínios.

# Problemas Conhecidos
Poderá enfrentar alguns problemas caso o mesmo servidor tenha mais de uma aplicação e com o mesmo fonte, um exemplo é duas publicações onde uma é homologação e a outra é produção.

## HTTP ERROR 500.35 - ASP.NET
O erro "HTTP Error 500.35 - ASP.NET Core does not support multiple apps in the same app pool" indica que você está tentando hospedar múltiplas aplicações ASP.NET Core no mesmo Pool de Aplicativos no IIS, o que não é suportado. Cada aplicação ASP.NET Core deve ter seu próprio Pool de Aplicativos.

## Solução
Para resolver este problema, você precisa criar pools de aplicativos separados para cada aplicação ASP.NET Core e configurar cada site no IIS para usar o seu próprio pool de aplicativos.

Aqui estão os passos detalhados para configurar isso corretamente:

### 1. Criar Novos Pools de Aplicativos
* Abra o Gerenciador do IIS:
* Inicie o Gerenciador do IIS (Internet Information Services Manager).
### 2. Adicionar um Novo Pool de Aplicativos:
* No painel de navegação à esquerda, clique com o botão direito em "Application Pools" e selecione "Add Application Pool...".
* Dê um nome ao novo pool de aplicativos, por exemplo, "AppPool1" para a primeira aplicação.
* Selecione a versão correta do .NET CLR. Para ASP.NET Core, geralmente você pode selecionar "No Managed Code" porque o runtime do ASP.NET Core é autossuficiente.

### 3. Repita o Processo para Outras Aplicações:
* Crie um pool de aplicativos separado para cada aplicação, por exemplo, "AppPool2" para a segunda aplicação

### 4. Associar Cada Aplicação ao Seu Próprio Pool de Aplicativos
* Selecionar o Site no IIS:
* No Gerenciador do IIS, expanda o nó do servidor e selecione "Sites".
* Selecione o site que corresponde à primeira aplicação.

### 5. Associar o Site ao Pool de Aplicativos:
* Clique com o botão direito no site e selecione "Manage Website" -> "Advanced Settings...".
* Na janela de configurações avançadas, em "General", localize a configuração "Application Pool" e selecione o pool de aplicativos que você criou, por exemplo, "AppPool1".

### 6. Repita o Processo para Outras Aplicações:
* Associe cada site ao seu próprio pool de aplicativos correspondente, por exemplo, "AppPool2" para o segundo site.

### 7. Verificar Configurações de Bindings
* Certifique-se de que cada site tem bindings configurados corretamente para diferentes portas ou nomes de host (DNS).

### 8. Editar Bindings:
* No Gerenciador do IIS, selecione o site e clique em "Bindings..." no painel de ações à direita.
* Adicione ou edite o binding para especificar a porta ou o nome do host (DNS) para a aplicação.

# Resumo
Crie um pool de aplicativos separado para cada aplicação no IIS.
Associe cada site ao seu próprio pool de aplicativos.
Verifique e configure os bindings corretamente para diferentes portas ou nomes de host (DNS).
Certifique-se de que cada aplicação tem um web.config correto.
Ao seguir essas etapas, você deve resolver o erro "HTTP Error 500.35" e garantir que cada aplicação ASP.NET Core no IIS seja executada em seu próprio pool de aplicativos sem conflitos. Se precisar de mais assistência, sinta-se à vontade para perguntar!