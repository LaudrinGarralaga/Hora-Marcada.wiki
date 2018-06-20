![logo](https://poa.tchelinux.org/images/senac.png)

# **Hora Marcada - Aplicativo e sistema web para locação de uma quadra esportiva** 

### **Desenvolvedor do Projeto:**

- Láudrin Rei Garralaga

#### **Orientador: Dr. Edécio Fernando Iepsen** 

### **E-mail para contato:**

- laudrin.garralaga@outlook.com

### **Motivação/Justificativa**

Ao verificar a necessidade de modernização no atendimento de uma quadra esportiva, visto que a mesma ainda utiliza uma agenda para a organização de suas reservas, e visando oferecer um outro método para que seus usuários possam realizar o agendamento de um horário, decidiu-se desenvolver este aplicativo.

### **Referencial teórico**

Nesta seção serão apresentadas as pesquisas realizadas e utilizadas como referências para o desenvolvimento do projeto.

* Mercado

A cidade de Pelotas tem população apaixonada pelo futebol essa paixão fez crescer o número de estabelecimentos esportivos que alugam quadras por hora, atendendo a uma demanda de um serviço que organize os horários e calendários de modo a facilitar a reserva e o convite de amigos e amigas para uma partida de futebol, foi pensado o aplicativo Hora Marcada para poder suprir está demanda.

* Sistemas de informação
* Android

Atualmente a plataforma Android é líder absoluta no mercado de dispositivos móveis, presente em mais de um bilhão de dispositivos, principalmente em Smartphone e tablets, o Android também pode ser encontrado em muitos outros dispositivos, como automoveis, TV's, relogios etc.

* Sistemas similares

Foi feita uma pesquisa na loja de aplicativos da Google e na internet afim de encontrar aplicativos que tenham um propósito semelhante, ao termino da pesquisa não foram encontrados sistemas com as mesmas funcionalidades do aplicativo Hora Marcada, apenas software semelhantes como Peladeiros, Boleiros, Já Marquei, Bola na rede Agendamento, SAQES.

** Peladeiros

O aplicativo Peladeiros é um software de para organizar uma partida de futebol nele podemos organizar os times, monitorar o tempo da partida, ver estatísticas, cadastrar jogadores e convidar amigos via Email e SMS.

** Boleiros

O aplicativo Boleiros tem a funcionalidade de criar grupos para organizar as partidas, nele é possível criarmos partidas, cadastrar jogadores, convidar jogadores por Email e editar os atletas.

** Já Marquei

O aplicativo Já Marquei é uma aplicação para reservas de horários  em quadras de futebol. Onde é possível encontrar quadras de futebol próximas, filtrando elas por nome, data ou hora, com ou sem cobertura e pelo tipo de piso que o usuário desejar. Já para o proprietário de uma quadra, é necessário fazer um pré cadastro diretamente no aplicativo, a equipe de atendimento valida o centro esportivo para finalizar o cadastro. É cobrada uma taxa de R$ 3,00 por reservas feita através do aplicativo.

** Bola na rede agendamento

É uma plataforma web utilizado pelo centro esportivo Bola na rede, nele é possível realizar agendamento das quadras que o centro de esportes dispõem, o agendamento é feito após o cadastro no site.

** SAQES

O SAQES é uma plataforma de gerenciamento para centros esportivos, a plataforma disponibiliza para quem quiser usar um sistema de agendamento, agendamento online, financeiro, pagamentos, relatórios, também é possível gerenciar as quadras e 
realizar comparativos entre os balanços por meio de gráficos.

### **Objetivo geral**

Desenvolver um aplicativo capaz de realizar a locação de uma quadra esportiva, permitindo que o locatário possa convidar seus amigos através do mesmo.

### **Objetivos específicos**

A seguir são descritos os objetivos específicos do projeto:

* Estudar as linguagens e tecnologias do sistema. 
* Realizar o levantamento de requisitos.
* Desenvolver diagrama de caso de uso.
* Projetar e implementar banco de dados.
* Desenvolver rotina de cadastro no sistema web.
* Desenvolver rotina de cadastro no aplicativo.
* Desenvolver relatório e gráficos gerenciais.
* Desenvolver Web Services do sistema.
* Realizar testes e correções.
* Hospedar sistema.
* Escrever o artigo.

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

### **Requisitos não funcionais**
A seguir, os requisitos não funcionais que foram definidos para o desenvolvimento do sistema. 

* [RNF 01] Validação de formulários.

* [RNF 02] Bloquear acesso em páginas especificas sem autenticação do usuário.

* [RNF 03] O banco de dados deverá possuir flags em determinadas tabelas a fim de evitar perda de integridade dos dados.

* [RNF 04] A senha do administrador deve ser criptografada.

* [RNF 05] O aplicativo deverá ter um mecanismo de segurança contra ataques.

### **Diagrama de caso de uso** 
A seguir, o diagrama representando as atividade de cada tipo de usuário dentro do sistema 

<p align="center">
Figura 1 - Diagrama de Casos de Uso
</p> 

![diagrama de caso de uso](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/Banco%20ProjetoTCC.png)

### **Diagrama ER** 
A seguir, o diagrama representando a estrutura do banco de dados do sistema

<p align="center">
Figura 2 - Diagrama entidade-relacionamento
</p>  

![Diagrama ER](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/Diagrama%20ER1.png)

 ### **Cronograma** 
A seguir, o cronograma mostrando o progresso do desenvolvimento.

|              Atividades                      | mar. | abr. | mai. | jun. | jul. | ago. | set. | out. | nov. | dez. |
|:--------------------------------------------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|Estudar as Linguagens e Tecnologias do Sistema|**O** |**O** |      |      |      |      |      |      |      |      |
|Realizar o Levantamento de Requisitos         |**O** |**O** |      |      |      |      |      |      |      |      |
|Desenvolver Diagrama de Caso de Uso           |      |      |**O** |      |      |      |      |      |      |      |
|Projetar e Implementar Banco de Dados         |      |      |**O** |**O** |      |      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Sistema Web |      |      |      |**O** |**x**|      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Aplicativo  |      |      |      |      |      |**xx**|**xx**|      |      |      |
|Desenvolver Relatório e Gráficos Gerenciais   |      |      |      |      |      |      |      |**xx**|**xx**|      |
|Desenvolver Web Services do Sistema           |      |      |      |      |      |      |**xx**|**xx**|      |      |
|Realizar Testes e Correções                   |      |      |      |      |      |      |      |      |**xx**|**xx**|
|Hospedar Sistema                              |      |      |      |      |      |      |      |      |      |**xx**|
|Escrever o Artigo                             |      |      |      |      |      |**xx**|**xx**|**xx**|**xx**|**xx**|


|Legendas                  |       |
|:------------------------:|:-----:|
|  Em andamento            | **x** |
|  Concluído               | **O** |
|  Atrasado                | **<** |
|  A ser Desenvolvido      | **xx** |
 
