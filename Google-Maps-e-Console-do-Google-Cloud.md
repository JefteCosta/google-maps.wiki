A Plataforma Google Maps é gerenciada no console do Google Cloud, que é usado para todos os serviços do Google Cloud. Usando o console do Google Cloud, você pode realizar diversas tarefas fundamentais para entender e aproveitar melhor as APIs fornecidas.

O console do Google Cloud pode fazer tudo a seguir e muito mais:

- Crie um projeto para hospedar APIs
- Ative uma API para torná-la acessível aos desenvolvedores
- Crie uma chave de API para dar acesso aos serviços
- Restrinja a API para garantir que uma chave de API tenha acesso apenas às APIs corretas
- Veja o uso de uma API específica
- Restringir a cota de uma API
- Associar um projeto a uma conta de faturamento
- Visualize o faturamento de APIs específicas em uma conta e observe suas tendências

## Noções básicas sobre projetos e contas de cobrança
Antes de acessar qualquer uma das APIs da Plataforma Google Maps, você deve ter um projeto para gerenciar serviços, credenciais, faturamento, APIs e SDKs. Um projeto é criado na primeira vez que você acessa o console do Google Cloud.

Para implantar seus aplicativos, primeiro você deve ativar o faturamento. Sua conta não será cobrada se você permanecer dentro da sua cota mensal. Se o seu aplicativo precisar de recursos que excedam a cota mensal, você será cobrado pelo uso adicional.

Se você tiver uma conta de faturamento ao criar um projeto do Google Cloud, o faturamento será ativado automaticamente nesse projeto.

Você pode ter vários projetos vinculados a uma única conta de faturamento. Você pode usar a página Faturamento do console do Google Cloud para visualizar o uso total e o detalhamento dos custos de cada projeto.

Deve-se observar que os descontos são concedidos no nível da conta de faturamento e não no nível do projeto. Assim, todo o uso que você tiver em uma conta será totalizado e descontado adequadamente para aquele mês no nível de faturamento.

Você pode obter mais detalhes sobre o projeto e faturamento no seguinte local: [Visão geral de relatórios e monitoramento | Plataforma Google Maps(abre em uma nova aba)](https://developers.google.com/maps/reporting-and-monitoring/overview#billing).

## Acessando a Consola

A primeira tarefa a ser realizada antes de poder usar qualquer um dos serviços da Plataforma Google Maps é obter acesso ao [console do Google Cloud(abre em uma nova aba)](https://console.cloud.google.com/). 

[(abre em uma nova aba)](https://console.cloud.google.com/)Se esta for a primeira vez que o console do Google Cloud é acessado, o usuário poderá ser solicitado a configurar uma conta de faturamento e anexá-la ao projeto.

Nota:  Não é possível abrir uma conta online sem cartão de crédito para garantir a conformidade e combater fraudes.

[(abre em uma nova aba)](https://console.cloud.google.com/)Veja como criar um projeto do Google Cloud e anexar uma conta de faturamento a ele.
## Video Como criar e anexar uma conta de faturamento a um projeto Google Cloud Platform
### Transcrição do video

* 0:00 - Antes de começar a usar a Plataforma Google Maps,
* 0:03 - você precisa criar um projeto na Plataforma Google Cloud
* 0:05 - e anexar uma conta de faturamento a ele.
* 0:07 - Neste vídeo, mostraremos como fazer essa configuração inicial.
* 0:11 - Se já tem um projeto e uma conta de faturamento,
* 0:13 - confira nossos outros vídeos sobre como usar a Plataforma Google Maps,
* 0:16 - seguindo os links na descrição abaixo.
* 0:19 - Ok, vamos começar. Create a billing account
* 0:22 - A primeira coisa a fazer é criar uma conta de faturamento
* 0:24 - que possamos anexar aos nossos projetos.
* 0:27 - Para isso, vamos acessar o console da Plataforma Google Cloud.
* 0:32 - Selecione o botão de menu no canto superior esquerdo da página
* 0:34 - e vá para Faturamento.
* 0:37 - Se for a primeira conta de faturamento que estiver configurando,
* 0:39 - verá um botão Adicionar conta de faturamento.
* 0:43 - Vá em frente e clique nele.
* 0:45 - Você será direcionado automaticamente
* 0:46 - à página de inscrição de avaliação grátis da Plataforma Google Cloud.
* 0:50 - Todos os novos usuários da Plataforma Google Cloud
* 0:52 - recebem uma avaliação gratuita que inclui um crédito de US$300
* 0:55 - que pode ser usado em qualquer produto da Plataforma Google Cloud,
* 0:59 - incluindo a Plataforma Google Maps.
* 1:02 - Para iniciar seu teste gratuito, basta preencher o formulário.
* 1:05 - Selecione seu país, analise
* 1:07 - e aceite os Termos de Serviço para avaliação gratuita,
* 1:09 - e clique em Concordar e Continuar.
* 1:12 - Depois, forneça suas informações e clique em Iniciar meu teste gratuito.
* 1:17 - Para criar uma conta de faturamento, é preciso um cartão de crédito válido,
* 1:20 - mas você não será cobrado pelo uso acima do seu crédito de teste de US$300
* 1:24 - até atualizar sua conta
* 1:26 - para uma conta padrão da Plataforma Google Cloud.
* 1:29 - Para isso, você pode clicar no botão Atualizar a qualquer momento.
* 1:35 - Observe que enquanto estiver usando uma conta de teste,
* 1:37 - seu acesso à Plataforma Google Cloud será interrompido
* 1:40 - quando acabar seu crédito de teste de US$ 300. Add additional billing accounts
* 1:45 - Se já tem uma conta de faturamento configurada,
* 1:47 - também pode adicionar contas de faturamento adicionais.
* 1:50 - Isso pode ser útil se tiver várias fontes de pagamento
* 1:52 - que queira usar para diferentes projetos.
* 1:55 - Para isso, vá para a seção de faturamento, como fizemos anteriormente.
* 1:59 - Certifique-se de que Gerenciar contas de faturamento
* 2:01 - esteja selecionado na parte superior da página.
* 2:04 - Você verá uma lista das contas de faturamento atuais
* 2:06 - e um botão com a opção Criar conta.
* 2:09 - Agora que a conta de faturamento está configurada,
* 2:11 - vamos criar nosso primeiro projeto.
* 2:15 - Se estiver começando da página Gerenciar contas de faturamento,
* 2:17 - clique no menu no canto superior esquerdo da página
* 2:20 - e clique em Página inicial.
* 2:22 - Para criar um projeto novo,
* 2:24 - clique na lista suspensa de projetos na parte superior da tela
* 2:27 - e clique em Novo Projeto.
* 2:29 - Agora, insira um nome de projeto
* 2:31 - e edite ou mantenha a ID do projeto padrão.
* 2:35 - O nome do projeto pode ser editado a qualquer momento,
* 2:37 - mas saiba que a ID do projeto não poderá ser alterada
* 2:40 - depois que o projeto for criado,
* 2:42 - então certifique-se de escolher uma ID que queira usar durante todo o projeto.
* 2:48 - Depois, selecione uma conta de faturamento para o projeto.
* 2:51 - Todos os custos de uso de produtos da Plataforma Google Cloud,
* 2:54 - incluindo a Plataforma Google Maps,
* 2:56 - serão cobrados nesta conta de faturamento.
* 2:59 - Se você tiver só uma conta de faturamento criada,
* 3:01 - não verá essa opção.
* 3:04 - Se você tem uma organização à qual deseje vincular seu projeto,
* 3:07 - selecione uma em Localização.
* 3:09 - Caso contrário, deixe-o definido como Sem organização.
* 3:13 - Por fim, clique em Criar.
* 3:19 - E isso é tudo.
* 3:20 - Agora está pronto para usar a Plataforma Google Maps.
* 3:23 - A próxima etapa é ativar APIs e SDKs da Plataforma Google Maps para seu projeto.
* 3:28 - Para saber como fazer isso, confira nosso próximo vídeo,
* 3:30 - seguindo o link na descrição abaixo.
* 3:33 - Se gostou deste vídeo, curta e se inscreva para mais conteúdos como este.
* 3:37 - Obrigado por assistir e feliz mapeamento!
* 3:40 - Crie ótimas experiências baseadas em locais

O console do Google Cloud contém todas as funções para gerenciar todos os serviços em nuvem. Isso lhe dá acesso a uma variedade de serviços fornecidos pelo Google Cloud.

Para o Google Maps, você deve se concentrar nas áreas que permitem a adição de novos serviços, monitoramento de uso e capacidade de criação de chaves de API.


Entenda como obter acesso fácil à Plataforma Google Maps no console do Google Cloud.
## Video Dica Rápida: Encontre a Plataforma Google Maps no Console do Google Cloud
### Transcrição do video
* 0:02 - Oi!
* 0:03 - Você evita visitar certos lugares
* 0:05 - porque é fácil se perder por lá?
* 0:07 - Quando estou perdida no mundo físico um mapa sempre ajuda.
* 0:10 - Mas hoje, vou mostrar como fixadores podem ajudá-lo
* 0:12 - quando se perder on-line.
Google Cloud Console
* 0:14 - Quando criar com a Plataforma Google Maps,
* 0:16 - vai visitar o Console do Google Cloud
* 0:18 - para gerenciar projetos, obter chaves de API,
* 0:20 - e conferir os relatórios de uso e faturamento.
* 0:22 - Mas como o Console do Cloud é usado para tudo na Plataforma Google Cloud,
* 0:27 - pode ser difícil de encontrar a Plataforma Google Maps.
Navigation Menu
* 0:30 - Quando estiver no Console do Cloud,
* 0:32 - poderá clicar no menu de navegação no canto superior esquerdo
* 0:34 - para exibir uma lista de outras áreas para visitar.
* 0:36 - Vai notar que a Plataforma Google Cloud oferece tantos serviços
* 0:40 - que a Plataforma Google Maps está lá embaixo.
* 0:44 - Depois de encontrá-la, eu quero fixá-la
* 0:46 - para que na próxima vez a Plataforma Google Maps apareça no topo
* 0:49 - e seja fácil de encontrar.
* 0:51 - Isso também funciona para outras partes do Console do Cloud
* 0:53 - que sejam importantes para você,
* 0:54 - como Faturamento ou Identidade e Gerenciamento de Acesso.
Conclusion
* 0:58 - Espero que isso lhe ajude a encontrar o que precisa,
* 1:00 - para que possa fazer as coisas com rapidez e seguir com o seu dia.
* 1:03 - Coloquei um link para o Console do Cloud na descrição,
* 1:06 - assim como de alguns vídeos sobre tarefas comuns
* 1:08 - para o gerenciamento de projetos da Plataforma Google Maps
* 1:10 - no Console do Cloud, então não deixe de conferi-los abaixo.
* 1:14 - Obrigada por assistir e bom mapeamento!
Outtakes
* 1:21 - Eu sempre me preocupo em fazer barulho demais
* 1:23 - quando derrubo.
* 1:25 - Um mapa me ajuda, mas hoje vou mostrar...
* 1:31 - Podemos fazer mais uma vez?
* 1:33 - Sim.
* 1:34 - Desculpe.
* 1:36 - Quando estou no mundo físico, um mapa me ajuda.
* 1:39 - Mas hoje, vou mostrar como fixadores podem ajudá-lo
* 1:42 - quando se perder on-line.

A visualização do console do Google Cloud para a Plataforma Google Maps é semelhante à mostrada na imagem.

Você pode ver na visualização do console do Google Cloud para o Google Maps que há uma série de funções principais que o serviço oferece:

- Habilite as APIs

- Proteja chaves de API e crie credenciais de acesso
- Identifique padrões de uso e gerencie cotas

- Acesse o suporte e arquive casos para cobrir problemas

- Use a Biblioteca de Soluções para lançar experiências personalizadas sem desenvolvimento

- Gestão de Mapas e Dados

## Habilitando as APIs

Para usar a Plataforma Google Maps, você precisa ativar as APIs ou SDKs que planeja usar com o projeto. Alguns projetos precisarão de várias APIs habilitadas para obter acesso às necessidades da solução.

Os desenvolvedores também podem usar o seletor de API para ajudá-los a entender as APIs específicas que podem ser usadas para um caso de uso específico. O seletor de API também fornece links rápidos para a documentação para ajudar a entender melhor as APIs. 

Você pode obter acesso a esta ferramenta no seguinte local: [API Picker | Plataforma Google Maps(abre em uma nova aba)](https://developers.google.com/maps/documentation/api-picker).

Agora você pode habilitar manualmente uma API para seus projetos. Basta acessar a página da biblioteca da API do Google Maps no console do Google Cloud e selecionar e ativar a API desejada.
## Video Como Habilitar as APIs e os SDKs da Plataforma Google Maps
### Transcrição do video
* 0:00 - A Plataforma Google Maps fornece um conjunto de APIs e osSDKs
* 0:03 - que permitem que você use os dados do Google Maps, Locais e Rotas
* 0:07 - em seus apps e sites.
* 0:09 - Para iniciar, a primeira coisa que você precisará fazer é habilitar as ferramentas
* 0:12 - que correspondam a sua plataforma de desenvolvimento,
* 0:14 - e incluir as características que você quer acessar.
* 0:17 - Por exemplo, se você é um desenvolvedor Android,
* 0:19 - você provavelmente habilitará o SDK do Maps para Android
* 0:22 - e o SDK do Places para Android.
* 0:24 - Você pode habilitar as APIs e os SDKs da Plataforma Google Maps
* 0:27 - no seu projeto da Plataforma Google Cloud.
* 0:30 - Vamos dar uma olhada em como isso é feito em quatro passos.
* 0:34 - Primeiro, vá para o console da Plataforma Google Cloud.
* 0:37 - Certifique-se de estar com o projeto certo selecionado no topo da página.
* 0:42 - Em seguida, selecione o botão de menu no canto superior esquerdo da página.
* 0:45 - Encontre a opção Google Maps.
* 0:48 - Passe o mouse sobre isso e selecione APIs.
* 0:51 - Se você nunca ativou uma API,
* 0:53 - verá todas as APIs e os SDKs disponíveis da Plataforma Google Maps listadas.
* 0:59 - Vamos ativar a API Places.
* 1:03 - Na página da API Places, você verá uma visão geral da API,
* 1:06 - verá informações de preço, e links para documentação e suporte.
* 1:11 - Ative a API clicando no botão ATIVAR
* 1:14 - localizado logo abaixo de seu nome.
* 1:17 - Para verificar se a API Places está ativada
* 1:20 - volte para a página de APIs.
* 1:23 - Agora deve vê-la lista de APIs Ativadas.
* 1:27 - APIs Ativadas são as APIs e os SDKs que você já ativou.
* 1:32 - Você pode visualizar algumas métricas básicas de uso aqui,
* 1:34 - tais como o número de requisições, erros, e latência média.
* 1:39 - APIs Adicionais são aquelas que você ainda não ativou.
* 1:42 - Quando uma API está ativada você pode usar esse serviço.
* 1:46 - Você verá informações adicionais sobre seu uso para a API ou o SDK
* 1:49 - na página de Visão Geral e Métricas no console.
* 1:53 - Você pode desativar uma API a qualquer tempo retornando para a página de APIs,
* 1:57 - clicando na que você quer desativar na lista de APIs Ativadas,
* 2:01 - e então clicando em DESATIVAR no lado direito do nome da API.
* 2:08 - Agora que ativou as APIs e os SDKs certos para o seu projeto,
* 2:12 - o próximo passo é criar e restringir uma chave de API.
* 2:16 - Siga o link abaixo para assistir nosso próximo vídeo
* 2:18 - que lhe guiará neste processo.
* 2:20 - Se gostou desse vídeo, curta e se inscreva
* 2:23 - para mais conteúdo como esse.
* 2:25 - Obrigada por assistir e tenha um feliz mapeamento.

## Criando e protegendo chaves de API


Para usar qualquer uma das APIs e SDKs da Plataforma Google Maps, você precisa de uma chave de API. As chaves de API ajudam o Google a rastrear quais projetos estão usando quais APIs e com que frequência, garantindo faturamento e gerenciamento de recursos precisos. Para evitar acesso não autorizado ou gastos excessivos acidentais, você pode restringir quais APIs são acessíveis a chaves de API específicas em seu projeto. Você também pode gerenciar quem tem acesso às chaves de API para proteger os dados e recursos do seu projeto.

Veja como gerar e restringir chaves de API para uso com a Plataforma Google Maps.
## video Como gerar e restringir chaves de API para a Plataforma Google Maps
### Transcrição do video
* 0:01 - Todas as APIs e SDKs da Plataforma Google Maps
* 0:03 - exigem que uma chave de API válida seja enviada com todas as solicitações.
* 0:07 - Uma chave de API é uma string única
* 0:09 - que permite que o Google identifique quem solicita acesso à plataforma
* 0:12 - e verifique se tem permissão para isso.
* 0:15 - A chave de API também informa à Plataforma
* 0:18 - qual projeto deve ser cobrado pelo uso.
* 0:22 - Uma chave de API pode ter restrições para limitar como ela será usada.
* 0:26 - A restrição de chaves de API é opcional, mas muito recomendada,
* 0:29 - pois ajuda a manter sua conta segura
* 0:31 - e evita o uso acidental ou mal-intencionado do seu projeto.
* 0:34 - Neste vídeo, você vai aprender como gerar e restringir uma chave de API.
* 0:38 - Vamos começar gerando uma nova chave de API.
* 0:41 - Se você já tem uma chave de API no seu projeto,
* 0:43 - avance o vídeo para ver como restringir a chave.
* 0:46 - Criando uma chave de API
* 0:49 - Comece acessando o console da Plataforma Google Maps.
* 0:52 - Selecione o projeto para o qual você quer gerar ou restringir uma chave de API.
* 0:57 - Selecione o botão do menu no canto superior esquerdo da página.
* 1:01 - Passe o cursor sobre APIs e serviços e selecione Credenciais.
* 1:05 - Em seguida, clique no botão Criar credenciais
* 1:08 - e selecione chave de API no menu suspenso.
* 1:11 - Aparecerá uma janela mostrando a sua nova chave de API.
* 1:15 - Ela também vai aparecer na lista de chaves de API na página.
* 1:19 - Por padrão, sua chave terá um nome,
* 1:21 - mas você pode renomeá-la e ajustar as restrições a qualquer hora,
* 1:24 - clicando no ícone de edição ao lado dela.
* 1:27 - Agora que já criamos a chave, vamos ver como restringi-la.
* 1:31 - Clique no ícone de edição ao lado da chave
* 1:34 - para abrir a página Restringir e renomear a chave de API.
* 1:38 - Há dois tipos de restrição de chave:
* 1:40 - restrições de aplicativo e de API.
* 1:43 - Primeiro, vamos falar sobre as restrições de aplicativo.
* 1:46 - Há quatro restrições de aplicativo:
* 1:48 - Referenciadores HTTP, endereços IP, apps Android e apps iOS.
* 1:54 - Como só é possível definir um tipo de restrição de aplicativo por chave,
* 1:57 - você deve escolher a restrição
* 1:59 - com base no projeto e necessidades de desenvolvimento.
* 2:02 - Se necessário, você pode criar várias chaves de API,
* 2:04 - cada uma com um tipo de restrição de aplicativo.
* 2:07 - Essa é uma visão geral de como você pode usá-las.
* 2:11 - As restrições de referenciadores HTTP são para chaves de API
* 2:14 - usadas para fazer solicitações a partir de um site ou aplicativo na Web.
* 2:18 - Por exemplo, se você adicionar emilysdonuts.com,
* 2:21 - permitirá apenas solicitações originadas em emilysdonuts.com,
* 2:24 - mas se você adicionar emilysdonuts.com/mymaps,
* 2:28 - permitirá apenas solicitações originadas nesse subdomínio.
* 2:32 - As restrições de referenciadores HTTP também aceitam caracteres curinga.
* 2:36 - Por exemplo, emilysdonuts.com/*
* 2:39 - permite solicitações de qualquer caminho em emilysdonuts.com,
* 2:43 - como emilysdonuts.com/specials,
* 2:46 - e *.emilysdonuts.com permite solicitações de qualquer subdomínio,
* 2:50 - como login.emilysdonuts.com.
* 2:53 - Se o seu domínio usa tanto HTTP como HTTPS,
* 2:57 - você precisa adicioná-los separadamente.
* 3:00 - Restrições de endereços IP permitem chamadas de endereços IP específicos.
* 3:04 - Isso pode ser muito útil para desenvolvedores de back-end
* 3:07 - que acessam a Plataforma Google Maps a partir de servidores específicos.
* 3:11 - Restrições de apps Android só permitem chamadas
* 3:14 - originadas em aplicativos Android.
* 3:16 - Para essa opção,
* 3:17 - é preciso especificar o nome do pacote e o certificado de assinatura SHA-1
* 3:21 - para atender apenas solicitações de apps Android específicos.
* 3:26 - Restrições de apps iOS só permitem chamadas
* 3:28 - originadas em aplicativos iOS.
* 3:31 - Especifique, ao menos, um identificador de pacote do iOS
* 3:34 - para adicionar essa restrição.
* 3:37 - Agora vamos ver as restrições de API.
* 3:40 - Restrições de API permitem especificar
* 3:42 - as APIs que podem ser chamadas com a chave.
* 3:46 - Para adicionar restrições de API, primeiro clique em Restringir chave.
* 3:49 - Em seguida, no menu suspenso Selecionar APIs
* 3:52 - clique em todas as APIs que poderão ser acessadas com essa chave.
* 3:57 - Você pode adicionar restrições de API em conjunto com restrições de aplicativo.
* 4:01 - Quando terminar de definir as restrições da chave, clique em Salvar.
* 4:05 - Pode demorar até cinco minutos
* 4:06 - para que as restrições sejam totalmente ativadas.
* 4:10 - Agora que você restringiu a chave de API,
* 4:12 - está tudo pronto para usar a Plataforma Google Maps.
* 4:15 - Para sabe como usar a plataforma,
* 4:16 - siga os links abaixo para a documentação e alguns dos nossos tutoriais.
* 4:20 - Se gostou desse vídeo,
* 4:22 - curta e se inscreva para mais conteúdos como esse.
* 4:24 - Obrigada e divirta-se com os mapas.
* 4:27 - Crie fantásticas experiências baseadas em localização

Existem outras medidas de segurança que você pode querer tomar com as APIs, como restringir os usuários que podem ativar e desativar as APIs ou criar chaves.

O link a seguir fornece uma visão geral de todas as práticas recomendadas que devem ser seguidas com chaves de API: [Práticas recomendadas de segurança de API | Plataforma Google Maps(abre em uma nova aba)](https://developers.google.com/maps/api-security-best-practices#rec-best-practices).

Você também deve considerar quais usuários podem modificar, excluir ou criar novas chaves de API. Certifique-se de que apenas as pessoas autorizadas a criar e gerenciar chaves para APIs tenham os direitos para fazê-lo (funções de editores ou proprietários no console do Google Cloud), e que outras pessoas tenham recebido apenas a chave de API ou não consigam removê-la ou modificá-los. Se uma chave de API for excluída ou os serviços associados a ela forem removidos, os aplicativos poderão parar de funcionar e poderá ser difícil recuperar as chaves.

Você pode acessar Excluir chaves de API não utilizadas | Melhores práticas de segurança de API | Site da Plataforma Google Maps  na página Recursos. 

## Assinaturas digitais

Algumas APIs podem ter outros métodos para protegê-las. As APIs estáticas de mapas e do Street View também devem usar assinaturas digitais para restringir a chamada ao serviço apenas aos URLs codificados na assinatura digital. Isso limita a chance de alguém pegar a chave de API gerada e usá-la em seu próprio site.

Você pode acessar Usar uma assinatura digital | API estática do Street View | Documentação do Google para desenvolvedores  na página Recursos.

## Métricas de uso e cotas
Depois que as APIs forem habilitadas e usadas em uma solução, o uso começará a ser mostrado no painel. O uso dessas ferramentas para relatar e monitorar o uso permitirá que quaisquer anomalias sejam detectadas, como erros ou picos de uso. 

Várias ferramentas podem ser usadas para fazer isso, presentes no console do Google Cloud:

Os relatórios são um conjunto de relatórios visuais predefinidos que permitem ver facilmente o uso básico da API, cotas e informações de faturamento no console do Google Cloud. Você pode determinar rapidamente o número de chamadas de API, ver o quão perto está de atingir as cotas de uso de API e monitorar o uso de faturamento ao longo do tempo.

Eles são acessados ​​na opção Métricas na seção Plataforma Maps do console do Google Cloud, e você pode configurar as visualizações para terem vários elementos diferentes em vários períodos de tempo.

Você também pode encontrar mais relatórios e a capacidade de processar e exportar seus parâmetros de uso na seção Faturamento do Google Cloud. Os relatórios de faturamento do console do Google Cloud fornecem informações de faturamento e custos relacionados ao projeto selecionado.

Obtenha visibilidade das tendências de custos atuais e dos custos previstos com relatórios de faturamento.
## Video Gain visibility into your cloud costs with Google Cloud cost management tools
### Trasncrição do video
* 0:00 - [Music]
* 0:06 - gain visibility into your cloud costs
* 0:09 - with Google cloud cost management tools
* 0:11 - Google cloud billing reports provide
* 0:13 - visibility into your current cost trends
* 0:15 - and forecasted cost billing reports help
* 0:18 - you answer fundamental cost questions
* 0:19 - including how much am i spending what
* 0:22 - are my cost trends what are my cost
* 0:24 - drivers will show you how to answer each
* 0:26 - of these let's start by understanding
* 0:29 - how much you're currently spending here
* 0:32 - your actual cost for the selected time
* 0:34 - period here your forecasted costs for
* 0:37 - the selected time period in the line
* 0:40 - chart you can see your daily cost group
* 0:42 - by project each color refers to a
* 0:45 - specific project you can see the daily
* 0:47 - cost for each project by hovering over
* 0:49 - the chart and quickly compared to the
* 0:51 - total cost for the day with the chart
* 0:54 - you can also see how much you are
* 0:56 - forecasted to spend during this time
* 0:57 - period you can reconcile cost with your
* 1:01 - invoice amount by toggling to invoice
* 1:03 - month and scrolling down to the bottom
* 1:05 - costs are broken out by project with
* 1:07 - promotions discounts and taxes now let's
* 1:13 - view our actual cost by usage date over
* 1:15 - the last 30 days similar to the previous
* 1:20 - view you can see your cost trends and
* 1:22 - compare your costs to previous periods
* 1:25 - you can further refine your cost views
* 1:28 - by selecting additional filters such as
* 1:30 - locations labels or credits you can
* 1:34 - filter by geography region and multi
* 1:36 - region to gain greater insight into your
* 1:38 - cost trends by location you can filter
* 1:43 - by user labels applied to resources for
* 1:45 - further granularity you can also filter
* 1:50 - out promotions and discounts such as
* 1:52 - sustained use discounts and committed
* 1:53 - use discounts now that you understand
* 1:59 - the report filters available let's look
* 2:01 - at what caused the recent spike in cost
* 2:02 - you can quickly identify the associated
* 2:04 - project by hovering over the chart now
* 2:08 - that we've identified the project we can
* 2:10 - filter to the specific project and group
* 2:12 - by product to further and
* 2:13 - to gate it looks like bigquery calls the
* 2:20 - spike we can find out more by grouping
* 2:22 - the cost by skill
* 2:28 - it looks like the spike and bigquery
* 2:30 - cost was due to intensive queries being
* 2:32 - run at that time check out some more
* 2:37 - best practices for google cloud cost
* 2:39 - management

Para evitar picos e gastos excessivos, você também pode utilizar a opção Cotas . Isso ajuda você a visualizar e definir cotas em cada API para restringir a quantidade de uso específico que pode ocorrer em uma API.

As cotas definem limites para o número de solicitações que seu projeto pode fazer às APIs da Plataforma Maps. As solicitações podem ser limitadas de três maneiras:
 - Por dia
 - Por minuto
 - Por usuário por minuto (quando disponível)

Veja como definir cotas de uso diário para a Plataforma Google Maps para ajudar a manter os custos dentro do seu orçamento.

## Video Como otimizar o uso da Plataforma Google Maps com cotas
### Transcrição do video
* 0:00 - Não importa qual plataforma de desenvolvimento você utiliza,
* 0:03 - uma das primeiras coisas para fazer é definir os controles de uso.
* 0:06 - A Plataforma Google Maps facilita isso
* 0:07 - dando a opção de ajustar cotas no uso de sua API.
* 0:11 - Ajustar cotas pode ajudar a prevenir o aumento de custos
* 0:14 - assim como proteger você, caso sua chave de API seja comprometida
* 0:17 - ou for usada maliciosamente.
* 0:19 - Além de que é muito fácil.
* 0:21 - Vamos dar uma olhada.
* 0:23 - Para começar, no Console da Plataforma Google Cloud,
* 0:26 - selecione o botão de menu no canto superior esquerdo da página.
* 0:30 - Passe o mouse sobre Google Maps e então selecione APIs.
* 0:35 - Nessa página há uma lista de APIs da Plataforma Google Maps
* 0:38 - que estão habilitadas para o projeto
* 0:40 - e uma lista de APIs disponíveis, mas não habilitadas.
* 0:45 - Selecione uma API da lista de Habilitadas para aplicar um limite.
* 0:50 - Você será direcionado para um painel que mostra informações
* 0:53 - sobre seu atual uso dessa API,
* 0:55 - incluindo pedidos por segundo e taxa de erro.
* 0:59 - Nós queremos definir um limite para uso diário,
* 1:01 - então acessamos a aba Quotas.
* 1:04 - Você verá a seção Requests.
* 1:06 - Existem três limites diferentes para cada API:
* 1:09 - o número de pedidos por dia;
* 1:11 - o número de pedidos em períodos curtos de tempo, como um minuto;
* 1:15 - e o número de pedidos em períodos curtos por usuário ou IP.
* 1:20 - Para decidir quais cotas definir, pense sobre as necessidades do seu projeto
* 1:24 - e também dê uma olhada no gráfico de uso para a API,
* 1:26 - se você já começou a usar, para determinar seus níveis atuais de uso.
* 1:32 - Talvez você queira limitar o número de pedidos por dia
* 1:34 - para manter seus custos abaixo de um certo patamar.
* 1:38 - Ou talvez você queira limitar o número de pedidos a cada 60 segundos
* 1:41 - para prevenir picos de tráfego inesperados aumentando assim seus custos.
* 1:47 - Vamos definir um limite de cota clicando no ícone Editar
* 1:49 - ao lado de Requests per day.
* 1:53 - Na janela modal, vamos colocar 20 mil.
* 1:56 - Isso significa que quando 20 mil pedidos forem enviados para essa API em um dia,
* 2:01 - a Plataforma Google Maps vai parar de processar os pedidos
* 2:04 - e retornar um erro no lugar.
* 2:06 - Isso pode ser feito em testes de carregamento
* 2:09 - para evitar que os custos subam acidentalmente.
* 2:11 - Mas eu não faria isso para um app em produção
* 2:13 - já que não quero limitar meus usuários ativos diariamente.
* 2:17 - Agora clique em Save e seu limite de uso será implementado.
* 2:22 - E isso é tudo.
* 2:24 - Quando implementar um conjunto de cotas,
* 2:26 - monitore de perto uso e taxas de erro
* 2:29 - para garantir que não tenha definido muito alto ou baixo.
* 2:32 - Outro ponto é o crescimento.
* 2:34 - Você antecipa um crescimento no uso a partir do crescimento de usuários?
* 2:38 - Existem eventos previstos, como feriados,
* 2:40 - em que você espera um pico de uso?
* 2:43 - Considere isso quando for determinar o valor para suas cotas
* 2:46 - assim como a frequência para as reavaliar.
* 2:50 - Cotas são uma ferramenta útil para controlar o uso
* 2:52 - da Plataforma Google Maps,
* 2:53 - mas existem outras maneiras de otimizar o uso também.
* 2:57 - Para saber mais, veja os links na descrição abaixo
* 2:59 - e assista aos outros vídeos sobre otimização de uso
* 3:02 - de produtos da Plataforma Google Maps.
* 3:04 - Se gostou desse vídeo, por favor deixe seu like
* 3:07 - e inscreva-se para mais conteúdos.
* 3:09 - Obrigada por assistir e bom mapeamento.
* 3:13 - Construa experiências incríveis baseadas em localização
* 3:15 - Assista mais Plataforma Google Maps

Existe um método na seção de faturamento para definir alertas de orçamento para evitar surpresas em sua fatura. Você pode fazer isso criando orçamentos de faturamento do Google Cloud para monitorar todas as cobranças do Google Cloud em um só lugar. Um orçamento permite que você compare os custos reais do Google Cloud com os custos planejados. Depois de definir um valor de orçamento, você define regras de limite de alerta de orçamento que são usadas para acionar notificações por email. Os e-mails de alerta de orçamento ajudam você a se manter informado sobre como seus gastos estão sendo comparados ao seu orçamento.

Ao contrário das cotas por API, os alertas de orçamento permitem monitorar como você gasta. Eles também podem alertá-lo quando o orçamento estiver próximo de um determinado valor. No entanto, não limita o uso da API e devem ser tomadas medidas quando qualquer limite orçamentário for excedido.

Agora você pode definir alertas de orçamento no console do Google Cloud para projetos da Plataforma Google Maps.

## Video [Como otimizar seu uso da Plataforma Google Maps com alertas de orçamento](https://www.youtube.com/watch?v=9egOaUkmYO0)
### Transcrição do video
* 0:00 - Quando usar a Plataforma Google Maps,
* 0:02 - é sempre uma boa ideia otimizar e controlar o uso da conta.
* 0:06 - Uma forma de fazer isso é configurar um alerta de orçamento.
* 0:09 - Alertas de orçamento notificam você quando o custo de uso
* 0:12 - para um projeto específico na Plataforma Google Maps
* 0:15 - alcançou uma dada porcentagem de seu orçamento.
* 0:18 - Quando for alcançada, um alerta é enviado
* 0:21 - aos administradores e usuários de conta de faturamento.
* 0:24 - Antes de começarmos, é importante notar
* 0:26 - que a configurar um alerta de orçamento não limita o uso da API.
* 0:29 - Simplesmente lhe oferece uma maneira de ser notificado
* 0:32 - quando o uso ultrapassar o limite estabelecido.
* 0:36 - Alertas de orçamento também levam você a agir para controlar seus gastos.
* 0:40 - Vamos lá configurar um alerta.
* 0:43 - Comece acessando o console da Plataforma Google Cloud.
* 0:46 - Selecione o menu no canto superior esquerdo e clique em Faturamento.
* 0:51 - Se tiver várias contas de faturamento,
* 0:53 - clique em Ir para a conta de faturamento vinculada
* 0:55 - para administrar a conta atualmente associada
* 0:57 - com o último projeto que você visualizou.
* 1:00 - Ou clique no botão Gerenciar contas de faturamento
* 1:02 - para selecionar outra conta
* 1:04 - conectada à sua conta na Plataforma Google Cloud.
* 1:08 - Na página Faturamentos, clique em Orçamentos e alertas
* 1:11 - e então clique em Criar orçamento.
* 1:14 - Nós vamos criar um orçamento e criar alertas para ele.
* 1:18 - Para isso, digite o nome do orçamento,
* 1:20 - selecione Projeto ou Conta de faturamento a que deseja aplicar o orçamento.
* 1:26 - Se aplicar um orçamento a uma conta de faturamento,
* 1:29 - o alerta refletirá o gasto em todos os projetos
* 1:31 - associados a essa conta de faturamento.
* 1:34 - Em seguida, selecione se quer configurar o orçamento em uma quantia fixa
* 1:38 - ou se quer automaticamente igualar o valor do uso do mês anterior.
* 1:44 - Se selecionar Gasto do mês passado,
* 1:46 - note que a quantia gasta mensalmente retorna a zero dólares
* 1:48 - no primeiro dia de cada mês.
* 1:52 - Você também pode marcar a caixa ao lado de Custo após o crédito
* 1:55 - se não quiser que créditos disponíveis sejam incluídos no orçamento.
* 2:01 - Agora que definimos nosso orçamento,
* 2:03 - vamos ver como configurar um alerta de orçamento.
* 2:06 - Por padrão, esses alertas são definidos
* 2:07 - para quando alcançamos 50%, 90% e 100% do orçamento,
* 2:12 - mas você pode alterar para quanto desejar.
* 2:16 - Após definir seus alertas para a quantia que desejar, clique em Salvar.
* 2:20 - Seu orçamento e seus alertas associados estão ativos.
* 2:25 - Você pode editar um orçamento a qualquer momento
* 2:28 - clicando no nome do orçamento,
* 2:30 - alterando as configurações e alertas para os valores desejados
* 2:33 - e então salvando.
* 2:35 - Também é possível excluir orçamentos
* 2:37 - selecionando a caixa ao lado do orçamento que quer excluir
* 2:41 - e clicando em Excluir.
* 2:49 - Alertas de orçamento ajudam a controlar o uso da Plataforma Google Maps
* 2:52 - e oferecem alertas para quando o uso alcançar picos inesperados.
* 2:56 - Recomendamos muito que tente usar os alertas de orçamento
* 2:59 - e os habilite para todos os seus projetos.
* 3:02 - Quer saber mais formas de controlar e otimizar
* 3:04 - seu uso da Plataforma Google Maps?
* 3:05 - Siga os links na descrição abaixo
* 3:08 - para ler o guia de otimização em nossa documentação,
* 3:10 - assim como assistir a nossos outros vídeos.
* 3:13 - Se gostou desse vídeo, deixe um curtir e se inscreva
* 3:15 - para mais conteúdos como esse.
* 3:17 - Obrigada por assistir e um feliz mapeamento!

Você também pode visualizar a documentação a seguir para obter uma visão geral detalhada dos alertas no console do Google Cloud: [Criar, editar ou excluir orçamentos e alertas de orçamento | Faturamento na nuvem | Google Nuvem(abre em uma nova aba)](https://cloud.google.com/billing/docs/how-to/budgets).

## Monitoramento


A Plataforma Google Maps envia telemetria detalhada sobre o uso da API. Isso pode ser útil para rastrear o consumo geral e monitorar o desempenho. Também pode ajudar a revelar interações negativas entre o software do cliente e os serviços do Google. Isso também pode informar se os serviços do Google Cloud estão se comportando de maneira anormal e acelerar drasticamente os tempos de resolução se for necessário suporte do Google para solucionar problemas. 

A maneira mais importante de usar o monitoramento é usar alertas para receber notificações de problemas com as APIs que você está usando para receber notificações oportunas.

Você pode acessar Monitoramento | Visão geral de relatórios e monitoramento | Site da Plataforma Google Maps na página Recursos. Você pode acessar o site de monitoramento da plataforma Google Maps na página Recursos.  

## Acessando o suporte

O console do Google Cloud também é a área onde os serviços de suporte podem ser acessados ​​​​dentro da plataforma e permitem o arquivamento de casos quando surgirem problemas. Todos os usuários da plataforma Google Maps acessaram um nível básico de serviços de atendimento ao cliente, incluindo a capacidade de abrir casos, tempos de resposta mais rápidos e a capacidade de receber chamadas e respostas nos finais de semana. Os clientes também podem pagar pelo ## Suporte Avançado. 

Você pode acessar o site de atendimento ao cliente da plataforma Google Maps na página Recursos.  

Abrir um caso é uma forma de descobrir a solução para um problema. A documentação oferece muitas outras opções onde informações podem ser encontradas para superar um problema.

Se você achar que suas perguntas não foram respondidas no Stack Overflow ou no Issue Tracker, visite a página de suporte da Plataforma Google Maps no console do Google Cloud. Na página de suporte da Plataforma Google Maps, você pode criar novos casos de suporte e visualizar, resolver ou escalar os casos existentes.

Você pode acessar Obter ajuda e suporte | Site de serviços de suporte da plataforma Google Maps na página Recursos.  

Para gerenciar casos no console do Google Cloud, você precisará ter uma das seguintes funções:

- Dono do projeto
- Editor de Projeto
- Editor de suporte técnico

Para obter mais informações sobre funções e seu uso no console, consulte as seguintes informações: [Funções e permissões do projeto | Plataforma Google Maps(abre em uma nova aba)](https://developers.google.com/maps/roles).

Assista a um passo a passo do Controle de acesso a recursos e como adicionar funções e permissões do IAM no Google Cloud.
## Video [Resource Access Control IAM Roles and Permissions](https://www.youtube.com/watch?v=Sdt-i-Q7tyA)
### transcrição

* 0:00 - [MUSIC PLAYING]
* 0:08 - SPEAKER: Let's start with an existing GCP project,
* 0:10 - then open the IAM page on the GCP console
* 0:12 - from the top left navigation menu.
* 0:15 - Up at the top, click Add.
* 0:17 - Enter the email address for a new person,
* 0:19 - someone not already in the access list shown.
* 0:22 - Then you can choose what role to add them to.
* 0:24 - I'm picking Storage Admin.
* 0:25 - That will give this account control
* 0:27 - over Cloud storage resources.
* 0:30 - Now, switch to the account you just added.
* 0:33 - At first, I have no permissions to see storage resources.
* 0:35 - Permissions are propagating.
* 0:37 - It just takes a few seconds.
* 0:39 - After a reload, I can see the photo I stored earlier,
* 0:41 - because I'm Storage Admin.
* 0:42 - I can modify or delete the file.
* 0:45 - If I remove that member from the IAM list,
* 0:47 - the account loses permissions.
* 0:53 - Reloading the storage browser page,
* 0:54 - I get a permissions error, because the account no longer
* 0:56 - is allowed to view storage resources.
* 0:59 - [MUSIC PLAYING]

Depois que a função correta tiver sido atribuída, um usuário atribuído à função poderá abrir, gerenciar e visualizar casos. Abrir um caso é um processo simples de quatro etapas.

- Visite a página Criar um caso do suporte da Plataforma Google Maps no console do Google Cloud ou, alternativamente, clique no botão "Criar caso" na parte superior da página de suporte da Plataforma Google Maps.
- Selecione o projeto relacionado à sua pergunta na barra suspensa superior do console do Google Cloud.
- Preencha o formulário detalhadamente.
- Depois que seu caso for criado, você poderá se corresponder com o suporte por e-mail.

Conforme observado acima, os tempos de resposta do suporte dependem do nível de suporte para o qual o projeto está habilitado. Você pode encontrar horários específicos com base na gravidade do problema no seguinte local: [Tempos de resposta do suporte(abre em uma nova aba)](https://developers.google.com/maps/support#support-response-times).

## Usando a Biblioteca de Soluções e o Quick Builder


O console do Google Cloud oferece a capacidade de criar e implantar soluções de mapeamento sem a necessidade de realizar qualquer codificação. Também permite explorar como as APIs funcionam juntas para fornecer soluções específicas. A funcionalidade Quick Builder da biblioteca de soluções permite seguir uma série de parâmetros para construir o básico de qualquer aplicativo usando uma biblioteca de modelos de baixo custo.
 


Cada modelo permite o fornecimento de alguns elementos e depois gera o código para inclusão em um site ou para investigação adicional em um visualizador de código online.


Quick Builder é uma ótima ferramenta para alunos visuais. Você pode adicionar seus dados, experimentar uma visualização em tempo real e decidir qual dos designs sugeridos pelo Google melhor atende às suas necessidades de negócios. Quando estiver satisfeito, você pode exportar um código de amostra personalizado ou usar nosso recurso Cloud Hosting para incorporar a solução em seu site com apenas uma linha de código.

Você pode assistir a um webinar no seguinte local que mostra os conceitos básicos do Quick Builder: [Crie experiências prontas para uso baseadas em localização em minutos com o Quick Builder, nossa ferramenta de baixo código(abre em uma nova aba)](https://mapsonair.withgoogle.com/events/build-turnkey-location-based-experiences-in-minutes-with-quick-builder).

## Gerenciando mapas e estilos


O recurso de estilo de mapas baseado em nuvem da Plataforma Google Maps permite projetar, personalizar e gerenciar seus mapas diretamente no console do Google Cloud. Ele permite que você crie uma experiência de mapa personalizada para seus usuários sem precisar atualizar o código dos seus aplicativos sempre que fizer uma alteração de estilo. O estilo de mapas baseado em nuvem permite criar e editar estilos de mapa para qualquer um dos seus aplicativos que usam o Google Maps sem exigir nenhuma alteração no seu código depois que o ID do mapa estiver em vigor.

Os estilos de mapa são armazenados e editados no Cloud Console da Plataforma Google Maps. Seu aplicativo usa um ID de mapa para solicitar um estilo de mapa do console do Google Cloud e, em seguida, aplica-o ao seu aplicativo. Você pode ter vários IDs de mapa associados ao mesmo estilo de mapa, para que seus mapas tenham a mesma aparência em todas as plataformas de aplicativos.

Um ID de mapa é um identificador associado a um estilo ou recurso de mapa específico. Configure um estilo de mapa e associe-o a um ID de mapa no console do Google Cloud. Então, quando você faz referência a um ID de mapa no seu código, o estilo de mapa associado é exibido no seu aplicativo. Quaisquer atualizações de estilo subsequentes que você fizer aparecerão automaticamente em seu aplicativo, sem a necessidade de atualizações por parte de seus clientes.

Observação: para criar ou gerenciar qualquer ID de mapa ou estilo de mapa em um determinado projeto do Google Cloud, você deve ter os papéis do IAM de proprietário ou editor no projeto.

Você pode criar um estilo de mapa usando um destes métodos:
- Crie um novo estilo usando um estilo de mapa padrão do Google ou um modelo sugerido.
- Duplique e modifique um padrão existente ou um estilo personalizado.

As personalizações de estilo de mapa sempre têm prioridade sobre quaisquer atualizações que o Google possa fazer em seu estilo de mapa, como atualizações no estilo padrão de um mapa otimizado para o setor ou no mapa base do Google. Portanto, se o controle sobre como os mapas são exibidos for importante, você deve usar o estilo do Maps para garantir que os mapas e elementos sejam exibidos corretamente em designs específicos e não sejam substituídos pelas alterações do Google. Você pode usar o Editor de estilo de mapas para controlar todos os elementos do mapa.  

Você pode acessar o passo a passo do Editor de estilo de mapa | Guia de personalização de mapas | Documentação do Google para desenvolvedores na página Recursos.

Veja como projetar, gerenciar e implantar mapas melhores com estilo de mapas baseado em nuvem.

## Video [Design, manage, and deploy better Maps with Cloud-based Maps styling](https://www.youtube.com/watch?v=KezCWzzM-zk)
### Transcrição do Video
* 0:00 - (Música animada)
* 0:05 - Olá, pessoal. Vamos começar.
* 0:07 - Obrigada por assistir. Hoje, usaremos estilos de mapas baseados em nuvem
* 0:10 - para criar, gerenciar e implantar mapas melhores para a Web e dispositivos móveis.
* 0:14 - Meu nome é Alicia Sullivan
* 0:16 - e sou gerente de produto de personalização de mapas e visualização de dados
* 0:20 - na equipe da plataforma do Google Maps.
* 0:22 - Vou começar falando sobre os mais novos recursos de estilo
* 0:25 - e depois o Thames fará uma demonstração completa de como tudo funciona na prática.
* 0:29 - - Diga oi, Thames. -Oi pessoal.
* 0:32 - Me chamo Thames Sookpranee,
* 0:33 - e sou líder de engenharia em estilos de mapas baseados em nuvem.
* 0:37 - É um prazer estar aqui
* 0:39 - e espero que todos estejam aproveitando muito o I/O.
* 0:41 - Antes de abordarmos todos os recursos e como usá-los,
* 0:44 - falarei sobre o estilo de mapas baseados na nuvem, lançado em beta em junho de 2020
* 0:49 - no 15º aniversário da plataforma do Google Maps.
* 0:52 - Com os estilos de mapas baseados em nuvem, há recursos
* 0:54 - para estilizar e personalizar o comportamento do mapa.
* 0:58 - Para realmente simplificar isso, esses recursos podem ser configurados
* 1:02 - por meio de uma IU rica e intuitiva disponível no console do Google Cloud,
* 1:07 - que o Thames mostrará mais tarde.
* 1:10 - Mas, queríamos fazer mais
* 1:11 - do que facilitar a personalização de mapas.
* 1:13 - Também queríamos facilitar
* 1:16 - gerenciar e implantar as mudanças por meio do console.
* 1:19 - Por isso, também projetamos mapas baseados em nuvem com isso em mente.
* 1:22 - Por que colocamos tudo isso no console em vez de colocá-lo em um código?
* 1:26 - Afinal de contas, estamos no I/O, certo?
* 1:28 - A resposta é: fez sentido. Com estilos de mapas baseados em nuvem,
* 1:32 - você pode personalizar a aparência e o comportamento do mapa,
* 1:36 - que é exclusivamente um processo visual e iterativo.
* 1:39 - Ver suas personalizações em tempo real em uma ferramenta baseada em IU
* 1:42 - torna simples e intuitivo personalizar o mapa para uma variedade de usuários,
* 1:47 - e também torna mais fácil personalizar totalmente com rapidez
* 1:51 - sem ter que aprender uma sintaxe de configuração detalhada.
* 1:55 - Além disso, não há alterações de código.
* 1:57 - Se você quiser alterar seu mapa, basta atualizá-lo no console.
* 2:02 - Outra vantagem é que trabalhamos em equipes diversas
* 2:04 - que incluem muitos papéis
* 2:06 - do marketing à UX, ao design e à engenharia.
* 2:10 - As ferramentas de personalização sem código de estilo de mapas
* 2:13 - baseados na nuvem permite que todos da equipe criem ou alterem o mapa
* 2:16 - sem adicionar a sobrecarga de implantações de código.
* 2:20 - E, por último, isso abre muitas possibilidades para seus aplicativos.
* 2:24 - Coisas como mapas específicos de campanha, mapas sazonais, testes A/ B,
* 2:28 - ficou muito mais simples de sustentar.
* 2:31 - Então, dois novos conceitos
* 2:33 - formam a base do estilo de mapas baseado em nuvem:
* 2:36 - IDs e estilos de mapas,
* 2:37 - ambos criados no console do Google Cloud.
* 2:40 - Os IDs do mapa são identificadores únicos
* 2:42 - que representam uma única instância do seu mapa
* 2:45 - e são fornecidos em seu código quando você instancia a classe Map.
* 2:49 - É também assim que identificamos
* 2:50 - o conjunto específico de personalizações que você quer carregar.
* 2:53 - Você pode reutilizar o mesmo ID de mapa em vários aplicativos
* 2:56 - ou visualizações dentro desse aplicativo.
* 2:58 - Estilos de mapa são conjuntos de personalizações de estilo e comportamento.
* 3:02 - Depois de criar um estilo,
* 3:03 - você so precisa atribuí-lo a um ID de mapa
* 3:06 - e essas personalizações serão aplicadas automaticamente.
* 3:09 - Você também pode atribuir o mesmo estilo de mapa
* 3:11 - a vários IDs de mapa em várias plataformas.
* 3:14 - Vamos falar sobre recursos, começando com o estilo do mapa.
* 3:18 - O estilo do mapa está disponível há muitos anos,
* 3:21 - mas isso foi feito usando uma sintaxe JSON extremamente detalhada
* 3:26 - que era bem difícil de depurar e precisava ser codificada,
* 3:29 - ou seja, qualquer mudança em qualquer parte do seu estilo
* 3:32 - exigia uma implantação de código.
* 3:34 - Além disso, esses blobs JSON ficaram muito longos, o que não é o ideal.
* 3:38 - Para estilizar mapas baseados na nuvem, criamos um novo editor de estilo
* 3:41 - que permite criar personalizações profundas
* 3:44 - de quase todos os aspectos do mapa.
* 3:48 - Para começar,
* 3:49 - também adicionamos predefinições para padrões de estilo comuns, como modo escuro,
* 3:53 - bem como alguns estilos otimizados
* 3:55 - para setores específicos, como viagens e varejo.
* 3:59 - E não se preocupe; se você usar o estilo baseado em JSON legado,
* 4:03 - você pode importar o JSON para o console e nós o converteremos em um estilo de mapa.
* 4:07 - A seguir, vamos falar sobre pontos de interesse ou POIs.
* 4:10 - O Google passou anos criando dados de POI ricos e abrangentes,
* 4:15 - e isso é ótimo quando você está explorando o mundo com o aplicativo Google Maps,
* 4:18 - mas os usuários não precisam de todos os detalhes.
* 4:21 - Na verdade, essas informações às vezes podem atrapalhar
* 4:23 - o que você está tentando enfatizar para seus usuários.
* 4:26 - Por outro lado,
* 4:27 - às vezes você deseja criar uma experiência extra rica
* 4:30 - e pode querer ter ainda mais POIs mostrados do que no mapa padrão.
* 4:34 - Por isso criamos a filtragem de POI e controles de densidade,
* 4:37 - que permitem controlar os POIs que são exibidos.
* 4:40 - Com esses controles,
* 4:42 - você pode ajustar o número de POIs padrão mostrados no mapa,
* 4:44 - ajustável em cinco níveis diferentes de densidade.
* 4:47 - Com a filtragem de POI, você pode controlar as categorias de POIs exibidas no mapa.
* 4:52 - Além disso, havia um controle mais profundo sobre a categoria de POI de negócios,
* 4:56 - o que permitia atingir segmentos específicos de POIs de negócios,
* 4:59 - incluindo comida e bebida, compras, hospedagem,
* 5:03 - postos de gasolina, aluguel de carros e muito mais.
* 5:06 - Portanto, isso é útil se, por exemplo,
* 5:08 - você quer destacar sua loja em um app localizador de lojas,
* 5:11 - removendo o resto dos POIs de compras do mapa.
* 5:15 - Não me interpretem mal, adoramos o mapa padrão do Google,
* 5:19 - mas com os novos recursos e estilos de POI, estamos ansiosos para ver o que você criará
* 5:24 - para personalizar o mapa.
* 5:26 - Mas, e se você quiser ir ainda mais longe?
* 5:28 - É aqui que entra a personalização do nível de zoom.
* 5:31 - Contexto é tudo,
* 5:32 - especialmente com algo tão denso como informações em um mapa.
* 5:36 - O que os usuários querem e estão procurando
* 5:39 - em altos níveis de zoom que, por exemplo, mostram uma cidade ou região inteira
* 5:42 - é muito diferente de uma experiência ideal em níveis de zoom próximos,
* 5:46 - mostrando um bairro ou rua. Com estilos de mapas baseados em nuvem,
* 5:49 - agora você pode ajustar estilos de recursos, aplicando-os em níveis de zoom específicos
* 5:53 - ou nos intervalos que você escolher.
* 5:55 - Isso oferece um jeito para personalizar a experiência de seus usuários
* 5:58 - dependendo do contexto do mapa. Por exemplo, na captura de tela,
* 6:03 - você pode ver como definimos corredores comerciais
* 6:05 - para serem estilizados abaixo do nível de zoom 13 e não acima disso.
* 6:10 - Isso os enfatiza em níveis de zoom mais próximos e os diminui com menos zoom.
* 6:15 - Por último, mas igualmente importante,
* 6:18 - vamos falar sobre o mapa vetorial para a Web.
* 6:20 - Finalmente trouxemos o mapa vetorial que você conhece e adora
* 6:23 - da experiência da Web do Google Maps à API JavaScript do Google Maps.
* 6:27 - Até o lançamento de estilos de mapas baseados em nuvem,
* 6:30 - todos os mapas carregados usando a API JavaScript do Google Maps
* 6:33 - usam o chamado mapa de blocos raster, que basicamente é um mapa composto
* 6:38 - de muitas imagens estáticas lado a lado.
* 6:41 - Agora, os aplicativos podem aproveitar
* 6:43 - o mapa vetorial com qualidade Google, Web GL rápido e renderizado do lado do cliente.
* 6:48 - Isso não só nos possibilita oferecer o benefício
* 6:51 - das melhorias que você vê na experiência do Google na Web,
* 6:54 - como as recentes melhorias cartográficas para a vegetação e cobertura do solo,
* 6:58 - como também permite novas classes de funcionalidade
* 7:01 - para a API JS do Google Maps, como gerenciamento de colisão de marcadores,
* 7:04 - que está atualmente disponível em beta, e também visualização de dados aprimorada.
* 7:09 - Se você precisa ou prefere o mapa raster,
* 7:11 - você ficará feliz em saber que ainda pode escolhê-lo como opção.
* 7:15 - Para aprender mais sobre o mapa vetorial e o que ele possibilita,
* 7:18 - confira a conversa sobre os mapas de última geração
* 7:21 - com Travis McPhail, o líder de engenharia da equipe de mapas.
* 7:25 - Terminamos a parte de recursos. Chegou a hora da demonstração,
* 7:28 - então é com você, Thames.
* 7:29 - Tenham um ótimo I/O!
* 7:31 - Obrigado, Alicia.
* 7:32 - Agora que você viu o que pode fazer com o estilo de mapas baseados na nuvem,
* 7:36 - vamos ver como usá-lo em seus aplicativos.
* 7:39 - Vou mostrar como gerar um ID de mapa
* 7:42 - e criar um estilo de mapa personalizado no console do Google Cloud.
* 7:46 - Depois, como adicioná-lo a um mapa com uma API JavaScript do Google Maps.
* 7:51 - Vamos começar criando um estilo de mapa com nossas personalizações.
* 7:56 - Começamos na página Estilos de mapa
* 7:58 - da seção Google Maps Platform do console.
* 8:02 - Todos os estilos de mapa que você já criou estão aqui.
* 8:05 - Para criar um novo estilo, clique em criar novo estilo de mapa.
* 8:09 - Aqui, mostramos algumas maneiras diferentes de começar.
* 8:12 - Pode-se começar com um mapa base padrão do Google
* 8:14 - ou se você tiver uma definição de estilo JSON legado,
* 8:17 - você pode importá-lo como Alicia já falou.
* 8:20 - Também oferecemos uma variedade de modelos,
* 8:23 - incluindo uma série de variações de paleta de cores,
* 8:25 - bem como estilos pré-otimizados para indústrias específicas.
* 8:29 - Para ver suas visualizações, basta clicar nelas.
* 8:31 - Vou começar com um estilo que já criei,
* 8:34 - que usa o mapa base do Google e a variação escura,
* 8:38 - mas eu quero personalizá-lo mais.
* 8:40 - Para fazer isso, eu seleciono o estilo,
* 8:43 - depois clico em personalizar estilo para abrir o editor de estilo.
* 8:46 - No editor de estilo, você pode personalizar quase todos os recursos do mapa,
* 8:50 - de estradas a hidrovias, a linhas de trânsito e muito mais.
* 8:54 - Vou pintar as rodovias de laranja para destacá-las contra o fundo escuro.
* 8:59 - Para fazer isso, seleciono Rodovia na categoria Estrada,
* 9:03 - selecione Stroke em geometria e, a seguir, altere a cor.
* 9:06 - Isso muda a cor do contorno.
* 9:08 - Você notará que há muitas opções aqui,
* 9:11 - incluindo a alteração do preenchimento, visibilidade, peso, saturação e leveza
* 9:16 - dos diferentes elementos do mapa.
* 9:18 - Acho que a água está um pouco escura, então vamos alinhá-la selecionando a água,
* 9:23 - alterando o preenchimento para algo mais leve. Há muitos rótulos neste mapa
* 9:27 - e eu quero chamar a atenção do usuário.
* 9:29 - Vou remover todos os rótulos
* 9:32 - para diferentes bairros selecionando rótulos de vizinhança
* 9:35 - e desligando a visibilidade.
* 9:37 - Para ajudar meus usuários a entender o layout da cidade,
* 9:40 - quero que os rótulos do bairro apareçam em níveis de zoom mais baixos.
* 9:44 - Para resolver isso, vamos usar a personalização em nível de zoom.
* 9:48 - Vou verificar a personalização entre zooms,
* 9:51 - adicionar uma parada no nível de zoom 14 e ativar a visibilidade.
* 9:56 - Agora, os rótulos aparecem apenas quando eu amplio acima do nível de zoom 14,
* 9:59 - e desaparece quando reduzo o zoom.
* 10:02 - Por fim, vamos alinhar o mapa um pouco,
* 10:05 - alterando a cor de preenchimento da paisagem para um cinza escuro.
* 10:09 - Perfeito.
* 10:12 - Agora, só preciso salvar e publicar, e temos nosso estilo de mapa atualizado.
* 10:18 - Em seguida, precisamos criar um ID de mapa.
* 10:20 - Na página de gerenciamento de mapas,
* 10:22 - clique em Criar novo ID de mapa e dê um nome a ele.
* 10:26 - Como isso é para a Web, estou escolhendo JavaScript
* 10:30 - e selecionando o mapa vetorial.
* 10:32 - Agora clique em Avançar e um novo ID do Mapa é gerado.
* 10:36 - Vou copiar isso e salvá-lo para mais tarde.
* 10:38 - Para associar o estilo do mapa, vá até a página de detalhes do mapa,
* 10:42 - selecione o estilo e clique em salvar.
* 10:44 - Só resta adicionar este ID do mapa ao nosso mapa.
* 10:47 - Aqui, eu tenho uma página HTML simples usando a API JavaScript do Google Maps.
* 10:53 - Para adicionar um ID de mapa,
* 10:54 - adicione o parâmetro do ID do mapa à tag de script que carrega a API,
* 10:59 - em seguida, adicione a propriedade mapID ao objeto de opções do mapa.
* 11:03 - Agora vamos executá-lo,
* 11:07 - e temos nosso mapa personalizado.
* 11:09 - Isso é tudo para integrar os recursos de estilização de mapas baseados em nuvem.
* 11:12 - Demorou apenas alguns minutos.
* 11:15 - E como Alicia mencionou anteriormente,
* 11:17 - você pode atualizar seus estilos de mapa facilmente
* 11:19 - no console do Google Cloud, e implantar suas alterações imediatamente
* 11:24 - para seus apps da Web e móveis.
* 11:25 - Neste exemplo, personalizamos um mapa para a web
* 11:29 - mas se você desenvolve apps móveis, não se preocupe.
* 11:32 - Além da API JavaScript do Google Maps,
* 11:35 - o estilo de mapas com base na nuvem também funciona com SDKs do Maps para Android e iOS.
* 11:41 - Como neste exemplo, forneça um ID de mapa ao instanciar o objeto de mapa em seu código.
* 11:46 - Você pode tentar agora.
* 11:48 - Há um conjunto de documentos
* 11:49 - que incluem exemplos de código para ajudá-lo a começar.
* 11:53 - Depois de experimentar, nos conte o que você achou
* 11:56 - do rastreador de problemas público.
* 11:59 - Queremos saber sua opinião e sugestões de recursos
* 12:01 - para melhorar o estilo de mapas baseados em nuvem,
* 12:03 - para que você possa criar experiências de mapa fantásticas.
* 12:07 - Obrigado por assistir, e não importa onde você esteja no mundo,
* 12:10 - tenha um IO incrível.
* 12:12 - Mal vemos a hora de conferir suas criações com estilos de mapas baseados em nuvem.
* 12:16 - (Música animada)


