# Referencias

Fuentes consultadas durante el reto, agrupadas por tema.

## Floci (AWS emulado)

- Repositorio: https://github.com/floci-io/floci
- Documentación: https://floci.io/floci
- Guía de Terraform con Floci: https://github.com/hectorvent/floci/blob/master/docs/getting-started/terraform.md
- Releases (versión fijada 2.4.0): https://github.com/floci-io/floci/releases

## Traccar

- Sitio oficial: https://www.traccar.org/
- Imagen Docker y etiquetas: https://www.traccar.org/docker/
- Archivo de configuración y variables de entorno (`CONFIG_USE_ENVIRONMENT_VARIABLES`): https://www.traccar.org/configuration-file/
- Configuración con PostgreSQL: https://www.traccar.org/postgresql/

## Terraform

- Backend S3 (estado remoto y `use_lockfile`): https://developer.hashicorp.com/terraform/language/backend/s3

## Imágenes de contenedor y cadena de suministro

- Docker Hardened Images gratuitas y open source: https://www.docker.com/press-release/docker-makes-hardened-images-free-open-and-transparent-for-everyone/
- Cambios en el catálogo de Bitnami (Broadcom): https://www.docker.com/blog/broadcoms-new-bitnami-restrictions-migrate-easily-with-docker/
- Compromiso de la cadena de suministro de Trivy y trivy-action, marzo 2026 (justifica fijar actions por SHA): https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23

## Escáneres y cadena de suministro en el CI

- Syft (SBOM): https://github.com/anchore/syft
- Grype (vulnerabilidades sobre el SBOM): https://github.com/anchore/grype
- Checkov (IaC y Dockerfile): https://www.checkov.io/
- hadolint: https://github.com/hadolint/hadolint
- gitleaks: https://github.com/gitleaks/gitleaks
- tflint y su plugin de AWS: https://github.com/terraform-linters/tflint

## GitHub

- Rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- Environments y reviewers obligatorios: https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment
- Seguridad de runners self-hosted: https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- Workflows reutilizables: https://docs.github.com/en/actions/sharing-automations/reusing-workflows
- Configuración de Dependabot: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference

## Operación

- Protocolo OsmAnd en Traccar: https://www.traccar.org/osmand/
- API de Traccar: https://www.traccar.org/traccar-api/
- `pg_dump` y `pg_restore`: https://www.postgresql.org/docs/16/app-pgdump.html
- CloudWatch `set-alarm-state`: https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/set-alarm-state.html
- `replace_triggered_by` en Terraform: https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle
