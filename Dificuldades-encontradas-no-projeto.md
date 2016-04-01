Grails apresenta um paradigma emergente que vêm ganhando espaço e reconhecimento no que se propõe a realizar. Por ser um paradigma com muitas atividades sendo realizadas de forma automatizadas, isso requer um maior cuidado e atenção quando implementando uma aplicação. Esta automatização tem seu preço cobrado caro no quesito performance da aplicação, que sempre apresenta bastante lentidão na execução. 
Durante a realização do projeto de Grails foram relatados os seguintes erros e dificuldades com a execução das tarefas:

* Ao tentar construir uma aplicação utilizando um banco de dados no-sql, o mongodb, encontrou-se um bug ao qual não foi possível corrigir. 

> * [Descrição do bug no Plugin GORM] (http://grails.github.io/grails-data-mapping/latest/mongodb/manual/guide/gettingStarted.html)

* Mudando o Banco de dados para MySQL, obteve-se um problema com o Java ao qual não foi possível voltar a um ambiente de desenvolvimento estável em uma das máquinas. O problema parece ser um bug meio aleatório que não atinge a todas as versões do Java e acontece em sistemas operacionais MAC OS. Segue links com a descrição do problema experienciado por outros usuários:

> * [Bug Java para MAC](http://stackoverflow.com/questions/20794751/class-javalaunchhelper-is-implemented-in-both-one-of-the-two-will-be-used-whic)

> * [Outra "solução" que não funcionou ](http://stackoverflow.com/questions/18794573/objc10012-class-javalaunchhelper-is-implemented-in-both-libinstrument-dyl)


Os erros provocados por estes dois problemas compremeteram inteiramente o desenvolvido do projeto por metade da equipe. A solução teria sido resolvida e o erro mitigado com a instalação de uma máquina virtual, que tb não funcionou da forma esperada. 

Consequentemente, a funcionalidade e complexidade do problema imaginado inicialmente foi reduzida por ter sido desenvolvida por metade da equipe. Esta ainda encontrou vários problemas relacionados ao Grails e ao MySQL, que ocasionou em uma dedicação de tempo muito grande na resolução destes. 

Um grande problema presente no desenvolvimento foi a incompatibilidade da versão 3.x do Grails com grande parte dos pluguins planejados para compor a aplicação, além da escassez de material de apoio para tal versão. 
Inicialmente, muitas horas foram perdidas na tentativa de utilizar o framework Bootstrap na aplicação, que acabou sendo descartado pelo curto tempo. 
Também encontrou-se grande dificuldade para a utilização da ferramenta Google Charts, para geração de gráficos, pois para a versão 3.x, a declaração de dependências e plugins no projeto Grails ficou um tanto confusa, sendo agravada pela reduzida documentação encontrada. Porém, após esforços, a ferramenta funcionou no projeto.
Uma outra dificuldade encontrada foi referente à um bug presente no MySQL, onde, após algumas alterações no código e no banco, as alterações de tabela passaram a dar erro, devido a ausência de referência às FK :
__> ERROR org.hibernate.tool.hbm2ddl.SchemaExport - HHH000389: Unsuccessful: alter table endereco drop foreign key FK_n9k2xt758al88wmlnwemyfndq__
__> ERROR org.hibernate.tool.hbm2ddl.SchemaExport - Table 'indicedatabase.endereco' doesn't exist__
 
http://stackoverflow.com/questions/23858953/grails-2-4-and-hibernate4-errors-with-run-app

Desta forma, a execução do projeto foi comprometida, permitindo a implementação de uma ínfima parte do projeto planejado. 