<script setup>
import ProduitCard from "./ProduitCard.vue"

const produits = [
    { titre: "Casque Sans Fil Premium", prix: "7.500 DH", image: "/imm.webp", desc: "Réduction de bruit, autonomie 30h" },
    { titre: "Montre Connectée Sport", prix: "12.500 DH", image: "/imm.webp", desc: "GPS intégré, étanche 5 ATM" },
    { titre: "Enceinte Bluetooth", prix: "4.500 DH", image: "/imm.webp", desc: "Son puissant 360°, autonomie 24h" },
]
</script>

<template>
    <section class="py-12 bg-gray-50">
        <div class="container mx-auto px-6">
            <h2 class="text-center text-xl font-semibold mb-8">Produits disponibles</h2>
            <div class="grid md:grid-cols-3 gap-6">
                <ProduitCard v-for="p in produits" :key="p.titre" :produit="p" />
            </div>
        </div>
    </section>
</template>
