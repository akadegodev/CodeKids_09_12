# Configuración de Ollama para Cody IA

## Instalación de Ollama

### Windows
1. Descargar Ollama desde: https://ollama.ai/download
2. Ejecutar el instalador
3. Ollama se instalará y ejecutará automáticamente en el puerto 11434

### Verificar instalación
```powershell
# Verificar que Ollama está corriendo
curl http://localhost:11434/api/tags
```

## Modelos Recomendados

### Opción 1: Llama 2 (Recomendado para desarrollo)
```bash
ollama pull llama2
```
- Tamaño: ~4GB
- Velocidad: Rápida
- Calidad: Buena para tareas educativas

### Opción 2: Mistral (Mejor rendimiento)
```bash
ollama pull mistral
```
- Tamaño: ~4GB
- Velocidad: Muy rápida
- Calidad: Excelente para explicaciones técnicas

### Opción 3: Gemma (Optimizado para educación)
```bash
ollama pull gemma:7b
```
- Tamaño: ~5GB
- Velocidad: Rápida
- Calidad: Optimizado para contenido educativo

## Configuración en el Código

Si deseas cambiar el modelo, edita `dashboard.html` línea ~8644:

```javascript
const OLLAMA_CONFIG = {
    url: 'http://localhost:11434/api/generate',
    model: 'llama2', // Cambiar a: 'mistral' o 'gemma:7b'
    options: {
        temperature: 0.7, // Creatividad (0.1-1.0)
        top_p: 0.9,       // Diversidad de respuestas
        max_tokens: 500   // Longitud máxima de respuesta
    }
};
```

## Personalización del System Prompt

El prompt del sistema define la personalidad de Cody. Para modificarlo, busca `SYSTEM_PROMPT` en `dashboard.html` (línea ~8629).

### Ajustes Recomendados:

**Para niños más pequeños (8-10 años):**
- Aumentar uso de emojis
- Simplificar vocabulario
- Ejemplos más visuales

**Para adolescentes (13-16 años):**
- Lenguaje más técnico
- Desafíos de programación
- Referencias a proyectos reales

## Modo Fallback

Si Ollama no está disponible, Cody automáticamente mostrará un mensaje amigable sugiriendo:
- Revisar las lecciones
- Practicar en el Laboratorio
- Preguntar al profesor

## Comandos Útiles de Ollama

```bash
# Listar modelos instalados
ollama list

# Eliminar un modelo
ollama rm llama2

# Ver logs de Ollama (Windows)
Get-Content "$env:LOCALAPPDATA\Ollama\ollama.log" -Tail 50

# Reiniciar Ollama
# Windows: Ir a Services > Ollama > Restart
```

## Optimización de Rendimiento

### Ajustar temperatura:
- `0.1-0.3`: Respuestas más precisas y conservadoras
- `0.5-0.7`: Balance entre creatividad y precisión (recomendado)
- `0.8-1.0`: Respuestas más creativas y variadas

### Ajustar max_tokens:
- `200-300`: Respuestas concisas
- `400-500`: Respuestas detalladas (recomendado)
- `600-800`: Explicaciones extensas

## Troubleshooting

### Error: "Failed to connect to Ollama"
1. Verificar que Ollama está corriendo:
   ```powershell
   Get-Process ollama
   ```
2. Reiniciar Ollama
3. Verificar puerto 11434 no está bloqueado por firewall

### Respuestas muy lentas:
- Usar un modelo más pequeño (llama2 en lugar de llama2:13b)
- Reducir `max_tokens`
- Cerrar otras aplicaciones pesadas

### Respuestas inconsistentes:
- Reducir `temperature` a 0.5
- Aumentar contexto en el historial (línea ~8689)

## Contexto y Memoria

Cody mantiene memoria de los últimos 5 mensajes para dar respuestas coherentes. Para ajustar:

```javascript
// Línea ~8689
const recentHistory = conversationHistory.slice(-5); // Cambiar -5 por -10 para más contexto
```

## Monitoreo

La consola del navegador mostrará:
- ✅ "Ollama conectado exitosamente" - Todo funcionando
- ⚠️ "Ollama no está disponible. Modo fallback activado." - Usando respuestas genéricas
