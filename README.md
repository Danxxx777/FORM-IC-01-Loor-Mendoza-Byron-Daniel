# FORM-IC-01 | Microservicios en VALORANT

**Autor:** Byron Daniel Loor Mendoza

Análisis de la plataforma de VALORANT de Riot Games: escala, motivos de adopción de microservicios, beneficios, desafíos y aplicación al proyecto CLAB.

## Informe

[Leer el informe en PDF](informe.pdf)

Documento en formato IEEE de una columna, con clase `IEEEtran` y opciones `journal,onecolumn,10pt,a4paper`. Contiene tres páginas:

1. Portada identificativa.
2. Análisis con cinco apartados, experiencia personal y evidencia de lectura.
3. Declaración de IA y referencias.

## VALORANT: acceso y grupo

Cliente de Riot con VALORANT seleccionado y el botón **Jugar**.

![Cliente de Riot con acceso a VALORANT](capturas/08-cliente-riot-valorant.png)

Lobby de VALORANT con el grupo y la opción **Encontrar partida**.

![Lobby y grupo de VALORANT](capturas/01-lobby-valorant.png)

## Archivos

- [informe.tex](informe.tex): fuente principal del documento.
- [referencias.bib](referencias.bib): bibliografía utilizada.
- [capturas/](capturas/): imágenes originales del juego, fragmentos destacados y comprobación bibliográfica en Wiley.

El informe muestra un fragmento de [la captura del antecedente de League of Legends](capturas/05-antecedente-marcado.png). El encuadre se realiza en LaTeX y conserva intacta la imagen original.

## Compilación

Requiere MiKTeX o TeX Live con **pdfLaTeX**, **Biber**, la clase `IEEEtran` y los paquetes `inputenc`, `fontenc`, `babel` con español, `graphicx`, `hyperref`, `biblatex` y `biblatex-ieee`.

Desde la carpeta del repositorio, ejecutar en este orden:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
biber informe
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

El resultado se guarda en `informe.pdf`.

## Fuentes

- **Riot Games, Keith Gunning (2020).** [Scalability and Load Testing for VALORANT](https://www.riotgames.com/en/news/scalability-and-load-testing-valorant).
- **Hassan, Bahsoon y Buyya (2022).** *Systematic scalability analysis for microservices granularity adaptation design decisions*. [DOI: 10.1002/spe.3069](https://doi.org/10.1002/spe.3069) · [Texto completo editorial en Birmingham](https://pure-oai.bham.ac.uk/ws/portalfiles/portal/161494106/Softw_Pract_Exp_2022_Hassan_Systematic_scalability_analysis_for_microservices_granularity_adaptation_design_decisions.pdf).
- **Aderaldo y colaboradores (2025).** *A declarative approach and benchmark tool for controlled evaluation of microservice resiliency patterns*. [DOI: 10.1002/spe.3368](https://doi.org/10.1002/spe.3368) · [Manuscrito aceptado completo en Carnegie Mellon](https://acme.able.cs.cmu.edu/pubs/uploads/pdf/spe2023-resilence-bench-accepted.pdf). Publicado inicialmente en línea en 2024; volumen definitivo de enero de 2025.
