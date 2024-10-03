
***

## ◊ ► Métrica Pontos por Casos de Uso - PUC ◄ ◊

![Casos de Uso - PUC](https://github.com/LorenaCardosoSanches/Projeto-EconomizA.i/blob/main/Img/Casos%20de%20Uso%20-%20PUC/EconomizA.I-Casos%20de%20Uso%20Gest%C3%A3o.jpg)


***

![Métricas por Pontos](https://github.com/LorenaCardosoSanches/Projeto-EconomizA.i/blob/main/Img/Casos%20de%20Uso%20-%20PUC/M%C3%A9tricas%20por%20Pontos.png)


***

<table>
  <thead>
    <tr>
      <th colspan="2">UC 1 - Inserir Receitas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipo de interação</td>
      <td>Valor inserido pelo usuário com os dados da receita.</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>O valor da receita não pode ser negativo.</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Receita (atributos: tipo, valor).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>Criação de um novo registro de receita no sistema e salvando no banco de dados.</td>
    </tr>
  </tbody>
</table>


***


<table>
  <thead>
    <tr>
      <th colspan="2">UC 2 - Inserir Despesas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipo de interação</td>
      <td>Valor inserido pelo usuário com os dados das despesas (categoria).</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>As despesas devem estar categorizadas (alimentação, transporte, lazer, etc).</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Despesa (atributos: valor, data, categoria).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>Criação de um novo registro de despesa no sistema e salvando no banco de dados.</td>
    </tr>
  </tbody>
</table>


***

<table>
  <thead>
    <tr>
      <th colspan="2">UC 3 - Gerar Relatório</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipo de interação</td>
      <td>O relatório será gerado automaticamente pela IA.</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>O relatório deve incluir receitas, despesas e o saldo do período especificado.
      <br>O relatório deve ser gerado a cada 30 dias, dando preferência ao último dia do mês.</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Relatório, Receita, Despesa (atributos: receitas totais, despesas totais, saldo).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>Consulta ao banco de dados para recuperar e processar as receitas e despesas, gerando um relatório formatado que pode ser exibido ou exportado.</td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th colspan="2">UC 4 - Acessar Relatório</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipo de interação</td>
      <td>O usuário visualiza os relatórios previamente gerados através de um painel de visualização.</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>O usuário pode visualizar relatórios de diferentes períodos.
      <br>A exibição deve permitir navegação e comparação de diferentes relatórios.</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Relatório (gerado anteriormente ou visualizado na hora).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>Visualização de dados pré-existentes no sistema, com possível navegação ou exportação do relatório.</td>
    </tr>
  </tbody>
</table>

***

<table>
  <thead>
    <tr>
      <th colspan="2">UC 5 - Realizar Simulação</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipo de interação</td>
      <td>O usuário insere dados sobre o investimento que deseja simular (valor a ser investido, tipos de ativos, prazo) e o sistema faz a simulação usando informações obtidas de uma API do mercado financeiro.</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>O sistema deve consultar uma API de dados financeiros em tempo real para obter preços, taxas de retorno e outras informações relevantes.
      <br>A simulação deve incluir possíveis cenários de variação (conservador, moderado, agressivo) com base em dados históricos ou projeções de mercado.
      <br>Informar ao usuário os riscos envolvidos nas diferentes opções de investimento.</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Investimento: (atributos: tipo de ativo, valor, prazo, retorno simulado).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>O sistema faz chamadas a uma API externa para buscar os preços e históricos dos ativos financeiros em tempo real.
      <br>Realiza cálculos de projeção de retorno com base no valor investido e nas condições de mercado (riscos, variação).
      <br>Apresenta os resultados da simulação ao usuário, incluindo gráficos e indicadores financeiros, sem alterar os dados reais do usuário no sistema.</td>
    </tr>
  </tbody>
</table>

***

***

***

## ◊ ► Custos - PUC ◄ ◊

<table>
  <tbody>
    <tr>
      <td>Total de PUCs</td>
      <td>3,88 + 3,88 + 2,77+ 4,44 + 6,11 = 21,08 PUCs.</td>
    </tr>
    <tr>
      <td>Regras de Negócio</td>
      <td>O valor da receita não pode ser negativo.</td>
    </tr>
    <tr>
      <td>Entidades</td>
      <td>Receita (atributos: tipo, valor).</td>
    </tr>
    <tr>
      <td>Tipo de manipulação</td>
      <td>Criação de um novo registro de receita no sistema e salvando no banco de dados.</td>
    </tr>
  </tbody>
</table>