<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador de Distribución de Carga</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
    </style>
</head>
<body class="bg-gray-100 p-8">

    <div class="max-w-7xl mx-auto bg-white rounded-xl shadow-lg p-8">
        <h1 class="text-3xl md:text-4xl font-extrabold text-gray-800 mb-6 text-center">Simulador de Distribución de Carga</h1>
        <p class="text-center text-gray-600 mb-8">Visualización de los pallets dentro de un contenedor estándar de 20 pies (vista superior).</p>

        <div class="grid md:grid-cols-2 gap-8 mb-12">
            <!-- Datos del Contenedor -->
            <div class="bg-blue-50 p-6 rounded-lg shadow-inner">
                <h2 class="text-xl font-bold text-gray-700 mb-4">Dimensiones del Contenedor</h2>
                <ul class="text-gray-600 space-y-2">
                    <li><strong class="font-semibold">Largo:</strong> 5.90 m (19.4 pies)</li>
                    <li><strong class="font-semibold">Ancho:</strong> 2.35 m (7.7 pies)</li>
                    <li><strong class="font-semibold">Alto:</strong> 2.39 m (7.8 pies)</li>
                </ul>
            </div>
            <!-- Datos de los Pallets -->
            <div class="bg-blue-50 p-6 rounded-lg shadow-inner">
                <h2 class="text-xl font-bold text-gray-700 mb-4">Resumen de Pallets</h2>
                <ul class="text-gray-600 space-y-2">
                    <li><strong class="font-semibold">SKU 1 (180 cajas):</strong> 6 pallets de 30 cajas cada uno. **Nota: La altura de estos pallets excede la del contenedor.**</li>
                    <li><strong class="font-semibold">SKU 2 (168 cajas):</strong> 4 pallets de 42 cajas cada uno.</li>
                    <li><strong class="font-semibold">SKU 3 (Semita, 36 cajas):</strong> 1 pallet.</li>
                    <li><strong class="font-semibold">SKU 4 (Galleta, 30 cajas):</strong> 1 pallet.</li>
                </ul>
            </div>
        </div>

        <!-- Visualización del Contenedor -->
        <div class="flex justify-center items-center bg-gray-200 p-4 rounded-xl shadow-inner">
            <div class="bg-gray-700 relative overflow-hidden rounded-lg border-2 border-gray-900 shadow-xl" style="width: 770px; height: 1940px;">
                <h3 class="absolute top-2 left-1/2 -translate-x-1/2 text-white font-bold text-lg">CONTENEDOR (VISTA SUPERIOR)</h3>
                
                <!-- Pallets SKU 2 (168 cajas) - 4 pallets -->
                <div class="absolute bg-blue-500 rounded-lg border border-blue-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 40px; left: 40px; width: 400px; height: 480px;">SKU 2</div>
                <div class="absolute bg-blue-500 rounded-lg border border-blue-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 40px; left: 450px; width: 400px; height: 480px;">SKU 2</div>
                <div class="absolute bg-blue-500 rounded-lg border border-blue-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 530px; left: 40px; width: 400px; height: 480px;">SKU 2</div>
                <div class="absolute bg-blue-500 rounded-lg border border-blue-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 530px; left: 450px; width: 400px; height: 480px;">SKU 2</div>

                <!-- Pallets SKU 1 (180 cajas) - 6 pallets -->
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 1020px; left: 40px; width: 400px; height: 480px;">SKU 1</div>
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 1020px; left: 450px; width: 400px; height: 480px;">SKU 1</div>
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 1510px; left: 40px; width: 400px; height: 480px;">SKU 1</div>
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2" style="top: 1510px; left: 450px; width: 400px; height: 480px;">SKU 1</div>
                
                <!-- Los 2 pallets restantes, ya que el tercero y cuarto del SKU 1 no caben en altura -->
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2 opacity-50" style="top: 1020px; left: 40px; width: 400px; height: 480px; transform: scale(0.9); display: none;">SKU 1 (no cabe)</div>
                <div class="absolute bg-green-500 rounded-lg border border-green-700 shadow-md flex justify-center items-center text-sm font-semibold text-white p-2 opacity-50" style="top: 1020px; left: 450px; width: 400px; height: 480px; transform: scale(0.9); display: none;">SKU 1 (no cabe)</div>
                
                <!-- Pallet de SKU 3 -->
                <div class="absolute bg-yellow-400 rounded-lg border border-yellow-600 shadow-md flex justify-center items-center text-sm font-semibold text-gray-800 p-2" style="top: 1400px; left: 180px; width: 400px; height: 480px;">SKU 3</div>

                <!-- Pallet de SKU 4 -->
                <div class="absolute bg-yellow-400 rounded-lg border border-yellow-600 shadow-md flex justify-center items-center text-sm font-semibold text-gray-800 p-2" style="top: 1400px; left: 590px; width: 400px; height: 480px;">SKU 4</div>
            </div>
        </div>
        
        <p class="text-center text-sm text-gray-500 mt-8">Las dimensiones de los pallets son aproximadas. La distribución puede variar según el método de apilamiento y el tipo de pallet.</p>
    </div>

</body>
</html>
