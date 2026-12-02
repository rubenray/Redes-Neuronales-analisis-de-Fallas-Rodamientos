# Redes-Neuronales-analisis-de-Fallas-Rodamientos
Curso Redes Neuronales MAR 

Para usar dataseth


import os
import zipfile

URL_RELEASE = "https://github.com/rubenray/Redes-Neuronales-analisis-de-Fallas-Rodamientos/releases/download/version1/IMS_Set2_EmpaquesNova.zip"
RUTA_ZIP = "/content/IMS_Set2_EmpaquesNova.zip"
RUTA_DATASET = "/content/IMS_Set2_EmpaquesNova"

if not os.path.exists(RUTA_ZIP):
    !wget -q --show-progress -O {RUTA_ZIP} "{URL_RELEASE}"

with zipfile.ZipFile(RUTA_ZIP, 'r') as zip_ref:
    zip_ref.extractall(RUTA_DATASET)
print("¡Dataset descargado y descomprimido exitosamente!")






Según la documentación oficial de la API de EI-Analytic (GetAllHistoryMeasures y su anexo de enumeradores), cada columna de tu archivo CSV representa un atributo específico de la medición.

1. Columnas originales entregadas por la API


Columna	Significado	Valores / Detalles clave
ID	Identificador único del registro en la base de datos.	Número entero interno de cada lectura almacenada.
Date_Time	Fecha y hora exacta en que se tomó la lectura.	Formato YYYY-MM-DD HH:MM:SS.
PointIndex	Índice numérico del punto de medición en la máquina.	Por ejemplo: 1 (Lado Polea), 2 (Lado Libre), 3 (Cabezal), etc.
Axis	Dirección o eje del sensor triaxial.	1 = Horizontal (H), 2 = Vertical (V), 3 = Axial (A). Si aparece -1, indica un valor general del punto (como temperatura).
Units	Código numérico de la magnitud física medida.	Por ejemplo: 0 = Aceleración (G), 2 = Velocidad (mm/s), 6 = Envolvente (gE), 20 = Temperatura. El código 9999 corresponde al RMS interno calculado por el sensor.
Severity	Nivel de severidad o estado de salud calculado por la plataforma.	Escala numérica de alarma/severidad configurada (si aparece -1, significa que no tiene umbral de severidad asignado).
RealValue	El valor numérico de la medición.	Siempre expresado en sistema métrico según la unidad indicada en Units.
FileID	Identificador del archivo de señal cruda (espectro FFT y onda TWF).	Dato clave: Si quieres descargar la señal completa en el tiempo o el espectro de esa lectura usando GetFFT_Base64, este es el número que debes enviar. Si vale -1, esa lectura solo guardó el valor escalar.
Reason	Motivo por el cual el sensor tomó y envió esa medición.	1 = Solicitada manualmente (Requested)
2 = Programada por horario (Scheduled)
3 = Disparada por alarma (Alarm)
4 = Ruta (Route)
5 = Dato manual (ManualData)
7 = RMS interno (internalRMS)
8 = Alarma del sensor (SensorAlarm)


2. Columnas descriptivas agregadas por el script de Python

Estas columnas no vienen directamente en la tabla numérica de GetAllHistoryMeasures, sino que el script las cruzó desde los otros endpoints (GetCompanies, GetAreas, GetMachines, GetPoints, GetAxis y GetUnits) para facilitar tu análisis:
• Empresa / Area / Maquina / MachineCode: Nombres reales de la jerarquía de la planta y el código identificador único del equipo.
• Punto / Eje: Nombre descriptivo de la ubicación del sensor (ej. Motor Lado Libre) y la letra del eje (H, V, A).
• Unidad_Desc: Traducción legible del código numérico de la columna Units (por ejemplo, mm/s o Temperature).
