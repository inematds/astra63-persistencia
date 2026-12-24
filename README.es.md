# ¿Vale la pena esperar 13 horas? · El modo persistente de GPT-6.3 Astra

[![¿Vale la pena esperar 13 horas? Con más tiempo, hubo más aciertos. ¿Te alcanza el tiempo?](guia/assets/banner-es.jpg)](https://inematds.github.io/astra63-persistencia/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Una calculadora para cuando tienes una hora de entrega y quieres saber si vale la pena dejar que la IA trabaje más tiempo. GPT-6.3 Astra, la IA de OpenAI, incorporó un modo persistente que sigue trabajando durante horas en el mismo problema. En una prueba de matemáticas acertó más, 78,5% frente a 67,3%, pero el tiempo promedio reportado fue de 13 horas frente a 44 minutos. Escribes cuántas horas tienes y ves qué modo cabe en tu plazo. También encontrarás una instrucción lista para pegar en tu IA y tomar la decisión con ella. Para usar la calculadora, solo necesitas un navegador.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/astra63-persistencia/guia/es/**

Abre la calculadora en tu navegador (en portugués) https://inematds.github.io/astra63-persistencia/kit/

<!-- VIDEO: astra63-persistencia -->

## Empieza pegando esta instrucción en tu IA

```text
Quiero decidir si me conviene dejar que una IA trabaje durante horas en una tarea mía o usar el modo más corto. No empieces la tarea. Primero ayúdame a decidir.

Datos publicados sobre GPT-6.3 Astra, solo como referencia:
- Investigación matemática: 67,3% de aciertos en el modo máximo (promedio reportado de 44 minutos) y 78,5% en el modo persistente (780 minutos).
- KernelGen 1P, programación muy especializada: 60,8% en el modo máximo (39 minutos) y 76,5% en el modo persistente (1164 minutos).
Las tasas de acierto son de OpenAI. Los tiempos son promedios reportados y no están garantizados.

1. Pregúntame cuál es la tarea, a qué hora debo entregarla y cuánto tiempo necesito para revisar. Espera mi respuesta.
2. Resta del plazo el tiempo para revisar y dime qué promedio cabe en el tiempo que queda. Muéstrame la cuenta.
3. Dime si mi tarea se parece a las de estas pruebas. Si no se parece, avísame que las cifras no se aplican a mi tarea.
4. Prepara una prueba con la misma tarea en los dos modos. Usa el modo corto y repítelo si hay tiempo. Usa también el modo largo. Dime qué consideras una buena respuesta.
5. Prepara una ficha para que anote la hora de inicio, la hora de la primera respuesta que me sirvió, los minutos que dediqué a corregir y los errores que quedaron.
6. Indica a qué hora debo dejar de esperar y entregar lo que ya tengo.
Escribe con palabras sencillas.
```

## Límites

- Los porcentajes de acierto provienen de evaluaciones internas de OpenAI con problemas difíciles.
- Los tiempos son promedios reportados en un análisis del lanzamiento. El anuncio no incluye esos tiempos y INEMA no los midió.
- Un promedio no garantiza una hora de entrega.
- No medimos el costo ni el consumo de la suscripción.

## Cuánto cuesta

La guía, la calculadora y la instrucción lista para usar son gratuitas, sin clave de API. Para decidir, usa la IA de chat que ya tienes. Para probar el modo persistente, necesitas Codex, y las horas de trabajo consumen más de tu suscripción. Consulta el precio en el sitio oficial.

- **🧠 IA:** Te ayuda a decidir, arma la prueba y hace tu tarea en los modos corto y largo. Todo eso consume el límite de tu plan.
- **⚙️ Programa, sin IA:** La calculadora funciona en el navegador, incluso en el celular. Solo hace cálculos con números ya guardados en la página y no se comunica con ninguna IA.

## Qué incluye el kit

Este kit te ayuda a saber, antes de empezar, si el modo persistente de la IA cabe en tu plazo o si te conviene usar el modo máximo. Para eso, recibes lo siguiente:

**Los componentes principales**

- **[Calculadora de plazos](kit/index.html)**: compara las horas que escribes con el tiempo promedio de cada modo y te dice si llegan a tiempo los dos, solo el más rápido o ninguno.
- **[Comparación de aciertos y tiempos](kit/index.html)**: muestra, en dos pruebas difíciles, cuántos puntos más obtiene el modo persistente y cuántas veces el tiempo del modo máximo tarda.
- **[Instrucción lista para usar con tu IA](README.es.md)**: le indica a la IA que te pregunte cuál es tu plazo, te muestre el cálculo, prepare una prueba con una tarea tuya y fije la hora de parar.

**Qué más incluye**

- **[Manual para crear la calculadora desde cero](PLAYBOOK.es.md)**: te enseña a crear la calculadora en una carpeta vacía, con el código completo y una instrucción para la IA que usas para programar.
- **[Ejemplos para comprobar el cálculo](README.es.md)**: incluye plazos de 8 y 14 horas con los resultados esperados para que compruebes si la calculadora funciona bien.
- **[Textos en inglés y español](PLAYBOOK.en.md)**: incluye la presentación y el manual en ambos idiomas para que los compartas con quienes no leen portugués.

---

## Instalación técnica

Necesitas un navegador y, para ejecutar la calculadora en tu equipo, `git` y Python 3. No usa una clave de API.

```sh
git clone https://github.com/inematds/astra63-persistencia.git
cd astra63-persistencia
python3 -m http.server 8091 --bind 127.0.0.1
```

Abre http://127.0.0.1:8091/kit/ (en portugués).

| Archivo | Qué es |
|---|---|
| `kit/index.html` | La calculadora (en portugués) muestra la prueba, el plazo, el porcentaje de acierto y el tiempo promedio. |
| `guia/` | Esta explicación en tres idiomas. |

Para probarla, elige una prueba, escribe el plazo y compara. Los nombres de las opciones aparecen en portugués.

| Prueba | Plazo | Resultado esperado |
|---|---|---|
| Pesquisa matemática | 8 h | Solo el modo máximo cabe en el plazo. |
| Pesquisa matemática | 14 h | Los dos modos caben en el plazo. |
| Programação muito especializada (KernelGen 1P) | 14 h | Solo el modo máximo cabe en el plazo. |

## El proceso de principio a fin

1. 🧠 Anota los porcentajes publicados y los tiempos promedio reportados · `kit/index.html`
2. ⚙️ Compara el plazo que escribiste con cada promedio · en la misma página
3. 🤖 Decide con tu IA y prepara la prueba · usa la instrucción de arriba
4. 🤖 Ejecuta primero el modo corto y luego el largo
5. 🧠 Anota la hora en que recibiste la primera respuesta que te sirvió y entrega a tiempo

Para construirlo desde cero, consulta el [PLAYBOOK](PLAYBOOK.es.md). Los porcentajes de acierto vienen del [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/).
