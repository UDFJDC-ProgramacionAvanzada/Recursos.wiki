# **Hook de efecto**

El hook de efecto es el mecanismo con el que disponemos para sincronizar nuestros componentes con un sistema externo. Nos permite ejecutar procesos de manera automática cuando se finaliza el renderizado de un componente. Por ejemplo, el `useEffect` nos permitirá conectarnos a servicios externos, escuchar eventos globales del browser, iniciar una animación, controlar un modal o rastrear la visibilidad de un elemento en la vista.

Para crear un nuevo hook de efecto debemos agregar el llamado al método `useEffect` al inicio de la definición del componente. El llamado al método recibe 2 posibles parámetros: `setup` y `dependencies`. El parámetro `setup` hace referencia a la definición del efecto a realizar, normalmente este se ve representado como un llamado o la definición de una función. Por otro lado, el parámetro `dependencies`, es un arreglo compuesto de todos los valores “reactivos” que se usan dentro de la definición del efecto, veremos unos ejemplos para entender esta definición.

# **Entendamos los hook de efecto**

Como mencionamos en la sección anterior la creación de un hook de efecto está compuesta de un llamado al método useEffect junto con dos parametros:

    useEffect(setup, dependencies?)

El parámetro `setup` será la definición de la lógica del efecto que se espera tener al realizar el renderizado de los elementos de la interfaz. Mientras que el parámetro `dependencies` hará referencia a la lista de parametros/dependencias que necesitaremos durante la ejecución del efecto. Veamos un ejemplo de un hook de efecto que se conecta a un servidor:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeXq1aOKlXHfqki41iiWVwoA6ZZ0DZ38h16mR7CpEoy3ro9cYgoh5pi-WT3io85KQjFLU0WVdCt25uEWPFK7NMceMwh-JXSECQ76gokz_cKxsPApeLxVpxo9N9MMwcUs_fhUzw220ETb9WBHUHBGzw2KBPe?key=d_d0OcIOpDF8oSm8X_BRqA)

```    
    import { useEffect } from 'react';

    import { createConnection } from './chat.js';

    function ChatRoom({ roomId }) {

     const [serverUrl, setServerUrl] = useState('https://localhost:1234');

     useEffect(() => {

       const connection = createConnection(serverUrl, roomId);

       connection.connect();

       return () => {

         connection.disconnect();

       };

     }, [serverUrl, roomId]);

     // ...

    }
``` 

Analicemos este ejemplo antes de implementar nuestro propio hook de efecto. El parámetro setup, toma como valor una arrow function que se encarga de crear una conexión, para luego conectarse y dar como respuesta el método que desconecta al usuario al final. Esta sintaxis es un poco confusa, sin embargo el retorno del arrow function solo será utilizado cuando se realice un nuevo renderizado del componente o cuando se desmonte, por lo tanto, la respuesta de la arrow function que se define, es el mecanismo que le damos a React para garantizar la limpieza del estado y la conexión con los sistemas externos.

Ahora, el parámetro dependencies toma como valor un arreglo de dos valores, la URL del servidor y el id del canal del servidor al que nos queremos conectar. Estos valores que tenemos dentro del arreglo se caracterizan por ser valores “reactivos” dado que como se ve en la imagen de la interfaz, pueden ser cambiados por el usuario en cualquier momento.

# **Creación de un hook de efecto sencillo.**

Para la creación de nuestro primer hook de efecto empezaremos creando un nuevo proyecto `npx create-react-app effect`. Instale los paquetes de Bootstrap `npm install react-bootstrap bootstrap`. 

Cree un componente llamado ImageViewer y dentro de ese componente ubique el siguiente contenido:

```JavaScript
import { useEffect, useState } from "react";
import Card from "react-bootstrap/Card";
import Col from "react-bootstrap/Col";

function ImageViewer() {
  const [width, setWidth] = useState(100);
  const [height, setHeight] = useState(100);
  const [image, setImage] = useState("https://dummyimage.com/100x100.png");

  const handleWidthUpdate = (e) => {
    setWidth(e.target.value);
  };

  const handleHeightUpdate = (e) => {
    setHeight(e.target.value);
  };

  return (
    <Col>
      <Card style={{ width: "18rem" }}>
        <Card.Body className="mb-3">
          <Card.Title>Custom Size Image</Card.Title>
          <Card.Text>
            <label>Width: </label>
            <input value={width} onChange={handleWidthUpdate}></input>
          </Card.Text>
          <Card.Text>
            <label>height: </label>
            <input value={height} onChange={handleHeightUpdate}></input>
          </Card.Text>
        </Card.Body>
      </Card>
      <img alt={"Test"} src={image} />
    </Col>
  );
}

export default ImageViewer;
```

Antes de ejecutar el proyecto, modifique el archivo index.js para que el renderizado haga referencia al nuevo componente que hemos creado, su código al interior del archivo index.js debería verse de la siguiente forma:

```
import ReactDOM from "react-dom/client";
import Container from "react-bootstrap/Container";
import Row from "react-bootstrap/Row";
import ImageViewer from "./ImageViewer";
import "bootstrap/dist/css/bootstrap.min.css";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <Container className="mt-3">
    <Row>
      <ImageViewer />
    </Row>
  </Container>
);
```

Si inicia el proyecto verá que el proyecto se ve de la siguiente forma:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfScUiRohFmqObOxfUurwgSWe6v9tlVg-Z0lSCzqC4rGGBxN2N4I877aMERpPNM0IVf712ecIkcMhAHmyNTXqK4XeSeVv_ngK0i87orHVFWvGL0vH39TxM39OroYez86FRd2tWEoWhAn2LO83s3wCEjEejN?key=d_d0OcIOpDF8oSm8X_BRqA)

Nuestro objetivo será usar el useEffect para hacer que la imagen que se muestra en la parte inferior cumpla con los tamaños especificados en los inputs. Para esto, añadiremos en el componente ImageViewer un llamado al método useEffect, este llamado lo debemos hacer justo después de la definición de los estados.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdakAbhdFNCYVC8lyioBGe4-AMp4NuS4ezTpgs8f894iENi02mAmuwMpGD93al552_CFl-Eq2RkVnTBlj8CnNK48Aox7z9RK20R19JMxjx648qvf2n0dZ1xE4zRmPM-6Scn9G0J7_J0td9ZZep2lwUvd24?key=d_d0OcIOpDF8oSm8X_BRqA)

Como se puede dar cuenta, el llamado que hemos hecho no tiene un valor para el parámetro dependencies, esto hará que el useEffect se llame cada vez que se genere un renderizado de la interfaz. Como la función que está siendo pasada por parámetro está vacía el useEffect no hará nada aún. Arreglemos esto mediante la modificación de la arrow function. Lo primero que haremos será obtener una nueva imagen haciendo uso de los valores width y height. Esto lo lograremos mediante el uso del método fetch. Su hook deberá verse de la siguiente forma:

    useEffect(()=>{

           fetch("https://dummyimage.com/"+width+"x"+height+".png")

    })

Si abre la consola de desarrollador del browser y se dirige a la sección de red, se dará cuenta que cada vez que modifique los valores en los inputs se realizará el fetch de la imagen desde la URL. Continuaremos nuestro ejercicio mediante la asignación de la imagen obtenida al elemento tipo img que tenemos en la interfaz. Esto lo lograremos mediante el uso de cláusulas then a continuación del fetch. Modifique su hook para que se vea de la siguiente forma:

    useEffect(()=>{

           fetch("https://dummyimage.com/"+width+"x"+height+".png")

           .then(data => data.blob())

           .then(blob => {setImage(URL.createObjectURL(blob))})

    })

Ahora si vuelve a ver su consola de desarrollador del browser, podrá ver que se están haciendo peticiones constantemente para obtener la imagen, esto sucede dado que React está constantemente renderizando los cambios de la interfaz, cómo no hemos definido las dependencias “reactivas” del hook se seguirán haciendo bastantes peticiones. para esto agregaremos como segunda parámetro al hook, un arreglo que contenga nuestro dos variables, width y height.

```JavaScript
  useEffect(() => {
    fetch("https://dummyimage.com/" + width + "x" + height + ".png")
      .then((data) => data.blob())
      .then((blob) => {
        setImage(URL.createObjectURL(blob));
      });
  }, [width, height]);
```

Ahora cada vez que usted cambia el valor en cualquiera de esos dos valores el useEfect se llamará y se realizará la función definida en el setup. 


# **Reto**

En la siguiente URL encontrará un JSON el cual contiene un arreglo de mascotas:

https://gist.githubusercontent.com/josejbocanegra/829a853c6c68880477697acd0490cecc/raw/99c31372b4d419a855e53f0e891246f313a71b20/mascotas.json

Elabore una aplicación en React que muestre una galería con las mascotas detalladas en el JSON. En particular se debe mostrar el nombre, la especie, la raza, la fotografía y la descripción. 

