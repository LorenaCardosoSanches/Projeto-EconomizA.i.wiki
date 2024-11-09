## Justificativa da Escolha do Projeto

Nosso projeto é necessário devido à carência de educação financeira no Brasil, que resulta em altas taxas de endividamento e pouca preparação para o planejamento econômico, como pode ser observado na reportagem da CNN Brasil. A escolha foi desenvolver um aplicativo, com integração de IA, para preencher essa lacuna, fornecendo orientações personalizadas para jovens e adultos, auxiliando no controle de gastos, compreensão do mercado financeiro e planejamento de investimentos. A longo prazo, o objetivo é capacitar os usuários a gerarem e gerirem patrimônio de forma consciente, promovendo uma vida financeira mais equilibrada.

[Notícia Escolhida Para Ideia do Projeto](https://www.cnnbrasil.com.br/economia/financas/educacao-financeira-na-infancia-entenda-qual-a-importancia-e-como-promover/)


***


## Pesquisa de Reuso

Para garantir um desenvolvimento eficiente e de alta qualidade em nosso projeto de aplicativo de finanças, adotaremos práticas de reuso de software que oferecem vantagens significativas. O reuso de software ocorre em diferentes níveis, como aplicações, componentes e bibliotecas, sendo essencial para acelerar o desenvolvimento, reduzir custos e minimizar riscos, além de aumentar a confiança no produto final.

### Níveis de Reuso e Técnicas de Reúso:

No contexto do nosso projeto, utilizaremos o reuso de componentes, como a Alpha Vantage API. Esta API se enquadra no reuso de componentes ao fornecer acesso a uma ampla gama de dados financeiros, incluindo preços de ações, informações detalhadas sobre empresas e históricos de mercado, sem a necessidade de desenvolver essas funcionalidades do zero. A precisão e robustez dessa API são amplamente reconhecidas no mercado, o que nos permite oferecer um serviço que combina agilidade de desenvolvimento com qualidade e confiabilidade nas informações financeiras disponibilizadas.

Além disso, aplicaremos o reuso de sistemas de aplicação por meio do framework Flutter para a criação da interface e organização do aplicativo. O Flutter permite o desenvolvimento de interfaces de usuário para várias plataformas a partir de uma única base de código, promovendo maior eficiência e consistência no design.  

No reuso de bibliotecas utilizaremos a Material Library, que oferece uma vasta gama de widgets e componentes prontos para uso. Adicionalmente, o plugin HTTP será empregado para realizar requisições de rede e gerenciar a comunicação com APIs externas, permitindo que integremos dados financeiros e outras informações essenciais.

Como parte do reuso de componentes (subsistemas), implementaremos o MySQL como nosso banco de dados principal. O MySQL é uma solução madura e amplamente utilizada, oferecendo confiabilidade, segurança e escalabilidade. Ao adotar esse banco de dados, conseguimos focar no desenvolvimento de funcionalidades inovadoras sem precisar gerenciar uma infraestrutura complexa, garantindo uma estrutura sólida para o armazenamento e processamento de dados financeiros.

Além dessas estratégias, o projeto também adota abordagens da Linha de Produto de Software (LPS), permitindo o desenvolvimento de múltiplas variações do aplicativo com base em um núcleo comum de funcionalidades. A Engenharia de Software Orientada a Serviço também desempenha um papel fundamental ao facilitar a integração e reutilização de serviços de terceiros, como APIs e sistemas de banco de dados, promovendo maior flexibilidade e modularidade no design e implementação do nosso aplicativo.


Página oficial da plataforma Alpha Vantage: https://www.alphavantage.co/

Página oficial do Flutter: https://api.flutter.dev/index.html

Página oficial da biblioteca Material Library: https://api.flutter.dev/flutter/material/material-library.html

Página oficial da biblioteca HTTP: https://pub.dev/packages/http

Página oficial do banco de dados MySQL: https://www.mysql.com/
