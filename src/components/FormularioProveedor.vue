<script setup>
import { ref } from 'vue'


const nombreEmpresa = ref('')
const nombreContacto = ref('')
const telefono = ref('')
const correo = ref('')
const categoria = ref('')
const ciudad = ref('')


const categorias = ['Alimentos', 'Tecnología', 'Ropa', 'Servicios', 'Otros']


const proveedores = ref([])


const mensaje = ref('')
const tipoMensaje = ref('') // 'error' | 'exito'


const limpiarCampos = () => {
  nombreEmpresa.value = ''
  nombreContacto.value = ''
  telefono.value = ''
  correo.value = ''
  categoria.value = ''
  ciudad.value = ''
}


const registrarProveedor = () => {
  
  if (
    !nombreEmpresa.value.trim() ||
    !nombreContacto.value.trim() ||
    !telefono.value.trim() ||
    !correo.value.trim() ||
    !categoria.value
  ) {
    tipoMensaje.value = 'error'
    mensaje.value = 'Complete todos los campos obligatorios.'
    return
  }

  proveedores.value.push({
    id: Date.now(),
    empresa: nombreEmpresa.value.trim(),
    contacto: nombreContacto.value.trim(),
    telefono: telefono.value.trim(),
    correo: correo.value.trim(),
    categoria: categoria.value,
    ciudad: ciudad.value.trim(),
  })

  tipoMensaje.value = 'exito'
  mensaje.value = 'Proveedor registrado correctamente.'

  limpiarCampos()
}
</script>

<template>
  <section class="contenedor">
   
    <form class="formulario" @submit.prevent="registrarProveedor">
      <h2 class="formulario__titulo">Registrar proveedor</h2>

      <div class="campo">
        <label for="empresa">Nombre de la empresa</label>
        <input id="empresa" type="text" v-model="nombreEmpresa" placeholder="Ej: Distribuidora Cruceña" />
      </div>

      <div class="campo">
        <label for="contacto">Nombre del contacto</label>
        <input id="contacto" type="text" v-model="nombreContacto" placeholder="Ej: Juan Pérez" />
      </div>

      <div class="campo">
        <label for="telefono">Teléfono</label>
        <input id="telefono" type="text" v-model="telefono" placeholder="Ej: 70012345" />
      </div>

      <div class="campo">
        <label for="correo">Correo electrónico</label>
        <input id="correo" type="email" v-model="correo" placeholder="Ej: proveedor@correo.com" />
      </div>

      <div class="campo">
        <label for="categoria">Categoría</label>
        <select id="categoria" v-model="categoria">
          <option value="" disabled>Seleccione una categoría</option>
          <option v-for="cat in categorias" :key="cat" :value="cat">{{ cat }}</option>
        </select>
      </div>

      <div class="campo">
        <label for="ciudad">Ciudad</label>
        <input id="ciudad" type="text" v-model="ciudad" placeholder="Ej: Santa Cruz de la Sierra" />
      </div>

      <button type="submit" class="boton">Registrar proveedor</button>

     
      <p
        v-if="mensaje"
        class="mensaje"
        :class="tipoMensaje === 'error' ? 'mensaje--error' : 'mensaje--exito'"
      >
        {{ mensaje }}
      </p>
    </form>

   
    <div class="listado">
      <h2 class="listado__titulo">Proveedores registrados</h2>

      
      <table v-if="proveedores.length > 0" class="tabla">
        <thead>
          <tr>
            <th>Empresa</th>
            <th>Contacto</th>
            <th>Teléfono</th>
            <th>Correo</th>
            <th>Categoría</th>
            <th>Ciudad</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="proveedor in proveedores" :key="proveedor.id">
            <td>{{ proveedor.empresa }}</td>
            <td>{{ proveedor.contacto }}</td>
            <td>{{ proveedor.telefono }}</td>
            <td>{{ proveedor.correo }}</td>
            <td>{{ proveedor.categoria }}</td>
            <td>{{ proveedor.ciudad }}</td>
          </tr>
        </tbody>
      </table>

      
      <p v-else class="vacio">No existen proveedores registrados.</p>
    </div>
  </section>
</template>

<style scoped>
.contenedor {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.formulario {
  background-color: #ffffff;
  padding: 24px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.formulario__titulo,
.listado__titulo {
  margin-bottom: 18px;
  color: #1d4ed8;
}

.campo {
  display: flex;
  flex-direction: column;
  margin-bottom: 14px;
}

.campo label {
  margin-bottom: 6px;
  font-weight: 600;
  font-size: 0.9rem;
}

.campo input,
.campo select {
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.95rem;
}

.campo input:focus,
.campo select:focus {
  outline: none;
  border-color: #1d4ed8;
}

.boton {
  width: 100%;
  padding: 12px;
  background-color: #1d4ed8;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  margin-top: 6px;
}

.boton:hover {
  background-color: #1e40af;
}

.mensaje {
  margin-top: 16px;
  padding: 12px;
  border-radius: 6px;
  text-align: center;
  font-weight: 600;
}

.mensaje--error {
  background-color: #fee2e2;
  color: #b91c1c;
  border: 1px solid #fca5a5;
}

.mensaje--exito {
  background-color: #dcfce7;
  color: #15803d;
  border: 1px solid #86efac;
}

.listado {
  background-color: #ffffff;
  padding: 24px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.tabla {
  width: 100%;
  border-collapse: collapse;
}

.tabla th,
.tabla td {
  padding: 10px;
  border-bottom: 1px solid #e2e8f0;
  text-align: left;
  font-size: 0.9rem;
}

.tabla th {
  background-color: #f1f5f9;
  color: #334155;
}

.tabla tbody tr:hover {
  background-color: #f8fafc;
}

.vacio {
  color: #64748b;
  font-style: italic;
  text-align: center;
  padding: 16px;
}
</style>
