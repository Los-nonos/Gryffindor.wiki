
# Api REST en PHP - Laravel
## Consideraciones generales de código a ser cumplidas para aceptación de PR
* Implementaciones de interfaces en clases concretas
* Nombres identificativos
## Actions  
Contienen el manejo de información entre Adapter, Handler, presenter (si es necesario), devolviendo una respuesta determinada por un código de estado o la data procesada por este último.

Debe corresponder los siguientes checks:  
* Contener todos los tipos  
* Devolver bien los códigos de estado:  (Referencia: ([wikipedia](https://es.wikipedia.org/wiki/Anexo:C%C3%B3digos_de_estado_HTTP)))
	* Creado: 201 Created  
	* Editado / Consultado: 200 OK  
	* Destruido: 204 NO_CONTENT  

Para el caso de los códigos de error, las excepciones contenidas en /Api/Http deben encargarse de definir el código de error relacionado.

La respuesta de cada action debe ser una de las definidas por las funciones en Presentation/utils. Cuando hablamos de una respuesta que conste de sólo un objeto, usar la función success(); para el caso de un array de objetos, usaremos paginatedSuccess(), cumpliendo con el tipo definido en /api

Cada acción debe estar documentada, teniendo en cuenta al endpoint relacionado, en el archivo de documentación de swagger.
## Adapters  
Contienen toda la información para devolver el command que entiende el handler y lanzar excepciones en caso de que haya errores de cliente (Aquí entra en juego la validación de los datos entrantes).
## Handlers  
Contiene la lógica a ejecutar del caso de uso en cuestión.
## Presenter 
Aquí se procesa la información obtenida desde el handler, haciendo las veces de una "capa intermedia", entre la respuesta de nuestro Handler (instancias de entidades de dominio, por ejemplo), y los datos necesarios a ser incluidos en la respuesta de nuestra Action. Esto nos permite tener el control sobre dicha respuesta.
## Repositorio  
Contiene toda la información y lógica de guardado y recuperación de datos de la base de datos, esta clase implementa una interfaz situada en /Domain/Interfaces.
## Service  
Contiene toda la lógica que limpia y parsea los datos o a su vez alguna lógica al cual define una regla de dominio, como puede ser un VerificateUniqueUserEmail(email)
# Errores  
Manejados desde errorHandler en Presentation/Exceptions. Este archivo contiene un middleware que mapea excepciones que vengan desde capa de Aplicación (Application/Exceptions), para enviar, como respuesta, Errores de Api HTTP (Api/Http/Exceptions). Esto nos ayuda a separar el rol de estas excepciones: al usar las primeras en nuestra capa de aplicación, podremos dar una respuesta consecuente respecto del error relacionado.
# Nombres 
## Funciones  
* Los nombres de las funciones para los actions y handlers debería ser 'execute' con los parámetros válidos en cada caso, ejemplo:  
execute(Request $request): void; o execute(CreateUserCommand $command): User;  
* Los nombres de los adapters debe ser from con los parámetros que requiera ese caso de uso en particular, ya sea body o params como ambos en caso que se requiera,  
ejemplo: from($body): CreateUserCommand;  
* Los presenters implementan la interfaz IPresenter ubicada en Presentation/Interfaces
* Los Schemas deberían implementar el nombres representativos para el caso que se requiera,  
ejemplo: CreateUserSchema  
* Las funciones que integren servicios de dominio deben usar nombres significativos y no deberían realizar cada uno más de una acción, ejemplo: VerificateUniqueUsername,  
* Las funciones que integren repositorios deberían tener nombres significativos,  
ejemplo: FindById  
## Clases  
* Las clases deberían respetar el single responsability principle, entonces, deberían tener un nombre significativo con respecto al servicio que brindan teniendo el siguiente patrón: Servicio + nombre del caso de uso + Tipo de clase que es (action, handler, adapter, etc),  
ejemplo: CreateCategoryAction
## Interfaces
Nuestras interfaces deberán de tener un nombre significativo a su función, teniendo como prefijo una i mayúscula.

# Testing
Si estamos desarrollando una nueva acción,deberemos de incluir:
* **Test del Adapter** relacionado (test de caja negra, testeando cada elemento del body en cuanto a su tipo, casos límites si hablamos de rangos numéricos, por ejemplo, etc...)
* **Test de endpoints**, integrar nuevas migraciones a SQLite (si es necesario) y tener en cuenta camino correcto y auth (roles relacionados, validez de token)

En el caso de tener una entidad lo suficientemente importante, hacer **test unitario de servicios y handlers** relacionados a las acciones de dicha entidad.
Para los eventos, testear la implementación de los listeners de cada evento, y la llamada del mismo para los handlers que lo implementen.

# Eventos
## Capa de aplicación
En este caso, definiremos un evento con los siguientes componentes:
* El **Evento** propiamente dicho, y referencia a datos relacionados a la ejecución del evento (Si es necesario). partiendo desde dicha interfaz.
* Uno o varios **Listeners** relacionados al evento, que contengan una función Listen que reciba los datos relacionados al evento.
* Un **Subscriber** al evento, que debe instanciar al mismo y subscribir a las funciones Listen de los Listeners relacionados.
* Según sea el caso, la definición del Evento nos permite relacionar al mismo una **definición de Clase para los datos relacionados** al mismo. En caso de no ser necesario este comportamiento, podemos hacer uso de **Señales** (en lugar de Eventos), que cumplen con una estructura similar, exceptuando la inclusión de dichos datos.
# Caché
Para almacenar y controlar los rooftoppers que vemos en el website, utilizamos un servicio de caché en Redis. El mismo está implementado mediante la interfaz ICacheService.
Las keys principales a considerar son:
* **customerById**: Set que contiene los ids de los customers almacenados
* **customerByUuid**: Set que contiene los slugs de los customers almacenados (a modo de referencia, por la acción relacionada)
* **customerSlugIdMapping**: Hash que contiene la referencia del id correspondiente a cada slug
* **customer:{id}**: Customer completo, con sus dependencias (caché a nivel de capa de Presentación)