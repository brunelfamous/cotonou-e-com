<script setup>
const avantages = [
    { icon: "ri-cash-line", titre: "Paiement à la livraison", texte: "Payez en espèces ou par carte à la réception" },
    { icon: "ri-truck-line", titre: "Livraison gratuite", texte: "Livraison offerte sur toutes vos commandes" },
    { icon: "ri-shield-check-line", titre: "Garantie satisfaction", texte: "Produits garantis ou remboursés" },
]
</script>

<template>
    <section class="py-12 bg-white">
        <div class="container mx-auto grid md:grid-cols-3 gap-6 text-center">
            <div v-for="a in avantages" :key="a.titre" class="p-6 rounded-xl shadow-sm">
                <i :class="`${a.icon} text-green-600 text-3xl mb-3`"></i>
                <h3 class="font-semibold text-lg mb-2">{{ a.titre }}</h3>
                <p class="text-gray-600">{{ a.texte }}</p>
            </div>
        </div>
    </section>
</template>
