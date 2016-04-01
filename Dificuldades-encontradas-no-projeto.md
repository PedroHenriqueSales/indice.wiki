Grails apresenta um paradigma emergente que vêm ganhando espaço e reconhecimento no que se propõe a realizar. Por ser um paradigma com muitas atividades sendo realizadas de forma automatizadas, isso requer um maior cuidado e atenção quando implementando uma aplicação. Esta automatização tem seu preço cobrado caro no quesito performance da aplicação, que sempre apresenta bastante lentidão na execução. 
Durante a realização do projeto de Grails foram relatados os seguintes erros e dificuldades com a execução das tarefas:

* Ao tentar construir uma aplicação utilizando um banco de dados no-sql, o mongodb, encontrou-se um bug ao qual não foi possível corrigir. 

* * [Descrição do bug no Plugin GORM] (http://grails.github.io/grails-data-mapping/latest/mongodb/manual/guide/gettingStarted.html)

* Mudando o Banco de dados para MySQL, obteve-se um problema com o Java ao qual não foi possível voltar a um ambiente de desenvolvimento estável em uma das máquinas. O problema parece ser um bug meio aleatório que não atinge a todas as versões do Java e acontece em sistemas operacionais MAC OS. Segue links com a descrição do problema experienciado por outros usuários:

* * [Bug Java para MAC](http://stackoverflow.com/questions/20794751/class-javalaunchhelper-is-implemented-in-both-one-of-the-two-will-be-used-whic)

* * [Outra "solução" que não funcionou ](http://stackoverflow.com/questions/18794573/objc10012-class-javalaunchhelper-is-implemented-in-both-libinstrument-dyl)


Os erros provocados por estes dois problemas compremeteram inteiramente que o projeto fosse desenvolvido por metade da equipe. A solução teria sido resolvida e o erro mitigado com a instalação de uma máquina virtual, que tb não funcionou da forma esperada. 