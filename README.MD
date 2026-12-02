## Preguntas

Si el formulario ya valida, ¿por qué también valida el servidor?

Porque el formulario se puede brincar. Cualquiera puede mandar la petición desde Postman o la consola sin pasar por la página. La validación del formulario es para que el usuario vea el error rápido, la del servidor es la que de verdad cuida los datos.

¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?

httpResource está hecho para leer. Se dispara solo y ya te da el valor, el cargando y el error como signals. Crear, editar y eliminar son acciones que pasan cuando el usuario da clic, así que con HttpClient uno decide el momento exacto y qué hacer con la respuesta.

¿Qué pasa si se olvida el subscribe()?

No pasa nada, literal. El Observable de HttpClient no manda la petición hasta que alguien se suscribe. No aparece nada en la pestaña Red y tampoco sale ningún error, por eso es fácil no darse cuenta.

¿A qué pieza de React corresponden las rutas hijas, el interceptor y el guardia?

Las rutas hijas son las rutas anidadas de React Router con el Layout y su <Outlet />. El interceptor es el interceptor de Axios. El guardia es el componente RutaProtegida que regresaba <Navigate> o <Outlet />.

¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?

El guardia solo corre cuando el router intenta entrar a una ruta. Si salir() nada más borrara la sesión, nadie volvería a revisar el guardia y te quedarías viendo el panel sin sesión. Por eso hay que mandar al login.

¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?

Por el id. Gracias a withComponentInputBinding el id de la URL llega como input. En /clases/nueva no hay id y se manda POST, en /clases/:id/editar sí hay id y se manda PATCH.

¿Por qué el estado del formulario no se puede observar con un computed()?

Porque computed() solo se entera de cambios en signals, y el formulario reactivo no usa signals. dirty, valid y value son propiedades normales, así que el computed nunca se recalcula. Por eso la guarda le pregunta al formulario en el momento con puedeSalir().

¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?

canActivate decide si puedes entrar a una ruta y canDeactivate si puedes salir de ella. La guarda de salida solo funciona cuando navegas dentro de Angular. No te avisa si cierras la pestaña, recargas con F5 o escribes otra URL a mano, para eso haría falta el evento beforeunload.