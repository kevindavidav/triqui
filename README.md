# Preguntas y Respuestas sobre React, Next.js y GitHub

## 1. ¿Qué ventajas tiene usar React frente a trabajar solo con JavaScript puro para interfaces web?
Según lo que vi en la creación de este proyecto y algunas pruebas de otros realizados, y lo que investigué, considero que React tiene ventajas sobre JavaScript porque el hecho de trabajar con componentes hace todo más escalable.  
¿Qué quiero decir con esto? Básicamente que trabajar con componentes es más eficiente y, a medida que se realizan más y más cosas sobre el proyecto, no se vuelve tan complejo seguir añadiendo funcionalidades debido a la reutilización de componentes ya creados.  
Además, este framework cuenta con muchas herramientas que ayudan mucho a la eficiencia al realizar código en JavaScript.

---

## 2. ¿Qué beneficios ofrece Next.js al trabajar sobre React?
Esto no lo noté en este proyecto; sin embargo, al buscar proyectos me di cuenta de lo interesante que es.  
Por ejemplo: permite la renderización en servidores de manera más veloz, también se pueden definir APIs en el mismo proyecto sin necesidad de tener un backend por separado, y además se dice que Next.js hace que React sea un framework mucho más completo para aplicaciones reales en producción (todo esto en base a proyectos ajenos e investigaciones en la red).

---

## 3. ¿Qué significa que Next.js tenga un App Router y por qué se recomienda usarlo?
El **App Router** es el sistema más reciente de Next.js que se encarga de organizar o estructurar en base a directorios o carpetas.  
La razón por la cual se recomienda su uso es que se considera el enfoque a futuro de Next.js para el reemplazo del antiguo **Pages Router**, ya que se dice que este quedará obsoleto.

---

## 4. ¿Qué diferencia hay entre client components y server components en Next.js?
El **Client Component** tiene un renderizado en el navegador, es decir, que es necesario para la interactividad.  
Por ejemplo, un botón: esto significa que el Client Component se utiliza para renderizar eventos como un botón de borrar o agregar en una página.  

Mientras tanto, los **Server Components** se renderizan en el servidor y se envían listos al cliente en HTML.  
Son más livianos y rápidos al ser renderizados en servidor en lugar del navegador, y se usan por defecto si no se necesita algo interactivo.

---

## 5. ¿Por qué en desarrollo profesional se usan repositorios públicos o privados en GitHub en lugar de solo trabajar en carpetas locales?
Trabajar en repositorios en GitHub en lugar de carpetas locales es mejor en muchos aspectos.  
Algunos de ellos son:
- Evitar la pérdida de datos, ya que al tener los datos en la nube en lugar de una carpeta local, se tiene garantía de seguridad en caso de corrupción de la información.  
- Facilitar la colaboración, porque se puede trabajar en el mismo proyecto sin entorpecer el trabajo de los demás.  
- Llevar un control de quién va cambiando y cómo se va cambiando el proyecto.  
- Mantener un control o historial de cambios, lo que permite volver atrás en caso de algún error.

---