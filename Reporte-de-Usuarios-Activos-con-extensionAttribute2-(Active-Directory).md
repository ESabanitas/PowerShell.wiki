# 📄 Reporte de Usuarios Activos con `extensionAttribute2` (Active Directory)

Este documento describe un script en **PowerShell** diseñado para generar un **reporte en formato CSV** con los usuarios de **Active Directory** que se encuentran **habilitados** y que tienen el atributo personalizado **`extensionAttribute2`** con información válida.

Este tipo de reporte es especialmente útil en escenarios de **auditoría**, **integraciones con sistemas externos**, **control administrativo** y **validación de atributos extendidos** dentro del entorno de Active Directory.

---

## 🎯 Objetivo del Script

El objetivo principal del script es:

- Identificar usuarios **habilitados** en Active Directory
- Filtrar únicamente aquellos usuarios cuyo atributo **`extensionAttribute2`**:
  - Existe
  - No está vacío
- Exportar la información relevante a un archivo **CSV**

---

## 🛠️ Requisitos Previos

Antes de ejecutar el script, asegúrate de cumplir con los siguientes requisitos:

- Sistema operativo **Windows**
- **PowerShell 5.1** o superior
- **RSAT (Remote Server Administration Tools)** instalado
- Módulo **ActiveDirectory**
- Permisos de lectura sobre los usuarios de Active Directory

### Validar módulo Active Directory

```powershell
# Obtener el módulo de Active Directory
Get-Module -ListAvailable ActiveDirectory

# Importar el módulo de Active Directory (si no está cargado)
Import-Module ActiveDirectory

# Obtener usuarios habilitados cuyo extensionAttribute2 NO esté vacío o nulo
Get-ADUser -Filter {
    Enabled -eq $true -and
    (extensionAttribute2 -like "*" -and extensionAttribute2 -ne "")
} -Properties mail, extensionAttribute2 |
Select-Object Name, mail, extensionAttribute2 |
Export-Csv -Path "Usuarios_Activos_ExtensionAttribute2.csv" -NoTypeInformation -Encoding UTF8

Write-Host "✅ Reporte generado en: Usuarios_Activos_ExtensionAttribute2.csv"
```
## 📂 Resultado Esperado

El archivo **Usuarios_Activos_ExtensionAttribute2.csv** tendrá una estructura similar a la siguiente:

| Name        | mail                     | extensionAttribute2 |
|-------------|--------------------------|---------------------|
| Juan Pérez  | juan.perez@empresa.com   | Valor               |
| María López | maria.lopez@empresa.com  | Valor               |

---

## 🚀 Casos de Uso Comunes

- Auditoría de atributos personalizados en Active Directory
- Validación de datos para integraciones externas
- Reportes administrativos
- Limpieza y estandarización de atributos
- Control de información extendida por usuario

---

## ⚠️ Consideraciones

- El script no modifica información en Active Directory
- Solo realiza operaciones de **lectura**
- Puede ejecutarse de forma segura en entornos productivos

---