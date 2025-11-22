# Code-syn<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agenda tu Tatuaje | Tattoos Barón</title>
    <style>
        /* Estilos generales */
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f4f4f4; }
        .container { max-width: 600px; margin: auto; background: #fff; padding: 30px; border-radius: 8px; box-shadow: 0 0 10px rgba(0, 0, 0, 0.1); }
        h1 { text-align: center; color: #333; }
        h2 { border-bottom: 2px solid #333; padding-bottom: 10px; color: #333; }
        label { display: block; margin-top: 15px; font-weight: bold; }
        input[type="text"], input[type="email"], input[type="tel"], input[type="number"], input[type="date"], select, textarea {
            width: 100%; padding: 10px; margin-top: 5px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box;
        }
        .section { margin-bottom: 30px; padding: 15px; border: 1px dashed #ccc; border-radius: 5px; }
        
        /* Botones de acción */
        .btn-submit { 
            background-color: #25d366; /* Color de WhatsApp */ 
            color: white; 
            padding: 15px 20px; 
            border: none; 
            border-radius: 4px; 
            cursor: pointer; 
            font-size: 1.1em; 
            margin-top: 20px; 
            width: 100%; 
            font-weight: bold; 
        }
        .btn-cancel { 
            display: block; 
            text-align: center; 
            margin-top: 25px; 
            padding: 10px; 
            background-color: #ff4d4d; 
            color: white; 
            border-radius: 4px; 
            text-decoration: none; 
            font-weight: bold; 
        }
        .note { color: #555; font-size: 0.9em; margin-top: 10px; padding: 10px; background-color: #e9e9e9; border-radius: 4px; }
        
        /* Botón flotante de WhatsApp */
        .whatsapp-float {
            position: fixed; 
            width: 60px; 
            height: 60px; 
            bottom: 40px; 
            right: 40px; 
            background-color: #25d366; 
            color: #FFF; 
            border-radius: 50px; 
            text-align: center; 
            font-size: 30px; 
            box-shadow: 2px 2px 3px #999; 
            z-index: 1000; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            text-decoration: none;
        }
    </style>
</head>
<body>

<a href="https://wa.me/523318741466?text=Hola,%20necesito%20ayuda%20con%20el%20formulario%20de%20Tattoos%20Barón." class="whatsapp-float" target="_blank">
    💬 
</a>

<div class="container">
    <h1>🖋️ Agenda tu Sesión con Tattoos Barón</h1>
    <p>Llena el formulario. Al dar "Enviar", se abrirá tu WhatsApp con el mensaje completo listo para enviar.</p>

    <form id="tattooForm" onsubmit="sendWhatsApp(event)">
        
        <div class="section">
            <h2>1. Información Personal (*Requerido)</h2>
            
            <label for="nombre">Nombre Completo (*)</label>
            <input type="text" id="nombre" name="Nombre_Completo" required>

            <label for="telefono">Teléfono (WhatsApp) (*)</label>
            <input type="tel" id="telefono" name="Telefono" required>
            
            <label for="email">Correo Electrónico (Opcional)</label>
            <input type="email" id="email" name="Correo_Electronico" autocomplete="email">
            <div class="note">
                Este correo se usará si no podemos contactarte por WhatsApp.
            </div>
            
            <label for="edad">Edad (*)</label>
            <input type="number" id="edad" name="Edad" required min="18">
        </div>

        <div class="section">
            <h2>2. Detalles del Tatuaje (*Requerido)</h2>
            
            <label for="ubicacion">Ubicación en el Cuerpo (*)</label>
            <select id="ubicacion" name="Ubicacion" required>
                <option value="">-- Selecciona --</option>
                <option value="Antebrazo">Antebrazo</option>
                <option value="Muslo">Muslo</option>
                <option value="Costillas">Costillas</option>
                <option value="Espalda">Espalda</option>
                <option value="Otro">Otro</option>
            </select>

            <label for="color">¿A color, Blanco y Negro, o Lineal? (*)</label>
            <select id="color" name="Tipo_Color" required>
                <option value="Negro">Blanco y Negro (Blackwork)</option>
                <option value="Color">A Color</option>
                <option value="Lineal">Solo Lineal (Fineline)</option>
            </select>
            
             <p style="margin-top: 20px;">*Para referencias visuales (imágenes del diseño), envíalas inmediatamente después del mensaje de WhatsApp.</p>
        </div>

        <div class="section">
            <h2>3. Agenda y Políticas (*Requerido)</h2>
            
            <label for="fecha">Fecha Preferida (*)</label>
            <input type="date" id="fecha" name="Fecha_Preferida" required>
            
            <label for="hora">Hora Preferida (*)</label>
            <select id="hora" name="Hora_Preferida" required>
                <option value="">-- Selecciona --</option>
                <option value="10:00">10:00 AM</option>
                <option value="14:00">02:00 PM</option>
                <option value="18:00">06:00 PM</option>
            </select>
            
            <label style="font-weight: normal; margin-top: 20px;">
                <input type="checkbox" id="politicas" name="Acepto_Politicas" value="Si_Acepto" required> 
                Sí, he leído y acepto las Políticas de Anticipo y Cancelación (*).
            </label>
        </div>

        <input type="submit" value="ENVIAR SOLICITUD COMPLETA POR WHATSAPP 🚀" class="btn-submit">

    </form>

    <a href="mailto:ejemplo@gmail.com?subject=SOLICITUD%20DE%20CANCELACIÓN%20O%20REAGENDACIÓN%20DE%20CITA" class="btn-cancel">
        CANCELAR O REAGENDAR CITA (Vía Email)
    </a>
</div>

<script>
    function sendWhatsApp(event) {
        event.preventDefault(); 
        
        // 1. Obtiene el formulario y verifica los campos requeridos
        const form = document.getElementById('tattooForm');
        if (!form.checkValidity()) {
            return; 
        }

        // --- 2. Obtener valores y formatear ---
        const nombre = document.getElementById('nombre').value;
        const telefono = document.getElementById('telefono').value;
        const email = document.getElementById('email').value || "No proporcionado"; // Opcional
        const edad = document.getElementById('edad').value;
        const ubicacion = document.getElementById('ubicacion').value;
        const color = document.getElementById('color').value;
        const fecha = document.getElementById('fecha').value;
        const hora = document.getElementById('hora').value;
        
        // Contenido para el mensaje de WhatsApp
        const messageContent = `
¡Hola! Tengo una solicitud de cita para Tattoos Barón. Aquí está mi información:

DATOS DEL CLIENTE:
• Nombre: ${nombre}
• Teléfono: ${telefono}
• Email: ${email}
• Edad: ${edad}

DETALLES DEL TATUAJE:
• Ubicación: ${ubicacion}
• Color/Estilo: ${color}

CITA PREFERIDA:
• Fecha: ${fecha}
• Hora: ${hora}
• Acepta Políticas: Sí
        `.trim();

        // --- 3. Crear el mensaje de WhatsApp ---
        const whatsappMessage = encodeURIComponent(messageContent); 

        // --- 4. Redirigir a WhatsApp (abrir en nueva pestaña) ---
        const whatsappURL = `https://wa.me/523318741466?text=${whatsappMessage}`;
        
        // Abre el enlace y envía
        window.open(whatsappURL, '_blank');
        
        // --- 5. REINICIAR EL FORMULARIO (Permite múltiples envíos) ---
        form.reset(); 
        
        // Mensaje de confirmación visual
        alert(`¡Gracias ${nombre}! Serás dirigido a WhatsApp para enviar tu solicitud. El formulario se ha limpiado.`);
    }
</script>

</body>
</html>


