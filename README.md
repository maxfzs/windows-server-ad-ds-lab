# Laboratorio de Active Directory con Windows Server 2022

Montaje de un dominio de Active Directory con dos controladores de dominio en VirtualBox, siguiendo el proyecto guiado [*Administer Active Directory Domain Services*](https://learn.microsoft.com/en-us/training/modules/guided-project-administer-active-directory-domain-services/) de Microsoft Learn, que prepara para la credencial Applied Skills del mismo nombre, que aprobé en diciembre de 2026.

Lo documenté para tener mis propias notas de lo que hice y por qué, y para no quedarme en seguir pasos sin entenderlos. Los nombres del dominio, las OUs y los usuarios (Tailwind Traders, Sydney, Melbourne...) son los de la guía. No publico ninguna contraseña del laboratorio, y las capturas están recortadas.

**Lo que hay en el laboratorio:**

- Dos servidores Windows Server 2022: uno promovido a controlador de dominio con un bosque nuevo, y otro unido al dominio y promovido después a segundo controlador.
- Transferencia de un rol FSMO y un sitio de AD con su subred.
- OUs, usuarios, un grupo, delegación de permisos, atributos y ciclo de vida de cuentas.
- Política de contraseñas del dominio, política granular para Domain Admins y Papelera de reciclaje de AD.
- Restricción de NTLM, auditoría de cuentas y derechos de usuario con GPO.

## Entorno

| | |
|---|---|
| PC anfitrión | Windows Home, 8 GB de RAM |
| Hipervisor | VirtualBox (Hyper-V no está disponible en Windows Home) |
| Servidores | Windows Server 2022 Standard Evaluation (Desktop Experience), 2 GB de RAM cada uno |
| Red | Red NAT de VirtualBox llamada `NATSwitch`, `10.10.10.0/24`, sin DHCP |
| Dominio | `tailwindtraders.internal` |

```
          Red NAT de VirtualBox: 10.10.10.0/24
 ┌──────────────────────┐        ┌──────────────────────┐
 │ TAILWIND-DC1         │        │ TAILWIND-MBR1        │
 │ 10.10.10.10          │◄──────►│ 10.10.10.20          │
 │ Controlador de       │        │ Controlador de       │
 │ dominio (1.º)        │        │ dominio (2.º)        │
 └──────────────────────┘        └──────────────────────┘
        Replicación del directorio entre ambos
```

## Parte 1: Preparación del entorno (fases 1 a 6)

### Fase 1: Red de VirtualBox

Creé una Red NAT llamada `NATSwitch`, con el rango `10.10.10.0/24` y sin DHCP, y puse el adaptador 1 de cada máquina en esa red. También desactivé la instalación desatendida de VirtualBox para elegir yo cada opción del instalador.

*Por qué:* con una Red NAT las máquinas se ven entre sí y salen a Internet. Con el NAT normal cada una queda aislada, y eso no sirve para un dominio. Sin DHCP porque los servidores llevan IP fija.

![Lista de Redes NAT de VirtualBox con NATSwitch y su rango](fase-01-red-nat-natswitch-1.png)

![Adaptador 1 de TAILWIND-DC1 conectado a la Red NAT](fase-01-adaptador-red-vm-1.png)

### Fase 2: TAILWIND-DC1 e instalación de Windows Server

Creé la VM con 2 GB de RAM y 50 GB de disco, y instalé Windows Server 2022 Evaluation desde la ISO. Elegí *Standard Evaluation (Desktop Experience)*, que incluye el entorno gráfico (la otra opción, Server Core, no).

Con 8 GB en mi PC, 2 GB por máquina era lo que permitía tener las dos encendidas a la vez.

![Resumen de la VM en VirtualBox: RAM, disco, ISO y Red NAT](fase-02-resumen-VM-dc1-1.png)

### Fase 3: IP fija en DC1

Le puse IP `10.10.10.10`, máscara `255.255.255.0`, puerta de enlace `10.10.10.1` y, como DNS temporales para tener Internet, `1.1.1.1` y `8.8.8.8`. Después renombré el equipo a `TAILWIND-DC1`.

*Por qué:* un controlador de dominio necesita IP fija, porque el resto de equipos lo localiza por ahí. Y conviene ponerle el nombre definitivo antes de promoverlo, porque cambiarlo después da problemas.

![Propiedades IPv4 de DC1 con IP, máscara, puerta de enlace y DNS](fase-03-ip-fija-dc1-1.png)

![ipconfig en DC1 con la IP 10.10.10.10](fase-03-ipconfig-dc1-1.png)

### Fase 4: Instalar AD DS y crear el dominio

Instalé el rol Active Directory Domain Services y lo promoví con la opción *Add a new forest* para `tailwindtraders.internal`, con su contraseña de DSRM y el DNS que propone el asistente. Tras el reinicio, inicié sesión como `TAILWINDTRADERS\Administrator`.

*Por qué:* instalar el rol solo añade el software. La promoción es lo que convierte el servidor en controlador de dominio y crea el dominio. Es un bosque nuevo porque todavía no existe ningún dominio al que unirse.

![Aviso del Administrador del servidor para promover el servidor a controlador de dominio](fase-04-promocion-dominio-pendiente-1.png)

![Pantalla de inicio de sesión como TAILWINDTRADERS\Administrator tras la promoción](fase-04-login-dominio-dc1-1.png)

### Fase 5: TAILWIND-MBR1 como servidor miembro

Creé la segunda VM desde cero, con la misma ISO y la misma red, y le puse IP `10.10.10.20`. Como DNS preferido le puse el propio DC1 (`10.10.10.10`).

*Por qué:* no clono DC1 porque copiar un servidor ya promovido duplica identificadores internos de Windows. Y el DNS apunta al controlador porque ahí están los registros que dicen dónde está el servicio de autenticación del dominio: con otro DNS, MBR1 no encontraría el dominio.

![ipconfig en MBR1 con la IP 10.10.10.20](fase-05-ipconfig-mbr1-1.png)

### Fase 6: Unir MBR1 al dominio

Con DC1 encendido, uní MBR1 al dominio `TAILWINDTRADERS` con la cuenta de administrador del dominio y reinicié.

*Por qué:* al unirse se crea una cuenta de equipo en AD y se establece la relación de confianza con el controlador. A partir de ahí el servidor acepta cuentas del dominio y recibe sus GPO. Por eso DC1 tiene que estar encendido en ese momento.

![Administrador del servidor de MBR1 con el dominio tailwindtraders.internal](fase-06-mbr1-unido-al-dominio-1.png)

## Parte 2: Controladores de dominio (fases 7 a 9)

### Fase 7: MBR1 como segundo controlador

Instalé AD DS en MBR1 y lo promoví con *Add a domain controller to an existing domain*, autenticándome con la cuenta de administrador del dominio y poniéndole su propia contraseña de DSRM.

*Por qué:* con dos controladores hay redundancia: si uno se cae, el otro sigue autenticando, y los dos replican el directorio entre sí. La opción es "existing domain" porque el dominio ya existe. La prueba de que funcionó está en la fase siguiente: solo un controlador de dominio puede tener un rol FSMO.

![Asistente de promoción con Add a domain controller to an existing domain](fase-07-asistente-segundo-dc-1.png)

### Fase 8: Transferir el rol RID Master

Desde MBR1, en Usuarios y equipos de Active Directory, abrí *Operations Masters*, pestaña RID, y pasé el rol de DC1 a MBR1. Lo comprobé con `netdom query fsmo` y con `Get-ADDomain | Select-Object RIDMaster`.

*Por qué:* el RID Master reparte a los controladores los bloques de identificadores con los que se crean los objetos nuevos. Solo puede tenerlo un controlador a la vez. Esto es una transferencia planificada, con los dos controladores sanos, que es lo que se hace antes de apagar o reemplazar el servidor que tiene el rol. Si el controlador con el rol se rompe para siempre, lo que se hace es una toma forzada (*seize*), que es otra cosa.

| Rol | Ámbito | Qué hace | Dónde está |
|---|---|---|---|
| Schema Master | Bosque | Controla el esquema (qué tipos de objetos existen) | DC1 |
| Domain Naming Master | Bosque | Controla agregar o quitar dominios del bosque | DC1 |
| PDC Emulator | Dominio | Hora del dominio, cambios de contraseña, bloqueos de cuenta y edición de GPO por defecto | DC1 |
| **RID Master** | Dominio | Reparte bloques de identificadores a los controladores | **MBR1** |
| Infrastructure Master | Dominio | Mantiene referencias a objetos de otros dominios | DC1 |

Casi todo lo cotidiano (crear usuarios, OUs, grupos) se puede hacer desde cualquiera de los dos controladores, porque el cambio se replica. El rol solo importa para tareas concretas.

![Salida de netdom query fsmo y Get-ADDomain con el RID Master en MBR1](fase-08-fsmo-rid-master-1.png)

### Fase 9: Sitio Sydney y su subred

En Sitios y servicios de Active Directory, desde DC1, creé el sitio `Sydney` (vinculado a `DEFAULTIPSITELINK`) y le asocié la subred `172.16.1.0/24`.

*Por qué:* un sitio representa una ubicación física, y la subred le dice a AD qué IPs pertenecen a ella. Así los equipos encuentran el controlador más cercano y se organiza la replicación. En mi laboratorio no cambia nada funcional, porque las máquinas están en `10.10.10.0/24`: es un ejercicio de configuración.

![Sitios y servicios de AD con el sitio Sydney y su subred](fase-09-unidad3-sitio-sidney-creado-1.png)

## Parte 3: Usuarios, grupos y permisos (fases 10 a 15)

### Fase 10: OUs

Creé tres unidades organizativas bajo el dominio: `Sydney`, `Melbourne` y `Brisbane`.

*Por qué:* una OU sirve para organizar usuarios, grupos y equipos, y sobre todo para delegar tareas y aplicar GPO solo a ese conjunto de objetos.

![Árbol del dominio con las tres OUs](fase-10-unidad4-OUs-creadas-1.png)

### Fase 11: Usuarios

Creé el usuario `SydneyContractor` en la OU Sydney, con la cuenta configurada para que expire el 1 de enero de 2030. Copié ese usuario para crear `MelbourneContractor` y `BrisbaneContractor`, y los arrastré a sus OUs.

*Por qué:* a los contratistas se les suele poner fecha de fin, y así la cuenta deja de funcionar sola. Al copiar un usuario, el nuevo parte de la configuración del original, pero se crea en la misma OU, por eso hay que moverlo.

Lo comprobé con PowerShell:

```powershell
Get-ADUser -Filter 'Name -like "*Contractor*"' -Properties AccountExpirationDate | Select-Object Name, DistinguishedName, AccountExpirationDate
```

Devuelve los tres usuarios, cada uno en su OU.

![Pestaña Account de SydneyContractor con la fecha de expiración](fase-11-creacionusuario-expiracion-1.png)

El primer intento del comando falló con un error de sintaxis: me faltaba una comilla doble de cierre en el filtro. PowerShell indica la posición donde empieza el problema, así que lo corregí y funcionó.

![Primer intento de Get-ADUser con error de sintaxis](fase-11-powershell-error-1.png)

![Get-ADUser corregido, con los tres usuarios Contractor en su OU](fase-11-powershell-solucionado--1.png)

### Fase 12: Grupos

Creé en la OU Sydney el grupo de seguridad `Sydney Administrators`, con ámbito Universal. Añadí a `SydneyContractor` a ese grupo y al grupo integrado `Protected Users`.

*Por qué:* los permisos se asignan a grupos y no a personas, así que cuando alguien entra o sale de un puesto solo cambia de grupo. *Protected Users* añade protecciones a la cuenta: no puede autenticarse con NTLM, no se guardan sus credenciales en caché y los tickets de Kerberos duran menos. La contrapartida es que nada que dependa de NTLM funcionará con esa cuenta.

![Pestaña Member Of de SydneyContractor con Sydney Administrators y Protected Users](fase-12-member-of2-1.png)

### Fase 13: Delegación de permisos

Sobre la OU Sydney usé el asistente *Delegate Control* y delegué al grupo `Sydney Administrators` la tarea "Reset user passwords and force password change at next logon".

*Por qué:* es el principio de mínimo privilegio. Ese grupo puede restablecer contraseñas solo en esa OU, sin ser administrador del dominio.

![Delegación de control sobre la OU Sydney al grupo Sydney Administrators](fase-13-delegacion-permisos-1.png)

### Fase 14: Atributo City y búsqueda

En las propiedades de `SydneyContractor`, pestaña Address, puse City = Sydney. Después busqué con *Find* (pestaña Advanced: campo User > City, condición *Is (exactly)*, valor `Sydney`) y el usuario apareció en los resultados.

*Por qué:* los atributos son los datos de cada objeto, y poder buscar por ellos permite localizar usuarios por ciudad, departamento u otro criterio. Es algo habitual en soporte y en auditorías.

![Búsqueda por City = Sydney con SydneyContractor en los resultados](fase-14-busqueda-city-1.png)

### Fase 15: Deshabilitar una cuenta y restablecer una contraseña

Deshabilité la cuenta `MelbourneContractor` y restablecí la contraseña de `BrisbaneContractor`.

*Por qué:* deshabilitar corta el acceso sin borrar el objeto: se conservan su historial, su identificador y su pertenencia a grupos, y se puede reactivar. El restablecimiento de Brisbane lo hice como administrador del dominio, porque la delegación de la fase 13 solo cubre la OU Sydney.

![MelbourneContractor deshabilitado](fase-15-cuenta-deshabilitada-1.png)

![Confirmación del restablecimiento de contraseña de BrisbaneContractor](fase-15-contrasena-restablecida-1.png)

## Parte 4: Contraseñas y Papelera de reciclaje (fases 16 a 18)

### Fase 16: Política de contraseñas del dominio

En la consola *Group Policy Management* edité la *Default Domain Policy* y, en *Account Policies > Password Policy*, puse *Minimum password length* en 14 caracteres. Lo comprobé con `Get-ADDefaultDomainPasswordPolicy`: longitud 14, complejidad activada y vigencia máxima de 42 días.

*Por qué:* la Default Domain Policy es la GPO enlazada a todo el dominio, así que un cambio ahí afecta a todos los usuarios. Solo se aplica a las contraseñas que se creen o cambien a partir de ahora, no invalida las existentes. El resto de reglas (historial de 24 contraseñas, vigencia de 42 días, complejidad) las dejé con los valores por defecto.

![Editor de la GPO con Minimum password length en 14 caracteres](fase-16-password-policy.png)

![Resultado de Get-ADDefaultDomainPasswordPolicy](fase-16-powershell-password-length-1.png)

### Fase 17: Política de contraseñas granular para Domain Admins

En el *Active Directory Administrative Center*, dentro de *System > Password Settings Container*, creé la política `Domain Admin Password Policy` con precedencia 1 y longitud mínima de 16 caracteres, y la apliqué al grupo Domain Admins. Comprobé con `Get-ADUserResultantPasswordPolicy Administrator` que es la que se aplica a esa cuenta.

*Por qué:* las cuentas privilegiadas son las más peligrosas si se roban, así que merecen reglas más estrictas. Una política granular (PSO) se aplica a usuarios o grupos de seguridad concretos y tiene prioridad sobre la del dominio: para esos usuarios gana entera, no se mezclan. Si a un usuario le aplican varias, gana la de precedencia más baja.

![Política Domain Admin Password Policy con precedencia 1, longitud 16 y aplicada a Domain Admins](fase-17-password-policy-domain-admins.png)

![Resultado de Get-ADUserResultantPasswordPolicy para la cuenta Administrator](fase-17-powershell-password-length.png)

### Fase 18: Papelera de reciclaje de Active Directory

En ADAC, sobre `tailwindtraders (local)`, elegí *Enable Recycle Bin*. Aparece una advertencia de que la acción es irreversible, y después falló.

![Advertencia de que la Papelera de reciclaje no se puede desactivar una vez activada](fase-18-enable-bin.png)

**El error.** ADAC y PowerShell devolvían *"The FSMO role ownership could not be verified because its directory partition has not replicated successfully with at least one replication partner"* (error 8610 en PowerShell).

![Error de ADAC: no se pudo verificar la propiedad del rol FSMO](fase-18-error-fsmo.png)

Con `netdom query fsmo` vi que el Domain Naming Master está en DC1. La activación necesita contactar con ese controlador, y DC1 todavía no había completado una replicación correcta con MBR1.

**La solución.** Forcé la replicación con `repadmin /syncall /AdeP` y después con `repadmin /replicate` en sentido contrario, para que DC1 recibiera los datos de MBR1, en las particiones Configuration, del dominio y Schema, hasta ver "completed successfully" en las tres. Luego activé la función con PowerShell:

```powershell
repadmin /syncall /AdeP
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "CN=Configuration,DC=tailwindtraders,DC=internal"
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "DC=tailwindtraders,DC=internal"
repadmin /replicate TAILWIND-DC1 TAILWIND-MBR1 "CN=Schema,CN=Configuration,DC=tailwindtraders,DC=internal"
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'tailwindtraders.internal'
```

![Controladores de dominio, roles FSMO y repadmin /syncall](fase-18-error-fsmo-sol.png)

![Mismo error en PowerShell y replicación forzada con repadmin /replicate](fase-18-error-fsmo-sol2.png)

Por el camino metí un error de escritura en el cmdlet (`Enable-_ADOptionalFeature`) y probé un primer intento con el dominio como `.local` en lugar de `.internal`. Al repetir el comando, PowerShell devolvió el error 8323 (*"The specified value already exists"*), es decir, la función ya estaba activa. `Get-ADOptionalFeature` mostró el bosque como ámbito habilitado y `IsDisableable = False`, y en ADAC apareció el contenedor Deleted Objects.

![Contenedor Deleted Objects visible y Enable Recycle Bin deshabilitado](fase-18-enablebin.png)

*Por qué:* la Papelera permite restaurar objetos eliminados (usuarios, grupos) con sus atributos y su pertenencia a grupos. Sin ella, un objeto borrado queda casi vacío. Es una función del bosque y es irreversible, por eso la advertencia.

## Parte 5: Seguridad con GPO (fases 19 a 21, unidad 6 de la guía)

### Fase 19: Restringir NTLM

En la *Default Domain Controllers Policy*, en *Security Options*, configuré *Network security: Restrict NTLM: NTLM authentication in this domain* en **Deny all**. Windows avisa de que puede afectar a la compatibilidad con aplicaciones y lo confirmé.

*Por qué:* NTLM es un protocolo antiguo y más débil que Kerberos, y permite ataques como el reenvío de credenciales (*relay*). Bloquearlo obliga a usar Kerberos. Va en la política de los controladores porque son ellos quienes autentican. En un entorno real se audita primero qué usa NTLM y después se bloquea, para no romper aplicaciones antiguas. Complementa la fase 12: *Protected Users* ya impedía NTLM para una cuenta, y esto lo restringe para todo el dominio.

![Política Restrict NTLM configurada en Deny all](fase-19-ntlm-deny-all.png)

![Cuadro de confirmación de Windows al cambiar la política de NTLM](fase-19-ntlm-confirmacion.png)

### Fase 20: Auditoría de cuentas en la OU Sydney

Creé la GPO `SydneyOUPolicy` y la vinculé a la OU Sydney. Dentro, en *Advanced Audit Policy Configuration > Account Management*, activé *Audit User Account Management* con Success y Failure.

*Por qué:* así queda registro de quién crea, modifica, deshabilita o borra cuentas, tanto si la acción sale bien como si falla. Los eventos aparecen en el registro de Seguridad (por ejemplo, el 4720 para una cuenta creada y el 4725 para una cuenta deshabilitada). Es la auditoría avanzada, que permite activar subcategorías concretas.

*Alcance:* esta GPO configura la parte de equipo (*Computer Configuration*), y la OU Sydney solo tiene usuarios y un grupo, ningún equipo. En mi laboratorio no afecta a ninguna máquina. En un entorno real se vincularía a la OU de los equipos o de los controladores de dominio.

![GPO SydneyOUPolicy vinculada a la OU Sydney, con el vínculo habilitado](fase-20-gpo-vinculada-sydney.png)

![Audit User Account Management configurada con Success and Failure](fase-20-auditoria-cuentas.png)

### Fase 21: Denegar el inicio de sesión como servicio

En la misma GPO, en *User Rights Assignment*, configuré *Deny log on as a service* con el grupo `Sydney Administrators`.

*Por qué:* *Log on as a service* es el derecho que permite que una cuenta ejecute servicios. Denegárselo a un grupo administrativo evita que esas cuentas se usen como cuentas de servicio. Es mínimo privilegio otra vez, y un derecho de denegación tiene prioridad sobre uno de permiso. Tiene el mismo alcance que la fase 20.

![Deny log on as a service configurada para el grupo Sydney Administrators](fase-21-denegar-servicio.png)

## Problemas que me encontré

| Problema | Qué pasó | Cómo lo resolví |
|---|---|---|
| Instalación desatendida de VirtualBox | Proponía crear un usuario y un dominio que no eran los del laboratorio | La desactivé para instalar a mano |
| Hyper-V no disponible | La guía lo usa y mi Windows es Home | Usé VirtualBox y traduje la red de la guía a una Red NAT |
| Poca RAM | Dos servidores a la vez van justos con 8 GB | 2 GB por VM, cerrar el resto de aplicaciones y arrancar DC1 primero |
| Evento Kernel-Power 41 en MBR1 | La máquina se había reiniciado sin apagarse limpio. No tenía que ver con la promoción | Desde entonces apago desde Inicio > Apagar y no cerrando la ventana de VirtualBox |
| Error de sintaxis en `Get-ADUser -Filter` | Una comilla doble sin cerrar (`ADFilterParsingException`) | Leí el mensaje, que marca la posición, y reescribí el filtro (fase 11) |
| La Papelera no se activaba | Error 8610 de FSMO por falta de replicación entre DC1 y MBR1 | Forcé la replicación con `repadmin` (fase 18) |

## Qué aprendí

- Casi todo en AD depende del DNS. Cuando el DNS de MBR1 apuntó a DC1, encontró el dominio sin problema.
- Un error de replicación puede bloquear cosas que parecen no tener relación, como la Papelera de reciclaje. La próxima vez miro primero la replicación y los roles FSMO.
- Una GPO solo sirve si está vinculada donde están los objetos a los que afecta. Mi `SydneyOUPolicy` configura equipos en una OU que no tiene ninguno.
- Leer el mensaje de error entero ahorra mucho tiempo. Varios de mis fallos fueron simples errores de escritura.
- En un controlador de dominio hay que apagar siempre desde Windows.


