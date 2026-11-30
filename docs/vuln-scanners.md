# Escáneres de vulnerabilidades: Trivy vs Syft + Grype

Comparación de las bases de vulnerabilidades de ambos escáneres, para justificar la elección del job `image-scan` del CI. Revisado en noviembre de 2026 con la documentación oficial de cada proyecto.

## Resumen

| Aspecto | Trivy (Aqua Security) | Grype (Anchore) |
|---|---|---|
| Base de datos | `trivy-db` (más `trivy-java-db` para JARs) | `vulnerability.db` (SQLite), construida con `vunnel` + `grype-db` |
| Frecuencia de reconstrucción | Cada 6 horas | Diaria |
| Distribución | Artefacto OCI en GHCR, Docker Hub y ECR Public; por defecto intenta primero `mirror.gcr.io` | Listado público de bases con checksum SHA-256 por archivo |
| Selección de severidad | Prefiere la del proveedor (distro/ecosistema); si no hay, usa CVSS y luego NVD | Normaliza la del proveedor a una escala común; si no hay, usa NVD |
| Rol de NVD | Respaldo de severidad | Fuente propia con matching por CPE en todos los ecosistemas |
| Priorización | Por severidad | Por severidad, más EPSS, KEV y risk score |
| Entrada SBOM | Sí (CycloneDX, SPDX) | Sí, flujo nativo con Syft (`grype sbom:./sbom.json`) |
| VEX | Sí | Sí (OpenVEX) |
| Uso offline | `--download-db-only` / `--skip-db-update` | `grype db update` / validación de antigüedad de la base |
| Alcance de la herramienta | Imagen, IaC, secretos, licencias, SBOM, Kubernetes | Solo vulnerabilidades (el SBOM lo genera Syft) |

## Fuentes por sistema operativo

| Distribución | Trivy | Grype |
|---|---|---|
| Alpine | secdb | SecDB |
| Debian | Security Bug Tracker y OVAL | Security Tracker |
| Ubuntu | Ubuntu CVE Tracker | Ubuntu CVE Tracker |
| RHEL / CentOS | OVAL y Security Data | Security Data API |
| Amazon Linux | ALAS | ALAS |
| Oracle Linux | Sí | Sí |
| SUSE / openSUSE | Sí | SLES (OVAL) |
| AlmaLinux | Sí | OSV de AlmaLinux |
| Rocky Linux | Sí | Apollo API |
| Azure Linux (CBL-Mariner) | Sí | OVAL de Microsoft |
| Wolfi / Chainguard | secdb | Sí |
| Photon OS, Arch Linux, MinimOS, Echo | Sí | Echo y MinimOS en `vunnel`; Photon y Arch no figuran |

## Fuentes por ecosistema de lenguaje

| Ecosistema | Trivy | Grype |
|---|---|---|
| Java (Maven) | GitHub Advisory Database + `trivy-java-db` para identificar JARs | GitHub Security Advisories |
| Go | GitHub Advisory Database + Go Vulnerability Database | GitHub Security Advisories |
| Python, npm, Ruby, PHP, .NET | GitHub Advisory Database + bases propias del ecosistema (Ruby Advisory DB, PHP Security Advisories, Node.js Security WG) | GitHub Security Advisories |
| Rust | OSV (crates.io) | GitHub Security Advisories |
| C/C++ | GitLab Advisories Community (con un mes de retraso) | NVD por CPE |
| Dart, Elixir, Swift | GitHub Advisory Database | GitHub Security Advisories |
| GitHub Actions | No figura | GitHub Security Advisories |
| Paquetes de Bitnami | No figura | Bitnami Vulnerability Database |
| Kubernetes | Feed oficial de CVEs de Kubernetes | No figura |

## Lo que importa para la imagen de Traccar

La imagen es `traccar/traccar:6.17.0-alpine`: paquetes de Alpine más una aplicación Java con sus JARs.

- **Paquetes de Alpine.** Las dos herramientas usan la misma fuente (Alpine secdb). Esa fuente no trae severidad, así que ambas la completan con NVD. Resultado esperado: hallazgos muy parecidos.
- **JARs de Java.** Las dos consultan GitHub Advisories para Maven. Cambia cómo identifican el JAR: Trivy busca el hash en `trivy-java-db`; Syft lee los metadatos del propio JAR (`pom.properties`, `MANIFEST.MF`). Un JAR sin metadatos puede quedar sin identificar en uno y no en el otro.
- **NVD por CPE (Grype).** Detecta software que no viene de un gestor de paquetes, pero es la vía más propensa a falsos positivos. Las fuentes de cada distribución o ecosistema son más precisas porque usan la versión nativa del paquete.

## Conclusión

La cobertura de las dos bases es equivalente para esta imagen: las fuentes principales (Alpine secdb y GitHub Advisories) son las mismas. Trivy reconstruye su base más seguido (cada 6 horas frente a diaria) y cubre más alcances en una sola herramienta. Grype aporta priorización con EPSS y KEV y un flujo centrado en el SBOM.

Se eligió **Syft + Grype** por el flujo de SBOM, no por la calidad de la base: el inventario de paquetes queda como artefacto versionado de cada imagen y se puede volver a escanear la imagen de Prod sin reconstruirla, por ejemplo con un workflow programado. Trivy es una alternativa equivalente. El incidente GHSA-69fq-xp46-6x23 no es un motivo del cambio; el control contra ese riesgo es fijar las actions por SHA (ver SEC-09).

## Fuentes

- Trivy, fuentes de datos de vulnerabilidades: https://trivy.dev/latest/docs/scanner/vulnerability/
- Trivy, configuración de las bases de datos: https://trivy.dev/latest/docs/configuration/db/
- trivy-db (frecuencia de reconstrucción): https://github.com/aquasecurity/trivy-db
- Grype, repositorio: https://github.com/anchore/grype
- Grype, fuentes de datos: https://oss.anchore.com/docs/guides/vulnerability/data-sources/
- Arquitectura de grype-db y vunnel (flujo diario): https://oss.anchore.com/docs/architecture/grype-db/
- vunnel (proveedores): https://github.com/anchore/vunnel
