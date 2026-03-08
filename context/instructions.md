En este proyecto quiero trabajar mediante una arquitectura limpia, todo guiado por lo propuesto por el scadfold de bancolombia
todo por router y handler en los entry points, las capa de dominio se debe comnunicar con puertos y adpatadores, y la capa de infraestructura debe contener los driven adapters y helpers necesarios para la persistencia, cacheo, seguridad, etc.
usa clean code y solid en todo, siempre garantizndo la reactividad y el backpresure, debes poner logs en cada capa, y manejar los errores de forma adecuada, con mensajes claros y específicos para cada tipo de error, además de usar excepciones personalizadas para cada caso.
debes usar constantes para los mensajes, errores y logs. no djes comentarios de código, el código debe ser autoexplicativo, y si es necesario usar funciones privadas para abstraer la lógica y mejorar la legibilidad.
debes usar un formato de código consistente, con sangrías, espacios y saltos de línea adecuados para mejorar la legibilidad y mantener un estilo uniforme en todo el proyecto.

en los tests debes usar injects moks y testsdata para los objetos, cambia la configuracion del proyecto para que el coverage no tome clases de configuracion dominiod y entities, ademas que se debe configurar pra que se pueda jecurar el sonar por consola asi como este ejemplo
./gradlew clean build sonar \
-Dsonar.host.url=http://localhost:9000 \
-Dsonar.token=squ_172fffc72ab2c7ea45971c433b85f25282a8b002 \
-Dsonar.login=admin \
-Dsonar.password=Aa5592770 \
-Dsonar.projectKey=realtime-learning \
-Dsonar.projectName=realtime-learning 


evita crear readmes con resumenes o cosas innecesarias