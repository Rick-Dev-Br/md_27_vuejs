<template>
    <div class="mt-3">
        <div class="d-flex justify-content-between align-items-center mb-2">
            <h3 class="h6 mb-0">Histórico</h3>
            <button @click="expanded = !expanded" class="btn btn-sm btn-outline-secondary">
                <i :class="expanded ? 'bi bi-chevron-up' : 'bi bi-chevron-down'"></i>
            </button>
        </div>

        <ul class="list-group">
            <li v-for="(item, index) in visibleHistory" :key="index" class="list-group-item">
                {{ item }}
            </li>
        </ul>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
    history: { type: Array, required: true }
});

const expanded = ref(false);

const visibleHistory = computed(() => {
    return expanded.value
        ? props.history
        : props.history.slice(0, 3);
});
</script>

<style scoped>
.list-group-item {
    transition: all 0.3s ease;
}
</style>