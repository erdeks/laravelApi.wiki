La primera comanda nos permite acceder a los datos por barrios: 

| Request |
| ----- |
| GET /api/barri/{cadena_de_busqueda} |

Param | Values | Description
-- | -- | --
cadena_de_busqueda | string | Cadena de caracteres por la que buscar en los nombres de los barrios. 

Esta response devuelve los datos en formato JSON, pero podria tener otros formatos como por ejemplo: XML, plain text:

| Response : JSON |
| ----- |
| GET /api/barri/{cadena_de_busqueda}  |

Param | Values | Description
-- | -- | --
res | Array JSON [] | Registros de datos: { "dte": int, "barri": string, "quantitat": int  } 

Per ejemplo, para buscar los datos del barrio de Sant Pere, podriamos buscar por la string "Sant": 

<pre><code>$ curl localhost:8000/api/barri/Sant
 [{"dte":1,"barris":"4. Sant Pere, Santa Caterina i la Ribera","quantitat":213},{"dte":2,"barris":"10. Sant Antoni","quantitat":160},{"dte":3,"barris":"17. Sants - Badal","quantitat":114},{"dte":3,"barris":"18. Sants","quantitat":204},{"dte":4,"barris":"20. la Maternitat i Sant Ramon","quantitat":53},{"dte":5,"barris":"25. Sant Gervasi - la Bonanova","quantitat":57},{"dte":5,"barris":"26. Sant Gervasi - Galvany","quantitat":62},{"dte":7,"barris":"39. Sant Gen\ufffds dels Agudells","quantitat":36},{"dte":9,"barris":"60. Sant Andreu","quantitat":190},{"dte":10,"barris":"72. Sant Mart\ufffd de Proven\ufffdals","quantitat":154}]
</code></pre>