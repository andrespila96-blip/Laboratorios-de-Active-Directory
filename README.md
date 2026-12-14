                          PORTAFOLIO TÉCNICO  |  CIBERSEGURIDAD & REDES  |  ACTIVE DIRECTORY

[ Informe Técnico y Laboratorios de Investigación: Active Directory ] 

📌 RESUMEN EJECUTIVO: 

Este documento y su repositorio asociado funcionan como un informe técnico de investigación y práctica. Documenta cómo funciona la columna vertebral de las redes corporativas (Active Directory), por qué es el objetivo número uno de los ciberataques y cómo auditar y proteger su infraestructura.


🎯 1. Objetivo del Proyecto

Analizar, desplegar y auditar entornos de Active Directory (AD) mediante laboratorios prácticos controlados. El propósito central es trascender la teoría para comprender cómo se gobiernan las identidades empresariales, detectar malas configuraciones críticas y documentar soluciones reales de endurecimiento (Hardening).


🧠 2. ¿Por qué realizamos estos laboratorios?

Más del 90% de las empresas a nivel mundial dependen de Active Directory para gestionar usuarios, equipos y permisos. Practicar en entornos simulados nos permite responder a tres necesidades reales de la industria:
[ Teoría de Redes ]   ──▶   [ Simulación de Dominio ]   ──▶   [ Detección de Fallos ]   ──▶   [ Seguridad Defensiva ]

•	🔬 Del concepto a la realidad: Configurar desde cero Controladores de Dominio (DC), Unidades Organizativas (OUs) y Políticas de Grupo (GPOs).

•	⚙️ Comprensión del ecosistema: Observar cómo interactúan protocolos críticos como DNS, Kerberos, LDAP y NTLM en una red viva.

•	🕵️ Ojo crítico de auditoría: Identificar brechas silenciosas que suelen quedar abiertas por errores humanos en entornos de producción.


🚀 3. ¿En qué nos ayuda esta práctica profesionalmente?

Dominar el funcionamiento interno de Active Directory cierra la brecha entre la administración de sistemas y la ciberseguridad moderna:
Área de Impacto	Valor Aportado al Perfil Técnico

🏢 Visión Corporativa	Entender qué activos son críticos en una empresa y cómo se controla el acceso a la información sensible.

🔍 Diagnóstico y SOC	Interpretar registros de eventos (logs), detectar comportamientos anómalos y aplicar el principio de Mínimo Privilegio.

🛡️ Gestión de Riesgos	Traducir vulnerabilidades técnicas de configuración en planes de mitigación claros y accionables.



⚠️ 4. Impacto en la Ciberseguridad: 

El Objetivo Crítico🚨 ALERTA DE RIESGO: En ciberseguridad, comprometer Active Directory equivale a tomar el control total de toda la organización. Por su diseño orientado a la interoperabilidad, cualquier fallo en su configuración se convierte en la puerta de entrada favorita para el Ransomware.
En los informes de este repositorio se estudian y mitigan los cuatro vectores de ataque más peligrosos contra AD:

•	👑 Escalada de Privilegios: Abuso de permisos mal delegados que permiten a un usuario estándar convertirse en Domain Admin.

•	🕸️ Movimiento Lateral: Uso de credenciales robadas o protocolos antiguos (NTLM) para saltar silenciosamente entre servidores.

•	📜 Abuso de Políticas (GPO): Modificación no autorizada de reglas del dominio para desplegar código malicioso de forma masiva.

•	🔑 Fallos de Autenticación: Exposición a ataques como Kerberoasting o Pass-the-Hash por contraseñas débiles o cuentas de servicio sin proteger.



📂 Cómo leer los informes
Todos los reportes detallados, capturas de evidencia y análisis paso a paso se encuentran disponibles en formato PDF en la lista superior de archivos del repositorio (haz clic sobre cualquier documento para visualizarlo directamente en pantalla).



Autor: Andrés Pila   •   Repositorio: github.com/andrespila96-blip
