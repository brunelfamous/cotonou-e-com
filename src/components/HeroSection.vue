<script setup>
import PreorderForm from "./PreorderForm.vue";
</script>

<template>
    <section class="bg-green-50 py-12">
        <div class="container mx-auto grid md:grid-cols-2 gap-8 items-center px-6">
            <div>
                <h2 class="text-2xl font-semibold text-green-700 mb-2">
                    Commandez facilement vos articles, payez à la livraison !
                </h2>
                <p class="text-gray-600 mb-4">
                    Livraison gratuite & garantie sur tous nos produits
                </p>
                <img src="/imm.webp" alt="Shopping" class="rounded-lg shadow-md w-full">
            </div>

            <PreorderForm />
        </div>
    </section>
</template>
