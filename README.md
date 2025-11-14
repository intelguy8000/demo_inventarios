# 🤖 Sistema de Gestión AI - Demo

Sistema inteligente de gestión empresarial con IA integrada.

## 🌟 Características

### 📦 Módulo de Picking
- Gestión de pedidos en tiempo real
- Escaneo de códigos de barras
- Asignación automática de tareas
- Trazabilidad completa

### 💰 Facturación
- Gestión de pedidos listos para facturar
- Histórico de facturas
- Estados de pago

### 📋 Liquidaciones
- Control de entregas por mensajero
- Gestión de recaudos
- Notas de crédito
- Filtros por zona, cliente y estado

### 🔍 Trazabilidad
- Inventario en tiempo real
- Alertas de stock bajo
- Filtros avanzados por categoría y estado
- Control de lotes

### 🤖 Asistente AI
- Chat inteligente con OpenAI GPT-4o-mini
- Consultas en lenguaje natural
- Acceso a toda la información del sistema
- Respuestas concisas y contextuales

## 🚀 Tecnologías

- **Frontend:** Next.js 14, React 18, TypeScript
- **Styling:** Tailwind CSS
- **IA:** OpenAI GPT-4o-mini con Function Calling
- **Escaneo:** Html5-qrcode, Quagga2

## 📦 Instalación

\`\`\`bash
# Clonar repositorio
git clone https://github.com/intelguy8000/demo_inventarios.git

# Instalar dependencias
cd demo_inventarios
npm install

# Configurar variables de entorno en Vercel
# OPEN_AI_KEY=tu-api-key-de-openai

# Ejecutar en desarrollo
npm run dev
\`\`\`

## 🔑 Variables de Entorno

\`\`\`env
OPEN_AI_KEY=tu-api-key-de-openai
\`\`\`

## 🎨 Funcionalidades del Chat AI

El asistente AI puede:
- Buscar productos y consultar stock
- Listar y filtrar pedidos por estado
- Ver detalles completos de pedidos
- Consultar información de mensajeros
- Obtener resúmenes de liquidaciones
- Identificar productos con stock bajo
- Crear pedidos nuevos (experimental)

### Ejemplos de consultas:

\`\`\`
"¿Qué pedidos están en curso?"
"Cuánto stock hay de [producto]?"
"Mostrar pedidos pendientes"
"Qué items tiene el pedido PED-2025-001?"
"Resumen de liquidaciones"
"Productos con stock bajo"
\`\`\`

## 📱 Responsive Design

Totalmente adaptado para:
- 💻 Desktop
- 📱 Tablet
- 📱 Mobile

## 🎯 Demo

Este es un proyecto demo para mostrar las capacidades del sistema.
Los datos mostrados son ficticios y con fines demostrativos.

## 📄 Licencia

Demo - Todos los derechos reservados © Loopera

---

**Desarrollado con ❤️ por Loopera usando Next.js y OpenAI**
