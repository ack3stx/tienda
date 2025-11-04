<script setup lang="ts">
import { Head} from '@inertiajs/vue3';
import Navbar from '@/layouts/app/Navbar.vue';
import Footer from '@/layouts/app/Footer.vue';
defineProps<{ canRegister: boolean }>();
</script>

<template>
    <Head title="Bienvenido a Stripe"/>
    <Navbar/>
    <div class="contenedor">
        <h1>Bienvenido a Stripe</h1>
        <h1>Bienvenido a Stripe</h1>
        <h1>Bienvenido a Stripe</h1>
        <h1>Bienvenido a Stripe</h1>
    </div>
    <Footer/>
</template>
<style scoped>

</style>