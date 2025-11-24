---
theme: seriph
background: https://images.unsplash.com/photo-1532938911079-1b06ac7ceec7?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80
class: text-center
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
css: unocss
title: Unidad 3 - Salud Sostenible
mdc: true
---

# Desarrollo Sostenible en la Salud

## Innovación y Equidad para el Futuro

<div class="abs-br m-6 flex gap-2">
  <span class="text-xl font-bold text-teal-600">Innovación y Desarrollo Sostenible /</span>
  
  <span class="text-xl font-bold text-teal-600">Fundación Universitaria Visión de las Américas </span>
  <span class="text-sm text-gray-500">| </span>
</div>

---

## layout: default

# Objetivos de la Unidad

<div class="grid grid-cols-2 gap-4 mt-8">

<div class="bg-teal-50 p-4 rounded-lg border-l-4 border-teal-500" v-click>
  <div class="text-2xl mb-2 i-carbon-earth-americas-filled text-teal-600"></div>
  <p class="font-bold">Comprender ODS</p>
  <p class="text-sm text-gray-600">Relación intrínseca entre desarrollo global y salud humana.</p>
</div>

<div class="bg-blue-50 p-4 rounded-lg border-l-4 border-blue-500" v-click>
  <div class="text-2xl mb-2 i-carbon-analytics text-blue-600"></div>
  <p class="font-bold">Análisis Crítico</p>
  <p class="text-sm text-gray-600">Evaluar el ODS 3 en contextos locales y globales.</p>
</div>

<div class="bg-purple-50 p-4 rounded-lg border-l-4 border-purple-500" v-click>
  <div class="text-2xl mb-2 i-carbon-user-multiple text-purple-600"></div>
  <p class="font-bold">Determinantes</p>
  <p class="text-sm text-gray-600">Identificar las causas sociales raíz de la enfermedad.</p>
</div>

<div class="bg-orange-50 p-4 rounded-lg border-l-4 border-orange-500" v-click>
  <div class="text-2xl mb-2 i-carbon-idea text-orange-600"></div>
  <p class="font-bold">Diseño</p>
  <p class="text-sm text-gray-600">Crear intervenciones integrales y sostenibles.</p>
</div>

</div>

---

layout: two-cols
layoutClass: gap-12

---

# De los ODM a los ODS

Una evolución necesaria.

::right::

<div class="flex flex-col gap-6 mt-4">

<div class="relative bg-gray-100 p-4 rounded-xl opacity-80 scale-90">
  <div class="font-bold text-gray-500 mb-2">2000-2015: ODM</div>
  <ul class="text-sm list-disc pl-4 text-gray-600">
    <li>Enfoque en países en desarrollo</li>
    <li>Salud materno-infantil</li>
    <li>Enfermedades infecciosas</li>
  </ul>
</div>

<div class="i-carbon-arrow-down text-3xl mx-auto text-teal-500"></div>

<div class="relative bg-white shadow-xl p-6 rounded-xl border-t-4 border-teal-500">
  <div class="font-bold text-teal-700 mb-2 text-xl">2015-2030: ODS</div>
  <ul class="text-sm list-none space-y-2">
    <li class="flex items-center gap-2"><div class="i-carbon-checkmark-filled text-teal-500"/> Universalidad (Todos los países)</li>
    <li class="flex items-center gap-2"><div class="i-carbon-checkmark-filled text-teal-500"/> Integralidad (17 objetivos)</li>
    <li class="flex items-center gap-2"><div class="i-carbon-checkmark-filled text-teal-500"/> Determinantes sociales</li>
  </ul>
</div>

</div>

---

# ODS 3: Salud y Bienestar

_Garantizar una vida sana y promover el bienestar para todos en todas las edades._

<div class="grid grid-cols-3 gap-4 mt-6">

  <div class="card bg-red-50 p-4 rounded text-center" v-click>
    <div class="text-3xl font-bold text-red-600">3.1</div>
    <div class="text-xs text-gray-600 mt-1">Mortalidad Materna</div>
    <div class="font-bold text-sm mt-2">< 70 / 100k</div>
  </div>

  <div class="card bg-orange-50 p-4 rounded text-center" v-click>
    <div class="text-3xl font-bold text-orange-600">3.2</div>
    <div class="text-xs text-gray-600 mt-1">Mortalidad Neonatal</div>
    <div class="font-bold text-sm mt-2">< 12 / 1000</div>
  </div>

  <div class="card bg-yellow-50 p-4 rounded text-center" v-click>
    <div class="text-3xl font-bold text-yellow-600">3.3</div>
    <div class="text-xs text-gray-600 mt-1">Epidemias</div>
    <div class="font-bold text-sm mt-2">Fin SIDA, TB, Malaria</div>
  </div>

  <div class="card bg-green-50 p-4 rounded text-center" v-click>
    <div class="text-3xl font-bold text-green-600">3.4</div>
    <div class="text-xs text-gray-600 mt-1">Enfermedades No Transmisibles</div>
    <div class="font-bold text-sm mt-2">Reducir 1/3</div>
  </div>

  <div class="card bg-blue-100 p-4 rounded text-center col-span-2 border-2 border-blue-400" v-click>
    <div class="text-3xl font-bold text-blue-700">3.8</div>
    <div class="text-xs text-blue-800 mt-1 uppercase tracking-widest">Meta Central</div>
    <div class="font-bold text-lg mt-1">Cobertura Sanitaria Universal (CSU)</div>
  </div>

</div>

---

# La Salud como Eje Transversal

```mermaid
graph LR
    H[ODS 3: SALUD]

    P[ODS 1: Pobreza] --> H
    H --> E[ODS 4: Educación]
    H --> W[ODS 8: Trabajo]
    G[ODS 5: Género] <--> H
    C[ODS 13: Clima] --> H

    style H fill:#4ade80,stroke:#166534,color:white

```

<div class="text-center mt-4 text-gray-500 italic">
  "La salud es tanto un resultado como un facilitador del desarrollo sostenible."
</div>

---

## layout: center

# Avances y Brechas (2015-2023)

<div class="grid grid-cols-2 gap-16 w-full max-w-4xl">

  <div class="text-center">
    <div class="i-carbon-trophy-filled text-6xl text-yellow-500 mx-auto mb-4"></div>
    <h3 class="text-xl font-bold mb-4">Logros</h3>
    <ul class="text-left space-y-2 text-sm">
      <li>✅ <strong>Mortalidad infantil:</strong> Bajó de 37 a 32/1000.</li>
      <li>✅ <strong>Vacunación:</strong> 85% cobertura global.</li>
      <li>✅ <strong>Malaria:</strong> Reducción del 40% en muertes.</li>
    </ul>
  </div>

  <div class="text-center">
    <div class="i-carbon-warning-alt-filled text-6xl text-red-500 mx-auto mb-4"></div>
    <h3 class="text-xl font-bold mb-4">Desafíos Pendientes</h3>
    <ul class="text-left space-y-2 text-sm">
      <li>❌ <strong>Inequidad:</strong> Brechas rurales/urbanas enormes.</li>
      <li>❌ <strong>COVID-19:</strong> Retroceso de ~10 años en algunos indicadores.</li>
      <li>❌ <strong>Financiamiento:</strong> Insuficiente para CSU.</li>
    </ul>
  </div>

</div>

---

# Análisis Epidemiológico Comparativo

<div class="overflow-x-auto mt-6 shadow-lg rounded-lg">
<table class="w-full text-sm text-left">
  <thead class="text-xs text-white uppercase bg-teal-600">
    <tr>
      <th class="px-6 py-3">Indicador</th>
      <th class="px-6 py-3">Mundo 🌍</th>
      <th class="px-6 py-3">América Latina 🌎</th>
    </tr>
  </thead>
  <tbody>
    <tr class="bg-white border-b">
      <td class="font-bold px-6 py-4">Esperanza de Vida</td>
      <td class="px-6 py-4">71.4 años</td>
      <td class="px-6 py-4 text-green-600 font-bold">74.2 años</td>
    </tr>
    <tr class="bg-gray-50 border-b">
      <td class="font-bold px-6 py-4">Mortalidad Infantil</td>
      <td class="px-6 py-4">37 / 1000 NV</td>
      <td class="px-6 py-4 text-green-600 font-bold">18 / 1000 NV</td>
    </tr>
    <tr class="bg-white border-b">
      <td class="font-bold px-6 py-4">Mortalidad Materna</td>
      <td class="px-6 py-4">223 / 100k</td>
      <td class="px-6 py-4 text-green-600 font-bold">75 / 100k</td>
    </tr>
    <tr class="bg-gray-50">
      <td class="font-bold px-6 py-4">Cobertura VIH (TARGA)</td>
      <td class="px-6 py-4">73%</td>
      <td class="px-6 py-4 text-green-600 font-bold">85%</td>
    </tr>
  </tbody>
</table>
</div>

---

layout: two-cols
layoutClass: gap-8

---

# Determinantes Sociales

_"Las circunstancias en que nacemos, crecemos, vivimos y envejecemos"_

### Contexto Estructural

_Factores que generan estratificación social._

- 💰 Ingreso y Pobreza
- 🎓 Educación
- ⚖️ Género y Raza
- 🏛️ Políticas de Estado

::right::

### Determinantes Intermedios

_Factores materiales y psicosociales._

- 🏠 Vivienda y Saneamiento
- 🍔 Nutrición
- 🚬 Factores conductuales
- 🏥 Acceso al sistema de salud

<div class="mt-8 p-4 bg-teal-50 rounded-lg text-sm italic">
  "No podemos tratar a la gente y devolverla a las condiciones que la enfermaron." — Sir Michael Marmot
</div>

---

# Mapa de Determinantes: Caso Urbano Marginal

```mermaid
graph TD
    POBREZA[Pobreza Estructural] --> VIV[Vivienda Precaria]
    POBREZA --> EDU[Baja Educación]

    VIV --> HAC[Hacinamiento]
    VIV --> AGUA[Falta Agua Potable]

    EDU --> EMP[Empleo Informal]
    EDU --> NUT[Malnutrición]

    HAC --> TB[Riesgo Tuberculosis]
    AGUA --> EDA[Enfermedades Diarreicas]
    NUT --> ANEMIA[Anemia/Inmunosupresión]

    TB & EDA & ANEMIA --> SALUD[Estado de Salud Deteriorado]

    style SALUD fill:#fca5a5,stroke:#b91c1c
    style POBREZA fill:#e5e7eb,stroke:#374151

```

---

# El Ciclo de las Políticas Públicas

¿Cómo transformar un problema en una solución estatal?

```mermaid
graph LR
    ID[1. Identificación<br>del Problema] --> FORM[2. Formulación<br>de Política]
    FORM --> ADOP[3. Adopción<br>Legislativa]
    ADOP --> IMP[4. Implementación]
    IMP --> MON[5. Monitoreo<br>y Evaluación]
    MON --> AJUS[6. Ajustes]
    AJUS --> ID

    style IMP fill:#99f6e4,stroke:#0d9488,stroke-width:2px

```

<div class="grid grid-cols-2 gap-4 mt-6 text-xs">
  <div class="bg-gray-50 p-2 rounded">
    <strong>Ejemplo Exitoso:</strong><br>Impuesto a bebidas azucaradas (México/UK).
  </div>
  <div class="bg-gray-50 p-2 rounded">
    <strong>Ejemplo Exitoso:</strong><br>CSU en Tailandia (100% cobertura).
  </div>
</div>

---

# Diseño de Intervenciones Sostenibles

Metodología **Design Thinking** para la salud.

<div class="flex justify-between items-center mt-8 gap-2">

  <div class="flex flex-col items-center" v-click>
    <div class="w-16 h-16 rounded-full bg-blue-100 flex items-center justify-center text-2xl mb-2 text-blue-600">👂</div>
    <span class="font-bold text-sm">Empatizar</span>
  </div>
  <div class="i-carbon-arrow-right text-gray-300"></div>

  <div class="flex flex-col items-center" v-click>
    <div class="w-16 h-16 rounded-full bg-blue-100 flex items-center justify-center text-2xl mb-2 text-blue-600">🎯</div>
    <span class="font-bold text-sm">Definir</span>
  </div>
  <div class="i-carbon-arrow-right text-gray-300"></div>

  <div class="flex flex-col items-center" v-click>
    <div class="w-16 h-16 rounded-full bg-yellow-100 flex items-center justify-center text-2xl mb-2 text-yellow-600">💡</div>
    <span class="font-bold text-sm">Idear</span>
  </div>
  <div class="i-carbon-arrow-right text-gray-300"></div>

  <div class="flex flex-col items-center" v-click>
    <div class="w-16 h-16 rounded-full bg-green-100 flex items-center justify-center text-2xl mb-2 text-green-600">🛠️</div>
    <span class="font-bold text-sm">Prototipar</span>
  </div>
  <div class="i-carbon-arrow-right text-gray-300"></div>

  <div class="flex flex-col items-center" v-click>
    <div class="w-16 h-16 rounded-full bg-purple-100 flex items-center justify-center text-2xl mb-2 text-purple-600">📊</div>
    <span class="font-bold text-sm">Evaluar</span>
  </div>

</div>

<div class="mt-8 text-center text-sm text-gray-500">
  Principios: Relevancia Local | Viabilidad Financiera | Equidad
</div>

---

# Ejemplo de Proyecto: "Maternidad Segura"

<div class="grid grid-cols-2 gap-8 mt-4">

  <div class="space-y-4">
    <div class="bg-red-50 p-3 rounded border-l-4 border-red-500">
      <h4 class="font-bold text-red-800 text-sm">El Problema</h4>
      <p class="text-xs">Mortalidad materna 150/100k. 60% partos sin asistencia.</p>
    </div>
    <div class="bg-green-50 p-3 rounded border-l-4 border-green-500">
      <h4 class="font-bold text-green-800 text-sm">Objetivo</h4>
      <p class="text-xs">Reducir a 50/100k en 5 años.</p>
    </div>
  </div>

  <div class="bg-gray-50 p-4 rounded text-sm">
    <h4 class="font-bold mb-2 text-teal-600">Actividades Clave</h4>
    <ul class="list-disc pl-4 space-y-1">
      <li>Capacitación de parteras tradicionales.</li>
      <li>Mejora de infraestructura (Agua/Luz).</li>
      <li>Sistema de referencia (Ambulancia comunal).</li>
      <li>Educación comunitaria.</li>
    </ul>
    <div class="mt-4 pt-2 border-t text-xs text-gray-500 flex gap-2">
      <span class="bg-blue-100 text-blue-800 px-2 py-1 rounded">ODS 3</span>
      <span class="bg-orange-100 text-orange-800 px-2 py-1 rounded">ODS 5</span>
      <span class="bg-pink-100 text-pink-800 px-2 py-1 rounded">ODS 10</span>
    </div>
  </div>

</div>

---

# Evaluación Final: Rúbrica

| Criterio (30%)        | 0 Puntos       | 1-2 Puntos      | 3 Puntos                  |
| --------------------- | -------------- | --------------- | ------------------------- |
| **Diagnóstico**       | Ausente        | Genérico        | Basado en datos locales   |
| **Objetivos (SMART)** | Confusos       | Parciales       | Claros y Medibles         |
| **Sostenibilidad**    | No considerada | Solo financiera | Integral (Social/Tec/Fin) |
| **Innovación**        | Copia simple   | Adaptación      | Creativa y Contextual     |

<br>

<div class="text-center font-bold text-teal-600 text-xl mt-4">
  ¡El médico moderno es un agente de cambio social!
</div>

---

## layout: end

# Gracias

Curso Innovación y Desarrollo Sostenible en Medicina

<div class="text-sm mt-4 text-gray-400">
  Referencias: UN Agenda 2030, WHO World Health Statistics 2022, PAHO Health in the Americas.
</div>
