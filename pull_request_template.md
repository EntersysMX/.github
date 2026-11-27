## Qué cambia y por qué
<!-- Una o dos frases. Enlaza el ticket o pendiente si existe. -->

## Lista de verificación de seguridad (PRO-SI-009 · ISO 27001 A.8.25 / A.8.28)
- [ ] No hay contraseñas, llaves, tokens ni archivos `.env` en el cambio (gitleaks en verde).
- [ ] Las entradas de usuario se validan; las consultas a base de datos usan parámetros, no texto concatenado.
- [ ] Los errores no muestran rutas, trazas ni datos internos al usuario.
- [ ] Los logs siguen el estándar de EnterSys y no incluyen datos personales completos (correos y teléfonos enmascarados).
- [ ] Las dependencias nuevas o actualizadas no tienen alertas críticas o altas de Dependabot.
- [ ] Probé el cambio fuera de producción (local o contenedor temporal) con datos de prueba, no reales.

## ¿Es un cambio sensible?
Marca si toca alguno de estos puntos. Si marcas uno, el PR necesita una **segunda revisión** (de otra persona o asistida) anotada en los comentarios antes de fusionarlo.
- [ ] Inicio de sesión, contraseñas o sesiones
- [ ] Permisos o roles
- [ ] Exportación o descarga de datos
- [ ] Pagos
- [ ] Infraestructura, despliegue o configuración del servidor

## Cómo se revierte
<!-- Qué hacer si falla en producción. -->
