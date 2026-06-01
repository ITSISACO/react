# react
1. ¿Qué es React?
React es una librería de JavaScript desarrollada por Meta que se utiliza para construir interfaces de usuario, especialmente en aplicaciones web. Se basa en componentes reutilizables y utiliza un DOM virtual para mejorar el rendimiento de las aplicaciones.

2. ¿Por qué usar React?
React se usa porque facilita el desarrollo de aplicaciones modernas al permitir reutilizar componentes, mantener el código organizado y mejorar el rendimiento. Además, cuenta con una gran comunidad y puede utilizarse tanto para aplicaciones web como móviles


3. ¿Qué necesito saber antes?
Antes de aprender React, es necesario tener conocimientos básicos de HTML, CSS y JavaScript. Es importante entender bien conceptos de JavaScript como variables, funciones, arrays, objetos y asincronía, además de tener una idea básica del funcionamiento del DOM


<!-- parte 4 -->

Busca en internet, responde y busca un código de ejemplo:
¿Qué es JSX?
JSX (JavaScript XML) es una extensión de sintaxis de JavaScript que permite escribir código parecido a HTML dentro de JavaScript para definir interfaces en React.

Parece HTML
Pero en realidad es JavaScript
React lo convierte en elementos reales del DOM

Ejemplo:

const elemento = <h1>Hola mundo</h1>;

¿Qué es un componente funcional?
Un componente funcional es una función de JavaScript que devuelve JSX para mostrar parte de la interfaz.

Características:
Son simples funciones
Reciben datos (props)
Retornan interfaz

Ejemplo:

function Saludo() {
  return <h1>Hola!</h1>;
}

¿Qué son los props en React?
Los props (propiedades) son datos que se pasan de un componente padre a uno hijo.

Sirven para:

Personalizar componentes
Reutilizar código
Enviar información

Ejemplo:

function Saludo(props) {
  return <h1>Hola {props.nombre}</h1>;
}

// Uso
<Saludo nombre="Juan" />

¿Cómo se actualiza la pantalla automáticamente al cambiar datos?
React usa un sistema de estado (state).
Cuando el estado cambia, React vuelve a renderizar automáticamente el componente.

Es decir:

Cambias un dato 
React detecta el cambio 
Actualiza la UI automáticamente


¿Qué hace el useState?
useState es un hook que permite crear y manejar el estado en componentes funcionales.

Devuelve:

Un valor (estado actual)
Una función para actualizarlo

Ejemplo:

import React, { useState } from "react";

function Contador() {
  const [contador, setContador] = useState(0);

  return (
    <div>
      <p>{contador}</p>
      <button onClick={() => setContador(contador + 1)}>
        Aumentar
      </button>
    </div>
  );
}


