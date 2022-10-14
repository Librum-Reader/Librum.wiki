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
* The <b>Domain</b> layer contains the [business logic](https://en.wikipedia.org/wiki/Business_logic) of Librum. The Domain layer contains things which are not application specific, but domain specific. E.g. any application in the domain of books, has a Book model, but not every book application needs to be able to print books. A rule of thumb is that everything that would still exists if Librum would be a physical library, e.g. a Book, belongs in the domain layer. But a Book Parser would not be in a physical store, thus it doesnt belong in the domain layer. 
* The <b>Application</b> layer is what does the heavy lifting. It contains the components which automate something, e.g. Book Parsing. The Application layer is the core of the application Following our analogy, the Application layer would contain the Book Parser, since 