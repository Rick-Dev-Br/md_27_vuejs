<template>
    <div class="alert alert-info">
        <strong>Resultado:</strong> {{ result }}
    </div>
</template>

<script setup>
defineProps({
    result: { type: [Number, String], required: true }
});
</script>

<style scoped>
.alert {
    margin-bottom: 0;
}
</style>