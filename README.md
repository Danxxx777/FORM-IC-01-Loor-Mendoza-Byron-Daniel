# FORM-IC-01-Loor-Mendoza-Byron-Daniel
Investigación individual sobre la arquitectura de microservicios de la plataforma de VALORANT de Riot Games.

Estado: borrador técnico incompleto. No es una entrega terminada ni contiene análisis personal. Codex preparó la estructura LaTeX, las entradas bibliográficas y las instrucciones de compilación; Byron debe realizar la lectura, el análisis y las anotaciones personales. No se ha localizado el encuadre mediante búsqueda por nombre en el espacio de trabajo.

Principal: `informe.tex`. Compilador: pdfLaTeX; bibliografía: Biber con biblatex IEEE. Dependencias: distribución TeX (MiKTeX o TeX Live), paquetes `babel` (español), `fontenc`, `inputenc`, `cabin` (Cabin Condensed, requiere `fontaxes`), `geometry`, `graphicx`, `hyperref`, `biblatex` y `biblatex-ieee`.

```powershell
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
biber informe
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

Verificación bibliográfica por Codex (25 de noviembre de 2026): se cotejaron título, lista completa de autores, revista, año, volumen, número y páginas con Wiley para [Hassan, Bahsoon y Buyya (2022)](https://doi.org/10.1002/spe.3069), sobre escalabilidad y granularidad, y [Aderaldo y colaboradores (2025)](https://doi.org/10.1002/spe.3368), sobre evaluación de patrones de resiliencia. El segundo apareció en línea el 28 de agosto de 2024 y pertenece al volumen 55, número 1, de enero de 2025. Ambos están dentro del intervalo 28 de noviembre de 2021 a 28 de noviembre de 2026. Se conserva la forma de los nombres e iniciales publicada por la editorial. Esta comprobación no acredita lectura personal de Byron ni resultados específicos de Riot. Las tres entradas se muestran en la bibliografía mediante `\nocite`; el alumno deberá citar en su análisis las fuentes que realmente utilice.

Pendientes antes de entregar: contrastar guía, rúbrica, encuadre y restricciones de IA; leer y evaluar personalmente las fuentes seleccionadas; redactar personalmente una página de análisis excluyendo carátula y referencias; confirmar si las selecciones de texto capturadas satisfacen el requisito de subrayado/anotación de la guía; desarrollar el ejemplo conocido personalmente y la aplicación al PFC real; completar la declaración precisa de IA y volver a verificar visualmente el PDF final. Los comentarios LaTeX orientan el trabajo y no se imprimen. La ubicación de evidencia y declaración debe respetar la guía y su límite de extensión.

Validación del esqueleto: compilación pdfLaTeX + Biber + pdfLaTeX + pdfLaTeX completada. El PDF de borrador tiene seis páginas: carátula, estructura de una página sin análisis, tres páginas de evidencias y referencias. Se revisaron visualmente las páginas de evidencia. La aceptación de páginas adicionales de evidencia debe confirmarse con el docente; no se afirma cumplimiento exacto del total de páginas.

Textos completos abiertos (acceso comprobado el 28 de noviembre de 2026):

- Hassan, Bahsoon y Buyya, DOI `10.1002/spe.3069`: [PDF completo en University of Birmingham](https://pure-oai.bham.ac.uk/ws/portalfiles/portal/161494106/Softw_Pract_Exp_2022_Hassan_Systematic_scalability_analysis_for_microservices_granularity_adaptation_design_decisions.pdf). El repositorio lo identifica como PDF editorial (Version of record), con licencia CC BY. Contiene 25 páginas: ficha del repositorio y 24 páginas del artículo; esta copia usa numeración 1-24. Para la lectura: sección 3.2 (catálogo y métricas), sección 5 (análisis), sección 6 (amenazas a la validez) y sección 8 (conclusiones).
- Aderaldo y colaboradores, DOI `10.1002/spe.3368`: [manuscrito aceptado completo en Carnegie Mellon](https://acme.able.cs.cmu.edu/pubs/uploads/pdf/spe2023-resilence-bench-accepted.pdf). Contiene 21 páginas, incluidas las secciones 5.2 (método), 5.3 (resultados), 5.4 (discusión), 5.5 (amenazas a la validez) y 7 (conclusiones), además de las referencias. Coinciden título y seis autores con la publicación de Wiley; es un manuscrito previo a la maquetación definitiva, con campos editoriales provisionales, no el PDF editorial de 23 páginas. La cita conserva el año 2025, volumen 55(1), páginas 170-192 y DOI de la publicación definitiva. Para la lectura: sección 2 (patrones), sección 5 completa y sección 7. El texto íntegro está accesible sin iniciar sesión.

Cierre indicado para la actividad: 28 de noviembre de 2026, 23:59 (America/Guayaquil).

Capturas integradas: `capturas/01-lobby-valorant.png` (interfaz del juego), `capturas/02-articulo-servicios.png` (servicios) y `capturas/03-articulo-antecedente.png` (antecedente). Las dos últimas muestran el artículo oficial traducido por el navegador y fragmentos seleccionados en rojo.
