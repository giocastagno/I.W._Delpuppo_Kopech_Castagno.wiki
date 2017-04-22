**Flujo de estados**
El contenido de nuestro sitio web consiste en los itinerarios cargados por los usuarios. Los mismos pueden estar en estado publicado una vez que el usuario los completa y los hace públicos. En caso de que el usuario los guarde para terminarlos en otro momento, los itinerarios pueden permanecer en borrador temporalmente, sin ser vistos públicamente. Si ya no se desea que este disponible en la web, se los elimina lógicamente pasando al estado "eliminado logico".

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeEstados_Itinerario.PNG)

**Flujo de páginas**
Estando en el sitio de Inicio, si queremos crear un itinerario clickeamos en "crear itinerario". Si el usuario no está logeado, el sitio lo dirigirá a la pagina de ingreso. Una vez que el usuario haya iniciado sesión, o bien si ya lo había hecho inicialmente, se direccionará al mismo a la pagina de creación del itinerario. Una vez en esta, el usuario puede optar por cancelar o publicar, volviendo a la pagina de inicio. Si desea guardar el itinerario para publicarlo posteriormente, el usuario presiona "guardar" y se lo dirige a su perfil al listado de sus itinerarios en borrador. En toda pagina esta la opción de cancelar, que vuelve a la pagina anterior. 

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeP%C3%A1gina_crearitinerario.PNG)