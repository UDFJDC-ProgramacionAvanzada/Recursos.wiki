Para comenzar haga un fork a este repositorio:

`https://github.com/UDFJDC-ProgramacionAvanzada/i18n`

Clone su repositorio bifurcado, instale las dependencias con `npm install` y ejecute el proyecto con `npm start`.

El navegador mostrará una página con una tabla, donde las filas representan ofertas de trabajo.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXckGeS88Fliq0siLG1fbflgxk1Bh1iU2WQNCkjefJ6G4jhdZanSw1aGJ6iZZGJzGAV40EevrznqTInhzG7qaj5wbIc1bnm131F7gEG6kZwWy59Oz1m_6gYNOZtqc6-bipAnAXo5qFVzMxmoxLmIFO2KELk?key=Qusc-EyDnSXBBh-byStZcw)

En el código fuente de la aplicación, todas las cadenas de texto están directamente incluidas en los componentes de React y no hay formatos especiales para fechas o números.

# **Instalar librería React Intl**

El proceso de internacionalización inicia con la instalación de la librería React Intl. Para ello, dentro de la carpeta del proyecto, ejecute el comando `npm install react-intl --save --legacy-peer-deps`.

Defina como componente principal a IntlProvider el cual es provisto por React Intl. Por tanto, modifique el archivo src/index.js así:

    import React from "react";

    import ReactDOM from "react-dom";

    import {IntlProvider} from 'react-intl';

    import JobsList from "./components/jobsList";

    ReactDOM.render(

    	<IntlProvider locale="en">

    		<JobsList/>

    	</IntlProvider>, document.getElementById("root")

    );

Esto indica que se usará el formato de localización en inglés, que es el formato por defecto.

La primera cadena que se localizará será la que representa la fecha de publicación de la oferta. Modifique el archivo src/components/job.js para importar la librería FormattedDate así:

    import {FormattedDate} from 'react-intl';

Luego modifique la celda de la tabla en la que se muestra la fecha:

    <td>

      <FormattedDate

        value={new Date(props.offer.date)}

        year='numeric'

        month='long'

        day='numeric'

        weekday='long'

      />

    </td>


# **Localizando otras cadenas de texto**

Hasta el momento, las demás cadenas, por ejemplo, los encabezados de la tabla están definidos directamente sobre los componentes. Sin embargo, lo ideal es que estos cambien de acuerdo con el idioma del navegador o con las preferencias del usuario.

Para nuestro caso se van a soportar 2 idiomas: español e inglés.

Cree una carpeta denominada `src/locales`. Incluya 2 archivos denominados `en.json` y `es.json`. Este es el ejemplo del contenido del archivo `es.json`:


    {

    	"Position": "Nombre del cargo",

    	"Company": "Empresa",

    	"Salary": "Salario",

    	"City": "Ciudad",

    	"PublicationDate": "Fecha de publicación",

    	"Views": "No. de visitas"

    }

Este archivo contiene las traducciones en español las cadenas que representan los encabezados de las columnas.

Modifique el archivo index.js así:

    ...

    import localeEsMessages from "./locales/es";

    …

    ReactDOM.render(

    	<IntlProvider locale="es-ES" messages= {localeEsMessages}>

    		<JobsList/>

    	</IntlProvider>, document.getElementById("root")

    );

Para cambiar una cadena en particular use el componente \<FormattedMessage> pasándole el parámetro id con la cadena requerida.

En este ejemplo, se cambia el encabezado de la columna Position (archivo jobsList.js).

    <th scope="col">

        <FormattedMessage id="Position"/>

    </th>


# **Retos**


- Agregue a la tabla una nueva columna que represente el número de visitas a la oferta. Localice el formato de ese número para que aparezcan los separadores de miles, por ejemplo, 100,250.

- Incluya la palabra million en los valores que representan el salario.

- Determine dinámicamente el idioma del navegador y cambie tanto los mensajes como la localización que se pasan como parámetros al componente IntlProvider.

- Reemplace todas las cadenas estáticas por componentes FormattedMessage.

- Modifique la cadena million por millón y millones respectivamente cuando el idioma del navegador sea español

- Cambie el color de fondo del encabezado de la tabla (light para español y dark para inglés)
