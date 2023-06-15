# Acerca de
La aplicación "Sistema de Citas Médicas" es un sistema de administración de citas médicas. Permite a los administradores registrar doctores y pacientes, agendar citas y verificar citas existentes. La aplicación está escrita en Java y puede ser ejecutada en cualquier sistema operativo que tenga instalado Java.

# Proyecto
Diagrama de flujo
![image](https://github.com/Chavafd/Evidencia-1/assets/80598980/f7b3d6c9-a89a-4c3d-aca7-f7347696e37e)


## # Clases
### Persona
Esta es una clase abstracta que sirve como superclase para las clases Doctor y Paciente. Contiene dos variables: id y nombreCompleto, y sus respectivos métodos getter y setter.

### Doctor
Esta clase extiende Persona y añade una variable especialidad, que representa la especialidad del doctor. Contiene métodos getter y setter para especialidad.

### Paciente
Esta clase extiende Persona. No añade ninguna variable o método nuevo.

### Cita
Esta clase representa una cita médica. Contiene las variables id, fechaHora, motivo, doctor y paciente, y sus respectivos métodos getter y setter.

### Administrador
Esta clase representa a un administrador del sistema. Contiene las variables id y password, y sus respectivos métodos getter y setter.

# Guías
## Configuración
Para configurar la aplicación, debes tener instalado Java en tu sistema operativo.







