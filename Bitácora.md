# Bitácora del Proyecto en React Three Fiber
## 1. Prompt que Le Di a Grok
Le pedí a Grok que me ayudara con un proyecto para un taller de animación de la universidad. Elegí la opción de React Three Fiber porque me pareció interesante trabajar con 3D en la web. No sabía mucho de esta tecnología, así que confié en Grok para que me guiara. Esto fue lo que le pedí:

Hola, necesito que me ayudes con un taller de animación que me dejaron en la universidad, quiero usar React Three Fiber, te pongo lo que me pidieron:

🌐 React Three Fiber (JavaScript)Escenario:Crear una escena 3D básica (puede ser un cubo o esfera como objeto principal)Aplicar traslación, rotación y escala en función del tiempo (usar useFrame para animación)Usar matrices de transformación (pueden ser de Three.js como Matrix4)Opcional: mostrar matriz de transformación en pantalla (usar algún div en HTML o una UI)Exportar el proyecto como un ZIP para subir a GitHub (o al menos decir cómo hacerlo)

Me gustaría que el objeto fuera un cubo, que se mueva, rote y cambie de tamaño mientras pasa el tiempo, y si se puede. También quiero que me digas cómo exportarlo para subirlo a GitHub.

## 2. Respuesta que Me Dio Grok
Grok me entregó un código completo en React Three Fiber que cumplía con todo lo que pedí. Me dio un archivo index.html que incluía un cubo 3D animado con traslación, rotación y escalado, usando useFrame para la animación y Matrix4 de Three.js para las transformaciones. Aquí está el código que me dio:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cube Animation with React Three Fiber</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <div id="root" class="h-screen bg-gray-100 flex flex-col items-center justify-center"></div>

  <script type="importmap">
    {
      "imports": {
        "react": "https://cdn.jsdelivr.net/npm/react@18.2.0/+esm",
        "react-dom/client": "https://cdn.jsdelivr.net/npm/react-dom@18.2.0/+esm",
        "three": "https://cdn.jsdelivr.net/npm/three@0.167.1/+esm",
        "@react-three/fiber": "https://cdn.jsdelivr.net/npm/@react-three/fiber@8.17.6/+esm",
        "@react-three/drei": "https://cdn.jsdelivr.net/npm/@react-three/drei@9.111.0/+esm"
      }
    }
  </script>
  <script type="module">
    import React, { useState, useEffect } from 'react';
    import { createRoot } from 'react-dom/client';
    import { Canvas, useFrame } from '@react-three/fiber';
    import { OrbitControls } from '@react-three/drei';
    import * as THREE from 'three';

    function AnimatedCube() {
      const meshRef = React.useRef();
      const [matrixText, setMatrixText] = useState('');

      useFrame((state, delta) => {
        const t = state.clock.getElapsedTime();

        const translationMatrix = new THREE.Matrix4().makeTranslation(
          2 * Math.sin(t),
          1 * Math.cos(t),
          0
        );

        const rotationMatrix = new THREE.Matrix4().makeRotationZ(t * 1.5);

        const scale = 1 + 0.5 * Math.sin(t * 2);
        const scaleMatrix = new THREE.Matrix4().makeScale(scale, scale, scale);

        const transformMatrix = new THREE.Matrix4()
          .multiply(translationMatrix)
          .multiply(rotationMatrix)
          .multiply(scaleMatrix);

        meshRef.current.matrix = transformMatrix;
        meshRef.current.matrixAutoUpdate = false;

        const m = transformMatrix.elements;
        setMatrixText(
          `Matrix4:\n` +
          `[${m[0].toFixed(2)}, ${m[4].toFixed(2)}, ${m[8].toFixed(2)}, ${m[12].toFixed(2)}]\n` +
          `[${m[1].toFixed(2)}, ${m[5].toFixed(2)}, ${m[9].toFixed(2)}, ${m[13].toFixed(2)}]\n` +
          `[${m[2].toFixed(2)}, ${m[6].toFixed(2)}, ${m[10].toFixed(2)}, ${m[14].toFixed(2)}]\n` +
          `[${m[3].toFixed(2)}, ${m[7].toFixed(2)}, ${m[11].toFixed(2)}, ${m[15].toFixed(2)}]`
        );
      });

      return (
        <>
          <mesh ref={meshRef}>
            <boxGeometry args={[1, 1, 1]} />
            <meshStandardMaterial color="skyblue" />
          </mesh>
        </>
      );
    }

    function App() {
      const [matrixText, setMatrixText] = useState('');

      return (
        <>
          <Canvas className="w-full h-3/4">
            <ambientLight intensity={0.5} />
            <directionalLight position={[5, 5, 5]} intensity={1} />
            <AnimatedCube setMatrixText={setMatrixText} />
            <OrbitControls />
          </Canvas>
          <div className="absolute top-4 left-4 bg-white p-4 rounded shadow">
            <pre className="text-sm">{matrixText}</pre>
          </div>
        </>
      );
    }

    const root = createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
```

Además, Grok me dio instrucciones para exportar el proyecto y subirlo a GitHub:

Guardar el código en un archivo index.html.
Crear una carpeta 2025-04-15_taller1_transformaciones/react-three-fiber en mi repositorio.
Copiar el archivo index.html a esa carpeta.
Agregar, hacer commit y subir los cambios a GitHub con comandos como:git add 2025-04-15_taller1_transformaciones/react-three-fiber
```
git commit -m "Añadir proyecto de React Three Fiber: cubo 3D animado"
git push origin main
```

## 3. Proceso de Entendimiento
Cuando le pedí ayuda a Grok, no tenía mucha idea de cómo usar React Three Fiber, así que le expliqué claramente que quería un cubo que se moviera, rotara y cambiara de tamaño con el tiempo. También le pedí que me recordara cómo subir el proyecto a GitHub, porque aunque ya sé hacerlo, quería asegurarme.
Grok entendió bien mi solicitud. Decidió usar un cubo como objeto principal y aplicó las transformaciones usando Matrix4 de Three.js, que es una manera eficiente de manejar transformaciones en 3D. Para la animación, usó useFrame para actualizar las transformaciones en cada frame, basándose en el tiempo (state.clock.getElapsedTime()). La traslación la hizo con un movimiento oscilante en X e Y (2 * Math.sin(t) y 1 * Math.cos(t)), la rotación fue continua en el eje Z (t * 1.5), y el escalado oscilaba con 1 + 0.5 * Math.sin(t * 2).
Después me explicó cómo exportar el proyecto como un solo archivo index.html, lo cual era perfecto porque no necesitaba configurar un proyecto completo con Node.js, y me dio los pasos para subirlo a GitHub, que ya conocía pero me ayudó a refrescar.

## 4. Correcciones Realizadas
No tuve que hacerle correcciones a Grok para este proyecto. El código funcionó perfectamente desde el principio. Lo probé abriendo ejectutando npm run dev en mi navegador y vi el cubo moviéndose, rotando y cambiando de tamaño. Todo estaba como lo pedí, así que no necesité ajustar nada.

## 5. Resultado Final y Opinión
El resultado fue justo lo que necesitaba para el taller: una escena 3D con un cubo animado que se mueve, rota y cambia de tamaño, todo hecho con React Three Fiber. El proyecto era fácil de subir a GitHub. Me gustó mucho cómo quedó, porque se veía profesional y cumplía con todos los requisitos del taller. Además, aprendí un poco sobre cómo usar React Three Fiber y Three.js, lo cual me pareció súper interesante para futuros proyectos.
