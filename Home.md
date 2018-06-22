![logo](https://poa.tchelinux.org/images/senac.png)

# **Hora Marcada - Aplicativo e sistema _web_ para locação de uma quadra esportiva** 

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

Segundo [Glauber , 2015], atualmente a plataforma _Android_ é líder absoluta no mercado de dispositivos móveis, presente em mais de um bilhão de dispositivos, principalmente em Smartphone e tablets, o Android também pode ser encontrado em muitos outros dispositivos, como automóveis, TV's, relógios etc.

### **Sistemas similares**

Foi feita uma pesquisa na loja de aplicativos da _Google_ afim de encontrar aplicativos que tenham um propósito semelhante, ao termino da pesquisa não foram encontrados sistemas com as mesmas funcionalidades do aplicativo Hora Marcada, apenas _software_ semelhantes como Peladeiros, Boleiros, Bola na rede Agendamento.

- Peladeiros: O aplicativo [Peladeiros, 2018], Figura 1 e 2, é um _software_ de para organizar uma partida de futebol nele podemos organizar os times, monitorar o tempo da partida, ver estatísticas, cadastrar jogadores e convidar amigos via Email e SMS.

![tela jogos](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/foto.png)

<p align="center">Figura 1 - Tela de jogos Aplicativo Peladeiros Figura 2 - Tela de criação de jogos do aplicativo Peladeiros</p> 

- Boleiros: O aplicativo [Boleiros, 2018], Figura 3 e 4, tem a funcionalidade de criar grupos para organizar as partidas, nele é possível criarmos partidas, cadastrar jogadores, convidar jogadores por Email e editar os atletas.

![tela jogos](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/foto2.png)
<p align="center">Figura 3 - Tela de login Aplicativo Boleiros Figura 4 - Tela de jogos do aplicativo Boleiros</p> 

- Bola na rede agendamento: O Bola na rede agendamentos [Bola na Rede, 2018], Figura 5, é uma plataforma _web_ utilizado pelo centro esportivo Bola na rede, nele é possível realizar agendamento das quadras que o centro de esportes dispõem, o agendamento é feito após o cadastro no site.

![tela bola na rede](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/bola_na_rede.png)
<p align="center">Figura 5 - Tela de disponibilidade do site Bola na rede</p> 

### **Tecnologias utilizadas**

A seguir, são apresentadas as ferramentas utilizada no projeto.

- PHP: O [PHP, 2018] é uma linguagem de _script open source_ de uso geral, muito utilizada, e especialmente adequada para o desenvolvimento _web_ e que pode ser embutida dentro do HTML.

- Laravel: O [Laravel, 2018] é um _Framework_ PHP utilizado para o desenvolvimento _web_, que utiliza a arquitetura MVC e tem como principal característica ajudar a desenvolver aplicações seguras e performáticas de forma rápida, com código limpo e simples, já que ele incentiva o uso de boas práticas de programação e utiliza o padrão PSR-2 como guia para estilo de escrita do código.

- Java/Android: Segundo [Barros, 2015] Android é o sistema operacional móvel do _Google_. Presente em múltiplos aparelhos, é a plataforma _mobile_ mais popular do mundo. É conhecido por ser baseado no núcleo do _Linux_, ter um código aberto e uma série de possibilidades de personalização.

- MySQL: O [MySQL, 2018] é o banco de dados de código aberto mais conhecido no mundo. Com comprovado desempenho, confiabilidade e facilidade de uso, o _MySQL_ tornou-se a principal opção de banco de dados para aplicativos baseados na _Web_, usado por propriedades da _Web_ de alto perfil, incluindo _Facebook, Twitter, YouTube_ e todos os cinco _sites_ principais. Além disso, é uma opção extremamente popular como banco de dados integrado, distribuído por milhares de ISVs e OEMs.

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

### **Requisitos não funcionais**
A seguir, os requisitos não funcionais que foram definidos para o desenvolvimento do sistema. 

* [RNF 01] Validação de formulários.

* [RNF 02] Bloquear acesso em páginas especificas sem autenticação do usuário.

* [RNF 03] O banco de dados deverá possuir _flags_ em determinadas tabelas a fim de evitar perda de integridade dos dados.

* [RNF 04] A senha do administrador deve ser criptografada.

* [RNF 05] O aplicativo deverá ter um mecanismo de segurança contra ataques.

### **Diagrama de caso de uso** 
A seguir, o diagrama representando as atividade de cada tipo de usuário dentro do sistema 

O Diagrama de Casos de Uso (Figura 1), tem o objetivo de auxiliar a comunicação entre os analistas e o cliente, ele descreve um cenário que mostra as funcionalidades do sistema do ponto de vista do usuário. Já o cliente deve ver no diagrama de Casos de Uso as principais funcionalidades de seu sistema.
 
![diagrama de caso de uso](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/Banco%20ProjetoTCC.png)

<p align="center">
Figura 1 - Diagrama de Casos de Uso
</p>

### **Diagrama ER** 
A seguir, o diagrama representando a estrutura do banco de dados do sistema 

O Modelo Entidade Relacionamento ou Diagrama ER (Figura 2), é um modelo conceitual utilizado para descrever as entidades, mostrando suas características e o relacionam que existe entre elas.

![Diagrama ER](https://github.com/LaudrinGarralaga/Hora-Marcada/blob/master/Wiki/Diagrama%20ER1.png)

<p align="center">
Figura 2 - Diagrama entidade-relacionamento
</p> 

 ### **Cronograma** 
A seguir, o cronograma mostrando o progresso do desenvolvimento.

|              Atividades                      | mar. | abr. | mai. | jun. | jul. | ago. | set. | out. | nov. | dez. |
|:--------------------------------------------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|Estudar as Linguagens e Tecnologias do Sistema|**O** |**O** |      |      |      |      |      |      |      |      |
|Realizar o Levantamento de Requisitos         |**O** |**O** |      |      |      |      |      |      |      |      |
|Desenvolver Diagrama de Caso de Uso           |      |      |**O** |      |      |      |      |      |      |      |
|Projetar e Implementar Banco de Dados         |      |      |**O** |**O** |      |      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Sistema Web |      |      |      |**O** |**x**|      |      |      |      |      |
|Desenvolver Rotina de Cadastro no Aplicativo  |      |      |      |      |      |**++**|**++**|      |      |      |
|Desenvolver Relatório e Gráficos Gerenciais   |      |      |      |      |      |      |      |**++**|**++**|      |
|Desenvolver _Web Services_ do Sistema           |      |      |      |      |      |      |**++**|**++**|      |      |
|Realizar Testes e Correções                   |      |      |      |      |      |      |      |      |**++**|**++**|
|Hospedar Sistema                              |      |      |      |      |      |      |      |      |      |**++**|
|Escrever o Artigo                             |      |      |      |      |      |**++**|**++**|**++**|**++**|**++**|


|Legendas                  |       |
|:------------------------:|:-----:|
|  Em andamento            | **x** |
|  Concluído               | **O** |
|  Atrasado                | **<** |
|  A ser Desenvolvido      | **++**|

### **Referências**
 
Glauber, N. (2015). Dominando o Android: Do básico ao avançado. Novatec Editora.

Peladeiros (2018). Disponível em: https://play.google.com/store/apps/details?id=br.com.peladeirospro. Acesso em: 20/06/2018.

Boleiros (2018). Disponível em: https://play.google.com/store/apps/details?id=br.com.boleiros. Acesso em: 20/06/2018.

Bola na rede agendamento (2018). Disponível em: http://www.ginasiobolanarede.com.br/site/content/agendamento. Acesso em: 20/06/2018.

Conheça o Android, o sistema operacional móvel do Google (2015). Disponível em: http://www.techtudo.com.br/tudo-sobre/android.html. Acesso em: 22/06/2018.

Alto Desempenho, Confiável e Fácil de Usar (2018). Disponível em: https://www.oracle.com/br/mysql/index.html. Acesso em: 22/06/2018.

O que é o PHP? (2018). Disponível em: http://php.net/manual/pt_BR/intro-whatis.php.Acesso em: 22/06/2018.

Laravel Tutorial (2018). Disponível em: https://www.devmedia.com.br/laravel-tutorial/33173. Acesso em: 22/06/2018.
