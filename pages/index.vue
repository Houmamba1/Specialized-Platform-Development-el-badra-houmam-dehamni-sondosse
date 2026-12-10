<template>
    <div>
        <h2>Home</h2>
        <p>Welcome to Nuxt Store, our e-commerce application built with Nuxt 3 and Tailwind CSS.</p>
        <p>Browse our catalog of products fetched dynamically from FakeStoreAPI.</p>
        <NuxtLink to="/products" class="btn inline-block mt-2">View Products</NuxtLink>
    </div>
</template>

<script setup>

</script>

<style scoped>
    h2 {
        margin-bottom: 20px;
        font-size: 36px;
    }

    p {
        margin: 20px 0;
    }
</style>
