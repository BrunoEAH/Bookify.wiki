1. O problema ou oportunidade percebida;<br>
     Notamos que pessoas que leem muito acabam emprestando ou pegando emprestado livros de colegas ou familiares e acabam perdendo a quantidade de livros 
     que estão emprestando/pegaram emprestado.

2. A razão ou justificativa para esta demanda;<br>
     Com esse software pretendemos melhorar a organização em bibliotecas domiciliares e bibliotecas municipais, públicas etc.

3. A descrição sucinta do produto de software que será produzido;<br>
     Cada usuário terá sua conta, cuja poderá ser classificada como de “serviços” caso seja 
     uma biblioteca ou como “doméstica” caso seja um usuário comum. A biblioteca terá os serviços 
     de classificação de seus livros e empréstimo, porém contas classificadas como “domésticas” 
     poderão se filiar à biblioteca como seus clientes. Os usuários domésticos conseguirão pegar 
     livros emprestados, emprestar livros e classificá-los, além disto eles poderão se conectar com 
     outros usuários que sejam amigos ou familiares para facilitar nos empréstimos. Os usuários 
     serão classificados de acordo com a quantidade de livros relativos a um certo assunto, portanto
     se alguma pessoa possuir uma maior quantidade de livros da área de tecnologia, por exemplo, 
     ela será atribuída à categoria de livros sobre tecnologia.

4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;<br>
     Este aplicativo pretende atender um publico mais focado em livros, sendo colecionadores, leitores frequentes ou, até mesmo bibliotecas. 

5. Descreva, em linhas gerais, quais as principais etapas necessárias para construir este produto;<br>
    Primeiro é necessário avaliar os meios que possuímos para criar este projeto, então iremos modelar o software e suas interações e então iremos 
    desenvolve-lo.

6. Descreva quais recursos a equipe dispõe para este desenvolvimento;<br>
    Usaremos banco de dados para armazenar cada biblioteca e o site será programado em 
    outra linguagem.

7. Identifique os principais critérios de qualidade para o produto;<br>
   Planejamos montar um site leve e com bastante acessibilidade, pois o público-alvo dele 
   poderá ser de todas as faixas etárias.

Diagrama de caso de uso:

![image](https://user-images.githubusercontent.com/111454984/187797070-3fd865b4-ff1e-4401-829d-7af18f83bfc5.png)




Especificação de caso de uso:<br>

![image](https://user-images.githubusercontent.com/111454984/190229321-998c4482-128b-46d0-80e8-e19341bbd968.png)

![image](https://user-images.githubusercontent.com/111454984/190229351-9a5d496f-d36b-4a60-b618-15c938331107.png)

![image](https://user-images.githubusercontent.com/111454984/190229381-d1953324-1a23-4c2f-8e94-74660d2c7e60.png)

![image](https://user-images.githubusercontent.com/111454984/190229400-a5b8c6a2-2816-455a-a969-1620ca4bb82b.png)




Diagrama de classe de análise:<br>


Uma biblioteca empresta 1 ou mais livros para um usuário, mas o usuário só pode pegar emprestado de uma biblioteca por pedido de empréstimo. Se não há livros emprestados não ocorre o empréstimo. Um usuário pode pegar emprestado de outro usuário.




![índice](https://user-images.githubusercontent.com/111454984/193462472-b3b4a422-f8a3-41c3-9971-ec901df009a4.jpg)



TG4:

Baseado no caso de uso UC01: O Cliente requisita um livro para o atendente, que então verificará a disponibilidade desse livro no sistema. A biblioteca atualiza o status e então retorna o resultado da busca para o atendente que então informara ao cliente e permitirá o empréstimo.

![image](https://user-images.githubusercontent.com/111454984/203783027-2f7535e1-94d8-4458-944e-334093f5afea.png)




Baseado no caso de uso UC02: O cliente devolve o livro para a biblioteca, a qual atualiza a o status do livro e retorna uma mensagem de zerar a pendência que o usuário possuía.

![image](https://user-images.githubusercontent.com/111454984/203782926-2c41ea9a-9fb1-49dd-8d7b-b4bfa7db0f02.png)

TG5:

Diagrama de Classe do Projeto:

![image](https://user-images.githubusercontent.com/111454984/203783767-53c31cb7-7968-48f5-9354-69cd331ed7c3.png)


TG6:

Diagrama de Sequência detalhado:
Baseado em um caso de uso de um usuário que é uma biblioteca, ou seja o ator é uma biblioteca.

![image](https://user-images.githubusercontent.com/111454984/203852317-805ece07-966d-4150-9d47-eefe49c34eae.png)











   