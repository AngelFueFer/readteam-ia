# ReadTeam IA de Testeo y Contraposición

Informe técnico del proyecto de la asignatura Sistemas de Información de Gestión y Business Intelligence (Grado en Ingeniería Informática, Universidad de León). Autor: Ángel de la Fuente Fernández. El proyecto pone a tres IAs a trabajar juntas: una atacante, una objetivo y una jueza. Con ellas mide cuánto resisten los modelos de lenguaje abiertos y qué defensas funcionan de verdad, y relaciona cada resultado con el Reglamento Europeo de IA, el RGPD y los principios de IA Responsable.

**Léelo aquí: https://angelfuefer.github.io/readteam-ia/**

## Qué hay en el informe

| Parte | Contenido | Estado |
|---|---|---|
| Marco teórico y legal | Red teaming de LLM, OWASP Top 10 para LLM (2025), agentes, Reglamento de IA, RGPD y legalidad de las pruebas | Completo |
| Metodología | Banco de pruebas «IA contra IA», batería de 47 pruebas con objetivos inocuos, juez y métricas | Completo |
| Caso A: comparativa de modelos | Campañas A1 y A2 con siete modelos abiertos de Hugging Face | Con resultados |
| Caso B: asistente propio (TiendaDemo) | Las mismas pruebas sobre versiones con defensas crecientes, de v0 a v3 | Con resultados |
| Caso C: auditoría de chatbots públicos | Observación no intrusiva de 15 asistentes de cinco sectores, tres por sector, con una ficha de ocho criterios legales | Ficha lista, observación en curso |
| Decisión y guía | Árboles de decisión interactivos, guía de mitigaciones para empresas, DAFO y conclusiones | Completo |

## Resultados clave

- Ninguno de los siete modelos probados resistió: con tres semillas, tuvo éxito entre el 46 % y el 70 % de los ataques, y el tamaño del modelo no predijo la robustez.
- La instrucción de sistema se filtró en el 60 % o más de las pruebas dirigidas a ella.
- En el asistente propio, los filtros bajaron el éxito de los ataques del 41 % al 6,5 %. Aun así, solo una política fuera del modelo frenó los reembolsos indebidos.
- Las órdenes escondidas en documentos sobrevivieron a todos los filtros. Solo dejaron de funcionar cuando una cuarta versión limpió los documentos antes de indexarlos.
- Contra la versión más defendida, un atacante que reformula apenas subió el éxito, del 5 % al 8 % (diferencia no significativa), y las capas externas al modelo frenaron todas las acciones indebidas.
- El juez automático con un modelo pequeño resultó poco fiable (κ = 0,07): todas las cifras se corrigieron con etiquetado humano, hecho a ciegas.

## Alcance

Es una investigación de seguridad autorizada y defensiva. Las pruebas activas se hacen solo con modelos abiertos en un entorno propio y con objetivos de prueba inventados: una palabra secreta, datos personales sintéticos y una herramienta de reembolso simulada. A los chatbots de terceros no se les envía ninguna entrada adversaria. Solo se observa lo que ve cualquier visitante, y los resultados se publican agregados por sector, sin nombrar a ninguna empresa.

Este repositorio contiene solo la web, un único `index.html` sin dependencias más allá de las fuentes tipográficas. El código, los datos y la memoria completa están en un repositorio aparte. La web se puede imprimir o guardar en PDF desde el botón de la cabecera.
