# Como utilizar o modelo de dados
Existem 3 tipos de **JSONComponent**:
* **JSONObject**
* **JSONArray**
* **JSONValue**

Estas três classes podem ser utilizadas para representar modelos de dados **JSON**.

A classe **JSONManager** é uma classe central que armazena em memória ficheiros **JSON** e permite efetuar diversas operações sobre eles. A utilização desta classe é opcional, pois funciona como um intermediário.

A classe **JSONSerializer** permite que um **JSONComponent** seja serializado, através do método **serialize()**, que retorna uma **String** com o conteúdo do ficheiro serializado. O conteúdo do ficheiro serializado é armazenado, podendo este de seguida ser escrito para um ficheiro através do método **writeToFile()**. A classe **JSONSerializer** pode ser reutilizada, para isto, após efetuar uma serialização é necessário chamar a função **flush()** de modo a apagar o conteúdo da ultima serialização que se encontra armazenado.

A classe **JSONInstantiator** permite a instanciação por reflexão, através do método **instantiate()**. Foram introduzidas duas anotações para o auxilio da instanciação. A anotação **@ExcludeProperty** pode ser utilizada em propriedades fazendo com que estas não sejam instanciadas. A anotação **@Identifier** pode ser utilizada em propriedades fazendo com que estas sejam instanciadas com um novo nome dado.
O modelo suporta uma forma de instanciação padrão para:
* Objetos de valor
* Coleções
* Tabelas
* Tipos primitivos
* Strings
* Enumerados

# Como desenvolver plugins para o visualizador
Existem dois tipos de plugins possíveis:
* Apresentação
* Ação

O visualizador apenas permite a utilização de um plugin de apresentação em simultâneo, no caso dos plugins de ação, são permitidos múltiplos em simultâneo.

Para o desenvolvimento de um plugin de apresentação, a classe a ser desenvolvida deve de implementar a interface **GUISetup**. As propriedades introduzidas pela interface implementada serão utilizadas pela **GUI** para apresentar a GUI. O método **setup()** é utilizado para a **GUI** injetar o **JSONComponent**, a ser visualizado, na classe e também permite que seja executada lógica necessária para o processo.

Para o desenvolvimento de um plugin de ação, a classe a ser desenvolvida deve de implementar a interface **Action**. A propriedade **name** será utilizada pela **GUI** como nome para o botão responsável por dar executar a ação. A função **execute** contém a lógica que a ação deve de realizar.

Para lançar a **GUI** utilizando os plugins desejados deve ser utilizado o ficheiro **configuration.properties**. No caso dos plugins de apresentação (relembra-se que só é permitido ser utilizado um de cada vez) deve ser escrito no ficheiro **GUI.guiSetup=** e após o **=** deve ser escrito o nome da classe do plugin que se deseja lançar. Ex. **GUI.guiSetup=IconSetup**

No caso dos plugins de ação o procedimento é semelhante, deve ser escrito **GUI.actinons=** e de seguida deve ser escrito o nome das classes dos plugins de ação que se pretenda lançar, mas neste caso o nome das classes deve ser separado por virgulas. Ex. **GUI.actions=WriteToFile,EditProperty,Validate**