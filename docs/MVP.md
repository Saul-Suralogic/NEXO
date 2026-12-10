# NEXO — MVP

## Objetivo
Control de asistencia y jornadas laborales para empresas mexicanas. Software primero, hardware después.

## Alcance
- Admin web: empresas, sucursales, empleados, horarios, incidencias, auditoría y permisos.
- Terminal PWA: entradas y salidas mediante PIN, mascota animada por eventos, sin IA.
- Dashboard y reportes por empleado, sucursal y periodo; exportación XLSX y PDF.
- Motor de jornadas con reglas configurables y vigencias; validar legislación antes de afirmar cumplimiento.

## Arquitectura
Monorepo npm: apps/admin (React + TypeScript), apps/terminal (PWA), apps/api (Node + TypeScript), packages/shared, packages/ui, database/migrations, database/seeds, tests. PostgreSQL local, RLS y roles no privilegiados. Toda entidad de negocio debe quedar aislada por empresa; probar con dos empresas ficticias. No confiar en empresa_id enviado por el cliente.

## Seguridad y datos
PIN con hash y límites de intentos; hora de servidor para registros en línea; eventos originales inmutables, correcciones auditadas; zona horaria por sucursal; evitar duplicados y contemplar turnos nocturnos. No almacenar biometría en el MVP. Datos ficticios en desarrollo.

## Entregas
1. Fundación y diseño visual (Plus Jakarta Sans, azul marino, azul y turquesa).
2. Base de datos y autenticación.
3. Administración y motor de asistencia.
4. Dashboard y exportaciones.
5. Terminal PWA y mascota.
6. Pruebas integrales y piloto.

## Pendientes
Validación legal, sincronización offline segura, selección de hardware y SDK, despliegue comercial. Sin servicios de pago ni IA en el MVP.
