<template>
  <div id="app">
    <h1>Calculadora Aritmética</h1>
    
    <div>
      <label>Número 1:</label>
      <input type="number" v-model.number="num1" />
    </div>

    <div>
      <label>Número 2:</label>
      <input type="number" v-model.number="num2" />
    </div>

    <div>
      <label>Operação:</label>
      <select v-model="operacao">
        <option value="soma">+</option>
        <option value="subtracao">-</option>
        <option value="multiplicacao">*</option>
        <option value="divisao">/</option>
      </select>
    </div>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      num1: 0,
      num2: 0,
      operacao: "soma"
    };
  },
  computed: {
    resultado() {
      switch (this.operacao) {
        case "soma":
          return this.num1 + this.num2;
        case "subtracao":
          return this.num1 - this.num2;
        case "multiplicacao":
          return this.num1 * this.num2;
        case "divisao":
          return this.num2 !== 0 ? this.num1 / this.num2 : "Erro: divisão por zero";
        default:
          return 0;
      }
    }
  }
};
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
}
input, select {
  margin: 10px;
  padding: 5px;
}
</style>
