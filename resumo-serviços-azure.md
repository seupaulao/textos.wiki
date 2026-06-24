# resumo serviços microsoft azure

## populares

### Conceitos básicos do Serviço de Kubernetes do Azure (AKS)

**O que é Kubernetes?**

Kubernetes é uma plataforma de orquestração de contêineres de código aberto, desenvolvida para automatizar a implantação, o escalonamento e o gerenciamento de aplicativos conteinerizados. Para obter mais informações, confira a documentação oficial do Kubernetes.

**O que é o AKS?**

O AKS é um serviço gerenciado do Kubernetes que simplifica a implantação, o gerenciamento e o escalonamento de aplicativos em contêineres usando o Kubernetes. Para obter mais informações, confira O que é o Serviço de Kubernetes do Azure (AKS)?

**Componentes de um cluster**

Um cluster do AKS se divide em dois componentes principais:

1. Painel de controle: o painel de controle oferece os principais serviços do Kubernetes e realiza a orquestração das cargas de trabalho dos aplicativos.
2. Nós: os nós são as máquinas virtuais (VMs) que executam seus aplicativos.

**Painel de controle**

O painel de controle gerenciado do Azure é composto por vários componentes que ajudam a gerenciar o cluster:

|Componente|Descrição|
|----------|---------|
|kube-apiserver		|	O servidor de API (kube-apiserver) disponibiliza a API do Kubernetes, permitindo solicitações ao cluster de forma interna e externa.|
|etcd|				O etcd é um repositório de chave-valor altamente disponível que ajuda a manter o estado do cluster e da configuração do Kubernetes.|
|kube-scheduler|			O agendador (kube-scheduler) auxilia nas decisões de agendamento, identificando novos pods que ainda não têm um nó atribuído e escolhendo um nó para que sejam executados.|
|kube-controller-manager|		O gerenciador de controladores (kube-controller-manager) executa processos de controle, como detectar e responder a falhas nos nós.|
|cloud-controller-manager|	O gerenciador de controladores da nuvem (cloud-controller-manager) integra a lógica de controle específica para nuvem, executando controladores específicos para o provedor de nuvem.|

**Nós**

Cada cluster do AKS possui pelo menos um nó, que é uma máquina virtual (VM) do Azure que executa os componentes de nó do Kubernetes. Os seguintes componentes são executados em cada nó:

|Componente|Descrição|
|----------|---------|
|kubelet|				O kubelet garante que os contêineres estejam em execução dentro de um pod.|
|kube-proxy|			O kube-proxy atua como um proxy de rede que mantém as regras de rede nos nós.|
|Tempo de execução de contêiner|	O runtime de contêiner administra a execução e o ciclo de vida dos contêineres.|

**Configuração do nó**

**Tamanho e imagem da VM**

O tamanho da VM do Azure para seus nós define as CPUs, memória, tamanho e tipo de armazenamento disponíveis, como SSD de alto desempenho ou HDD comum. A escolha do tamanho da VM deve ser baseada nas necessidades da sua carga de trabalho e na quantidade de pods que você planeja executar em cada nó. Para obter mais informações, consulte Tamanhos de VM com suporte no Serviço de Kubernetes do Azure (AKS).

No AKS, a imagem de VM dos nós do seu cluster pode ser baseada no Ubuntu Linux, Azure Linux ou no Windows Server 2022. Quando você cria um cluster AKS ou escala horizontalmente o número de nós, a plataforma do Azure cria e configura automaticamente o número solicitado de VMs. Os nós de agente são cobrados como VMs padrão, portanto, qualquer desconto de tamanho de VM, inclusive reservas do Azure, é aplicado automaticamente.

**Discos do sistema operacional**

O dimensionamento padrão do disco do sistema operacional só é usado em novos clusters ou pools de nós quando não há suporte para discos de SO Efêmero e um tamanho padrão do disco do sistema operacional não foi especificado. Para obter mais informações, confira o Dimensionamento padrão do disco do sistema operacional e Discos efêmeros do sistema operacional.

**Reservas de recursos**

O AKS usa recursos de nó para ajudar a função de nós como parte do cluster. Esse uso pode causar uma discrepância entre os recursos totais do nó e os recursos alocados no AKS. Para manter o desempenho e a funcionalidade do nó, o AKS reserva dois tipos de recursos, CPU e memória, em cada nó. Para obter mais informações, confira Reservas de recursos no AKS.

**SO**

O AKS é compatível com Ubuntu 22.04 e Azure Linux 2.0 para o sistema operacional dos nós em pools de nós Linux. 

Para os pools de nós Windows, o AKS é compatível com o Windows Server 2022 como sistema operacional padrão. 

O Windows Server 2019 será desativado após a versão 1.32 do Kubernetes chegar ao fim da vida útil e não terá suporte em versões futuras. Se você precisar atualizar a versão do seu sistema operacional Windows, confira o artigo sobre como Atualizar do Windows Server 2019 para o Windows Server 2022. 

Para mais informações sobre o uso do Windows Server no AKS, confira o artigo de Considerações sobre contêineres Windows no Serviço de Kubernetes do Azure (AKS).

**Runtime de contêiner**

O runtime do contêiner é um software que executa contêineres e gerencia imagens de contêineres em um nó. O runtime ajuda a abstrair as chamadas sys ou a funcionalidade específica do SO para executar contêineres no Linux ou no Windows. 

Para pools de nós do Linux, containerd é usado para pools de nós usando o Kubernetes versão 1.19 e superior. Para pools de nós do Windows Server 2019 e 2022, containerd está em disponibilidade geral e é a única opção de runtime de contêiner no Kubernetes 1.23 e superior.

**Pods**

Um pod é um conjunto de um ou mais contêineres que compartilham os mesmos recursos de rede e armazenamento, além de uma especificação de como executar os contêineres. Normalmente, os pods possuem um mapeamento individual com um contêiner, mas é possível executar vários contêineres em um único pod.

**Pools de nós**

No AKS, nós com a mesma configuração são organizados em pools de nós. Esses pools contêm os conjuntos de dimensionamento de máquinas virtuais e máquinas virtuais (VMs) que executam seus aplicativos. 

Ao criar um cluster do AKS, você define o número inicial de nós e seu tamanho (SKU), que cria um pool de nós do sistema. Os pools de nós do sistema atendem à principal finalidade de hospedar pods críticos do sistema, como CoreDNS e konnectivity. 

Para dar suporte a aplicativos que têm demandas de armazenamento ou de computação diferentes, você pode criar pools de nós de usuário. Os pools de nós do usuário atendem à principal finalidade de hospedar os pods de aplicativo.

Para obter mais informações, confira como Criar pools de nós no AKS e como Gerenciar pools de nós no AKS.

**Grupo de recursos do nó**

Quando você cria um cluster do AKS em um grupo de recursos do Azure, o provedor de recursos do AKS automaticamente estabelece um segundo grupo de recursos chamado grupo de recursos do nó. Esse grupo contém todos os recursos de infraestrutura associados ao cluster, incluindo máquinas virtuais (VMs), conjuntos de dimensionamento de máquinas virtuais e armazenamento.

Para saber mais, consulte os recursos a seguir:

- Por que são criados dois grupos de recursos com o AKS?
- Posso fornecer um nome personalizado para o grupo de recursos do nó no AKS?
- Posso modificar marcas e outras propriedades dos recursos no grupo de recursos do nó no AKS?

**Namespaces**

Os recursos do Kubernetes, como pods e implantações, são agrupados logicamente no namespace para dividir um cluster do AKS e criar, exibir ou gerenciar o acesso aos recursos.

Os seguintes namespaces são criados automaticamente em um cluster do AKS:

|Namespace|Descrição|
|---------|---------|
|padrão|		O namespace default permite que você comece a usar os recursos do cluster sem precisar criar um novo namespace.|
|kube-node-lease|	O namespace kube-node-lease permite que os nós comuniquem sua disponibilidade ao painel de controle.|
|kube-public|	O namespace kube-public geralmente não é usado, mas pode ser empregado em recursos que sejam visíveis em todo o cluster por qualquer usuário.|
|kube-system|	O namespace kube-system é usado pelo Kubernetes para gerenciar recursos do cluster, como coredns, konnectivity-agent e metrics-server.|

**Modos do cluster**

No AKS, você pode criar um cluster no modo Automático (em versão prévia) ou Padrão. O AKS Automático proporciona uma experiência totalmente gerenciada, cuidando das configurações do cluster, incluindo nós, escalonamento, segurança e outras definições pré-configuradas. O AKS Padrão fornece um maior controle sobre a configuração do cluster, com a capacidade de gerenciar pools de nós, escalonamento e outras definições.

**Tipos de preço**

O AKS oferece três categorias de preços para o gerenciamento de clusters: Gratuito, Padrão e Premium. O tipo de preço escolhido determinará os recursos disponíveis para gerenciar o cluster.

### AKS (Serviço de Kubernetes do Azure)

O AKS permite implantar rapidamente um cluster do Kubernetes no Azure pronto para produção. Saiba como usar o AKS com estes guias de início rápido, tutoriais e exemplos.

O AKS (Serviço de Kubernetes do Azure) é um serviço de Kubernetes gerenciado que você pode usar para implantar e gerenciar aplicativos conteinerizados. Você precisa de conhecimento mínimo de orquestração de contêiner para usar o AKS. 

O AKS reduz a complexidade e a sobrecarga operacional de gerenciar o Kubernetes passando grande parte dessa responsabilidade para o Azure. 

O AKS é uma plataforma ideal para implantar e gerenciar aplicativos conteinerizados que exigem alta disponibilidade, escalabilidade e portabilidade e para implantar aplicativos em várias regiões, usando ferramentas de software livre e integração com ferramentas de DevOps existentes.

O AKS reduz a complexidade e a sobrecarga operacional de gerenciar o Kubernetes passando essa responsabilidade para o Azure. 

Quando você cria um cluster do AKS, o Azure cria e configura automaticamente um plano de controle para você sem nenhum custo. 

A plataforma do Azure gerencia o plano de controle do AKS, que é responsável pelos objetos do Kubernetes e nós de trabalho que você implanta para executar seus aplicativos. O Azure cuida de operações críticas, como monitoramento e manutenção de integridade, e você paga apenas pelos nós do AKS que executam seus aplicativos.

**Quando usar o AKS**

A lista a seguir descreve alguns casos de uso comuns do AKS:

* Levante e mude para contêineres com o AKS: Migre aplicativos existentes para contêineres e execute-os em um ambiente do Kubernetes totalmente gerenciado.

* Microsserviços com AKS: simplifique a implantação e o gerenciamento de aplicativos baseados em microsserviços com dimensionamento horizontal simplificado, recuperação automática, balanceamento de carga e gerenciamento de segredos.

* DevOps seguro para AKS: balancear com eficiência a velocidade e a segurança implementando o DevOps seguro com o Kubernetes.
Intermitência do AKS com a ACI: use nós virtuais para provisionar pods dentro da ACI que começam em segundos e escalam para atender à demanda.

* Treinamento de modelo de machine learning com o AKS: treinar modelos usando grandes conjuntos de dados com ferramentas familiares, como TensorFlow e Kubeflow.

* Streaming de dados com AKS: ingerir e processar fluxos de dados em tempo real com milhões de pontos de dados coletados por meio de sensores e executar análises e cálculos rápidos para desenvolver insights sobre cenários complexos.

* Usar contêineres do Windows no AKS: execute contêineres do Windows Server no AKS para modernizar seus aplicativos e a infraestrutura do Windows.

**Recursos do AKS**

A tabela a seguir lista alguns dos principais recursos do AKS:

|Recurso|Descrição|
|-------|---------|
|Gerenciamento de segurança e identidade|• Impor controles de conformidade regulatória usando o Azure Policy com proteções internas e parâmetros de comparação de segurança da Internet.|
||• Integrar-se ao RBAC do Kubernetes para limitar o acesso aos recursos do cluster.|
||• Usar o Microsoft Entra ID para configurar o acesso do Kubernetes com base na identidade e na associação dos grupos existentes.|
|Monitoramento e registro em log|• Integrar-se ao Container Insights, um recurso no Azure Monitor, para monitorar a integridade e o desempenho de seus clusters e aplicativos conteinerizados.|
||• Configurar a Observabilidade de Rede para coletar e visualizar dados de tráfego de rede de seus clusters.|
|Implantação simplificada|• Usar configurações de cluster predefinidas para Kubernetes com padrões inteligentes.|
||• Dimensionar automaticamente seus aplicativos usando o KEDA (Dimensionador Automático Controlado por Eventos do Kubernetes).|
||• Usar o Rascunho do AKS para preparar o código-fonte e preparar seus aplicativos para produção.|
|Clusters e nós	|• Conectar o armazenamento a nós e pods, atualizar componentes do cluster e usar GPUs.|
||• Criar clusters que executam vários pools de nós para dar suporte a sistemas operacionais mistos e contêineres do Windows Server.|
||• Configurar o dimensionamento automático usando o dimensionador automático de cluster e o dimensionador automático de pod horizontal.|
||• Implantar clusters com nós de computação confidencial para permitir que os contêineres sejam executados em um ambiente de execução confiável baseado em hardware.|
|Compatível com volumes de armazenamento	|• Montar volumes de armazenamento estáticos ou dinâmicos para dados persistentes.|
||• Usar o Azure Disks para acesso de pod único e Arquivos do Azure para acesso a vários pods simultâneos.|
||• Usar o Azure NetApp Files para compartilhamentos de arquivos de alto desempenho, alta taxa de transferência e baixa latência.|
|Rede|• Aproveite nossas opções de rede para suas necessidades.|
||• Traga sua própria CNI (Interface de Rede de Contêiner) para usar um plug-in de CNI de terceiros.|
||• Acesse facilmente os aplicativos implantados em seus clusters usando o complemento de roteamento de aplicativos com nginx.|
|Integração de ferramentas de desenvolvimento|	• Desenvolver no AKS com o Helm.|
||• Instalar a extensão do Kubernetes para Visual Studio Code para gerenciar suas cargas de trabalho.|
||• Aproveite os recursos do Istio com o complemento de malha de serviço baseado em Istio.|

### O que é o AKS (Serviço de Kubernetes do Azure) Automático (versão prévia)?

Artigo

02/08/2024

3 colaboradores


O AKS (Serviço de Kubernetes do Azure) oferece uma experiência que torna as tarefas mais comuns no Kubernetes rápidas e sem atritos, preservando a flexibilidade, a extensibilidade e a consistência do Kubernetes. 

O Azure cuida da configuração do cluster, incluindo gerenciamento de nós, dimensionamento, segurança e configurações pré-configuradas que seguem recomendações bem arquitetada do AKS. 

Os clusters automáticos alocam dinamicamente recursos de computação com base nos requisitos de carga de trabalho específicos e são ajustados para executar aplicativos de produção.

Produção pronta por padrão: os clusters são pré-configurados para uso de produção ideal, adequado para a maioria dos aplicativos. 

Eles oferecem pools de nós totalmente gerenciados que alocam e escalam recursos automaticamente com base em suas necessidades de carga de trabalho. Os pods são empacotados com eficiência para maximizar a utilização de recursos.

Melhores prática internas e proteções: os clusters automáticos do AKS têm uma configuração padrão protegida, com muitas configurações de segurança de cluster, aplicativo e rede habilitadas por padrão. 

O AKS corrige automaticamente os nós e os componentes do cluster durante agendamentos de manutenção planejada.

Código para Kubernetes em minutos: vá de uma imagem de contêiner para um aplicativo implantado que adere aos padrões de práticas recomendadas em minutos, com acesso aos recursos abrangentes da API do Kubernetes e seu ecossistema avançado.

**Comparação de recursos Automático e Standard do AKS**

A tabela a seguir fornece uma comparação de opções disponíveis, pré-configuradas e padrão no AKS Automático e no AKS Standard. Para obter mais informações sobre se recursos específicos estão disponíveis no Automático, talvez seja necessário verificar a documentação desse recurso.

Os recursos pré-configurados estão sempre habilitados e você não pode desabilitar ou alterar suas configurações. Os recursos padrão estão configurados para você, mas podem ser alterados. Os recursos opcionais estão disponíveis para você configurar e não estão habilitados por padrão.

### O que é o Azure Cloud Shell?

O `Azure Cloud Shell` é um terminal interativo, autenticado e acessível pelo navegador para o gerenciamento de recursos do Azure. Ele dá a você a flexibilidade de escolher a experiência de shell que melhor se adequa ao modo como você trabalha, seja com o Bash ou o PowerShell.

O Cloud Shell é executado em um host temporário fornecido por sessão e por usuário. 

Sua sessão do Cloud Shell expira após 20 minutos sem atividade interativa. 

O Cloud Shell mantém seus arquivos em sua localização $HOME usando um compartilhamento de arquivos de 5 GB.

Estação de trabalho configurada e autenticada do Azure

A Microsoft gerencia o Cloud Shell para que você não precise fazer isso. 

O Cloud Shell vem com ferramentas populares de linha de comando e suporte a idiomas. 

O Cloud Shell autentica automaticamente com segurança para acesso instantâneo aos seus recursos por meio da CLI do Azure ou dos cmdlets do Azure PowerShell. Veja a lista de ferramentas instaladas no Cloud Shell.

O Cloud Shell oferece um editor de texto gráfico integrado para você criar e editar arquivos para implantação contínua por meio da CLI do Azure ou do Azure PowerShell. Para obter mais informações, confira Usando o editor do Cloud Shell do Azure.

#### Segurança e conformidade

**Criptografia em repouso**

Por padrão, toda a infraestrutura do Cloud Shell está em conformidade com a criptografia dupla em repouso. Não, você não precisa configurar nada.

**Permissões do shell**

Sua conta de usuário tem as permissões de um usuário regular do Linux.

**Preços**

O uso do computador que hospeda o Cloud Shell é gratuito. O Cloud Shell requer uma conta de armazenamento para hospedar o compartilhamento de Arquivos do Azure montado. Custos de armazenamento regulares se aplicam.

O Azure Cloud Shell é um terminal baseado em navegador que fornece uma experiência de shell autenticada e pré-configurada para gerenciar recursos do Azure. O Cloud Shell vem com as ferramentas necessárias, já instaladas.

O Azure Cloud Shell é executado no Azure Linux, a distribuição Linux da Microsoft para produtos e serviços de borda de infraestrutura de nuvem. Você pode escolher Bash ou PowerShell como o shell padrão.

#### Recursos

**Ambiente seguro**

A Microsoft compila internamente todos os pacotes incluídos no repositório Azure Linux para ajudar a proteger contra ataques da cadeia de suprimentos. Para obter mais informações ou solicitar alterações na imagem do Azure Linux, consulte o repositório GitHub do Cloud Shell.

O Cloud Shell autentica automaticamente sua conta do Azure para permitir acesso seguro à CLI do Azure, ao Azure PowerShell e a outras ferramentas de gerenciamento de nuvem.

**Persistência de $HOME entre as sessões**

Ao iniciar o Cloud Shell pela primeira vez, você tem a opção de usar o Cloud Shell com ou sem uma conta de armazenamento anexada. Optar por continuar sem armazenamento é a maneira mais rápida de começar a usar o Cloud Shell. 

O uso do Cloud Shell sem armazenamento é conhecido como uma sessão efêmera. 

Quando você fecha a janela do Cloud Shell, todos os arquivos salvos são excluídos e não persistem entre as sessões.

Para persistir arquivos entre sessões, você pode optar por montar uma conta de armazenamento. 

O **Cloud Shell** anexa automaticamente seu armazenamento (montado como $HOME\clouddrive) para todas as sessões futuras. 

Além disso, seu diretório $HOME é mantido como um arquivo .img em seu compartilhamento de arquivos do Azure. 

Os arquivos e o estado do computador fora de $HOME não persistem entre sessões. Saiba mais sobre a Persistência de arquivos no Cloud Shell.

Use as práticas recomendadas ao armazenar segredos, como chaves SSH. Você pode usar o Azure Key Vault para armazenar e recuperar suas chaves com segurança. Para obter mais informações, consulte Gerenciar o Key Vault usando a CLI do Azure.

**Unidade do Azure (Azure:)**

O PowerShell no Cloud Shell fornece a unidade do Azure (Azure:). Você pode alternar para a unidade do Azure com cd Azure: e de volta para o diretório base com cd ~. 

A unidade do Azure permite a fácil detecção e a navegação semelhante a um sistema de arquivos dos recursos do Azure, como Computação, Rede, Armazenamento e outros. 

Você pode continuar usando os cmdlets do Azure PowerShell comuns para gerenciar esses recursos, independentemente da unidade em que estiver.

**Ampla integração com ferramentas de software livre**

O Cloud Shell inclui autenticação pré-configurada para ferramentas de software livre, como Terraform, Ansible e Chef InSpec.

**Ferramentas pré-instaladas**

As ferramentas mais comumente utilizadas são pré-instaladas no Cloud Shell. Essa coleção de ferramentas selecionada é atualizada mensalmente. Use os comandos a seguir para visualizar a lista atual de ferramentas e versões.

- No PowerShell, use o comando Get-Module -ListAvailable para obter uma lista do módulo instalado

- No Bash ou no PowerShell

- Use o comando tdnf list para listar os pacotes TDNF instalados

- Use o comando pip3 list para listar os pacotes Python instalados

**Pré-requisitos**

Antes de usar o Azure Cloud Shell, você deve registrar o provedor de recursos do Microsoft.CloudShell. O acesso aos recursos é habilitado pelos namespaces de provedor que devem ser registrados na sua assinatura. Você só precisa registrar o namespace uma vez por assinatura.

Para ver todos os provedores de recursos e o status do registro para a sua assinatura:

1. Entre no portal do Azure.
2. No menu do portal do Azure, procure Assinaturas. Selecione-as entre as opções disponíveis.
3. Selecione a assinatura que você deseja exibir.
4. No menu à esquerda, em Configurações, selecione Provedores de recursos.
5. Na caixa de pesquisa, insira cloudshell para pesquisar o provedor de recursos.
6. Selecione o registro do provedor de recursos do Microsoft.CloudShell na lista de provedores.
7. Selecione Registrar para alterar o status de não registrado para Registrado.

### Documentação da Área de Trabalho Virtual do Azure

Entregue com segurança áreas de trabalho virtuais e aplicativos remotamente com controle máximo para qualquer dispositivo a partir de uma plataforma flexível de infraestrutura de área de trabalho virtual (VDI) em nuvem. Reúna o Microsoft 365 e o Azure para proporcionar aos usuários uma experiência multissessão única do Windows 11 e do Windows 10, com escala excepcional e custos reduzidos de TI.

A Área de Trabalho Virtual do Azure é um serviço de virtualização de aplicativos e área de trabalho executado no Azure. Aqui estão alguns dos principais destaques:

1. Forneça uma experiência completa do Windows com Windows 11, Windows 10 ou Windows Server. Use uma sessão para atribuir dispositivos a apenas um usuário ou use várias sessões para escalabilidade.
2. Ofereça áreas de trabalho completas ou use o RemoteApp para fornecer aplicativos individuais.
3. Apresente os Aplicativos do Microsoft 365 para Empresas e otimize-os para execução em cenários virtuais com vários usuários.
4. Instale sua linha de negócios ou aplicativos personalizados que você pode executar em qualquer lugar, incluindo aplicativos nos formatos Win32, MSIX e Appx.
5. Forneça SaaS (Software como serviço) para uso externo.
6. Substitua as implantações de RDS (Serviços de Área de Trabalho Remota) existentes.
7. Gerencie as áreas de trabalho e os aplicativos de diferentes sistemas operacionais do Windows e do Windows Server com uma experiência de gerenciamento unificada.
8. Hospede desktops e aplicativos no local em uma configuração híbrida com o Azure Local.

**Principais recursos**

Com a Área de Trabalho Virtual do Azure, você pode configurar um ambiente escalonável e flexível:

1. Crie um ambiente completo de virtualização de área de trabalho em sua assinatura do Azure sem executar servidores de gateway.
2. Configurações flexíveis para acomodar suas diversas cargas de trabalho.
3. Traga sua própria imagem para cargas de trabalho de produção ou de teste por meio da Galeria do Azure.
4. Reduza os custos com recursos em pool de várias sessões. Com o novo recurso de várias sessões do Windows 11 e do Windows 10 Enterprise, exclusivo da Área de Trabalho Virtual do Azure ou do Windows Server, você pode reduzir bastante o número de máquinas virtuais e a sobrecarga do sistema operacional e, ao mesmo tempo, fornecer os mesmos recursos aos seus usuários.
5. Forneça uma propriedade individual por meio de áreas de trabalho pessoais (persistentes).
6. Aumente ou diminua a capacidade automaticamente com base na hora do dia, em dias específicos da semana ou nas alterações de demanda, ajudando a gerenciar os custos.

Você pode implantar e gerenciar áreas de trabalho virtuais e aplicativos:

* Use o portal do Azure, a CLI do Azure, o PowerShell e a API REST para criar e configurar pools de host, grupos de aplicativos, espaços de trabalho, atribuir usuários e publicar recursos.

* Publique aplicativos remotos completos de área de trabalho ou individuais por um único pool de hosts, crie grupos de aplicativos individuais para diferentes conjuntos de usuários ou, até mesmo, atribua usuários a vários grupos de aplicativos para reduzir o número de imagens.

* Enquanto gerencia seu ambiente, use o acesso delegado interno para atribuir funções e coletar diagnóstico para compreender os vários erros de configuração ou de usuário.

* Obtenha as principais informações e métricas sobre seu ambiente e os usuários que se conectam a ele com os Insights da Área de Trabalho Virtual do Azure.

* Gerencie apenas a imagem e as máquinas virtuais que você usa para as sessões em sua assinatura do Azure, não a infraestrutura. Você não precisa gerenciar pessoalmente as funções de infraestrutura de suporte, como um gateway ou agente, como você faz com os Serviços de Área de Trabalho Remota.

Conectar usuários:

* Depois de atribuídos, os usuários podem se conectar aos aplicativos e áreas de trabalho do Windows deles publicados usando o Aplicativo do Windows ou o cliente de Área de Trabalho Remota. Conecte-se de qualquer dispositivo por meio de um aplicativo nativo em seu dispositivo ou usando um navegador da Web com o cliente Web HTML5.

* Estabeleça usuários com segurança por meio de conexões reversas com o serviço, para que você nunca precise deixar as portas de entrada abertas.

* A Área de Trabalho Virtual do Azure é um serviço que oferece aos usuários acesso fácil e seguro às suas áreas de trabalho e aplicativos virtualizados. Este artigo informa um pouco mais sobre a terminologia e a estrutura geral da Área de Trabalho Virtual do Azure.

**Pools de hosts**

Um pool de host é uma coleção de máquinas virtuais do Azure que são registradas na Área de Trabalho Virtual do Azure como hosts da sessão. Todas as máquinas virtuais do host de sessão em um pool de hosts devem ser originadas da mesma imagem para uma experiência de usuário consistente. Você controla os recursos publicados para os usuários por meio de grupos de aplicativos.

Um pool de hosts pode ser um dos dois tipos:

* `Pessoal`, onde cada host de sessão é atribuído a um usuário individual. 

Os pools de hosts pessoais fornecem áreas de trabalho dedicadas aos usuários finais que otimizam ambientes para desempenho e separação de dados.

* `Em pool`, onde as sessões de usuário podem ser balanceadas por carga para qualquer host de sessão no pool de host. 

Pode haver vários usuários diferentes em um único host de sessão ao mesmo tempo. 

Os pools de hosts em pool fornecem uma experiência remota compartilhada para os usuários finais, o que garante custos mais baixos e maior eficiência.

Há também duas abordagens de gerenciamento para pools de hosts:

* `Configuração do host de sessão` (versão prévia), em que a Área de Trabalho Virtual do Azure gerencia o ciclo de vida dos hosts de sessão em um pool de hosts para você usando uma combinação de recursos nativos.

* `Padrão`, no qual você gerencia a criação, atualização e dimensionamento de hosts de sessão em um pool de hosts.

Para obter mais informações, consulte abordagens de gerenciamento do pool de hosts.

**Ambiente de validação**

Você pode definir um pool de hosts para ser um ambiente de validação. Os ambientes de validação permitem monitorar as atualizações do serviço antes que o serviço as aplique ao seu ambiente de produção ou sem validação. Sem um ambiente de validação, você pode não descobrir as alterações que introduzem os erros, o que pode resultar em tempo de inatividade para os usuários no seu ambiente de produção.

Para garantir que seus aplicativos funcionem com as atualizações mais recentes, o ambiente de validação deve ser o mais semelhante possível aos pools de host no seu ambiente sem validação. Os usuários devem se conectar com a mesma frequência ao ambiente de validação que ao ambiente de produção. Se você automatizar testes no seu pool de hosts, deverá incluir os testes automatizados no ambiente de validação.

**Grupos de aplicativos**

Um grupo de aplicativos controla o acesso a uma área de trabalho completa ou a um agrupamento lógico de aplicativos que estão disponíveis em hosts de sessão em um único pool de host. Os usuários podem ser atribuídos a vários grupos de aplicativos em vários pools de hosts e isso permite variar os aplicativos e áreas de trabalho que os usuários podem acessar.

Ao criar um grupo de aplicativos, ele pode ser um dos dois tipos:

1. `Área de trabalho`: os usuários acessam a área de trabalho completa do Windows a partir de um host de sessão. Disponível com pools de host pessoais ou em pool.
2. `RemoteApp`: os usuários acessam aplicativos individuais selecionados e publicados no grupo de aplicativos. Disponível somente com pools de host em pool.

Nos pools de host em pool, você pode atribuir os dois tipos de grupo de aplicativos ao mesmo pool de hosts ao mesmo tempo. Você só pode atribuir um único grupo de aplicativos da área de trabalho por pool de host, mas também pode atribuir vários grupos de aplicativos RemoteApp ao mesmo pool de host.

Os pools de host têm uma configuração de tipo de grupo de aplicativos preferencial. 

Se um usuário final tiver uma área de trabalho e grupos de aplicativos RemoteApp atribuídos a eles no mesmo pool de host, ele verá apenas os recursos do tipo de grupo de aplicativos preferencial. 

Os usuários atribuídos a vários grupos de aplicativos do RemoteApp atribuídos ao mesmo pool de hosts têm acesso a uma agregação de todos os aplicativos nos grupos de aplicativos aos quais estão atribuídos.

Para saber mais sobre grupos de aplicativos, consulte Comportamento de tipo de grupo de aplicativos preferencial para pools de hosts em pool.

**Workspaces**

Um workspace é um agrupamento lógico de grupos de aplicativos. 

Cada grupo de aplicativos deve estar associado a um espaço de trabalho para que os usuários vejam as áreas de trabalho e os aplicativos publicados neles. 

Um grupo de aplicativos só pode ser atribuído a um único workspace.

**Usuários finais**

Depois de atribuir os usuários aos seus grupos de aplicativos, eles podem se conectar a uma implantação da Área de Trabalho Virtual do Azure com qualquer um dos clientes da Área de Trabalho Virtual do Azure.

**Sessões de usuário**

Nesta seção, abordamos cada um dos três tipos de sessões de usuários finais.

**Sessão de usuário ativa**

Uma `sessão de usuário` é considerada `ativa` quando um usuário entra e se conecta à sua área de trabalho ou ao recurso RemoteApp.

**Sessão de usuário desconectada**

Uma `sessão de usuário desconectada` é uma sessão inativa da qual o usuário ainda não se desconectou. Quando um usuário fecha a janela de sessão remota sem sair da sessão, a sessão é desconectada. Quando um usuário se reconectar aos recursos remotos, ele será redirecionado para a sessão desconectada no host de sessão no qual estava trabalhando. Neste ponto, a sessão desconectada se torna uma sessão ativa novamente.

**Sessão de usuário pendente**

Uma `sessão de usuário pendente` é uma sessão de espaço reservado que separa um ponto na máquina virtual com balanceamento de carga para o usuário. Como o processo de entrada pode levar de 30 segundos a cinco minutos, dependendo do perfil do usuário, essa sessão de espaço reservado garante que o usuário não seja expulso da sessão caso outro usuário conclua o processo de entrada primeiro.


### Máquinas virtuais no Azure

As VMs (máquinas virtuais) do Azure são um dos vários tipos de recursos de computação sob demanda escalonáveis oferecidos pelo Azure. Normalmente, você escolhe uma máquina virtual quando precisa de mais controle sobre o ambiente de computação do que as outras opções oferecem. Este artigo fornece informações sobre o que você deve considerar antes de criar uma máquina virtual, como criá-la e como gerenciá-la.

Uma máquina virtual do Azure oferece a flexibilidade da virtualização sem a necessidade de comprar e manter o hardware físico que a executa. No entanto, você ainda precisa manter a máquina virtual executando tarefas, como configurar, corrigir e instalar o software que será executado nela.

Máquinas virtuais do Azure podem ser usadas de várias maneiras. Alguns exemplos são:

* Desenvolvimento e teste – as máquinas virtuais do Azure oferecem uma maneira rápida e fácil de criar um computador com configurações específicas, necessárias para codificar e testar um aplicativo.
* Aplicativos na nuvem – como a demanda por seu aplicativo pode variar, pode fazer sentido, em termos econômicos, executá-lo em uma máquina virtual no Azure. Você paga por máquinas virtuais extras quando precisa delas e as desliga quando não são mais necessárias.
* Datacenter estendido – as máquinas virtuais em uma rede virtual do Azure podem ser facilmente conectadas à rede de sua organização.
O número de máquinas virtuais que o aplicativo usa pode ser escalado verticalmente e horizontalmente para atender às suas necessidades.

**O que é necessário considerar antes de criar uma máquina virtual?**

Há sempre uma infinidade de considerações de design quando você cria uma infraestrutura de aplicativos no Azure. Estes aspectos de uma máquina virtual são importantes de se considerar antes de começar:

- Os nomes de seus recursos
- O local onde os recursos são armazenados
- O tamanho da máquina virtual
- O número máximo de máquinas virtuais que podem ser criadas
- O sistema operacional que a máquina virtual executará
- A configuração da máquina virtual depois que ela for iniciada
- Os recursos relacionados que a máquina virtual precisa
- Partes de uma VM e como elas são cobradas
- Ao criar uma máquina virtual, você também está criando recursos que dão suporte à máquina virtual. Esses recursos vêm com seus próprios custos que devem ser considerados.

Os recursos padrão que dão suporte a uma máquina virtual e como são cobrados são detalhados na tabela a seguir:

Recurso   : Rede virtual	

Descricao : Para dar à sua máquina virtual a capacidade de se comunicar com outros recursos	

Custo     : Preço da Rede Virtual

---

Recurso   : Uma NIC (placa de interface de rede virtual)	

Descricao : Para se conectar à rede virtual	

Não há nenhum custo separado para NICs. No entanto, há um limite para quantas NICs você poderá usar com base no tamanho da VM. Dimensione sua VM adequadamente e faça referência aos preços da Máquina Virtual.

---

Recurso   : Um endereço IP privado e, às vezes, um endereço IP público.	

Descricao : Para comunicação e troca de dados em sua rede e com redes externas	

Preços de Endereços IP

---

Recurso   : NSG (grupo de segurança de rede)	

Descricao : Para gerenciar o tráfego de rede de e para sua VM. Por exemplo, talvez seja necessário abrir a porta 22 para acesso SSH, mas talvez você queira bloquear o tráfego para a porta 80. O bloqueio e a permissão de acesso à porta são feitos por meio do NSG.	
Não há encargos adicionais para grupos de segurança de rede no Azure.

---

Recurso   : Disco do sistema operacional e, possivelmente, discos separados para dados.	

Descricao : É uma prática recomendada manter seus dados em um disco separado do sistema operacional, caso você tenha uma VM com falha, você poderá desanexar o disco de dados e anexá-los a uma nova VM.	

Todas as novas máquinas virtuais têm um disco do sistema operacional e um disco local.

O Azure não cobra pelo armazenamento em disco local.

O disco do sistema operacional, que geralmente é 127GiB, mas é menor para algumas imagens, é cobrado na taxa regular para discos.

Você pode ver o custo para anexar discos baseados em Premium (baseado em SSD) e Standard (HDD) às suas máquinas virtuais na página de preços do Managed Disks.

---

Recurso   : Em alguns casos, uma licença para o sistema operacional	

Descricao : Para fornecer as execuções da máquina virtual para executar o sistema operacional	

O custo varia de acordo com o número de núcleos em sua VM, portanto, dimensione sua VM adequadamente. O custo pode ser reduzido por meio do Benefício Híbrido do Azure.

--- 

Disponibilidade

Há várias opções para gerenciar a disponibilidade de suas máquinas virtuais no Azure.

As zonas de disponibilidade são zonas fisicamente separados dentro de uma região do Azure. 

As zonas de disponibilidade garantem a conectividade da máquina virtual a pelo menos uma instância em pelo menos 99,99% do tempo ao ter duas ou mais instâncias implantadas em duas ou mais Zonas de Disponibilidade na mesma região do Azure.

Conjuntos de Dimensionamento de Máquinas Virtuais permitem criar e gerenciar um grupo de máquinas virtuais com balanceamento de carga. 

O número de instâncias de máquina virtual pode aumentar ou diminuir automaticamente em resposta à demanda ou a um agendamento definido. 

Os conjuntos de dimensionamento fornecem alta disponibilidade para seus aplicativos e permitem que você gerencie, configure e atualize muitas máquinas virtuais de forma centralizada. 

As máquinas virtuais em um conjunto de dimensionamento também podem ser implantadas em diversas zonas de disponibilidade, em uma única zona de disponibilidade ou regionalmente.


### Visão geral do Serviço de Aplicativos

O Serviço de Aplicativo do Azure é um serviço com base em HTTP para hospedagem de aplicativos Web, APIs REST e back-ends móveis. Você pode desenvolver na sua linguagem favorita, seja ela .NET, .NET Core, Java, Node.js, PHP ou Python. Os aplicativos são executados e escalados com facilidade em ambientes baseados no Windows e no Linux.

O Serviço de Aplicativo agrega o poder do Microsoft Azure ao seu aplicativo, incluindo segurança aprimorada, balanceamento de carga, dimensionamento automático e gerenciamento automatizado. Além disso, você pode aproveitar seus recursos de DevOps, como implantação contínua do Azure DevOps, GitHub, Docker Hub e outras fontes, gerenciamento de pacotes, ambientes de preparo, domínios personalizados e certificados TLS/SSL.

Com o Serviço de Aplicativo, você paga pelos recursos de computação do Azure que usar. Os recursos de computação usados são determinados pelo Plano do Serviço de Aplicativo no qual os aplicativos são executados. Para obter mais informações, confira Visão geral dos Planos do Serviço de Aplicativo do Azure.

**Por que usar o Serviço de Aplicativo?**

O Serviço de Aplicativo do Azure é uma oferta de PaaS (plataforma como serviço) totalmente gerenciada para desenvolvedores. Veja alguns dos principais recursos do Serviço de Aplicativo:

* Variedade de linguagens e estruturas – O Serviço de Aplicativo têm suporte de primeira classe para ASP.NET, ASP.NET Core, Java, Node.js, PHP e Python. Você também pode executar o PowerShell e outros scripts ou executáveis como serviços em segundo plano.
Ambiente de produção gerenciado – o Serviço de Aplicativo automaticamente corrige e mantém as estruturas do sistema operacional e de idiomas para você. Dedique seu tempo a escrever aplicativos incríveis e deixe o Azure se preocupar com a plataforma.

* Transporte em contêineres e Docker – converta seu aplicativo para Docker e hospede um contêiner personalizado do Windows ou do Linux no Serviço de Aplicativo. Execute os contêineres sidecar da sua escolha. Migre suas habilidades do Docker diretamente para o Serviço de Aplicativo.

* Otimização de DevOps – configure a integração e implantação contínuas com o Azure DevOps, o GitHub, o BitBucket, o Hub do Docker ou o Registro de Contêiner do Azure. Promova atualizações por meio de ambientes de preparo e teste. Gerencie aplicativos no Serviço de Aplicativo usando o Azure PowerShell ou a CLI (interface de linha de comando de plataforma cruzada).

* Escala global com alta disponibilidade - escale verticalmente ou horizontalmente de forma manual ou automática. Hospede os aplicativos em qualquer lugar na infraestrutura de datacenter global da Microsoft, e o SLA do Serviço de Aplicativo promete alta disponibilidade.

* Conexões com plataformas SaaS e dados locais – Escolha entre centenas de conectores para sistemas corporativos (como SAP), serviços SaaS (como Salesforce) e serviços de Internet (como Facebook). Acesse dados locais usando Conexões Híbridas e a Rede Virtual do Azure.

* Segurança e conformidade - o Serviço de Aplicativo está em conformidade com ISO, SOC e PCI. Crie Restrições de endereço IP e identidades de serviço gerenciadas. Proteja-se contra apropriação de subdomínios.

* Autenticação - Autenticar usuários usando o componente de autenticação interno. Autenticar usuários com Microsoft Entra ID, Google, Facebook, X ou contas Microsoft.

* Modelos de aplicativos - escolha dentre uma lista abrangente de modelos de aplicativos no Azure Marketplace, como WordPress, Joomla e Drupal.

* Integração do Visual Studio e do Visual Studio Code – Ferramentas dedicadas no Visual Studio e no Visual Studio Code simplificam o trabalho de criar, implantar e depurar.

* Integração de ferramentas Java – Desenvolva e implante no Azure sem deixar suas ferramentas de desenvolvimento favoritas, como Maven, Gradle, Visual Studio Code, IntelliJ e Eclipse.

* Recursos móveis e de API – O Serviço de Aplicativo fornece suporte pronto para uso ao CORS para cenários de API RESTful e simplifica os cenários de aplicativos móveis permitindo autenticação, sincronização de dados offline, notificações por push e muito mais.

* Código sem servidor – Execute um snippet de código ou um script sob demanda sem a necessidade de provisionar explicitamente ou gerenciar a infraestrutura, e pague somente pelo tempo de computação usado pelo seu código. (Consulte Azure Functions.)

Além do Serviço de Aplicativo, o Azure oferece outros serviços que podem ser usados para hospedar sites e aplicativos Web. 

Para a maioria dos cenários, o Serviço de Aplicativo é a melhor opção. Para uma arquitetura de microsserviço, considere o Azure Spring Apps e o Service Fabric. 

Se você precisar de mais controle sobre as VMs nas quais o seu código é executado, considere as Máquinas Virtuais do Azure. 

Para saber mais sobre como escolher entre esses serviços do Azure, confira Comparação entre o Serviço de Aplicativo do Azure, Máquinas Virtuais, Service Fabric e Serviços de Nuvem do Azure.

**Serviço de Aplicativo no Linux**

O Serviço de Aplicativo também pode hospedar aplicativos Web nativamente no Linux em pilhas de aplicativos compatíveis. Ele também pode executar contêineres personalizados do Linux (também conhecidos como Aplicativo Web para Contêineres).

**Linguagens e estruturas internas**

O Serviço de Aplicativo no Linux dá suporte a várias imagens internas específicas da linguagem. Basta implantar o código. As linguagens com suporte incluem: Node.js, Java (Tomcat, JBoss ou com um servidor Web inserido), PHP, Python e .NET Core. Execute az webapp list-runtimes --os linux para exibir as linguagens mais recentes e as versões com suporte. Se não houver suporte para o runtime de que o seu aplicativo precisa nas imagens internas, implante-o com um contêiner personalizado.

Os runtimes desatualizados são removidos periodicamente das folhas Criação e Configuração dos aplicativos Web no portal. Esses runtimes ficam ocultos no portal quando eles são preteridos pela organização de manutenção ou apresentam vulnerabilidades significativas. Essas opções são ocultadas para direcionar os clientes aos runtimes mais recentes, onde terão mais sucesso.

Quando um runtime desatualizado estiver oculto no portal, qualquer um dos sites existentes que usam essa versão continuará a ser executado. Se um runtime for totalmente removido da plataforma do Serviço de Aplicativo, seus proprietários de assinatura do Azure receberão um aviso por email antes da remoção.

Se você precisar criar outro aplicativo Web com uma versão de runtime desatualizada que não é mais exibida no portal, consulte os guias de configuração de linguagem para obter instruções sobre como acessar a versão de runtime do seu site. Você pode usar a CLI do Azure para criar outro site com o mesmo runtime. Como alternativa, use o botão Exportar Modelo na folha do aplicativo Web no portal para exportar um modelo do ARM do site. Você pode reutilizar este modelo para implantar um novo site com o mesmo runtime e a mesma configuração.

**Limitações**

Não há suporte para o Serviço de Aplicativo no Linux com o tipo de preço Compartilhado.

O portal do Azure só mostra os recursos que atualmente funcionam em aplicativos do Linux. À medida que os recursos são habilitados, eles são ativados no portal.

Quando implantados nas imagens internas, o código e o conteúdo recebem um volume de armazenamento para o conteúdo da Web, com suporte do Armazenamento do Azure. A latência do disco desse volume é maior e mais variável do que a latência do sistema de arquivos do contêiner. Aplicativos que exigem acesso intensivo e somente leitura a arquivos de conteúdo podem se beneficiar da opção de contêiner personalizado, que coloca os arquivos no sistema de arquivos do contêiner em vez de no volume de conteúdo.

**Ambiente do Serviço de Aplicativo**

O Ambiente do Serviço de Aplicativo é um recurso do Serviço de Aplicativo do Azure que oferece um ambiente totalmente isolado e dedicado para executar aplicativos do Serviço de Aplicativo com segurança aprimorada em grande escala. 

Ao contrário da oferta do Serviço de Aplicativo, onde a infraestrutura de suporte é compartilhada, no Ambiente do Serviço de Aplicativo o poder de computação é dedicado a um único cliente.

Para obter mais informações sobre as diferenças entre o Ambiente do Serviço de Aplicativo e o Serviço de Aplicativo, consulte a comparação.

### O que são os serviços de IA do Azure?

Os serviços de IA do Azure ajudam desenvolvedores e organizações a criar rapidamente aplicativos inteligentes, de ponta, prontos para o mercado e responsáveis com APIs e modelos prontos para uso, pré-construídos e personalizáveis. Os aplicativos de exemplo incluem processamento de idioma natural para conversas, pesquisa, monitoramento, tradução, fala, visão e tomada de decisão.

|Serviço|Descrição|
|-------|---------|
|Ícone da Pesquisa de IA do Azure Pesquisa de IA do Azure|	Insira a pesquisa em nuvem habilitada para IA nos seus aplicativos Web e móveis.|
|Ícone do Serviço OpenAI do Azure OpenAI do Azure|		Execute uma ampla variedade de tarefas de linguagem natural.|
|Ícone do serviço de bot Serviço de Bot	|			Crie bots e conecte-os entre canais.|
|Ícone da Segurança do conteúdo Segurança de Conteúdo|		Um serviço de IA que detecta conteúdo indesejado.|
|Ícone de Visão Personalizada Visão Personalizada|		Personalize o reconhecimento de imagem para o seu negócio.|
|Ícone da Informação de Documentos Informação de Documentos|	Transforme documentos em soluções inteligentes baseadas em dados.|
|Ícone de Detecção Facial Detecção Facial|			Detectar e identificar pessoas e emoções em imagens.|
|Ícone da Leitura Avançada Leitura Avançada|			Ajudar os usuários a ler e compreender texto.|
|Ícone da Linguagem Linguagem|					Criar aplicativos com recursos líderes do setor de reconhecimento de linguagem natural.|
|Ícone do Serviço Cognitivo do Azure para Fala Fala|		Conversão de fala em texto, conversão de texto em fala, tradução e reconhecimento de locutor.|
|Ícone do Tradutor Tradutor|					Use tecnologia de tradução com tecnologia de IA para traduzir mais de 100 idiomas e dialetos em uso, em risco e ameaçados.|
|Ícone do Video Indexer Video Indexer|				Extrair insights acionáveis de seus vídeos.|
|Ícone do Serviço Cognitivo do Azure para Visão Visão|		Analisar o conteúdo em imagens e vídeos.|

Os serviços de IA do Azure a seguir estão agendados para desativação. Esses serviços ainda estão disponíveis para aplicativos existentes, mas não use-os para novos aplicativos de IA:

|Serviço|Descrição|
|-------|---------|
|Detector de Anomalias Detector de Anomalias (desativado)|		Identificar possíveis problemas no início.|
|Ícone do Content Moderator Content Moderator (desativado)|		Detectar conteúdos potencialmente ofensivos ou indesejados.|
|Ícone de Reconhecimento vocal Reconhecimento de linguagem (desativado)|	Entender a linguagem natural nos seus aplicativos.|
|Ícone do Assistente de Métricas Assistente de Métricas (desativado)|	Um serviço de IA que detecta conteúdo indesejado.|
|Ícone do Personalizador Personalizador (desativado)|			Crie experiências avançadas e personalizadas para cada usuário.|
|Ícone do QnA Maker QnA Maker (desativado)|				Transformar as informações em perguntas e respostas de fácil navegação.|

### Azure Cosmos DB

"O OpenAI depende do Cosmos DB para dimensionar dinamicamente seu serviço ChatGPT – um dos aplicativos consumidores que mais crescem –, permitindo alta confiabilidade e baixa manutenção." – Satya Nadella, presidente e diretora executiva da Microsoft

Atualmente, os aplicativos precisam ser altamente responsivos e estar sempre online. Eles devem responder em tempo real a grandes alterações no uso no horário de pico, armazenar volumes de dados crescentes e disponibilizar esses dados aos usuários em milissegundos. Para obter baixa latência e alta disponibilidade, instâncias desses aplicativos precisam ser implantadas em datacenters próximos aos seus usuários.

O surgimento de aplicativos com tecnologia de IA criou outra camada de complexidade, porque muitos desses aplicativos integram uma infinidade de armazenamentos de dados. 

Por exemplo, algumas organizações criaram aplicativos que se conectam simultaneamente ao MongoDB, Postgres, Redis e Gremlin. 

Esses bancos de dados diferem no fluxo de trabalho de implementação e nos desempenhos operacionais, representando complexidade extra para dimensionar aplicativos.

O Azure Cosmos DB simplifica e agiliza o desenvolvimento de aplicativos, sendo o único banco de dados para suas necessidades de dados operacionais, desde o cache distribuído replicado geograficamente até o armazenamento de backup para indexação de vetor e pesquisa. Ele fornece a infraestrutura de dados para aplicativos modernos, como Agente de IA, comércio digital, Internet das Coisas e gerenciamento de reservas. Ele acomoda todos os seus modelos de dados operacionais, incluindo relacional, documento, vetor, chave-valor, grafo e tabela.

Um banco de dados de IA que fornece recursos líderes do setor...
...de graça

O Azure Cosmos DB é um banco de dados NoSQL, relacional e vetorial totalmente gerenciado. Ele oferece tempos de resposta de milissegundos de um dígito, escalabilidade automática e instantânea, junto com velocidade garantida em qualquer escala. A continuidade dos negócios é garantida com a disponibilidade com suporte de SLA e segurança de nível empresarial.

O desenvolvimento de aplicativos é mais rápido e produtivo graças a:

- Distribuição de dados de várias regiões turnkey em qualquer lugar do mundo
- APIs de software livre
- SDKs para idiomas populares

Funcionalidades de banco de dados de IA, como banco de dados vetorial integrado ou integração perfeita com os Serviços de IA do Azure para dar suporte à Geração Aumentada de Recuperação

Query Copilot para gerar consultas NoSQL com base em seus prompts de linguagem natural (versão prévia)

Como um serviço totalmente gerenciado, o Azure Cosmos DB retira a administração do banco de dados de suas mãos com gerenciamento automático, atualizações e aplicação de patch. Ele também lida com o gerenciamento de capacidade com opções econômicas de escala automática e sem servidor que respondem às necessidades do aplicativo para corresponder à capacidade com demanda.

As seguintes opções gratuitas estão disponíveis:

- A camada gratuita de vida do Azure Cosmos DB fornece 1.000 RU/s de taxa de transferência e 25 GB de armazenamento gratuitos.
- O Azure AI Advantage oferece 40.000 RU/s de taxa de transferência por 90 dias (equivalente a até US$ 6.000) para clientes do Azure AI ou do GitHub Copilot.
- Experimente o Azure Cosmos DB gratuitamente por 30 dias sem criar uma conta do Azure; nenhum compromisso é seguido quando o período de avaliação termina.

...para mais do que apenas aplicativos de IA

Além da IA, o Azure Cosmos DB também deve ser seu banco de dados preferencial para uma variedade de casos de uso, incluindo varejo e marketing, IoT e telemática, jogos, redes sociais, personalização, entre outros. O Azure Cosmos DB está bem posicionado para soluções que lidam com grandes quantidades de dados, leituras e gravações em escala global com tempos de resposta quase reais. A alta disponibilidade garantida, a alta taxa de transferência, a baixa latência e a consistência ajustável do Azure Cosmos DB são grandes vantagens ao criar esses tipos de aplicativos.

**Para quais tipos de aplicativos o Azure Cosmos DB é uma boa opção**

Esquema flexível para desenvolvimento iterativo. Por exemplo, os aplicativos que desejam adotar práticas modernas flexíveis do DevOps e acelerar as linhas do tempo de implantação de recursos.

Cargas de trabalho sensíveis à latência. Por exemplo, Personalização em tempo real.

Cargas de trabalho altamente elásticas. Por exemplo, plataforma de reserva de concertos.

Cargas de trabalho de alta taxa de transferência. Por exemplo, estado/telemetria do dispositivo IoT.

Cargas de trabalho críticas de missão altamente disponíveis. Por exemplo, aplicativos Web voltados para o cliente.

Para quais tipos de aplicativos o Azure Cosmos DB é um ajuste ruim

Cargas de trabalho analíticas (OLAP). Por exemplo, análise interativa, de streaming e em lotes para habilitar cenários de Cientista de 

Dados/Analista de Dados. Em vez disso, considere o Microsoft Fabric.

Aplicativos altamente relacionais. Por exemplo, aplicativos CRM de rótulo branco. Considere o SQL do Azure, o Banco de Dados do Azure para MySQL ou o Banco de Dados do Azure para PostgreSQL.

...com confiabilidade e flexibilidade incomparáveis

**Velocidade garantida em qualquer escala**

Obtenha taxa de transferência e velocidade com suporte de SLA incomparáveis, acesso global rápido e elasticidade instantânea.

Acesso em tempo real com latências de leitura e gravação rápidas globalmente e taxa de transferência e consistência com suporte de SLAs

Gravações de várias regiões e distribuição de dados em qualquer região do Azure com apenas um clique.

Dimensione de maneira independente e elástica o armazenamento e a taxa de transferência em qualquer região do Azure – mesmo durante picos de 
tráfego imprevisíveis – para ter uma escala ilimitada no mundo todo.

**Desenvolvimento simplificado de aplicativos**

Compile rapidamente usando APIs de código aberto, vários SDKs, dados sem esquema e análise sem ETL sobre dados operacionais.

Profundamente integrado aos principais serviços do Azure usados no desenvolvimento de aplicativos modernos (nativos de nuvem), incluindo o Azure Functions, o Hub IoT, o AKS (Serviço de Kubernetes do Azure), o Serviço de Aplicativo e muito mais.

Escolha entre várias APIs de banco de dados, incluindo a API nativa para NoSQL, MongoDB, PostgreSQL, Apache Cassandra, Apache Gremlin e Tabela.

Use o Azure Cosmos DB como banco de dados de IA unificado para modelos de dados como relacional, documento, vetor, chave-valor, grafo e tabela.

Compile aplicativos na API para NoSQL usando as linguagens de sua escolha com SDKs para .NET, Java, Node.js e Python. Ou sua escolha de drivers para qualquer uma das outras APIs de banco de dados.

O feed de alterações torna fácil rastrear e gerenciar alterações em contêineres de banco de dados e criar eventos disparados com o Azure Functions.

O serviço sem esquema do Azure Cosmos DB indexa automaticamente todos os seus dados, independentemente do modelo de dados, para fornecer consultas extremamente rápidas.

**Pronto para necessidades críticas**

Garanta a continuidade dos negócios, a disponibilidade de 99,999% e a segurança de nível empresarial para cada aplicativo.

O Azure Cosmos DB oferece um conjunto abrangente de SLAs, incluindo disponibilidade líder do setor em todo o mundo.

Distribua facilmente os dados para qualquer região do Azure com a replicação automática de dados. Aproveite o tempo de inatividade zero com gravações de várias regiões ou o RPO 0 quando você usa a coerência forte.

Aproveite a criptografia de nível empresarial em repouso com chaves autogerenciadas.

O controle de acesso baseado em função do Azure mantém seus dados seguros e oferece controle refinado.

**Totalmente gerenciado e econômico**

Gerenciamento de banco de dados de ponta a ponta, com escala e sem servidor que corresponda ao seu aplicativo e às necessidades de TCO (custo total de propriedade).

Serviço de banco de dados totalmente gerenciado. Automático, sem toque, manutenção, aplicação de patches e atualizações, economizando tempo e dinheiro dos desenvolvedores.

Opções econômicas para cargas de trabalho imprevisíveis ou esporádicas de qualquer tamanho ou escala, permitindo que os desenvolvedores comecem facilmente sem precisar planejar ou gerenciar a capacidade.

O modelo sem servidor oferece a cargas de trabalho com picos de uso um serviço automático e responsivo para gerenciar o excesso de tráfego sob demanda.

A taxa de transferência provisionada de dimensionamento automático escala a capacidade de modo automático e instantâneo para cargas de trabalho imprevisíveis, ao mesmo tempo em que mantém os SLAs.

### Azure Functions

O Azure Functions é uma solução sem servidor que permite que você escreva menos código, mantenha menos infraestrutura e economize nos custos. Em vez de se preocupar com a implantação e manutenção de servidores, a infraestrutura de nuvem fornece todos os recursos atualizados necessários para manter seus aplicativos em execução.

Você se concentra no código que mais importa para você, na linguagem mais produtiva para você, e o Azure Functions manipula o restante.

Para obter a melhor experiência com a documentação do Functions, escolha sua linguagem de desenvolvimento preferida na lista de linguagens nativas do Functions na parte superior do artigo.

**Cenários**

O Functions fornece um conjunto abrangente de gatilhos e associações controlados por eventos que conectam suas funções a outros serviços sem precisar escrever código extra.


|Se desejar...|	então…|
|-------------|-------|
|Processar uploads de arquivo|			Executar o código quando um arquivo for carregado ou alterado no armazenamento de blobs.|
|Processar dados em tempo real|			Capturar e transformar dados de fluxos de origem de eventos e IoT a caminho do armazenamento.|
|Inferir em modelos de dados|			Efetue pull de texto de uma fila e apresente-o a vários serviços de IA para análise e classificação.|
|Executar tarefa agendada|			Executar código de limpeza de dados em intervalos de tempo predefinidos.|
|Criar uma API Web escalonável|			Implemente um conjunto de pontos de extremidade REST para seus aplicativos Web usando gatilhos HTTP.|
|Criar um fluxo de trabalho sem servidor|		Criar um fluxo de trabalho controlado por eventos a partir de uma série de funções usando Durable Functions.|
|Responder a alterações no banco de dados|	Execute a lógica personalizada quando um documento for criado ou atualizado no Azure Cosmos DB.|
|Criar sistemas de mensagens confiáveis|		Processe filas de mensagens usando o Armazenamento de Filas, o Barramento de Serviço ou os |Hubs de Eventos.|

**Ciclo de vida de desenvolvimento**

Com o Functions, você escreve seu código de função em sua linguagem preferida usando suas ferramentas de desenvolvimento favoritas e implanta seu código na nuvem do Azure. O Functions fornece suporte nativo para desenvolvimento em C#, Java, JavaScript, PowerShell, Python, além da capacidade de usar mais linguagens, como Rust e Go.

O Functions integra-se diretamente ao Visual Studio, Visual Studio Code, Maven e outras ferramentas de desenvolvimento populares para habilitar implantações e depuração contínuas.

O Functions também se integra ao Azure Monitor e ao Azure Application Insights para fornecer telemetria de runtime abrangente e análise de suas funções na nuvem.

**Opções de hospedagem**

O Functions fornece uma variedade de opções de hospedagem para suas necessidades comerciais e carga de trabalho de aplicativo. As opções de hospedagem de escala controladas por eventos variam de totalmente sem servidor, em que você paga apenas pelo tempo de execução (Plano de Consumo), a instâncias sempre quentes e prontas para tempos de resposta mais rápidos (Plano Premium).

Quando você tiver recursos de hospedagem do Serviço de Aplicativo em excesso, poderá hospedar suas funções em um plano do Serviço de Aplicativo existente. Esse tipo de plano de hospedagem dedicado também é uma boa opção quando você precisa de comportamentos de escala e custos de suas funções.

Se você quiser ter controle total sobre o ambiente e as dependências do Functions Runtime, poderá até mesmo implantar suas funções em contêineres que podem ser totalmente personalizados. Seus contêineres personalizados podem ser hospedados pelo Functions, implantados como parte de uma arquitetura de microsserviços em Aplicativos de Contêiner do Azure ou até mesmo auto-hospedados no Kubernetes.

As Durable Functions são um recurso do Azure Functions que permite escrever funções com estado em um ambiente de computação sem servidor. A extensão permite definir fluxos de trabalho com estado pela escrita de funções de orquestrador e entidades com estado pela escrita de funções de entidade usando o modelo de programação do Azure Functions. Nos bastidores, a extensão gerencia o estado, os pontos de verificação e as reinicializações para você, permitindo que você se concentre na lógica de negócios.

**Padrões de aplicativo**

O principal caso de uso das Durable Functions é simplificar requisitos complexos de coordenação com estado em aplicativos sem servidor. As seguintes seções descrevem padrões de aplicativo típicos que podem se beneficiar com as Durable Functions:

**Encadeamento de funções**

- Fan-out/fan-in
- APIs HTTP assíncronas
- Monitoring
- Interação humana
- Agregador (entidades com estado)

Comparar o Microsoft Power Automate com os Aplicativos Lógicos do Azure

O Power Automate e os Aplicativos Lógicos do Azure são ambos serviços de integração centrados no designer que podem criar fluxos de trabalho. Ambos os serviços se integram a vários aplicativos SaaS e empresariais.

O Power Automate é compilado na plataforma de Aplicativos Lógicos do Azure. Ambos fornecem designers e fluxo de trabalho e conectores similares.

O Power Automate capacita qualquer trabalhador a realizar integrações simples (por exemplo, um processo de aprovação em uma biblioteca de documentos do SharePoint) sem passar pelos desenvolvedores nem pelo departamento de TI. Os Aplicativos Lógicos também podem permitir integrações avançadas (por exemplo, processos B2B), em que o Azure DevOps de nível empresarial e práticas de segurança são necessárias. É comum que um fluxo de trabalho de negócios aumente de complexidade ao longo do tempo.



















