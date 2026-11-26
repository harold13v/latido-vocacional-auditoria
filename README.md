# Reglas y archivos — Auditoría LV 2026-11-26

**Modo:** extracción solo GET/SELECT, sin modificar campañas, Hotmart, servicios ni BD. Se escribieron únicamente archivos en esta carpeta. Corte de datos: 2026-11-25 23:59 America/Bogota para Meta/landing y últimos eventos webhook disponibles; el servidor estaba en 2026-11-26 00:20 Bogotá. USD; gasto Meta COP convertido con última TRM oficial vigente para cada día (`caché local de TRM`, origen datos.gov.co 32sa-8pi3). No se usó TRM actual para días pasados.

## Limpieza y límites
- Meta: sólo tres campañas con nombre LV, IDs documentados en los CSVs; GET Graph v27 `insights`/`activities`. `meta_purchases` y `meta_checkouts` seleccionan **una sola** acción pixel/offsite por fila, no suman alias (`purchase`/`omni_purchase`). Son atribuciones Meta y **no** ventas Hotmart. `meta_*_daily.csv` por breakdown no se suma a `meta_ad_daily.csv`, pues representa la misma pauta. `meta_ads.csv` se usa sólo como proxy, no ROAS. Fecha en zona de cuenta `America/Bogota`.
- Hotmart: producto principal 8718193. Deduplicar por transacción/producto/evento es responsabilidad del índice del receptor; el CSV agregado no contiene identificadores ni payload. Test/QA por regla de correo interno **solo en memoria**: regex `test|prueba|qa|demo|example|mailinator|yopmail` (sin distinguir mayúsculas) y excluir producto 8686450 (antiguo/QA); `PURCHASE_COMPLETE` no es venta nueva. Esta regla **no garantiza** detectar todos los tests; por ello aprobaciones restantes son candidatas, no ventas reales certificadas. Los reembolsos se muestran, pero no se resta importe inexistente. No se exporta correo, teléfono, hash de correo, nombre ni transacción.
- Bots/headless: `landing_funnel` registra JS sin user-agent/IP y los JSONL omiten UA/IP por diseño; **no es posible excluir retroactivamente de forma verificable bots, headless o QA de esas fuentes**. Los conteos de la landing son descriptivos y NO se usan como cohorte financiera ni para afirmar ROAS limpio. La auditoría hizo GET HTML/HEAD sin ejecutar JS y no generó eventos de funnel. Meta aplica sus propios filtros; no se reetiquetan como tráfico humano verificado.
- `visitas`: 1 registro por `día Bogotá + ID visita` con `page_view`; eventos posteriores unidos por ID. Puede repetir persona entre días y omite ID con Global Privacy Control. `profesiones`: última categoría por ID visita. `avatar_categories.csv` son visitas autodeclaradas, no leads/compras. Nulos se dejan vacíos, no cero. Categorías agregadas: mental→Psicología, coach→Coaching, salud→Enfermería/salud, holistica→Terapias holísticas, educacion→Docencia, social→Trabajo social, resto→Otra, sin respuesta→No responde.
- Match de comprador: alto requiere SCK con ad ID y botón que coincida con `checkout_click` del mismo ID hasta 30 min antes de aprobación; medio requiere ad ID y ventana ≤30 min pero botón faltante; sin match en otro caso. **Ninguno se puede aplicar aquí:** webhook casi siempre carece de SCK y JSONL de clic no guarda SCK/ad ID. No se fuerza vínculo por hora/día o profesión. Si se implementa export por persona, usar SHA-256 de correo normalizado con sal privada fuera del repositorio, jamás correo/teléfono en CSV.
- `gross_price_proxy_usd` = candidatas × precio nominal US$18 antes de 11-nov, ×US$22 después. **NO es ingreso observado**, ni neto, ni ROAS. `net_roas` vacío por diseño. El puente es identidad algebraica descriptiva entre dos ventanas, no atribución causal ni cohortes conciliadas.
- A/B: variante A/B `landing_funnel` = 0 filas. No calcular p-value. “Min 4” no está instrumentado; `sales_reveal` no lo representa. No hay inferencia de navegador ni VTurb.

## Archivos
- `AUDITORIA_LV.md`: informe secciones 0–7, fuente/periodo/n por tabla.
- `source_inventory.csv`: inventario y límites.
- `meta_ad_daily.csv`, `meta_daily.csv`, `meta_campaigns.csv`, `meta_adsets.csv`, `meta_ads.csv`: gasto y eventos de píxel Meta.
- `meta_country_daily.csv`, `meta_placement_daily.csv`, `meta_device_daily.csv`, `meta_age_gender_daily.csv`: cortes Meta, mismos gastos, no aditivos entre archivos.
- `meta_activities.csv`, `releases.csv`: cambios de pauta y aplicación.
- `funnel_daily.csv`, `funnel_device.csv`, `avatar_funnel.csv`, `avatar_categories.csv`: tráfico propio, no personas/compras.
- `hotmart_webhook_aggregate.csv`: eventos por día/producto/evento/test-pattern; no importes.
- `timeline_daily.csv`, `timeline_weekly.csv`, `bridge_proxy.csv`, `scenarios.csv`: proxy, puente y supuestos condicionales.
- `unit_economics.csv`, `buyer_match_summary.csv`, `data_gaps.csv`: fórmulas, imposibilidad de match y brechas.
- El extractor interno de lectura no se publica porque contiene rutas de infraestructura.

## Fuentes externas consultadas
[Hotmart autenticación](https://developers.hotmart.com/docs/en/start/app-auth) · [Historial de ventas](https://developers.hotmart.com/docs/es/v1/sales/sales-history) · [Cart abandonment webhook](https://developers.hotmart.com/docs/en/2.0.0/webhook/cart-abandonment-webhook/) · [Ley 2300 texto oficial](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=213990).
