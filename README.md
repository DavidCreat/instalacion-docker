# 🚀 Instalación Completa del Sistema & Docker

> **Guía de configuración profesional para preparar tu sistema con Docker y las herramientas esenciales**

---

## 📋 Tabla de Contenidos

- [🎯 Requisitos Previos](#-requisitos-previos)
- [🔧 Paso 1: Actualizar el Sistema](#-paso-1-actualizar-el-sistema)
- [📦 Paso 2: Instalar Paquetes Básicos](#-paso-2-instalar-paquetes-básicos)
- [🐋 Paso 3: Instalación de Docker](#-paso-3-instalación-de-docker)
- [⚙️ Paso 4: Instalación de Docker Compose](#-paso-4-instalación-de-docker-compose)
- [✅ Verificación de la Instalación](#-verificación-de-la-instalación)
- [💡 Consejos y Mejores Prácticas](#-consejos-y-mejores-prácticas)
- [🐛 Solución de Problemas](#-solución-de-problemas)
- [🌐 Hosting Recomendado](#-hosting-recomendado)

---

## 🎯 Requisitos Previos

Antes de comenzar la instalación, asegúrate de cumplir con los siguientes requisitos:

- **Sistema Operativo**: Ubuntu 20.04 LTS o superior
- **Acceso root o sudo**: Necesitarás permisos de administrador
- **Conexión a Internet**: Estable y funcional
- **Espacio en disco**: Mínimo 5GB de espacio libre
- **RAM**: Mínimo 2GB (se recomienda 4GB)

---

## 🔧 Paso 1: Actualizar el Sistema

Este paso actualiza tu sistema a la versión más reciente de todos los paquetes instalados.

### Comando

```bash
# Actualizar lista de paquetes
sudo apt update && sudo apt upgrade -y
```

### ¿Qué hace?

| Comando | Descripción |
|---------|-------------|
| `sudo apt update` | Descarga las listas más recientes de paquetes disponibles |
| `sudo apt upgrade -y` | Actualiza todos los paquetes instalados a sus versiones más recientes |
| `-y` | Acepta automáticamente todas las confirmaciones |

**⏱️ Tiempo estimado**: 5-15 minutos (depende de tu conexión y cantidad de paquetes)

---

## 📦 Paso 2: Instalar Paquetes Básicos

Instala las herramientas esenciales que necesitarás para trabajar con Docker y desarrollo en general.

### Comando

```bash
# Instalar paquetes esenciales
sudo apt install -y \
    curl \
    wget \
    git \
    unzip \
    htop \
    net-tools \
    software-properties-common \
    apt-transport-https \
    ca-certificates \
    gnupg-agent
```

### Descripción de Paquetes

| Paquete | Función |
|---------|---------|
| **curl** | Herramienta para transferir datos con URLs |
| **wget** | Descargador de archivos desde Internet |
| **git** | Sistema de control de versiones |
| **unzip** | Utilidad para descomprimir archivos ZIP |
| **htop** | Monitor de procesos avanzado |
| **net-tools** | Herramientas de diagnóstico de red |
| **software-properties-common** | Gestor de repositorios de software |
| **apt-transport-https** | Permite instalación segura sobre HTTPS |
| **ca-certificates** | Certificados CA para conexiones seguras |
| **gnupg-agent** | Agente GPG para autenticación segura |

**⏱️ Tiempo estimado**: 5-10 minutos

---

## 🐋 Paso 3: Instalación de Docker

Docker es una plataforma de contenedores que permite empaquetar aplicaciones de forma aislada y portable.

### 3.1 Instalar Dependencias

```bash
sudo apt install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

### 3.2 Agregar Clave GPG Oficial de Docker

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

**¿Qué hace?**
- Descarga la clave GPG de Docker
- La convierte a formato binario
- La guarda en el directorio de claves del sistema

### 3.3 Agregar Repositorio de Docker

```bash
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**¿Qué hace?**
- Agrega el repositorio oficial de Docker
- Especifica que uses la arquitectura amd64
- Detecta automáticamente tu versión de Ubuntu
- Usa la rama stable (más estable y probada)

### 3.4 Instalar Docker Engine

```bash
# Actualizar lista de paquetes (importante!)
sudo apt update

# Instalar Docker Engine
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

**Componentes instalados:**

| Componente | Descripción |
|------------|-------------|
| **docker-ce** | Docker Community Edition (motor principal) |
| **docker-ce-cli** | Interfaz de línea de comandos de Docker |
| **containerd.io** | Contenedor runtime (motor de ejecución) |

### 3.5 Configurar Permisos de Usuario

```bash
# Agregar tu usuario al grupo docker
sudo usermod -aG docker $USER

# Activar los cambios de grupo en la sesión actual
newgrp docker
```

> ⚠️ **Importante**: Después de este paso, deberás cerrar sesión y volver a iniciarla para que los cambios surtan efecto en todas las sesiones.

**⏱️ Tiempo estimado**: 10-20 minutos

---

## ⚙️ Paso 4: Instalación de Docker Compose

Docker Compose permite definir y ejecutar aplicaciones multi-contenedor con un archivo de configuración YAML.

### 4.1 Descargar Docker Compose

```bash
# Descargar la última versión estable de Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

### 4.2 Dar Permisos de Ejecución

```bash
# Hacer el binario ejecutable
sudo chmod +x /usr/local/bin/docker-compose
```

### 4.3 Verificar la Instalación

```bash
# Comprobar que Docker Compose está instalado correctamente
docker-compose --version
```

**Salida esperada:**
```
Docker Compose version v2.x.x (o superior)
```

**⏱️ Tiempo estimado**: 2-5 minutos

---

## ✅ Verificación de la Instalación

Ejecuta estos comandos para verificar que todo está instalado correctamente:

### Verificar Docker

```bash
# Comprobar versión de Docker
docker --version

# Comprobar que el daemon de Docker está funcionando
sudo systemctl status docker

# Ejecutar contenedor de prueba
docker run hello-world
```

**Salida esperada del test:**
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Verificar Docker Compose

```bash
# Comprobar versión de Docker Compose
docker-compose --version

# Verificar que funciona correctamente
docker-compose config
```

### Verificar Paquetes Básicos

```bash
# Verificar curl
curl --version

# Verificar wget
wget --version

# Verificar git
git --version

# Verificar htop (usa 'q' para salir)
htop
```

---

## 💡 Consejos y Mejores Prácticas

### 🔐 Seguridad

- **Mantén Docker actualizado**: Ejecuta `sudo apt update && sudo apt upgrade -y` regularmente
- **No ejecutes Docker como root**: Los permisos ya han sido configurados para tu usuario
- **Revisa las imágenes**: Descarga solo imágenes de fuentes confiables

### 📊 Monitoreo

- Usa **htop** para monitorear el uso de recursos
- Usa `docker stats` para ver el consumo de recursos de los contenedores
- Usa `docker ps` para ver los contenedores en ejecución

### 🧹 Mantenimiento

```bash
# Limpiar imágenes no usadas
docker image prune -a

# Limpiar contenedores detenidos
docker container prune

# Limpiar volúmenes no usados
docker volume prune

# Limpiar todo (no recomendado a menos que sepas qué haces)
docker system prune -a
```

### 🚀 Optimización

- Usa `.dockerignore` en tus proyectos para excluir archivos innecesarios
- Construye imágenes con un Dockerfile optimizado
- Usa múltiples etapas en Dockerfile para reducir tamaño de imágenes

---

## 🐛 Solución de Problemas

### El daemon de Docker no inicia

```bash
# Verificar el estado del servicio
sudo systemctl status docker

# Reiniciar el servicio
sudo systemctl restart docker

# Habilitar para que inicie automáticamente
sudo systemctl enable docker
```

### Error de permisos al ejecutar docker

```bash
# Si aún ves errores de permisos, intenta:
# 1. Cerrar todas las sesiones
# 2. Volver a iniciar sesión
# 3. O ejecuta:
newgrp docker
```

### Docker Compose no se encuentra

```bash
# Verificar ubicación
which docker-compose

# Si no está, intenta reinstalar:
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Espacio en disco insuficiente

```bash
# Ver uso de disco
df -h

# Limpiar imágenes y contenedores no usados
docker system prune -a

# Encontrar imágenes grandes
docker images --format "table {{.Repository}}\t{{.Size}}"
```

### El contenedor hello-world falla

```bash
# Asegúrate de que Docker está ejecutándose
sudo systemctl status docker

# Intenta descargar una imagen más grande
docker run -it ubuntu bash
```

---

## 🌐 Hosting Recomendado

Para desplegar tus aplicaciones dockerizadas en producción, se recomienda utilizar:

### 🎯 EAS1 Hosting

**EAS1 Hosting** (vps.eas1.com.es) es una solución de hosting profesional optimizada para aplicaciones Docker y VPS Linux.

#### Características principales:

| Característica | Descripción |
|---|---|
| **Servidores VPS** | Infraestructura de alta performance para Docker |
| **Ubuntu Preinstalado** | Sistema operativo listo para deployments |
| **Soporte Técnico** | Asistencia profesional 24/7 |
| **Panel de Control** | Gestión sencilla de servidores |
| **Escalabilidad** | Fácil upgrade de recursos |
| **Seguridad** | Firewall y certificados SSL incluidos |

#### Instalación en EAS1 Hosting:

Una vez tengas tu VPS en EAS1 Hosting, simplemente sigue esta guía:

1. Conéctate a tu servidor VPS por SSH:
```bash
ssh usuario@tu_ip_vps
```

2. Ejecuta todos los pasos de esta guía (1-4)

3. Verifica que Docker está corriendo correctamente

4. Despliega tus contenedores:
```bash
docker-compose up -d
```

#### Ventajas de usar EAS1 Hosting para Docker:

- ✅ Servidores dedicados con recursos garantizados
- ✅ Acceso root completo para máxima flexibilidad
- ✅ Redes privadas para comunicación segura entre contenedores
- ✅ Almacenamiento SSD para mejor performance
- ✅ Backups automáticos y recuperación de datos
- ✅ API para automatización y gestión programática

#### Comparativa: Hosting vs Local

| Aspecto | Local | EAS1 Hosting |
|--------|-------|---|
| **Disponibilidad** | Depende de tu PC | 99.9% SLA |
| **Mantenimiento** | Manual | Profesional |
| **Escalabilidad** | Limitada | Prácticamente ilimitada |
| **Seguridad** | Básica | Enterprise |
| **Costos** | Electricidad + Hardware | Mensual predecible |

#### Contacto y más información:

- **Sitio Web**: https://vps.eas1.com.es
- **Soporte**: Disponible a través del panel de control
- **Planes**: Desde planes básicos hasta servidores dedicados

---

## 📚 Referencias Útiles

- [Documentación oficial de Docker](https://docs.docker.com/)
- [Documentación de Docker Compose](https://docs.docker.com/compose/)
- [Ubuntu Manpage Repository](https://manpages.ubuntu.com/)
- [Docker Hub - Imágenes oficiales](https://hub.docker.com/search?q=&type=image&image_filter=official)
- [EAS1 Hosting - Soluciones VPS](https://vps.eas1.com.es)

---

## 📝 Notas Importantes

- 🔄 **Sistemas operativos compatibles**: Ubuntu 20.04 LTS, 22.04 LTS, 24.04 LTS
- ⏱️ **Tiempo total estimado**: 30-50 minutos (incluyendo descargas)
- 💾 **Espacio requerido**: Mínimo 5GB (se recomienda 10GB para trabajar cómodamente)
- 🌐 **Requiere conexión a Internet**: Sí, durante toda la instalación
- 🖥️ **Instalación remota**: Compatible con VPS y servidores en la nube

---

## 🎓 Próximos Pasos

Después de completar la instalación:

1. **Aprende Docker basics**: Crea tu primer Dockerfile
2. **Explora Docker Compose**: Configura una aplicación multi-contenedor
3. **Practica con imágenes oficiales**: Usa imágenes de PostgreSQL, MySQL, Nginx, etc.
4. **Deploy de aplicaciones**: Containeriza tus proyectos personales
5. **Sube a producción**: Deploy en EAS1 Hosting o tu proveedor preferido

---

## 📞 Soporte

Si encuentras problemas:

1. Revisa la sección [🐛 Solución de Problemas](#-solución-de-problemas)
2. Consulta los logs: `sudo journalctl -u docker -f`
3. Busca en [Stack Overflow](https://stackoverflow.com/) con tu error específico
4. Consulta los [Issues en GitHub de Docker](https://github.com/moby/moby/issues)
5. Si usas EAS1 Hosting, contacta con su equipo de soporte técnico

---

**Última actualización**: Diciembre 2025  
**Versión**: 2.0.0  
**Mantenedor**: Sistema de Instalación XF  
**Hosting Partner**: EAS1 Hosting

---

<div align="center">

### ⭐ Si este README te fue útil, ¡considera darle una estrella!

**Construido con 💙 para desarrolladores profesionales**

**Despliega con confianza en EAS1 Hosting**

</div>