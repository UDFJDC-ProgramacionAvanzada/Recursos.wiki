# **Creación de una nueva aplicación**

Instale el cli de Nest con el comando `npm i -g @nestjs/cli`. Para crear una nueva aplicación, en la línea de comandos sitúese en un directorio, digite el comando `nest new project-name` donde el parámetro `project-name` corresponde al nombre de la aplicación que desea crear. Este comando le solicitará seleccionar un manejador de paquetes. Seleccione la opción `npm` y presione la tecla Enter.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdrzc3LGE79JFrkfw8ZA99sxQ2tCq3jc1JbHyyaFpWPgGWmu7z5Sj_WJxqTK-WcpNGr30xp-YF__5TR7T58tZXL_s8iKrv37khvUKftol8tY84L7GXj7Y5mM29fXsMpvclXIIdrGxqiuMSXrLxV7p8LE0E?key=usOvtFl5i7R5RI47eY1KuQ)

Este comando se encargará de crear una aplicación vacía junto con los archivos base que se requieren. En el caso de la imagen se está creando una nueva aplicación de nombre `my-app`. El resultado debe ser el siguiente:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdebdCyS2ASsNiyL48y1l-lNilmgLSb2DGblTfozrOQoIj20Ap8o2uHw-leEG8J4E76YF3hYvkqjxD0RnmjsqnDLPmlmg73jESqrN_fk6-AnK3IKBJegDq3yJ68l6CBy5F2ebfGDff5j4Ql9b6FhkfTRg?key=usOvtFl5i7R5RI47eY1KuQ)

Para abrir en Visual Studio Code, diríjase a la carpeta raíz de la aplicación creada y digite el comando `code .`, el cual abrirá una nueva ventana de VS Code.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXczezM-LyQM65k2N66NCrHNUAAZmwcVnk62oVqhIlrr7akaCA_MT5Ff7ZpaHEK-OWX3NseJ7O_9qa8cp6BxtRwC2Dwjd-WB5N6Shcdwa3HvKFIT-PIuBgzu4onCyj6dHB1OVYo1Hr5fsj08qf--evU9eao?key=usOvtFl5i7R5RI47eY1KuQ)

O también puede abrirlo desde VS Code directamente, seleccionando Open Folder… y abriendo el directorio de la aplicación.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXf3iYCOsG6xAMPrcpU8E8aVbr9ci6yJAoZPdEfWfo47vbHOSjiy4Y1_piOSsDsFHDTfJnDdGJsZwjwVkPOJDcWEghGoPqOkzmFd0VXTutYdqQtXrHRRsr966LtX3KhVc-q1XZOys615xUtYc91b_cxxUiU?key=usOvtFl5i7R5RI47eY1KuQ)


# **Configurar la aplicación**

Una buena práctica en la construcción de un API REST es crear una ruta base los endpoints junto con la versión del API. 

Para esto vamos a editar el archivo src/main.ts así:


    /*Archivo src/main.ts */

    import { VersioningType } from '@nestjs/common';

    import { NestFactory } from '@nestjs/core';

    import { AppModule } from './app.module';

    async function bootstrap() {

     const app = await NestFactory.create(AppModule);

     app.enableVersioning({

       type: VersioningType.URI,

       prefix: 'api/v',

       defaultVersion: '1',

     });

     await app.listen(3000);

    }

    bootstrap();

Con esta modificación estamos indicando que se habilitará el versionamiento del API. La ruta raíz de los endpoints incluirá el prefijo “api” junto con la versión, que por defecto, iniciará en 1.


# **Ejecutar la aplicación**

Finalmente, para ejecutar la aplicación que se ha creado, abra una nueva terminal (puede ser en Visual Studio Code) y digite el comando `npm run start:dev`. Esto inicializará la aplicación en modo “watch”; esto significa que cada vez que ocurra un cambio en los archivos el servidor de desarrollo se ejecutará nuevamente de forma automática.   

El resultado del comando debe ser similar al siguiente:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcQJEcO7CRwd09VkZN_sorFj3BPDCDp3ySSqlmOPZnhAVdOV_djGiS1CWQnijshgAs1mMd6xVPGQQ2mb02u9pltTV79Hcp-_FskIz-BkxZ9sZyTOHg16y4fRI6XmU6H8rI7uccjCc2pGIDa15joaNYU0G0?key=usOvtFl5i7R5RI47eY1KuQ)

Por defecto, la aplicación se ejecutará en el puerto `3000`. 

Para verificar que todo se ha ejecutado correctamente debe realizar una petición GET a la dirección [`http://localhost:3000/api/v1`](http://localhost:3000/api/v1)`. `Esta se puede realizar accediendo en algún navegador a dicha dirección, o mediante una petición en Postman. 

El resultado de la petición debe ser la cadena “Hello World!”.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcb603VgIZXY7lA2mdnMumRIFu158L4vuJgDE9H8mcno3EYHYiLwnUtW3LBlpUX_IjTUQPvdKc0xB2gHYMd9WJarxKDO2Jl0o7tgKuMAgWciWd3XLQIqg5H4ur2PBjjrYTPgd9NzwtIjyMfI16AGOvsaJo?key=usOvtFl5i7R5RI47eY1KuQ)
