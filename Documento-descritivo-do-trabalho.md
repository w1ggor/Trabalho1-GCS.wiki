# Gerenciamento de Configuração de Software

Prof. Daniel Callegari, 2023 / 2

# Trabalho 1 – Prática com Git em Times

O trabalho consiste em observar os requisitos do trabalho, implementar uma solução seguindo os conceitos
vistos em aula e produzir um relatório final.

O trabalho deverá ser realizado em times compostos por 7 a 10 membros. Cópias ou tentativas de fraude
resultarão em nota zero para todos os envolvidos.

[[Data de entrega: 29/09/2023]]

## Atividades

Cada time deverá:

1. Cada grupo deve criar um único repositório no GitHub. O repositório deve ser público e seu
    endereço deve ser copiado para o relatório.
2. Definir e descrever claramente o seu processo de _branching_ (fluxo de trabalho), com base em
    um dos fluxos estudados.
3. Descrever as regras do fluxo de trabalho no relatório e segui-las ao longo da implementação.

>   a. O professor verificará a participação de cada membro do grupo através do log do git no
>       repositório do time. Cada aluno deverá participar de pelo menos duas _features_ ou
>       correções de _bug_ , com uma contribuição substancial.
>
>   b. As submissões ao repositório no GitHub deverão ocorrer via _Pull Requests_.
>
>   c. Os movimentos no repositório deverão acontecer até no máximo a data de entrega.
>       Serão desconsiderados os trabalhos que tiverem movimentos depois da data de entrega.

4. Escrever o software a partir do repositório inicial criado de acordo com os requisitos e com o
    fluxo de trabalho definido pelo time.
5. Entregar um relatório via Moodle até a data limite. O relatório deverá conter:

>    a. Folha de rosto com nomes completos dos componentes do time e seus nomes de
>       usuário no GitHub.
>
>    b. Link para o repositório público no GitHub.
>
>    c. Descrição clara do fluxo de trabalho adotado (pode ser uma variação dos fluxos vistos
>      em aula, adaptado pelo time).
>
>    d. Demonstração de que o time seguiu o fluxo definido. Deve conter capturas de tela e
>       descrições que deixem isto claro. (sugere-se capturar o Network graph do GitHub:
>       Insights/Network)
>
>    e. Tabela com os nomes dos componentes do grupo e suas contribuições (ex. links para
>       commits ou pull-requests registrados no GitHub).
>
>    f. Conclusão do grupo contendo reflexões sobre as dificuldades encontradas, como foram
>       superadas e quais as lições aprendidas. A conclusão deverá conter uma nota de
>       autoavaliação do grupo (0,0 a 10,0)
>

## Critérios de Avaliação

Avaliação: 30% da nota é resultado da contribuição individual e 70% da nota advém do resultado do grupo.
Cada aluno deverá garantir que seu nome/usuário conste (em bom número de ocorrências) nos _commits_ e
_linhas de código_ do histórico do git, confirmando a sua participação no processo de desenvolvimento,
seguindo o fluxo de trabalho definido pelo grupo.

_Dica: utilize o comando abaixo para uma métrica básica por usuário:_

```
git shortlog -s -n --all --no-merges
```

![image](https://github.com/w1ggor/Trabalho1-GCS/assets/69217585/57450e21-5432-4494-83e9-de886d151afc)


## Requisitos Gerais

1. Deseja-se um **sistema para gerência de custos dos departamentos de uma empresa**.
2. O sistema deverá ser implementado em **Java Console** /ou/ **Web Puro** (apenas
    HTML+CSS+Javascript). Não utilizar frameworks ou outras dependências. A ideia é ter a base de
    código o mais simples possível. Cuidar para que **todos** os membros do time conheçam a(s)
    linguagem(s) escolhida(s).
3. Não implementar um mecanismo de persistência de dados. O sistema deverá manter dados
    apenas em memória durante a execução.
4. Não implementar um mecanismo de login. No entanto, deverá ser possível identificar/alterar o
    usuário/funcionário que está usando o sistema no momento.
5. O sistema deverá iniciar com dados já preenchidos (em bom número e de boa qualidade), de
    forma a facilitar os testes.


## Detalhamento

A empresa possui diversos funcionários e departamentos. Um departamento tem diversos funcionários, mas
um funcionário pertence a apenas um departamento. Deseja-se manter um registro de todos os custos
gerados pela empresa. Um registro de custo é inserido pelo funcionário atualmente logado no sistema, e
todo registro de custo deve ter uma categoria e estar associado a um dos departamentos da empresa.
Deseja-se poder consultar informações sobre os custos já registrados e também exibir um painel geral de
estatísticas.

## Funcionalidades desejadas


1) O sistema deverá permitir escolher de uma lista qual o funcionário que está usando o sistema
naquele momento (facilitando para não precisar implementar mecanismos de login).
2) O sistema deverá permitir incluir um novo funcionário, indicando matrícula, nome e o departamento
em que está associado.
3) O sistema deverá vir com departamentos previamente cadastrados. Por exemplo: RH, Compras,
Vendas, Expedição, Engenharia, Produção etc.
4) O sistema deverá permitir que o funcionário atualmente logado possa incluir um novo registro de
custo. Cada registro de custo deverá conter:

> a) o valor do custo
>
> b) a descrição do custo
>
> c) a data do custo
>
> d) a categoria do custo (aquisição de bens, manutenção de bens, outros serviços)
>
> e) e o departamento ao qual o custo foi vinculado.

```
Exemplo: “aquisição de impressora colorida, R$ 980,00, 20/05/2023, para o depto de Vendas.”
```
5) O sistema deverá permitir pesquisar registros de custo pela descrição (Ex. pesquisar por
“impressora”), pela categoria, pela data ou pelo departamento. A listagem deverá ocorrer do mais
recente ao mais antigo. Todos os detalhes dos registros de custo deverão ser exibidos.
6) O sistema deverá permitir excluir apenas o registro de custo mais recente. O sistema deverá impedir
a exclusão de quaisquer outros registros mais antigos.
7) O sistema deverá permitir ao usuário visualizar um painel com os seguintes dados:

>  a) o funcionário atualmente logado
>
>  b) o valor total dos custos do mês atual
>
>  c) o valor total dos custos dos últimos 3 meses, por departamento
>
>  d) os 3 funcionários com a maior soma de custos registrados.

8) Duas funcionalidades a mais, à escolha do grupo.

Bom trabalho!

