# Consideraciones del examen

- 0.2 puntos cada pregunta correcta (4 en total)
- No penalizan las respuestas incorrectas.
- Todas las preguntas pueden tener mas de una respuesta válida.
- Solo puntua la pregunta contestada con todas sus respuestas correctas.
- Contestar en el campo Respuesta al final de cada pregunta en este formato: Respuesta: a,c

**1. Al trabajar con DVC, ¿cuáles son las funciones del archivo `.dvc` generado tras un comando `dvc add`?**
* A. Almacenar el contenido binario del dataset para evitar usar Git LFS.
* B. Actuar como un puntero que contiene el hash MD5 del archivo original.
* C. Ejecutar automáticamente el pipeline de entrenamiento definido en `dvc.yaml`.
* D. Permitir que Git rastree la versión del dato sin incluir el archivo pesado en el repositorio.

Respuesta: 

**2. En el contexto de DVC, ¿cuál es la diferencia fundamental entre los comandos `dvc push` y `dvc commit`?**
* A. `dvc commit` actualiza el caché local con los cambios del workspace (vincula datos a archivos .dvc), mientras que `dvc push` sube esos cambios al almacenamiento remoto.
* B. `dvc push` guarda los cambios en Git y `dvc commit` los guarda en el servidor de datos externo.
* C. Son comandos sinónimos, pero `dvc push` se utiliza solo para pipelines y `dvc commit` para archivos individuales.
* D. `dvc commit` elimina versiones antiguas del caché para ahorrar espacio, mientras que `dvc push` las respalda.

Respuesta: 

**3. En una arquitectura de Gitflow para MLOps, ¿cuándo es preferible usar `git rebase` en lugar de `git merge`?**
* A. Siempre que se quiera mantener la trazabilidad exacta de cuándo se unió una rama.
* B. Para integrar los últimos cambios de `main` en una rama de experimento local manteniendo un historial lineal.
* C. Para revertir cambios en una rama compartida por varios desarrolladores.
* D. Para borrar el historial de commits de un modelo fallido.

Respuesta: 


**4. ¿Qué ventajas ofrece DVC sobre Git en entornos de producción de IA?**
* A. Capacidad de cifrar los datos en reposo sin herramientas externas.
específicos.
* B. Integración automática con Docker Desktop.
* C. Gestión de pipelines (DAGs) vinculando datos, código y modelos.
* D. Soporte nativo para almacenamiento en la nube (S3, GCS, Azure) mediante protocolos

Respuesta: 


**5. Al realizar Threat Modeling sobre un sistema de inferencia, ¿cuál de las siguientes acciones mitiga directamente una amenaza de 'Tampering' (Manipulación) del modelo?**
* A. Implementar firmas digitales y sumas de verificación (checksums) en los artefactos del modelo para verificar su integridad antes de la carga.
* B. Aumentar el tiempo de rotación de los logs de auditoría en el clúster.
* C. Usar autenticación multifactor (MFA) para que los usuarios finales accedan a la predicción.
* D. Encriptar los discos persistentes donde se guardan los logs del servidor.

Respuesta: 


**6. Estás configurando Trivy en un pipeline de CI/CD. ¿Qué tipos de escaneos puede realizar para proteger tu infraestructura MLOps?**
* A. Escaneo de vulnerabilidades (CVEs) en las capas de la imagen de Docker.
* B. Pruebas de penetración dinámicas (DAST) sobre el endpoint de inferencia.
* C. Detección de vulnerabilidad "Prompt Injection" en el contenedor.
* D. Análisis de sesgo (bias) en los datasets de entrenamiento.

Respuesta: 


**7. ¿Cuál es la principal amenaza de seguridad al usar imágenes base de Docker no verificadas (ej. `python:3.9` de un usuario desconocido)?**
* A. El modelo entrenado tendrá menos precisión.
* B. Inyección de malware o backdoors en las librerías del sistema operativo del contenedor.
* C. Incompatibilidad con el escalado automático de Kubernetes.
* D. Aumento del tiempo de latencia en la inferencia por capas innecesarias.

Respuesta: 


**8. Según el Threat Modeling, ¿qué medida mitiga el riesgo de "Information Disclosure" en un Model Registry?**

* A. Realizar escaneos de Trivy diariamente.
* B. Aumentar el número de réplicas de los pods de inferencia.
* C. Usar DVC para versionar los modelos.
* D. Implementar RBAC (Role-Based Access Control) estricto y cifrado de conexiones TLS.

Respuesta: 


**9. ¿Qué métricas son esenciales monitorear en Prometheus para detectar "Concept Drift" en un modelo en producción?**
* A. Distribución de las predicciones del modelo en una ventana de tiempo (Histogramas).
* B. Uso de CPU y memoria del Pod de KServe.
* C. Desviación de los valores de entrada (features) respecto a la línea base de entrenamiento.
* D. Número de reinicios del contenedor del predictor.

Respuesta: 


**10. En GitHub Actions, ¿cuál es la diferencia de seguridad fundamental entre usar `secrets` y `vars` (variables de entorno de repositorio)?**
* A. Los `secrets` se pueden leer en texto plano desde la interfaz de GitHub, las `vars` no.
* B. Los `secrets` se enmascaran automáticamente en los logs de salida del runner (aparecen como `***`), mientras que los valores de `vars` son visibles.
* C. Las `vars` solo funcionan en runners auto-alojados y los `secrets` en runners de GitHub.
* D. No hay diferencia técnica; ambos se cifran con el mismo algoritmo.

Respuesta: 


**11. Si se desea ejecutar un pipeline de entrenamiento que requiere hardware especializado (NVIDIA GPU) dentro de GitHub Actions, ¿cuál es la arquitectura recomendada?**
* A. No es posible usar GitHub Actions para tareas que requieran hardware más allá de una CPU estándar.
* B. Ejecutar el entrenamiento en los runners estándar de GitHub mediante emulación por software.
* C. Usar una action de la comunidad que virtualice una GPU dentro de la memoria RAM del runner.
* D. Configurar y utilizar 'Self-hosted Runners' en servidores propios o instancias de nube que tengan instalada la GPU.

Respuesta: 


**12. En un entorno de MLOps con Docker Compose, necesitas que el contenedor de entrenamiento se comunique con un servidor de MLflow en la misma máquina. ¿Cuál es la mejor práctica para referenciarlo?**
* A. Usar la dirección IP local de la máquina host (ej. 192.168.1.15).
* B. Mapear el puerto del host al contenedor usando `ports: ["5000:5000"]`.
* C. Usar el nombre del servicio definido en el archivo YAML (ej. `http://mlflow:5000`), aprovechando el DNS interno de la red de Docker Compose.
* D. Ejecutar ambos procesos en el mismo contenedor para compartir la interfaz `localhost`.

Respuesta: 


**13. Al inspeccionar un clúster, observas un Pod de inferencia en estado `CrashLoopBackOff`. ¿Cuál es el primer comando técnico que deberías ejecutar para diagnosticar si el error se debe a un fallo en el código de carga del modelo?**
* A. `kubectl logs <nombre-del-pod>`
* B. `kubectl delete pod <nombre-del-pod>`
* C. `kubectl get nodes`
* D. `kubectl top pod <nombre-del-pod>`


Respuesta: 



**14. ¿Cuál es el comando correcto para ver los logs en tiempo real de un contenedor específico gestionado por Docker Compose?**
* A. `docker compose ps --logs`
* B. `docker compose up --tail`
* C. `docker compose logs -f [nombre_servicio]`
* D. `docker logs --all`


Respuesta: 


**15. ¿Qué componente de Kubernetes permite que KServe asigne tráfico gradualmente (Canary Deployment) entre dos versiones de un modelo?**
* A. Kube-Proxy.
* B. Ingress Controller a través de Knative/Istio.
* C. ConfigMap.
* D. Etcd.

Respuesta: 


**16. En KServe, ¿cuál es la función del componente "Transformer"?**
* A. Convertir la solicitud HTTP/JSON de entrada al formato tensor que espera el modelo (Pre-procesamiento).
* B. Entrenar el modelo de nuevo si detecta que la precisión baja.
* C. Servir de capa intermedia para responder las peticiones POST.
* D. Comprimir el modelo de `.pth` a `.onnx`.

Respuesta: 


**17. Al definir un recurso en Kubernetes, ¿cuál es la diferencia entre `requests` y `limits` de memoria?**
* A. `requests` es el máximo que puede usar, `limits` es lo mínimo garantizado.
* B. `requests` es la cantidad mínima que el scheduler reserva para el Pod, `limits` es la cantidad máxima que puede usar antes de sufrir un OOMKill.
* C. No hay diferencia, son sinónimos en las nuevas versiones de Kubernetes.
* D. `requests` se aplica a la CPU y `limits` solo a la GPU.

Respuesta: 


**18. Un ingeniero intenta realizar un `git merge` de una rama de experimento, pero recibe un mensaje de "Merge Conflict" en el archivo `params.yaml`. ¿Qué indica este estado y cómo debe resolverse?**
* A. Indica que el archivo es demasiado grande para Git y debe pasarse a DVC.
* B. El conflicto significa que los hashes de DVC no coinciden; se resuelve ejecutando `dvc pull`.
* C. Indica que la misma línea en `params.yaml` fue modificada de forma distinta en ambas ramas; el ingeniero debe editar el archivo manualmente para elegir los valores correctos y hacer un nuevo commit.
* D. Git ha corrompido el archivo y se debe revertir toda la rama al último estado estable mediante `git reset --hard`.


Respuesta: 



**19. Ejecutas el comando `dvc status`. La salida muestra: `data/data.xml.dvc: out of date`. ¿Qué significa esto?**
* A. El archivo físico `data/data.xml` ha cambiado y no coincide con el hash guardado en el archivo `.dvc`.
* B. El servidor remoto de S3 está caído.
* C. El servidor DVC no tiene la hora correctamente sincronizada.
* D. La versión de DVC está deprecada.

Respuesta: 


**20. Al usar Docker Compose para persistir los modelos entrenados en el disco local del host (fuera del contenedor), ¿qué configuración es necesaria en el archivo YAML?**
* A. Definir una variable de entorno `SAVE_PATH=/tmp`.
* B. Configurar un `volume` de tipo bind-mount (ej. `- ./models:/app/models`) para mapear el directorio del host al del contenedor.
* C. Usar la instrucción `EXPOSE 8080` para abrir el canal de transferencia de archivos.
* D. Los contenedores de Docker persisten todos los archivos en el host de forma automática al terminar su ejecución.

Respuesta: 

