# Avaliação 2 de Laboratório de Banco de Dados (Oráculo da Faculdade)

## Enunciado

- Considerando o domínio a seguir, montar a modelagem (Diagramas de Classe e ER)
para o ambiente ser desenvolvido em Java Web (Obrigatoriamente com Spring Boot,
Spring Web e Spring Data JPA).
- Uma faculdade realizará um evento que consiste em convidar alunos do ensino
médio, com pretensão de cursar um curso superior, a fazer uma visita e apresentar
produtos desenvolvidos pelos alunos dos cursos. Para entreter, informar e
cadastrar a passagem dos alunos, uma aplicação deve ser feita, com 2 propósitos
distintos, ser um oráculo (Entreter), cadastrar de potenciais candidatos para
informá-los sobre os futuros períodos de vestibular (informar e cadastrar). Para
tanto, a aplicação deve:
  - Ter uma tela inicial, pensada e dimensionada, em tela cheia, com imagem(ns) que
remetam a times de futebol. A tela inicial deve ter um link que leve à página que
deve apresentar 4 escolhas para o futuro candidato (Corinthians, Palmeiras Santos
e São Paulo). O sistema deverá validar se as tabelas, normalizadas, do banco de
dados estão populadas, sendo elas a tabela times e uma tabela para cada time. O
sistema deve carregar 4 arquivos txt, sendo 1 arquivo para abastecer a tabela times,
1 para abastecer a tabela de cada time, com, no mínimo, 15 curiosidades positivas
sobre o time escolhido. Ao abrir a tela da aplicação, de escolha do time, deve-se
verificar se as tabelas já foram populadas com os dados dos arquivos txt e se não
foram, devem ser populadas. Quando um aluno selecionar o time, deve-se fazer
uma escolha aleatória para a tabela do time. Como o número de mensagens iniciais
é pequeno, deve-se ter uma forma de registrar as 3 últimas ocorrências, para que
não se repitam e, a cada nova escolha, substitua-se a mais antiga. Uma vez
cadastradas, as mensagens não podem ser modificadas ou excluídas da base. Os
desenvolvedores devem procurar curiosidades adequadas que preencham os txts
(Estas serão avaliadas também).
  - Depois de receber a curiosidade, o potencial candidato deve ser levado
(automaticamente, em 15 segundos) para uma tela de cadastro que deva permitir
colocar seu nome completo, seu e-mail, seu telefone celular, bairro que reside e o
curso de interesse que está no catálogo da Fatec ZL. Em cada registro, a data e a
hora de cadastro também devem ser incluídas, mas automaticamente. A tela de
cadastro deve ter um texto que alerta para a concordância em receber mensagens
da Fatec ZL sobre vestibular. Uma vez cadastrado, o aluno não pode ser modificado
ou excluído da base.
  - Deve-se ter uma tela, que não possa ser escolhida por menu (cadastraTipo.jsp),
mas que tenha uma validação simples de login e senha que permita um usuário
login admin e senha Jej-W+q%, acessar uma tela de cadastro, modificação
consulta simples e listagem das mensagens. A tela deve permitir cadastrar a mensagem pelo seu tipo, sendo que o ID da mensagem deve ser gerado pela
modularização que proverá o cadastro.
Deve-se ter uma tela, que não possa ser escolhida por menu
(consultaCandidatos.jsp), mas que tenha uma validação simples de login e senha
que permita um usuário login admin e senha Jej-W+q%, acessar uma tela que
permita consultar candidatos. Deve-se permitir consultar candidatos por curso
escolhido, consultar candidatos por bairro, consultar todos os candidatos com
ordenação por curso escolhido, consultar todos os candidatos com ordenação por
bairro que reside, consultar os 10 primeiros cadastrados e os 10 últimos
cadastrados.
- A aplicação deve ter um CRUD (view, model, controller e repository) para cada
entidade/objeto definido.
- Regra de negócio para potenciais candidatos e mensagens devem ser tratadas por
Triggers.
- A regra de negócio da curiosidade deve ser tratada por uma UDF e uma Stored
Procedure.
- Consultas devem ser tratadas no repository, utilizando findBy, JPQL e Queries
Nativas, sendo que, pelo menos uma de cada, deve estar disponível.
- Os txts devem estar em uma pasta chamada txts, na subpasta resources (Já
existente no projeto), para ser acessada com ```File arquivo = ResourceUtils.getFile("classpath:txts/arq1.txt"); ```
- A validação de login e senha deve ser por uma procedure simples, sem a utilização
de Spring Security.
- Todas as consultas citadas acima devem estar disponíveis na camada view e
tratadas pela camada controller.
- As modelagens devem estar em uma pasta chamada doc no projeto Java Web.

## Princípios SOLID do projeto
- S - Single Responsibility Principle (Princípio da Responsabilidade Única): Uso da divisão de funcionalidades em várias classes no contexto de MVC (Movie-View-Controller) + Repositories
- O - Open/Closed Principle (Princípio Aberto/Fechado): O uso das interfaces nos Repositories, em que não é necessário alterar os métodos
- L - Liskov Substitution Principle (Princípio da Substituição de Liskov): O uso Repositories e Injeção de Dependência pelo Spring via @Autowired
- I - Interface Segregation Principle (Princípio da Segregação de Interface): Os JpaRepositorys
- D - Dependency Inversion Principle (Princípio da Inversão de Dependência): Autowired

## Diagramas

### DIagrama Entidade Relacionamento (DER)
![DIagrama Entidade Relacionamento (DER)](./doc/DER.jpg)

### Diagrama de Classe de Projeto (VCP - Visão de Classes Participantes)
![Diagrama de Classes](./doc/VCP.jpg)

## Telas do Projeto

### Inicial
<img width="1426" height="728" alt="image" src="https://github.com/user-attachments/assets/1eab5445-a826-43f6-8026-9ab9dd60aa9d" />

### Escolha do Time
<img width="1431" height="704" alt="image" src="https://github.com/user-attachments/assets/8b8d3b6e-a0df-42af-936c-e17bc217d9d4" />

### Curiosidade
<img width="789" height="263" alt="image" src="https://github.com/user-attachments/assets/a6c192c3-34a8-4b16-aeda-4bdef44507e2" />

### Menu Autenticação
<img width="456" height="236" alt="image" src="https://github.com/user-attachments/assets/9b4df1b3-c755-4b12-9fea-66b29f555d8d" />

### Cadastro
<img width="635" height="511" alt="image" src="https://github.com/user-attachments/assets/523fba20-904a-4c4e-be95-e5b268492013" />

### Login
<img width="348" height="251" alt="image" src="https://github.com/user-attachments/assets/08955829-9001-4c89-b627-3762dbb3ba8c" />

Nota: o Usuário nesse caso é o "nome" e senha o "email"

### Dashboard Candidato
<img width="1104" height="337" alt="image" src="https://github.com/user-attachments/assets/32ec1dcd-5b8e-4562-8f36-83b1096b1ff5" />

### Login Admin
<img width="364" height="270" alt="image" src="https://github.com/user-attachments/assets/e7e85b57-854c-47fe-a4bf-b5a4f33f0b7f" />

### Dashboard Admin
<img width="1047" height="330" alt="image" src="https://github.com/user-attachments/assets/48a529a0-a7be-48c6-9b27-5359b5ee7f1d" />

### Gerenciamento Mensagens/Curiosidades
<img width="1080" height="672" alt="image" src="https://github.com/user-attachments/assets/146d68f7-32e9-4827-bee8-703e27606b85" />

### Consulta Candidatos
<img width="1062" height="357" alt="image" src="https://github.com/user-attachments/assets/a69690e5-cc99-4413-9e53-2df9c107a7d8" />


<b> Créditos: [@GustavoPereira-DeV](https://github.com/GustavoPereira-Dev) (Projeto Java) e [@Joaoftito](https://github.com/Joaoftito) (Diagramação/Modelagem, SQL e Consultas obrigatórias do Repository)
