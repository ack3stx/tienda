<script lang="ts">
import { Link } from '@inertiajs/vue3';
</script>

<template>
     <footer class="footer">
        <div class="grupo-1">
            <div class="box">
                <h2>Sobre Nosotros</h2>
                <p>Somos una empresa dedicada a ofrecer los mejores servicios de pago en línea.</p>
            </div>
            <div class="box">
                <h2>Redes Sociales</h2>
                <div class="redes">
                    <Link href="#"><i class="fab fa-facebook-f"></i></Link>
                    <Link href="#"><i class="fab fa-twitter"></i></Link>
                    <Link href="#"><i class="fab fa-instagram"></i></Link>
                    <Link href="#"><i class="fab fa-linkedin-in"></i></Link>
                </div>
            </div>
        </div>
        <div class="grupo-2">
            <small>&copy; 2024 <b>Stripe</b> - Todos los Derechos Reservados.</small>
        </div>
     </footer>
</template>

<style scoped>
.footer{
    display: flex;
    flex-direction: column;
    background-color: #003366;
    color: white;
    width: 100%;
}
.grupo-1{
    display: flex;
}
.box h2{
    margin-bottom: 10px;
}
.redes a{
    color: white;
}
.redes a i{
    font-size: 1.5rem;
    color: tomato;
}
.grupo-2{
    text-align: center;
    
}
</style>

