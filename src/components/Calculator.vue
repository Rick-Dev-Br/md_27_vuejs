<template>
    <div class="calculator-card">
        <div class="card-header">
            <h2><i class="bi bi-calculator"></i> Calculadora Aritmética By Rick</h2>
        </div>
        <div class="card-body">
            <!-- Campo 1 -->
            <div class="mb-3">
                <label for="num1" class="form-label">Número 1</label>
                <input type="number" id="num1" class="form-control" v-model.number="num1"
                    @blur="validateInput(num1, 'num1')" placeholder="Digite um número" />
            </div>

            <!-- Operação (Select) -->
            <div class="mb-3">
                <label for="operation" class="form-label">Operação</label>
                <select id="operation" class="form-select" v-model="operation">
                    <option value="+">Soma (+)</option>
                    <option value="-">Subtração (-)</option>
                    <option value="*">Multiplicação (*)</option>
                    <option value="/">Divisão (/)</option>
                    <option value="√">Raiz Quadrada (√)</option>
                    <option value="%">Porcentagem (%)</option>
                </select>
            </div>

            <!-- Campo 2 -->
            <div class="mb-4">
                <label for="num2" class="form-label">Número 2</label>
                <input type="number" id="num2" class="form-control" v-model.number="num2"
                    @blur="validateInput(num2, 'num2')" placeholder="Digite um número" />
            </div>

            <!-- Resultado (Componente Filho) -->
            <CalculatorDisplay :result="currentResult" />
            <History :history="history" />
        </div>
    </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import CalculatorDisplay from './CalculatorDisplay.vue';
import History from './History.vue';

const history = ref([]);
const num1 = ref(0);
const num2 = ref(0);
const operation = ref('+');

// Validação: Impede NaN e limita casas decimais
const validateInput = (value, field) => {
    // Permite campo vazio (tratado como 0)
    if (value === "" || value === null) {
        field === 'num1' ? num1.value = 0 : num2.value = 0;
        return true;
    }

    const num = parseFloat(value);
    if (isNaN(num)) {
        alert("Digite um número válido!");
        field === 'num1' ? num1.value = 0 : num2.value = 0;
        return false;
    }
    return true;
};

const currentResult = computed(() => {
    if (!validateInput(num1.value, 'num1') || !validateInput(num2.value, 'num2')) {
        return 'Erro';
    }

    const a = num1.value;
    const b = num2.value;
    let result;

    switch (operation.value) {
        case '+': result = a + b; break;
        case '-': result = a - b; break;
        case '*': result = a * b; break;
        case '/': result = b !== 0 ? (a / b).toFixed(2) : 'Erro (div/0)'; break;
        case '√': result = a >= 0 ? Math.sqrt(a).toFixed(2) : 'Erro (√ negativo)'; break;
        case '%': result = (a * b / 100).toFixed(2); break;
        default: result = 0;
    }

    // Adiciona ao histórico apenas quando há um resultado válido
    if (typeof result !== 'string' || !result.startsWith('Erro')) {
        history.value.unshift(`${a} ${operation.value} ${b} = ${result}`);
        if (history.value.length > 20) history.value.pop(); // Limita o histórico
    }
    return result;
});
</script>

<style scoped>
.calculator-card {
    max-width: 400px;
    width: 100%;
    margin: 0 auto;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.card-header {
    background-color: #0d6efd;
    color: white;
    padding: 1rem;
    border-radius: 0.375rem 0.375rem 0 0 !important;
}

.card-header h2 {
    margin: 0;
    font-size: 1.25rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.card-body {
    padding: 1.5rem;
    background: white;
    border-radius: 0 0 0.375rem 0.375rem;
    color: #212529;
    /* Cor padrão de texto do Bootstrap */
}
</style>