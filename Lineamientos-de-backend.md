# Base
* Implementaciones de interfaces en clases concretas
* Nombres identificativos

## Actions
Contienen el manejo de información entre el adapter, el handler, presenter y devuelve la respuesta

## Adapters
Contienen toda la información para devolver el command que entiende el handler y lanzar excepciones en caso de que haya errores de cliente

## Handlers
Contiene la lógica del caso de uso

## Presenter
Es el encargado de limpiar la información que se entrega al cliente, esta clase implementa una interfaz guardada en /API/Http/Presenter/Base/

## Repositorio
Contiene toda la información y lógica de guardado y recuperación de datos de la base de datos, esta clase implementa una interfaz situada en /Domain/Interfaces/

## Service
Contiene toda la lógica que limpia y parsea los datos o a su vez alguna lógica al cual define una regla de dominio, como puede ser un VerificateUniqueUserEmail(email)

# Actions
Debe corresponder los siguientes checks:
* Contener todos los tipos
* Devolver bien los códigos de estado:
  * Creado algo: 201 Created
  * Editado algo: 200 OK
  * Destruido algo: 204 NO_CONTENT
# Presenters
* La base debería ser:
`{ result: data }`
 Por ejemplo, en login es `result: { user, token }`, pero en un endpoint con paginación debería ser `result: { items: [], page, itemsCount }`
# Errores
A implementar

# Nombres de funciones y clases
## funciones
* Los nombres de las funciones para los actions y handlers debería ser 'execute' con los parametros validos en cada caso, ejemplo: 
  execute(req: Request, res: Response): Promise<void>; o execute(command: CreateUserCommand): Promise<User>;
* Los nombres de los adapters debe ser from con los parametros que requiera ese caso de uso en particular, ya sea body o params como ambos en caso que se requiera, 
  ejemplo: from(body: any): Promise<CreateUserCommand>;
* Los presenters implementan la interfaz IPresenter
* Los Schemas deberían implementar el nombres representativos para el caso que se requiera, 
  ejemplo: CreateUserSchema
* Los servicios de dominio nombres significativos y no deberían realizar cada uno más de una acción, ejemplo: VerificateUniqueUsername,
* Los repositorios deberían tener nombres significativos, 
  ejemplo: FindById
## Clases
* Las clases deberían respetar el single responsability principle entonces deberían tener un nombre significativo con respecto al servicio que brindan teniendo el siguiente patrón: Servicio + nombre del caso de uso + Tipo de clase que es (action, handler, adapter, etc), 
  ejemplo: CreateCategoryAction