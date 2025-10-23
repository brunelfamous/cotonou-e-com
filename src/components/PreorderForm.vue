<script setup>
import { ref } from "vue"

const prenom = ref("")
const nom = ref("")
const phone = ref("")
const article = ref("")
const envoyerCommande = () => {
    alert(`Commande envoyée pour ${prenom.value} ${nom.value}`)
    prenom.value = nom.value = phone.value = article.value = ""
}
</script>

<template>
    <div class="bg-white shadow-lg rounded-xl p-6">
        <h3 class="text-lg font-semibold mb-4">Formulaire de précommande</h3>

        <form @submit.prevent="envoyerCommande" class="space-y-4">
            <div class="grid grid-cols-2 gap-4">
                <input v-model="prenom" placeholder="Votre prénom" class="border rounded-lg p-2 w-full" />
                <input v-model="nom" placeholder="Votre nom" class="border rounded-lg p-2 w-full" />
            </div>

            <input v-model="phone" placeholder="+212 6XX XXX XXX" class="border rounded-lg p-2 w-full" />
            <input v-model="article" placeholder="Ex: Casque Sans Fil Premium" class="border rounded-lg p-2 w-full" />

            <button type="submit" class="bg-green-600 text-white w-full py-2 rounded-lg hover:bg-green-700">
                Envoyer ma commande
            </button>
            <p class="text-center text-gray-500 text-sm">Aucun paiement en ligne — vous payez à la livraison</p>
        </form>
    </div>
</template>
