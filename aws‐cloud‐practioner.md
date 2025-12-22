# AWS

## Certificação: Cloud Practioner

### AWS Marketplace

Existem muitos tipos de aplicações e contextos de negócio para uso imediato.

Útil para comercializar alguma aplicação feita pelo cliente.

### Região

A Nuvem AWS abrange aproximadamente 105 zonas de disponibilidade em 33 regiões geográficas em todo o mundo. (esses números vêm 
aumentando a cada ano).

Uma região pode abranger mais de 1 país e 1 país pode ter mais de 1 região, dependendo da quantidade de clientes, localização, 
questões geopolíticas e estratégia de expansão da AWS.

A região de São Paulo atualmente é composta por 3 zonas de disponibilidade, cada zona de disponibilidade pode ser composta por um 
ou mais data centers agrupados e isolados logicamente para garantir a alocação de serviços de forma redundante na mesma Região e 
garantir a alta disponibilidade e resiliência das aplicações. Além disso, a Região pode conter data centers em redes de borda próximos 
aos usuários para fazer cache de conteúdo e melhorar a latência das aplicações. Esses data centers não podem ser utilizados como 
zona de disponibilidade para a implementação direta como serviços como o EC2 , RDS, etc, apenas são utilizados por serviços como 
o CloudFront ou ApiGateway para fazer cache de arquivos e dados.

### sobre transferência de dados

As transferências de dados entre regiões e zonas da AWS podem incorrer em custos adicionais. 

A transferência entre regiões diferentes é geralmente mais cara devido às taxas de saída de dados. 

Transferências dentro da mesma região, mas entre zonas de disponibilidade diferentes, podem ter 
custos menores, dependendo da região e do tipo de serviço. 

Não há cobrança pela transferência de dados da Internet para AWS. 

É essencial entender a estrutura de preços da AWS para otimizar o uso de recursos 
e minimizar despesas. O uso de serviços como o Amazon CloudFront ou a configuração adequada de serviços pode ajudar a reduzir 
custos de transferência de dados.

Nem todo tráfego é cobrado.

Transferências entre regiões diferentes é geralmente mais cara devido às taxas de saída de dados.

### aplicações resilientes

As boas práticas orientam a espalhar os recursos em zonas de disponibilidade diferentes. 

Se ocorrer problema numa das zonas, as outras devem estar ativas para responderem as demandas 
da aplicação com o mínimo impacto possível.

Distribuir as instâncias em duas VPCs diferentes e dentro da mesma zona de disponibilidade 
não garante a resiliência, se a AZ ficar indisponível, as duas VPCs também ficarão e impactarão a aplicação.

Fazer uso do CloudFront ajuda a melhorar a performance na distribuição de conteúdo, se a origem da informação 
estiver numa única AZ e a mesma ficar indisponível, mesmo como o uso do CloudFront, a aplicação poderá ser impactada.

Utilizar o Auto Scaling para subir uma máquina sempre que a outra cair garante que um recurso esteja disponível, 
entretanto, se estiver numa única AZ que apresenta problema, corre o risco de ficar indisponível.

### Método de pagamento padrão AWS

A forma de pagamento padrão dos serviços da AWS é conforme o uso, onde os clientes pagam apenas pelo que consomem. 

Esse modelo, conhecido como "pay-as-you-go", oferece flexibilidade, pois não exige contratos de longo prazo ou compromissos antecipados. 

Ele permite dimensionar recursos conforme a demanda, evitando gastos excessivos em infraestrutura desnecessária. 

Além disso, a AWS oferece uma ampla gama de opções de pagamento, como faturamento mensal, pagamento por hora ou 
por segundo, permitindo que os clientes escolham a opção que melhor se adapta às suas necessidades. 

Isso possibilita controlar custos, otimizar recursos e pagar somente pelo valor utilizado.


### Existem cinco formas de pagar a Amazon EC2 instances: On-Demand, Savings Plans, Reserved Instances,  Spot Instances, Dedicate Host.

On-demand - paga somente pelo uso, recomendado quando ainda não se sabe a quantidade de recursos necessários para uma aplicação. 
Tem alta disponibilidade e o maior custo de todos as formas.
O Sob demanda (on Demand) é cobrado por hora, indicado quando não é possível estimar o custo para cargas desconhecidas.

Reserved - paga por um contrato pré-estabelecido, recomendado quando é possível estimar o uso por 1 ou 3 anos, 
Tem alta disponibilidade e economia de custo quando comparado ao on-demand.
Indicado para casos onde é possível prever o uso em períodos de 1 ou 3 anos permitindo 
a contratação antecipada. Apresenta maior economia comparado ao Sob demanda.
é recomendado quando já existe uma previsão de uso de no mínimo 1 ano.

Spot - paga  pelo uso dos recursos não utilizados pelos outros modelos, recomendado para processos que não precisam ser online, 
podendo ser executados apenas quando há infraestrutura fica disponível, 
Não garante alta disponibilidades e o menor custo de todos os meios.
Indicado para casos onde é permitido que o processo seja interrompido e não precise de alta disponibilidade, 
sendo executado quando algum recurso estiver disponível. Apresenta maior economia comparado aos demais modelos.
é recomendado para processos que não requerem provisionamento imediato.

Dedicated Host (Hosts Dedicados) -  Indicado quando é necessário utilizar uma máquina física de maneira exclusiva pelo cliente.
Como o tempo de piloto é de apenas 2 meses e ainda não temos dimensão da quantidade de usuários e de quantas 
instâncias de máquinas serão utilizadas, o plano On-Demand é o mais indicado.
Dedicated Hosts é indicado quando você necessita de servidores físicos dedicados.

### Plano de suporte

Apenas o plano de suporte enterprise oferece o gerenciamento de contas técnico.

Existem várias configurações de serviços de acordo com cada plano de suporte.

Os planos vigentes são Basic, Developer, Business, Enterprise on ramp e Enterprise.

As características que variam em cada plano são as seguintes:

- Verificação de práticas recomendas do AWS Trusted Advisor

- Suporte técnico aprimorado

- Tempo de resposta

- Orientações de arquitetura

- Gerenciamento programático de casos

- Suporte a software de terceiros

- Programas proativos e autoatendimento

- Gerenciamento de contas técnico

- Treinamento

- Assistência à conta

- Preço

Os planos de suporte são o Basic, Developer, Business, Enterprise on-ramp(novo) e Enterprise

Para o Basic e Developer não há menção de tempo de resposta para sistema de produção inativo, 
pois esse planos não são recomendados para cargas de produção.

Para o Business é menos de 1 horas

Para o Enterprise on-ramp é menos de 30 minutos

Para o Enterprise é menos de 15 minutos

Recomendo estudar e comparar as diferenças dos planos diretamente no site da AWS

https://aws.amazon.com/pt/premiumsupport/plans/?nc=sn&loc=1

### O AWS MFA 

Multi Factor Authentication adiciona uma camada a mais no processo de autenticação no login pelo Console

### O que é o MFA - Multi-Factor-Authentication (Autenticação Multi Fator)?

Um serviço que inclui uma etapa a mais no processo de autenticação de acesso a conta da AWS através do Console Web. 
Autenticação Multi Fator deve ser habilitada com algum dispositivo de terceiros para a proteção do acesso via console. 
Um exemplo é o Google Authenticator, que gera um código numérico a cada minutos que deve ser utilizado no login.

Além do processo de login, o MFA pode ser utilizado em outros processos, como:

- Deleção de bucktes do S3

- Login pelo Cognito para usuários finais em aplicações web e mobile

### O AWS AMI 

Amazon Machine Images (AMIs) são pré-configurações de uma lista de sistemas operacionais para a instalação instantânea em instâncias EC2

### O AWS OpsWorks 

é um serviço de gerenciamento de configurações que oferece instâncias gerenciadas do Chef e do Puppet. 
O Chef e o Puppet são plataformas de automação que permitem usar código para automatizar a configuração de servidores. 
O OpsWorks permite usar o Chef e o Puppet para automatizar a forma como os servidores são configurados, 
implantados e gerenciados em instâncias do Amazon EC2 ou ambientes de computação no local

### AWS workspaces 

oferece desktops virtuais windows e linux para de acordo com a necessidade.

### pergunta 
 **Após avaliar diversos cenários para infraestrutura, uma empresa optou por não autorizar o uso de computação compartilhada.**
 **No entanto, ela busca uma solução na AWS que preserve as características de simplicidade, agilidade e elasticidade,** 
 **enquanto utiliza servidores físicos dedicados.** 
 **Qual serviço atende a essa necessidade?**

Hosts Dedicados na AWS são servidores físicos isolados que podem ser usados para executar instâncias de máquinas virtuais. Eles oferecem 
controle total sobre a alocação de recursos, permitindo que você atenda a requisitos de conformidade e licenciamento. 
Hosts Dedicados são 
ideais para cargas de trabalho que precisam de isolamento total, como bancos de dados sensíveis ou ambientes licenciados por núcleo. 
Eles oferecem visibilidade granular de recursos, controle de capacidade e previsibilidade de desempenho. 
No entanto, o uso de Hosts 
Dedicados pode ser mais caro do que o modelo de instâncias virtuais compartilhadas, como EC2.

Hosts reservardos e EC2 dedicados não existem

O EC2 pode ser utilizado com o meio de pagamento Reserved, onde é possível reservar as instâncias necessárias por um período de 1 a 3 e 
ter uma economia de aproximadamente 72% se comparado ao meio OnDemand, entretanto é uma forma virtualizada e consumir os serviços de 
infraestrutura e não atenderia o requisito acima.


### Auto Scalling 

você pode configurar qual é a melhor estratégia para escalar sua aplicação, 
incluindo e retirando máquinas, de acordo com a demanda de recursos, aumentando a disponibilidade e reduzindo custos.

O AWS Auto Scaling monitora os aplicativos e ajusta automaticamente a capacidade para manter um 
desempenho constante e previsível pelo menor custo possível. Com o AWS Auto Scaling, é fácil 
configurar a escalabilidade de aplicativos para vários recursos em diversos serviços.

### AWS ELB - Elastic Load Balancer 

garante o balanceamento das cargas entre as instâncias, entretanto não é ele que inclui e retirar 
máquinas de acordo com a demanda. É uma peça adicional para essa arquitetura para direcionar o 
tráfego assim que a máquina for provisionada pelo Auto Scalling Group.

é um serviço da AWS que distribui automaticamente o tráfego de aplicativos entre várias instâncias de EC2 ou recursos em várias zonas 
de disponibilidade, garantindo alta disponibilidade e escalabilidade. Existem dois tipos principais de ELB: o Application Load Balancer 
(ALB), que opera no nível da camada de aplicação e é ideal para rotear tráfego HTTP/HTTPS, e o Network Load Balancer (NLB), que opera 
na camada de transporte e oferece latência ultrabaixa para tráfego TCP/UDP. O ELB melhora a disponibilidade de aplicativos e melhora a 
distribuição de carga, proporcionando uma experiência de usuário mais confiável e eficiente.

### EBS Snapshot - Elastic Block Storage Snapshot

é uma fotografia do block storage que pode ser usado para diversas finalidades, porém para o processo de Auto Scalling, 
o ideal é usar uma imagem através do AMI.

### AWS Fargate 

é um serviço de computação sem servidor que facilita a execução de containers. 

Ele permite aos desenvolvedores concentrarem-se na criação e implantação de aplicações, enquanto a AWS gerencia a infraestrutura subjacente. 

Com o Fargate, os containers são escalados automaticamente, e você paga apenas pelo uso efetivo de recursos. 
Isso simplifica o gerenciamento e a escalabilidade de cargas de trabalho de contêineres, oferecendo flexibilidade e eficiência na 
implantação de aplicações em ambientes de nuvem.

### Amazon Elastic Container Service (Amazon ECS) 

é um serviço totalmente gerenciado de orquestração de contêineres que ajuda a implantar, gerenciar e escalar facilmente aplicações 
conteinerizadas.

O ECS (Elastic Container Service) e EKS (Elastic Kubernetes Service) são serviços de orquestração de contêineres que facilitam a 
implantação, gerenciamento e escalabilidade de aplicativos em contêineres.

O ECS permite executar contêineres diretamente na infraestrutura da AWS, com foco na simplicidade e integração com outros serviços 
da AWS. Por outro lado, o EKS oferece uma experiência gerenciada do Kubernetes na AWS, permitindo a orquestração de contêineres em 
um ambiente altamente escalável e flexível.

O Amazon Elastic Container Service (Amazon ECS) é um serviço de orquestração de containers da AWS que simplifica a implantação, 
gerenciamento e escalabilidade de aplicativos baseados em containers. Ele permite que você execute containers Docker de maneira 
eficiente e escalável, gerenciando automaticamente a infraestrutura subjacente. O ECS oferece opções flexíveis de implantação, 
como a execução de tarefas individuais ou serviços altamente disponíveis, que distribuem e escalonam containers em clusters de 
instâncias EC2 ou usando o serviço gerenciado AWS Fargate. Isso facilita a criação, execução e escalabilidade de aplicativos 
contêinerizados com alto desempenho e disponibilidade.

O Amazon Elastic Container Service (ECS) é um serviço gerenciado de orquestração de contêineres que permite implementar, gerenciar 
e escalonar facilmente milhares de contêineres Docker. Ao combinar o ECS com práticas de CI/CD (integração contínua e entrega contínua), 
é possível automatizar a implantação de contêineres. Use serviços como AWS CodePipeline, CodeBuild e CodeDeploy para criar pipelines 
de CI/CD que testam, constroem e implantam automaticamente imagens de contêineres em clusters ECS. Isso oferece um fluxo contínuo de 
implantações, garantindo uma abordagem ágil e confiável para lidar com grandes volumes de contêineres em ambientes de produção.

### Amazon Elastic Kubernetes Service (Amazon EKS) 

executa o plano de controle e orquestração de containers com Kubernetes em várias zonas de disponibilidade, detecta automaticamente 
e substitui nós do plano de controle com problemas de integridade e oferece atualizações e aplicação de patches sob demanda e sem 
tempo de inatividade.

### Amazon Elastic Container Registry (Amazon ECR) 

é um registro de contêiner totalmente gerenciado que facilita o armazenamento, o gerenciamento, o compartilhamento e a implantação 
de imagens e artefatos de contêiner em qualquer lugar

### Essa é uma sequência lógica numa esteira de desenvolvimento:

CodeCommit - Gerenciamento dos fontes através de funções do Git.

CodeBuild - Compilação e Testes automatizados. É utilizado para compilar os aplicativos numa esteira de CI/CD

AWS CodeBuild é um serviço gerenciado de compilação e teste contínuos que automatiza a criação, teste e validação de código-fonte. 
Ele suporta diversas linguagens e ambientes de desenvolvimento, permitindo a integração com várias ferramentas de desenvolvimento. 
O CodeBuild é configurado por meio de arquivos de compilação, integrando-se perfeitamente a pipelines de CI/CD. 
Ele oferece escalabilidade sob demanda, processamento paralelo e integração com outros serviços AWS. Isso agiliza o processo de 
desenvolvimento, garantindo a qualidade do código e facilitando a entrega contínua de software.

CodeDeploy - Implantação.

### Amazon Neptune 

é um serviço de banco de dados de grafo gerenciado pela AWS. Ele é otimizado para armazenar e consultar dados altamente conectados, 
como redes sociais e recomendações. Neptune suporta os modelos de dados RDF e propriedade-grafo, permitindo flexibilidade. 
É altamente escalável e oferece replicação e backup automáticos. Com suporte a linguagens de consulta como SPARQL e Gremlin, 
o Neptune é uma solução poderosa para análises e insights em dados altamente relacionados. 

### Amazon QuickSight 

permite que todos em sua organização entendam seus dados por meio de perguntas em linguagem natural, do uso de painéis interativos 
ou procurando automaticamente padrões e discrepâncias com tecnologia de machine learning.

criar dashboard de BI com uso de ML


### Amazon Q no QuickSight

Seu assistente de IA generativa que facilita a criação e o consumo de insights

O Amazon Q no QuickSight melhora a produtividade dos negócios usando recursos de BI generativa para acelerar a tomada de decisões. 
Com os novos recursos de criação de painéis no Amazon Q, os analistas de negócios podem usar prompts em linguagem natural para criar, 
descobrir e compartilhar insights significativos em segundos. O Amazon Q facilita a compreensão dos dados pelos usuários 
corporativos com resumos executivos, uma nova experiência de dados Q&A sensível ao contexto e histórias de dados personalizáveis 
e interativas que ajudam a tomar decisões a partir de insights.

### Amazon QuickSight

Business intelligence unificada em hiperescala

Unificar silos de business intelligence
O Amazon QuickSight capacita organizações orientadas por dados com business intelligence (BI) unificado em hiperescala. 
Com o QuickSight, todos os usuários podem atender às diversas necessidades analíticas da mesma fonte confiável por meio 
de modernos painéis interativos, relatórios paginados, consultas em linguagem natural e análises incorporadas. 
Com o Amazon Q no QuickSight, analistas de negócios e usuários corporativos podem usar a linguagem natural para criar, 
descobrir e compartilhar insights significativos em segundos, transformando-os em impacto com mais rapidez.

Amazon Q no QuickSight
O Amazon Q in QuickSight melhora a produtividade dos negócios usando recursos de BI generativa para acelerar a tomada de decisões. 
Com os novos recursos de criação de painéis no Amazon Q, os analistas de negócios podem usar prompts em linguagem natural para criar, 
descobrir e compartilhar insights significativos em segundos. O Amazon Q torna mais fácil para os usuários corporativos entenderem 
os dados com resumos executivos, uma nova experiência de perguntas e respostas com base em contexto e histórias de dados personalizáveis e interativas.

### Amazon QuickSight Paginated Reports
Crie, programe e compartilhe relatórios e exportações de dados

Crie, programe e compartilhe relatórios e exportações de dados de uma solução de business intelligence (BI) única, 
totalmente gerenciada e baseada em nuvem. Seus usuários podem começar a criar e compartilhar 
documentos personalizados e paginados desde o primeiro dia com a interface simples do QuickSight.

Principais benefícios

Relatar insights críticos para os negócios
Obter informações críticas de negócios para os usuários como e quando eles precisam com relatórios e painéis operacionais críticos na mesma solução.

Escalar com facilidade e reduzir custos
Com a arquitetura sem servidor do QuickSight, compartilhe seus relatórios em escala, sem nenhum gerenciamento de hardware. Reduza custos com o modelo de precificação baseado em consumo do QuickSight.

Inove com uma solução de BI totalmente gerenciada
Acesse os recursos mais recentes do QuickSight, incluindo recursos integrados e baseados em machine learning (ML), sem ciclos de atualização caros e demorados.

Comece a usar rapidamente
Comece a criar relatórios operacionais críticos sem precisar de habilidades especiais de codificação ou aprender a usar uma ferramenta separada.

Casos de uso

Financeiro
Lucros e prejuízos, balanços

Manufatura
Inventário, status da remessa, equipamentos

Varejo
Capital de giro, margens de lucro líquido, pagamentos de fornecedores

Armazém
Custos operacionais, remessas no prazo, remessas totais


### Amazon Kinesis
Colete, processe e analise fluxos de vídeo e dados em tempo real

O Amazon Kinesis processa e analisa de forma econômica os dados de streaming em qualquer escala como um serviço totalmente gerenciado. 
Com o Kinesis, você pode consumir dados em tempo real como vídeo, áudio, logs de aplicações, clickstreams de sites e dados de 
telemetria de IoT para machine learning (ML), análises e outras aplicações.

#### Kinesis Data Stream
O Amazon Kinesis Data Streams é um serviço de streaming de dados sem servidor que simplifica a captura, 
o processamento e o armazenamento de fluxos de dados em qualquer escala.

#### Kinesis Video Stream
Com o Amazon Kinesis Video Streams, você pode transmitir vídeos de dispositivos conectados para a AWS com mais 
facilidade e segurança para análise, machine learning, reprodução e outros processamentos.

Casos de uso

- Criar aplicações em tempo real
Crie aplicações para monitoramento de aplicações, detecção de fraudes e tabelas de classificação ao vivo. 
Analise dados e emita os resultados para qualquer armazenamento de dados ou aplicação.

- Evoluir do processamento de lotes para as análises em tempo real
Realize análises em tempo real em dados que antes eram analisados usando o processamento em lote. 
Obtenha as informações mais recentes sem demora.

- Analisar dados do dispositivo da IoT
Processe dados de streaming de dispositivos de IoT e, em seguida, use os dados para enviar 
alertas em tempo real de forma programática e responder quando um sensor ultrapassa determinados limites operacionais.

- Crie aplicativos de análise de vídeos
Transmita vídeo com segurança de dispositivos equipados com câmera. 
Use streams para reprodução de vídeo, monitoramento de segurança, detecção facial, ML e outras análises.



### Amazon Athena

é o serviço sem servidor para realizar consultas SQL no S3.

Analise dados em escala de petabytes onde eles estão com facilidade e flexibilidade

O Amazon Athena é um serviço de análise interativo e sem servidor criado em frameworks de código aberto, 
com suporte a formatos de tabela e arquivo abertos. O Athena fornece uma maneira simplificada e flexível 
de analisar petabytes de dados onde eles residem. Analise dados ou crie aplicações a partir de um data 
lake do Amazon Simple Storage Service (S3) e mais de 30 fontes de dados, incluindo fontes de dados on-premises 
ou outros sistemas em nuvem usando SQL ou Python. 
O Athena é construído com mecanismos Trino e Presto de código aberto e frameworks Apache Spark, 
sem necessidade de provisionamento ou configuração.

### Amazon EMR

fazer MapReduce

é um serviço de big data da AWS que permite processar e analisar grandes volumes de dados de forma rápida e eficiente. 
Ele oferece um ambiente seguro e escalável para executar frameworks populares, como Apache Hadoop, Apache Spark e Apache Hive, 
além de outras ferramentas de processamento de dados. Os benefícios do Amazon EMR incluem a facilidade de configurar e gerenciar 
clusters de processamento de dados, a escalabilidade para lidar com grandes cargas de trabalho, a capacidade de processar 
dados em tempo real e a integração com outros serviços da AWS para armazenamento, análise e visualização de dados. 
Com o Amazon EMR, as empresas podem realizar análises avançadas e extrair insights valiosos de seus dados de maneira econômica e eficaz.

O Haddop é um serviço disponível dentro da plataforma EMR.


### AWS Config 

você pode usar para gerenciar e monitorar as configurações dos seus serviços

é um serviço que permite acessar, auditar e avaliar as configurações dos recursos da AWS. O Config monitora e grava continuamente 
registros das configurações de recursos da AWS e lhe permite automatizar a avaliação das configurações registradas com base nas 
configurações desejadas

serve para gerenciar o status e desvios das configurações dos seus serviços.

AWS Config é um serviço da AWS que fornece monitoramento e gerenciamento contínuo dos recursos e configurações da sua conta. 
Ele rastreia alterações em recursos, registra conformidade com políticas e cria snapshots do estado da infraestrutura ao longo do tempo. 
O AWS Config ajuda a manter a conformidade, a identificar e remediar desvios de configuração, além de possibilitar a auditoria 
e a análise de alterações. Com regras de avaliação personalizáveis, ele ajuda a automatizar a verificação de conformidade e a 
segurança dos recursos da AWS, melhorando a governança e a segurança da nuvem.

### pergunta: Uma organização busca uma aplicação que requer de 5 a 10 instâncias EC2 ativas, dependendo do número de usuários logados. Qual serviço da AWS apresenta um mecanismo para distribuir as requisições de forma equitativa entre essas instâncias?

O Elastic Load Balancing (ELB) 

### AWS CloudWatch 

é utilizado para monitorar os seus serviços, gerar logs e criar alertas.

é utilizado para gerar métricas e monitorar diversos serviços e aplicativos na AWS.

é um serviço de monitoramento e observabilidade na AWS que coleta e rastreia dados operacionais de serviços e recursos em nuvem. 
Ele fornece métricas, que são medidas quantitativas de desempenho, uso e saúde de serviços da AWS. 
As métricas do CloudWatch abrangem uma ampla gama de serviços, incluindo instâncias EC2, RDS, Lambda, S3 e mais. 
Essas métricas podem ser visualizadas em gráficos e painéis, permitindo monitorar tendências, identificar picos de uso, 
definir alertas com base em limiares e tomar medidas proativas para otimizar o desempenho e a utilização de recursos. 
O CloudWatch contribui para a manutenção de operações confiáveis e eficazes na nuvem da AWS.

### AWS Cognito 

é o serviço utilizado para fornecer autenticação para aplicações web e mobile.

fornece autenticação, autorização e gerenciamento de usuários para suas aplicações Web e móveis. 
Seus usuários podem fazer login diretamente com um nome de usuário e uma senha ou por meio de terceiros, como o Facebook, a Amazon, o Google ou a Apple.

Permite login social com Facebook, Google, Login with Amazon e Iniciar sessão com a Apple, bem como por meio de provedores de identidade SAML e OIDC a partir do seu grupo de usuários.

### pergunta : Uma aplicação crítica utiliza de 5 a 10 instâncias EC2 para suportar a grande volumetria de requisição e processamento. Pelos seus estudos, essa infraestrutura atenderá a necessidade pelos próximos 3 anos sem grandes alterações. Qual seria a melhor estratégia para garantir a escalabilidade e otimizar os custos?

Como você já tem certeza que vai utilizar no mínimo 5 recursos é melhor ter desconto no plano **reserved** (72% em relação ao onDemand)
e manter as demais no plano **onDemand** para usar de acordo com a necessidade pagando um pouco mais ou não pagando nada se não precisar escalar. 
Caso você queira outros benefícios como a flexibilidade de alterar  instâncias C4 para C6g, 
transferir uma workload da região Europa (Irlanda) para Europa (Londres) ou mover uma workload 
do Amazon EC2 para o AWS Fargate ou o AWS Lambda a AWS recomenda o uso do **Savings Plans** ao invés de Instâncias Reservadas.

### AWS Cloud9 

é um Ambiente de Desenvolvimento Integrado (IDE) fornecido pela AWS, permitindo que os desenvolvedores escrevam,
executem e depurem código utilizando apenas um navegador web. Essa plataforma baseada na nuvem oferece uma 
experiência completa de desenvolvimento, incluindo editor de código, terminal, e recursos de depuração, 
facilitando o desenvolvimento de aplicativos diretamente do navegador, eliminando a necessidade de configurações locais complexas. 
Isso proporciona flexibilidade e mobilidade, permitindo que os desenvolvedores acessem e trabalhem em seus projetos de qualquer lugar com conexão à internet.

### CodePipeline

é utilizado para criar pipelines de CI/CD.

é utilizado para a implementação de uma esteira de desenvolvimento na AWS.

### pergunta : O departamento de marketing de uma empresa está elaborando uma campanha com duração de 12 meses. Antecipadamente, prevê-se um aumento no número de clientes no site, exigindo a adição de mais 3 instâncias EC2 para atender à demanda ao longo desse período. Qual tipo de instância apresentaria um custo mais vantajoso para esse cenário?

Nestes cenários com previsão de tempo de uso e processamento, o uso de instâncias reservadas 
gera uma economia de até 72% em comparação ao modelo sob demanda (on demand) para períodos de 1 a 3 anos.

Se além de instâncias EC2, fossem utilizadas outros serviços de computação como o Fargate e o Lambda, 
o plano mais indicado seria o Saving Plans, que considera o uso de todos esses serviços em qualquer zona de disponibilidade ou região.

Por padrão o Dedicated Hosts é cobrado no modelo sob demanda, mais caro comparado ao Reserved.

On-demand é mais caro que o o Reserved, mas não exige um acordo de tempo.

Spot é mais barato, mas faz uso da capacidade excedente da nuvem e não garante o provisionamento programado para atender a carga no período especificado.

### O versionamento no Amazon API Gateway 

permite criar versões separadas de suas APIs, permitindo evolução controlada e gerenciamento de mudanças. 
Cada versão possui um número de versão único, permitindo aos desenvolvedores apontar explicitamente para uma versão específica. 
Isso ajuda a manter a compatibilidade com aplicações existentes enquanto introduz novas funcionalidades. 
As versões podem ser gerenciadas por meio do Console ou da API, oferecendo flexibilidade e controle 
sobre como as mudanças na API são implantadas e consumidas por diferentes clientes e sistemas.

### O AWS EventBridge 

é um barramento de eventos sem servidor que torna mais fácil a criação de aplicações orientadas 
por eventos em escala usando eventos gerados com base em suas aplicações, 
aplicações integradas de software como serviço (SaaS) e serviços da AWS.

Crie aplicações orientadas por eventos em escala na AWS, sistemas existentes ou aplicações SaaS

Crie facilmente arquiteturas acopladas e orientadas a eventos para ajudar 
a implantar novos recursos mais rapidamente.

Crie integrações ponto a ponto entre produtores e consumidores de eventos 
sem precisar escrever código personalizado nem gerenciar e provisionar servidores.

Conecte serviços da AWS, aplicações de software como serviço (SaaS) e aplicações 
personalizadas como produtores de eventos para iniciar fluxos de trabalho.

Crie, acione e gerencie milhões de eventos e tarefas em uma única fonte com o Agendador do Amazon EventBridge.

Como funciona:
  - Barramento de eventos
O barramento de eventos do Amazon EventBridge é um barramento de eventos sem servidor 
que ajuda a receber, filtrar, transformar, rotear e entregar eventos.
 
  - Amazon EventBridge Pipes
O Amazon EventBridge Pipes é um recurso de integração ponto a ponto sem servidor que ajuda você 
a conectar produtores de eventos a consumidores de eventos com recursos opcionais de filtragem, enriquecimento e transformação.  

  - Agendador do Amazon EventBridge
Use o Agendador do Amazon EventBridge para agendar tarefas e eventos em escala.    

Casos de uso

Aumenta a agilidade aos desenvolvedores
Elimine a necessidade de coordenar as equipes de serviço com microsserviços desacoplados 
usando a AWS, aplicações SaaS ou suas próprias aplicações personalizadas.

Monitorar e auditar aplicações
Monitore e audite seus ambientes da AWS e responda às mudanças operacionais em suas 
aplicações em tempo real para evitar vulnerabilidades de infraestrutura.

Estenda a funcionalidade com integrações SaaS
Conecte suas aplicações a outras aplicações SaaS enviando um evento personalizado para 
o EventBridge e, em seguida, envie-o por API Destinations para o Zendesk CRM.

Como programar em suas aplicações
Use o Agendador do EventBridge em suas aplicações e plataformas para fornecer serviços 
de programação a seus clientes com lembretes, ações atrasadas ou solicitações para continuar de onde pararam.  


### Amazon Managed Workflows for Apache Airflow

Orquestração de fluxo de trabalho gerenciado seguro e altamente disponível para Apache Airflow

Implemente o Apache Airflow em larga escala sem a carga operacional de gerenciamento da infraestrutura subjacente.

Execute os workloads do Apache Airflow em seu ambiente em nuvem isolado e seguro.

Monitore os ambientes por meio da integração do Amazon CloudWatch para reduzir os custos operacionais e sobrecarga de engenharia.

Conecte aos recursos da AWS na nuvem ou on-premises por meio de provedores Apache Airflow ou plugins personalizados.

Como funciona?

O Amazon Managed Workflows for Apache Airflow (MWAA) orquestra seus fluxos de trabalho usando DAGs escritos em Python. 
Forneça ao MWAA um bucket do Amazon Simple Storage Service (S3) onde seus DAGs, plugins e requisitos do Python residem. 
Em seguida, execute e monitore seus DAGs no Console de gerenciamento da AWS, uma interface de linha de comando (CLI), 
um kit de desenvolvimento de software (SDK) ou a interface de usuário (IU) do Apache Airflow.

O que é o Amazon MWAA?
O Amazon MWAA é um serviço gerenciado para Apache Airflow que permite usar sua plataforma Apache Airflow atual 
e familiar para orquestrar seus fluxos de trabalho. Você ganha escalabilidade, disponibilidade e segurança aprimoradas 
sem a carga operacional de gerenciar a infraestrutura subjacente.

Casos de uso

Ofereça suporte a fluxos de trabalho complexos
Crie fluxos de trabalho agendados ou sob demanda que preparam e processam dados complicados de provedores de big data.

Coordene trabalhos de extração, transformação e carregamento (ETL)
Orquestre vários processos ETL que usam diversas tecnologias em um fluxo de trabalho ETL complexo.

Prepare dados de ML
Automatize seu pipeline para ajudar os sistemas de modelagem de machine learning (ML) a ingerir e treinar com base nos dados.


### O AWS Route53 

é um web service Domain Name Server(DNS) na nuvem altamente disponível e escalável.

Se você deseja criar um site ou um aplicativo web, comece registrando o nome do seu site, conhecido como nome de domínio. 
O seu nome de domínio é o nome, como exemplo.com, que seus usuários inserem em um navegador para exibir o site, 
que pode ser registrado e gerenciado pelo Route 53

### IaaS - Infraestrutura como serviço.

Neste tipo de uso, o cliente precisa gerenciar todos os recursos que precisa implementar na cloud.

Geralmente usa-se apenas instâncias EC2 e se configura-se todo o resto, instala-se software, web hostings, bancos de dados, 
filas, etc. Apesar de mais trabalhoso, esse modelo traz mais flexibilidade, uma vez que o cliente consegue configurar quase tudo na sua rede virtual.

Muitas empresas utilizam esse modelo para migrar o seu data center como poucos ajustes nas aplicações, 
basicamente replicando a infraestutura on-premisses na cloud.

### PaaS - Plataforma como serviço 

Neste modelo, o cliente só precisa desenvolver o software sobre a plataforma.

### SaaS - Software como serviço 

Neste modelo, o cliente usa o software pronto.

### BaaS - Backend como serviço 

Neste modelo, o cliente usa o backend e implementa apensar o front-end.

### Free-Tier - Nivel gratuito

É um modelo de uso onde você não é cobrado e que é apresentando em três tipos:

1) 12 meses de gratuidade,

2) Sempre gratuito

3) Experimentação.

Há centenas de configuração de serviço para uso gratuito, vale pena dar uma navegada no site para visualizar as opções.

Nota: Ser for testar qualquer serviço da AWS, configure o **AWS Budget (Orçamento)** para notificar se a sua infraestrutura está 
consumindo algo que não é ou que não está mais gratuito. Ele envia um e-mail se o custo ultrapassar um valor pré-definido por você. 
Isso te auxilia no gerenciamento de custos e evita surpresas indesejáveis no seu cartão de crédito.

Reserved **NÃO** é um nível gratuito, é um modelo de pagamento de instâncias EC2.

############################
#### PAREI REVISAO AQUI ####
############################

### O AWS Inspector 

é um serviço de segurança automatizado da AWS que avalia a exposição a vulnerabilidades e ameaças em instâncias EC2 e aplicações. 
Ele realiza análises de segurança profundas, identifica possíveis brechas e fornece relatórios detalhados com recomendações de remediação. 
O Inspector executa verificações regulares, ajuda a cumprir padrões de conformidade e aprimora a postura de segurança da infraestrutura 
e do software, contribuindo para a proteção proativa dos recursos e dados hospedados na nuvem da AWS.


### O Amazon GuardDuty 

é um serviço de detecção de ameaças que monitora continuamente atividades mal-intencionadas e comportamentos não autorizados 
para proteger suas contas, cargas de trabalho e dados da AWS armazenados no Amazon S3.

é um serviço de detecção de ameaças gerenciado pela AWS que monitora e protege sua infraestrutura na nuvem em busca de atividades 
maliciosas ou suspeitas. Ele utiliza análise de dados em tempo real e aprendizado de máquina para identificar comportamentos de risco, 
como atividades de invasão, movimentação lateral e vazamento de dados. O GuardDuty fornece alertas e insights acionáveis para 
ajudar a fortalecer a postura de segurança, mitigar riscos e responder rapidamente a ameaças. 
Isso ajuda a proteger os recursos da AWS, melhorando a visibilidade e a proteção contra ameaças cibernéticas.

### O Amazon Macie 

é um serviço de segurança e privacidade de dados totalmente gerenciado que usa machine learning e correspondência de padrões 
para descobrir e proteger seus dados confidenciais na AWS. À medida que as organizações gerenciam volumes crescentes de dados, 
identificar e proteger seus dados confidenciais em escala pode se tornar cada vez mais complexo, caro e demorado. 
O Amazon Macie automatiza a descoberta de dados confidenciais em escala e reduz o custo da proteção de seus dados

### AWS Shield 

é um serviço gerenciado de proteção contra DDoS (Negação de serviço distribuída) que protege os aplicativos executados na AWS. 
O AWS Shield oferece de detecção e mitigações em linha automáticas e sempre ativas que minimizam o tempo de inatividade e a 
latência dos aplicativos, fornecendo proteção contra DDoS sem necessidade de envolver o AWS Support.

### AWS CloudFormation 

oferece uma forma fácil de modelar uma coleção de recursos relacionados da AWS e de terceiros, provisioná-la com rapidez e consistência e gerenciar todo o seu ciclo de vida mediante o tratamento da infraestrutura como código

é um serviço de infraestrutura como código (IAC) que permite definir e provisionar recursos na nuvem de forma automatizada. Ele promove o reuso ao permitir criar templates de pilha reutilizáveis para diferentes cenários. O versionamento de templates possibilita o controle das mudanças ao longo do tempo, garantindo consistência. Ao usar o CloudFormation, você pode criar, atualizar e remover recursos de maneira previsível, facilitando a implantação e a gestão de infraestruturas complexas enquanto mantém a rastreabilidade e a padronização.

Template é o arquivo onde você codifica a sua infraestrutura no CloudFormation.

Stack é o conjunto de serviços implementados com um template no CloudFormation.


### O Amazon CloudSearch 

é um serviço gerenciado de busca e indexação na nuvem da AWS. 

Ele permite criar facilmente mecanismos de busca altamente escaláveis para seus aplicativos. 
O CloudSearch indexa automaticamente os dados enviados e oferece recursos como filtragem, classificação e pesquisa de texto completo. 
Com suporte a vários idiomas, geolocalização e personalização de resultados, o CloudSearch facilita a adição de recursos avançados 
de busca em aplicações, melhorando a experiência do usuário ao permitir a descoberta eficiente de informações.

O Amazon CloudSearch é um serviço gerenciado na nuvem AWS com o qual é possível configurar, 
gerenciar e dimensionar uma solução de pesquisa para o seu site ou aplicação de forma simples e econômica.

O Amazon CloudSearch oferece suporte para 34 idiomas e recursos populares de pesquisa, como destaques, 
autopreenchimento e pesquisa geoespacial.

Com o Amazon CloudSearch, você pode adicionar sofisticados recursos de pesquisa ao seu site ou aplicativo 
rapidamente. 

Não é necessário se tornar um especialista em pesquisa, nem se preocupar com provisionamento, configuração e 
manutenção de hardware. 

Com apenas alguns cliques no AWS Management Console, você pode criar um domínio de pesquisa e carregar 
os dados a serem pesquisados. 

O Amazon CloudSearch provisiona os recursos necessários automaticamente e implementa um índice de pesquisa 
altamente ajustado.

Você pode alterar facilmente seus parâmetros de pesquisa, ajustar a relevância da pesquisa e aplicar novas 
configurações a qualquer momento. 

Conforme o volume de dados e tráfego oscila, o Amazon CloudSearch é dimensionado de acordo com as suas necessidades.

Você pode configurar e gerenciar um domínio do Amazon CloudSearch por meio do AWS Management Console, de AWS CLI 
e de SDKs da AWS. 

Basta apontar para uma amostra dos seus dados e o Amazon CloudSearch recomendará automaticamente uma maneira 
de configurar as opções de indexação do seu domínio. 

Você pode adicionar ou excluir facilmente campos de índice e personalizar opções de pesquisa, como facetas e 
realces. 

Mudanças de configuração não exigem o reenvio dos dados.

O Amazon CloudSearch oferece poderosa escalabilidade automática para todos os domínios de pesquisa. 

À medida que os dados ou o volume das consultas crescem, o Amazon CloudSearch pode dimensionar os recursos do 
seu domínio de pesquisa conforme a necessidade. 

Você pode controlar a escalabilidade se souber que precisará de mais capacidade para carregamentos em lote ou 
se esperar um pico no tráfego de pesquisa.

O Amazon CloudSearch fornece monitoramento e recuperação das instâncias de pesquisa de forma automática. 

Quando o Multi-AZ está ativado, o Amazon CloudSearch provisiona e mantém recursos para um domínio de pesquisa 
em duas zonas de disponibilidade, a fim de garantir a alta disponibilidade. 

Atualizações são aplicadas às instâncias de pesquisa automaticamente em ambas as zonas de disponibilidade. 

O tráfego de pesquisa é distribuído por ambas as zonas de disponibilidade, e as instâncias em qualquer uma das 
zonas são capazes de lidar com a carga completa no caso de uma falha.

O Amazon CloudSearch garante baixa latência e alto desempenho de throughput mesmo em grande escala, por meio da 
fragmentação automática e da escalabilidade horizontal e vertical automática.

O Amazon CloudSearch é um serviço de pesquisa personalizado totalmente gerenciado. 

O provisionamento de hardware e software, instalação e configuração, atualização de software, particionamento de dados, 
monitoramento de nós, escalonamento e durabilidade dos dados são gerenciados por você.

O Amazon CloudSearch tem suporte para poderosos atributos de pesquisa como:
- Pesquisa de texto Livre, booliana e facetada
- Sugestões de autopreenchimento
- Classificação de relevância personalizável e expressões de classificação no tempo da consulta
- Ponderação de campos
- Pesquisa geoespacial
- Destaque
- Suporte para 34 idiomas

O Amazon CloudSearch foi concebido para apresentar uma ótima relação custo-benefício. 

Você paga taxas por hora reduzidas e apenas pelos recursos que utiliza. 

O Amazon CloudSearch oferece baixo custo total de propriedade para seus aplicativos de pesquisa 
em comparação com a operação de um ambiente de pesquisa por conta própria. 

O Amazon CloudSearch usa métodos de criptografia forte para autenticar os usuários e impedir 
o acesso não autorizado aos seus domínios. 

O Amazon CloudSearch oferece suporte a HTTPS e se integra ao Identity and Access Management (IAM) para controlar 
o acesso ao serviço de configuração do CloudSearch e aos serviços de documentos, pesquisas e sugestões de cada domínio.



### OpenSearch 

é um conjunto distribuído, orientado à comunidade, com licença Apache 2.0 de pesquisa e análise de 
código 100% aberto usado para uma ampla variedade de casos de uso, 
como monitoramento de aplicações em tempo real, análise de logs e pesquisa de sites.

### Amazon OpenSearch Sem Servidor

Ofereça análises de pesquisa e logs sem provisionamento nem ajuste de recursos

O Amazon OpenSearch Serverless é uma opção sem servidor no Amazon OpenSearch Service. 
Como desenvolvedor, você pode usar OpenSearch Serverless para executar workloads em escala de petabytes sem precisar configurar
, gerenciar e dimensionar clusters OpenSearch. Você obtém os mesmos tempos de resposta interativos 
em milissegundos do serviço OpenSearch com a simplicidade de um ambiente sem servidor.

Benefícios
- Comece a usar em questão de segundos
Use ingestão e pipelines de código aberto conhecidos sem precisar alterar suas aplicações.

- Escale sob demanda
O OpenSearch Sem Servidor provisiona automaticamente e se ajusta continuamente para obter 
taxas rápidas de ingestão de dados e tempos de resposta em milissegundos durante mudanças nos padrões de uso e na demanda.

- Reduza os custos
Pague somente pelo que usar ao ajustar a escala de recursos de forma automática para fornecer 
a quantidade adequada de capacidade para a aplicação, sem afetar a ingestão de dados.

- Armazene e pesquise incorporações vetoriais
Potencialize as aplicações de inteligência artificial generativa com pesquisa vetorial 
simples, escalável e de alta performance. 

Casos de uso
- Flex com workloads variáveis
Escale os recursos da aplicação de forma simples e sem precisar pré-configurar a capacidade de 
computação e a memória necessária.

- Atenda acordos de serviço sigilosos (SLAs)
Pré-inicialize os recursos da aplicação e obtenha tempos de resposta na ordem dos segundos.

- Crie ambientes de teste e desenvolvimento
Crie ambientes de desenvolvimento e teste com rapidez, escale de forma automática em situações 
de uso imprevisíveis e disponibilize produtos ao mercado mais rapidamente.

- Crie experiências de pesquisa aprimoradas por ML
Gere resultados de pesquisa mais precisos e acurados ao usar a pesquisa vetorial e textual para potencializar as aplicações de IA generativa.

### CloudWatch 

permite oferece a geração de métricas e monitoramento para diversos serviços e aplicações da AWS.


### O AWS Key Management Service (KMS) 

facilita a criação e o gerenciamento de chaves criptográficas e o controle do seu uso em uma ampla variedade de serviços da AWS e em seus aplicativos

### O EFS 

pode ser anexado a suas instâncias EC2 permitindo o uso de sistemas de arquivo. O mesmo EFS pode ser utilizado com diversas 
máquinas de acordo com a necessidade. Oferece a maior e mais abrangente plataforma de computação com a possibilidade de 
escolha de processador, armazenamento, rede, sistema operacional e modelo de compra

### O Amazon Elastic Compute Cloud (Amazon EC2) 

é um serviço Web que disponibiliza capacidade computacional segura e redimensionável na nuvem. 
Ele foi projetado para facilitar a computação em nuvem na escala da web para os desenvolvedores.

não deve ser utilizado como servidor DNS público.

Se você deseja gerenciar totalmente o banco de dados você precisa instalá-lo manualmente em servidores físicos. 
A implementação de um banco de dados no modelo IaaS (Infraestrutura como Serviço) no Amazon EC2 envolve a criação de uma instância 
de máquina virtual onde o banco de dados será instalado e executado. É necessário escolher um sistema de gerenciamento de banco de 
dados (DBMS), como MySQL, PostgreSQL ou SQL Server, e configurar manualmente o ambiente, incluindo o sistema operacional, 
a instalação do DBMS e a configuração de segurança. Embora essa abordagem ofereça mais controle sobre o ambiente de banco de dados, 
ela também requer mais gerenciamento e manutenção em comparação com serviços gerenciados como o Amazon RDS. 
A escalabilidade e a disponibilidade do banco de dados também exigiriam configurações adicionais, como replicação e balanceamento de carga, conforme necessário.

é utilizado para implementar diversos tipos de máquinas para diversos usos em aplicações na AWS, é base para o ECS, 
mas deve ser gerenciado pelo mesmo para habilitar o uso fácil de container na AWS. É possível fazer manualmente o 
processo de container no EC2, mas sem o ECS  é muito mais trabalhoso.

### EBS - Elastic Block Store

O EBS é um dos serviços que oferece armazenamento de dados para ser incorporado à instâncias EC2 e atender diversas finalidades 
computacionais, como sistema operacional, banco de dados IaaS, etc. É o "HD" virtual utilizado para salvar os arquivos de programas, 
enquanto o EC2 é o responsável pelo processamento em sim.

Em cenários onde é possível hibernar ou desligar as instâncias para buscar economia, o EBS permanece ligado mantendo os arquivos 
do sistema operacional e programas intactos até que a instância seja reativada.


### AWS S3 - Simple Storage Service 

é o serviço de storage padrão de objetos e arquivos.

é o serviço de armazenamento principal da AWS, é composto por Buckets, que são criados para organizar objetos, 
que são compostos por arquivos e metadados dos arquivos.  Ele permite armazenar e recuperar dados, como arquivos, 
imagens e vídeos, de maneira segura e eficiente. O S3 oferece alta disponibilidade, replicação automática e controle 
de acesso flexível, atendendo a diversas necessidades de armazenamento. Pode ser usado para backup, hospedagem de 
conteúdo web, armazenamento de dados para aplicativos e análise de big data, entre outras finalidades.

O Standard oferece alta disponibilidade, durabilidade e tempo de recuperação, dessa forma tem o maior preço.   
Algumas aplicações não requerem um tempo de resposta tão rápido, o que permite pensar em outras opções 
para diminuir o custo. Ex. arquivos históricos, arquivos pouco utilizados.

As demais classes vão ficando mais baratas uma vez os objetos armazenadas nelas sejam menos acessadas 
e também não exijam uma taxa de transferência tão alta como a a ofertada pelo Standard.

Standard Infrequent Access.

Glacier.

Glacier Deep Archive.

Usado para criar sites estáticos

A medida que aumenta a necessidade de armazenamento, a AWS vai fornecendo mais recursos para o S3, vai escalando 
totalmente gerenciado pela AWS com capacidade virtualmente ilimitada.

Um objeto do S3 possui o limite de até 5TB e é importante distinguí-lo da capacidade do S3 que pode armazenar vários objetos.

O Amazon S3 Glacier oferece uma opção econômica para o armazenamento de dados, embora com um tempo de recuperação mais lento. 
Essa solução é adequada para informações que não requerem acesso frequente, priorizando a economia de custos em detrimento 
da velocidade imediata de recuperação. Ideal para arquivamento e backup a longo prazo, o S3 Glacier é uma escolha estratégica 
para quem valoriza eficiência financeira sobre acessibilidade imediata aos dados.

O S3 Standard oferece um armazenamento de objetos com altos níveis de resiliência, disponibilidade e performance para dados 
acessados com frequência. O custo é maior que o Glacier.

S3 Intelligent Tiering é a única classe de armazenamento em nuvem que oferece economia automática de custos de armazenamento 
quando os padrões de acesso a dados mudam, sem impacto na performance ou sobrecarga operacional. O custo é maior que o Glacier.

Intelligent-Tiering é uma classe de armazenamento do Amazon S3 que otimiza automaticamente os custos ao mover os objetos entre 
as classes de armazenamento "Frequent Access" e "Infrequent Access" com base nos padrões de acesso. Ele monitora a frequência 
de acesso dos objetos e, se um objeto não for acessado com frequência, ele é movido para a classe "Infrequent Access" para 
reduzir custos. Se o objeto voltar a ser acessado com mais frequência, ele é movido de volta para a classe "Frequent Access". 
Isso permite um armazenamento eficiente, mantendo o desempenho e reduzindo os custos associados.

O S3 Standard-IA é indicado para dados acessados com menos frequência, mas que exigem acesso rápido quando necessários. 
O custo é maior que o Glacier.

As regras a seguir se aplicam à nomenclatura de buckets no Amazon S3:

Os nomes dos buckets devem ter entre 3 (min) e 63 (max) caracteres.

Os nomes dos buckets podem consistir apenas em letras minúsculas, números, pontos (.) e hífens (-).

Os nomes dos buckets devem começar e terminar com uma letra ou número.

Os nomes dos buckets não devem conter dois pontos adjacentes.

Lembrando que essas regras se aplicam a buckets públicos e globais. Se você pretende usar um bucket somente como recurso 
interno (não público) e a nível regional, a restrição do nome único global não se aplica.

Amazon S3 Transfer Acceleration é um recurso em nível de bucket que possibilita transferências de arquivos rápidas, fáceis e seguras 
em longas distâncias entre o seu cliente e um bucket do S3. O Transfer Acceleration tira proveito dos pontos de presença distribuídos 
globalmente no Amazon CloudFront. Conforme os dados chegam em um ponto de presença, eles são roteados para o 
Amazon S3 por um caminho de rede otimizado.

### Pergunta : Uma empresa busca aprimorar a eficiência dos custos ao utilizar o serviço S3. Neste contexto identificou a presença de numerosos registros armazenados que poderiam ser removidos após decorridos 30 dias desde sua criação.

Resposta : configurando o S3 lifecycle para que os objetos expirem em 30 dias pra serem automaticamente excluidos

Configurar a expiração dos objetos para serem excluídos de forma automática quando vencerem.

O ciclo de vida do Amazon S3 envolve criação, possível transição para classes de armazenamento mais baratas, 
acesso contínuo, expiração automática e, finalmente, exclusão de objetos, permitindo uma gestão eficiente do armazenamento.


### Amazon DataZone

O Amazon DataZone é um serviço de gerenciamento de dados que torna mais rápido e fácil para os clientes catalogar, 
descobrir, compartilhar e controlar dados armazenados na AWS, on-premises e em fontes terceirizadas. 
Com o Amazon DataZone, administradores de dados que supervisionam os ativos de dados de uma organização 
podem gerenciar e governar o acesso aos dados usando controles refinados. Esses controles são projetados 
para garantir o acesso com o nível certo de privilégios e contexto. O Amazon DataZone facilita que engenheiros, 
cientistas de dados, gerentes de produto, analistas e usuários corporativos acessem dados em toda a organização 
para que possam descobrir, usar e colaborar para obter insights baseados em dados.

Casos de uso
- Encontre dados no catálogo de dados corporativos
  + Use termos comerciais para pesquisar, compartilhar e acessar dados catalogados armazenados na AWS, on-premises ou com fornecedores terceirizados.
- Simplifique processos de fluxo de trabalho
  + Aumente sua eficiência colaborando perfeitamente entre as equipes e acessando dados e ferramentas de análise ao estilo de autoatendimento.
- Simplifique o acesso a análises
  + Obtenha uma visão personalizada para descobrir, preparar, transformar, analisar e visualizar dados usando uma aplicação baseada na Web.
- Administre o acesso em um só lugar
  + Gerencie e controle o acesso aos dados de acordo com os regulamentos de segurança da sua organização em um único local.

### Amazon DynamoDB 

é um banco de dados de chave-valor NoSQL, sem servidor e totalmente gerenciado, projetado para executar aplicações de alta performance em qualquer escala.

Quando um serviço é totalmente gerenciado o cliente não precisa se preocupar com nada que está relacionado a sua implementação, como instalação, atualizações da infraestrutura. A AWS faz todo o gerenciamento e o cliente utiliza apenas as APIs destes serviços para a criação das tabelas, gravação e recuperação dos dados. No caso do Dynamo, o cliente faz o uso do console ou das APIs para realizar a maior parte das tarefas, sem se preocupar com a instalação do banco.

Nota : Quando o cliente deseja gerenciar o banco, ele fica responsável por todo o processo de instalação, atualizações, melhorias de performance, etc. Configura um modelo uso IaaS pois só está utilizando o servidor como infraestrutura.

### Read Replicas no Amazon RDS 

são cópias de leitura de bancos de dados que oferecem escalabilidade e desempenho aprimorados. Elas permitem que os dados sejam replicados de um banco de dados de origem para várias réplicas de leitura. As Read Replicas são usadas para distribuir o tráfego de leitura, aliviando a carga do banco de dados de origem e melhorando a resposta a consultas. Elas são atualizadas automaticamente à medida que os dados mudam na instância de origem e podem ser criadas em várias zonas de disponibilidade para aumentar a resiliência.

é para escalabilidade de leitura quando existem muitas consultas no banco principal, é feita a partir do banco original, que caso seja afetado irá afetar essas replicas também, independente da Região que estiverem.

### AWS RDS 
é o serviço utilizado para Gerenciar Bancos de Dados com diversas funcionalidades, entretanto não oferece o serviço necessário no cenário citado na questão.

permite a criação de backups manuais por meio de snapshots. É importante considerar que os snapshots ocupam espaço e podem aumentar os custos operacionais. Gerenciar a quantidade de snapshots e definir políticas de retenção ajuda a garantir que a capacidade de armazenamento seja otimizada e que os dados estejam protegidos. Diferentemente dos automáticos, os snapshots manuais não são excluídos. É possível ter até 100 snapshots manuais por região. Caso você exceda esse limite, será necessário remover alguns snapshots para criar novos.

### O AWS Trusted Advisor 

faz recomendações que te ajudam a seguir as práticas recomendadas da AWS. O Trusted Advisor avalia a sua conta por meio de verificações. Essas verificações identificam formas de otimizar sua infraestrutura da AWS, aumentar a segurança e o desempenho, reduzir os custos gerais e monitorar as cotas do serviço.

é um serviço da AWS que avalia ambientes de nuvem em busca de otimizações e melhores práticas. No contexto de segurança, o Trusted Advisor analisa configurações de segurança, como acesso público a recursos, regras de firewall e políticas de segurança de grupos de segurança. Ele fornece recomendações para aprimorar a postura de segurança, identificando possíveis vulnerabilidades e sugerindo ações corretivas, como restringir acesso desnecessário ou habilitar criptografia. Isso ajuda a fortalecer a segurança das implantações em nuvem, mitigando riscos e protegendo os dados. As recomendações do Trusted Advisor são habilitadas de acordo com o plano de suporte contratado.

### AWS Data Exchange 

pode ser usado para compartilhar dados médicos e de saúde de maneira segura entre organizações de saúde, pois tem a missão de aumentar a velocidade da obtenção de valor de conjuntos de dados de terceiros na nuvem. Esse serviço foi projetado para permitir que organizações descubram, acessem e compartilhem conjuntos de dados prontos para uso na nuvem. Sua função principal é facilitar a aquisição de dados de terceiros, como informações de mercado, financeiras ou de pesquisa, e disponibilizá-los de maneira segura para análises e uso posterior. O serviço oferece uma plataforma centralizada para a troca de dados, ajudando as empresas a economizar tempo na busca por fontes confiáveis de informações e a acelerar a tomada de decisões com base em dados atualizados. Além disso, o AWS Data Exchange oferece controle granular sobre o acesso aos dados e permite a integração direta com outras soluções AWS, simplificando a incorporação desses conjuntos de dados em aplicativos e processos existentes.

### AWS VPN

Para integrar redes computacionais

permite criar conexões seguras entre a infraestrutura local e a nuvem da AWS. Isso é feito por meio de túneis de VPN criptografados, garantindo uma conexão privada e segura. Ao integrar escritórios ao redor do mundo, você pode usar VPNs para conectar redes locais aos recursos na nuvem, estendendo sua rede corporativa de maneira segura e eficaz. Isso permite o acesso seguro a aplicativos e recursos hospedados na AWS, bem como a interconexão confiável de escritórios geograficamente dispersos, facilitando a colaboração global e a troca de dados.

### AWS Cost Explorer

para gerar relatorios de custo

você pode consultar os custos da sua infraestrutura a todo momento.

O AWS Cost Explorer tem uma interface fácil de usar que permite visualizar, entender e gerenciar os custos e o uso da AWS ao longo do tempo.

Comece a usar rapidamente criando relatórios personalizados que analisam dados de custos e uso. Analise dados de forma resumida (por exemplo, custos e uso totais em todas as contas) ou detalhe os dados de custos e uso para identificar tendências, determinar causadores de custos e detectar anomalias.

### O AWS Lambda 

é um serviço gerenciado pela AWS que realiza o provisionamento automático para a execução de funções sem servidor. Classificado como um serviço PaaS (Plataforma como Serviço), o Lambda não permite o gerenciamento completo dos recursos que emprega.

Nota: Em questões que contêm uma negação (NÃO), é crucial prestar atenção, pois podem alterar a interpretação das respostas que inicialmente parecem óbvias.

### AWS Compute Optimizer 

utiliza o aprendizado de máquina (machine learning) para identificar configurações ideais de recursos na AWS, analisando métricas de utilização, como instâncias do EC2, volumes do EBS, tarefas do ECS no AWS Fargate e memória do AWS Lambda, analisando métricas de utilização. Ele oferece sugestões intuitivas e simples de implementar para melhorar o desempenho e reduzir despesas em cargas de trabalho na AWS. Com um conjunto de APIs e uma interface de console, o AWS Compute Optimizer facilita a identificação de recomendações ideais, eliminando a necessidade de especialização técnica. Seu painel abrangente apresenta recursos analisados e direciona para as oportunidades de otimização mais impactantes.

### Multi Region (Região)

Uma estratégia de Recuperação de Desastres (DR) baseada em multi-região(region) envolve a replicação de recursos críticos, como bancos de dados e aplicativos, em regiões geográficas separadas. Isso garante disponibilidade contínua, mesmo se uma região enfrentar falhas. Utilizando serviços de replicação automática, como a replicação de banco de dados RDS e a sincronização de dados S3, os dados são mantidos consistentes em múltiplas regiões. Em caso de desastre em uma região, o tráfego é redirecionado para a região ativa, minimizando a interrupção do serviço e proporcionando continuidade de negócios confiável.

### Multi-AZ 

é para aumentar a disponibilidade e resiliência dentro da mesma região, não é o recomendado para uma estratégia de DR. Se ocorrer um desastre ambiental, guerra, ou qualquer coisa que possa afetar uma Região inteira, você não terá uma estratégia de DR eficaz.

### O Amazon Route 53 

é um serviço de sistema de nomes de domínio (DNS) altamente disponível e escalável na AWS. Ele desempenha um papel fundamental na exposição de domínios na internet, atuando como um tradutor entre nomes de domínio e endereços IP. O Route 53 permite registrar, gerenciar e direcionar o tráfego de entrada e saída para recursos da AWS, como instâncias EC2, buckets S3 e outros serviços. Além disso, ele suporta a criação de registros de alias, balanceamento de carga e roteamento geográfico, permitindo direcionar solicitações de maneira eficiente com base em diversos critérios. Isso garante uma experiência confiável para os usuários finais ao acessarem serviços e recursos hospedados na nuvem da AWS.

### Elastic BeanStalk 

provisiona a infra para o desenvolvedor implantar a aplicação, mas isso não inclui o registro de domínios

implanta aplicações da Web para que você possa se concentrar em seus negócios. É um serviço para implementar e escalar aplicações e serviços da Web enquanto você só precisa se preocupar com o desenvolvimento do seu código. Esse serviço gerencia automaticamente a implantação, desde o provisionamento de capacidade, balanceamento de carga e escalabilidade automática até o monitoramento da integridade de aplicações.



### O Amazon Comprehend 

usa machine learning e processamento de linguagem natural (NLP) para identificar o idioma do texto, extrair as frases principais, lugares, pessoas, marcas ou eventos, entender o sentimento em relação a produtos ou serviços e identificar os tópicos principais a partir de uma biblioteca de documentos.

é um serviço de Natural Language Processing (NLP – Processamento de linguagem natural) que usa Machine Learning para obter significados e insights em documentos em texto. Ele identifica o idioma do texto, extrai as frases principais, lugares, pessoas, marcas ou eventos, entende o sentimento em relação a produtos ou serviços e identifica os tópicos principais a partir de uma biblioteca de documentos. A origem desse texto pode ser páginas da Web, feeds de mídia social, e-mails ou artigos.


### O Amazon Lex 

é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes, fornece a funcionalidade e a flexibilidade avançadas de compreensão de linguagem natural (NLU) e o reconhecimento automático de fala (ASR) para permitir a criação de experiências de usuário altamente envolventes com interações realistas por conversa e a criação de novas categorias de produtos.

implementar de maneira rápida uma interface de chatbot que utilize inteligência artificial com linguagem natural, visando a integração com o Facebook Messenger.

Amazon Lex V2 é um serviço da AWS para a criação de interfaces de conversa para aplicativos que usam voz e texto. O Amazon Lex V2 fornece a funcionalidade e a flexibilidade avançadas de compreensão de linguagem natural (NLU) e o reconhecimento automático de fala (ASR) para permitir a criação de experiências do usuário altamente envolventes com interações por conversa realistas e a criação de novas categorias de produtos.

### Amazon Transcribe 

é um serviço da AWS que permite aos clientes converter facilmente discurso em texto. Usando a tecnologia Automatic Speech Recognition (ASR – Reconhecimento automático de fala), os clientes podem optar por usar o Amazon Transcribe em uma variedade de aplicativos de negócios, incluindo a transcrição de chamadas de voz do atendimento ao cliente, a geração de legendas em conteúdo de áudio/vídeo e a realização de análise de conteúdo (baseada em texto) de áudio/vídeo.



### O Amazon Polly 

é um serviço de nuvem que converte texto em fala realista indicado para desenvolver aplicações que aumentam o envolvimento e a acessibilidade.

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade. O Amazon Polly oferece suporte a vários idiomas e inclui diversas de vozes realistas, para que você possa criar aplicações compatíveis com fala que funcionam em vários locais e use a voz ideal para os seus clientes.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

### O Amazon Kendra 

é um serviço de pesquisa altamente preciso e inteligente que habilita seus usuários a pesquisarem dados não estruturados e estruturados usando processamento de linguagem natural e algoritmos de pesquisa avançados. Ele retorna respostas específicas para perguntas, proporcionando aos usuários uma experiência próxima à interação com um especialista humano, pode se conectar a repositórios de dados de terceiros ou fontes de dados, como a Microsoft SharePoint. Você pode facilmente indexar e pesquisar seus documentos usando sua fonte de dados.

é um serviço de pesquisa empresarial altamente preciso e fácil de usar baseado em machine learning (ML). Ele permite que os desenvolvedores adicionem recursos de pesquisa a suas aplicações, para que seus usuários finais possam descobrir informações armazenadas na grande quantidade de conteúdo distribuída pela empresa. Isso inclui dados de manuais, relatórios de pesquisa, perguntas frequentes, documentação de recursos humanos (RH) e guias de atendimento ao cliente, que podem ser encontrados em vários sistemas, como Amazon Simple Storage Service (S3), Microsoft SharePoint, Salesforce, ServiceNow, bancos de dados do RDS ou Microsoft OneDrive. Quando você digita uma pergunta, o serviço usa algoritmos de ML para entender o contexto e retornar os resultados mais relevantes, quer isso signifique uma resposta precisa ou um documento inteiro.

https://docs.aws.amazon.com/pt_br/kendra/latest/dg/what-is-kendra.html

### O Amazon Translate 

é um serviço de tradução automática neural que fornece traduções de idiomas com rapidez, alta qualidade, acessíveis e personalizáveis.

é um serviço de tradução automática neural que fornece traduções de idiomas com rapidez, alta qualidade, acessíveis e personalizáveis. A tradução automática neural é um tipo de automação de tradução de idiomas que usa modelos de aprendizado profundo para entregar traduções que soam mais precisas e naturais do que as oferecidas por algoritmos de tradução tradicionais estatísticos e baseados em regras

https://aws.amazon.com/pt/translate/

### O Elastic IP da AWS 

é um endereço IP estático que pode ser associado a instâncias EC2 e balanceadores de carga. Ele permite manter um IP consistente, mesmo após a parada ou reinicialização da instância. Isso é útil para cenários como servidores web ou bancos de dados, onde a alteração de endereço IP pode causar interrupções. Elastic IPs também podem ser remapeados entre instâncias, aumentando a flexibilidade. No entanto, é importante gerenciar os Elastic IPs com prudência, evitando o esgotamento de endereços disponíveis na região.

### AWS IQ 

permite que os clientes encontrem, contratem e paguem rapidamente especialistas terceirizados certificados pela AWS para trabalhos sob demanda em um projeto. O AWS IQ também facilita o uso de suas AWS Certifications para ajudar os clientes da AWS. Com o AWS IQ, você tem um espaço de trabalho colaborativo seguro para consultas a projetos e uma maneira fácil de receber pagamentos.

### Todos os planos desde o Basic oferecem esses serviços: 

Basic, Developer, Business, Entrerprise on ramp e Enterprise.

Nas opções listadas só tem Basic e Enterprise e são as únicas possíveis pois as outras não são planos de suporte existentes.

Para os planos business e enterprise existe uma opção de suporte técnico aprimorado 24x7, que é mais exclusivo e que dá acesso aos engenheiros da AWS por telefone e e-mail, mas que só seria a resposta caso a pergunta estivesse relacionada a suporte técnico aprimorado.

É importante conhecê-los e explorar as características que os diferenciam também.

Cada um oferece um pacote de serviços e recomendações de acordo com o objetivo do uso da AWS.

Recomendo a leitura desta página que mostra todo os detalhes:

https://aws.amazon.com/pt/premiumsupport/plans/

Nota: Publicado: Nov 24, 2021

A Amazon Web Services (AWS) anunciou a disponibilidade geral do Enterprise On-Ramp, um novo nível de suporte entre os atuais Business e Enterprise para ajudar os clientes que estão começando sua jornada na nuvem e precisam de orientação especializada para crescer e otimizar na nuvem

https://aws.amazon.com/pt/about-aws/whats-new/2021/11/enterprise-on-ramp-general-availability/

O plano sugerido pela AWS é o Developer. Apesar de ser possível experimentar alguns serviços com o plano básico que é o padrão, o plano indicado pela AWS para experimentação é o Developer, pois apresenta um plano de cobertura melhor do que o plano básico.

O Basic é o plano inicial ofertado em todas as contas e com serviços básicos de suporte,  é um plano gratuito e não tem nenhuma recomendação de uso específica descrito na documentação da AWS.

O Business é recomendado se você já tem cargas de trabalho de produção na AWS

Não citado na lista, o Enterprise on-Ramp é recomendado para quem tem workloads essenciais à produção ou aos negócios na AWS.

O Enterprise é recomendado se você já tem carga de trabalhos empresariais/missão crítica na AWS

No link abaixo tem a descrição e comparação de todos os planos

### O Aurora 

é um banco de dados relacional e que precisar ser implementado de forma estruturada

Amazon Aurora é um banco de dados compatível com MySQL e PostgreSQL criado para a nuvem e que combina a performance e a disponibilidade de bancos de dados empresariais tradicionais com a simplicidade e a economia de bancos de dados de código aberto.

O Amazon Aurora é até cinco vezes mais rápido que bancos de dados MySQL padrão e três vezes mais rápido que bancos de dados PostgreSQL padrão. O serviço oferece a segurança, a disponibilidade e a confiabilidade de bancos de dados comerciais por um décimo do custo. O Amazon Aurora é gerenciado pelo RDS, que automatiza tarefas administrativas demoradas como provisionamento de hardware, configuração do banco de dados, aplicação de patches e backups.

é um serviço de banco de dados relacional compatível com MySQL e PostgreSQL, com alta performance e disponibilidade de 99,99%. Além de sua arquitetura otimizada, que permite desempenho excepcional, ele replica automaticamente dados em até 6 zonas de disponibilidade para alta disponibilidade. Com suporte a até 15 réplicas de leitura, Aurora distribui cargas de trabalho de leitura e melhora o desempenho. Suas réplicas globais permitem replicar dados em regiões diferentes para recuperação de desastres e baixa latência global. Aurora é uma escolha robusta para aplicações críticas em busca de performance, confiabilidade e escalabilidade.

### Amazon RedShit 

é um bando de dados de dados estruturado e semi-estruturado, mas o seu uso é para finalidade de BI (Business Inteligence)

gerencia todo o trabalho de configuração, operação e escalabilidade de um data warehouse. Essas tarefas incluem capacidade de provisionamento, monitoramento e backup do cluster e aplicação de patches e atualizações ao mecanismo Amazon Redshift.

A melhor relação entre preço e performance para data warehouse na nuvem

Dezenas de milhares de clientes usam o Amazon Redshift todos os dias para modernizar as workloads de análise de dados e obter insights para os negócios. Com uma arquitetura de processamento paralelo massivo (MPP) totalmente gerenciada, alimentada por IA, o Amazon Redshift impulsiona a tomada de decisões de negócios de forma rápida e econômica. A abordagem ETL zero da AWS unifica todos os dados para análises poderosas, casos de uso quase em tempo real e aplicações de AI/ML. Compartilhe e colabore em dados com facilidade e segurança dentro e entre organizações, regiões da AWS e até mesmo provedores de dados terceirizados, com o suporte de recursos de segurança líderes do setor e governança refinada. 

Benefícios

- Alcance a melhor relação entre preço e performance em qualquer escala
Obtenha desempenho de preço até 6 vezes melhor do que qualquer outro data warehouse na nuvem, com um data warehouse de processamento paralelo massivo (MPP) totalmente gerenciado, alimentado por IA e criado para proporcionar desempenho, escala e disponibilidade.

- Unifique todos os seus dados com ETL zero
Acesse ou consuma dados com facilidade em seus data lakes, bancos de dados, data warehouses e dados de streaming, com uma abordage de ETL zero no code/low code paras análises integradas

- Maximize o valor com análises abrangentes e ML
Execute consultas SQL e análises de código aberto, potencialize painéis e visualizações, ative análises quase em tempo real e aplicações de IA/ML com mecanismos de análise e linguagens de sua escolha.

- Inove mais rápido com colaboração segura de dados
Compartilhe e colabore com facilidade aproveitando os dados entre todas as organizações, regiões da AWS e até mesmo conjuntos de dados de terceiros, sem movimentar nem copiar dados manualmente e com governança, segurança e conformidade rigorosas.

O Amazon Redshift usa SQL para analisar dados estruturados e semiestruturados em data warehouses, bancos de dados operacionais e data lakes, usando hardware e machine learning criados pela AWS para oferecer a melhor relação entre preço e performance em qualquer escala.

Casos de Uso

Melhorar as previsões financeiras e de demanda
Faça a ingestão de centenas de megabytes de dados por segundo, para que você possa consultar dados quase em tempo real e criar aplicações de análise de baixa latência para detecção de fraudes, tabelas de classificação ao vivo e IoT.

Otimize a business intelligence
Crie relatórios e painéis orientados por insights usando o Amazon Redshift e ferramentas de BI, como Amazon QuickSight, Tableau, Microsoft PowerBI ou outras.

Acelere o machine learning em SQL
Use o SQL para criar, treinar e implantar modelos de ML para muitos casos de uso, incluindo análises preditivas, classificação, regressão e muito mais, para dar suporte a análises avançadas em grandes quantidades de dados.

Monetize seus dados
Crie aplicações com base em todos os seus dados em bancos de dados, data warehouses e data lakes. Compartilhe e colabore com facilidade e segurança para criar mais valor para seus clientes, monetizar seus dados como um serviço e desbloquear novos fluxos de receita.

Combine os dados com conjuntos de dados de terceiros facilmente
Sejam dados de mercado, análises de mídias sociais, dados meteorológicos, entre outros, assine e combine dados de terceiros no AWS Data Exchange com os dados da empresa no Amazon Redshift, sem se preocupar com os processos de licenciamento e integração nem em transferir os dados para o warehouse.

### Amazon Redshift Serverless
Obtenha insights dos dados em segundos, sem precisar gerenciar a infraestrutura do data warehouse

Beneficios

- Começar a fazer análises em poucos segundos
Concentre-se em obter insights começando rapidamente e executando análises preditivas ou em tempo real em todos os seus dados sem se preocupar em gerenciar a infraestrutura do data warehouse.

- Experimente uma alta performance consistente
O ajuste de escala inteligente, proativo e automático para workloads dinâmicas é ativado em dimensões como complexidade de consultas, frequência, extração, transformação e carregamento (ETL) ou padrões de uso de painéis para oferecer otimizações de performance personalizadas.

- Economize custos e fique dentro do orçamento
Pague somente pelo que você usa por segundo e não pague nada quando o data warehouse estiver ocioso. Ajuste as metas de performance desejadas para sua workload para manter uma performance consistente e manter o orçamento.

Por que usar o Amazon Redshift sem servidor?
Execute facilmente workloads de análise de qualquer tamanho sem gerenciar a infraestrutura do data warehouse. Desenvolvedores, cientistas de dados e analistas de dados podem trabalhar em bancos de dados, data warehouses e data lakes para criar aplicações de relatórios e painéis, executar análises em tempo real, compartilhar e colaborar com dados e criar e treinar modelos de machine learning (ML). Você paga apenas pelo que usa, então, economiza nos custos. O Amazon Redshift sem servidor oferece flexibilidade ao prestar suporte a um conjunto diversificado de workloads de complexidade variável, começando por um preço baixo. A nova tecnologia de escalabilidade e otimização baseada em IA (disponível em demonstração) permite que o Amazon Redshift sem servidor provisione e escale de forma automática e proativa a capacidade do data warehouse, oferecendo desempenho rápido até mesmo para as workloads mais exigentes. O sistema usa técnicas de IA para aprender os padrões de workload do cliente em todas as principais dimensões, como consultas simultâneas, complexidade das consultas, influxo de volume de dados e padrões de ETL. Em seguida, ajusta continuamente os recursos ao longo do dia e aplica otimizações de desempenho personalizadas. Essas técnicas holísticas e aprimoradas por IA fornecem a melhor otimização para determinada workload. Você pode definir uma meta de preço-desempenho desejada e o data warehouse escala automaticamente para atingí-la. Carregue dados e comece a consultar imediatamente em um ambiente fácil de usar e sem administração.

Casos de Uso


Análise autosserviço
Faça análises hipotéticas, detecção de anomalias e previsões baseadas em ML e obtenha insights rápidos e práticos baseados nos seus dados.

Ajuste de escala automático para workloads imprevisíveis
Não perca mais tempo determinando a capacidade computacional e enfrentando gastos excessivos ou insuficientes ao executar workloads com uso regular ao longo do dia e picos de atividade que envolvem consultas complexas e difíceis de prever.

Aplicações novas
Não tem certeza de como dimensionar seu data warehouse ao implantar uma nova aplicação orientada por dados? Inicie um endpoint do Amazon Redshift sem servidor e seu data warehouse será dimensionado de acordo com seus requisitos de workload.

Ajuste de escala automático para workloads variáveis
Tem aplicações com alta variabilidade de uso? Pense em suas aplicações de RH, orçamento e relatórios operacionais. Você não precisa mais provisionar ou subprovisionar a capacidade. Evite pagamentos excessivos, problemas de desempenho e experiências ruins do usuário.

Aplicações multilocatário
Para aplicações multilocatário, com cada locatário tendo períodos específicos de ocupação e inatividade, dependendo da hora do dia, do ano, dos eventos promocionais etc., planeje usar um grupo de trabalho para cada locatário com uma ampla faixa de capacidade. Qualquer grupo de trabalho pode aumentar a escala verticalmente com rapidez para lidar com períodos de alta atividade.


### Amazon Athena para Apache Spark

Execute análises interativas no Apache Spark em menos de um segundo

Comece a usar análises interativas com o Amazon Athena para Apache Spark em menos de um segundo para analisar petabytes de dados. As aplicações Spark interativas são iniciadas instantaneamente e executadas de maneira mais rápida com nosso tempo de execução Spark otimizado. Assim, você gasta mais tempo em insights, e não à espera de resultados. Crie aplicações Spark usando a expressividade do Python com uma experiência simplificada de notebook em um console do Athena ou por meio de APIs do Athena. Com o modelo do Athena sem servidor e totalmente gerenciado, não há recursos para gerenciar, provisionar e configurar, nem uma taxa mínima ou custos de configuração. Você apenas pagará pelas consultas que executar.

Benefícios

Acelere o tempo de obtenção de insights
Gaste mais tempo em insights, e não na espera de resultados. As aplicações Spark interativas são iniciadas em menos de um segundo e executadas de maneira mais rápida com nosso tempo de execução Spark otimizado.

Aproveite o Spark para análises complexas e poderosas
Use a expressividade do Python com a famosa framework Spark de código aberto para buscar insights mais complexos com base nos seus dados. Use notebooks para consultar dados, encadear cálculos e visualizar resultados.

Crie aplicações sem gerenciar recursos
Execute aplicações Spark de maneira econômica, sem provisionar e gerenciar recursos. Crie aplicações Spark sem se preocupar com upgrades de versão ou configurações Spark.

Trabalhe com seus dados no local em que eles residem
Trabalhe com dados em vários data lakes, em formatos de dados abertos e com suas aplicações empresariais sem mover os dados. Use os dados descobertos e categorizados pelo AWS Glue para criar seus insights do Spark.

Casos de uso

Explore os dados no local em que eles residem
Use o Athena e o AWS Glue para explorar conjuntos de dados e trabalhar com dados. 

Gere insights em vários conjuntos de dados
Visualize um agrupamento de vários formatos e conjuntos de dados para formular insights.

Conecte suas aplicações empresariais com dados
Crie aplicações SaaS que usam o Athena para Apache Spark e trabalhe interativamente com dados.

Agrupe data lakes e ML
Explore datastores para gerar conjuntos de dados de amostra e recursos interativos.


### AWS Clean Rooms

Crie salas limpas em minutos. Colabore com seus parceiros sem compartilhar dados brutos.

O AWS Clean Rooms ajuda as empresas e seus parceiros a analisar e colaborar com mais facilidade e segurança em conjuntos de dados coletivos, tudo sem compartilhar ou copiar os dados subjacentes. Com o AWS Clean Rooms, você pode criar uma sala limpa de dados segura em minutos e colaborar com qualquer outra empresa na AWS para gerar insights exclusivos sobre campanhas publicitárias, decisões de investimento e pesquisa e desenvolvimento.

O AWS Clean Rooms ajuda os clientes e seus parceiros a colaborar e analisar seus conjuntos de dados coletivos com mais facilidade e segurança, sem compartilhar ou copiar os dados subjacentes uns dos outros.

Casos de uso

Melhorar os insights dos clientes
Reúna dados diferentes de todos os canais de envolvimento e conjuntos de dados de parceiros para formar uma visão totalmente panorâmica dos seus clientes.

Otimize as experiências de marketing e publicidade
Colabore com parceiros de publicidade e marketing para melhorar o planejamento, a ativação e a medição de campanhas e oferecer experiências de consumo melhores e mais relevantes.

Melhore relatórios e medições
Analise com segurança conjuntos de dados confidenciais em empresas e divisões corporativas para prever melhor as tendências do mercado, avaliar riscos e melhorar os relatórios.

Acelerar a pesquisa e o desenvolvimento
Colabore para acelerar com segurança o desenvolvimento de novos produtos, tecnologias e programas que dependem de conjuntos de dados de várias empresas.

### AWS Clean Rooms ML

Aplique ML com seus parceiros sem compartilhar os dados subjacentes

O AWS Clean Rooms ML ajuda você e seus parceiros a aplicar machine learning (ML) que reforça a privacidade a fim de gerar insights preditivos sem exigir o compartilhamento mútuo de dados brutos. O primeiro modelo do recurso é especializado em ajudar as empresas a criar segmentos de semelhanças. Com a modelagem de semelhanças do AWS Clean Rooms ML, você pode treinar seu próprio modelo personalizado usando seus dados e convidar parceiros a trazer uma pequena amostra de seus registros para uma colaboração, com o objetivo de gerar um conjunto expandido de registros semelhantes e, ao mesmo tempo, proteger você e os dados subjacentes dos parceiros. Modelagem para serviços de saúde estará disponível nos próximos meses.

Benefícios do AWS Clean Rooms ML

- Elimine a necessidade de compartilhar dados com seus parceiros para criar, treinar e implantar modelos de ML
Os modelos do AWS Clean Rooms ML são criados de forma nativa dentro do serviço, ajudando você a proteger seus conjuntos de dados e as informações dos clientes. Os modelos são testados em vários conjuntos de dados, incluindo canais de comércio eletrônico, notícias e streaming, eliminando a necessidade de compartilhar seus dados com parceiros para treinar um modelo.

- Aplique modelos criados pela AWS que são treinados de forma personalizada para cada colaboração de dados
O AWS Clean Rooms ML treina um modelo de ML personalizado e privado para você e seus parceiros. Com o AWS Clean Rooms ML, seus dados são usados apenas para treinar seu modelo. Eles não são compartilhados com nenhuma das partes, e você pode remover seus dados ou excluir um modelo personalizado sempre que quiser.

- Economize meses de tempo de desenvolvimento usando um modelo semelhante ao ML pronto para implantação em algumas etapas
O AWS Clean Rooms ML ajuda as empresas a colaborar para gerar insights preditivos usando ML com apenas alguns passos, em vez de passar meses criando, treinando, ajustando e implantando seus próprios modelos.

- Use controles intuitivos que facilitam o ajuste das saídas do modelo com base nas suas necessidades
O AWS Clean Rooms ML fornece controles intuitivos que ajudam você e seus parceiros a ajustar os resultados do modelo de ML aplicado para obter insights preditivos.

Casos de uso

Desenvolva ofertas de viagens com parceiros
As companhias aéreas podem coletar dados sobre clientes fiéis, colaborar com serviços de reserva online e oferecer promoções para usuários com características semelhantes.

Encontre clientes potenciais para seguros de automóveis
Credores e seguradoras de automóveis podem identificar possíveis clientes de seguros de automóveis que compartilham características com um conjunto de proprietários de locações existentes.

Determine segmentos semelhantes para marketing
Marcas e editores podem modelar segmentos semelhantes de clientes no mercado e oferecer experiências publicitárias altamente relevantes.

Acelere a pesquisa farmacêutica
Instituições de pesquisa e redes hospitalares podem encontrar candidatos semelhantes aos participantes de ensaios clínicos existentes para acelerar os estudos clínicos (em breve).

### AWS Data Exchange

Encontre, assine e use dados de terceiros com facilidade na nuvem

Vantagem do AWS Data Exchange
O AWS Data Exchange tem a missão de aumentar a velocidade da obtenção de valor de conjuntos de dados de terceiros na nuvem.

Não há outro lugar em que os clientes possam encontrar arquivos de dados, tabelas de dados e APIs de dados em um vasto portfólio de conjuntos de dados de terceiros. Inovamos continuamente para facilitar a localização de dados de terceiros de todo o mundo em um catálogo de dados, simples de assinar, com opções de preço consistentes e de uso uniforme com serviços de dados, análise e machine learning da AWS. 


### Amazon EMR
Execute e escale facilmente o Apache Spark, o Hive, o Presto e outras workloads de big data

- Realize análises de big data
  + Execute processamento de dados distribuídos e análises de hipóteses em grande escala usando algoritmos estatísticos e modelos preditivos para revelar padrões ocultos, correlações, tendências de mercado e preferências dos clientes.
- Crie pipelines de dados escaláveis
  + Extraia dados de diversas fontes, processe-os em escala e disponibilize-os para aplicações e usuários.
- Processe fluxos de dados em tempo real
  + Analise eventos de origens de dados de transmissão em tempo real para criar pipelines de dados de transmissão de longa duração, alta disponibilidade e tolerantes a falhas.
- Acelere a ciência de dados com a adoção de ML
  + Analise dados usando frameworks de ML de código aberto, como Apache Spark MLlib, TensorFlow e Apache MXNet. Conecte-se ao Amazon SageMaker Studio para realizar treinamento de modelos, análises e relatórios em grande escala.
  

### Amazon EMR Serverless

Amazon EMR Serverless is a serverless option in Amazon EMR that makes it easy for data analysts and engineers to run open-source big data analytics frameworks without configuring, managing, and scaling clusters or servers. You get all the features and benefits of Amazon EMR without the need for experts to plan and manage clusters.

Beneficios

- Run frameworks more easily
  + Select the open-source framework you want to run for your application, such as Apache Spark and Apache Hive, and EMR Serverless automatically provisions and manages the underlying compute and memory resources.
- Scale on demand
  + Run analytics workloads at any scale with automatic on-demand scaling that resizes resources in seconds to meet changing data volumes and processing requirements.
- Optimize costs
  + EMR Serverless automatically scales resources up and down to provide just the right amount of capacity for your application. You pay only for what you use, and you can minimize concerns about over- or under-provisioning.
  
### Amazon FinSpace
Data processing and analytics for Capital Markets with Managed kdb Insights  

Casos de Uso

- Migrate kdb applications to AWS
Quickly gain benefits of cloud scale and availability by lifting and shifting your kdb applications to fully managed service on AWS.

- Rapidly deploy new kdb infrastructure
Reduce time to deploy new kdb applications, with autoscaling and high availability, from weeks to hours.

- Test trading algorithms on petabytes of historical data
Leverage on-demand compute to validate trading strategies against petabytes of historical market data (i.e. backtesting).
  
Casos de Uso
- Variable workloads
  + As workload demands change, scale application resources seamlessly, without having to preconfigure how much compute power and memory you need.
- SLA-sensitive data pipelines
  + Choose the option to pre-initialize application resources and enable response time in seconds for SLA-sensitive data pipelines.
- Development and test environments
  + Spin up a development and test environment quickly and easily, automatically scale with unpredictable usage, and get products to market faster. 

### Os pilares Well-Architect-Framework 

são Excelência Operacional, Segurança, Confiabilidade, Performance, Otimização de Custos e Sustentabilidade. (Sustentabilidade entrou recentemente)

Esse tipo de questão é cobrada na prova e precisa ser memorizada pois podem aparecer opções que aparentemente são atributos da Cloud, mas que não fazem parte do 6 pilares.

Apesar de decorá-los é importante entender o objetivo de cada pilar e como isso reflete na utilização dos recursos da AWS

https://aws.amazon.com/pt/architecture/well-architected/?wa-lens-whitepapers.sort-by=item.additionalFields.sortDate&wa-lens-whitepapers.sort-order=desc

Desacoplamento, Escalabilidade e Monitoramento são requisitos encontrados em arquiteturas bem construídas em Cloud que atendem as melhores práticas, mas que não fazem parte dos 6 pilares.

O pilar de confiabilidade no AWS Well-Architected Framework envolve a capacidade de operar sistemas de forma consistente e resiliente, visando evitar falhas e minimizar impactos em caso de problemas. Isso é alcançado por meio de práticas como redundância, balanceamento de carga, automação de recuperação, testes de resiliência e monitoramento proativo. Priorizar a confiabilidade garante alta disponibilidade, recuperação eficaz de desastres e confiança na operação contínua das aplicações e serviços hospedados na nuvem.

O pilar de Excelência Operacional no AWS Well-Architected Framework enfoca a automação, eficiência e melhoria contínua dos processos de gerenciamento. Isso inclui práticas como automação de implantação, monitoramento proativo, resposta automatizada a eventos, revisões regulares de procedimentos e identificação de áreas para otimização. Ao priorizar a excelência operacional, as organizações podem alcançar um ambiente em nuvem ágil, estável e eficiente, garantindo que suas operações sejam executadas de maneira suave e eficaz.

O pilar de Performance Eficiente no AWS Well-Architected Framework se concentra em otimizar o uso dos recursos de computação para atender às demandas de desempenho com eficiência. Isso envolve dimensionamento adequado, alocação correta de recursos, identificação e eliminação de gargalos de desempenho, monitoramento contínuo e ajustes conforme necessário. Priorizar a performance eficiente permite maximizar a capacidade de resposta e a utilização dos recursos, garantindo um desempenho consistente e eficaz das aplicações hospedadas na nuvem.

O pilar de Otimização de Custos no AWS Well-Architected Framework foca na utilização eficiente dos recursos em nuvem para otimizar os gastos. Isso inclui a escolha adequada de serviços, dimensionamento preciso, monitoramento de custos, eliminação de desperdícios e adoção de práticas econômicas. Ao priorizar a otimização de custos, as organizações podem alcançar um equilíbrio entre desempenho e investimento, garantindo que estejam obtendo o máximo valor de seus recursos na nuvem.

O pilar Segurança se concentra na proteção de informações e sistemas.

O pilar da confiabilidade se concentra nos workloads que executam as funções pretendidas e na recuperação rápida de falhas em atender demandas.

O pilar de eficiência de performance se concentra na alocação estruturada e simplificada de recursos de TI e computação.

### AWS Step Functions 

em plataformas sem servidor atua como um orquestrador de fluxo de trabalho. Ele coordena e gerencia a execução de várias funções sem servidor, serviços e componentes em uma sequência lógica. Isso simplifica a criação de processos complexos ao fornecer uma visão clara das etapas, transições e lógica de execução.

Ao usar o Step Functions em plataformas sem servidor, você pode facilmente integrar diferentes serviços, lidar com retries (rechamadas) , manipular erros e monitorar o progresso de maneira centralizada. Ele permite criar fluxos de trabalho sem servidor mais robustos, controláveis e fáceis de gerenciar, simplificando a criação de aplicações escaláveis e resilientes.

é um serviço de orquestração de fluxo de trabalho que facilita a criação e a coordenação de aplicativos distribuídos e baseados em serviços. Ele permite criar fluxos de trabalho visualmente, definindo passos individuais como funções Lambda, tarefas de ECS, atividades de data pipeline, entre outros. Esses passos são organizados em um gráfico de estado, onde você pode controlar a sequência, os desvios e as decisões. O Step Functions lida automaticamente com o estado e os retries, garantindo a resiliência dos fluxos de trabalho. Isso simplifica a criação de processos complexos, otimiza a organização e oferece uma abordagem mais gerenciável para orquestração de serviços.

Fluxos de trabalho visuais para aplicações distribuídas

Benefícios do Step Functions

Integração rápida
Comece a criar rapidamente usando o Workflow Studio, uma interface simples com o recurso de arrastar e soltar para expressar lógicas de negócios complexas.

Automação simples
Automatize fluxos de trabalho em mais de 220 produtos da AWS sem a necessidade de manutenção do código.

Processar dados sob demanda
Use código para processar dados sob demanda com fluxos de trabalho paralelos de grande escala

Visualização da arquitetura orientada por eventos
Visualize e desenvolva fluxos de trabalho flexíveis para arquiteturas orientadas a eventos.

Como funciona
O AWS Step Functions é um serviço de fluxo de trabalho visual que ajuda os desenvolvedores a usar os produtos da AWS para desenvolver aplicações distribuídas, automatizar processos, orquestrar microsserviços e criar pipelines de dados e machine learning (ML).

Casos de uso

Automatize funções de segurança e TI
Create automated workflows, including manual approval steps, for security incident response.

Orquestre workloads paralelas de grande escala
Iterate over and process large data-sets such as security logs, transaction data, or image and video files.

Automatize os processos de extração, transformação e carregamento (ETL)
Ensure that multiple long-running ETL jobs run in order and complete successfully, without the need for manual orchestration.

Orquestre microsserviços
Combine multiple AWS Lambda functions into responsive serverless applications and microservices.

### EDI totalmente gerenciado: AWS B2B Data Interchange
Automatize e transforme documentos de intercâmbio eletrônico de dados (EDI) em grande escala

Por que usar o B2B Data Interchange?
O AWS B2B Data Interchange automatiza a transformação de transações essenciais para os negócios baseadas em EDI em grande escala, com elasticidade e planos de preço conforme o uso. O B2B Data Interchange reduz o tempo, a complexidade e os custos incorridos para criar e gerenciar EDI com os parceiros comerciais, permitindo que você se concentre em usar os dados transacionados para obter insights.

Benefícios do B2B Data Interchange

- Crie e gerencie fluxos de trabalho baseados em EDI
Automatize a troca de transações de EDI com os parceiros de negócios
Reduza o tempo, a complexidade e o custo associados à criação e ao gerenciamento de soluções de EDI com os parceiros de negócios. Aumente a eficiência das transações, como atendimento de pedidos, processamento de reclamações, gerenciamento de inventário, remessa e logística e aquisições.

- Acesse insights de dados transacionais com mais rapidez
Use os dados para tomar decisões melhores a fim de expandir os negócios e gerenciar proativamente interrupções ou riscos. Aproveite uma interface de pouco código para integração, transformação e aprimoramento de EDI que possibilita usar rapidamente os dados processados em aplicações de negócios e em soluções analíticas.

- Expanda suas redes de parceiros de negócios para oferecer resultados melhores
Convide seus parceiros de negócios para se integrarem com o B2B Data Interchange. Dessa forma, você ganha visibilidade imediata a erros e anomalias de comunicação e transformação. O B2B Data Interchange elimina a necessidade de intervir manualmente no processo de validação técnica.

- Aproveite a abordagem de preço conforme o uso
Pague apenas por perfis de parceiros comerciais ativos e documentos de EDI transformados.

Casos de uso do B2B Data Interchange

- Simplifique suas transações B2B
Use um mapeador EDI de baixo código para configurar e automatizar integrações de dados B2B em grande escala.

- Conecte-se e colabore com parceiros comerciais
Integre, gerencie e interaja com parceiros comerciais adotando o EDI em grande escala.

- Identifique erros, anomalias e tendências nos dados de EDI
Detecte erros de documentos de EDI de entrada e defina alertas para métricas operacionais e relatórios de log.

- Integração com o data lake em tempo real
Aproveite melhor o data lake com acesso em tempo real aos insights.


### AWS App Mesh 

é um service mesh que oferece redes para aplicativos a fim de facilitar a comunicação dos serviços entre si e entre vários tipos de infraestrutura de computação

### O Amazon EventBridge 

é um barramento de eventos sem servidor que torna mais fácil a criação de aplicações orientadas por eventos em escala usando eventos gerados com base em suas aplicações, aplicações integradas de software como serviço (SaaS) e serviços da AWS. Você pode configurar regras de roteamento para determinar para onde enviar seus dados para criar arquiteturas de aplicações que reagem em tempo real às suas origens de dados com o consumidor e editor de eventos completamente dissociados

### MariaDb 

é um banco de dados totalmente gerenciado quando utilizado junto com o RDS, relacional, mas não é 5 x mais rápido que o mySQL.

Nota

Os bancos de dados gerenciados são administrados pela AWS, diminuem a necessidade da mão de obra de instação e manutenção para o cliente, enquanto banco de dados não gerenciados ou gerenciados pelo cliente são bancos que precisam da atuação do cliente na sua instalação e manutenção. Um caso típico é a instalação de algum mecanismo de banco de dados de mercado em uma instância do EC2. Os clientes que desejam um maior controle na administração do banco de dados podem optar por essa segunda opção e instalar mecanismos como o Oracle, MicrosoftSQL, MariaDB, MySQL, entre outros, em máquinas virtuais provisionadas pelo EC2. 

### SQS 

Simple Queue Service é utilizado para enfileirar mensagens e desacoplar o serviços dos sistemas

### AWS Certificate Manager 

permite a criação e gerenciamento de certificados digitais que são utilizados para criptografar os dados entre os usuários e os servidores com base no protocolo https tornando o tráfego de dados seguro. Quando certificados digitais não são utilizados, dados de usuários, senhas, números de documentos e cartões de crédito, etc são trafegados sem nenhuma segurança e podem ser expostos de forma indevida

é um serviço da AWS que facilita a aquisição, implantação e gerenciamento de certificados SSL/TLS para recursos da AWS. Ele oferece certificados gratuitos gerenciados e também permite importar certificados existentes. O Certificate Manager é útil para proteger comunicações entre aplicativos e usuários, garantindo a segurança dos dados transmitidos. Pode ser usado em serviços como o Amazon CloudFront, Elastic Load Balancing e outros para habilitar o tráfego HTTPS. Ele automatiza a renovação de certificados e gerencia tarefas associadas à criptografia, simplificando a administração e a segurança de recursos na nuvem.

### Policies ou Políticas de Pemissão.

Você gerencia o acesso na AWS criando políticas e anexando-as às identidades do IAM (usuários, grupos de usuários ou funções) ou aos recursos da AWS. Uma política é um objeto na AWS que, quando associado a uma identidade ou um recurso, define suas permissões. A AWS avalia essas políticas quando uma entidade de segurança do IAM (usuário ou função) faz uma solicitação. As permissões nas políticas determinam se a solicitação será permitida ou negada. A maioria das políticas são armazenadas na AWS como documentos JSON

### AWS IAM 

é o serviço utilizado para gerenciar acesso de usuário e serviços.

O root user (usuário raiz) é informado no primeiro acesso da sua conta e só é recomendado para as primeiras configurações dos demais acessos, uma vez que ele possui acessos ilimitados a todos os serviços da conta.

O IAM Roles (funções do IAM) é o serviço utilizado para gerenciar os acessos que as aplicações podem receber. Uma aplicação sempre vai possuir uma Role para acessar algum serviço.

podemos gerenciar os acessos das aplicações aos serviços da AWS, como o DynamoDB, RDS, entre outros. Toda integração entre aplicações e serviços requer que as roles sejam criadas com as devidas autorizações em todos os ambientes. As IAM roles permitem autenticação única em contas da AWS e não têm credenciais permanentes. Eles podem ser usados por serviços EC2 e Lambda para acessar recursos sem a necessidade de compartilhar senhas ou chaves de acesso. As políticas de permissão são atribuídas às funções, determinando o que elas podem acessar. As IAM roles também podem ser usadas para estabelecer confiança entre contas, permitindo acesso seguro a recursos específicos em diferentes contas da AWS. Isso aumenta a segurança e facilita a gestão de acesso em ambientes complexos.

Com o IAM Grupos você pode criar um grupo para cada time, liberar os acessos aos recursos ao grupo e ir incluir cada pessoa ao respectivo grupo, isso permite que novos colaboradores sejam cadastrados de uma forma bem mais dinâmica

O IAM Users é utilizado para gerenciar os usuários da sua conta.

O IAM Groups é utilizado para agrupar usuários da sua conta. Permite que você crie grupos para gerenciar melhor e de forma mais ágil a liberação de acesso a determinados perfis de colaboradores. Ex.  Time de Desenvolvimento, Time Devops, Time de Arquitetos, Time de Dbas, etc.

O IAM Grant não é um serviço existente na AWS.

Acessos Federados (Federation) são utilizados para integrar processos de autenticação de terceiros com a AWS. Ex. Google, Facebook, Apple, etc.

As políticas do IAM (Identity and Access Management) são conjuntos de regras definidas que determinam as permissões e o acesso aos recursos da AWS. Elas especificam o que um usuário, grupo ou função pode ou não pode fazer em relação a serviços e ações específicas. As políticas podem ser anexadas a entidades do IAM para controlar o acesso a nível granular. Elas são escritas em JSON e podem ser personalizadas ou baseadas em políticas pré-definidas da AWS. As políticas do IAM desempenham um papel fundamental em garantir a segurança, ao permitir que as organizações controlem minuciosamente quem pode acessar quais recursos e operações na nuvem.

### AWS Wavelength 

é uma região geográfica especializada da AWS que fornece infraestrutura de computação na borda das redes de telecomunicações. Ele é projetado para permitir a execução de cargas de trabalho de baixa latência, reduzindo o tempo de ida e volta entre os aplicativos e os usuários finais.

O AWS Wavelength não é uma tecnologia de monitoramento de tráfego de rede.

O AWS Wavelength não é uma linguagem de programação.

O AWS Wavelength não é uma ferramenta de gerenciamento de banco de dados.

### ElastiCache 

permite o armazenamento em memória para ser utilizados por aplicações escaláveis para guardar informações de sessão, consultas de bancos de dados, entre outros.

### Amazon ElastiCache for Redis 

é um serviço gerenciado da AWS que oferece implantação, operação e escalonamento de clusters Redis em memória. Ele é utilizado para acelerar o desempenho de aplicativos, armazenando dados frequentemente acessados em cache na memória. O ElastiCache for Redis oferece alta disponibilidade com opções de replicação, suporte a backups automáticos e gerenciamento de patches. Além disso, ele permite armazenar dados complexos com estruturas de dados específicas do Redis. O serviço é valioso para aplicativos que exigem baixa latência e alta vazão, como caches de banco de dados, sessões de usuário e análises em tempo real.

### Amazon Elasticsearch Service 

é um serviço totalmente gerenciado com o qual você pode pesquisar, analisar e visualizar seus dados de log de maneira econômica, em escala de petabytes.

ElasticSearch é um serviço para armazenar, analisar e correlacionar uma grande quantidade de dados de logs de seus aplicativos para identificar e resolver gargalos de desempenho e problemas de disponibilidade. OpenSearch é uma bifurcação do Elasticsearch e Kibana de código aberto, licenciada sob a ALv2 e orientada pela comunidade.

### AWS Batch 

possibilita que desenvolvedores, cientistas e engenheiros executem de modo fácil e eficiente centenas de milhares de tarefas de computação em lote na AWS. O AWS Batch provisiona dinamicamente a quantidade e o tipo de recursos computacionais ideais (por exemplo, instâncias otimizadas para CPU ou memória) com base nos requisitos de volume e recursos específicos das tarefas em lote enviadas.

### AWS Storage Gateway 

é um conjunto de serviços de nuvem híbrida que oferece acesso on-premises a armazenamento na nuvem praticamente ilimitado. Os clientes usam o Storage Gateway para integrar o armazenamento da Nuvem AWS com workloads locais para que possam simplificar o gerenciamento do armazenamento e reduzir os custos de casos de uso de armazenamento fundamentais na nuvem híbrida.

é utilizado para o gerenciamento de APIs

### AWS Database Migration Service (AWS DMS) 

ajuda você a migrar bancos de dados para a AWS de modo rápido e seguro.

DataBase Migration Service é utilizado para realizar a migração de banco de dados.

### AWS Organizations 

ajuda você a gerenciar e controlar seu ambiente de maneira centralizada à medida que os negócios e seus recursos da AWS expandem. 
Usando o AWS Organizations, você pode criar novas contas da AWS e alocar recursos, agrupar contas para organizar seus fluxos de trabalho, 
aplicar políticas a contas ou grupos para governança e simplificar o faturamento usando um único método de pagamento para todas as suas contas.

### Amazon Virtual Private Cloud (VPC) 

é um serviço que permite iniciar recursos da AWS em uma rede virtual isolada logicamente definida por você.

A VPC é uma rede privada virtual que é criada junto com a conta e que também permite a criação de subredes dentro dela para fazer esse tipo de separação para hospedar os recursos computacionais para serem distribuídas dentro de uma zona de disponibilidade ou entre elas.

Além da VCP que é criada com a conta, também é possível criar outras VPCs, de acordo com a necessidade do cliente.

O Amazon Virtual Private Cloud (Amazon VPC) oferece controle total sobre seu ambiente de redes virtual, incluindo posicionamento de recursos, conectividade e segurança. Comece a usar configurando sua VPC no console de serviço AWS. Em seguida, adicione recursos a ela, como instâncias do Amazon Elastic Compute Cloud (EC2) e Amazon Relational Database Service (RDS). Por fim, defina como suas VPCs se comunicam entre si, entre contas, zonas de disponibilidade (AZs) ou Regiões da AWS. No exemplo abaixo, o tráfego de rede está sendo compartilhado entre duas VPCs em cada região

### ACL 

é uma camada opcional de segurança que você pode configurar como um firewall para a sua Virtual Private Cloud

### Amazon SageMaker 

é um serviço gerenciado de aprendizado de máquina da AWS que permite criar, treinar e implantar modelos de machine learning de maneira eficiente. Ele oferece um ambiente completo para todo o fluxo de trabalho, desde a preparação dos dados até a implantação do modelo.

O SageMaker possui uma IDE (Integrated Development Environment) que facilita a escrita de código e a colaboração em projetos de aprendizado de máquina. Ele inclui recursos como notebooks Jupyter, pré-configurados com bibliotecas populares, ferramentas de visualização e implantação integrada de modelos em produção, simplificando o ciclo de vida do ML.

### SNS - Simple Notification Service

O Amazon Simple Notification Service (Amazon SNS) é um serviço de mensagens totalmente gerenciado para a comunicação de aplicação para aplicação (A2A) e de aplicação para pessoa (A2P).

Ele é utilizado para implementar processos de PUB/SUB, onde um componente produz uma informação para um ou mais sistemas (assinantes) as consumirem.

https://aws.amazon.com/pt/sns/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc

facilita a integração de sistemas por meio da função Pub/Sub. Utilizando tópicos e assinantes, o SNS permite a publicação de mensagens em tópicos específicos, representando eventos ou categorias. Sistemas interessados se inscrevem nos tópicos pertinentes, indicando o interesse em receber notificações sobre eventos específicos. Quando uma mensagem é publicada, o SNS a entrega a todos os assinantes do tópico, possibilitando a comunicação em tempo real entre sistemas distribuídos. Essa abordagem escalável e flexível facilita a construção de aplicações dinâmicas, permitindo a adição ou remoção dinâmica de assinantes e tópicos. O SNS se destaca como uma ferramenta eficiente para a integração ágil de sistemas em ambientes diversos de desenvolvimento de software.

A funcionalidade pub/sub de aplicação para aplicação fornece tópicos para sistemas de mensagens de alta taxa de transferência baseados em push e de muitos para muitos entre sistemas distribuídos, microsserviços e aplicações sem servidor orientadas por eventos. Usando tópicos do Amazon SNS, seus sistemas editores podem repassar mensagens para um grande número de sistemas de assinantes, incluindo filas do Amazon SQS, funções do AWS Lambda e endpoints HTTPS e o Amazon Kinesis Data Firehose para processamento paralelo.

Serviço Pub/Sub totalmente gerenciado para mensagens A2A e A2P

Obs : Um milhão de solicitações gratuitas por mês com o nível gratuito da AWS

Entregue notificações de aplicação a aplicação (A2A) para integrar e desacoplar as aplicações distribuídas.

Distribua as notificações de aplicação para pessoa (A2P) para seus clientes com textos SMS, notificações por push e e-mail.

Simplifique a arquitetura e reduza os custos com filtragem de mensagens, loteamento, ordenamento e remoção de duplicata.

Aumente a durabilidade das mensagens com arquivamento, novas tentativas de entrega e filas de mensagens não entregues (DLQs).

Como funciona
O Amazon Simple Notiﬁcation Service (Amazon SNS) envia notificações de duas maneiras: A2A e A2P. A maneira A2A fornece um sistema de mensagens com alto throughput e baseado em push para mensagens entre diversos sistemas distribuídos, microsserviços e aplicações sem servidor orientadas a eventos. Essas aplicações incluem o Amazon Simple Queue Service (SQS), o Amazon Kinesis Data Firehose, o AWS Lambda e outros endpoints HTTPS. A funcionalidade A2P, por sua vez, permite o envio de mensagens para seus clientes utilizando textos SMS, notificações por push e e-mail. 

Casos de uso

Integre suas aplicações com mensagens FIFO
Entregue mensagens de maneira estritamente ordenada, primeiro a entrar, primeiro a sair (FIFO), para manter a precisão e a consistência entre aplicações independentes.

Criptografe com segurança a entrega de mensagens de notificação
Criptografe mensagens com o AWS Key Management Service (KMS), garanta a privacidade do tráfego com o AWS PrivateLink e controle o acesso com tags e políticas de recursos.

Capture e divulgue eventos de mais de 60 produtos da AWS
Divulgue eventos em categorias da AWS, como análise, computação, contêineres, bancos de dados, IoT, machine learning (ML), segurança e armazenamento.

Envie textos SMS para clientes em mais de 240 países
Use SMS em todo o mundo, com redundância entre provedores. Defina a identidade de origem do SMS com um ID do remetente, código longo, código curto, TFN ou 10DLC.

### SQS - Simple Queue Service

O Amazon Simple Queue Service (Amazon SQS) oferece uma fila hospedada segura, durável e disponível que permite integrar e desacoplar sistemas de software e componentes distribuídos.

é um serviço de filas de mensagens gerenciado que permite o desacoplamento e a escalabilidade de microsserviços, sistemas distribuídos e aplicações sem servidor. O SQS elimina a complexidade e a sobrecarga associadas ao gerenciamento e à operação de middleware orientado a mensagens, além de permitir que os desenvolvedores se dediquem a criar diferenciais

https://docs.aws.amazon.com/pt_br/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html

Filas de mensagens gerenciadas para microsserviços, sistemas distribuídos e aplicações com tecnologia sem servidor

Por que escolher o Amazon SQS?
Saiba como as filas de primeiro a entrar, primeiro a sair (FIFO) ajudam a garantir que as mensagens enviadas aos sistemas sejam publicadas na ordem correta.

Benefícios do Amazon Simple Queue Service

Sobrecargas simplificadas
Elimine a sobrecarga sem a necessidade de pagamentos adiantados e sem a necessidade de gerenciar software ou manter a infraestrutura.

Confiabilidade em grande escala
Entregue com segurança grandes volumes de dados, em qualquer nível de throughput, sem perder mensagens ou depender da disponibilidade de outros serviços.

Segurança
Envie os dados confidenciais seguramente entre as aplicações e gerencie centralmente as chaves usando o AWS Key Management.

Escalabilidade econômica
Escale de maneira elástica e econômica de acordo com o uso para não haver a necessidade de se preocupar com a capacidade de planejamento e provisionamento prévio.

Como funciona?
O Amazon Simple Queue Service (SQS) permite que você envie, armazene e receba mensagens entre componentes de software em qualquer volume, sem perder mensagens ou precisar que outros serviços estejam disponíveis.

Casos de uso
Aumente a confiabilidade e escala da aplicação
O Amazon SQS oferece uma maneira simples e confiável para os clientes desacoplarem e conectarem componentes (microsserviços) usando filas.

Desacople microsserviços e processe aplicações orientadas a eventos
Separe o front-end dos sistemas de back-end, como em uma aplicação bancária. Os clientes obtêm uma resposta imediata, mas os pagamentos das contas são processados em segundo plano.

Garanta que o trabalho seja concluído de forma econômica e dentro do prazo
Coloque o trabalho em uma única fila onde vários trabalhadores em um grupo de dimensionamento automático aumentam e diminuem a escala verticalmente com base na workload e nos requisitos de latência.

Mantenha a ordem das mensagens com desduplicação
Processe mensagens em alta escala enquanto mantém a ordem das mensagens, permitindo desduplicá-las.


### AWS Personal Health Dashboard 

fornece alertas e orientações proativas sobre eventos da AWS que podem impactar sua infraestrutura específica. Disponível para todos os clientes da AWS, ele exibe eventos recentes e notificações para facilitar o gerenciamento de situações ativas e o planejamento de atividades programadas. Esses alertas ajudam a identificar mudanças que podem afetar seus recursos da AWS e oferecem orientações para diagnóstico e resolução de problemas.

Além disso, o painel (Dashboard) permite a criação de alertas personalizados para eventos específicos, suportando diversos canais de notificação, como dispositivos móveis e e-mail. Essas notificações contêm instruções detalhadas e orientações específicas, incluindo recomendações e links úteis, para simplificar a ação diante de eventos que afetam seus recursos. Isso resulta em economia de tempo na resolução de problemas e garante uma visão personalizada e eficaz do status dos produtos da AWS que sustentam suas aplicações.

### AWS Glue 

é um serviço de ETL (Extração, Transformação e Carga) gerenciado que automatiza a preparação e transformação de dados para análises. Ele pode ser usado para converter arquivos que trafegam entre sistemas, como transformar dados brutos em formatos prontos para análise. O Glue oferece uma interface visual para criar fluxos de trabalho ETL, mas também suporta scripts em PySpark ou Scala. Seu papel crucial é simplificar o processo de manipulação e conversão de dados, acelerando a preparação para análises posteriores.

Descubra, prepare e integre todos os seus dados em qualquer escala

Preparar seus dados para obter resultados de qualidade é a primeira etapa de um projeto de análise ou ML. O AWS Glue é um serviço de integração de dados com tecnologia sem servidor que torna a preparação de dados mais simples, rápida e barata. Você pode descobrir e se conectar a mais de 70 fontes de dados diversas, gerenciar seus dados em um catálogo de dados centralizado e criar, executar e monitorar visualmente pipelines ETL para carregar dados em seus data lakes.

Benefícios do AWS Glue

- Escale sob demanda
Escala de petabytes, cobrança conforme o uso, qualquer tamanho de dados

- Ferramentas personalizadas
Ofereça suporte a todos os usuários de dados, de desenvolvedores a usuários corporativos

- Suporta todas as workloads
Suporte flexível para ETL, ELT, batch, streaming e muito mais, sem bloqueio

- Tudo em um
Recursos completos de integração de dados em um serviço sem servidor

O AWS Glue é um serviço de integração de dados com tecnologia sem servidor que facilita a descoberta, preparação, movimentação e integração de dados de várias fontes para análise, machine learning (ML) e desenvolvimento de aplicações.

Opções de mecanismos de integração de dados
Escolha seu mecanismo de integração de dados preferido no AWS Glue para atender aos seus usuários e workloads.

ETL orientado por eventos
O AWS Glue pode executar seus trabalhos de extração, transformação e carregamento (ETL) à medida que chegam novos dados. Por exemplo, é possível configurar o AWS Glue para iniciar trabalhos de ETL a serem executados assim que novos dados estão disponíveis no Amazon Simple Storage Service (S3).

Catálogo de dados do aws Glue
Você pode usar o catálogo de dados para descobrir e pesquisar rapidamente diversos conjuntos de dados da AWS sem mover os dados. Quando são catalogados, os dados são disponibilizados imediatamente para pesquisa e consulta por meio do Amazon Athena, do Amazon EMR e do Amazon Redshift Spectrum.

Trabalho de ETL sem código
O AWS Glue Studio torna mais fácil criar, executar e monitorar visualmente os trabalhos ETL do AWS Glue. Você pode criar trabalhos ETL que migram e transformam os dados usando um editor do tipo arrastar e soltar, e o AWS Glue gera automaticamente o código.

Gerencie e monitore a qualidade dos dados
A Qualidade de dados do AWS Glue automatiza a criação, o gerenciamento e o monitoramento de regras de qualidade de dados para ajudar a garantir dados de alta qualidade nos data lakes e pipelines.

Preparação dos dados
Com o AWS Glue DataBrew, é possível explorar e fazer experimentos dos dados diretamente de seu data lake, data warehouses e bancos de dados, incluindo o Amazon S3, o Amazon Redshift, o AWS Lake Formation, o Amazon Aurora e o Amazon Relacional Database Service (RDS). Escolha entre mais de 250 transformações predefinidas no DataBrew para automatizar tarefas de preparação de dados, como filtragem de anomalias, padronização de formatos e correção de valores inválidos.

Casos de uso

Explore, experimente e processe dados de forma interativa
Ao usar sessões interativas do AWS Glue, os engenheiros de dados podem explorar e preparar dados de forma interativa usando o ambiente de desenvolvimento integrado (IDE) ou o caderno de sua escolha.

Descubra dados de forma eficiente
Identifique rapidamente os dados na AWS, no local e em outras nuvens e, em seguida, disponibilize-os instantaneamente para consulta e transformação.

Simplifique o desenvolvimento de pipeline ETL
Remova o gerenciamento de infraestrutura com provisionamento automático e gerenciamento de funcionários e consolide todas as suas necessidades de integração de dados em um único serviço.

Suporte a várias estruturas de processamento e workloads
Suporte mais fácil a várias estruturas de processamento de dados, como ETL e ELT, e várias workloads, incluindo batch, microbatch e streaming.

### AWS Glue Data Quality

Forneça dados de alta qualidade em seus data lakes e pipelines

Os data lakes podem se tornar pântanos de dados sem a devida supervisão. Configurar verificações de qualidade de dados é demorado, tedioso e propenso a erros. Você deve criar manualmente regras de qualidade de dados e escrever código para monitorar os pipelines de dados e alertar os consumidores de dados quando a qualidade dos dados se deteriorar. O AWS Glue Data Quality reduz esses esforços manuais de qualidade de dias para horas. Ele calcula estatísticas automaticamente, recomenda regras de qualidade, monitora e alerta você quando detecta problemas. Para problemas ocultos e difíceis de encontrar, o Glue Data Quality usa algoritmos de ML. O poder combinado da abordagem baseada em regras e de ML, juntamente com a solução sem servidor, escalável e aberta, permite que você forneça dados de alta qualidade para tomar decisões comerciais confiantes. 

Atributos do AWS Glue Data Quality

- Qualidade de dados sem servidor, econômica e em escala de petabytes, sem bloqueio

O AWS Glue não tem servidor, então você pode escalar sem precisar gerenciar a infraestrutura. Ele pode ser escalado para qualquer tamanho de dados e apresenta cobrança conforme o uso para aumentar a agilidade e melhorar os custos. O AWS Glue Data Quality usa o Deequ, uma framework de código aberto criada pela Amazon usada para gerenciar conjuntos de dados em escala de petabytes. Por ser criado usando código aberto, o AWS Glue Data Quality oferece flexibilidade e portabilidade sem bloqueios.

- Comece rapidamente com recomendações automáticas de regras

O AWS Glue Data Quality calcula automaticamente as estatísticas para os seus conjuntos de dados. Ele usa essas estatísticas para recomendar um conjunto de regras de qualidade que verifica a atualidade, a precisão, a integridade e até mesmo problemas difíceis de encontrar. Você pode ajustar as regras recomendadas, descartar regras ou adicionar novas regras conforme necessário. Se detectar problemas de qualidade, o AWS Glue Data Quality também alertará você para que você possa agir sobre eles.

- Descubra problemas e anomalias ocultas de qualidade de dados usando ML

O AWS Glue Data Quality é inteligente. Ele aprende padrões sobre estatísticas de dados coletadas ao longo do tempo usando algoritmos de ML. Ele detecta anomalias, padrões de dados incomuns e alerta os usuários. Ele também cria regras automaticamente para monitorar esses padrões específicos para que você possa criar regras de qualidade de dados progressivamente.

- Obtenha dados de qualidade em repouso e em pipelines

Seus dados ficam em diferentes repositórios e se movem de um para o outro. É importante monitorar a qualidade dos dados quando eles chegam e quando estão em trânsito. As regras do AWS Glue Data Quality podem ser aplicadas a dados em repouso nos seus conjuntos de dados e a data lakes e pipelines de dados inteiros em que os dados estão em movimento. Você pode aplicar regras a vários conjuntos de dados. Para pipelines de dados criados no AWS Glue Studio, você pode aplicar uma transformação para avaliar a qualidade de todo o pipeline por uma fração do custo, pois os dados já estão na memória. Você também pode definir regras para interromper o pipeline em caso de deterioração da qualidade, evitando que dados incorretos cheguem aos seus data lakes.

- Entenda e corrija problemas de qualidade dos dados

Use mais de 25 regras predefinidas do AWS Glue Data Quality para validar os dados e identificar dados específicos que causam problemas. Implemente verificações de qualidade de dados que comparem diferentes conjuntos de dados em fontes de dados distintas em minutos com regras prontas para uso. Com o Glue ETL, você pode corrigir facilmente esses problemas e ingerir dados de alta qualidade nos repositórios de dados.

### Mecanismos de integração de dados do AWS Glue
Escolha o mecanismo de integração de dados certo para suas habilidades de usuário e workloads de análise

O AWS Glue é um serviço de integração de dados de tecnologia sem servidor que oferece vários mecanismos de integração de dados para dar suporte a seus usuários e workloads. Com o AWS Glue, você pode usar o mecanismo apropriado para qualquer workload, com base nas características do seu workload e nas preferências dos seus desenvolvedores e analistas.

Principais recursos

- AWS Glue para Apache Spark
O AWS Glue fornece uma infraestrutura de tecnologia sem servidor e otimizada para performance para executar o Apache Spark para integração de dados e trabalhos de extração, transformação e carregamento (ETL). O AWS Glue para Apache Spark oferece suporte ao processamento em lotes e fluxos e acelera a ingestão, o processamento e a integração de dados. Em seguida, você pode criar e atualizar seu data lake e data warehouse e extrair insights dos dados com mais rapidez.

- AWS Glue para Ray
Com o AWS Glue para Ray, seus engenheiros de dados e desenvolvedores podem processar grandes conjuntos de dados usando Python e bibliotecas Python populares. O AWS Glue usa o Ray (Ray.io), uma estrutura de computação unificada de código aberto usada para escalar workloads em Python. O AWS Glue para Ray inclui bibliotecas populares de processamento de dados em Python, para que você possa trazer suas próprias bibliotecas para personalizar seu trabalho de integração de dados.

- AWS Glue para Python Shell
Com o AWS Glue para Python Shell, você pode usar um trabalho do Python Shell para executar scripts Python no AWS Glue. Por meio desses trabalhos, você pode escrever trabalhos complexos de integração e análise de dados em Python. Os trabalhos do AWS Glue para Python Shell oferecem bibliotecas de análise comuns prontas para uso, incluindo Pandas, NumPy e Amazon SageMaker Data Wrangler. Os clientes podem usar a funcionalidade incluída para se conectarem a diversos bancos de dados, data warehouses e serviços da AWS.


### AWS Lake Formation

Governe, proteja e compartilhe dados de forma centralizada para análise e aprendizado de máquina

Benefícios do Lake Formation

Gerenciar permissões
Gerencie permissões de acesso refinadas ao data lake usando recursos familiares semelhantes a bancos de dados.

Gerenciamento escalar
Simplifique o gerenciamento e a governança da segurança para seus usuários em grande escala.

Insights mais profundos
Obtenha rapidamente insights mais profundos a partir de dados compartilhados com segurança com usuários internos e externos.

Auditoria de dados
Monitore seu acesso aos dados e ajude a alcançar a conformidade com uma auditoria abrangente de dados.

Como funciona?
O AWS Lake Formation centraliza o gerenciamento de permissões de seus dados e facilita o compartilhamento em toda a organização e externamente.

Casos de uso

- Gerencie permissões usando recursos familiares semelhantes a bancos de dados
Centralize permissions management for data resources, including databases and tables, from one place in the AWS Glue Data Catalog.

- Governe e ajude a proteger seus dados em grande escala
Scale permissions across your users by setting attributes on data and applying attribute permissions.

- Simplifique o compartilhamento de dados dentro e fora da sua organização
Encourage innovation by allowing users to quickly find, appropriately access, and share data with confidence in accordance with your goals and policies.

- Monitore o acesso e melhore a conformidade com a auditoria
Proactively address data challenges and protect your business with comprehensive data-access auditing.


### AWS DataSync 

é utilizado para realizar a sincronização automática entre dados da infraestrutura on premise e da AWS.

é utilizado para automatizar e otimizar processos de sincronização de dados entre Data Centers.

é um serviço utilizado para realizar a sincronização de dados de forma automática da sua infraestrutura on premisse com a AWS  e utiliza as conexões de rede estabelecidas.

### Amazon CloudTrail 

é um serviço de auditoria que registra todas as atividades da conta na AWS. Ele fornece logs detalhados que rastreiam ações realizadas por usuários, aplicativos e serviços, permitindo monitorar quem fez o quê e quando. Os logs de auditoria do CloudTrail incluem informações sobre ações de gerenciamento de recursos, acessos a serviços e modificações de configurações. Isso ajuda a atender requisitos de conformidade, detectar atividades suspeitas e investigar incidentes de segurança, oferecendo uma visão completa das operações realizadas em sua infraestrutura na nuvem.

### shared responsability

A AWS protege o data center, enquanto o cliente protege as aplicações.

O modelo de responsabilidade compartilhada explora bastante quais são as diferentes atividades de responsabilidade da AWS e do cliente dono de uma conta, para o melhor uso de Cloud.

No geral a AWS é responsável por tudo relacionado a infraestrutura dos datacenters e redes (incluindo softwares do Hypervisor) e os clientes são responsáveis pela segurança dos seus sistemas e aplicações.

A AWS protege o data center, faz manutenção em hardware, criptografa os dados na camada física, atualiza softwares de base, mas se o cliente não desenhar uma aplicação segura, deixar senhas expostas em git, não fizer as próprias criptografias, uso de certificados e etc, isso é responsabilidade dele e não da AWS.

### AWS X-Ray 

é um serviço de análise de desempenho e depuração que permite rastrear e entender o comportamento de aplicações distribuídas. Ele fornece insights sobre latência, erros e fluxos de solicitação. Em ambientes de teste, o X-Ray ajuda a identificar gargalos e problemas antes do lançamento. Em produção, auxilia na detecção e solução rápida de problemas, melhorando a confiabilidade e a experiência do usuário. Ao integrar o X-Ray ao código, você pode coletar informações de rastreamento detalhadas em toda a pilha de aplicativos, facilitando a otimização e a manutenção contínua.

### AWS Pricing Calculator 

é uma ferramenta online da AWS que permite estimar os custos de serviços e recursos da nuvem antes de implantá-los. Ele oferece uma interface intuitiva para selecionar serviços, configurar detalhes e ajustar parâmetros de uso. Com o Pricing Calculator, os usuários podem prever os gastos, otimizar configurações e planejar orçamentos para projetos e cargas de trabalho na AWS. Isso ajuda a tomar decisões informadas sobre dimensionamento, arquitetura e alocação de recursos, evitando surpresas nos custos.

### AWS Billing e Cost Management 

são o conjunto de serviços que você usa para pagar o faturamento, monitorar seu uso e analisar e controlar seus custos


### tolerância a falha

Uma das premissas do desenvolvimento de aplicações resilientes é saber que os componentes podem falhar e ter um plano para que eles continuem funcionando mesmo assim permanecendo confiáveis e resilientes. Na AWS essa premissa está no pilar de confiabilidade do Well-Architect Framework, que ajuda arquitetos de nuvem a construirem infraestruturas seguras, resilientes, eficientes e de alta performance para aplicações e cargas de trabalho. Baseado em 6 pilares (excelência operacional, segurança, confiabilidade, eficiência de performance, otimização de custos, sustentabilidade), o AWS Well-Architected Framework fornece uma abordagem consistente para que clientes e parceiros avaliem arquiteturas e implementem designs que podem se expandir com o tempo com economia e qualidade.

### AWS Application Discovery Service 

é uma ferramenta da Amazon Web Services que ajuda as empresas a mapearem e entenderem seus ativos de TI existentes em seus ambientes locais. Ele coleta informações detalhadas sobre servidores, aplicativos e dependências, facilitando a migração para a nuvem, otimização de recursos e planejamento de capacidade. O serviço fornece insights valiosos sobre o ambiente de TI, identificando oportunidades de economia de custos, riscos e dependências críticas. Ao automatizar a descoberta e a análise de ativos, o AWS Application Discovery Service é uma ferramenta fundamental para empresas que buscam maximizar os benefícios da computação em nuvem.

### AWS Application Migration Service (MGN) 

é uma solução da Amazon Web Services que simplifica o processo de migração de aplicativos e cargas de trabalho para a nuvem AWS. Ele automatiza tarefas complexas, como replicação de dados em tempo real e criação de snapshots, proporcionando economia de custos e eficiência operacional. O MGN suporta múltiplos métodos de migração, permitindo que as empresas escolham a abordagem mais adequada às suas necessidades. Além disso, ajuda a identificar e avaliar as dependências de aplicativos, facilitando uma migração mais precisa e minimizando interrupções nos negócios.

### Amazon AppFlow 

você não precisa investir tempo significativo e uma equipe de desenvolvedores altamente qualificada para criar e manter conectores de API personalizados de serviços da AWS com o objetivo de fazer o intercâmbio de dados com aplicativos de SaaS.

Automatizar fluxos de dados entre software como serviço (SaaS) e serviços da AWS

Serviço de integração totalmente gerenciado para transferir dados entre serviços como Salesforce, SAP, Google Analytics e Amazon Redshift.

Transfira dados em escala sem a necessidade de provisionar recursos do sistema.

Automatize a catalogação de seus dados para descobrir e compartilhar nos serviços de análise e machine learning da AWS, como SageMaker Data Wrangler.

Simplifique e automatize a preparação de dados com transformações, particionamento e agregação.

Como funciona
Automatize fluxos de dados bidirecionais entre aplicações SaaS e serviços da AWS com o Amazon AppFlow em apenas alguns cliques. Execute fluxos de dados na frequência que você escolher, seja em um agendamento, em resposta a um evento de negócios ou sob demanda. Simplifique a preparação de dados com transformações, particionamento e agregação. Automatize a preparação e o registro de seu esquema com o Catálogo de Dados do AWS Glue para que você possa descobrir e compartilhar dados com serviços de análises e machine learning da AWS.

Por que o Amazon AppFlow?
O Amazon AppFlow é um serviço de integração totalmente gerenciado que ajuda a transferir dados com segurança entre aplicações de software como serviço (SaaS), como Salesforce, SAP, Google Analytics, Facebook Ads e ServiceNow, e serviços da AWS, como Amazon Simple Storage Service (S3) e Amazon Redshift com alguns cliques. Saiba como começar a usar o Amazon AppFlow hoje mesmo.

Casos de uso

Visibilidade de 360 graus do cliente
Obtenha visibilidade de 360 graus da jornada do cliente, integrando marketing, atendimento ao cliente e dados de vendas.

Enriqueça os dados de SaaS
Enriqueça os dados de SaaS ingerindo conjuntos de dados no Amazon SageMaker Data Wrangler, preparando dados para o treinamento do modelo de ML e operacionalizando seus dados com processo de ETL reverso.

Crie fluxos de trabalho baseados em eventos
Automatize processos em uma aplicação com base nos dados de outra, como criar registros no Salesforce a partir de novos leads do Marketo.

Armazenar e analisar dados do Salesforce
Transfira dados de registros de oportunidades do Salesforce para uma tabela do Amazon Redshift a fim de atualizar seus painéis em tempo real.


### AWS Backup

Para armazenar backups

### AWS Console 

é a interface web onde você pode gerenciar sua conta e seus serviços 

### AWS SDK

Para desenvolver aplicativos

AWS SDK (Software Development Kit) é um conjunto de ferramentas e bibliotecas fornecido pela AWS para desenvolvedores criarem aplicativos que interagem com os serviços da nuvem da AWS. Ele oferece APIs e recursos de programação que permitem aos desenvolvedores integrar facilmente funcionalidades de serviços da AWS em suas aplicações. O SDK está disponível em várias linguagens de programação, incluindo Java, Python, JavaScript, .NET e mais. Ele simplifica tarefas complexas, como autenticação, chamadas de API, gerenciamento de credenciais e manipulação de solicitações e respostas, permitindo que os desenvolvedores criem aplicativos eficientes e escaláveis que interagem com os serviços da AWS de forma segura e confiável.

simplifica o uso do AWS Services, fornecendo um conjunto de ferramentas e bibliotecas consistentes e familiares para os desenvolvedores

é uma plataforma de desenvolvimento que acelera o processo de desenvolvimento de software na AWS, apesar disso, o acesso tem que ser concedido pelo IAM.

você acessa e gerencia serviços da AWS com sua linguagem ou plataforma de desenvolvimento preferida. 

SDKs de mobilidade - Web e Plataforma Móvel

SDKs para dispositivos IoT

IDE e Kits de ferramentas de IDE

Ferramentas da linha de comando

Ferramentas do desenvolvedor da AWS

Linguagens: JavaScript, Python, Java, C#, PHP, Node, .Net, etc.

### AWS CloudShell

Os scripts Shell permitem que administradores e desenvolvedores criem pequenos programas para automatizarem a administração de um sistema. Com o AWS CloudShell, através de um navegador, você pode iniciar diretamente do AWS Management Console o CLI usando seu shell preferido, comoBash PowerShell, ouZ shell. E você pode fazer isso sem precisar baixar ou instalar ferramentas de linha de comando.

### AWS Management Console 

é uma interface baseada na web que permite aos usuários interagir e gerenciar serviços da AWS de forma intuitiva. Ele oferece uma visão unificada dos recursos, permitindo criar, configurar e monitorar serviços sem a necessidade de linha de comando. Com uma interface amigável, o Console facilita a administração de recursos, o gerenciamento de permissões, o monitoramento de métricas e o acesso a recursos de aprendizado. Isso agiliza as tarefas de gerenciamento e configuração, mesmo para usuários sem conhecimento técnico profundo.



### O AWS Cloud9 

é um serviço que permite a codificação através de uma IDE que pode ser acessada através de um navegador, com suporte a mais de 40 linguagens de programação.

### AWS Amplify

é um conjunto de ferramentas e recursos que permite que desenvolvedores frontend desenvolvam para plataformas móveis e Web criem aplicações completas de forma rápida e fácil na AWS. Eles podem contar com a flexibilidade do uso de todos os serviços da AWS para se adaptar à evolução dos casos de uso. Com o Amplify, você pode configurar o backend de uma aplicação Web ou móvel e conectá-la em minutos, criar visualmente o frontend de uma IU para a Web e gerenciar facilmente o conteúdo da aplicação fora do Console AWS

### O AWS Device Farm 

é um serviço que permite executar uma bateria de testes paralelos em diversos dispositivos móveis e navegadores.

Permitindo testes em paralelo em vários dispositivos. O AWS Device Farm é um serviço da Amazon Web Services (AWS) que permite aos desenvolvedores testar seus aplicativos móveis de forma eficiente em uma ampla variedade de dispositivos reais e emuladores. Ele oferece um ambiente de teste escalável, onde os aplicativos podem ser submetidos a testes de interface do usuário, desempenho e segurança. Com o Device Farm, os desenvolvedores podem identificar problemas de compatibilidade, erros de funcionamento e melhorar a qualidade geral de seus aplicativos antes de lançá-los no mercado. Ele ajuda a acelerar o processo de desenvolvimento, economizar tempo e recursos, além de garantir que os aplicativos funcionem de maneira confiável em diversos dispositivos móveis e plataformas.

### TCO (Total Cost of Ownership) na AWS 

refere-se ao cálculo abrangente dos custos envolvidos na implantação e operação de infraestrutura na nuvem em comparação com ambientes tradicionais. A quantidade de servidores tem um impacto direto no TCO, uma vez que mais servidores geralmente resultam em custos mais altos devido a fatores como licenciamento, manutenção, energia e espaço físico. Na AWS, a escalabilidade permite dimensionar recursos de acordo com as necessidades, otimizando custos. Ao adotar serviços gerenciados, como o Amazon EC2 Auto Scaling, é possível ajustar automaticamente a quantidade de servidores conforme a demanda, reduzindo os custos desnecessários e contribuindo para um TCO mais favorável.

### AWS Saving Plans 

é um modelo flexível de compromisso de pagamento que oferece economias significativas em relação às taxas sob demanda. Ele permite aos clientes obter descontos em instâncias EC2 e recursos de computação da AWS em troca de um compromisso de uso a longo prazo. Ao contrário de instâncias reservadas tradicionais, o Saving Plans oferece flexibilidade em relação à família de instâncias e à região, permitindo otimizar economias. Comparado a outros planos, como o Reserved, o Saving Plans oferece uma abordagem mais ampla, permitindo economias em diferentes tipos de instâncias e simplificando o gerenciamento de descontos em toda a infraestrutura da AWS.

### Amazon Lightsail 

é um serviço da AWS que simplifica a criação, implantação e gerenciamento de recursos de nuvem para aplicativos. Ele oferece instâncias de máquinas virtuais, bancos de dados, armazenamento, redes e mais, com uma interface fácil de usar e preços previsíveis. Ideal para usuários iniciantes ou projetos menores, o Lightsail oferece opções pré-configuradas e planos mensais, eliminando a complexidade da configuração de recursos avançados. No entanto, para necessidades mais escaláveis ou personalizadas, os usuários podem optar por serviços AWS mais avançados, mantendo a capacidade de integração entre eles.

### Security Group 

é utilizado para controlar o tráfego de entrada e saída de dados das sub-redes, está mais associado a segurança dos bancos de dados.

é uma espécie de firewall para as máquinas de uma VPC, você pode utilizá-lo para agrupar diversas máquinas com a mesma função como, banco de dados, aplicação, também pode ser utilizada no lançamento de novas máquinas para receber as mesmas configurações de entrada e saída de dados do grupo.

### AWS Security Hub 

fornece uma visão consolidada da postura de segurança em serviços da AWS, facilitando a identificação e a correção de vulnerabilidades e ameaças. Ele automatiza a agregação e a análise de resultados de verificações de segurança de vários serviços, permitindo a identificação de ameaças e vulnerabilidades em tempo real e simplificando a gestão de segurança na nuvem. O Security Hub ajuda a garantir a conformidade e a proteção contra ameaças em ambientes de nuvem da AWS.

### AWS CloudFront

 aumenta a performance para o usuário final.
 
 é um serviço rápido de rede de entrega de conteúdo (CDN) que entrega dados, vídeos, aplicações e APIs a clientes em todo o mundo com segurança, baixa latência e altas velocidades de transferência em um ambiente de uso facilitado para desenvolvedores.
 
### AWS CodeDeploy 

é um serviço totalmente gerenciado de implantação que automatiza implantações de software em diversos serviços de computação como Amazon EC2, AWS Fargate, AWS Lambda e servidores locais. O AWS CodeDeploy facilita o lançamento rápido de novos recursos, ajuda a evitar tempo de inatividade durante a implantação de aplicativos e lida com a complexidade de atualizá-los. Você pode usar o AWS CodeDeploy para automatizar implantações de software e eliminar a necessidade de operações manuais propensas a erros. O serviço é dimensionado para estar de acordo com as suas necessidades de implantação

### Amazon MQ 

é um serviço gerenciado de mensageria que facilita a configuração e operação de brokers de mensagens, compatível com os protocolos Apache ActiveMQ e RabbitMQ. Ele fornece uma solução escalável e de alta disponibilidade para troca de mensagens entre aplicativos distribuídos. Os benefícios do Amazon MQ incluem a eliminação da complexidade de gerenciamento de infraestrutura de brokers, a garantia de segurança e confiabilidade na entrega de mensagens e a compatibilidade com ferramentas e aplicativos existentes que utilizam os protocolos suportados. Com o Amazon MQ, os desenvolvedores podem se concentrar na construção de aplicativos sem se preocupar com a infraestrutura de mensageria subjacente.

Agentes de mensagens de código aberto de serviço totalmente gerenciado

Migre as aplicações mais facilmente com endpoints atualizados, APIs e protocolos com o padrão da indústria.

Reduza tarefas demoradas, como administração, operações de manutenção e gerenciamento de segurança para agentes de mensagens.

Garanta a alta disponibilidade de suas aplicações e a durabilidade das mensagens nas zonas de disponibilidade da AWS.

Como funciona?
Os agentes de mensagens permitem que sistemas de software, que geralmente usam diferentes linguagens de programação em várias plataformas, se comuniquem e troquem informações. O Amazon MQ é um serviço de agente de mensagens gerenciado para Apache ActiveMQ e RabbitMQ que simplifica a configuração, a operação e o gerenciamento de agentes de mensagens na AWS. Com algumas etapas, o Amazon MQ pode provisionar seu agente de mensagens com suporte para atualizações de versões de software.

Casos de uso

Mensagens de evento de baixa latência
Garanta baixa latência para milhares de eventos, para que as aplicações tenham as informações mais recentes possíveis.

Migre com configurações flexíveis
Migre de on-premises para o Amazon MQ com ativo/em espera, uma rede de agentes ou configurações de cluster.

Invoque funções do AWS Lambda
Integre aplicações e use as funções Lambda para pesquisar o agente de mensagens do Amazon MQ.


### Uma equipe de desenvolvimento está encarregada de redesenhar um sistema para modernizá-lo na AWS. Um dos requisitos não funcionais é a redução da interdependência para minimizar possíveis falhas entre os componentes. Qual dos seguintes conceitos deve ser aplicado?
 
Desacoplamento é um conceito de arquitetura de sistemas distribuídos, que permite que os sistemas sejam desenvolvidos de forma independente e que suas integrações sejam realizadas através de um serviço de mensageria como o SQS, SNS, Rabitt MQ, etc. Nesta abordagem cada serviço finaliza o seu ciclo publicando a resposta em uma das filas, até que o próximos serviço leia essa mensagem e início um outro processo, de forma assíncrona, sem que um componente dependa do outro, apenas da mensagem na fila.

Uma das vantagens deste tipo de implementação é evitar que falhas em alguns serviços e sistemas não parem o processo como um todo até que os problemas estejam resolvidos em um dos componentes.

Integração é um conceito que está num nível de abstração maior, pois abrange soluções acopladas ou desacopladas.

A agregação refere-se à composição de objetos ou componentes menores em um objeto maior e mais complexo em engenharia de software.

A segregação refere-se à divisão de um sistema em partes menores e mais especializadas, cada uma das quais possui um conjunto específico de responsabilidades ou funcionalidades em engenharia de software.

### Amazon Simple Email Service (SES) 

é um serviço em nuvem de e-mail eficaz, flexível e dimensionável. Com ele, os desenvolvedores podem enviar e-mails de qualquer aplicação

é um serviço da AWS que oferece uma maneira escalável e econômica de enviar e-mails. Ele permite o envio de e-mails transacionais, de marketing e outros tipos de mensagens para clientes. O SES oferece alta disponibilidade, escalabilidade automática e integração com outros serviços AWS. É possível utilizar o SES para disparar e-mails a partir de aplicativos ou sistemas, bem como criar campanhas de e-mail marketing personalizadas. Além disso, o SES oferece recursos para monitoramento de entregas e gerenciamento de reputação de IP, garantindo a capacidade de atingir a caixa de entrada dos destinatários.

### AWS CLI

A Interface da Linha de Comando (CLI) da AWS é uma ferramenta unificada para o gerenciamento de seus serviços da AWS. Com apenas uma ferramenta para fazer download e configurar, você poderá controlar vários serviços da AWS pela linha de comando e automatizá-los usando scripts. É o caminho mais adequado para implementar automações na AWS.

### AWS Service Catalog 

é um serviço que permite às organizações criar e gerenciar um catálogo de serviços de TI aprovados para serem usados por equipes internas. Ele oferece uma maneira controlada de disponibilizar serviços e recursos da AWS para os usuários, permitindo padronização e governança. Com o Service Catalog, as equipes podem acessar e implantar recursos pré-aprovados sem a necessidade de entender a complexidade subjacente. Isso promove a automação, a conformidade e a consistência, reduzindo erros e agilizando as implantações, enquanto mantém o controle sobre o que é disponibilizado para as equipes.

### AWS Console Manager

 é a interface web utilizada para gerenciar todos os serviços disponíveis.
 
 é o serviço que você usa para acessar e gerenciar a Nuvem AWS, em uma única interface webAWS

### AWS Control Tower 

fornece recursos de gerenciamento centralizado e governança para contas na AWS. Ele ajuda as organizações a estabelecerem uma infraestrutura de nuvem segura e bem governada. Este serviço foi projetado para fornecer recursos de gerenciamento centralizado e governança em uma conta mestra, ajudando as organizações a estabelecerem e manterem uma infraestrutura de nuvem segura e bem governada. Suas principais funções incluem a criação automatizada de várias contas na AWS, a aplicação de políticas de segurança e conformidade predefinidas, o monitoramento contínuo da conformidade, a implementação de melhores práticas e o suporte para cenários de várias contas. O AWS Control Tower ajuda as organizações a garantirem a segurança, o controle e a eficiência em seus ambientes de nuvem, facilitando a conformidade com regulamentações e a gestão de contas e recursos na AWS. 

### Amazon Managed Streaming for Apache Kafka (Amazon MSK) 

é um serviço totalmente gerenciado pela AWS que facilita a implantação e a operação de clusters Apache Kafka altamente escaláveis e seguros. Ele é projetado para processamento de streaming de dados em tempo real, permitindo que as empresas ingiram, armazenem e analisem grandes volumes de dados de maneira eficiente. O Amazon MSK oferece recursos de alta disponibilidade, escalabilidade automática e integração com outras soluções da AWS, tornando-o ideal para casos de uso como transmissões ao vivo, análises de dados em tempo real, ingestão de logs e processamento de eventos em tempo real.

### Amazon MSK Serverless
Easily stream data with Amazon MSK without managing cluster capacity

Amazon MSK Serverless is a cluster type for Amazon MSK that makes it easy for you to run Apache Kafka without having to manage and scale cluster capacity. MSK Serverless automatically provisions and scales compute and storage resources, so you can use Apache Kafka on demand and pay for the data you stream and retain.

Beneficios

- Stream data more easily
MSK Serverless automatically manages cluster capacity and Apache Kafka partitions for running Apache Kafka applications. You can create an MSK Serverless cluster and stream data in just a few clicks.

- Scale instantly
MSK Serverless scales capacity up and down instantly based on application requirements, so you don't need to monitor cluster capacity or reassign Apache Kafka partitions.

- Cost-effective
MSK Serverless offers throughput-based pricing so you pay for the data volume you stream and retain, and don’t have to worry about idle brokers and storage.

### Amazon Managed Streaming for Apache Kafka
Transmita dados com segurança usando o serviço totalmente gerenciado e altamente disponível do Apache Kafka

Elimine a sobrecarga operacional, incluindo o provisionamento, a configuração e a manutenção de clusters altamente disponíveis do Apache Kafka e do Kafka Connect.

Use aplicações e ferramentas prontas para uso (não são necessárias mudanças de código) criadas para o Apache Kafka e escale automaticamente a capacidade do cluster.

Implante facilmente aplicações seguras, compatíveis e prontas para produção usando integrações nativas da AWS.

Mantenha o custo baixo com o Amazon MSK. Com preço conforme o uso, ele é oferecido a partir de 1/13 do custo de outros provedores que usam atributos como armazenamento hierárquico e instâncias Graviton.

O Amazon Managed Streaming for Apache Kafka (Amazon MSK) facilita a ingestão e o processamento de dados de streaming em tempo real com o Apache Kafka totalmente gerenciado.

Casos de uso
- Ingira e processe transmissões de logs e eventos
Capture eventos com o MSK e expresse a lógica de processamento de transmissões nos cadernos do Apache Zeppelin para obter insights de fluxos de dados em milissegundos.

- Execute barramentos centralizados de estados ou dados
Use a estrutura de logs do Apache Kafka e o Amazon MSK para formar barramentos de dados em tempo real, centralizados e de acesso privado.

- Aprimore seus sistemas orientados por eventos
Ingira e responda às transformações digitais que ocorrem em todas as suas aplicações e infraestrutura de negócios em tempo real.

### O API Gateway 

POSSUI suporte a conteinirização e a funções sem servidor.

O Amazon API Gateway é um serviço gerenciado que permite que desenvolvedores criem, publiquem, mantenham, monitorem e protejam APIs em qualquer escala com facilidade. APIs agem como a “porta de entrada” para aplicativos acessarem dados, lógica de negócios ou funcionalidade de seus serviços de back-end. Usando o API Gateway, você pode criar APIs do RESTful e APIs do WebSocket que habilitam aplicativos de comunicação bidirecionais em tempo real. O API Gateway dá suporte a cargas de trabalho conteinerizadas e sem servidor, além de aplicativos da web.

### O AWS WAF (Web Application Firewall) 

é um serviço de segurança da Amazon Web Services que protege aplicativos web contra ameaças e ataques comuns, como SQL injection e cross-site scripting (XSS). Ele permite a definição de regras personalizadas para bloquear tráfego malicioso e fornece insights detalhados sobre o tráfego da web. O AWS WAF ajuda a garantir a segurança e a disponibilidade dos aplicativos web hospedados na AWS.

https://aws.amazon.com/pt/waf/

### O AWS Firewall Manager 

é um serviço da Amazon Web Services projetado para simplificar o gerenciamento de políticas de segurança e garantir uma postura de segurança consistente em várias contas e recursos da AWS. Ele oferece a capacidade de configurar e aplicar regras de firewall centralizadas em ambientes complexos, facilitando o cumprimento de políticas de segurança em toda a organização. O Firewall Manager ajuda a proteger a infraestrutura e os aplicativos da AWS contra ameaças e ataques cibernéticos.

A diferença principal é que o WAF é projetado especificamente para proteger aplicativos web contra ataques, enquanto o Firewall Manager se concentra em gerenciar regras de firewall em várias contas.


### AWS Global Accelerator 

é um serviço de redes que melhora a performance do tráfego de seus usuários em até 60%. Quando a Internet está congestionada, otimiza o caminho para sua aplicação manter a perda de pacotes, o jitter e a latência consistentemente baixos. Fornece IPs estáticos como  pontos únicos de entrada para a otimização da performance.

### AWS Snowball 

é um dispositivo físico para migrar grandes quantidade de dados entre data centers.

### AWS Snow

dispositivos portáteis altamente seguros para coletar e processar dados na borda e migrar dados para dentro e fora da AWS

### Amazon Connect 

é uma central de contatos na nuvem fácil de usar para todos os tipos de canais, que ajuda você a fornecer um atendimento superior ao cliente a um custo bem menor. 

### Amazon Direct Connect 

é uma solução de serviço de nuvem que facilita o estabelecimento de uma conexão de rede dedicada entre suas instalações e a AWS.

### AWS License Manager 

facilita o gerenciamento de suas licenças de software de fornecedores como Microsoft, SAP, Oracle e IBM em ambientes AWS e on-premises. O AWS License Manager permite que os administradores criem regras de licenciamento personalizadas para refletir os períodos de vigência de seus contratos de licenciamento. Os administradores podem usar essas regras para ajudar a evitar violações de licenciamento, como o uso de mais licenças do que o estipulado em contrato.

_________________________________________________________________________________________________________


## Blockchain

### Amazon Managed Blockchain / Rede de blockchain escalável

Desenvolva em blockchain com APIs confiáveis e sem infraestrutura especializada

Potencialize seus aplicativos com dados de blockchain acionáveis e em tempo real.

Concentre-se na inovação e na velocidade de lançamento no mercado com uma infraestrutura de blockchain totalmente gerenciada.

Crie aplicativos usando APIs de blockchain confiáveis, fornecendo escalabilidade instantânea com preços previsíveis.

Como funciona?
O Amazon Managed Blockchain (AMB) é um serviço totalmente gerenciado criado para ajudar a criar aplicações Web3 resilientes em blockchains públicas e privadas. Use o AMB Access para acesso instantâneo e sem servidor a várias blockchains. Crie aplicações prontos para a Web3 sem ter de se preocupar em implantar uma infraestrutura blockchain especializada e mantê-las conectadas à rede blockchain. Com o AMB Query, você pode usar APIs amigáveis ao desenvolvedor para acessar dados históricos e em tempo real de várias blockchains. Os dados padronizados de blockchain podem ser integrados aos serviços da AWS, sem a necessidade de infraestrutura especializada de blockchain ou extração, transformação e carregamento (ETL). Todos os atributos do AMB são escaláveis com segurança para o nível institucional e para a criação de aplicações convencionais para consumidores.

Atualmente, o Amazon Managed Blockchain é compatível com blockchains Ethereum, Polygon, Bitcoin e Hyperledger Fabric. Saiba mais sobre cada um em AMB Access e AMB Query.

Casos de uso

Crie experiências baseadas em tokens
Recupere os saldos históricos de tokens dos usuários com APIs padronizadas para verificar os tokens não fungíveis (NFTs) de tíquetes de eventos. 

Crie uma carteira de ativos digitais
Implemente carteiras de ativos digitais de várias cadeias — com APIs amigáveis ao desenvolvedor para preencher o histórico de transações — e nós de blockchain públicos totalmente gerenciados para transmitir transações.

Amazon Managed Blockchain Access
Desenvolva aplicativos Web3 com acesso e disponibilidade de blockchain de nível institucional.
Conecte-se rapidamente a blockchains públicos com APIs sem servidor que se adaptam às suas necessidades.
Trabalhe com blockchains populares e suas testnets em um só lugar com preços previsíveis.

Infraestrutura blockchain confiável para blockchains públicos e privados

O Amazon Managed Blockchain (AMB) Access fornece nós de blockchain públicos para Ethereum, Polygon (Preview) e Bitcoin, bem como a capacidade de criar redes privadas de blockchain com a estrutura Hyperledger Fabric. 
Escolha entre vários métodos para interagir com blockchains públicos, incluindo APIs multilocatários sem servidor até nós de blockchain públicos totalmente gerenciados (dedicados). 
Para casos de uso em que os controles de acesso são importantes, você pode escolher entre redes blockchain privadas totalmente gerenciadas. 
APIs padronizadas permitem escalabilidade instantânea em infraestrutura resiliente totalmente gerenciada, para que você possa criar vários aplicativos blockchain.

Public blockchain
Bitcoin (BTC)
Bitcoin é uma rede blockchain descentralizada que permite transações peer-to-peer seguras de valor denominadas na criptomoeda nativa da rede, Bitcoin. 
A rede Bitcoin é usada por indivíduos, instituições financeiras, empresas fintech, governos e muito mais como meio de troca, uma mercadoria 
para investimento ou um livro-razão imutável e verificável publicamente para dados inscritos. 
Com o AMB Access, você pode acessar um pool de nós mainnet e testnet do Bitcoin por meio de endpoints regionais, permitindo gravar transações, 
ler dados do razão e invocar métodos JSON-RPC disponíveis no cliente do nó Bitcoin Core. 
Com endpoints Bitcoin sem servidor, você pode se concentrar na construção de seus aplicativos em vez de investir em trabalho indiferenciado, 
como provisionamento, manutenção e balanceamento de carga de nós Bitcoin. 
Esteja você construindo uma carteira Bitcoin, uma troca de criptografia ou simplesmente desejando analisar dados de blockchain Bitcoin, 
você pagará apenas pelas solicitações feitas por meio dos terminais Bitcoin no AMB Access.

Ethereum (ETH)
Ethereum é uma rede blockchain descentralizada e programável na qual usuários de todo o mundo podem realizar transações, colaborar e criar aplicativos. 
A máquina virtual Ethereum (EVM) ajuda os desenvolvedores a criar aplicativos descentralizados (dApps) poderosos e combináveis na forma de contratos inteligentes. 
Crie dApps Ethereum na rede principal e selecione redes de teste com nós completos Ethereum usando o cliente de execução go-ethereum (Geth) e o cliente de consenso Lighthouse. 
Você pode usar seus nós Ethereum dedicados (de locatário único) para invocar APIs JSON-RPC para as camadas de Execução e Consenso para construir 
e testar contratos inteligentes, realizar transações de token fungíveis ou não fungíveis ou consultar dados do Ethereum blockchain.

Polygon (POL)
Polygon é uma solução de escalonamento Layer-2 compatível com Ethereum Virtual Machine (EVM). 
Conhecido por seu alto rendimento e taxas baixas, o Polygon é um blockchain preferido para vários construtores Web2 e Web3 que criam aplicativos descentralizados (DApps). 
Por meio do AMB Access Polygon (visualização), você pode obter acesso sem servidor à rede principal Polygon PoS e à rede de teste Mumbai, 
invocar APIs JSON-RPC para construir e testar contratos inteligentes, realizar transações de token fungíveis ou não fungíveis ou recuperar dados do blockchain Polygon. 
AMB Access Polygon (Preview) permite acessar dados atuais e arquivados (históricos). 
O Access Polygon (Preview) na visualização é gratuito para os clientes.

Private blockchain

Hyperledger Fabric
Você pode implantar um blockchain privado e autorizado com a estrutura Hyperledger Fabric em minutos, sem tarefas de configuração complexas. 
Depois que sua rede for criada, você poderá iniciar um ou mais nós pares de blockchain para alta disponibilidade usando o AWS Management Console. 
Quer o seu caso de uso exija um grande consórcio de membros para ingressar na rede ou você simplesmente deseje criar uma rede de 
desenvolvimento dentro da sua organização, a AMB simplifica o processo. 
Você pode convidar outras organizações para ingressar na sua rede blockchain por meio de suas contas da AWS ou pode criar membros (organizações) 
adicionais em sua conta da AWS para construir uma rede simulada para teste.

### Amazon Quantum Ledger Database
Mantenha um log imutável e criptograficamente verificável das alterações de dados

Rastreie e mantenha um histórico sequencial de cada mudança de dados de aplicação utilizando um diário imutável e transparente.
Confie na integridade de seus dados. A verificação criptográfica integrada habilita a validação de mudança de dados por terceiros.
Construção correta, sistemas orientados por evento com transações QLDB ACID e compatibilidade com a transmissão em tempo real para a Amazon Kinesis.
Inicie de forma pequena e pague apenas pelo o que é utilizado com uma arquitetura sem servidor que fornece armazenamento automático e escalabilidade de recursos.

Como funciona
O Amazon Quantum Ledger Database (Amazon QLDB) é um banco de dados ledger totalmente gerenciado que fornece um log de transações transparente, imutável e criptograficamente verificável.

Casos de uso

Armazenamento de transações financeiras
Crie um registro completo e preciso de todas as transações financeiras, como as transações de crédito e débito.

Reconcilie os sistemas de cadeia de suprimentos
Registre o histórico de cada transação e forneça os detalhes de cada lote fabricado, enviado, armazenado e vendido das instalações até a loja.

Mantenha o histórico de declarações
Rastreie uma declaração durante a vida útil e verifique criptograficamente a integridade dos dados para tornar a aplicação resiliente contra erros de entrada e manipulação de dados.

Centralize os registros digitais
Implementar um sistema de registro de aplicação para criar um registro completo e centralizado sobre os detalhes do funcionário, como folha de pagamento, bônus e benefícios.

Imutável e transparente

Diário com entradas incrementais
O Amazon QLDB conta com um diário incorporado, que armazena uma entrada precisa e sequenciada de todas as alterações de dados. Esse diário tem entradas incrementais, ou seja, os dados só podem ser adicionados a ele e não podem ser excluídos ou substituídos. Isso garante que o histórico de alterações armazenado não seja excluído ou modificado. Mesmo que você exclua os dados do seu ledger, o histórico de alterações desses dados ainda podem ser acessados com a leitura do diário imutável.

Acesso fácil ao histórico de alterações
Com o Amazon QLDB, você pode acessar todo o histórico de alterações dos dados da sua aplicação. Você pode consultar um resumo das alterações históricas (por exemplo, uma lista de todos os proprietários anteriores de um veículo) e também especificar os detalhes relacionados ao histórico de transações (por exemplo, o momento da venda de um veículo e o nome do novo proprietário).

Criptograficamente verificável

Sumário do histórico de alterações
O Amazon QLDB usa criptografia para criar um resumo conciso do histórico de alterações. Esse resumo seguro, conhecido também como sumário, é gerado usando uma função hash criptográfica (SHA-256). O sumário atua como um comprovante do histórico de alterações dos dados, permitindo olhar para o passado e verificar a integridade das alterações nos dados. Use esse sumário com a API do QLDB para provar a integridade de qualquer transação (por exemplo, se uma transação ocorreu ou não). Apesar de o QLDB também permitir que você consulte e acesse o histórico dos seus dados, a verificabilidade é útil para cenários corporativos, nos quais você precisa de uma prova relacionada a uma transação específica. Por exemplo, uma empresa de comércio eletrônico pode precisar mostrar comprovação de um lance vencedor.

Tecnologia sem servidor

Fácil de escalar
O Amazon QLDB oferece escalabilidade automática e sem interrupções para atender às demandas de aplicações, sem a necessidade de provisionar capacidade ou configurar limites de gravação e leitura. Além disso, como o QLDB é um banco de dados, ele oferece melhor performance e escala do que os frameworks de blockchain. QLDB pode facilmente aumentar a escala verticalmente e executar de duas a três vezes mais transações do que os frameworks de blockchain comuns. Os frameworks de blockchain são descentralizados e exigem nós emparelhados para validar uma transação antes que ela possa ser armazenada no ledger, o que afeta a performance. Por outro lado, a execução de uma transação no QLDB é tão simples quanto em qualquer banco de dados da AWS.

Configuração fácil
Começar a usar o Amazon QLDB é fácil, pois não há servidores para gerenciar ou capacidade para provisionar. Crie um novo ledger em apenas alguns minutos, usando o Console de Gerenciamento da AWS, a Interface da linha de comando da AWS (CLI), um modelo do AWS CloudFormation ou fazendo chamadas para a API do QLDB.

Monitoramento e métricas
O Amazon QLDB fornece as métricas do Amazon CloudWatch para o seu ledger. Com o QLDB, você pode exibir as principais métricas operacionais para sua E/S de leitura e gravação.

Fácil de usar

Suporte ao PartiQL
O Amazon QLDB é compatível com o PartiQL, que é uma nova linguagem de consulta padrão aberta. O PartiQL oferece suporte ao acesso compatível com SQL ao modelo de dados orientado pelo documento do QLDB, que inclui dados semi-estruturados e aninhados, enquanto se mantêm independente de todas as fontes de dados. Com o PartiQL, você pode consultar, gerenciar e atualizar facilmente seus dados, usando operadores SQL conhecidos.

Modelo de dados orientado a documentos
Os modelos de dados definem como os dados são processados e armazenados em um banco de dados. O Amazon QLDB armazena os dados usando um modelo de dados orientado por documentos, o que fornece flexibilidade para armazenar dados estruturados e semi-estruturados. O modelo de dados QLDB também oferece suporte a estruturas de dados aninhados, que podem simplificar suas aplicações.

Consistência nas transações e semântica ACID
Ao executar uma operação de banco de dados, o Amazon QLDB oferece as propriedades de atomicidade, consistência, isolamento e durabilidade (ACID). Além disso, as transações QLDB têm total serialização, o mais alto nível de isolamento. As propriedades ACID das transações facilitam a gravação de aplicações corretas. Por exemplo, em uma aplicação bancária, quando USD 100 são transferidos de uma conta A para uma conta B, a operação será executada de forma completa e consistente, em que o dinheiro é debitado de uma conta e creditado na outra, ou ela não será executada de forma alguma. A transação jamais será executada parcialmente ou de forma inconsistente, na qual o dinheiro é creditado em uma conta B, mas não debitado de uma conta A, ou vice-versa.

Recurso de streaming
O recurso de streaming do Amazon QLDB oferece um fluxo em tempo quase real de todas as alterações dos dados armazenados no QLDB, por meio do Amazon Kinesis Data Streams. Os dados do fluxo do QLDB sempre retêm as principais características do QLDB de armazenamento de dados “completo e verificável”. Isso permite que você reaja rapidamente a novos eventos (por exemplo, mudança no saldo da conta de uma aplicação bancária) e se integre facilmente aos serviços downstream, como AWS Lambda, Amazon Redshift e o Amazon OpenSearch Service.

## Aplicações empresariais

### Amazon One Enterprise (Preview)
Secure, palm-based identity service for enterprise access control

What is Amazon One Enterprise?
Amazon One Enterprise is a fully managed service that provides highly accurate and secure enterprise access control through an easy-to-use biometric identification device. The service helps organizations provide a fast, convenient, and contactless experience for employees and other authorized users to gain access to buildings and secure areas, physical equipment, and software resources.

Benefits
With Amazon One Enterprise, you can improve organizational security, optimize operations, and deliver a more convenient, contactless experience for employees and other authorized users across the workplace.

Enhance security
Authenticate employees with their unique palm signature, ensuring their data is encrypted with all the security and isolation features of AWS. Amazon One Enterprise palm-recognition technology uses advanced artificial intelligence and machine learning (AI/ML) to create a palm signature that is associated with identification credentials like a badge, employee ID, or PIN. The palm signature is a unique numerical vector created from the user's palm and vein image that cannot be replicated or used for impersonation.
Reduce operational overhead
Spend less time monitoring access, remove manual security checks, and streamline operations with cloud-based management. To implement Amazon One Enterprise, IT and security administrators can easily install Amazon One devices onsite and activate them in the AWS Management Console. Administrators can also manage all aspects of user authentications in the console, including monitoring the status of installed devices, managing software updates, and getting analytics on user enrollment and usage, while reducing the amount of time and overhead involved in the manual verification of credentials.
Simplify employee access
Provide a fast, convenient, contactless way for users to gain authorized access across workspaces without physical cards, badges, PINs, and passcodes. Amazon One Enterprise replaces the need for multiple authentication methods, and employees can use their palm to access physical spaces and digital assets. To begin, a user can enroll by hovering their palm over an Amazon One enrollment device and associating their palm with their organization’s preferred ID—such as badges, PINs, and passwords.

How Amazon One Enterprise works

Enrollment
Employees and authorized users can enroll in Amazon One Enterprise by hovering their palm over an Amazon One enrollment device and associating their palm with their organization’s preferred ID—such as badges, employee IDs, and PINs. The enrollment process takes less than a minute.

Authentication
After enrollment, users access physical locations simply by hovering their palm over an Amazon One device attached to common physical access control systems for uses such as unlocking doors, entry gates, and other barriers. When connected to computers or other enterprise systems, Amazon One Enterprise authenticates users for access to web applications and software.

Installation and management
IT and security administrators can easily install Amazon One devices onsite and activate them in the AWS Management Console. Administrators can also manage all aspects of installed devices and enrolled users in the console.

Use cases
Amazon One Enterprise lets authorized users gain access across the workplace using only their palm. From physical to digital spaces, Amazon One Enterprise delivers secure, efficient services to address your enterprise needs.


Access to buildings and secure areas
Allow secure entry through doors, checkpoints, or turnstile gates.

Access to physical equipment
Provide authorized access to enterprise assets such as lockers, printers, and restricted equipment.

Access to software resources
Grant access to enterprise software applications and digital assets or replace multi-factor authentication.

### Amazon Q na cadeia de suprimentos AWS
O Amazon Q, um novo tipo de assistente generativo baseado em inteligência artificial (IA) que foi projetado especificamente para o trabalho e pode ser adaptado aos negócios de um cliente, estará disponível em breve na cadeia de suprimentos AWS. Seus gerentes de estoque, planejadores de fornecimento e demanda e outros poderão receber respostas inteligentes sobre o que está acontecendo na cadeia de suprimentos, os motivos e quais ações tomar. Além disso, você poderá explorar cenários hipotéticos para entender as vantagens e desvantagens entre as diferentes opções da cadeia de suprimentos.

### AWS Wickr
Proteja as comunicações com criptografia de ponta a ponta

Como funciona
O AWS Wickr e o AWS WickrGov criptografam mensagens, chamadas e arquivos usando um protocolo de criptografia de ponta a ponta de 256 bits. Ninguém, exceto os destinatários pretendidos e a organização do cliente, pode descriptografar essas comunicações, reduzindo o risco de ataques de adversários intermediários.

Casos de uso
Comunicações confidenciais seguras
Combata as ameaças e facilite as comunicações fora de banda para recuperação de desastres e resposta a incidentes.

Mantenha a privacidade e construa confiança
Proteja-se contra o acesso de terceiros aos dados pessoais, incluindo informações de identificação pessoal e informações de saúde protegidas.

Facilite a colaboração interna e externa
Comunique-se de forma segura com partes interessadas internas e parceiros externos via federação.

Fortaleça o controle administrativo
Estabeleça e mantenha o controle sobre contas de usuários, configurações de segurança e políticas de retenção de dados.

### Cadeia de Suprimentos AWS [AWS Supply Chain]
Minimize os riscos e os custos com uma aplicação de cadeia de fornecimento com tecnologia de ML

Benefícios
Atenue os riscos de excesso e falta de estoque
Reduza os riscos de excesso ou falta de estoque para melhorar as experiências dos clientes ao mesmo tempo que reduz os custos excessivos com o estoque.

Ganhe visibilidade rapidamente
Ganhe visibilidade rapidamente em sua cadeia de suprimento sem redefinição da plataforma, taxas de licenciamento antecipadas ou compromissos de longo prazo.

Insights acionáveis baseados em ML.
Tome decisões mais informadas sobre a cadeia de suprimento usando insights úteis com a tecnologia do machine learning (ML).

Simplifique a colaboração em planos de fornecimento e coleta de dados de sustentabilidade
Colabore com parceiros de forma mais segura e fácil em planos de suprimentos e compromissos de pedidos. Identifique e mitigue a escassez de materiais ou componentes e colete dados de sustentabilidade com eficiência.

Como funciona
A Cadeia de Suprimentos AWS é uma aplicação baseada na nuvem que unifica dados, fornece insights acionáveis baseados em ML e oferece colaboração contextual integrada. A Cadeia de Suprimentos AWS pode se conectar ao seu sistema planejamento de recursos empresariais (ERP) existente e aos sistemas de gerenciamento da cadeia de suprimentos, sem exigir redefinições de plataformas, taxas iniciais de licenciamento ou compromissos de longo prazo.

Casos de uso

Unifique dados da cadeia de suprimentos
Reúna dados de inventário e sustentabilidade da sua cadeia de suprimentos e use o ML para transformar dados diferentes em um data lake unificado. 


Revele riscos, obtenha insights, faça planos
Obtenha insights baseados em ML sobre possíveis riscos de inventário em toda a sua cadeia de suprimentos. Faça planos de oferta e demanda mais precisos.

Execute rapidamente a ação correta
Analise as ações recomendadas para mitigar riscos e colabore com seus parceiros para chegar a um acordo e implementar decisões mais rapidamente.

Use a IA generativa para responder perguntas (em breve)
Receba respostas inteligentes às perguntas da cadeia de suprimentos e visualize os resultados de cenários complexos e as compensações entre diferentes decisões.

### Amazon Dash Cart
Enhance the shopping experience with an innovative smart cart.

Provide an efficient, easy shopping experience with features like store maps, live receipts, and skipping checkout lines.

Optimize front-end labor by freeing store associates from checkout-related tasks.

Attract new customers and delight existing ones by letting them save time and money

Use cases
Drive loyalty program engagement
Engage shoppers while they shop by prompting them to enroll in your loyalty program and showing them potential savings.

Provide a smooth shopping experience
Empower shoppers with store maps, bagging right in the basket, a live receipt, and skipping checkout lines.

Increase basket size with personalized shopping
Recommend to shoppers products nearby in the store, and offer them relevant deals and discounts.

Why the Dash Cart?
The Dash Cart helps make every shopping trip more efficient, with an easier way to find items, cross them off shopping lists, know what’s on sale, and skip checkout lines. Shoppers have more time and fewer store associates are needed at checkout.

### Previsão, Planejamento de Capacidade e Agendamento do Amazon Connect
Responda com mais rapidez a alterações de capacidade e força de trabalho usando recursos de central de atendimento com tecnologia de ML

Previsão, Planejamento de Capacidade e Agendamento, um atributo do Amazon Connect, ajuda você a prever, alocar e verificar se o número certo de atendentes está agendado no momento certo para atender às suas metas operacionais com o mínimo de excesso de pessoal. Os recursos baseados em machine learning (ML) incluem previsão, planejamento de capacidade, agendamento e adesão à agenda. Esses recursos permitem a você antecipar o volume de contatos e as taxas de chegada, converter previsões em necessidades projetadas de equipe e atribuir turnos diários ao número certo de atendentes. Com previsão, planejamento de capacidade e agendamento, você pode ajudar a otimizar as operações internas, atingir as metas de serviço e melhorar a satisfação do atendente e do cliente.

Comece a usar em questão de segundos
Os recursos de previsão, planejamento de capacidade e agendamento são criados diretamente no Amazon Connect, eliminando o custo e o tempo necessários para criar sua própria aplicação ou se integrar a soluções tradicionais de terceiros. Comece a melhorar seu planejamento de demanda com a simples seleção de uma caixa.

Previsão precisa baseada em ML
Preveja sua workload de atendimento ao cliente, incluindo volume de contato e tempo médio de atendimento, com maior precisão. Alimentada por ML, a previsão fornece previsões precisas e insights profundos para ajudar a melhorar o planejamento e a programação da capacidade futura.

Planejamento de capacidade eficiente baseado em ML
Use o planejamento de capacidade para estimar quantos atendentes Full-Time Equivalent (FTE – Equivalentes a tempo integral) precisam ser contratados para atender às suas metas de nível de serviço com base em previsões de longo prazo. Realize análises “e se” para melhorar as metas de nível de serviço e, em seguida, compartilhe com RH, finanças e treinamento para facilitar o planejamento estratégico de recursos de longo prazo, reduzindo automaticamente a sobrecarga operacional.

Melhorar continuamente o agendamento de atendentes
Garanta que você tenha o atendente certo, no momento certo, para atender aos contatos dos clientes. O agendamento gera programações de atendentes individuais com base em previsões de curto prazo, padrões de mudança e regras e políticas de agendamento. Os agendamentos são visíveis para os atendentes no espaço de trabalho do atendente do Amazon Connect e acessíveis aos supervisores para visualizar e fazer ajustes de agendamento em tempo real.

Automatize o gerenciamento intradiário de solicitações de atendentes
Dê flexibilidade aos funcionários para decidirem quando eles querem fazer hora extra ou tirar folga dentro de parâmetros pré-determinados, sem necessidade de aprovação manual por parte do gerente. Usando machine learning, o Amazon Connect faz ajustes na escala em tempo real, como movimentação ou criação de pausas para descanso adicionais, liberando os gerentes para se concentrarem nas métricas de avaliação de desempenho e treinamento de atendentes.

Uma aplicação fácil de usar para todos
Os gerentes da central de contatos podem prever, planejar e agendar diretamente na interface de usuário intuitiva do Amazon Connect. Os atendentes podem visualizar seus turnos, lidar com contatos e tirar folga na mesma aplicação do atendente, simplificando a integração ao melhorar a usabilidade e a produtividade.

### Amazon Chime SDK
Incorpore recursos inteligentes de comunicação em tempo real às suas aplicações

Aumente a fidelidade e entenda o sentimento das suas sessões de comunicação usando o machine learning da AWS.
Inove com mais rapidez usando elementos básicos de comunicação, liberando recursos de criadores para oferecer valor exclusivo aos clientes.
Proteja suas comunicações com os clientes e aumente ou diminua facilmente a escala na vertical para atender à demanda.

Como funciona
Com o SDK do Amazon Chime, os desenvolvedores podem adicionar facilmente voz, vídeo e mensagens em tempo real às aplicações, com a tecnologia de machine learning.

   Analise de chamadas
   A análise de chamadas facilita a geração de gravações e insights baseados em machine learning a partir de workloads de comunicação em tempo real.

   Áudio da PSTN [rede publica de telefonia comutada]
   O áudio PSTN permite que os desenvolvedores criem aplicações de telefonia personalizadas como prompts, roteamento de chamadas, gravações e outras.
   
   SIP Trunking
   O SIP Trunking permite que os clientes conectem sistemas de telefonia on-premises com a rede de telefonia pública e/ou com os serviços de IA/ML da Amazon, como o Transcribe e Comprehend.
   
   Mensagens 
   Os desenvolvedores usam mensagens para criar um chat personalizado seguro com histórico de milhões de usuários em suas aplicações, criando conversas em um omnicanal inteligente, quando combinado aos serviços de IA/ML da Amazon e a serviços como o Amazon Pinpoint.

   WebRTC com transcrição em tempo real
   As sessões de mídia do WebRTC reúnem as pessoas por meio de áudio, vídeo e compartilhamentos de tela e de conteúdo na Web e em aplicações para dispositivos móveis. Essas integrações incorporadas facilitam a transcrição ou gravação automática das sessões.

   WebRTC com áudio PSTN
   As sessões de mídia do WebRTC reúnem as pessoas por meio de áudio, vídeo e compartilhamentos de tela e de conteúdo na Web e em aplicações para dispositivos móveis. A integração com o áudio PSTN permite que os usuários participem por meio da rede pública de telefonia.

Casos de uso

Capacitar a telemedicina
Incorpore comunicação em tempo real em suas aplicações médicas e de saúde para conectar profissionais médicos e pacientes por meio de bate-papo e vídeo em consultas remotas durante o atendimento ambulatorial ou nas instalações.

Melhorar a experiência de aprendizagem remota
Forneça áudio, vídeo e compartilhamento de tela de alta qualidade em suas aplicações de e-learning, permitindo que os educadores expliquem conceitos complexos e alcançando mais alunos remotos sem comprometer a qualidade da educação.

Criar assistentes de telefonia virtual
Permita que seus clientes sigam as instruções e se conectem rapidamente às pessoas apropriadas para agendar compromissos ou solicitar retornos de chamada usando assistentes virtuais fáceis de configurar.

Aproveitar o roteamento para vários locais
Use o entroncamento SIP com o objetivo de rotear chamadas telefônicas para vários locais de escritório e central de atendimento com base na intenção do chamador, no número do telefone e outro contexto de chamada.

## Computação de usuário final

### Amazon AppStream 2.0

Transmita por streaming aplicações de desktop para um navegador com segurança

### Família Amazon Workspaces

Serviços de área de trabalho virtual para cada caso de uso

### Amazon Workspaces Thin Client

reduz custos, simplifica a logística, acelera a implantação e funciona com os serviços de área de trabalho virtual da AWS

## Tecnologias quânticas

### Amazon Braket

Acelere a pesquisa de computação quântica

## Robótica

### AWS RoboMaker

Desenvolva, teste, implante aplicações de robótica

## Satélite

### AWS Ground Station

estação terrestre totalmente gerenciada como serviço


## Gerenciamento Financeiro na Nuvem

### AWS Budgets

É o serviço utilizado para definir orçamentos desejáveis para a uso e incluir alertas para notificação de alertas sobre uso acima do esperado.

Melhore o planejamento e o controle de custos com orçamentos e previsões flexíveis

Rastreie custos, uso e abrangência com orçamentos personalizados.

Fique por dentro dos gastos previstos e uso de recursos.

Crie ações personalizadas para evitar excessos, uso ineficiente dos recursos ou falta de abrangência.

Como funciona?
Com o AWS Budgets, defina orçamentos personalizados para rastrear seus custos e o uso e responda rapidamente a alertas recebidos de notificações por email ou SNS se você exceder seu limite.

Casos de uso
Monitore custos e uso
Defina seu período de orçamento preferido como diário, mensal, trimestral ou anual e crie limites de orçamento específicos.

Saiba mais sobre as práticas recomendadas »
Crie relatórios programados
Mantenha-se informado sobre como os custos reais ou previstos e o uso evoluem em relação ao seu limite de orçamento.

Saiba mais sobre a criação de um relatório de orçamento »
Responda aos limites
Configure ações personalizadas para serem executadas automaticamente ou por meio de um processo de aprovação quando uma meta de orçamento for excedida.

### AWS Cost and Usage Reports
Examine mais detalhadamente os custos e os dados de uso da AWS

Entenda os direcionadores de custos no nível do recurso e identifique oportunidades de otimização de custos.
Organize os dados de custo e uso com suas etiquetas de AWS Cost Categories e Cost Allocation (Categorias de Custos e Alocação de Custos da AWS).
Crie e publique relatórios de cobrança para detalhar seus custos de nuvem.

Como funciona
Com o AWS Cost and Usage Reports (CUR), você pode revisar, detalhar e organizar os dados mais abrangentes de custo e uso para sua conta.

Casos de uso
Acompanhe o uso do seu Savings Plan
Amortize as taxas associadas e calcule as alocações de custos internos com base nas necessidades de relatórios da sua organização.

What are AWS Cost and Usage Reports?

The AWS Cost and Usage Reports (AWS CUR) contains the most comprehensive set of cost and usage data available. You can use Cost and Usage Reports to publish your AWS billing reports to an Amazon Simple Storage Service (Amazon S3) bucket that you own. You can receive reports that break down your costs by the hour, day, or month, by product or product resource, or by tags that you define yourself. AWS updates the report in your bucket once a day in comma-separated value (CSV) format. You can view the reports using spreadsheet software such as Microsoft Excel or Apache OpenOffice Calc, or access them from an application using the Amazon S3 API.

AWS Cost and Usage Reports tracks your AWS usage and provides estimated charges associated with your account. Each report contains line items for each unique combination of AWS products, usage type, and operation that you use in your AWS account. You can customize the AWS Cost and Usage Reports to aggregate the information either by the hour, day, or month.

AWS Cost and Usage Reports can do the following:

Deliver report files to your Amazon S3 bucket

Update the report up to three times a day

Create, retrieve, and delete your reports using the AWS CUR API Reference

How Cost and Usage Reports work

After you create a Cost and Usage Report, AWS sends your report to the Amazon S3 bucket that you specify. AWS updates your report at least once a day until your charges are finalized.

Your report files consist of a .csv file or a collection of .csv files and a manifest file. You can choose to configure your report data for integration with Amazon Athena, Amazon Redshift, or Amazon QuickSight.

Report timeline

After you create your report, it can take up to 24 hours for AWS to deliver the first report to your Amazon S3 bucket.

After delivery starts, AWS updates the report files at least once a day. Each report update in a given month is cumulative, so each version of the report includes all of the billing data for the month to date. The report updates that you receive throughout the month are estimates. The charges are subject to change as you continue to use your AWS services.

Note
Different AWS services provide your usage-based billing information at different times, so you might notice updates to a certain hour or day come in at different times.

AWS builds on previous reports until the end of the billing period. AWS finalizes your report’s usage charges after issuing an invoice at the end of the month. After the end of the report billing period, AWS generates a new report for the next month with none of the information from the previous report.

After your report is finalized, AWS might update the report if AWS applies refunds, credits, or AWS Support fees to your usage for the month. Because Developer, Business, and Enterprise Support are calculated based on final usage charges, those are reflected on the sixth or seventh of the month for the prior month’s Cost and Usage Report. AWS applies credits or refunds based on the terms of your agreement or contract with AWS.

Report files

Your report is a .csv file or a collection of .csv files stored in an Amazon S3 bucket. The number of files that your report generates depends on your selection for report versioning and the size of your report.

When you create a report, you can choose to create new report versions or overwrite the existing report version with every update. If you choose to create new report versions, then your report generates more files with every update.

The size of an individual report can grow to more than a gigabyte and might exceed the capacity of desktop spreadsheet applications to display every line. If a report is larger than most applications can handle (around 1 million rows), then AWS splits the report into multiple files that are stored in the same folder in the Amazon S3 bucket.

AWS also generates refunds into separate files. AWS issues refunds after the closing of a monthly bill.

For more information on report files, file-naming conventions, and versioning, see Understanding your report versions.

Report columns

Each report includes several columns with details about your AWS costs and usage. The columns that AWS includes in your report depend on your usage during the month.

Every report includes columns with the identity/, bill/, and lineItem/ prefixes. All other columns are included only if your monthly AWS usage generates data to populate those columns.

For example, your report includes savingsPlan/ columns only if you used Savings Plans during that month.

To learn more about the columns in your report, see the Data dictionary.

Using your report

You can download your report from the Amazon S3 console, query the report using Amazon Athena, or upload the report into Amazon Redshift or Amazon QuickSight.

For more information about creating an Amazon S3 bucket and using Athena to query your data, see Querying Cost and Usage Reports using Amazon Athena.

For more information about uploading to Amazon Redshift, see Loading report data to Amazon Redshift.

For more information about uploading to Amazon QuickSight, see Loading report data to Amazon QuickSight.

Faça a integração com outros serviços analíticos
Consulte suas informações de custo e uso com integração de dados ou realize análises de dados mais profundas usando outros serviços da AWS.

Entenda as anomalias de custo
Analise seus custos com mais detalhes quando sua fatura for maior ou menor do que o esperado.

Relatório de custo e uso agora disponível para contas de membros (vinculadas)
Publicado: Dec 16, 2020

As contas-membro em uma Organização da AWS agora podem configurar Relatórios de custos e uso contendo os dados específicos de custos e uso apenas de suas contas. Isso fornecerá insights no nível da conta-membro para iniciativas de otimização de custos e economizará o tempo dos titulares de contas de gerenciamento, dispensando-os da necessidade de gerar dados detalhados de custos e uso para suas contas-membro.
Os usuários do IAM exigirão as mesmas permissões para configurar um Relatório de custos e uso da AWS em uma conta-membro que são necessárias para contas de gerenciamento (anteriormente chamadas como contas “mestre”, essa é uma alteração de nome no Organizations). Os Relatórios de custos e uso das contas-membro terão as mesmas opções de configuração - granularidade de tempo, saída de relatório e designação do bucket do S3 - que as contas de gerenciamento. A única diferença será que os relatórios de contas de gerenciamento continuarão a incluir todas as contas na sua organização da AWS, enquanto os relatórios de contas-membro terão apenas os dados de custos e uso da conta individual.

Entenda as tendências em sua fatura
Consulte o relatório de custo e uso para analisar as causas-raiz de tendências inesperadas e tomar medidas imediatas.

Cost and Usage Reports contain details about your usage. The following sections list and describe a subset of columns that you see in your report, and the corresponding definitions.

To download the full list of the columns that can appear in AWS Cost and Usage Reports (AWS CUR) and the services that the columns apply to, download Column_Attribute_Service.zip. This comma-separated values (CSV) list includes Identity, Bill, LineItem, Reservation, Pricing, and Product columns.

Every Cost and Usage Report includes Identity, Bill, and LineItem columns. All other columns are included in your report only if your monthly AWS usage generates data to populate those columns.

### Explorador de Custos da AWS
Visualize, entenda e gerencie os custos e o uso da AWS ao longo do tempo

Obtenha informações sobre custos e uso e insights comerciais com visões pré-configuradas.
Mergulhe profundamente nos seus dados de custos e uso com filtragem e agrupamento.
Crie uma previsão de custo e uso para um intervalo de tempo futuro do seu relatório.
Criar, salvar e compartilhar relatórios personalizados para explorar diferentes conjuntos de dados.

Descrição do produto
O Explorador de Custos da AWS tem uma interface fácil de usar que permite visualizar, entender e gerenciar os custos e o uso da AWS ao longo do tempo. Comece a usar rapidamente criando relatórios personalizados que analisam dados de custos e uso. Analise dados de forma resumida (por exemplo, custos e uso totais em todas as contas) ou detalhe os dados de custos e uso para identificar tendências, determinar causadores de custos e detectar anomalias.

Como funciona
Você pode habilitar o Explorador de Custos em sua conta usando este procedimento no console de Faturamento e Gerenciamento de Custos. Não é possível habilitar o Explorador de Custos usando a API. Depois de ativar o Explorador de Custos, a AWS prepara os dados sobre seus custos referentes ao mês atual e aos últimos 12 meses, depois calcula a previsão para os próximos 12 meses. Os dados do mês atual estarão disponíveis para visualização em cerca de 24 horas. O restante de seus dados levará alguns dias a mais. O Explorador de Custos atualiza seus dados de custo pelo menos uma vez a cada 24 horas.

Casos de uso

Crie aplicativos personalizados
Aproveite o acesso direto ao mecanismo interativo de análises assistemáticas que sustenta o Explorador de Custos da AWS. A API do Explorador de Custos permite consultar seus dados de custo e uso de maneira programática.

Use filtragem granular
Visualize, entenda e gerencie seus custos e uso da AWS com granularidade diária ou mensal. Você também pode acessar seus dados com maior granularidade, por hora e por recurso.

Preveja seus custos
Crie uma previsão selecionando um intervalo de tempo futuro para o seu relatório. Você pode usar uma previsão para estimar sua fatura da AWS e definir alarmes e orçamentos baseados em previsões.

Entenda o padrão de custo e uso
Identifique padrões por meio da análise diária de custos e uso do dia a dia, mês a mês ou ano a ano. Utilize gráficos e tabelas para visualizar os custos e o uso da AWS em relação a um cronograma para identificar a variação.


### Instâncias spot do Amazon EC2
Execute cargas de trabalho tolerantes a falhas com desconto de até 90%

Economize até 90% nos preços sob demanda.
Aproveite a enorme escala operacional da AWS e execute workloads em hiperescala com uma economia significativa de custos.
Inicie, escale e gerencie instâncias spot com facilidade por meio de serviços da AWS ou de terceiros integrados.
Desenvolva soluções sustentáveis ao aproveitar a capacidade não utilizada do EC2.

As instâncias spot do Amazon EC2 permitem aproveitar a capacidade não utilizada do EC2 na Nuvem AWS e estão disponíveis com até 90% de desconto em comparação aos preços sob demanda. É possível usar instâncias spot para diversas aplicações sem estado, tolerantes a falhas ou flexíveis, como big data, workloads em contêineres, CI/CD, servidores Web, computação de alta performance (HPC) e
workloads de teste e de desenvolvimento. 

Usar instâncias spot para criar o cronograma da temporada permitiu que a NFL economizasse mais de 20 milhões de dólares desde 2014.
Assista Mike North, vice-presidente de planejamento de transmissão da NFL, explicar como o cronograma da NFL foi criado com a ajuda da AWS.

Práticas recomendadas: combine as instâncias spot com outros modelos de compra, como as instâncias sob demanda e o Savings Plans, para maximizar a economia de custos. Além disso, use as instâncias spot com o Amazon EC2 Auto Scaling para otimizar o custo da workload com o desempenho

#### Best practices for EC2 Spot

Amazon EC2 Spot Instances are spare EC2 compute capacity in the AWS Cloud that are available to you at savings of up to 90% off compared to On-Demand prices. The only difference between On-Demand Instances and Spot Instances is that Spot Instances can be interrupted by Amazon EC2, with two minutes of notification, when Amazon EC2 needs the capacity back.

Spot Instances are recommended for stateless, fault-tolerant, flexible applications. For example, Spot Instances work well for big data, containerized workloads, CI/CD, stateless web servers, high performance computing (HPC), and rendering workloads.

While running, Spot Instances are exactly the same as On-Demand Instances. However, Spot does not guarantee that you can keep your running instances long enough to finish your workloads. Spot also does not guarantee that you can get immediate availability of the instances that you are looking for, or that you can always get the aggregate capacity that you requested. Moreover, Spot Instance interruptions and capacity can change over time because Spot Instance availability varies based on supply and demand, and past performance isn’t a guarantee of future results.

Spot Instances are not suitable for workloads that are inflexible, stateful, fault-intolerant, or tightly coupled between instance nodes. We do not recommend Spot Instances for workloads that are intolerant of occasional periods when the entire target capacity is not completely available. While following Spot best practices to be flexible about instance types and Availability Zones provides the best chance for high availability, there are no guarantees that capacity will be available, because surges in demand for On-Demand Instances can disrupt workloads on Spot Instances.

We strongly discourage using Spot Instances for these workloads or attempting to fail over to On-Demand Instances to handle interruptions or periods of unavailability. Failing over to On-Demand Instances can inadvertently drive interruptions for your other Spot Instances. In addition if Spot Instances for a combination of instance type and Availability Zone get interrupted, it might become difficult for you to get On-Demand Instances with that same combination.

Regardless of whether you're an experienced Spot user or new to Spot Instances, if you are currently experiencing issues with Spot Instance interruptions or availability, we recommend that you follow these best practices to have the best experience using the Spot service.

**Spot best practices**

Prepare individual instances for interruptions

The best way for you to gracefully handle Spot Instance interruptions is to architect your application to be fault-tolerant. To accomplish this, you can take advantage of EC2 instance rebalance recommendations and Spot Instance interruption notices.

An EC2 Instance rebalance recommendation is a signal that notifies you when a Spot Instance is at an elevated risk of interruption. The signal gives you the opportunity to proactively manage the Spot Instance in advance of the two-minute Spot Instance interruption notice. You can decide to rebalance your workload to new or existing Spot Instances that are not at an elevated risk of interruption. We've made it easy for you to use this signal by using the Capacity Rebalancing feature in Auto Scaling groups and EC2 Fleet.

A Spot Instance interruption notice is a warning that is issued two minutes before Amazon EC2 interrupts a Spot Instance. If your workload is "time-flexible," you can configure your Spot Instances to be stopped or hibernated, instead of being terminated, when they are interrupted. Amazon EC2 automatically stops or hibernates your Spot Instances on interruption, and automatically resumes the instances when we have available capacity.

We recommend that you create a rule in Amazon EventBridge that captures the rebalance recommendations and interruption notifications, and then triggers a checkpoint for the progress of your workload or gracefully handles the interruption. For more information, see Monitor rebalance recommendation signals. For a detailed example that walks you through how to create and use event rules, see Taking Advantage of Amazon EC2 Spot Instance Interruption Notices.

For more information, see EC2 instance rebalance recommendations and Spot Instance interruptions.

Be flexible about instance types and Availability Zones

A Spot capacity pool is a set of unused EC2 instances with the same instance type (for example, m5.large) and Availability Zone (for example, us-east-1a). You should be flexible about which instance types you request and in which Availability Zones you can deploy your workload. This gives Spot a better chance to find and allocate your required amount of compute capacity. For example, don't just ask for c5.large if you'd be willing to use larges from the c4, m5, and m4 families.

Depending on your specific needs, you can evaluate which instance types you can be flexible across to fulfill your compute requirements. If a workload can be vertically scaled, you should include larger instance types (more vCPUs and memory) in your requests. If you can only scale horizontally, you should include older generation instance types because they are less in demand from On-Demand customers.

A good rule of thumb is to be flexible across at least 10 instance types for each workload. In addition, make sure that all Availability Zones are configured for use in your VPC and selected for your workload.

Use EC2 Auto Scaling groups or EC2 Fleet to manage your aggregate capacity

Spot enables you to think in terms of aggregate capacity—in units that include vCPUs, memory, storage, or network throughput—rather than thinking in terms of individual instances. Auto Scaling groups and EC2 Fleet enable you to launch and maintain a target capacity, and to automatically request resources to replace any that are disrupted or manually terminated. When you configure an Auto Scaling group or an EC2 Fleet, you need only specify the instance types and target capacity based on your application needs. For more information, see Auto Scaling groups in the Amazon EC2 Auto Scaling User Guide and Create an EC2 Fleet in this user guide.

Use the price and capacity optimized allocation strategy

Allocation strategies in Auto Scaling groups help you to provision your target capacity without the need to manually look for the Spot capacity pools with spare capacity. We recommend using the price-capacity-optimized strategy because this strategy automatically provisions instances from the most-available Spot capacity pools that also have the lowest possible price. You can also take advantage of the price-capacity-optimized allocation strategy in EC2 Fleet. Because your Spot Instance capacity is sourced from pools with optimal capacity, this decreases the possibility that your Spot Instances are reclaimed. For more information about allocation strategies, see Spot Instances in the Amazon EC2 Auto Scaling User Guide and When workloads have a high cost of interruption in this user guide.

Use integrated AWS services to manage your Spot Instances

Other AWS services integrate with Spot to reduce overall compute costs without the need to manage the individual instances or fleets. We recommend that you consider the following solutions for your applicable workloads: Amazon EMR, Amazon Elastic Container Service, AWS Batch, Amazon Elastic Kubernetes Service, Amazon SageMaker, AWS Elastic Beanstalk, and Amazon GameLift. To learn more about Spot best practices with these services, see the Amazon EC2 Spot Instances Workshops Website.

Use the following table to determine which API to use when requesting Spot Instances.

API	                     
CreateAutoScalingGroup       

When to use?	                     
You need multiple instances with either a single configuration or a mixed configuration.  
You want to automate the lifecycle management through a configurable API.

Use case	                      
Create an Auto Scaling group that manages the lifecycle of your instances while maintaining the desired number of instances. Supports horizontal scaling (adding more instances) between specified minimum and maximum limits.

Should I use this API?
Yes

---

API
CreateFleet	

When to use?	                     
You need multiple instances with either a single configuration or a mixed configuration.
You want to self-manage your instance lifecycle.
If you don’t need auto scaling, we recommend that you use an instant type fleet.

Use case	                      
Create a fleet of both On-Demand Instances and Spot Instances in a single request, with multiple launch specifications that vary by instance type, AMI, Availability Zone, or subnet. The Spot Instance allocation strategy defaults to lowest-price per unit, but you can change it to price-capacity-optimized, capacity-optimized, or diversified.

Should I use this API?
Yes – in instant mode if you don’t need auto scaling

--- 

API - RunInstances	

Quando usar?
You're already using the RunInstances API to launch On-Demand Instances, and you simply want to change to launching Spot Instances by changing a single parameter.
You do not need multiple instances with different instance types.

Caso de Uso
Launch a specified number of instances using an AMI and one instance type.

Devo usar essa API?
No – because RunInstances does not allow mixed instance types in a single request

--- 

API
RequestSpotFleet	

Quando usar?
We strongly discourage using the RequestSpotFleet API because it is a legacy API with no planned investment.
If you want to manage your instance lifecycle, use the CreateFleet API.
If you don't want to manage your instance lifecycle, use the CreateAutoScalingGroup API.

Caso de uso
DO NOT USE. RequestSpotFleet is legacy API with no planned investment.

Devo usar essa API?
No

--- 

API
RequestSpotInstances	

Quando usar?
We strongly discourage using the RequestSpotInstances API because it is a legacy API with no planned investment.

Caso de uso
DO NOT USE. RequestSpotInstances is legacy API with no planned investment.

Devo usar essa api?
No

### Relatórios de instâncias reservadas

Gerencie e monitore reservas de instâncias

Explore os serviços específicos, precificação, etiquetagem e outras informações de acordo com a aplicação em suas instâncias reservadas (IRs).

Avalie a reserva do nome do recurso da Amazon (ARN) e o número de reservas e unidades por reserva.

Quantifique as suas economias calculando a diferença entre as taxas públicas sob demanda e as suas taxas.

Rastreie quais instâncias da AWS serão beneficiadas de reservas específicas e saiba como personalizar as preferências de compartilhamento de desconto de IR.

Como funciona?
Use o RI Reporting para definir metas personalizadas de uso e cobertura de RI, visualizar o quanto bem você está acompanhando suas metas e acessar informações associadas às suas economias em comparação com os preços sob demanda.

Casos de uso
Acesse recomendações de compra de RI
Use o Explorador de Custos da AWS para acessar recomendações baseadas no contexto com base em seu uso anterior e encontrar
oportunidades potenciais de economia.

Entenda suas RIs
Personalize os Relatórios de Custos e Uso da AWS para coletar dados detalhados nos níveis diário e mensal.

Receba alertas de uso e cobertura de RI
Especifique o uso de RI personalizado ou metas de cobertura e receba alertas quando ficar abaixo do seu
limite.

### Savings Plans

Economize até 72% com um modelo de preços flexível

Receba os benefícios de uma economia de custos significativa de até 72% em comparação com os preços sob demanda.

Reduza facilmente as contas conforme o Savings Plans aplica automaticamente e ao mesmo tempo a elegibilidade de uso da AWS.

Inove mais rapidamente usando as mais novas famílias de instâncias, gerações e regiões enquanto continua a ganhar.

Maximize os ganhos seguindo as recomendações do Savings Plans do Explorador de Custos da AWS.

Como funciona
O Savings Plans é um modelo de preço flexível que pode ajudar você a reduzir sua fatura em até 72% em comparação com os preços sob demanda, comprometendo-se com gastos por hora durante um período de um ou três anos. A AWS oferece três tipos de Savings Plans: Savings Plans para computação, Savings Plans para instâncias do EC2 e Savings Plans do Amazon SageMaker.

* Saving plans para computação
* Saving plans para instâncias EC2
* Saving plans do SageMaker 

Casos de uso
Economize dinheiro em seu uso em estado estável
Reduza sua conta de computação para uso geral em estado estável, independentemente da família de instâncias, região, sistema operacional e locação.

Reduza os custos ao modernizar as workloads
Otimize os custos ao migrar workloads para instâncias mais recentes ou modernizar sua aplicação com o AWS Lambda e AWS Fargate.

Centralize e simplifique o gerenciamento de custos
Compre Savings Plans em uma conta da AWS e a AWS os aplicará automaticamente em toda a sua organização da AWS.

## Computação

### AWS App Runner
Implemente aplicações web e APIs em grande escala
Por que usar o AWS App Runner?
O AWS App Runner cria e implanta automaticamente aplicações da Web, equilibra a carga do tráfego com criptografia, escala para atender às suas necessidades de tráfego e permite configurar como os serviços são acessados e se comunicam com outras aplicações da AWS em uma Amazon VPC privada.
Benefícios do App Runner
Acelere o desenvolvimento e a implantação de aplicações
Crie, execute e proteja aplicações Web em grande escala sem prévia experiência em contêineres ou infraestruturas.
Escale aplicações automaticamente
Escale suas aplicações e equilibre-as com balanceamento de carga com ótimo custo/benefício, alta disponibilidade e baixa latência.
Segurança e conformidade integradas
Atenda aos requisitos de infraestrutura e conformidade e mantenha o foco em sua aplicação.
Integração perfeita com os serviços da AWS
Estabeleça conexão com os serviços de banco de dados, cache e fila de mensagens na AWS que dão suporte a suas aplicações.
Casos de uso

Crie aplicações de frontend e backend
Use o App Runner para criar e executar serviços de API, serviços Web de back-end, sites e muito mais.
Execute milhares de microsserviços simultaneamente
Dimensione cada componente da sua aplicação com flexibilidade, diminuindo os riscos à resiliência do aplicativo e promovendo maior agilidade e inovação.

New – Accelerate Your Lambda Functions with Lambda SnapStart
Nossos clientes me dizem que adoram o AWS Lambda por vários motivos. Do lado do desenvolvimento, eles apreciam o modelo de programação simples e a facilidade com que suas funções podem fazer uso de outros serviços da AWS. No lado operacional, eles se beneficiam da capacidade de criar aplicativos poderosos que podem responder rapidamente às mudanças nos padrões de uso.

Como você deve saber, se já estiver usando o Lambda, suas funções são executadas dentro de um ambiente de execução seguro e isolado. O ciclo de vida de cada ambiente consiste em três fases principais: Inicialização, Invocação e Desligamento. Entre outras coisas, a fase Init inicializa o tempo de execução da função e executa o código estático da função. Em muitos casos, essas operações são concluídas em milissegundos e não prolongam a fase de forma apreciável. Nos restantes casos, podem demorar um tempo considerável, por diversas razões. Primeiro, inicializar o tempo de execução para algumas linguagens pode ser caro. Por exemplo, a fase Init para uma função Lambda que usa um dos tempos de execução Java em conjunto com uma estrutura como Spring Boot, Quarkus ou Micronaut pode às vezes levar até dez segundos (isso inclui injeção de dependência, compilação do código para a função e verificação do componente do caminho de classe). Segundo, o código estático pode baixar alguns modelos de aprendizado de máquina, pré-calcular alguns dados de referência ou estabelecer conexões de rede com outros serviços da AWS.

#### Apresentando o Lambda SnapStart
Para permitir que você use o Lambda de ainda mais maneiras, estamos apresentando o Lambda SnapStart hoje.

Depois de ativar o Lambda SnapStart para uma função específica do Lambda, a publicação de uma nova versão da função acionará um processo de otimização. O processo inicia sua função e a executa durante toda a fase Init. Em seguida, ele obtém um instantâneo criptografado e imutável da memória e do estado do disco e o armazena em cache para reutilização. Quando a função é invocada posteriormente, o estado é recuperado do cache em partes conforme necessário e usado para preencher o ambiente de execução. Essa otimização torna o tempo de invocação mais rápido e previsível, já que a criação de um novo ambiente de execução não requer mais uma fase Init dedicada.

Estamos lançando suporte para funções Java que fazem uso do tempo de execução Corretto (java11) e esperamos ver o Lambda SnapStart colocado em uso imediatamente para aplicativos que fazem uso de Spring Boot, Quarkus, Micronaut e outras estruturas Java. Habilitar funções do Lambda SnapStart para Java pode fazer com que elas sejam iniciadas até 10 vezes mais rápido, sem nenhum custo extra.

Usando Lambda SnapStart
Como meu último encontro real com Java ocorreu no século passado, usei o exemplo Serverless Spring Boot 2 do repositório AWS Labs como ponto de partida. Instalei a CLI do AWS SAM e fiz um teste de construção e implantação para estabelecer uma linha de base. Invoquei a função e vi que a duração do Init era de pouco mais de 6 segundos:
Com o SnapStart, a fase de inicialização (representada pela duração do Init que mostrei anteriormente) acontece quando publico uma nova versão da função. Quando invoco uma função com SnapStart habilitado, o Lambda restaura o snapshot (representado pela duração da restauração) antes de invocar o manipulador de função. Como resultado, a invocação fria total com SnapStart agora é Duração da restauração + Duração. O SnapStart reduziu a duração da inicialização a frio de mais de 6 segundos para menos de 200 ms.

Tornando-se resiliente ao snap
O Lambda SnapStart acelera aplicativos reutilizando um único snapshot inicializado para retomar vários ambientes de execução. Isso tem algumas implicações interessantes para o seu código:

Exclusividade – Ao usar o SnapStart, qualquer conteúdo exclusivo que costumava ser gerado durante a inicialização agora deve ser gerado após a inicialização para manter a exclusividade. Se você (ou uma biblioteca à qual você faz referência) usa um gerador de números pseudo-aleatórios, ele não deve ser baseado em uma semente obtida durante a fase de inicialização. Atualizamos o RAND_Bytes do OpenSSL para garantir a aleatoriedade quando usado em conjunto com o SnapStart e verificamos que java.security.SecureRandom já é resistente ao snap. /dev/random e /dev/urandom do Amazon Linux também são resistentes ao snap.

Conexões de rede -Se o seu código criar conexões de longo prazo com serviços de rede durante a fase Init e usá-las durante a fase Invoke, certifique-se de que ele possa restabelecer a conexão, se necessário. Os AWS SDKs já foram atualizados para fazer isso.

Dados efêmeros – Esta é efetivamente uma forma mais geral dos itens acima. Se o seu código baixar ou calcular informações de referência durante a fase de inicialização, considere fazer uma verificação rápida para ter certeza de que ele não ficou obsoleto durante o período de armazenamento em cache.

O Lambda fornece um par de ganchos de tempo de execução para ajudá-lo a manter a exclusividade, bem como uma ferramenta de verificação para ajudar a detectar possíveis problemas.

Uma palavra de nossos parceiros

O suporte para Lambda SnapStart está disponível nestes parceiros do AWS Lambda, com mais em andamento:

Datadog – Reduza inicializações a frio em suas funções Java Lambda com Datadog e AWS Lambda SnapStart
Capgemini – Habilitando a otimização Cold Start para Java Runtime usando o recurso opcional SnapStart do AWS Lambda
Dynatrace – Dynatrace oferece suporte ao SnapStart for Lambda como parceiro de lançamento da AWS
Relevância vertical – Melhore a latência com o novo recurso SnapStart do AWS Lambda
Xerris – Melhorando o desempenho do Lambda ColdStart com AWS Lambda SnapStart (13 - 15 vezes mais rápido!)
Lumigo – As inicializações a frio do AWS Lambda estão prestes a ficar mais rápidas
Pulumi – AWS Lambda SnapStart com Pulumi
Thundra – Aumento de desempenho sem servidor com SnapStart
Coisas para saber
Aqui estão algumas outras coisas que você deve saber sobre o Lambda SnapStart:

Cache – Os instantâneos armazenados em cache são removidos após 14 dias de inatividade. O Lambda atualizará automaticamente o cache se um snapshot depender de um tempo de execução que tenha sido atualizado ou corrigido.

Preço – Não há custo extra para o uso do Lambda SnapStart. A execução pós-publicação da fase Init ocorre em todas as zonas de disponibilidade da região onde a função existe, e essas execuções são cobradas à taxa vigente de GB-segundo.

Compatibilidade de recursos – você não pode usar Lambda SnapStart com armazenamento efêmero maior, Elastic File Systems, Provisioned Concurrency ou Graviton2. Em geral, recomendamos usar SnapStart para funções Lambda de uso geral e Provisioned Concurrency para o subconjunto dessas funções que são excepcionalmente sensíveis à latência.

Firecracker – Este recurso faz uso do Firecracker Snapshotting.

Regiões – O Lambda SnapStart está disponível nas regiões Leste dos EUA (Ohio, Norte da Virgínia), Oeste dos EUA (Oregon), Ásia-Pacífico (Cingapura, Sydney, Tóquio) e Europa (Frankfurt, Irlanda, Estocolmo).

### Família AWS Outposts

#### Família AWS Outposts
Execute a infraestrutura e os serviços da AWS no local para ter uma experiência híbrida verdadeiramente consistente

Visão geral da família AWS Outposts
O AWS Outposts é uma família de soluções totalmente gerenciadas que fornecem infraestrutura e serviços da AWS para praticamente qualquer local da borda ou on-premises para uma experiência híbrida verdadeiramente consistente. As soluções do Outposts permitem que os clientes estendam e executem serviços da AWS nativos on-premises e estão disponíveis em uma variedade de formatos, de servidores Outposts 1U e 2U a racks Outposts 42U e várias implantações de rack.

Com o AWS Outposts, você pode executar alguns produtos da AWS localmente e se conectar a uma ampla gama de serviços disponíveis na região local da AWS. Execute aplicações e workloads on-premises usando serviços, ferramentas e APIs familiares da AWS. O Outposts é compatível com workloads e dispositivos que exigem acesso de baixa latência a sistemas on-premises, processamento de dados local, residência de dados e migração de aplicações com interdependências do sistema local. 

Benefícios
Execute serviços da AWS no local
Estenda a computação, rede, segurança e outros serviços da AWS no local para necessidades de baixa latência, processamento de dados local e residência de dados.
Infraestrutura totalmente gerenciada
Reduza o tempo, os recursos, o risco operacional e o tempo de inatividade para manutenção necessários para gerenciar a infraestrutura de TI com uma experiência totalmente gerenciada.
Experiência híbrida realmente consistente
Use a mesma infraestrutura de hardware, APIs, ferramentas e controles de gerenciamento disponíveis na nuvem para fornecer uma experiência de operações de TI e desenvolvedor verdadeiramente consistente. 

#### Membros da família AWS Outposts

**Rack do AWS Outposts**
O rack do AWS Outposts é um formato 42U padrão da indústria. Ele fornece a mesma infraestrutura, serviços, APIs e ferramentas da AWS para praticamente qualquer datacenter ou espaço de colocalização. O rack do Outposts fornece computação, armazenamento, banco de dados e outros serviços da AWS localmente, enquanto ainda permite que você acesse toda a gama de serviços da AWS disponíveis na região para uma experiência híbrida verdadeiramente consistente. Escale de um único rack de 42U para várias implantações de rack de até 96 racks para criar pools de computação e capacidade de armazenamento.

**Rack de postos avançados da AWS**
Leve infraestrutura, serviços, APIs e ferramentas da AWS para praticamente qualquer data center local

Explorando casos de uso do AWS Outposts
O rack AWS Outposts oferece a mesma infraestrutura AWS, serviços AWS, APIs e ferramentas para praticamente qualquer data center local ou espaço de colocation para uma experiência híbrida verdadeiramente consistente. O rack do AWS Outposts é ideal para cargas de trabalho que exigem acesso de baixa latência a sistemas locais, processamento de dados locais, residência de dados e migração de aplicativos com interdependências de sistemas locais.

Casos de uso
Forneça computação de baixa latência
Traduza automaticamente grandes volumes de conteúdo gerado pelo usuário, como histórias de feeds de mídia social, descrições de perfis e comentários, em tempo real.
Saiba mais sobre o suporte a aplicativos sensíveis à latência
Processar dados localmente
Configure uma arquitetura de nuvem híbrida consistente para processar dados no local devido a restrições de custo, tamanho, largura de banda ou tempo.
Saiba mais sobre como processar grandes volumes de dados localmente
Armazene dados localmente com segurança para atender aos requisitos de residência de dados
Controle onde seus aplicativos são executados e onde residem seus dados. Mantenha o controle de dados no local para atender aos requisitos legais, do setor ou contratuais.
Saiba mais sobre como atender aos requisitos de residência de dados
Facilite e acelere a migração para a nuvem
Dê suporte à migração de aplicativos para nuvem híbrida local com interdependências de sistema local ou aplicativos com requisitos de residência de dados.
Saiba mais sobre a migração para nuvem híbrida


#### Servidores AWS Outposts
Os servidores AWS Outposts vêm em um formato 1U ou 2U. Eles fornecem a mesma infraestrutura, serviços, APIs e ferramentas da AWS para locais e pontos de presença que têm espaço limitado ou requisitos de capacidade menores, como lojas de varejo, filiais, locais de provedores de saúde ou chão de fábrica. Os servidores Outposts fornecem computação local e serviços de rede. 

Por que usar os servidores do AWS Outposts?
Os servidores do Outposts fornecem serviços de computação e rede que são ideais para necessidades locais de processamento de dados de baixa latência para locais on-premises, como lojas de varejo, filiais, estabelecimentos de serviços de saúde ou fábricas.

Benefícios dos servidores do AWS Outposts
Servidores montáveis em rack
Implante servidores completamente gerenciáveis e montáveis em rack nas localidades com restrições de espaço.
Ofereça aplicações inovadoras
Entregue aplicações inovadoras que requerem baixa latência, processamento local de dados ou residência de dados.
Execute aplicações
Execute aplicações usando a mesma infraestrutura, serviços, APIs e ferramentas da AWS para uma experiência híbrida confiavelmente consistente.

Casos de uso
Aprimore a performance das operações de manufatura
Reduza os erros de fabricação aproveitando os serviços de computação de baixa latência, AWS IoT e machine learning (ML).
Saiba mais sobre a AWS para manufatura
Descubra insights em locais de varejo
Execute sistemas de vendas de baixa latência em locais de varejo para realizar análises em tempo real das operações da loja.
Saiba como o Outposts pode ajudar os varejistas a inovar
Alimente redes sem fio de última geração
Gerencie, atualize e dimensione redes 5G de alta performance e baixa latência.
Saiba como o Outposts potencializa as redes de próxima geração
Acelere diagnósticos médicos
Analise dados de equipamentos em tempo real e aproveite a inferência de ML para identificar tendências e condições em dispositivos de monitoramento de pacientes.
Saiba mais sobre o AWS para Saúde

Comparação de recursos
 
#### Rack do AWS Outposts
Servidores AWS Outposts
Formatos
Os racks do Outposts têm cerca de 2 metros de altura, 60 centímetros de largura e 121 centímetros de profundidade. Dentro estão hosts, switches, um painel de patch de rede, uma plataforma de energia e painéis vazios.
Os servidores montáveis em rack do Outposts cabem em gabinetes EIA-310 de 48 cm de largura. O servidor de alta 1U tem 60 cm de profundidade e usa processadores AWS Graviton2. O servidor 2U de altura tem 30 ”de profundidade e usa processadores escalonáveis Intel Xeon de 3ª geração.
Instalação
A AWS oferece racks do Outposts totalmente montados e prontos para serem rolados para a posição final. Os racks são instalados pela AWS e simplesmente precisam ser conectados à energia e à rede.
A AWS fornece servidores Outposts diretamente para você, instalados por equipe local ou por um fornecedor terceirizado. Uma vez conectado à sua rede, a AWS irá provisionar remotamente recursos de computação e armazenamento.
Serviços com suporte local
Amazon Elastic Compute Cloud (EC2), Amazon Elastic Container Service (ECS), Amazon Elastic Kubernetes Service (EKS), Amazon Elastic Block Store (EBS), Amazon EBS Snapshots, Amazon Simple Storage Service (S3), Amazon Relational Database Service (RDS), Amazon Elasticache, Amazon EMR, Application Load Balancer (ALB), Amazon Route 53 Resolver, CloudEndure e VMware Cloud. Estenda perfeitamente sua Amazon Virtual Private Cloud on-premises, execute alguns serviços da AWS localmente em um rack do Outposts e conecte-se a uma ampla variedade de serviços disponíveis na região da AWS.
Amazon EC2, Amazon ECS, AWS IoT Greengrass e Amazon Sagemaker Edge Manager. Estenda perfeitamente sua Amazon Virtual Private Cloud on-premises, execute alguns serviços da AWS localmente em servidores do Outposts e conecte-se a uma ampla variedade de serviços disponíveis na região da AWS.
Redes
• Inclui equipamento de rede integrado.
• Oferece suporte a gateway local que requer Protocolo de Gateway da Borda (BGP) em uma rede roteada.
• Não inclui equipamento de rede integrado.
• Oferece suporte a uma experiência de integração de rede simplificada, fornecendo uma presença local da Camada 2. 
Potência
• Suporta três configurações de energia: 5 kVA, 10 kVA ou 15 kVA. A configuração da plataforma de energia depende do consumo total de energia da capacidade do Outpost.
• Unidade de conversão de energia redundante centralizada e um sistema de distribuição de corrente contínua (DC) no backplane gerenciado por conectores line mate.
• Requer 1-2 kVA de potência.
• Suporta opções de alimentação de corrente alternada padrão (AC) e corrente contínua (DC). 

Casos de uso
Computação de baixa latência
Ofereça experiências de jogos de alta qualidade para aplicativos interativos, como jogos multijogador em tempo real, para jogadores de todo o mundo. Quando os servidores de nuvem pública mais próximos não estão próximos o suficiente para atender aos requisitos de latência de milissegundos de um dígito, os AWS Outposts podem ajudar a executar aplicativos de negócios onde você precisar deles para sistemas de execução de manufatura (MES), negociação de alta frequência ou diagnósticos médicos.
Residência de dados
Os dados às vezes precisam permanecer em um determinado país, estado ou município por motivos regulatórios, contratuais ou de segurança da informação. Este é frequentemente o caso com serviços financeiros, saúde, petróleo e gás e outros setores altamente regulamentados. Com o AWS Outposts, você pode controlar onde suas cargas de trabalho são executadas e onde seus dados residem, com movimento de baixo atrito entre a nuvem e os pontos de presença para se adaptar facilmente às mudanças regulatórias.
Migração e modernização
Os aplicativos locais legados costumam ter dependências de sistema sensíveis à latência, dificultando a migração. O AWS Outposts permite que você segmente as migrações em partes menores no local, mantendo a conectividade sensível à latência entre os componentes do aplicativo até que você esteja pronto para migrar.
Processamento local de dados
Processe dados localmente para casos de uso, como data lakes e treinamento de modelo de machine learning (ML), ou configure uma arquitetura híbrida consistente para processar conjuntos de dados locais difíceis de migrar com restrições de custo, tamanho ou largura de banda e mover dados para o nuvem para arquivamento de longo prazo.

### AWS Serverless Application Repository
Descubra, implante e publique aplicativos sem servidor

O AWS Serverless Application Repository é um repositório gerenciado para aplicativos sem servidor. Ele permite que equipes, organizações e desenvolvedores individuais armazenem e reutilizem aplicativos e montem e implantem com facilidade arquiteturas sem servidor de novas maneiras eficientes. Com o Serverless Application Repository, não é necessário clonar, criar, empacotar ou publicar o código-fonte no AWS antes da implantação. Em vez disso, é possível usar aplicativos pré-desenvolvidos do Serverless Application Repository na sua arquitetura sem servidor, ajudando você e suas equipes a reduzir o trabalho duplicado, garantir as melhores práticas organizacionais e chegar ao mercado mais rapidamente. A integração com o AWS Identity and Access Management (IAM) fornece um controle de nível de recurso de cada aplicativo, permitindo que você compartilhe publicamente aplicativos com todos, ou de maneira privada com contas AWS específicas. Para compartilhar um aplicativo que você criou, publique-o no AWS Serverless Application Repository.

Cada aplicativo é empacotado com um modelo do AWS Serverless Application Model (SAM) que define os recursos da AWS utilizados. Os aplicativos compartilhados publicamente também incluem um link para o código-fonte do aplicativo. Não há custo adicional para o uso do repositório de aplicativos sem servidor; você paga apenas pelos recursos da AWS utilizados nos aplicativos que implanta.

BENEFÍCIOS
Desenvolver aplicativos mais avançados

Arquiteturas sem servidor de montagem rápida de novas formas mais eficientes. Descubra e compartilhe padrões de aplicativo sem servidor reutilizáveis, de maneira privada ou pública, ou componha novas arquiteturas sem servidor usando a sintaxe simplificada do AWS SAM. 

Gerencie facilmente aplicativos

Use aplicativos pré-desenvolvidos em suas implantações sem servidor, eliminando a necessidade de clonar, criar, empacotar ou publicar o código-fonte no AWS antes da implantação. Ela também dá suporte ao SAM e ao versionamento semântico para habilitar o gerenciamento de aplicativo simples.  

Reutilize, não recrie

Desenvolva e publique aplicativos sem servidor uma vez, armazene-os no Serverless Application Repository, e use-os de maneira privada entre equipes ou com uma comunidade maior para reduzir os esforços duplicados e acelerar fluxos de trabalho de desenvolvimento.
Garantir as melhores práticas

Encontre e distribua aplicativos sem servidor para casos de uso comuns. Crie as melhores práticas organizacionais nas suas arquiteturas sem servidor para ajudar a garantir a consistência entre equipes. Use as permissões para compartilhar aplicações com contas da AWS específicas.

### AWS SimSpace Weaver
Crie simulações espaciais dinâmicas e em grande escala na infraestrutura gerenciada da AWS

Entenda os possíveis resultados reais e visualize ambientes imersivos com simulações grandes e tridimensionais em escala de cidade.

Aumente o tamanho, a complexidade e o número de objetos em suas simulações, distribuídos entre instâncias totalmente gerenciadas pelo SimSpace Weaver.

Evite os desafios demorados relativos ao gerenciamento de dados, à replicação e à sincronização de horário entre servidores.

Faça a integração de maneira fácil com kits de ferramentas de desenvolvimento e mecanismos de simulação bem conhecidos, como Unreal Engine e Unity.

Como funciona?
O AWS SimSpace Weaver é um serviço gerenciado que permite criar mundos de simulação expansivos em níveis maiores de complexidade e escala. Várias instâncias do Amazon Elastic Compute Cloud (Amazon EC2) gerenciam a computação, a memória ou a rede subjacentes para que você possa dedicar tempo à criação de simulações pagando apenas uma fração do custo das soluções on-premises.

Por que o AWS SimSpace Weaver?
Aprenda a dimensionar sua simulação entre instâncias sem o incômodo de gerenciá-las. O SimSpace Weaver facilita a criação e a execução de simulações espaciais em grande escala na nuvem, permitindo que a AWS gerencie a escala e a complexidade para que você possa se concentrar na construção.

Casos de uso
Simule multidões em grande escala
Crie milhões de entidades dinâmicas com modelos de comportamento exclusivos em ambientes virtuais representativos do mundo real.

Recrie ambientes em escala urbana
Simule padrões de tráfego, redes de transporte público ou infraestrutura da cadeia de suprimentos para cidades ou países inteiros.

Crie experiências envolventes e interativas
Prepare as equipes para responder a cenários do mundo real criando ambientes de treinamento imersivos e interativos que podem ser compartilhados por vários usuários.

### Família AWS Snow
Processe dados na borda ou migre petabytes de dados de e para a AWS

Dispositivos desenvolvidos especificamente para migrar petabytes de dados de forma econômica, offline. Alugue um dispositivo Snow para migrar seus dados para a nuvem.
Testado em campo para as condições mais extremas, oferecendo alta segurança e robustez em dispositivos compatíveis com computação e armazenamento.
As opções de dispositivos variam para otimizar ambientes com restrições de espaço ou peso, portabilidade e opções de rede flexíveis.

Principais recursos da família AWS Snow
Cada recurso listado abaixo é padrão em cada tipo de dispositivo. Para saber mais sobre as especificações de dispositivo AWS Snowcone ou AWS Snowball exclusivas para cada tipo de dispositivo, visite as páginas de recursos.

Principais recursos da família AWS Snow
Cada recurso listado abaixo é padrão em cada tipo de dispositivo. Para saber mais sobre as especificações de dispositivo AWS Snowcone ou AWS Snowball exclusivas para cada tipo de dispositivo, visite as páginas de recursos.

Computação integrada
Os dispositivos da família Snow têm recursos de computação para coletar e processar dados na borda. Os dispositivos são compatíveis com instâncias do Amazon EC2, funções AWS IoT Greengrass e implantações Kubernetes no Amazon EKS Anywhere.

Rastreamento completo
Cada dispositivo usa uma etiqueta de envio E-Ink para acompanhamento fácil e atualizações automáticas de etiquetas para envio de devolução usando o Amazon Simple Notification Service (SNS), mensagens de texto e por meio do Console AWS.

Gerenciamento e monitoramento simples
O AWS OpsHub é uma interface gráfica do usuário (GUI) gratuita disponível para facilitar a configuração e o gerenciamento de dispositivos Snow. Implante rapidamente workloads de computação de borda e migre dados para a nuvem. Baixe o AWS OpsHub aqui.

Criptografia
Todos os dados transferidos para dispositivos da família Snow são criptografados automaticamente com chaves de criptografia de 256 bits gerenciadas pelo AWS Key Management Service (KMS). As chaves de criptografia nunca são armazenadas no dispositivo, para que seus dados permaneçam seguros durante o trânsito.

Apagamento seguro
Depois que o trabalho de migração de dados é concluído e verificado, a AWS executa um apagamento de software do dispositivo que segue as diretrizes do National Institute of Standards and Technology (NIST) para sanitização de mídia.

Endpoint do NFS
As aplicações podem trabalhar usando dispositivos da família Snowball como um ponto de montagem do NFS. O NFS v3 e o v4.1 são compatíveis, portanto, é possível usar dispositivos Snow facilmente com servidores on-premises e aplicações com base em arquivos.

Lacre de segurança e inviolabilidade
Os dispositivos AWS Snow apresentam um módulo de plataforma confiável (TPM) que fornece uma raiz de confiança de hardware. Cada dispositivo é inspecionado após cada uso para garantir a integridade do dispositivo e ajuda a preservar a confidencialidade de seus dados.

Modelos de serviço da família AWS Snow
AWS Snowcone
O AWS Snowcone é o dispositivo mais compacto e portátil. Pesando 2,1 kg (4,5 libras) e disponível com opções de SSD ou HDD, o Snowcone é robusto, seguro e desenvolvido especificamente para uso fora de um datacenter tradicional.

Saiba mais »
AWS Snowball
O AWS Snowball está disponível como dispositivo otimizado para computação ou dispositivo otimizado para armazenamento. Explore as opções mais adequadas às suas necessidades. Todos os dispositivos são adequados para condições extremas, à prova de adulteração e altamente seguros.
Saiba mais »



### AWS para VMware
Migre e otimize suas workloads baseadas em VMware para a AWS

Migre rapidamente suas workloads baseadas na VMware para a AWS
Como o provedor de nuvem mais antigo com experiência em ajudar clientes da VMware em grande escala, a AWS oferece opções comprovadas de migração e modernização para simplificar sua transição para a nuvem. Explore nossos serviços, programas e incentivos específicos para migrar workloads da VMware, modernizá-las para contêineres e sem servidor ou migrar para serviços gerenciados.

Acelere sua migração e modernização
Aproveite as avaliações gratuitas, as ferramentas criadas especificamente, os serviços profissionais e os parceiros certificados da AWS para agilizar sua jornada de migração e modernização, garantindo uma transição tranquila para a nuvem.
Libere a escalabilidade, a segurança e a performance
Experimente maior escalabilidade, segurança reforçada e performance aprimorada com a ampla infraestrutura global, a confiabilidade incomparável e o amplo conjunto de serviços de segurança da AWS.
Impulsione a inovação e aumente a agilidade
Modernize seu desenvolvimento, operações, aplicações e dados aproveitando o extenso portfólio de mais de 200 serviços da AWS
Otimize os custos e garanta a flexibilidade
Avalie e otimize o licenciamento e a infraestrutura para reduzir custos, eliminar o excesso de provisionamento e se libertar do ciclo de upgrade e atualização.

Caminhos de migração e modernização para a AWS
Redefina a hospedagem de VMs no Amazon EC2
Migre e transfira suas aplicações do seu ambiente de origem para a nuvem da AWS sem fazer nenhuma alteração no aplicação usando o AWS Application Migration Service e viagens guiadas prescritivas com o AWS Migration Hub. Saiba mais.
Realoque contêineres existentes para o Amazon ECS ou o Amazon EKS
Mude de plataformas de contêineres autogerenciadas na VMware para serviços de contêineres gerenciados pela AWS, como Amazon ECS ou Amazon EKS.
Redefina a plataforma de aplicações para o Amazon ECS ou o Amazon EKS
Implante aplicações hospedadas pela VMware rapidamente, escale infinitamente, execute como processos com recursos isolados, garantindo implantações rápidas, confiáveis e consistentes, independentemente do ambiente usando o Amazon ECS ou o Amazon EKS.
Redefina sua plataforma para serviços gerenciados da AWS
Modernize aplicações migrando para os serviços gerenciados da AWS, como o Amazon RDS ou o Amazon OpenSearch Service.
Refatore ou rearquitete aplicações para que não tenham servidor
Migre aplicações para a nuvem e modifique sua arquitetura aproveitando ao máximo os recursos nativos da nuvem para melhorar a agilidade, a performance e a escalabilidade usando serviços sem servidor na AWS, como o AWS Lambda.
 
Como a AWS pode ajudar você na sua jornada de migração
Avaliação gratuita da VMware
Avalie seus ambientes locais e na nuvem e crie um caso de negócios para migrar para a AWS.
Comece sua avaliação gratuita hoje mesmo
Programas e incentivos especializados
O Programa de Aceleração da Migração (MAP) da AWS é uma oferta abrangente que fornece ferramentas para reduzir custos e automatizar e acelerar a execução, abordagens e conteúdos de treinamento personalizados, experiência de parceiros e investimentos da AWS.
Comece a usar o AWS MAP
Ferramentas da VMware criadas para fins específicos
Otimize o planejamento, a execução e o rastreamento com a jornada guiada de migração e modernização da VMware baseada em tarefas nas jornadas do AWS Migration Hub ou inicie sua migração rápida em grande escala com o AWS Application Migration Service.
Comece sua jornada de migração da VMware para a AWS
Parceiros com competência em migração
Aproveite incentivos adicionais e acelere sua jornada de migração para a nuvem com os parceiros da AWS.
Conecte-se com um parceiro de competência em migração da AWS

### Zonas locais da AWS
Execute aplicativos na infraestrutura da AWS mais perto de seus usuários finais e workloads

Execute seus aplicativos de baixa latência e atenda aos requisitos de residência de dados em mais locais.
Execute workloads de borda com escalabilidade sob demanda e preço conforme o uso.
Desenvolva e opere com a familiar infraestrutura, serviços, APIs e ferramentas da AWS.

Como funciona
As zonas locais da AWS são um tipo de implantação de infraestrutura que coloca serviços selecionados da AWS mais próximos de seus usuários finais e workloads.

Casos de uso
Execute aplicações sensíveis à latência mais perto de usuários finais e de fonte de dados
Construa e implante as aplicações perto dos usuários finais para habilitar o jogo em tempo real, transmissão ao vivo, realidade aumentada e virtual (AR/VR), estações de trabalho virtuais e muito mais.
Simplifique as migrações em nuvem híbrida
Migre as aplicações para os arredores de uma zona local AWS, enquanto ainda mantém a capacidade de requisitos de baixa latência e implantação híbrida.
Atenda aos requisitos de residência de dados
Cumpra os requisitos de residência de dados estaduais e locais em setores como saúde, serviços financeiros, iGaming e governo.

### EC2 Image Builder
Crie e mantenha imagens seguras

O EC2 Image Builder simplifica o desenvolvimento, o teste e a implantação de máquinas virtuais e imagens de contêiner para uso na AWS ou on-premises.

Manter as imagens do contêiner e máquinas virtuais atualizadas pode demandar muito tempo, uso intenso de recursos e há propensão a erros. No momento, os clientes atualizam e capturam instantaneamente as VMs ou destinam equipes que criam scripts de automação para manter as imagens.

O Construtor de imagens reduz significativamente o esforço de manter as imagens atualizadas e seguras, fornecendo uma interface gráfica simples, automação incorporada e configurações de segurança fornecidas pela AWS. Com o Construtor de imagens, não há etapas manuais para atualizar uma imagem e você também não precisa criar seu próprio pipeline de automação.

O Construtor de imagens é oferecido sem custos, valem apenas os custos de recursos adjacentes à AWS usados para criar, armazenar e compartilhar imagens.

Benefícios
Produtividade de TI aprimorada
O Construtor de imagens reduz significativamente o esforço de manter as imagens de contêiner e máquinas virtuais atualizadas e seguras, fornecendo uma interface gráfica simples, automação integrada e configurações de segurança fornecidas pela AWS. Com o Construtor de imagens, não há etapas manuais para atualizar uma imagem e você também não precisa criar seu próprio pipeline de automação. Não precisar gravar e manter códigos de automação libera recursos e economiza tempo de TI.
Segurança mais simples
O Construtor de imagens do EC2 lhe permite criar imagens utilizando apenas os componentes essenciais, reduzindo a sua exposição a vulnerabilidades de segurança. Quando um path de segurança fica disponível, o Construtor de imagens pode automaticamente corrigir suas imagens. Também é possível aplicar políticas de segurança fornecidas pela AWS (como o uso de senhas fortes, criptografia completa do disco, ativar firewall, dentre outros) ou políticas de segurança personalizadas em suas imagens para atender aos critérios de conformidade interna aplicáveis.
Fluxo de trabalho consistente para construir e testar imagens de contêineres e máquinas virtuais
O Construtor de imagens EC2 oferece um local único para construir, proteger e testar imagens de contêiner e máquinas virtuais atualizadas usando fluxos de trabalho comuns.
Suporte de validação integrado
O Construtor de imagens do EC2 permite que você valide facilmente a conformidade de sua funcionalidade, compatibilidade e segurança com testes fornecidos pela AWS e os seus próprios, o que deve ser feito antes de usá-los na produção. Isso também reduz os erros encontrados nas imagens normalmente causadas por testes insuficientes. A implantação de imagens nos ambientes de produção pode ser feita para depender da aprovação dos testes.
Aplicação de política centralizada
O Construtor de imagens do EC2 permite o controle de versões em prol de um gerenciamento fácil de revisões. Ele se integra ao AWS Resource Access Manager, ao AWS Organizations e Amazon ECR para permitir o compartilhamento de scripts, receitas e imagens de automação entre contas da AWS. Testar a segurança e a conformidade também possibilita que as equipes de segurança de informação e TI possam controlar melhor as políticas e conformidade de imagens.
Como funciona
O Construtor de imagens fornece uma solução completa para automatizar os processos de gerenciamento de imagens. Os clientes podem gerar um pipeline automatizado com um assistente intuitivo no console da AWS para produzir imagens compatíveis com Linux e Windows Server para uso na AWS e no local. Quando as atualizações de software ficam disponíveis, o Construtor de imagens produz automaticamente uma nova imagem e a distribui para as regiões da AWS estipuladas após a execução dos testes nelas.

Exemplos de como personalizar softwares instalados na imagem incluem: 1/ Aplicativos (ambientes de construção, ferramentas de produtividade comercial e bancos de dados) 2/ Atualizações de sistemas operacionais 3/ Patches de segurança. 

Exemplos de como proteger imagens com modelos fornecidos pela AWS e/ou personalizados incluem: 1/ Garantir que patches de segurança sejam aplicados, 2/ Aplicar senhas fortes, 3/ Ativar criptografia de disco completa, 4/ Encerrar todas as portas abertas não essenciais, 5/ Ativar o firewall de software, 6/ Ativar controles de registro de log/auditoria.
Exemplos de como testar imagens por meio de testes fornecidos pela AWS e/ou de seus próprios testes, incluem: 1/ Testar se uma AMI pode ser inicializada, 2/ Testar se o aplicativo amostral pode ser executado, 3/ Testar se o patch específico foi aplicado, 5/ Testar a política se segurança.


## Containers

## Banco de dados

## Ferramentas do Desenvolvedor

### Amazon CodeCatalyst
Criar um ciclo de vida de planejamento, desenvolvimento e entrega mais rápido na AWS

Acelere a configuração do projeto com esquemas para codificar práticas recomendadas

Colabore e escale de forma fluida entre as equipes com gerenciamento de acesso centralizado e seguro

Automatize fluxos de trabalho diários e a criação e o gerenciamento de ambientes

Melhore a produtividade dos desenvolvedores com recursos de IA generativa usando entradas de linguagem natural 

Como funciona?
Crie e entregue mais rápido na AWS com o Amazon CodeCatalyst, um serviço unificado de desenvolvimento de software. O CodeCatalyst é totalmente gerenciado pela AWS, então você pode se concentrar no desenvolvimento.

### Amazon CodeGuru Security
Use ML e raciocínio automatizado para detectar, rastrear e corrigir vulnerabilidades de segurança de código em qualquer parte do ciclo de desenvolvimento

Detecte vulnerabilidades de segurança em qualquer estágio do ciclo de vida de desenvolvimento
O Amazon CodeGuru Security é uma ferramenta de teste de segurança de aplicações estáticas (SAST) que combina machine learning (ML) e raciocínio automatizado para identificar vulnerabilidades em seu código, fornecer recomendações sobre como corrigir as vulnerabilidades identificadas e rastrear o status das vulnerabilidades até o encerramento. Saiba mais »

O Amazon CodeGuru Profiler ajuda os desenvolvedores a encontrar as linhas de código mais caras de uma aplicação, ajudando-os a entender o comportamento do runtime de suas aplicações, identificar e remover ineficiências de código, melhorar a performance e diminuir significativamente os custos de computação. 

90 dias gratuitos

Até 100 mil linhas de código para o CodeGuru Reviewer
com o nível gratuito da AWS
Comece a usar gratuitamente »

Como funciona
Integre o Amazon CodeGuru Security a seu pipeline de desenvolvimento para melhorar a qualidade do código e otimizar a performance da aplicação. Treinado com décadas de conhecimento e experiência, o CodeGuru Security usa ML e raciocínio automatizado para identificar vulnerabilidades do código com precisão. O CodeGuru Security também se baseia nos treinamentos e nas práticas recomendadas de segurança da AWS em milhões de avaliações de vulnerabilidade de código na Amazon. Assim, o CodeGuru Security pode identificar vulnerabilidades de código com uma taxa muito baixa de falsos positivos. Para começar a revisar o código, você pode associar seus repositórios de código existentes do GitHub, GitHub Enterprise, Bitbucket ou AWS CodeCommit no console do CodeGuru.

### Amazon Corretto
Distribuição gratuita, multiplataforma e pronta para produção do OpenJDK
O Amazon Corretto é uma distribuição gratuita, multiplataforma e pronta para produção do Open Java Development Kit (OpenJDK). O Corretto inclui suporte de longo prazo para fornecer aprimoramentos de performance e correções de segurança. A Amazon executa o Corretto internamente em milhares de serviços de produção. O Corretto é certificado como compatível com o padrão Java SE. Com o Corretto, você pode desenvolver e executar aplicativos Java em sistemas operacionais populares, incluindo o Linux, o Windows e o macOS.

### AWS Cloud Development Kit
Defina seus recursos de aplicações na nuvem usando linguagens de programação familiares

Use o poder expressivo das linguagens de programação familiares para definir os seus recursos de aplicação e acelerar o desenvolvimento.

Simplifique a integração com a AWS usando estruturas que configuram previamente os recursos em nuvem com os padrões comprovados.

Projete e compartilhe componentes reutilizáveis que atendam aos requisitos de segurança, de conformidade e de governança da sua organização.

Construa aplicações, grave códigos de tempo de execução e defina os recursos sem deixar o seu ambiente de desenvolvimento integrado (IDE).

### AWS CloudShell
Explore and manage AWS resources from a terminal in your browser

Sign in quickly with your preconfigured AWS Management Console credentials.

Save time with preinstalled tools and automatic updates within a fully managed Amazon Linux 2 environment.

Run scripts and commands at no extra cost, with up to 1 GB of persistent storage per AWS Region.

Customize your home directory with scripts, files, configuration preferences, and other tools.

### AWS CodeArtifact
Gerenciamento seguro, escalável e econômico de pacotes para desenvolvimento de software

Armazene e compartilhe artefatos entre as contas, com níveis apropriados de acesso para suas equipes e sistemas de compilação.

Reduza sobrecarga de instalação e manutenção de um servidor ou infraestrutura de artefato com um serviço totalmente gerenciado.

Pague somente pelos pacotes armazenados de software, números de solicitações feitas e dados transferidos para fora da região com o preço conforme o uso.

Como funciona?
O AWS CodeArtifact permite armazenar artefatos usando gerenciadores de pacotes populares e criar ferramentas como Maven, Gradle, npm, Yarn, Twine, pip, NuGet e SwiftPM. O CodeArtifact pode buscar automaticamente pacotes de software sob demanda de repositórios de pacotes públicos para que você possa acessar as versões mais recentes das dependências da aplicação.



### AWS Fault Injection Service
Melhore a resiliência e a performance com experimentos controlados

Descubra os gargalos de performance ou outras fraquezas desconhecidas que passaram despercebidas pelos testes de software tradicionais.

Defina condições específicas para interromper um experimento ou voltar para o estado anterior ao experimento.

Execute experimentos em minutos usando cenários pré-criados da Biblioteca de Cenários do FIS.

Obtenha insights superiores gerando condições de falha do mundo real, como performance deficiente de diferentes recursos.

Como funciona?
Parte do Hub de Resiliência da AWS, o AWS Fault Injection Service (FIS) é um serviço totalmente gerenciado para executar experimentos de injeção de falhas para melhorar a performance, a observabilidade e a resiliência de uma aplicação. O FIS simplifica o processo de configuração e execução de experimentos de injeção de falha controlados em uma variedade de produtos da AWS para que as equipes possam desenvolver confiança no comportamento de sua aplicação.

### AWS X-Ray
Analise e depure aplicações de produção e distribuídas

Benefícios
Rastreamento fácil
Rastreie as solicitações de usuário pela aplicação enquanto os objetivos de segurança e conformidade são atingidos.
Melhoria na performance
Identifique os gargalos e determine onde as altas latências estão ocorrendo para melhorar a performance da aplicação.
Como eliminar obstáculos
Remova os silos de dados e obtenha as informações necessárias para melhorar a experiência do usuário e reduzir a indisponibilidade.
Economize tempo e dinheiro
Depure as aplicações com tecnologia sem servidor em tempo real e monitore os custos em nuvem e a métrica de performance.

Casos de uso
Analise e depure aplicações
Receba dados de rastreamento de suas aplicações simples e complexas, estejam elas em desenvolvimento ou em produção.
Explore publicações de blog sobre as operações de nuvem
Gere um mapa de serviço detalhado
Compile dados de seus recursos da AWS para determinar gargalos em sua arquitetura de nuvem e melhorar a performance da aplicação.
Leia o Guia do desenvolvedor do AWS X-Ray
Visualize análises de performance
Compare conjuntos de rastreamento com diferentes condições para fins de análise de causa-raiz.
Saiba mais sobre análises
Audite seus dados com segurança
Configure o X-Ray para atender aos seus objetivos de segurança e conformidade.
Saiba mais sobre proteção de dados


## Web e plataforma móvel para front-end

## Internet das Coisas

### AWS IoT 1-Click
Inicie as funções do AWS Lambda a partir de seus dispositivos simples

Construa soluções usando as funções do AWS Lambda a partir de seus dispositivos AWS IoT 1-Click para criar ações na nuvem ou on-premises.

Faça o pré-provisionamento com certificados para conectar com segurança os dispositivos compatíveis com a AWS. Não é necessário instalar ou gerenciar firmware ou certificados personalizados.

Gerencie os dispositivos por meio do console ou aplicação móvel. 
Faça agrupamentos por função ou localidade, então crie ações entre os dispositivos.

Casos de uso
Repita o pedido de bens e serviços com funções do AWS Lambda
Crie funções Lambda que fazem chamadas de API para fazer pedidos com comerciantes online com um único clique.

Otimize o gerenciamento de hospitalidade e instalações
Solicite serviços, preencha pedidos e obtenha feedback com dispositivos de 1 clique em instalações como prédios de escritórios, hotéis, salas de conferência ou aeroportos.

Reduza custos de operações industriais
Informe e solicite serviço de manutenção para equipamentos, economizando milhões em custos operacionais e reduzindo a necessidade de inspeção de fabricação.

Obtenha suporte com um clique de um botão
Automatize o suporte ao cliente com dispositivos criados por parceiros que podem ser configurados para invocar
ações como suporte de mensagens de texto quando a ajuda for necessária.

### Internet das Coisas Industrial
Descubra insights mais profundos em seus dados e crie aplicações industriais ricas e dimensionáveis usando o AWS IoT.

O Industrial IoT (IIoT – IoT industrial) reúne máquinas, computação em nuvem, estudo analítico e pessoas para melhorar a performance e a produtividade dos processos industriais. Com o IIoT, as indústrias podem digitalizar processos, transformar modelos de negócios e melhorar a performance e a produtividade, reduzindo o desperdício simultaneamente. Essas empresas que usam muitos ativos e operam em uma faixa de setores como manufatura, energia, agricultura, transporte e serviços públicos estão trabalhando em projetos de IoT que conetam bilhões de dispositivos e geram valor em vários casos de uso, incluindo o estudo analítico preditivo de qualidade e manutenção, o monitoramento da condição de ativos e a otimização de processos.

Uma instalação industrial típica tem milhares de sensores que geram dados. Com o IIoT, os fabricantes, por exemplo, podem combinar dados de máquinas de uma única linha, fábrica ou de uma rede de locais, como unidades de manufatura, instalações de montagem e refinarias, para melhorar proativamente a performance identificando possíveis gargalos, falhas, lacunas nos processos de produção e problemas de qualidade antes que aconteçam. Combinar dados de uma rede de locais também pode resultar em um controle mais eficiente do fluxo de material, na detecção, identificação e eliminação precoces de gargalos na produção ou no suprimento, e na operação otimizada de maquinário e equipamentos em todas as instalações.

Qualidade preditiva
As análises de qualidade preditiva extraem insights práticos de fontes de dados industriais, como equipamentos de fabricação, condições ambientais e observações humanas para otimizar a qualidade da produção da fábrica. Usando o AWS IoT, os fabricantes industriais podem criar modelos de qualidade preditiva que ajudam a criar produtos melhores. Produtos de maior qualidade aumentam a satisfação do cliente e reduzem os recalls de produtos. 

Veja o infográfico »

Veja a arquitetura de referência »

Monitoramento das condições de ativos
Monitoramento das condições de ativos
O monitoramento das condições de ativos captura o estado das máquinas e equipamentos para determinar a performance dos ativos. Com o AWS IoT, você pode capturar todos os dados de IoT, como temperatura, vibração e códigos de erro, que indicam se a performance do equipamento é a ideal. Com maior visibilidade, você pode maximizar a utilização de ativos e o investimento neles.
Veja o infográfico »

Veja a arquitetura de referência »

Manutenção preditiva
Manutenção preditiva
Os estudos analíticos de manutenção preditiva capturam o estado dos equipamentos industriais para identificar possíveis falhas antes que elas afetem a produção. O resultado é o aumento da vida útil dos equipamentos, da segurança de operadores e da otimização da cadeia de suprimentos. Com o AWS IoT, você pode monitorar e inferir continuamente o status, a integridade e a performance dos equipamentos para detectar problemas em tempo real.
Veja o infográfico »

Veja a arquitetura de referência »

Por que usar o AWS IoT para aplicações industriais
Com a funcionalidade mais ampla e profunda do dispositivo até a nuvem, o AWS IoT ajuda os clientes, como Volkswagen, Yanmar, Vantage Power, British Gas, SolarNow, CAF e Honeywell, a melhorar a performance e a produtividade dos processos industriais. Esses clientes confiam no AWS IoT para criar aplicações que atendam aos principais desafios enfrentados pelos clientes industriais para descobrir novos valores empresariais por meio de estudos analíticos preditivos de qualidade, monitoramento de condições de ativos, estudos analíticos preditivos de manutenção e otimização de processos.
Solução completa para IoT industrial
O AWS IoT é um conjunto de serviços totalmente gerenciados que facilitam a implantação e o gerenciamento de uma solução completa de IoT industrial.
Colete, armazene e analise dados de dispositivos
O AWS IoT fornece vários serviços projetados especificamente para facilitar a coleta, o armazenamento e a análise de dados de dispositivos, mesmo em ambientes ruidosos e não confiáveis.

Dimensionamento massivo
O AWS IoT ajuda os clientes a dimensionar aplicativos industriais de IoT para até milhões de dispositivos.
Segurança projetada para IoT
O AWS IoT facilita aos clientes a proteção de frotas de dispositivos em grande escala com autenticação e autorização incorporadas para manter os dados e dispositivos da IIoT protegidos.

### AWS IoT FleetWise
Descubra o valor dos dados do veículo

Benefícios do AWS IoT FleetWise
Coleta inteligente de dados
Melhore a relevância dos dados com a coleta de dados inteligente que envia apenas os dados de que você precisa para a nuvem para análise.
Dados padronizados
Analise dados padronizados de uma frota de veículos sem desenvolver um sistema de coleta ou registro de dados personalizado.
Sincronização automática de dados
Obtenha uma visão unificada dos dados coletados dos sensores padrão e dos sistemas de visão e mantenha-os automaticamente sincronizados na nuvem.

O AWS IoT FleetWise facilita a coleta eficiente de dados do veículo e os organiza na nuvem para que você possa usar os dados para melhorar a qualidade, o desempenho e a autonomia do veículo.

Casos de uso
Treine modelos de AI/ML
Melhore continuamente os modelos de machine learning usados para sistemas autônomos e avançados de assistência ao motorista, com a coleta dos dados de veículos de produção.
Melhore a experiência digital do cliente
Use dados de sistemas de infoentretenimento para tornar o conteúdo audiovisual no veículo e os insights na aplicação mais relevantes.
Mantenha a integridade da frota de veículos
Use informações dos dados da frota para monitorar a integridade e os níveis de carga da bateria do VE, gerenciar cronogramas de manutenção, analisar o consumo de combustível e muito mais.

### AWS IoT Device Defender
Gerenciamento de segurança em dispositivos e frotas IoT

Auditar a postura de segurança dos recursos de IOT em toda sua frota de dispositivos para identificar facilmente lacunas e vulnerabilidades.

Use modelos de machine learning (ML) ou defina seus próprios comportamentos de dispositivo para monitorar o tráfego de um IP malicioso ou de um pico em tentativas de conexão.

Obtenha alertas de segurança quando uma auditoria falhar ou anomalias de comportamento forem detectadas. Tome medidas rapidamente para minimizar o risco operacional.

Atenue facilmente os problemas de segurança com ações incorporadas, como a atualização de um certificado de dispositivo, a colocação em quarentena de um grupo de dispositivos ou a substituição de políticas padrão.

Casos de uso
Automatizar avaliações de segurança

Implemente controles de segurança, como autenticação, autorização e auditoria contínua, com vários níveis de rigor para cumprir as práticas recomendadas de segurança e monitorar dispositivos para verificar anomalias.
Enviar alarmes para a interface da AWS de sua preferência
Envie alarmes ao console do AWS IoT, Amazon CloudWatch, Amazon Simple Notification Service (SNS) e AWS IoT Device Management e execute ações de mitigação, como enviar correções de segurança por push.
Identificar e avaliar vetores de ataque

Detecte o uso de serviços e protocolos de rede inseguros com pontos fracos de segurança conhecidos e planeje a devida correção para evitar acesso não autorizado a dispositivos ou divulgação de dados.
Analisar histórico de comportamento do dispositivo para verificar anomalias
Use modelos de ML para analisar o histórico de dados de dispositivos. Por exemplo, é possível ingerir e avaliar continuamente os dados do tamanho da mensagem, que podem apontar para problemas como abuso da credencial.

### AWS IoT Device Management
Registre, organize, monitore e gerencie remotamente dispositivos conectados em grande escala

Integre e organize rapidamente seus dispositivos em hierarquias flexíveis para simplificar a manutenção da frota e as atualizações do fluxo de trabalho.
Economize tempo filtrando a pesquisa do dispositivo com base em atributos específicos para embasar suas decisões.
Monitore, de maneira segura e remota, o status de integridade da frota de dispositivos, analise tendências, solucione problemas e envie atualizações em escala.
Use o Fleet Hub para visualizar o status de integridade da frota e executar ações em tempo real remotamente, como atualizações de firmware e reinicializações de dispositivos.

Como funciona
O AWS IoT Device Management ajuda a incluir, registrar, monitorar e gerenciar remotamente dispositivos de IoT em escala. Faça integração com o AWS IoT Core para conectar e gerenciar facilmente dispositivos na nuvem e com o AWS IoT Device Defender para auditar e monitorar o procedimento de segurança da frota.

Registre em massa, organize grupos, atualize remotamente e monitore com facilidade todos os seus dispositivos IoT.

O AWS IoT Device Management é compatível com a criação de um túnel de dispositivo (uma sessão SSH remota e segura para um dispositivo instalado por trás de um firewall restrito). Isso fornece conectividade segura a dispositivos individuais, que você pode usar para diagnosticar problemas e solucioná-los em apenas alguns cliques.

O recurso Jobs (Trabalhos) executa e monitora atualizações de software e outras operações remotas como reinicializações de dispositivo. Permite gerenciar atualizações em um único dispositivo ou em toda a frota. É possível controlar o ritmo da implantação (por exemplo, implantar em dez dispositivos por segundo) e receber informações em tempo real sobre o status dos trabalhos à medida que são implantados nos dispositivos.

O AWS IoT Device Management permite criar aplicações Web totalmente gerenciadas usando o Fleet Hub para visualizar e interagir com sua frota de dispositivos conectada ao AWS IoT. Com o Fleet Hub, pesquise em toda a sua frota para visualizar o estado do dispositivo e os dados de integridade e realizar a manutenção preventiva criando alarmes, executando trabalhos e monitorando as métricas do AWS IoT Device Defender.

### AWS IoT Core
Conecte dispositivos à nuvem de forma fácil e segura

Conecte, gerencie e expanda suas frotas de dispositivos de maneira fácil e confiável, sem provisionar ou gerenciar servidores.
Escolha seu protocolo de comunicação preferido, incluindo MQTT, HTTPS, MQTT sobre WSS e LoRaWAN.
Proteja conexões e dados de dispositivos com autenticação mútua e criptografia de ponta a ponta.
Filtre, transforme e aja de acordo com os dados de dispositivos em tempo real, com base nas suas regras de negócios definidas.

Transmita mensagens de e para todos os seus dispositivos e aplicações de IoT com baixa latência e alta throughput.
Com o Device Shadow, armazene o estado mais recente de um dispositivo conectado para que ele possa ser lido ou configurado a qualquer momento, fazendo com que o dispositivo apareça para suas aplicações como se estivesse online o tempo todo.
A integração do Alexa Voice Service (AVS) para o AWS IoT Core introduz um novo dispositivo Alexa virtual na nuvem. Use um novo conjunto de tópicos do MQTT reservados ao AWS IoT para transferir mensagens de áudio entre dispositivos.
Configure e gerencie uma rede LoRaWAN privada ao conectar dispositivos e gateways LoRaWAN à Nuvem AWS sem a necessidade de desenvolver ou operar um Servidor da Rede LoRaWAN (LNS).
A integração do Amazon Sidewalk com o AWS IoT Core possibilita provisionar, integrar e monitorar os dispositivos Amazon Sidewalk com facilidade

Agente de mensagens MQTT totalmente gerenciado
O AWS IoT Core fornece uma paleta totalmente gerenciada de atributos de mensagens baseados em MQTT que ajudam você a criar arquiteturas de IoT adaptáveis com bom custo-benefício, confiáveis e otimizadas para escalabilidade.
Crie soluções que escalem com eficiência
Com suporte nativo para um agente MQTT gerenciado que oferece suporte persistente,
conexões sempre ativas, políticas avançadas de retenção de mensagens e processa
milhões de dispositivos e tópicos simultaneamente, com o AWS IoT Core você pode escalar automaticamente sua solução conectada para processar trilhões de mensagens, evitando custos de infraestrutura, taxas de licenciamento e outras despesas operacionais.
Saiba mais 

Obtenha compatibilidade com as especificações MQTT 5 e MQTT 3
O AWS IoT Core oferece suporte ao mais recente e aprimorado padrão MQTT 5 e é retrocompatível com o padrão MQTT 3. Assim, você pode gerenciar com eficácia implantações heterogêneas envolvendo uma combinação de especificações de conectividade MQTT e incorporando melhorias significativas de atributos em seus projetos.

Saiba mais 

Melhore a eficiência do sistema
Defina regras programáveis para que suas mensagens MQTT processem e encaminhem com eficiência as mensagens aos destinos e implementem uma variedade de atributos, como assinatura compartilhada, propriedades do usuário, expiração da sessão e muito mais, para melhorar o gerenciamento de mensagens em toda a frota.

Saiba mais 

Proteja suas mensagens de comunicação
O AWS IoT Core contém recursos para vários métodos de autenticação e políticas de acesso para proteger sua solução contra vulnerabilidades. Além disso, com o AWS IoT Core Device Advisor, é possível acessar suítes de teste pré-criadas para validar a funcionalidade MQTT do dispositivo durante a fase de desenvolvimento, mesmo antes de integrá-los à nuvem.

Saiba mais 

Casos de uso
Monitorar e gerenciar operações industriais
Crie aplicações de IoT industriais para qualidade preditiva, manutenção e monitoramento de operações remotas.
Crie produtos de consumo diferenciados
Crie aplicações conectadas para automação residencial, segurança e monitoramento residencial e redes domésticas.
Inove com dados automotivos
Desenvolva soluções para aplicações de veículos elétricos (EV) conectados, autônomos, compartilhados e elétricos.
Desenvolva produtos de segurança
Projete aplicações comerciais para monitoramento de tráfego, segurança pública e monitoramento da saúde.

### AWS IoT Greengrass
Crie dispositivos de IoT inteligentes com mais rapidez

Construa mais rápido usando componentes modulares pré-construídos ou personalizados, que você pode adicionar ou remover facilmente para controlar a pegada de software do seu dispositivo.
Implante e gerencie o software e a configuração do dispositivo remotamente e em escala, sem atualizações de firmware.
Traga o processamento e a lógica da nuvem localmente para os dispositivos de borda e opere mesmo com conexão intermitente.
Programe seus dispositivos para transmitir apenas dados de alto valor, facilitando a entrega de insights valiosos a um custo mais baixo.

O AWS IoT Greengrass é um serviço de nuvem e runtime de borda de código aberto para criar, implantar e gerenciar softwares de dispositivo.

Dispositivos IoT podem ter vários tamanhos, de dispositivos pequenos baseados em microcontroladores a grandes dispositivos. Os dispositivos AWS IoT Greengrass Core habilitados por AWS IoT Device SDK e FreeRTOS podem ser configurados para se comunicar entre si. Se o dispositivo AWS IoT Greengrass Core perder a conectividade com a nuvem, os dispositivos conectados poderão continuar a se comunicar entre si pela rede local.

O AWS IoT Greengrass provisiona componentes pré-criados para que você possa estender facilmente a funcionalidade do dispositivo de borda sem escrever o código. Os componentes do AWS IoT Greengrass permitem que você adicione recursos e se conecte rapidamente a serviços da AWS ou aplicações de terceiros na borda.

Casos de uso
Execute na borda
O AWS IoT Greengrass torna mais fácil trazer inteligência para dispositivos de borda, como para detecção de anomalias em agricultura de precisão ou dispositivos autônomos de alimentação.
Gerencie aplicações
Implante aplicações novas ou herdadas em frotas usando qualquer linguagem, tecnologia de empacotamento ou tempo de execução.
Controle frotas
Gerencie e opere frotas de dispositivos no campo local ou remotamente usando MQTT ou outros protocolos.
 
Processe localmente
Colete, agregue, filtre e envie dados localmente. Gerencie e controle quais dados vão para a nuvem para análises e armazenamento otimizados.

### AWS IoT ExpressLink
Desenvolva, de maneira rápida e fácil, dispositivos IoT que se conectam com segurança à Nuvem AWS
Como funciona
O AWS IoT ExpressLink alimenta uma variedade de módulos de hardware desenvolvidos e oferecidos por parceiros da AWS. Os módulos de conectividade incluem softwares que implementam os requisitos de segurança obrigatórios da AWS, agilizando e facilitando a conexão segura de dispositivos à nuvem e a integração perfeita com uma ampla variedade de serviços da AWS.

Casos de uso
Modernize aplicações industriais
Modernize aplicações industriais sem reformular a aplicação do zero. O AWS IoT ExpressLink oferece conectividade pronta para uso para todos os tipos de dispositivos, independentemente das restrições de recursos.
Disponibilize novos produtos de consumo mais rápido
Coloque produtos de consumo no mercado a uma fração do tempo e a um custo menor, delegando à nuvem o trabalho complexo de conectar com segurança um dispositivo incorporado.
Reinvente edifícios e cidades inteligentes
Gerencie a segurança e a integridade dos seus sensores e atuadores da sua frota comercial em grande escala. Integre-os facilmente a serviços do AWS IoT para detectar anomalias e tomar medidas quando as métricas se desviarem do comportamento esperado.

### AWS IoT Events
Detecte e responda a eventos de sensores e aplicações de IoT

Como funciona?
O AWS IoT Events monitora seu equipamento ou frota de dispositivos quanto a falhas ou alterações na operação e inicia as ações necessárias.

Casos de uso
Agregue dados de telemetria entre sistemas
Faça a ingestão de dados de vários subsistemas de fornecedores e agregue usando expressões lógicas simples em vez de código complexo.

Crie e personalize sistemas de notificação de alertas
Crie rapidamente sistemas de notificação para detectar problemas como deterioração de alimentos. Economize possíveis perdas de receita alertando os técnicos sobre um mau funcionamento antes que ocorra a deterioração.

Monitore e mantenha dispositivos remotos
Diagnostique remotamente o problema usando códigos de erro enviados ao longo do tempo e, em seguida, oriente os técnicos com as etapas de manutenção apropriadas. 

Priorize sua workload de manutenção para problemas críticos
Analise a gravidade do problema com detectores de eventos do dispositivo e priorize respostas para eventos críticos para clientes que usam esse modelo de dispositivo.

### AWS IoT Analytics
Análise totalmente gerenciada e operacionalizada para seus dispositivos de IoT

Gere insights operacionais com ferramentas como MATLAB e Octave ao importar e implementar contêineres de código personalizados.

Filtre, transforme, limpe, enriqueça e armazene dados do dispositivo em formato de série temporal para recuperação e análise rápidas.

Faça análises e inferências de aprendizado de máquina (ML) com notebooks Jupyter hospedados para criar e treinar modelos sem gerenciar a infraestrutura.

Analise o desempenho do dispositivo e visualize tendências com um mecanismo de consulta SQL integrado e a integração com o Amazon QuickSight.

Como funciona?
O AWS IoT Analytics simplifica as etapas difíceis necessárias para analisar grandes volumes de dados de IoT, sem o custo e a complexidade de criar uma plataforma de análise de IoT.

Como funciona o AWS IoT Analytics
Os dados de IoT vêm de dispositivos que registram processos ruidosos (como temperatura, movimento ou som). Esses dados podem ter lacunas significativas, mensagens corrompidas ou leituras falsas, que precisam ser limpas antes da análise.


Casos de uso
Enriqueça os dados de IoT com metadados contextuais
Os operadores de equipamentos agrícolas limpam e enriquecem os dados do sensor de umidade com a previsão de chuvas e otimizam a eficiência hídrica dos equipamentos de irrigação.

Operacionalize a manutenção preditiva
Os modelos pré-criados ajudam você a criar modelos poderosos de manutenção preditiva, como modelos de veículos de carga que preveem falhas nos sistemas de aquecimento e resfriamento.

Reabasteça os suprimentos de forma proativa
Os aplicativos de IoT podem monitorar inventários e analisar dados de máquinas de venda automática de alimentos e, em seguida, reordenar mercadorias com precisão sempre que a oferta acabar.

Melhore com a pontuação de eficiência do processo
Monitore e melhore a eficiência dos aplicativos de IoT, por exemplo, identificando cargas ideais para caminhões para planejar as diretrizes de carregamento.


### AWS IoT SiteWise
Colete, organize e analise dados de equipamentos industriais em grande escala

Por que o AWS IoT SiteWise?
O AWS IoT SiteWise é um serviço gerenciado que facilita a coleta, o armazenamento, a organização e o monitoramento de dados de equipamentos industriais em grande escala para ajudar você a tomar decisões melhores e orientadas por dados. Você pode usar o AWS IoT SiteWise para monitorar operações em diversas instalações, calcular rapidamente métricas de performance industrial comuns e criar aplicações que analisam dados de equipamentos industriais para evitar os dispendiosos problemas de equipamentos e reduzir as falhas na produção.

Benefícios do AWS IoT SiteWise
O AWS IoT SiteWise oferece um repositório unificado de dados operacionais ao vivo e históricos dos seus equipamentos, máquinas e sistemas herdados.
Desbloqueie dados de equipamentos em grande escala
Colete, gerencie e analise dados de seus equipamentos industriais, servidores de dados e bancos de dados historiadores.
Padronize a visibilidade nas suas operações
Use modelos de ativos para organizar e analisar dados no nível da empresa, da unidade, da área e da máquina.
Identifique e resolva problemas com mais rapidez
Acompanhe sua operação com alarmes, métricas em tempo real, painéis de visualização ao vivo e machine learning para previsões de anomalias em equipamentos.
Operações de suporte na borda
Colete e processe dados industriais localmente e crie aplicações híbridas que funcionam perfeitamente na borda e na nuvem.

Casos de uso
Aumente a eficiência da produção
Organize fluxos de dados de sensores em várias linhas de produção e instalações para impulsionar a eficiência entre as localizações.
Aprimore as operações de fabricação
Monitore métricas de performance em linhas de fabricação, robôs de montagem e equipamentos de fábrica para descobrir oportunidades e agir para obter melhorias.
Otimize a manutenção de ativos
Previna, detecte e solucione problemas de equipamentos mais rápido com monitoramento de ativos usando dados históricos e quase em tempo real.



## Serviços de mídia

### Amazon Elastic Transcoder
Reduza custos e obtenha mais recursos com o AWS Elemental MediaConvert

O AWS Elemental MediaConvert é um novo serviço de transcodificação de vídeo baseado em arquivos que oferece um pacote abrangente de recursos de transcodificação avançados, com preços sob demanda a partir de 0,0075 USD/minuto. Leia mais.

Já usa o Amazon Elastic Transcoder? É simples migrar para o MediaConvert usando este guia, que inclui instruções passo a passo e um script para converter suas predefinições.

O Amazon Elastic Transcoder é a transcodificação de mídia na nuvem. Ele foi desenvolvido para ser uma forma altamente escalável, fácil de usar e econômica para desenvolvedores e empresas converterem (ou “transcodificarem”) arquivos de mídia do formato de origem em versões que serão reproduzidas em dispositivos como smartphones, tablets e computadores.

O Amazon Elastic Transcoder gerencia todos os aspectos do processo de transcodificação de mídia de forma transparente e automática para você. Não há necessidade de administrar software, dimensionar hardware, ajustar o desempenho ou gerenciar infraestrutura de transcodificação. Você simplesmente cria uma "tarefa" de transcodificação, especificando o local de seu arquivo de mídia de origem e como deseja transcodificá-lo. O Amazon Elastic Transcoder também fornece predefinições de transcodificação para formatos de saída conhecidos, o que significa que você não precisa adivinhar quais configurações funcionam melhor em dispositivos específicos. Todos esses recursos estão disponíveis através de APIs de serviço, SDKs da AWS e do Console de Gerenciamento da AWS.

Assim como os outros produtos da Amazon Web Services, não há contratos ou compromissos mensais para o uso do Amazon Elastic Transcoder. Você simplesmente pagará com base nos minutos necessários para transcodificar e na resolução do conteúdo transcodificado.

Destaques do serviço
Facilidade de uso
O Amazon Elastic Transcoder foi desenvolvido para ser fácil de usar. Você pode começar usando o Console de Gerenciamento da AWS, a API de serviço ou SDKs. As predefinições de transcodificação do sistema facilitam a obtenção de configurações no primeiro uso. Fornecemos predefinições pré-configuradas para criar arquivos de mídia que serão reproduzidos em uma ampla variedade de dispositivos (como smartphones ou tablets), bem como predefinições para criar arquivos de mídia otimizados para reprodução em um dispositivo específico (como o Amazon Kindle Fire HD ou o iPod touch da Apple). Você também pode criar arquivos e listas de reprodução segmentados para entrega usando o protocolo HLS, Smooth ou MPEG-DASH para dispositivos compatíveis. Os desenvolvedores que criam aplicações que necessitam de transcodificação podem usar os AWS SDKs para Java, .NET, Node.js, PHP, Python e Ruby, e a nova AWS Command Line Interface.
Escalabilidade elástica
O Amazon Elastic Transcoder foi desenvolvido para ser escalado sem complicações com a workload de transcodificação de mídia. O Amazon Elastic Transcoder foi arquitetado para processar grandes volumes de arquivos de mídia e arquivos de grande porte. Os pipelines de transcodificação permitem que você realize várias transcodificações paralelamente. O Amazon Elastic Transcoder aproveita outros Amazon Web Services, como o Amazon S3, Amazon EC2, Amazon DynamoDB, Amazon Simple Workflow (SWF) e Amazon Simple Notification Service (SNS) para fornecer escalabilidade e confiabilidade.
Economia
O Amazon Elastic Transcoder usa um modelo de preços baseado na duração do conteúdo em que você paga com base na duração da saída, em minutos, da mídia que está realizando a transcodificação. Por exemplo, se a saída transcodificada do seu vídeo for de 30 minutos de duração, você pagará por 30 minutos de transcodificação. De maneira similar, se você criar um videoclipe de 20 minutos a partir de um arquivo de entrada de 30 minutos, pagará por 20 minutos de transcodificação. Como alternativa, se você estiver vinculando dois arquivos de entrada de 5 minutos para criar um único arquivo de saída de 10 minutos, serão cobrados 10 minutos de transcodificação. Com o Amazon Elastic Transcoder, não há volumes mínimos de transcodificação, compromissos mensais ou contratos em longo prazo.
Gerenciado
O Amazon Elastic Transcoder permite que você se concentre em seu conteúdo e não no gerenciamento do software de transcodificação, em um ambiente baseado na nuvem distribuído. O serviço cuida da escala e da operação do sistema, bem como gerencia o processo de manutenção dos codecs atualizados. A combinação com nossa API de serviço e SDKs facilita a sua criação de soluções de mídia que usam o Amazon Elastic Transcoder.
Seguro
O seu conteúdo está sob controle: seus ativos estão em seus próprios buckets do Amazon S3, aos quais você nos fornece acesso através de funções do IAM. Isso torna simples ajustá-lo perfeitamente em sua estrutura atual de segurança e identidade, sem perder o controle. Na criação do Amazon Elastic Transcoder, facilitamos o uso de práticas recomendadas de segurança obtidas na criação de outros Amazon Web Services. Para obter mais informações sobre a segurança na AWS, consulte nosso Centro de Segurança da AWS. Para obter mais informações sobre a conformidade, incluindo as práticas recomendadas da MPAA, consulte Conformidade da AWS.
Entrega sem complicações
Ao usar o Amazon Elastic Transcoder, o Amazon S3 e o Amazon CloudFront, é possível armazenar, transcodificar e entregar seu conteúdo. Agora, ao definir as permissões do S3 para a distribuição do CloudFront no Amazon Elastic Transcoder, basta um processo simples de uma etapa para transcodificar o conteúdo com o Amazon Elastic Transcoder e entregar diversos vídeos como saída por meio de download progressivo ou de streaming com taxa de bits adaptável (HLS, Smooth ou MPEG- DASH) com o CloudFront.
Integração com a AWS
O Amazon Elastic Transcoder fornece um importante bloco de criação de mídia para o desenvolvimento de soluções de mídia completas na AWS. Por exemplo, você pode usar o Amazon Glacier para armazenar o conteúdo mestre, o Amazon Elastic Transcoder para transcodificar representações para distribuições armazenadas no Amazon S3, fazer streaming dessas representações em grande escala usando o Amazon CloudFront e monitorar a saúde do seu fluxo de trabalho de transcodificação usando o CloudWatch.

### Amazon Interactive Video Service
Crie experiências de streaming ao vivo e vídeo interativo empolgantes

O que é o Amazon IVS?
O Amazon Interactive Video Service (Amazon IVS) é uma solução gerenciada de transmissão ao vivo que disponibiliza vídeos de baixa latência ou em tempo real para espectadores em todo o mundo, permitindo criar experiências envolventes ao vivo.

Casos de uso
Crie comunidades com salas de bate-papo
Permita que o seu público interaja adicionando um espaço virtual para transmissão de bate-papo junto com seu conteúdo ao vivo.

Saiba mais sobre o Amazon IVS
Monetização com comércio eletrônico ou leilões
Sincronize elementos de varejo complementares com fluxos de baixa latência ou realize leilões ao vivo com transmissões em tempo real.

Saiba mais sobre comércio eletrônico com fluxos de baixa latência”
Use enquetes para avaliar as opiniões do público
Obtenha feedback instantâneo de espectadores de vídeo com aplicações de pesquisas e votação que usam metadados temporizados.

Saiba mais sobre metadados temporizados »
Organize transmissões colaborativas ao vivo
Crie aplicações que você possa trazer membros do público “ao palco” para contribuir com a conversa ao vivo

### Amazon Kinesis Video Streams
Capture, processe e armazene streams de mídia para reprodução, análises e machine learning

O Amazon Kinesis Video Streams facilita o streaming seguro de vídeos de dispositivos conectados para a AWS, podendo ser usados para análises, machine learning (ML), reprodução e outros processamentos. O Kinesis Video Streams provisiona e escala de maneira elástica e automática toda a infraestrutura necessária para consumir dados de streaming de vídeo de milhões de dispositivos. O serviço oferece armazenamento resiliente, criptografa e indexa dados de vídeo de streams e permite acessar os dados por meio de APIs fáceis de usar. O Kinesis Video Streams permite reproduzir vídeo para visualização ao vivo e sob demanda, bem como criar rapidamente aplicativos que usam visão computadorizada e análises de vídeo por meio da integração com o Amazon Rekognition Video e de bibliotecas de estruturas de ML, como Apache MxNet, TensorFlow e OpenCV. O Kinesis Video Streams também suporta o WebRTC, um projeto de código aberto que permite streaming de mídia em tempo real e interações entre navegadores da web, aplicativos móveis e dispositivos conectados por APIs simples. O Amazon Kinesis Video Streams oferece suporte para ingestão de mídia por meio de uma conexão WebRTC para armazenamento, reprodução e processamento analítico seguros.
Para começar a usar, crie um Kinesis Video Stream com alguns cliques no console de gerenciamento da AWS. Em seguida, instale o SDK do Kinesis Video Streams nos dispositivos e inicie o streaming de mídia para a AWS, onde serão reproduzidos, armazenados e analisados. Com o Kinesis Video Streams, você paga somente pelo que usar. Não há compromissos antecipados nem taxas mínimas.


Apresentação do Amazon Kinesis Video Streams (2:23)
Benefícios
Streaming de vídeo de milhões de dispositivos
O Amazon Kinesis Video Streams fornece SDKs que facilitam o streaming seguro de mídia de dispositivos para a AWS para fins de reprodução, armazenamento, análises, machine learning e outros processamentos. O Kinesis Video Streams pode consumir dados de dispositivos de borda, smartphones, câmeras de segurança, bem como de outras fontes de dados, como RADARs, LIDARs, drones, satélites, câmeras veiculares e sensores de profundidade.
Crie aplicativos com recursos de visão e vídeo em tempo real
Crie facilmente aplicativos com recursos de visão computadorizada em tempo real por meio da integração com o Amazon Rekognition Video, bem como recursos de análises de vídeo em tempo real usando estruturas populares de machine learning de código aberto.
Reproduza fluxos de vídeo ao vivo e gravados
Faça transmissões de mídia ao vivo e gravada com facilidade do Kinesis Video Streams para navegadores ou aplicações móveis com o recurso de HTTP Live Streaming (HLS) do Kinesis.
Extraia imagens para uma reprodução melhorada ou para aplicações de machine learning
O Amazon Kinesis Video Streams oferece APIs e SDKs para ajudar você a extrair imagens de suas transmissões de vídeo. Você pode usar essas imagens em aplicações aprimoradas de reprodução, como miniaturas e busca manual, ou em pipelines de machine learning. O Kinesis Video Streams oferece extração de imagens sob demanda usando APIs ou extração automatizada a partir de etiquetas de metadados em vídeo ingerido.
Crie aplicações com transmissão bidirecional de mídia em tempo real
O Amazon Kinesis Video Streams suporta o projeto de código aberto WebRTC para streaming de mídia bidirecional em tempo real entre navegadores da web, aplicativos móveis e dispositivos conectados. Com o suporte do WebRTC, você pode usar APIs simples para criar aplicativos ricos como chat de vídeo e compartilhamento de dados peer-to-peer compartilhando com uma latência ultrabaixa e comunicação bidirecional entre seu aplicativo e dispositivos conectados.
Seguro
O Amazon Kinesis Video Streams permite controlar o acesso aos streamings usando o AWS Identity and Access Management (IAM). O serviço ajuda a proteger os dados criptografando automaticamente os dados ociosos usando o AWS Key Management Service (KMS) e os dados em trânsito usando o protocolo padrão de mercado Transport Layer Security (TLS).
Armazenamento resiliente e pesquisável
O Amazon Kinesis Video Streams usa o Amazon S3 como datastore subjacente, o que significa que os dados são armazenados com resiliência e confiabilidade. O Kinesis Video Streams permite pesquisar e recuperar rapidamente fragmentos de vídeo de acordo com time stamps gerados pelos dispositivos e pelos serviços.
Sem infraestrutura para gerenciar
O Amazon Kinesis Video Streams gerencia toda a infraestrutura para você. Esqueça as preocupações com configuração, atualizações de software, falhas ou escalabilidade de infraestrutura à medida que o número de streamings e de aplicativos consumidores cresce. O Kinesis Video Streams assume toda a administração e manutenção necessárias para gerenciar os streams, para que você possa dedicar o seu tempo à criação de aplicações inovadoras.
Gravação do Edge e streaming programado na nuvem
O Amazon Kinesis Video Streams oferece uma maneira simples, eficiente e econômica de se conectar a câmeras IP nas instalações do cliente, gravar e armazenar localmente vídeos dessas câmeras e transmitir vídeos para a nuvem em uma programação definida pelo cliente para armazenamento, reprodução e processamento analítico de longo prazo. Para acessar o Amazon Kinesis Video Streams Edge Agent, clique aqui.

Casos de uso

Residência inteligente
Com o Amazon Kinesis Video Streams, você pode fazer facilmente streaming de vídeo e áudio ao vivo de dispositivos residenciais equipados com câmera, como campainhas, monitores de bebês, webcams e sistemas de vigilância residencial para a AWS. Esses streamings podem ser usados para criar diversos aplicativos residenciais inteligentes, da simples reprodução de vídeo até iluminação inteligente, sistemas de controle climático e monitoramento de segurança. Você pode usar os recursos WebRTC para streaming de mídia bidirecional em tempo real e interações para caos de uso como conversar com a pessoa que está tocando a campainha ou controlar remotamente seu robô aspirador com câmera por meio do seu telefone celular.

Exemplo: Interaja com uma campainha com câmera do seu telefone celular

Cidade inteligente
Muitas cidades instalaram grandes números de câmeras em semáforos, estacionamentos, shoppings e praticamente em todos os locais públicos. capturando vídeo 24 horas por dia, 7 dias por semana. Você pode usar o Amazon Kinesis Video Streams para consumir, armazenar e analisar com segurança e economia esse volume massivo de dados de vídeo, a fim de ajudar a resolver problemas de trânsito, combater o crime, responder a emergências e muito mais.
Exemplo: sistema de alerta Amber

Automação industrial
Você pode usar o Amazon Kinesis Video Streams para coletar diversos dados com codificação temporal, como sinais de RADAR e LIDAR, perfis de temperatura e dados detalhados de equipamentos industriais. Esses dados podem ser analisados usando sua estrutura de machine learning favorita, incluindo Apache MxNet, TensorFlow e OpenCV, em casos de uso de automação industrial como manutenção preditiva. Por exemplo, é possível prever a vida útil de uma gaxeta ou de uma válvula e programar antecipadamente a substituição das peças para reduzir o tempo de inatividade e os defeitos em uma linha de fabricação.
Exemplo: manutenção preventiva de equipamentos

### Amazon Nimble Studio
Acelere a criação de conteúdo visual na nuvem
Comece a jornada para a nuvem do seu estúdio acelerando a colaboração
Acelere seu fluxo de trabalho de mídia com base na ingestão de câmeras ou na estação de trabalho do artista
Faça transferências de arquivos grandes com facilidade e rapidez, com um cliente de desktop simples para cada artista
Casos de uso
Ingestão rápida da câmera
Os fluxos de trabalho de mídias geralmente envolvem a transmissão de arquivos de alta resolução e grandes volumes de ativos de mídia, incluindo o upload de ativos da câmera diretamente do aparelho.
Explore a transferência de arquivos e a ingestão »

Crie animação na nuvem
Desenvolva um pipeline de criação de conteúdo que se adapte às suas necessidades, para tudo, desde curtas e comerciais animados até longas-metragens.
Leia sobre animação baseada em nuvem »

Simplifique o arquivamento de ativos
Gerencie facilmente as workloads de arquivamento de ativos dos arquivos de mídia do seu estúdio e elimine a necessidade de armazenamento e entrega de arquivos físicos.

### AWS Elemental MediaConnect
Transporte de vídeo ao vivo seguro e confiável
Obtenha entrega de vídeo ininterrupta e de alta qualidade adicionando uma camada de qualidade de serviço específica sobre a camada de transporte padrão via IP.

Proteja a transmissão de vídeo ao vivo e controle a distribuição usando a criptografia padrão da indústria.

Ganhe resiliência nos níveis de sinal e fluxo e construa fluxos de trabalho sem nenhum ponto de falha.

Economize até 30% ou mais em comparação com um caso de uso típico de distribuição primária via satélite com 70 destinos.

Casos de uso
Gerencie transmissões ao vivo de alto valor
Obtenha métricas críticas de qualidade de vídeo em tempo real, com alertas padrão de transmissão para identificar problemas e manter a confiança de que o vídeo é entregue.

Explore os recursos do AWS Elemental MediaConnect »
Conecte aplicações de produção remota
Use os fluxos de trabalho da AWS Cloud Digital Interface (CDI) para conectar switchers de produção, mecanismos gráficos e outros componentes executados na nuvem.

Saiba mais sobre o AWS CDI »
Faça a ingestão de conteúdo de forma segura e confiável
Proteja seu vídeo ao vivo usando criptografia padrão do setor para que apenas clientes autorizados possam acessar seu conteúdo.

Explore os protocolos que o AWS Elemental MediaConnect suporta »
Transmita vídeos usando o Zixi SDK
Distribua sinais globalmente e para outras contas da AWS sem a necessidade de uma infraestrutura dedicada ou dispositivos especializados.

Saiba mais sobre como usar o Zixi SDK »

### AWS Elemental MediaConvert
Processe arquivos de vídeo para preparar conteúdo sob demanda para distribuição ou arquivamento
Produza vídeos com saída de alta qualidade com recursos de áudio e vídeo de ampla transmissão.

Envie trabalhos com as configurações de processamento de vídeo desejadas sem gastar recursos no gerenciamento da infraestrutura de transcodificação.

Pague de acordo com a duração do vídeo processado e com os recursos utilizados.

Explicação do MediaConvert
O AWS Elemental MediaConvert transcodifica conteúdo baseado em arquivos para ativos de transmissão em tempo real de forma rápida e confiável. Converta bibliotecas de conteúdo de qualquer tamanho para transmissão e streaming. O MediaConvert combina recursos avançados de vídeo e áudio com uma interface de serviços da Web simples e preço conforme o uso. Com a transcodificação baseada em nuvem, é possível se concentrar em fornecer experiências de mídia envolventes e ter menos preocupações com a manutenção da infraestrutura de processamento de vídeo.

Casos de uso
Gerar clipes de destaques de vídeo
Reúna insights com modelos de inteligência artificial (IA) e machine learning (ML) para gerar clipes relevantes para eventos esportivos.

Saiba mais sobre a criação de destaques de vídeo »
Crie vídeo de alta qualidade independentemente da entrada
Usando a taxa de bits variável definida pela qualidade (QVBR) Auto, defina um nível de qualidade apropriado com base na complexidade do conteúdo e nos parâmetros de codificação, sem intervenção humana.

Saiba mais sobre QVBR »
Forneça ativos de mídia 4K HDR
Prepare vídeos 4K HDR para entrega over-the-top (OTT), criando saídas de taxa de bits adaptáveis ​​HDR e SDR.

Saiba mais sobre o processamento de conteúdo 4K HDR »

### AWS Elemental MediaLive
Codifique vídeo ao vivo para transmissão e streaming para qualquer dispositivo

Produza transmissões ao vivo de alta qualidade com suporte para vídeo avançado e recursos de áudio.

Automatize o provisionamento da infraestrutura de codificação de vídeo, permitindo a implantação de canais ao vivo em minutos.

Gerencie automaticamente os recursos nas diversas zonas de disponibilidade, detecte e resolva os problemas sem interromper os canais ao vivo.

Evite o investimento adiantado na codificação da infraestrutura e pague apenas pelo serviço que usar.

Introdução ao MediaLive
O AWS Elemental MediaLive é um serviço de processamento de vídeo em nível de transmissão baseado em nuvem com a capacidade de implantar canais ao vivo em minutos. O serviço codifica vídeo em tempo real, compactando fontes dinâmicas em fluxos de alta qualidade. O AWS Elemental MediaLive também funciona com outros serviços de mídia da AWS como um conjunto completo de ferramentas para processamento de vídeo confiável e baseado em nuvem, além disso, ele realiza transmissões e eventos ao vivo.

Casos de uso
Envie vídeos em HD ou UHD
Use dispositivos pequenos e portáteis do AWS Elemental Link HD e UHD para transferir vídeo para o AWS Elemental MediaLive para entrega aos espectadores.

Saiba mais sobre os dispositivos do AWS Elemental Link »
Programe ou alterne entradas dinamicamente
Adicione várias entradas de vídeo e alterne usando o recurso de agendamento ou alterne dinamicamente criando ações de comutação de entrada, conforme necessário.

Saiba mais sobre a comutação de entrada »
Implante automaticamente um canal
Crie uma infraestrutura de mídia que gere um canal e faça um loop por meio de um arquivo .mp4 usando o kit de desenvolvimento em nuvem (CDK) da AWS.

Saiba mais sobre a implantação automatizada de canais »

### AWS Elemental MediaStore
Armazene e entregue ativos de vídeo para fluxos de trabalho de mídia de streaming ao vivo

Entregue conteúdo otimizado para workloads de mídia de alta qualidade em larga escala com qualidade de serviço consistente.

Escale automaticamente para que aumentos de carga não prejudiquem a qualidade da experiência de visualização.

Use o AWS Identity and Access Management (IAM) para especificar os controles de acesso granulares.

Por que o MediaStore?
O MediaStore é um armazenamento de origem para seus fluxos de trabalho que foi otimizado para a mídia. Ele oferece a performance, a confiabilidade e a escalabilidade necessárias para a transmissão de conteúdos de vídeos ao vivo da nuvem. Projetado especificamente para aplicações de mídia, o serviço grava pequenos segmentos de vídeo no armazenamento e produz arquivos atualizados, bem como realiza a escalabilidade conforme a demanda, à medida que seu público aumenta, e reduz a latência ao mínimo absoluto.

Casos de uso
Acelere a ingestão de mídia
Envie conteúdo de vídeo de qualquer lugar e ingira-o em um contêiner do AWS Elemental MediaStore por meio da distribuição do Amazon CloudFront.

Saiba mais sobre como acelerar a ingestão de conteúdo »
Crie streams de baixa latência
Use a codificação em partes para fornecer vídeo de baixa latência do AWS Elemental Live com alta qualidade de imagem e integração de gerenciamento de direitos digitais (DRM).

Saiba mais sobre a codificação em partes »
Crie uma plataforma de streaming
Forneça vídeo ao vivo para serviços de streaming com baixa latência, especialmente quando o conteúdo é carregado em uma plataforma.

Saiba mais sobre a criação de plataformas de streaming »

### AWS Elemental MediaTailor
Montagem de canais lineares e serviço personalizado de inserção de anúncios

Crie transmissões ao vivo com baixo custo de execução usando o conteúdo codificado existente.

Turbine o engajamento da audiência com a entrega de conteúdo de programa relevante e anúncios personalizados.

Ofereça aos espectadores uma experiência de visualização sem interrupções, como na TV, sem atrasos entre o conteúdo do programa e intervalos para anúncios.

Otimize as oportunidades de monetização com anúncios personalizados e canais lineares montados.

Como funciona
O AWS Elemental MediaTailor é um serviço de montagem de canais e inserção de anúncios personalizado destinado a provedores de vídeo para criar canais lineares over-the-top (OTT) usando conteúdo de vídeo existente. O serviço permite monetizar esses canais, ou outras transmissões ao vivo, com publicidade personalizada.


Casos de uso
Lance canais lineares
Use uma biblioteca VOD para executar rapidamente um canal ao vivo de maneira econômica com o Channel Assembly.

Saiba mais sobre a criação de canais lineares virtuais »
Receba relatórios precisos de métricas de anúncios
Inicie anúncios personalizados e obtenha métricas precisas de visualização de anúncios sem perder receita com dados ausentes ou impressões perdidas.

Saiba mais sobre como reportar dados de rastreamento de anúncios »
Combine VOD e conteúdo ao vivo para streams
Agende VOD e conteúdo de vídeo ao vivo com anúncios personalizados em novos fluxos distribuídos entre plataformas.

Saiba mais sobre a implantação de canais OTT lineares virtuais »

### AWS Thinkbox Deadline 10
Gerenciamento de renderização computacional escalável e flexível

Sincronize automaticamente arquivos de ativos on-premises com o Amazon Simple Storage Service (S3), garantindo a disponibilidade na nuvem.
Sincronize com servidores locais, gerencie transferências de dados antes do início da renderização e marque contas e instâncias para alocação de faturas.

Compre licenças de software com base no uso, traga suas próprias licenças ou use uma combinação de ambas para criar conteúdo digital de terceiros.
Aproveite as instâncias Spot do Amazon Elastic Compute Cloud (EC2) para economizar até 90% em comparação com preços sob demanda.

Casos de uso
Crie parques de renderização escaláveis e flexíveis
Gere um parque de renderização híbrido ou baseado em nuvem e escale para milhares de núcleos em minutos com o Portal da AWS.
Explore o trabalho com o Portal da AWS »
Personalize seu parque de renderização
Crie, personalize e implante parques de renderização com o Render Farm Deployment Kit (RFDK) usando linguagens de programação conhecidas, como o Python.
Saiba mais sobre o RFDK »
Divida quadros grandes
Use a ferramenta Jigsaw para renderizar imagens de altíssima resolução com mais rapidez, distribuindo-as em várias máquinas.
Saiba mais sobre o Jigsaw »

Automatize tarefas típicas pós-renderização
Crie e processe sistematicamente vídeos, miniaturas e outros resultados do QuickTime em um pipeline de renderização, liberando tempo para os usuários.

_________________________________________________________________________________________________



