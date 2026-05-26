**PARTE 1: ESTRUCTURA JSON**
```json
{
  "titulo": "Reuso Sostenible de Electrónicos en Satélites: Reducción de Residuos Orbitales y Optimización del Ciclo de Vida",
  "folder_name": "reuso_sostenible_electronicos_satélites",
  "abstract_preliminar": "El crecimiento exponencial de constelaciones de satélites ha incrementado significativamente la generación de residuos orbitales, amenazando la sostenibilidad del entorno espacial. Este artículo examina estrategias de reuso sostenible de componentes electrónicos en satélites, integrando principios de economía circular para extender el ciclo de vida operativo, facilitar el servicio en órbita (OOS) y promover el reciclaje in-orbit. Se analizan metodologías de diseño modular, tecnologías de captura y repurposing, junto con evaluaciones de ciclo de vida (LCA) que incorporan indicadores de debris espacial (SDI). Los resultados cuantitativos demuestran reducciones potenciales en la generación de nuevos lanzamientos y mitigación de riesgos de colisión. Se discuten implicaciones regulatorias, económicas y técnicas alineadas con estándares IEEE para misiones espaciales sostenibles, proponiendo un marco integrado para la implementación industrial.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar el problema de residuos orbitales y su impacto en la sostenibilidad espacial", "Presentar los beneficios del reuso de electrónicos en el ciclo de vida satelital"],
      "subsecciones": ["1.1 Motivación y Alcance", "1.2 Contribuciones del Trabajo"],
      "insumos": ["Figura 1: Evolución de objetos en órbita", "Tabla 1: Estadísticas de debris orbital"],
      "llaves_bibtex": ["Bennett2025", "Buitrago2024"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Estado del Arte y Antecedentes",
      "objetivos": ["Revisar literatura sobre economía circular en espacio", "Analizar iniciativas existentes de mitigación y remoción de debris"],
      "subsecciones": ["2.1 Economía Circular en Órbita", "2.2 Tecnologías de Remoción Activa de Debris (ADR)", "2.3 Servicio en Órbita (OOS)"],
      "insumos": ["Tabla 2: Comparación de iniciativas ADR"],
      "llaves_bibtex": ["Leonard2023", "Yang2025", "Abubakar2025"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Metodología Propuesta",
      "objetivos": ["Definir arquitectura modular para reuso de electrónicos", "Describir framework de evaluación LCA+SDI"],
      "subsecciones": ["3.1 Diseño Modular y Repurposing", "3.2 Tecnologías de Captura y Reciclaje In-Orbit", "3.3 Evaluación Integrada de Sostenibilidad"],
      "insumos": ["Figura 2: Diagrama de arquitectura modular", "Eq. 1: Cálculo de SDI"],
      "llaves_bibtex": ["Koffler2025", "Bennett2025"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Análisis y Resultados",
      "objetivos": ["Presentar simulaciones y métricas cuantitativas", "Evaluar beneficios en reducción de residuos y eficiencia"],
      "subsecciones": ["4.1 Resultados de LCA", "4.2 Análisis de Costo-Beneficio", "4.3 Casos de Estudio"],
      "insumos": ["Tabla 3: Métricas comparativas de escenarios EoL", "Figura 3: Reducción proyectada de debris"],
      "llaves_bibtex": ["Koffler2025", "Leonard2023", "Colvin2023"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Discusión",
      "objetivos": ["Analizar limitaciones técnicas y regulatorias", "Comparar con enfoques convencionales"],
      "subsecciones": ["5.1 Desafíos de Implementación", "5.2 Implicaciones Políticas y Económicas"],
      "insumos": [],
      "llaves_bibtex": ["Abubakar2025", "Bennett2025"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar hallazgos principales", "Proponer direcciones de investigación futuras"],
      "subsecciones": ["6.1 Conclusiones", "6.2 Recomendaciones y Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Bennett2025", "Koffler2025"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Bennett2025,
  author    = {Bennett, M. M.},
  title     = {Orbital debris requires prevention and mitigation across the satellite life cycle},
  journal   = {Communications Engineering},
  volume    = {4},
  number    = {95},
  year      = {2025},
  doi       = {10.1038/s44172-025-00430-5},
  url       = {https://www.nature.com/articles/s44172-025-00430-5},
  note      = {[Online]. Available: https://www.nature.com/articles/s44172-025-00430-5}
}
```

```bibtex
@article{Buitrago2024,
  author    = {Buitrago-Leiva, J. N. and others},
  title     = {Considerations for Eco-LeanSat Satellite Manufacturing: A Sustainable Approach},
  journal   = {Sustainability},
  volume    = {16},
  number    = {12},
  pages     = {4933},
  year      = {2024},
  doi       = {10.3390/su16124933},
  url       = {https://www.mdpi.com/2071-1050/16/12/4933},
  note      = {[Online]. Available: https://www.mdpi.com/2071-1050/16/12/4933}
}
```

```bibtex
@article{Leonard2023,
  author    = {Leonard, R. and Williams, I. D.},
  title     = {Viability of a circular economy for space debris},
  journal   = {Waste Management},
  volume    = {155},
  pages     = {19--28},
  year      = {2023},
  doi       = {10.1016/j.wasman.2022.10.024},
  url       = {https://doi.org/10.1016/j.wasman.2022.10.024},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S0956053X22005104}
}
```

```bibtex
@article{Yang2025,
  author    = {Yang, Z. and others},
  title     = {Resource and material efficiency in the circular space economy},
  journal   = {Chem Circularity},
  year      = {2025},
  url       = {https://www.cell.com/chem-circularity/pdf/S3051-2948(25)00001-5.pdf},
  note      = {[Online]. Available: https://www.cell.com/chem-circularity/pdf/S3051-2948(25)00001-5.pdf}
}
```

```bibtex
@article{Abubakar2025,
  author    = {Abubakar, I. R. and others},
  title     = {Managing space debris},
  journal   = {One Earth},
  year      = {2025},
  url       = {https://pure.iiasa.ac.at/id/eprint/20700/1/1-s2.0-S2666188825004149-main.pdf},
  note      = {[Online]. Available: https://pure.iiasa.ac.at/id/eprint/20700/1/1-s2.0-S2666188825004149-main.pdf}
}
```

```bibtex
@article{Koffler2025,
  author    = {Koffler, J. and Lampariello, R. and others},
  title     = {Evaluating End-of-Life Scenarios for Satellites Using Life Cycle Assessment},
  journal   = {Proceedings of the 11th European Conference for AeroSpace Sciences (EUCASS)},
  year      = {2025},
  url       = {https://elib.dlr.de/219144/1/EUCASS2025-203.pdf},
  note      = {[Online]. Available: https://elib.dlr.de/219144/1/EUCASS2025-203.pdf}
}
```

```bibtex
@techreport{Colvin2023,
  author    = {Colvin, T. J. and others},
  title     = {Cost and Benefit Analysis of Orbital Debris Remediation},
  institution = {NASA Office of Technology, Policy, and Strategy},
  year      = {2023},
  url       = {https://www.nasa.gov/wp-content/uploads/2023/03/otps_-_cost_and_benefit_analysis_of_orbital_debris_remediation_-_final.pdf},
  note      = {[Online]. Available: https://www.nasa.gov/wp-content/uploads/2023/03/otps_-_cost_and_benefit_analysis_of_orbital_debris_remediation_-_final.pdf}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Bennett2025": {
      "razon_seleccion": "Proporciona análisis integral del ciclo de vida satelital y medidas de mitigación de debris.",
      "guia_redaccion": "Usar en 1.1 para contextualizar el problema de residuos orbitales y resaltar necesidad de prevención a lo largo del ciclo de vida, citando estadísticas y riesgos de Kessler syndrome.",
      "subseccion_destino": "1.1"
    },
    "Buitrago2024": {
      "razon_seleccion": "Enfocado en manufactura sostenible Eco-LeanSat.",
      "guia_redaccion": "Integrar en 1.2 para introducir beneficios de enfoques sostenibles en fabricación y reuso de componentes electrónicos.",
      "subseccion_destino": "1.2"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Estado del Arte y Antecedentes",
  "mapa_uso": {
    "Leonard2023": {
      "razon_seleccion": "Evalúa viabilidad económica de economía circular para debris espacial.",
      "guia_redaccion": "Citar en 2.1 para discutir viabilidad financiera y beneficios en reducción de riesgo y eficiencia de recursos.",
      "subseccion_destino": "2.1"
    },
    "Yang2025": {
      "razon_seleccion": "Analiza principios 3R (reduce, reuse, recycle) en etapas del ciclo de vida espacial.",
      "guia_redaccion": "Usar en 2.1 y 2.3 para respaldar aplicación de economía circular y OOS.",
      "subseccion_destino": "2.1"
    },
    "Abubakar2025": {
      "razon_seleccion": "Revisión de tendencias en gestión de debris incluyendo ADR e in-orbit servicing.",
      "guia_redaccion": "Emplear en 2.2 y 2.3 para contrastar tecnologías existentes y su rol en sostenibilidad.",
      "subseccion_destino": "2.2"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Metodología Propuesta",
  "mapa_uso": {
    "Koffler2025": {
      "razon_seleccion": "Introduce framework LCA combinado con Space Debris Indicator (SDI).",
      "guia_redaccion": "Fundamental en 3.3 para describir la metodología de evaluación integrada de impactos terrestres y orbitales.",
      "subseccion_destino": "3.3"
    },
    "Bennett2025": {
      "razon_seleccion": "Recomendaciones transversales de ciclo de vida.",
      "guia_redaccion": "Apoyar diseño modular en 3.1 con énfasis en prevención pre-lanzamiento y circularidad.",
      "subseccion_destino": "3.1"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Análisis y Resultados",
  "mapa_uso": {
    "Koffler2025": {
      "razon_seleccion": "Proporciona resultados comparativos de escenarios EoL.",
      "guia_redaccion": "Usar tablas y hallazgos en 4.1 para cuantificar trade-offs entre reentry controlado, natural y graveyard orbits.",
      "subseccion_destino": "4.1"
    },
    "Leonard2023": {
      "razon_seleccion": "Análisis de viabilidad circular.",
      "guia_redaccion": "Integrar en 4.2 para respaldar análisis económico de reuso.",
      "subseccion_destino": "4.2"
    },
    "Colvin2023": {
      "razon_seleccion": "Análisis costo-beneficio de remediación incluyendo reciclaje.",
      "guia_redaccion": "Citar en 4.2 y 4.3 para métricas cuantitativas de beneficios de reciclaje en propellant u otros usos.",
      "subseccion_destino": "4.2"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Abubakar2025": {
      "razon_seleccion": "Discute desafíos de implementación y tendencias futuras.",
      "guia_redaccion": "Utilizar en 5.1 para analizar barreras técnicas y regulatorias del reuso in-orbit.",
      "subseccion_destino": "5.1"
    },
    "Bennett2025": {
      "razon_seleccion": "Enfoque en políticas y mecanismos de mercado.",
      "guia_redaccion": "Emplear en 5.2 para discutir implicaciones regulatorias y fiscales.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Bennett2025": {
      "razon_seleccion": "Recomendaciones holísticas de sostenibilidad.",
      "guia_redaccion": "Sintetizar en 6.1 comparando con estado actual y enfatizando ciclo de vida completo.",
      "subseccion_destino": "6.1"
    },
    "Koffler2025": {
      "razon_seleccion": "Perspectivas de LCA y materiales innovadores.",
      "guia_redaccion": "Proponer en 6.2 trabajos futuros en integración de SDI y diseños modulares avanzados.",
      "subseccion_destino": "6.2"
    }
  }
}
```