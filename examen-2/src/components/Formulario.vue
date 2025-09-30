<template>
    <div>
        <h1>Formulario</h1>
        <form>
        <div>
            <label for="nombre">Nombre:</label>
            <input type="text" id="nombre" name="nombre">
        </div>
        <div>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email">
        </div>
        <div>
            <label for="mensaje">Mensaje:</label>
            <textarea id="mensaje" name="mensaje"></textarea>
        </div>
        <button type="submit">Enviar</button>
        </form>
    </div>
</template>

<script>
export default {

    name: 'Formulario'
}
</script>
<style scoped>
 
form {
    display: flex;
    flex-direction: column;
    max-width: 400px;
    margin: auto;
}
div {
    margin-bottom: 15px;
}

label {
    margin-bottom: 5px;
    font-weight: bold;
}

input, textarea {
    padding: 8px;
    font-size: 14px;
    border: 1px solid #ccc;
    border-radius: 4px;
}
</style>