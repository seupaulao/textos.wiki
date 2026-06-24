## SDKs
Com as bibliotecas de SDKs do Mercado Pago você pode reduzir o tempo de integração client-side e server-side.

Client-side
Com o MercadoPago.js ou o SDK de React instalado, você consegue fazer chamadas para o token de cartões e utilizar várias outras funcionalidades na integração.


### Server-side

Ao utilizar nossos SDKs de backend, você ganha acesso facilitado às funcionalidades server-side das nossas soluções. Isso permite criar e consultar o status de diferentes transações, integrar pagamentos via cartão e outros métodos, além de realizar reembolsos ou estornos.

Vantagens
Nossos SDKs são projetados para simplificar sua interação com as APIs do Mercado Pago. Sua utilização não é obrigatória, mas é fortemente recomendada visto que diminui o esforço de desenvolvimento, por proporcionar diversas vantagens, como:
Mais eficiência e redução de custos
Redução de custos ao adotar uma ferramenta pronta para usar e homologada pelo Mercado Pago.
Instalação otimizada
Nossa solução de fácil instalação se conecta a sistemas de gestão de pacotes como Composer, Gradle, Maven e NPM, agilizando a integração ao seu projeto e poupando tempo de desenvolvimento.
Construção de Requisições Simplificada
Reduza a complexidade das suas requisições com nossa ferramenta intuitiva, otimizando o desenvolvimento e permitindo uma implementação eficaz e sem erros.
Segurança de dados
Fortaleça a segurança dos dados com nossa solução, que utiliza as melhores práticas de segurança para proteger as informações no envio e recebimento de dados.

### SDK JS - ES Module
A versão 2 do SDK client-side tem funções baseadas em Promises e traz uma interface com o desenvolvedor renovada e apresenta melhor tratamento de erros.

Prevenção de fraudes
Esta versão possui uma funcionalidade que, com base na análise comportamental do comprador, identifica se uma transação é fraudulenta ou suspeita. Essa análise tem como objetivo melhorar a aprovação dos pagamentos. Você pode desabilitar esta funcionalidade caso queira. Veja nossa [referência técnica](https://github.com/mercadopago/sdk-js#api).

Para instalar o SDK de frontend, inclua o MercadoPago.js no HTML da sua aplicação ou instale o pacote no npm conforme o código abaixo.

<body>
  <script src="https://sdk.mercadopago.com/js/v2"></script>
</body>

Em seguida, adicione a Public key da conta que está sendo integrada para que seja possível identificá-la ao conectar com o Mercado Pago. Saiba mais sobre a Public key em Credenciais.

<script>
  const mp = new MercadoPago("YOUR_PUBLIC_KEY");
</script>


### SDK JS - React

Nossa SDK de React é compatível com o padrão mais atualizado de desenvolvimento web, além de oferecer funções e componentes que permitem uma integração mais simplificada com Mercado Pago.

Para utilizar o SDK de React, realize a instalação via npm utilizando o código abaixo.

npm install @mercadopago/sdk-react

Em seguida, adicione a public-key da conta que está sendo integrada para que seja possível identificá-la ao conectar com o Mercado Pago.

`Veja Credenciais para mais detalhes sobre a public key.`

import { initMercadoPago } from '@mercadopago/sdk-react'
initMercadoPago('YOUR_PUBLIC_KEY');

Ao finalizar a instalação da SDK, é possível utilizar os seguintes módulos para criação do Checkout.



### Credenciais