Welcome to the PaquetesConClase wiki!
## Documentación para la presentación:
* [Presentación interesante](http://es.slideshare.net/ajayohri/rcpp-51899116)
* [Presentación François](http://www.slideshare.net/romainfrancois/rcpp-seemless-r-and-c-5381368)

## Cosas a nombrar //preparar
* `R -f script_que_peta.R -d valgrind` [referencia](http://kevinushey.github.io/blog/2015/04/05/debugging-with-valgrind/)
* Tienes que compilar tu librería con el gcc de las Rtools. No vale compilador Visual Studio
* Interacción con `Roxygen2` (generación automática de `NAMESPACE` y `doc/*.md`).
* Archivo `DESCRIPTION` y `NAMESPACE`. 
* [Doxygen](http://dirk.eddelbuettel.com/code/rcpp/html/index.html) de Rcpp para navegar por las clases existentes.
* Archivo compilación con llamadas a `devtools`.
* `Makevars` (ref a writting R extensions) para una librería estática (ojo añadir flag `-fPIC`). Opción b) copiar el código en `src`.
* Bibliotecas de algoritmos de Machine Learning implementados en `C++`: `xgboost` (con paquete R), `vowpalWabbit`, `TensorFlow`, [MXNet](http://mxnet.readthedocs.org/en/latest/), [libsvn](https://github.com/cjlin1/libsvm), [COIN: librerías optimización](http://www.coin-or.org/projects/) [Ipoptr](http://www.coin-or.org/projects/Ipopt.xml).
* [Librerías de R que usan C++ con Rcpp](http://dirk.eddelbuettel.com/code/rcpp.cranusers.html): destacadas: [`RStan`](https://github.com/stan-dev/stan), Hadley: `dplyr`, `tidyr`, `readr`

## Cosas que podemos hacer (o no)
* `RCPP_MODULE`. Hacer en el paquete un ejemplo con module. (`RCPP_EXPORT_CLASS`)
* Ejemplo usando: `source_cpp`
* Uso de `[[Rcpp::Depends]]` con `RcppEigen`.
* Copiar plantilla con logos para mostrar los ejemplos de R (tipo R Notebook).
* Ejemplo gradient descent con datos + interesantes.
* Optimizar función genérica de R (pasarle un function).

