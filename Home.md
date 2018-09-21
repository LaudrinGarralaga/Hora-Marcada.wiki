![logo](https://poa.tchelinux.org/images/senac.png)

# **Hora Marcada - Aplicativo e sistema _web_ para locação de uma quadra esportiva** 

### **Desenvolvedor do Projeto:**

- Láudrin Rei Garralaga

#### **Orientador: Dr. Edécio Fernando Iepsen** 

### **E-mail para contato:**

- laudrin.garralaga@outlook.com

### **Introdução**

Os espaços destinados a prática de esportes, na grande maioria utiliza o telefone para a reserva de horários, nos dias atuais esse método torna-se pouco ágil, visto que: é necessário que seja feito o contato direto entre duas pessoas, atendente e cliente, sendo que em muitos casos o atendente não tem de forma clara e ampla os horários disponíveis, além disso, também podemos citar o fator econômico já que o cliente precisa realizar uma ligação, esta ligação gera custo ao mesmo. 

Este método utilizado por uma grande parcela dos espaços esportivos, torna-se também ultrapassado devido as inúmeras tecnologias já existentes que podem ser utilizadas para facilitar tanto a vida dos clientes quanto a vida dos proprietários destes espaços, oferecendo aos mesmo uma maior agilidade e controle sobre suas reservas. Pensando em atender a uma quadra de esportes que ainda utiliza os métodos já citados, decidiu-se desenvolver o Hora Marcada que irá suprir a demanda e oferecerá novas opções para o cliente ter um maior controle sobre suas reservas. 

### **Motivação/Justificativa**

Ao verificar a necessidade de modernização e pensando em agilizar o atendimento de uma quadra esportiva, visto que a mesma ainda utiliza métodos pouco ágeis de atendimento e registro de suas reservas, como o telefone para contato com seus clientes e uma agenda para a organização de suas reservas, pensou-se em desenvolver um aplicativo e um sistema, visando oferecer um outro método para que seus usuários possam realizar o agendamento de um horário de forma prática e sem custos financeiros.

### **Referencial teórico**

Nesta seção serão apresentadas as pesquisas realizadas e utilizadas como referências para o desenvolvimento do projeto.

* Mercado

O Brasil é uma nação apaixonada pelo futebol, segundo dados do (IBOPE, 2013), 77% dos brasileiras tem o futebol como sua maior paixão na área esportiva. O Brasil segundo (IBGE, 2016), conta com um total de 3.496 quadras esportivas, estes dados mostram o grande mercado esportivo e as inúmeras possibilidades que o aplicativo Hora Marcada tem para crescer caso tenha um bom aceitamento inicial. 

* Sistemas de informação gerencial

Segundo (Martinez, 2018), sistemas de Informação Gerencial (SIG) são sistemas ou processos que fornecem as informações necessárias para gerenciar com eficácia as organizações. Um SIG gera dados que ajudam na tomada de decisões administrativas, fazendo com que organizações consigam atingir suas metas. Um sistema de informação gerencial pode incluir diversos _software_ que iram auxiliar uma organização na hora de decidir quais passos iram ser tomados, podemos citar como exemplo sistemas de auxilo um _software_ de exibirá relatórios programados contendo dados de vendas diários, semanais ou demonstrativos financeiros mensais.

* Android

Segundo (Glauber, 2015), atualmente a plataforma Android é líder absoluta no mercado de dispositivos móveis, presente em mais de um bilhão de dispositivos, principalmente em _Smartphone_ e _tablets_, o Android também pode ser encontrado em muitos outros dispositivos, como automóveis, TV's, relógios etc.

### **Sistemas similares**

Foi feita uma pesquisa na loja de aplicativos da Google afim de encontrar aplicativos que tenham um propósito semelhante, ao término da pesquisa não foram encontrados sistemas com as mesmas funcionalidades do aplicativo Hora Marcada, apenas _software_ semelhantes tais como o Peladeiros, Boleiros e Bola na rede agendamento.

- Peladeiros: O aplicativo (Peladeiros, 2018), Figura 1.a e Figura 1.b, é um _software_ de para organizar uma partida de futebol nele podemos organizar os times, monitorar o tempo da partida, ver estatísticas, cadastrar jogadores e convidar amigos via _Email_ e SMS.

![tela jogos](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/foto.png)

<p align="center">Figura 1.a - Tela de jogos aplicativo Peladeiros Figura 1.b - Tela de criação de jogos do aplicativo Peladeiros</p> 

- Boleiros: O aplicativo (Boleiros, 2018), Figura 2.a e 2.b, tem a funcionalidade de criar grupos para organizar as partidas, nele é possível criarmos partidas, cadastrar jogadores, convidar jogadores por Email e editar os atletas.

![tela jogos](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/foto2.png)
<p align="center">Figura 2.a - Tela de login aplicativo Boleiros Figura 2.b - Tela de jogos do aplicativo Boleiros</p> 

- Bola na rede agendamento: O Bola na rede agendamentos (Bola na Rede, 2018), Figura 3, é uma plataforma _web_ utilizado pelo centro esportivo Bola na rede, nele é possível realizar agendamento das quadras que o centro de esportes dispõem, o agendamento é feito após o cadastro no site.

![tela bola na rede](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Captura%20de%20Tela%20(11).png)
<p align="center">Figura 3 - Tela de disponibilidade do site Bola na rede</p> 

### **Comparativo**

A Tabela 1 representa um comparativo realizado entre os sistemas em relação  as  principais funcionalidades disponíveis  entre as aplicações, como criação de grupos de jogo, buscar locais disponíveis, agendamento _online_, convidar amigo e um sistema para o local administrar suas quadras e horários disponíveis.

|  Sistemas  | Plataforma | Cr. de grupos | Buscar locais | Agendamento |Convidar amigo| Admin |
|:----------:|:----------:|:-------------:|:-------------:|:-----------:|:------------:|:-----:|
|Hora Marcada|Android/Web |     Não       |      Não      |      Sim    |      Sim     |  Sim  |
|Peladeiros  |Android/web |     Sim       |      Não      |      Não    |      Sim     |  Não  |      
|Boleiros    |Android/web |     Sim       |      Não      |      Não    |      Sim     |  Não  | 
|Bola na rede|Web         |     Não       |      Não      |      Sim    |      Não     |  Sim  | 
<p align="center">Tabela 1. Comparativo entre sistemas</p> 


### **Tecnologias utilizadas**

A seguir, são apresentadas as ferramentas utilizada no projeto.

- PHP: Segundo (PHP, 2018), o PHP é uma linguagem de _script open source_ de uso geral, muito utilizada, e especialmente adequada para o desenvolvimento _web_ e que pode ser embutida dentro do HTML.

- Laravel: Segundo (Stauffer, 2017), o Laravel é um _framework_ PHP poderoso e flexível. Ele tem uma comunidade próspera e um amplo ecossistema de ferramenta e, como resultado, está crescendo em apelo e alcance.

- Java/Android: Segundo (Barros, 2015) Android é o sistema operacional móvel do Google. Presente em múltiplos aparelhos, é a plataforma _mobile_ mais popular do mundo. É conhecido por ser baseado no núcleo do Linux, ter um código aberto e uma série de possibilidades de personalização.

- MySQL: Segundo (Oracle, 2018), o MySQL é o banco de dados de código aberto mais conhecido no mundo. Com comprovado desempenho, confiabilidade e facilidade de uso, o MySQL tornou-se a principal opção de banco de dados para aplicativos baseados na _web_, usado por propriedades da _web_ de alto perfil, incluindo Facebook, Twitter, YouTube e todos os cinco _sites_ principais. Além disso, é uma opção extremamente popular como banco de dados integrado, distribuído por milhares de ISVs e OEMs.

### **Objetivo geral**

Desenvolver um aplicativo capaz de realizar a locação de uma quadra esportiva, permitindo que o locatário possa convidar seus amigos através do mesmo.

### **Objetivos específicos**

A seguir são descritos os objetivos específicos do projeto:

* Estudar as linguagens e tecnologias do sistema. 
* Realizar o levantamento de requisitos.
* Desenvolver diagrama de caso de uso.
* Projetar e implementar banco de dados.
* Desenvolver rotina de cadastro no sistema _web_.
* Desenvolver rotina de cadastro no aplicativo.
* Desenvolver relatório e gráficos gerenciais.
* Desenvolver _Web Services_ do sistema.
* Realizar testes e correções.
* Hospedar sistema.

### **Requisitos funcionais**
A seguir, os requisitos funcionais que foram definidos para o desenvolvimento do sistema.

* [RF 01] Locar um horário na quadra.

* [RF 02] Alterar um horário.

* [RF 03] Cancelar um horário.

* [RF 04] Convidar amigos.

* [RF 05] Receber _feedback_ do convite.

* [RF 06] Listar horários reservados.

* [RF 07] Pesquisar por horários reservados.

* [RF 08] Selecionar opções de locação (Ex: quadra + bola, quadra + colete, quadra + churrasqueira e etc...).

* [RF 09] Cadastrar opcionais.

* [RF 10] Cadastrar horários.

* [RF 11] Locar um horário permanente na quadra.

* [RF 12] _Login_ por redes sociais.

* [RF 13] Sistema de bonificação para o cliente.

* [RF 13] Cadastro de quadras.

### **Requisitos não funcionais**
A seguir, os requisitos não funcionais que foram definidos para o desenvolvimento do sistema. 

* [RNF 01] Validação de formulários.

* [RNF 02] Bloquear acesso em páginas especificas sem autenticação do usuário.

* [RNF 03] O banco de dados deverá possuir _flags_ em determinadas tabelas a fim de evitar perda de integridade dos dados.

* [RNF 04] A senha do administrador deve ser criptografada.

* [RNF 05] O aplicativo deverá ter um mecanismo de segurança contra ataques.

### **Diagrama de caso de uso** 
A seguir, o diagrama representando as atividade de cada tipo de usuário dentro do sistema 

O Diagrama de Casos de Uso (Figura 4), tem o objetivo de auxiliar a comunicação entre os analistas e o cliente, ele descreve um cenário que mostra as funcionalidades do sistema do ponto de vista do usuário. Já o cliente deve ver no diagrama de Casos de Uso as principais funcionalidades de seu sistema.
 
![diagrama de caso de uso](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Diagrama%20Caso%20de%20Uso.png)

<p align="center">
Figura 4 - Diagrama de Casos de Uso
</p>

### **Diagrama ER** 
A seguir, o diagrama representando a estrutura do banco de dados do sistema 

O Modelo Entidade Relacionamento ou Diagrama ER (Figura 5), é um modelo conceitual utilizado para descrever as entidades, mostrando suas características e o relacionam que existe entre elas.

![Diagrama ER]https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/diagramaER.png)

<p align="center">
Figura 5 - Diagrama entidade-relacionamento
</p> 

 ### **Cronograma** 
A seguir, o cronograma mostrando o progresso do desenvolvimento.

|              Atividades                      | mar. | abr. | mai. | jun. | jul. | ago. | set. | out. | nov. | dez. |
|:--------------------------------------------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|Estudar as Linguagens e Tecnologias do Sistema|**O** |**O** |      |      |      |      |      |      |      |      |
|Realizar o Levantamento de Requisitos         |**O** |**O** |      |      |      |      |      |      |      |      |
|Desenvolver Diagrama de Caso de Uso           |      |      |**O** |      |      |      |      |      |      |      |
|Projetar e Implementar Banco de Dados         |      |      |**O** |**O** |      |      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Sistema Web |      |      |      |**O** |**O** |      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Aplicativo  |      |      |      |      |      |**O** |**X** |      |      |      |
|Desenvolver Relatório e Gráficos Gerenciais   |      |      |      |      |      |      |      |**++**|**++**|      |
|Desenvolver _Web Services_ do Sistema         |      |      |      |      |      |      |**X** |**++**|      |      |
|Realizar Testes e Correções                   |      |      |      |      |      |      |      |      |**++**|**++**|
|Hospedar Sistema                              |      |      |      |      |      |      |      |      |      |**++**|
|Escrever o Artigo                             |      |      |      |      |      |**O** |**X** |**++**|**++**|**++**|


|Legendas                  |       |
|:------------------------:|:-----:|
|  Em andamento            | **x** |
|  Concluído               | **O** |
|  Atrasado                | **<** |
|  A ser Desenvolvido      | **++**|

### **Referências**

Alto Desempenho, Confiável e Fácil de Usar (2018). Disponível em: <https://www.oracle.com/br/mysql/index.html>. Acesso em: 22/06/2018.

Bola na rede agendamento (2018). Disponível em: http://www.ginasiobolanarede.com.br/site/content/agendamento. Acesso em: 20/06/2018.

Boleiros (2018). Disponível em: https://play.google.com/store/apps/details?id=br.com.boleiros. Acesso em: 20/06/2018.

Conheça o Android, o sistema operacional móvel do Google (2015). Disponível em: <http://www.techtudo.com.br/tudo-sobre/android.html>. Acesso em: 22/06/2018.

Donwload (2018). Disponível em: https://www.ibge.gov.br/estatisticas-novoportal/downloads-estatisticas.html. Acesso em: 25/06/2018.

Glauber, Nelson. Dominando o Android: Do básico ao avançado/ Nelson Glauber.- São Paulo: Novatec, 2015.

Futebol é a maior paixão dos brasileiros (2013). Disponível em: http://www.ibopeinteligencia.com/noticias-e-pesquisas/futebol-e-a-maior-paixao-dos-brasileiros/. Acesso em: 25/06/2018.

O que é o PHP? (2018). Disponível em: <http://php.net/manual/pt_BR/intro-whatis.php>. Acesso em: 22/06/2018.

Peladeiros (2018). Disponível em: https://play.google.com/store/apps/details?id=br.com.peladeirospro. Acesso em: 20/06/2018.

Sistema de Informação Gerencial (2018). Disponível em: https://www.infoescola.com/administracao_/sistema-de-informacao-gerencial/. Acesso em: 24/06/2018

Stauffer, Matt. Desenvolvendo com Laravel/ Matt Stauffer; tradução Aldair Sojé Coelho Correa da Silva.-São Paulo: Novatec, 2017.
