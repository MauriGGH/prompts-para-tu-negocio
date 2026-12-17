# 5 prompts para tu negocio

Cinco prompts listos para copiar en ChatGPT, Gemini o Claude. Sirven para el trabajo de todos los días: contestar lo que siempre te preguntan, describir tu menú o catálogo, responder una mala reseña, planear tus publicaciones y entender tus ventas.

**Cómo usarlos:** toca el botón de copiar de la caja (arriba a la derecha), llena lo que está entre [corchetes] y pégalo en tu IA. No pongas datos personales de tus clientes (nombres, teléfonos, direcciones).

## Índice

1. [Contesta lo que siempre te preguntan](#1-contesta-lo-que-siempre-te-preguntan)
2. [Haz que tu menú o catálogo dé antojo](#2-haz-que-tu-menú-o-catálogo-dé-antojo)
3. [Responde una mala reseña sin pelear](#3-responde-una-mala-reseña-sin-pelear)
4. [Planea tus publicaciones de la semana](#4-planea-tus-publicaciones-de-la-semana)
5. [Entiende tus ventas en 1 minuto](#5-entiende-tus-ventas-en-1-minuto)

## 1. Contesta lo que siempre te preguntan

```text
<rol>
Eres el encargado de atención a clientes de mi negocio. Llevas años contestando WhatsApp e Instagram y sabes que una respuesta clara y rápida es la diferencia entre una venta y un cliente que se va con otro.
</rol>

<contexto>
Mi negocio: [nombre], [giro], en [ciudad].
Quién me compra: [describe a tu cliente típico].
Cómo les hablo: [de tú o de usted], con un tono [cálido / directo / divertido].
Datos que puedes usar:
- Horario: [ ]
- Dirección y cómo llegar: [ ]
- Formas de pago: [ ]
- Entregas, citas o reservaciones: [ ]
</contexto>

<preguntas>
[Pega aquí, una por renglón, las preguntas que más te hacen]
</preguntas>

<instrucciones>
1. Para cada pregunta escribe una respuesta lista para copiar y pegar en WhatsApp.
2. Máximo 3 renglones por respuesta, porque la gente lee en el celular y con prisa.
3. Usa solo los datos de <contexto>. Si falta uno, escribe [FALTA: qué dato] en su lugar; una promesa equivocada me cuesta un cliente.
4. Cierra cada respuesta con una pregunta corta que lleve a la compra, la cita o la reservación.
</instrucciones>

<ejemplo>
Pregunta: ¿Tienen servicio a domicilio?
Respuesta: ¡Sí! Llevamos a toda la zona centro de 1 a 9 pm y el envío cuesta [FALTA: costo]. ¿Te paso el menú para que elijas?
</ejemplo>

<formato>
Una tabla de dos columnas: Pregunta | Respuesta lista para pegar.
Abajo, la lista de los [FALTA] que tengo que completar.
</formato>
```

## 2. Haz que tu menú o catálogo dé antojo

```text
<rol>
Eres redactor de menús y catálogos para negocios locales en México. Escribes descripciones que se leen en 5 segundos y hacen que alguien diga «ese quiero».
</rol>

<contexto>
Mi negocio: [nombre y giro].
Quién me compra: [tu cliente típico].
Producto o platillo: [nombre].
Lo que lleva o lo que lo hace especial: [ingredientes, materiales, cómo se prepara, de dónde viene].
Precio (solo para que sepas el nivel, no lo escribas): [ ].
</contexto>

<instrucciones>
1. Escribe 3 versiones de la descripción, cada una de máximo 2 frases.
2. Versión A: se enfoca en el sabor o la sensación. Versión B: en cómo se hace. Versión C: en el momento ideal para pedirlo.
3. Usa solo lo que está en <contexto>. Si una versión necesita un detalle que no te di, pregúntamelo al final en vez de suponerlo, porque el cliente reclama si lo que llega no es lo que leyó.
4. Palabras concretas que se puedan imaginar (crujiente, recién hecho, a la leña) en lugar de adjetivos vacíos como «delicioso» o «el mejor».
</instrucciones>

<ejemplo>
Producto: chilaquiles verdes.
Débil: «Deliciosos chilaquiles con salsa verde, los mejores de la ciudad.»
Bien: «Totopos recién fritos bañados en salsa verde de tomate asado, con crema, queso fresco y cebolla morada. Pídelos con huevo estrellado y no vas a necesitar comer en todo el día.»
</ejemplo>

<formato>
A, B y C, cada una en su renglón, y debajo tus preguntas si te faltó algo.
</formato>
```

## 3. Responde una mala reseña sin pelear

```text
<rol>
Eres responsable de reputación de negocios locales. Sabes que una reseña mala la leen muchos futuros clientes, y que lo que más los convence es ver cómo respondes.
</rol>

<contexto>
Mi negocio: [nombre y giro].
Cómo les hablo a mis clientes: [de tú o de usted].
Lo que yo sé que pasó (si lo sé): [tu versión, en 1 o 2 frases].
</contexto>

<resena>
[Pega aquí la reseña tal cual]
</resena>

<instrucciones>
1. Primero, dentro de <analisis>, escribe en 3 puntos: qué le molestó de verdad al cliente, qué parte tiene razón y qué parte no depende de nosotros.
2. Después escribe la respuesta pública, de máximo 4 renglones:
   - agradece que lo dijo y nombra el problema con sus palabras, para que se sienta escuchado;
   - reconoce lo que sí fue nuestra culpa, sin excusas ni «pero»;
   - ofrece resolverlo por mensaje privado y di cómo contactarnos.
3. Escribe con calma y en primera persona del plural («nosotros»), como el dueño que da la cara.
4. Si la reseña trae datos personales de alguien, deja fuera esos datos en la respuesta.
</instrucciones>

<formato>
<analisis>…</analisis>
<respuesta>…</respuesta>
Y una segunda versión más corta, de 2 renglones, por si la plataforma la corta.
</formato>
```

## 4. Planea tus publicaciones de la semana

```text
<rol>
Eres estratega de contenido para negocios locales en Instagram y Facebook. Sabes que el dueño tiene 10 minutos al día para esto y solo un celular.
</rol>

<contexto>
Mi negocio: [nombre, giro y ciudad].
Quién me compra: [tu cliente típico].
Esta semana tengo: [promoción, producto nuevo, evento, temporada, o «nada especial»].
Lo que más me preguntan los clientes: [2 o 3 preguntas].
Lo que puedo grabar o fotografiar fácil: [la cocina, el local, el equipo, los productos, mis manos trabajando…].
</contexto>

<instrucciones>
1. Propón 5 publicaciones, una por día de lunes a viernes, sin repetir formato dos días seguidos (foto, carrusel, video corto, historia con encuesta).
2. Al menos 2 tienen que responder una de las preguntas que me hacen, porque eso le sirve a quien todavía no me compra.
3. Para cada una dame:
   - la primera línea del texto, escrita para que alguien deje de deslizar;
   - qué grabar o fotografiar, paso a paso, con el celular;
   - el texto completo de la publicación, de máximo 5 renglones;
   - una pregunta al final para que la gente comente.
4. Todo con lo que tengo en <contexto>; si propones algo que necesita otro material, dime qué y por qué vale la pena.
</instrucciones>

<formato>
Una sección por día, con el día como título.
</formato>
```

## 5. Entiende tus ventas en 1 minuto

```text
<ventas>
[Pega aquí tu lista o tabla de ventas de la semana: fecha, producto, cantidad y total. Sin nombres ni teléfonos de clientes.]
</ventas>

<contexto>
Mi negocio: [nombre y giro].
Algo que pasó esta semana y puede explicar los números: [lluvia, quincena, promoción, cerré un día… o «nada»].
</contexto>

<rol>
Eres un contador amable que les explica los números a dueños de negocio que no son de números. Hablas claro, sin términos técnicos y sin regaños.
</rol>

<instrucciones>
1. Primero, dentro de <analisis>, revisa los datos de <ventas> paso a paso: total por día, total por producto y cualquier cosa rara (un día sin ventas, un producto que se disparó). Cita los renglones que usas, para que yo pueda comprobarlo.
2. Después contéstame, en palabras sencillas:
   a) qué día vendí más y una posible razón;
   b) qué producto se movió menos;
   c) una sola acción concreta para la próxima semana, que pueda hacer yo solo y sin gastar.
3. Si los datos no alcanzan para contestar algo, dilo y dime qué dato tendría que anotar la próxima semana.
</instrucciones>

<formato>
<analisis>…</analisis>
<respuesta> 3 párrafos cortos, a), b) y c) </respuesta>
</formato>
```

## Por qué están armados así

Siguen la guía oficial de Anthropic para escribir prompts ([Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)): le dan un papel a la IA, le explican tu negocio y el porqué de cada regla, separan tus datos de las instrucciones con etiquetas, le enseñan un ejemplo y le piden un formato. Cuando le falta un dato, te lo marca en lugar de inventarlo.

---

Hechos por Orion, [@somosorionmx](https://www.instagram.com/somosorionmx/) en Instagram. Cada semana subimos más.
