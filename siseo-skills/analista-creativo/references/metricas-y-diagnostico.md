# Métricas, umbrales y diagnóstico

## Fórmulas (Meta)
| Métrica | Fórmula | Qué mide |
|---|---|---|
| Hook rate | reproducciones de 3 s ÷ impresiones × 100 | ¿La apertura para el scroll? |
| Gancho 2 s (por anuncio, con el conector) | reproducciones continuas de 2 s ÷ impresiones × 100 | Sustituto cuando no hay 3 s por anuncio; no se compara con benchmarks de 3 s |
| Hold rate | ThruPlays ÷ reproducciones de 3 s × 100 | ¿Siguen viendo después del gancho? |
| Retención por tramos | reproducciones al 25/50/75/100 % ÷ reproducciones de 3 s | ¿En qué momento se van? |
| CTR de enlace | clics en el enlace ÷ impresiones × 100 | ¿La oferta y el CTA mueven a actuar? |
| CPC de enlace | gasto ÷ clics en el enlace | Coste del interés |
| Conversión de página/formulario | contactos ÷ clics en el enlace (o aperturas del formulario) | ¿La página cumple lo que promete el anuncio? |
| CPL | gasto ÷ contactos | Coste del contacto (no de la venta) |
| % cualificados | contactos que encajan (CRM) ÷ contactos | ¿Atrae a la persona correcta? |
| Coste por cualificado | gasto ÷ contactos cualificados | **La métrica que decide** |
| Coste por cita / venta | gasto ÷ citas (o ventas) del CRM | Lo que paga el negocio |

Notas de Meta: una reproducción de 3 s cuenta a los 3 s o al 97 % si el vídeo es más corto; un ThruPlay es ver el vídeo entero o 15 s. Meta marca el hook rate como métrica «en desarrollo» y no publica objetivo. El hook rate es solo de vídeo; en imagen, mira CTR y conversión.

## Referencias externas (orientativas, no son de Meta)
- Hook rate: media de 25,44 % en 88.329 anuncios de vídeo de venta (Billo, 1.er semestre 2026); mediana de 20,9 % por anuncio (Biddyco, 479 anuncios, jun-ago 2026). Agencias: <20 % flojo, ≥30 % bueno.
- Hold rate (ThruPlays ÷ 3 s): las agencias sitúan «bueno» en 40-50 %; depende mucho de la duración.
- Siempre por delante: **la mediana de la propia cuenta** en el mismo formato y ubicación.

## Umbrales antes de juzgar (por anuncio)
- Gancho: ≥1.000 impresiones para leer el hook rate.
- Contactos: gasto ≥ 2× el CPL objetivo sin ningún contacto → candidato a apagar. Con 1-2 contactos, aún no hay señal.
- Calidad: ≥10 contactos con estado en el CRM para hablar de % de cualificados.
- Aprendizaje: no tocar un anuncio o conjunto con <7 días salvo error claro (rechazo, mensaje equivocado, gasto disparado).
- Si el cliente gasta poco (300-500 €/mes), se juzga por **ángulo agregado** (sumando anuncios del mismo ángulo), no anuncio a anuncio.

## Diagnóstico: el primer eslabón que falla es la causa
| Síntoma | Dónde se rompe | Qué se cambia (mantén lo demás) |
|---|---|---|
| Hook rate bajo | Apertura | Primer plano, primera frase, texto en pantalla, movimiento. Probar otro tipo de gancho con el mismo ángulo |
| Buen hook, hold bajo | Cuerpo | Promesa del gancho no se cumple pronto, ritmo lento, relleno. Recortar y llegar antes al valor |
| Buen hold, CTR bajo | Oferta / CTA | Oferta poco clara o poco deseable, CTA débil o doble, falta prueba |
| Buen CTR, conversión baja | Página o formulario | Falta de coherencia anuncio → página, página lenta, formulario largo, pregunta confusa |
| Buen CPL, pocos cualificados | Ángulo o filtro | El ángulo atrae a la persona equivocada (curiosos, «gratis»). Endurecer filtro en texto y formulario, cambiar ángulo |
| Buenos cualificados, pocas citas | Seguimiento | No es el anuncio: velocidad de respuesta, guion, agente de WhatsApp. Pasar a ventas |
| Todo bajaba tras ir bien | Fatiga | Frecuencia alta y CTR cayendo semana a semana. Nueva variación de concepto del mismo ángulo ganador |

## Columnas para exportar de Ads Manager (si no hay conector)
Nombre del anuncio, ID del anuncio, gasto, impresiones, alcance, frecuencia, reproducciones de vídeo de 3 segundos, ThruPlays, reproducciones al 25 %, 50 %, 75 % y 100 %, clics en el enlace, CTR (porcentaje de clics en el enlace), resultados, coste por resultado. Desglose por día si se quiere ver fatiga.
