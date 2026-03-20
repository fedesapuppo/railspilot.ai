# Caso 2: Redactor de informes de obra para EPM desde un teléfono

Un director de obra necesita generar informes de avance de obra. Hoy lo hace a mano o lo posterga. La idea es que desde el teléfono pueda sacar fotos, dictar notas, y que un asistente arme el informe con formato, lo cruce contra el cronograma, y marque dónde hay desvíos. El director revisa y firma en vez de redactar.

## Lo que necesito que me preguntes antes de escribir

- Qué es EPM en este contexto (constructora, ente público, estándar de informes)
- Qué formato y campos lleva un informe de obra típico de este cliente
- Si hay requerimiento regulatorio o de formato que lo condicione
- Qué tan real es esto: ¿ya se implementó, está en proceso, o es un caso propuesto?
- Qué dolor concreto resuelve: ¿el director no hace informes, los hace tarde, los hace mal, o las tres cosas?
- Números si los hay: cuántos informes por semana/mes, cuánto tarda hoy, cuánto tardaría con el sistema

## Notas para el diagrama

Pensar en un flujo visual simple: teléfono (foto + audio) → procesamiento → informe borrador → revisión humana → informe final. Puede ser un diagrama de flujo horizontal o vertical.
