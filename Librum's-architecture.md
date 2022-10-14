Librum was designed with the [SOLID principles](https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/) and a clear dependency flow in mind.
<br>

The application itself, follows an [onion like architecture](https://marcoatschaefer.medium.com/onion-architecture-explained-building-maintainable-software-54996ff8e464), where Librum is divided into multiple layers:
<br>
<image src="https://user-images.githubusercontent.com/69865187/195831091-9eb6355e-34df-423d-97be-cc480f9b63c6.png" width=340>
<br>

Each layer serves a different purpose and is physically separated from the other ones, by being compiled as a shared libraries.<br>
The most <b>important</b> rule is, that each layer can only access layers that are further inside, thus the arrows in the diagram.<br>
The outside layers are generally more "low-level", thus are more likely to change, where as the inner layers (e.g. the domain) are "high-level" and thus less likely to change.
<br><br>

### The layers
Librum consists out of 4 Layers:
* The <b>Domain</b> layer contains the [business logic](https://en.wikipedia.org/wiki/Business_logic) of Librum. The Domain layer contains things which are not application specific, but domain specific. E.g. any application in the domain of books, has a Book model, but not every book application needs to be able to print books. A rule of thumb is that everything that would still exists if Librum would be a physical library, e.g. a Book, belongs in the domain layer. But a book parser would not be in a physical store, thus it doesnt belong in the domain layer. 
* The <b>Application</b> layer is what does the heavy lifting. It contains the components which automate something, e.g. Book Parsing. Following our analogy, the Application layer is what could make a physical store to an application. If we take a book store and keep the domain, the logic which we now need to write to make the application work, belongs in the application layer, e.g. book parsing, printing books, etc... We call the components in Librum "services", e.g. "UserService", would manage all of the user's data and provide functions to change it.
* The outermost layer is divided into <b>Presentation</b> and <b>Infrastructure</b>. Both of these layers are responsible for <b>I/O</b>. The Presentation layer contains all of the UI code, so everything that you can see on the screen. The Infrastructure layer contains the components which handle the communication between the API and the application, an example would be the "UserStorageAccess" class, which can create or delete users. (The classes in the Infrastructure layer are oftentimes called "...Access", since the access the database)
* The <b>Adapters</b> layer is purely an abstraction layer. It exists to decouple the <b>Presentation</b> layer from the <b>Application</b> layer. The Adapters layer mainly contains "Controllers", those are classes which are accessible to the UI. The UI can then call functions on the controller, which then maps the data from the user, to the data which the service (from the Application layer) wants and calls the appropriate function in the Application layer.
<br>

### An example of control flow
In this example, the user wants to change his name. To do this, the user needs to edit their username and then click the save button. When clicking the save button, the control could flow like this:
* 