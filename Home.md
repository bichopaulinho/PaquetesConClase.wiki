Welcome to the PaquetesConClase wiki!
## Documentación para la presentación:
* [Presentación interesante](http://es.slideshare.net/ajayohri/rcpp-51899116)
* [Presentación François](http://www.slideshare.net/romainfrancois/rcpp-seemless-r-and-c-5381368)

## Cosas a nombrar //preparar
* `R -f script_que_peta.R -d valgrind` [referencia](http://kevinushey.github.io/blog/2015/04/05/debugging-with-valgrind/)
* Tienes que compilar tu librería con el gcc de las Rtools. No vale compilador Visual Studio
* Interacción con `Roxygen2` (generación automática de `NAMESPACE` y `doc/*.md`).
* Archivo `DESCRIPTION` y `NAMESPACE`. 
* Doxygen de Rcpp para navegar por las clases existentes.
* Archivo compilación con llamadas a `devtools`.
* `Makevars` (ref a writting R extensions) para una librería estática (ojo añadir flag `-fPIC`). Opción b) copiar el código en `src`.

## Cosas que podemos hacer (o no)
* `RCPP_MODULE`. Hacer en el paquete un ejemplo con module. (`RCPP_EXPORT_CLASS`)
* Ejemplo usando: `source_cpp`
* Uso de `[[Rcpp::Depends]]` con `RcppEigen`.
* Copiar plantilla con logos para mostrar los ejemplos de R (tipo R Notebook).
* Ejemplo gradient descent con datos.

