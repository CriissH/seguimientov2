# 🎓 Seguimiento académico

React + Vite · Firebase (Auth con Google + Firestore) · deploy en Vercel. Funciona en PC y celular (responsive).

## 1) Firebase (5 min)
1. https://console.firebase.google.com → **Agregar proyecto**.
2. **Build → Authentication → Comenzar → Google** (habilitar).
3. **Build → Firestore Database → Crear base de datos** (modo producción).
4. En la pestaña **Reglas** de Firestore, pegá el contenido de `firestore.rules` y publicá.
5. **Configuración del proyecto → Tus apps → Web (`</>`)** y copiá `apiKey`, `authDomain`, `projectId`, `appId`.

## 2) Probar en tu PC
```bash
cp .env.example .env     # completá con los datos del paso 5
npm install
npm run dev
```

## 3) Publicar en Vercel
1. Subí esta carpeta a un repo de GitHub.
2. https://vercel.com → **Add New → Project** → importá el repo (detecta Vite solo).
3. En **Environment Variables** cargá las 4 variables `VITE_FB_*` de tu `.env`.
4. Deploy. Después, en Firebase → Authentication → **Settings → Authorized domains**, agregá tu dominio `xxx.vercel.app`.

## 4) Primer uso
Entrá con Google → pestaña **Carreras** → **Elegir PDF del plan** → revisá lo que leí, corregí lo que haga falta y **Guardar carrera**.
Repetí con cada carrera. (También podés importar un Excel desde la misma pestaña.)
En el celular: abrí la URL y usá “Agregar a pantalla de inicio”.

## Qué detecta el importador
- Hojas con columnas `Código`, `Materia` (+ `Estado`, `Nota`, `Año`, `Cuatrimestre`): una carrera por hoja (nombre de la hoja = carrera).
- Hoja con `Carrera`, `Código`, `Materia`, `Códigos Correlativas`: correlativas (`TODAS` = todas las demás materias).
- Hoja con `Fecha`, `Hora`, `Tipo…`: evaluaciones al calendario.
- Ignora hojas resumen con bloques lado a lado.

## Agregar carreras con el PDF del plan
La lectura se hace en tu navegador (pdf.js); el PDF no se sube a ningún servidor. Reconoce dos formatos:
- **SIU Guaraní → "Plan de estudios"**: materias, año, período, estado y nota (Aprobado/Promocionado = Aprobada). No trae correlativas: se cargan a mano en el editor.
- **Tabla del plan publicada por la facultad** (Cuat. / Código / Actividad / Correlativas / Hs): materias, cuatrimestre, correlativas y horas. Las condiciones tipo "IX cuatrimestre regular" se convierten en correlativas de ese cuatrimestre.
Si el formato no se reconoce, usá "Empezar de cero". Siempre se puede editar después desde Carreras → Editar.

## Compartir el grafo por link
En **Correlativas → 🔗 Compartir** elegís:
- **📊 Mi avance**: quien abre el link ve tu grafo con el estado de cada materia (solo lectura, sin notas).
- **🧪 Como invitado (simulación)**: ve el plan en blanco y puede marcar materias para simular qué se habilita. No ve nada tuyo.

El link es `https://TU-DOMINIO/?g=ID` y se abre **sin iniciar sesión**. Se pueden copiar, actualizar ("Mi avance" es una foto del momento) o dejar de compartir desde la misma ventana.
**Importante:** volvé a pegar `firestore.rules` en Firebase (Firestore → Reglas → Publicar), porque ahora incluye la colección `shares`.
