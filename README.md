# PrevalencIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25698507.svg)](https://doi.org/10.5281/zenodo.25698507)

Estima el VPP, calcula las medidas y explora la prevalencia. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/prevalencia/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Ofrece três casos ficticios y agregados con la misma tabla: VP=80, FP=90, FN=20 y VN=810; sus prevalencias objetivo son 0,5 %, 5 % y 20 %.
- Permite introducir una tabla propia con VP, FP, FN y VN como enteros no negativos, y elegir una prevalencia entre 0,1 % y 99 %, incluidos ambos extremos.
- Pide registrar una estimación del VPP antes de mostrar medidas o gráfico. Calcula sensibilidad, especificidad, VPP y VPN observados, LR+ y LR−, y VPP y VPN reajustados a la prevalencia elegida.
- Presenta las fórmulas y sustituciones paso a paso, compara la estimación inicial con el resultado y grafica el VPP reajustado entre 0,1 % y 99 %, marcando la prevalencia elegida.
- Calcula intervalos de confianza del 95 % mediante Wilson para proporciones y mediante el método logarítmico para razones de verosimilitud cuando sean estimables. Indica los resultados no estimables o infinitos y aclara que el VPP y el VPN reajustados no incluyen intervalo de confianza.
- Pide una interpretación propia antes de ofrecer retroalimentación inmediata de IA en forma de pregunta y pista. Sin clave, incluye un ejemplo funcional de pregunta y pista.
- Funciona en español, inglés y portugués, en un único archivo HTML adaptable a móvil y escritorio. No ofrece exportación.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador y se envía únicamente al proveedor elegido. No hace falta servidor.

## Privacidad

Durante la sesión, la memoria del navegador conserva el idioma, la pantalla, el caso o modalidad, la tabla, la prevalencia, la estimación, los resultados calculados, la interpretación escrita y la respuesta de IA. Si se solicita retroalimentación, solo se envía al proveedor elegido el texto de la interpretación, tras enmascarar posibles datos personales; no se envían la tabla ni la prevalencia. La app no solicita datos personales ni datos de pacientes reales. Cada estudiante aporta su propia clave de OpenAI, Gemini o Claude si desea usar esos servicios.

## Límites

- Los casos son ficticios y agregados. La app no ofrece diagnósticos sobre pacientes reales; no introduzcas datos personales ni información de pacientes.
- La retroalimentación de IA puede ser incompleta o equivocada. Contrástala con los contenidos de la asignatura y con las fórmulas mostradas por la app.
- Los valores predictivos reajustados dependen de la prevalencia elegida y se muestran sin intervalo de confianza; no son los valores predictivos observados directamente en la tabla.
- Si faltan observaciones para una medida, o una razón de verosimilitud no puede estimarse o es infinita, la app lo indica. Revisa siempre los datos de entrada y la interpretación clínica.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *PrevalencIA* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25698507

## Licencia

MIT (software). Véase [LICENSE](LICENSE).

---
Creada con ForjaIA siguiendo el método Forja.
