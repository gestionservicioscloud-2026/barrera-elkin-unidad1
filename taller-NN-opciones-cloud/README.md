# Taller 03 — Opciones cloud para un asistente legal con IA

## 1. Integrantes y grupo

- Elkin Barrera López
- Scarlet Ortiz
- Willy Mendoza
- Fecha: 2026-12-10

## 2. Descripción del proyecto

Comparamos cinco alternativas de implementación para el asistente jurídico ficticio del GAD Valle Andino. Evaluamos costos a tres años, sensibilidad y criterios de privacidad, control y disponibilidad.

## 3. Estructura de la carpeta

- `README.md`: documentación.
- `taller-opciones-cloud.xlsx`: cálculos y matriz.
- `informe/G00-informe-opciones-cloud.pdf`: informe (00 provisional).

## 4. Opciones cotizadas

| Opción | Proveedor | Producto | Precio sin IVA | Unidad | Fuente | Fecha registrada |
|---|---|---|---:|---|---|---|
| Compra de equipos | Solutek | Servidor a medida | 3500 | USD (una vez) | https://cuenca.solutekcolombia.com.co/product/solutek/computadores_workstations | 2026-12-10 |
| Compra de equipos | MTEC | RTX 3090 | 2578.252174 | USD (una vez) | https://mtec-ec.com/producto/asus-tuf-rtx3090-oc-gaming-24gb-gddr6x/ | 2026-12-10 |
| Compra de equipos | UPStore | APC SRV2KA | 595.652174 | USD (una vez) | https://www.upstore.com.ec/ | 2026-12-10 |
| Compra de equipos | Pendiente | Disco externo 2 TB | 100 | USD (una vez) | Pendiente de fuente | 2026-12-10 |
| Compra de equipos | Solutek | Garantía 5 años | 500 | USD (una vez) | https://cuenca.solutekcolombia.com.co/product/solutek/computadores_workstations | 2026-12-10 |
| IaaS | AWS | EC2 g5.8xlarge | 2.448 | USD por hora | https://aws-pricing.com/g5.8xlarge.html | 2026-12-10 |
| IaaS | AWS | EBS gp3 | 0.08 | USD por GB al mes | https://aws.amazon.com/ebs/pricing/ | 2026-12-10 |
| IaaS | AWS | EBS snapshots | 0.05 | USD por GB al mes | https://aws.amazon.com/ebs/pricing/ | 2026-12-10 |
| IaaS | AWS | Data transfer | 0.09 | USD por GB | https://aws.amazon.com/ec2/pricing/on-demand/ | 2026-12-10 |
| PaaS | AWS | ml.g5.8xlarge | 3.06 | USD por hora | https://calculator.holori.com/aws/sagemaker/ml.g5.8xlarge | 2026-12-10 |
| PaaS | AWS | S3 Standard | 0.023 | USD por GB al mes | https://aws.amazon.com/s3/pricing/ | 2026-12-10 |
| PaaS | AWS | S3 Standard | 0.023 | USD por GB al mes | https://aws.amazon.com/s3/pricing/ | 2026-12-10 |
| PaaS | AWS | Data transfer | 0.09 | USD por GB | https://aws.amazon.com/ec2/pricing/on-demand/ | 2026-12-10 |
| SaaS A · por tokens | OpenAI | GPT-4.1 mini | 0.4 | USD por millón | https://developers.openai.com/api/docs/models/gpt-4.1-mini | 2026-12-10 |
| SaaS A · por tokens | OpenAI | GPT-4.1 mini | 1.6 | USD por millón | https://developers.openai.com/api/docs/models/gpt-4.1-mini | 2026-12-10 |
| SaaS B · por usuario | OpenAI | ChatGPT Business | 25 | USD por usuario al mes | https://openai.com/business/pricing/ | 2026-12-10 |

Precios preliminares: servidor, garantía y respaldo no verificados; tarifas AWS y compromiso requieren confirmación oficial. GPT-4.1 mini figura como obsoleto en el Excel.

## 5. Resultados del TCO a 3 años

| Opción | TCO USD | Sin gastos comunes USD | Puesto |
|---|---:|---:|---:|
| Compra de equipos | 78,394.34 | 6,394.34 | 2 |
| IaaS | 99,864.35 | 27,864.35 | 4 |
| PaaS | 101,066.61 | 29,066.61 | 5 |
| SaaS A | 72,950.88 | 950.88 | 1 |
| SaaS B | 82,350.00 | 10,350.00 | 3 |

**Más barata: SaaS A.**

## 6. Sensibilidad

SaaS A gana en los cinco escenarios según los importes, aunque la columna ganadora del Excel muestra #REF!. El funcionamiento 24/7 eleva IaaS a 152666,24 USD y PaaS a 167068,97 USD. El compromiso anual eleva IaaS a 125292,56 USD.

## 7. Recomendación

Compra de equipos, provisionalmente, por 78394,34 USD y 4,10/5 en la matriz. Cuesta 5443,46 USD más que SaaS A, pero permite mantener datos y pesos del modelo bajo control local. Requiere validar garantía, disponibilidad y cotizaciones.

[Informe completo](informe/G00-informe-opciones-cloud.pdf)

## 8. Fuentes y autoevaluación

Las fuentes y fechas registradas se encuentran en la tabla de cotizaciones y la hoja 5. Se utilizó ChatGPT (OpenAI) para organizar cálculos y redactar borradores; el grupo debe revisar las fuentes y validar el contenido.

- [ ] Verificar cotizaciones pendientes y corregir #REF!.
- [x] Pesos suman 100 %.
- [ ] Validar informe, formato institucional y número de grupo.
- [ ] Realizar commits, verificar Actions y entregar enlace.
