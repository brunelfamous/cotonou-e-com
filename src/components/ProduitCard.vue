<script setup>
defineProps({ produit: Object })
</script>

<template>
    <div class="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-lg transition">
        <img :src="produit.image" alt="" class="w-full h-48 object-cover" />
        <div class="p-4">
            <h3 class="font-semibold text-lg">{{ produit.titre }}</h3>
            <p class="text-green-600 font-medium">{{ produit.prix }}</p>
            <p class="text-gray-600 text-sm mb-4">{{ produit.desc }}</p>
            <button
                class="border border-green-600 text-green-600 px-3 py-1 rounded-lg hover:bg-green-600 hover:text-white">
                Voir détails
            </button>
        </div>
    </div>
</template>
