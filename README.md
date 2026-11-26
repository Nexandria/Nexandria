<div align="center">

<img src=".github/assets/hero.svg" alt="Nexandría — Una red, no una isla. Sistema de gestión bibliotecaria en red para el AMBA." width="100%">

<br>

<sub><b>NEXANDRÍA</b> &nbsp;·&nbsp; <a href=".demo">Demo</a> &nbsp;·&nbsp; <a href="Negocio/_index.md">Negocio</a> &nbsp;·&nbsp; <a href="Sistema/Auth.md">Sistema</a> &nbsp;·&nbsp; <a href="ADR/README.md">Decisiones</a> &nbsp;·&nbsp; <a href="https://github.com/Nexandria">Organización</a></sub>

</div>

<br>

**Nexandría** es un sistema de gestión para redes de bibliotecas. Le da trazabilidad real a cada ítem, simplifica el préstamo con una identidad digital y conecta varias sedes en una misma red, para que pedir un libro sea tan fácil como debería ser.

Está pensada y adaptada para el AMBA, y es un proyecto académico en desarrollo: todavía no está en uso en bibliotecas reales.

<br>

## <sub><sup>01</sup></sub> &nbsp;Cada ítem, trazable

Se terminan el fichero y la planilla. Cada libro sabe en qué sede está, quién lo tiene y por dónde pasó, con el código de barras original o uno nuevo si no lo tiene.

## <sub><sup>02</sup></sub> &nbsp;Prestar sin fricción

El lector se identifica con un QR personal y el préstamo se registra escaneando el ítem. Cada paso de más entre *quiero este libro* y *lo tengo* es una lectura que no pasa.

## <sub><sup>03</sup></sub> &nbsp;Una red, no una isla

Red, sede, bibliotecario y lector: cada biblioteca conserva su autonomía, pero el catálogo y los lectores se comparten. El valor crece con cada sede que se suma.

<br>

## Probá la interfaz

<img src=".github/assets/demo.svg" alt="Ilustración de la demo de interfaz de Nexandría: catálogo de la red con datos de ejemplo." width="100%">

En [**`.demo/`**](.demo) está la demo para recorrer el sistema a nivel interfaz: pantallas, flujos y navegación, con **datos de ejemplo y sin datos reales**. Tiene su propio README con todo lo necesario para levantarla y probarla.

<br>

## En este repositorio

| | |
|---|---|
| [`.demo/`](.demo) | Demo de la interfaz con datos de ejemplo |
| [`Negocio/`](Negocio/_index.md) | Dominio y reglas: red, sedes, lectores, inventario, préstamos |
| [`Sistema/`](Sistema/Auth.md) | Especificaciones técnicas |
| [`ADR/`](ADR/README.md) | Registro de decisiones de arquitectura |
| [`Tests/`](Tests/auth.md) | Criterios de aceptación |

La documentación es una bóveda de [Obsidian](https://obsidian.md): abrí esta carpeta como vault para navegarla con enlaces y grafo.

<br>

<img src=".github/assets/cierre.svg" alt="Volver a conectar los libros con la comunidad." width="100%">

<div align="center">
<sub>
<a href="https://github.com/Nexandria/frontend">frontend</a> &nbsp;·&nbsp;
<a href="https://github.com/Nexandria/backend">backend</a> &nbsp;·&nbsp;
<a href="https://github.com/Nexandria/infraestructura">infraestructura</a> &nbsp;·&nbsp;
<a href="https://github.com/Nexandria/landingpage">landingpage</a>
</sub>
</div>
