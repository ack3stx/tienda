<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import { login, register } from '@/routes';
</script>

<template>
    <div>
        <nav class="navbar">
            <div class="contenedor">
                <div class="logo-contenedor">
                    <Link href="/">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQjLPvIWd2QP9rH2Fp_HuaUGD2n1rQmXhXjtw&s">
                    </Link>
                </div>
                <div class="enlaces">
                    <Link href="/">Inicio</Link>
                    <Link href="/">Catalogo</Link>
                    <Link :href="register()">Registro</Link>
                    <Link :href="login()">Iniciar Sesion</Link>
                </div>
            </div>
        </nav>

    </div>

</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap');
.navbar{
    background-color: #003366;
    width: 100%;
    height: 70px;
    padding: 0;
}
.contenedor{
    display: flex;
    width: 90%;
    height: 100%;
    margin: 0 auto;
    justify-content: space-between;
}
.logo-contenedor img{
    height: auto;
}
.enlaces{
    display: flex;
    align-items: center;
}
.enlaces a{
    color: white;
    margin-right: 15px;
    font-family: 'Montserrat';
    font-size: 1.0rem;
    cursor: pointer;
    text-decoration: none;
}
</style>