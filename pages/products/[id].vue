<template>
    <div>
        <ProductDetails :product="product" />
    </div>
</template>

<script setup>
    const { id } = useRoute().params

    definePageMeta({
        layout: 'product'
    })

    const uri = 'https://fakestoreapi.com/products/' + id

    // Add key option so Nuxt performs a new fetch for each product id
    const { data: product } = await useFetch(uri, { key: id })

    if (!product.value) {
        throw createError({ statusCode: 404, statusMessage: 'Product does not exist', fatal: true })
    }
</script>

<style scoped>
    p {
        margin: 20px 0;
    }

    h2 {
        margin-bottom: 20px;
        font-size: 32px;
    }
</style>
